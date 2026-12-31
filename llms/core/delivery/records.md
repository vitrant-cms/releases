# Delivery: record sources

This file is one of the topic files of the delivery docs: how a frontend reads published content and serves it. It is the same for every framework. Read [overview.md](../overview.md) and [content-model.md](../content-model.md) before this file. [llms.txt](../../llms.txt) says when to read each file.

## Contents

- [Record sources](#record-sources)

## Record sources

Read this when a block shows records of a system outside Vitrant, for example products with a price. The content stores only `{ source, id, label }` for each record. The page reads the values when it renders, so a change of a price shows with no publish. [content-model.md](../content-model.md#record) describes the field. A service in any language can offer the records too. See [extensions.md](../extensions.md).

### Sources

A record source has a `label` (`{ one, other }`), a `search(text, context)` function for the picker, and a `get(ids, context)` function for the render. `defineSource<T>()` returns its input and types `T`, the values of a record. `get` returns an object that maps each id it knows to its values, or `{ items, maxAge?, previews? }`. An id it does not know is left out. `maxAge` is a whole number of seconds that a page may keep the values. `previews` is what the admin shows for a picked record, see [`get`](../extensions.md#get). `context` is `{ siteId, locale, country?, limit? }`.

A project keeps its sources in one file. Each export is a source, and the export name is the source id. The id uses lowercase letters, digits, `-`, and `.`. `recordSourcesOf(exports, warn)` reads the exports and leaves out an export that is no source.

A source is also an extension when an administrator connects its address, or when a development connection announces it. In both cases Vitrant calls it over HTTP. Your frontend calls its own sources in the same process, with no HTTP call.

To show the records of a standalone extension, export `httpSource({ url, secret, source })` of `@vitrant/core/server` from the sources file. It has the shape of `defineSource()` and calls that extension over HTTP, signed as Vitrant signs a call. See [The values on a page](../extensions.md#the-values-on-a-page).

### The record step

The record step runs on each request, after the rules about the visitor chose the blocks. It reads the `records` places of the snapshot and replaces each stored value with `RecordValue<T>`, or with `null`.

| Name | Does |
| --- | --- |
| `snapshotRecordStepOf(snapshot, sources, { deadlineMs })` | Runs the step on a snapshot. Returns `{ snapshot, validForSeconds? }` |
| `recordStepOf(response, sources, { deadlineMs })` | The same on the answer of `resolve()`. Returns `{ response, validForSeconds? }` |
| `resolveRecords(snapshot, sources, { deadlineMs })` | The lower function. It also sets `validUntil` on the snapshot |
| `cacheControlWithin(control, seconds)` | Caps `s-maxage` and `stale-while-revalidate` at `seconds`. At 0 or less it gives `no-store` |
| `recordDeadlineOf(value, optionName)` | Reads the option `recordDeadlineMs`: a whole number from 100 to 30000, default `DEFAULT_RECORD_DEADLINE_MS` (2000) |

- A snapshot with no `records` places passes as it is. A project with no source gets `null` for every record.
- The step asks each source once, in parts of at most 200 ids, and all sources at the same time.
- The ids of one source are in the order of the page. A list field keeps its order.
- A source that throws, answers after the deadline, or does not know an id gives `null` for that record. The page still renders.
- `validForSeconds` is the smallest `maxAge` of the sources. A failed or late source caps it at 30 seconds (`FAILED_RECORDS_MAX_AGE_SECONDS`). Pass it to `cacheControlWithin()` for the `Cache-Control` of the answer. A page with no `maxAge` and no failure keeps its own validity.
- A prerendered page keeps the values of the build. Give a path with live values a delivery mode that renders on request.

### The endpoint

An adapter that serves sources mounts `/_vitrant/extension` (`EXTENSION_ENDPOINT`). `extensionHandler({ sources, formDestinations?, secret, name, version?, imageBase?, callMemory? })` is a function from a Web `Request` to a `Response`. Build it once, not for each request, because it remembers the one-time value of each call that it accepted.

- `GET /_vitrant/extension` answers the description of the sources and of the form destinations, signed by Vitrant.
- `POST /_vitrant/extension/record-source/search` and `/record-source/get` answer the calls of the API. The body names `source`.
- `POST /_vitrant/extension/form-destination/submit` answers a form submission. The body names `destination`. See [A form destination of the frontend](#a-form-destination-of-the-frontend).
- The secret is `VITRANT_EXTENSION_SECRET`, read at start. The administrator gets it once, when they connect the address under **Settings**, **Extensions**. `extensionSecretOf(env)` reads it.
- Every refusal has one answer: the status 401 and the same body. This holds for a wrong signature, a stale timestamp, a missing header, a wrong or missing call signature, a call that it already accepted, a wrong method, a wrong path, and a body over 256 KiB. A server with no secret never builds the handler. It answers 404 with an empty body to every request at the endpoint, and the log gets one line that names `VITRANT_EXTENSION_SECRET`.
- A server that runs on several instances passes `callMemory`, an object with `remember(once, until)` that all instances share, such as a table with a unique key. It answers `true` for a new value and `false` for a value it holds, or a promise of either. See [The call signature](../extensions.md#the-call-signature).
- Never cache the answer. The route belongs to no site: in the mode for several sites it skips the step that finds the site.

### A form destination of the frontend

Read this when a form must send its submissions to code of your own frontend, for example to save a reservation in your own system. The frontend then needs no second service. It is an extension already, because it serves record sources. It serves form destinations from the same sources file, at the same endpoint, with the same secret.

Do the steps in this order.

1. Export a form destination from the sources file. The export name is the id of the destination. The id uses lowercase letters, digits, `-`, and `.`.
2. Connect the frontend as for record sources: in production the address `/_vitrant/extension` and its secret, in development the development connection.
3. An administrator opens **Settings**, **Forms**, adds a destination of the kind **Extension**, and picks the extension and the destination.

```ts
export const reservation = defineFormDestination({
  label: 'Reservation',
  submit: async (values, context) => {
    // ... the code that saves the reservation in your system
  },
})
```

- `label` is a text that the administrator sees. `defineFormDestination()` returns its input and types it. `formDestinationsOf(exports, warn)` reads the exports of the sources file and leaves out an export that is no destination.
- `values` holds what the visitor typed, by field name: a text, or `true` or `false` for a checkbox. `context` is `{ siteId, locale, country?, destination, form: { id, name }, entry, path?, submittedAt, test, fields }`.
- `submit` returns `{ message }` to show a sentence of up to 300 characters to the visitor, or nothing. Both count as sent. It returns `{ refusal }` to refuse with a sentence that a visitor can act on. A longer sentence is cut at 300 characters.
- Vitrant waits 10 seconds for the answer. After that the visitor sees the failure sentence of the form, and nothing is sent again.
- A call with `context.test` set to `true` comes from **Send test**. Store nothing, send nothing, and act on nothing for it. Answer as you would for a valid submission, or with a `refusal` that says what a real one needs. When a test fails with a status such as 500 and a sentence of yours, the admin shows `<name> answered with status <n>. <name> wrote: <sentence>`. For a real submission, Vitrant keeps your sentence from the visitor, from the list of failed calls, and from the log. It keeps only `<name> answered with status <n>.`
- A submission can arrive twice, so a destination that must not store it twice compares `form.id`, `entry`, `submittedAt`, and `values` with what it stored.
- Write no value of the visitor in a log. Write no value of the visitor in the text of an error.
- The host answers 200 for a message or nothing, and 422 with the sentence for a refusal. A `submit` that throws, and a refusal with no sentence, give 500, because the fault is in your code and not in the connection. The host never answers 502, 503, or 504 for its own code, because Vitrant reads those statuses as a lost connection. The text of the error never leaves the process. A call for an id that does not exist gives 404, and a body that is no valid submission gives 500. A fault of the call never uses 400, 409, or 422, because Vitrant shows the sentence of those statuses to the visitor.
- A frontend with no server has no endpoint, so it has no form destination. This holds for a static export. An administrator then uses a webhook destination or a standalone extension.

### When records change

An extension that learns of a change calls `POST /api/v1/intake/sites/:site/records-changed` with its token `vxt_...` and the body `{ source, ids }`. The API answers `{ pages }`, the number of live pages that show one of the records. It then sends the event `site.records-changed` to each webhook subscription of the site that lists it. The body has `paths`, a list of `{ path, locale }` for the live pages that show the records, and also `source` and `ids`. More than 200 pages give an empty `paths` and the languages in `locales`.

A frontend needs no new handler. Its revalidate route drops the cached render of each path in `paths`, as it does for `entry.published`. The subscription must list `site.records-changed`, because no existing subscription gets it by itself.

### The development connection

A dev server with the manifest token can announce its sources to the API with no public address and no secret. The API shows them under **Settings**, **Extensions** as a development connection. A save of the sources file announces them again. `openDevelopmentConnection()` of `@vitrant/core/server` opens the connection. An adapter normally uses `hostSourcesConnection()` of `@vitrant/devkit`, which runs it in a child process. The API fails a call at once when no process held the connection in the last 35 seconds.
