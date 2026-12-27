# Connected extensions

This file tells you how to build a connected extension: a service in any language that Vitrant calls over HTTP. It is the same for every framework. Read [overview.md](./overview.md) first. It needs no other file, but [records.md](./delivery/records.md) and [forms.md](./delivery/forms.md) explain the record sources and forms that an extension serves.

## Contents

- [What a connected extension is](#what-a-connected-extension-is)
- [Before you build](#before-you-build)
- [The description](#the-description)
- [Calls and signatures](#calls-and-signatures)
- [Record source](#record-source)
- [Form destination](#form-destination)
- [Events](#events)
- [Writes](#writes)
- [The state of an extension](#the-state-of-an-extension)
- [Develop and check](#develop-and-check)
- [Security duties](#security-duties)
- [Limits and what is not available yet](#limits-and-what-is-not-available-yet)
- [Examples](#examples)

## What a connected extension is

Read this when a user asks for a service that gives Vitrant records, takes form submissions, listens to events, or changes content.

A connected extension is a service that runs where its author hosts it. Vitrant talks to it over HTTP. Its code never runs inside the API or the admin. You can write it in any language. Every contract in this file is plain HTTP and JSON.

An administrator connects the extension on the page **Extensions** of **Settings**. The page is in the group **Developer**. The administrator enters its address and the sites it serves. Vitrant makes a signing secret and shows it one time. The extension and Vitrant talk in three directions, and only in these:

1. **Vitrant asks the extension.** Each call is signed, has a deadline, and has a defined answer when it fails.
2. **The extension changes content.** It uses its own token on the write surface of the API. Every change is an operation.
3. **Vitrant tells the extension what happened.** It sends the webhook events that the extension asked for.

A failed or late answer never blocks a save, a publish, or a page.

An extension can have these capabilities:

| Capability | What it does |
| --- | --- |
| `record-source` | Shows records of an outside system in blocks, for example products with a price |
| `form-destination` | Takes each submission of a form that a site manager points at it |

Decide first whether you need a standalone service:

- Build a **standalone extension** when the system is outside the frontend, when several frontends or sites use the same system, when you need events or writes, or when the service is not written in the language of the frontend. A frontend with a server can also take form submissions in its own code. See [A frontend as an extension](#a-frontend-as-an-extension).
- Use the **own sources of the frontend** when only one frontend needs the records and the frontend can read the system directly. The frontend then defines its sources with `defineSource()` and calls them in its own process. See [Record sources](./delivery/records.md#record-sources). The adapter of the frontend also serves them as an extension.

Contract 1 is the contract in this file. It grows only by additions. A change that breaks an extension is contract 2. Vitrant then speaks contract 1 and contract 2 side by side for a stated time.

## Before you build

Read this before you write any code or any id.

An extension is made of facts that only the user knows. Get each fact from the user. Never invent it. When a fact is missing, ask. Do not guess, and do not fill a gap with a value from an example.

| Fact | Ask for |
| --- | --- |
| The system | Which system the extension reads or writes, and how the extension reaches it (address, login, rules) |
| The capabilities | Which of record source, form destination, events, and writes the user wants. Build only these |
| The ids and the labels | The id of each record source and each form destination, and the label that people see in the admin. For a record source also the singular and plural words |
| The values of a record | Which values a block shows, and in which form. A price is an amount and a currency code, not a formatted text |
| The sentences for visitors | The words of each success message and each refusal of a form destination, in the language of the site |
| The events | Which events the extension must receive, and what it does with each |
| The sites | Which sites the extension serves, and which language and country each one uses |
| The writes | Which content the extension changes, with which role and which scopes |

In the contract parts of this file, a value that comes from the user is a placeholder in angle brackets, such as `"<source-id>"` and `"<label>"`. Replace each placeholder with a fact from the user. A placeholder never stays in the code.

The examples at the end of this file show shapes only. An id, a label, a field, a sentence, or a rule never comes from them.

## The description

Read this when you write the first answer of the extension.

Vitrant sends `GET <address>`, signed like every call. The extension answers its description:

```json
{
  "contract": 1,
  "name": "<name of the extension>",
  "version": "<version>",
  "capabilities": {
    "record-source": [
      { "id": "<source-id>", "label": { "one": "<singular>", "other": "<plural>" } }
    ],
    "form-destination": [
      { "id": "<destination-id>", "label": "<label>" }
    ]
  },
  "events": ["<event-name>"]
}
```

| Field | Rule |
| --- | --- |
| `contract` | Required. The number `1`. Another number is refused with a sentence that names both contracts. |
| `name` | Required. Text of 1 to 80 characters. The admin shows it. |
| `version` | Optional. Text of 1 to 40 characters. |
| `capabilities` | Optional. The two names above. |
| `events` | Optional. A list of webhook event names, 64 at most. Vitrant makes a subscription for the names it knows. |

An `id` has 1 to 64 characters. It uses lowercase letters, digits, `-`, and `.`, and it starts with a letter. This is the id rule. An id is used once in one capability. A label has 1 to 80 characters. A capability lists 64 entries at most.

Vitrant ignores a capability or a field that it does not know. It does not refuse the description. So a new extension still connects to an older Vitrant. Each problem that Vitrant finds is a sentence that names the field.

Vitrant reads the description when the extension is connected and when an administrator selects **Check again**. It stores what it read, with the time and the outcome. The outcome is one of five names:

| Outcome | Meaning |
| --- | --- |
| `ok` | The extension answered a valid description. |
| `unreachable` | No answer in 5 seconds, a network error, or the status 502, 503, or 504. A proxy answers these statuses when it cannot reach the application. |
| `invalid` | The answer was not JSON, was bigger than 1 MiB, or was not a valid description. The admin keeps the last good description. |
| `refused` | A 4xx or 3xx status, or an address that Vitrant may not call. |
| `error` | Any other 5xx status, for example 500. The extension answered, but its own code failed. The admin shows the mark "Answered with an error". |

The first read of a new connection is `refused` when the extension does not know the secret yet. This is expected. The first read stays in the failed calls, and the admin lists the failed calls of the last 24 hours. Give the extension the secret, then select **Check again**. That is the whole connect: two requests.

## Calls and signatures

Read this when you write the code that receives calls.

Vitrant calls `POST <address>/<capability>/<operation>` with a JSON body, for example `POST <address>/record-source/search`. Every call has these headers:

| Header | Holds |
| --- | --- |
| `x-vitrant-extension-call` | The id of the call. |
| `x-vitrant-extension-timestamp` | The time of the call, ISO 8601. |
| `x-vitrant-extension-signature` | The signature of the timestamp and the body. |
| `x-vitrant-extension-call-signature` | The call signature: the time, a one-time value, and the signature of the whole call. |
| `x-vitrant-extension-contract` | The contract: `1`. |

Vitrant sends every header with every call, the `GET` of the description included. The header `x-vitrant-extension-call` is not authenticated, so never rely on it. Do not use it to recognise a repeat or to trust a call. The one-time value of the call signature recognises a repeat.

The call signature is an addition to contract 1 since Vitrant 0.36. A Vitrant image before 0.36 does not send it, and an extension that checks it refuses every call of such an image. Update the image of Vitrant and the packages of a frontend together.

### The signature

The signature is HMAC-SHA256 over the timestamp, a dot, and the raw body. Use the text of the timestamp header exactly as it arrived. Do not parse the time and write it again, because another text gives another signature. The signature is written in hex, with the prefix `sha256=`. The key is the signing secret of the extension. The `GET` of the description is signed the same way, over an empty body.

```sh
printf '%s.%s' "$TIMESTAMP" "$BODY" | openssl dgst -sha256 -hmac "$SECRET" -hex
```

Take the hex text after `= ` and put `sha256=` before it.

To verify the signature, do these steps in this order:

1. Read the raw body as it arrived, before you parse it.
2. Check that the timestamp is less than 5 minutes (300000 ms) from your clock. Refuse a call outside this window.
3. Compute the signature over the timestamp, a dot, and the raw body.
4. Compare it with the header in constant time.
5. Refuse a call in the same way for every reason: the same status and the same body.

In JavaScript, `verifyExtensionSignature(timestamp, body, secret, header)` of `@vitrant/core/server` does steps 3 and 4. It returns `true` when one of the at most two signatures of the header matches. It does not check the timestamp. You do step 2. Then check the call signature, see [The call signature](#the-call-signature).

After an administrator makes a new secret, Vitrant sends two signatures for ten minutes. The header holds both, the new one first, with a comma between them:

```
sha256=<signature with the new secret>,sha256=<signature with the old secret>
```

Accept the call when one of the signatures matches your secret. A header with more than two signatures is not valid. The ten minutes are for calls only. The webhook subscriptions of the extension switch to the new secret at once, because a webhook delivery carries one signature.

### The call signature

The header `x-vitrant-extension-call-signature` signs the whole call, and its one-time value makes each call usable once. A person who captured a call cannot send it again. The header has parts with a comma between them:

```
t=<time>,n=<one-time value>,v1=<hex>
```

- `t` is the time of the call, ISO 8601, the same text as in `x-vitrant-extension-timestamp`.
- `n` is the one-time value: 22 to 128 of the characters `A-Z`, `a-z`, `0-9`, `-`, and `_` (16 random bytes or more, in base64url). Vitrant makes a new one for each call.
- `v1` is HMAC-SHA256 in hex with the signing secret as the key. After a new secret, the header has two `v1` parts for ten minutes, the new secret first.
- A header has one `t`, one `n`, and one or two `v1`. Skip a part with another name.

The signed text is six lines with a line feed between them and none at the end: `v1`, then `t`, `n`, the method (`GET` or `POST`), the operation, and the raw body. The operation is `description` for the `GET` of the description, else `record-source/search`, `record-source/get`, or `form-destination/submit`. It is the operation, not the path, because a proxy can change the start of the path. A picture at the own address of the extension is signed as a `GET` with the operation `thumbnail` and an empty body.

```sh
printf 'v1\n%s\n%s\n%s\n%s\n%s' "$T" "$N" POST record-source/search "$BODY" | openssl dgst -sha256 -hmac "$SECRET" -hex
```

Take the hex text after `= `, with no prefix, as the value of `v1`.

An extension that you write yourself checks each call in this order. It refuses the call when one step fails, with the same status and the same body for every reason:

1. Read the raw body. Refuse a body over your limit.
2. Name the operation from the method and the path. Refuse a method or a path of no operation.
3. Check the timestamp and the signature, as [The signature](#the-signature) says.
4. Read `t`, `n`, and the `v1` parts of the call signature. Refuse a call without the header, without `t` or `n`, with either of them twice, with no `v1` or more than two, or with an `n` that does not match the rule above.
5. Refuse a `t` more than 5 minutes from your clock.
6. Build the signed text, compute its HMAC-SHA256 with your secret, and compare it with each `v1` in constant time. Accept when one matches.
7. Remember `n` until 5 minutes after `t`. Refuse a call whose `n` you already remember.
8. Only now parse the body and answer.

The memory of step 7 holds every `n` of the last 10 minutes. An extension that runs on several instances shares it, for example in Redis or in a database table with a unique key. When the memory is full or does not answer, refuse the call. Never forget a value early.

In JavaScript, `@vitrant/core/server` has the parts:

- `verifyExtensionCallSignature(header, { method, operation, body }, secret)` does steps 4 to 6. It returns `{ once, until }`, the one-time value and the time in ms until you keep it, or `undefined`.
- `createExtensionCallMemory()` does step 7 in one process. `remember(once, until)` returns `false` for a value that it holds. It keeps 50000 values at most, and refuses new values when it is full.
- `extensionCallSignatureOf(timestamp, { method, operation, body }, secrets)` builds the header, for a test or a tool that calls an extension.

```js
import { createExtensionCallMemory, verifyExtensionCallSignature, verifyExtensionSignature } from '@vitrant/core/server'

const memory = createExtensionCallMemory() // one memory for the process, not one for each call

async function isAccepted(headers, method, operation, body, secret) {
  const timestamp = headers.get('x-vitrant-extension-timestamp') ?? ''
  const fresh = Math.abs(Date.now() - Date.parse(timestamp)) <= 300000
  const signed = verifyExtensionSignature(timestamp, body, secret, headers.get('x-vitrant-extension-signature') ?? '')
  const header = headers.get('x-vitrant-extension-call-signature') ?? ''
  const call = verifyExtensionCallSignature(header, { method, operation, body }, secret)
  return fresh && signed && call !== undefined && (await memory.remember(call.once, call.until))
}
```

### The body

Every call body names `siteId` and `locale`. It names `country` only when `locale` has a country part. The country is that part as ISO 3166-1 alpha-2 in capitals, such as `AT` for `de-at`. A locale with no country part, such as `de`, has no `country`. A script, as in `zh-hant`, and a region that is no country, as in `es-419`, are no country. The setting of the site for the country of dates and times does not change this. A record source call also names `source`, the id of the record source. An extension with one record source may ignore it. Answer names and values for that language and country.

### Deadlines

A call has a deadline. A call that is not answered in time fails.

Vitrant sends at most 8 calls at a time to one extension. The download of a thumbnail picture at the own address of the extension counts as a call. A call that waits longer than its deadline is not sent. It fails with the code `busy`. A `busy` call leaves no count, no failed-call row, and no change of state.

| Call | Deadline |
| --- | --- |
| The description | 5 seconds |
| `search` | 3 seconds |
| `get` for the admin | 5 seconds |
| `get` when a page renders | 2 seconds by default. The frontend sets it. |
| A form submission | 10 seconds |
| A picture for a thumbnail | 5 seconds, 5 MiB |

### The answer

- Answer 200 to 299 with a JSON body.
- An answer is 1 MiB at most. A bigger answer fails the call.
- A 3xx status fails the call. Vitrant does not follow a redirect. Enter the final address.
- To refuse a call, answer outside 200 to 299. You may add a sentence:

```json
{ "error": { "message": "<a sentence for the person who reads it>" } }
```

The admin shows your sentence under the name of the extension, so a person knows whose words they read. Vitrant trims it and cuts it at 300 characters. An answer without a sentence gets a sentence of Vitrant that names the extension and the status. A call that gets no answer (a deadline, a refused address, a network error) and a call that gets the status 502, 503, or 504 mark the extension as unreachable. Every other 5xx status is a failed call and does not. When the code of your own extension fails, answer 500. Leave 502, 503, and 504 to your proxy. See [The state of an extension](#the-state-of-an-extension).

### Where calls may go

Vitrant sends calls only to public addresses. These settings of the install decide the rest:

- Vitrant refuses an address with a literal private or local address when an administrator enters it. A host name that resolves to a private address is refused when the call goes out, and the outcome of the read says so.
- `VITRANT_WEBHOOK_ALLOW_PRIVATE=allow` lets calls reach a private network.
- `VITRANT_WEBHOOK_ALLOW_TARGETS` lists exact origins, such as `http://catalogue:4500`, that calls may reach on a private network.
- A link-local, reserved, or cloud metadata address is never allowed.
- A redirect is never followed.
- A call for a site goes to the internal address of that site when the address of the extension has the address of the site as its origin, such as a frontend that is its own extension. A call for another site of the extension and the read of the description go there only when `VITRANT_WEBHOOK_ALLOW_TARGETS` lists that internal address. Else they go to the address of the extension.

## Record source

Read this when the extension shows records of a system in blocks.

A record source shows records of your system in blocks. Vitrant stores the source, the id, and the name of a record at the time of picking. The values are read from your system when a page renders. Nothing of the record is copied into Vitrant. See [The values on a page](#the-values-on-a-page).

A source answers raw values. For a price it answers an amount and a currency code, such as `{ "amount": <number>, "currency": "<code>" }`. The frontend formats them for the country of the page.

### `search`

`POST <address>/record-source/search`. The picker of the admin uses it.

```json
{ "source": "<source-id>", "text": "<what the editor typed>", "siteId": "<site>", "locale": "<locale>", "country": "<country>", "limit": 10 }
```

`text` has 200 characters at most and may be empty. `limit` is a whole number from 1 to 50. Refuse a `search` with another `limit`: answer 422 and `{ "error": { "message": "<sentence>" } }`. `vitrant-extension check` sends a `limit` of 0 to test this. `source` is the id of the record source from the description. A call without `source` is valid and goes to the only source of an extension that has one. `country` is left out when there is none. The answer:

```json
{
  "items": [
    {
      "id": "<record id>",
      "title": "<title>",
      "subtitle": "<subtitle>",
      "image": { "url": "<address of a picture>", "alt": "<description of the picture>" }
    }
  ]
}
```

- `id` has 1 to 200 characters. `title` has 1 to 200. `subtitle` is optional, 200 at most. The picker shows the title with the subtitle and the picture. Vitrant keeps only the id and the name of a record. After a reload the field shows the title and the picture of a picked record only when `get` answers a [`previews`](#get) entry for it. Else it shows the stored name.
- `image` is optional. `url` is an absolute address or one relative to the address of the extension, 2048 characters at most. `alt` is optional, 200 at most.
- Answer `limit` items at most. Vitrant keeps the first `limit` items and drops an id that it has seen. An answer with more than 500 items fails as a whole, whatever `limit` is.
- One item that is not valid fails the answer. The admin names its position.

### Thumbnails

An extension does one thing for a picture: it answers `image: { url, alt? }` in a search item or in a preview of `get`. The API does the rest, with the same rules for both.

- `url` is an absolute `http:` or `https:` address, or one relative to the address of the extension. Vitrant reads a relative address as relative to the address with a `/` at its end. So `img/a.png` of an extension at `https://shop.example.com/vitrant` is `https://shop.example.com/vitrant/img/a.png`, and `/media/a.png` is `https://shop.example.com/media/a.png`. Any other scheme gives the item no picture. The item stays in the answer.
- The admin never sends an address. It asks for a thumbnail with a key that the API made for this answer. The key names the extension, the site, the address, and an expiry at most one hour ahead, rounded down to ten minutes, so the same picture keeps the same key for a while. The key is signed, not hidden: a person who may search can read the address in it. Put no secret in the address of a picture.
- The fetch goes through the same guard as a call: public addresses only, no redirect, a deadline of 5 seconds, and 5 MiB at most. An address at the own address of the extension, with the same origin and a path under its path, carries the signature of a call over an empty body, and a call signature of a `GET` with the operation `thumbnail`. Another address carries no signature. An extension can keep its pictures private by checking both.
- The bytes decide the type, not the content type of the answer. JPEG, PNG, WebP, AVIF, and GIF pass. SVG is refused, because it can carry script, and so is every other type.
- The API scales the picture to 96 pixels wide and answers WebP. It keeps the result for one hour from its fetch, in memory, by extension and address. The store holds at most 500 pictures and 32 MiB. A picture that fails is never kept and never fails the search. The picker shows its placeholder.

### Which extension answers a source

A site can have several extensions that list the same source id. The oldest switched-on extension that serves the site answers it. The others are hidden for that site. The next one takes over when the first is switched off.

### `get`

`POST <address>/record-source/get`. Vitrant reads the current values of records.

```json
{ "source": "<source-id>", "ids": ["<record id>"], "siteId": "<site>", "locale": "<locale>", "country": "<country>" }
```

`ids` holds 1 to 200 ids. The answer:

```json
{
  "items": {
    "<record id>": { "<value name>": "<value>" }
  },
  "maxAge": 60,
  "previews": {
    "<record id>": { "title": "<title>", "subtitle": "<subtitle>", "image": { "url": "<address of a picture>", "alt": "<description of the picture>" } }
  }
}
```

- The value of an item is any JSON object. Answer raw values, such as an amount and a currency code. Do not answer formatted text.
- Leave a record out of `items` when you no longer have it, or when you do not know the id. Vitrant then treats the record as missing. A page shows nothing for it.
- Vitrant ignores an item for an id that it did not ask for. It does this before any limit or check, so such an item never fails the answer.
- `maxAge` is optional. It is a whole number of seconds, zero or more. It says how long a page that shows these values may be kept in a cache. Vitrant takes the smallest value of the page.
- `previews` is optional. It maps a record id to `{ title, subtitle?, image? }`. A preview has the limits of a search item without `id`: `title` has 1 to 200 characters, `subtitle` is optional with 200 at most, and `image` is optional with `url` and `alt` as in [`search`](#search). Send previews so a picked record shows its picture and its second line in the admin after a reload. Without a preview the field shows only the stored name.
- A preview counts only for an id that Vitrant asked for and that `items` holds. Vitrant drops every other preview.
- A bad preview is dropped, and so is a `previews` that is not an object. The answer stays valid and the values stay. A page never fails for a preview.
- Only the admin reads `previews`. The render of a page ignores them. An extension that sends none works as before.
- `vitrant-extension check` names each dropped preview as a note on the check `get:<source>`, ten at most.

### The values on a page

A published page holds `{ source, id, label }` for each record and no value. The frontend reads the values when it renders the page. The API has no read route for the values of a record. The routes of the admin for records are for editors only.

A frontend reads the values of a standalone extension in one of two ways:

- **A JavaScript frontend** lists the source in its sources file with `httpSource({ url, secret, source })` of `@vitrant/core/server`. `url` is the address of the extension. `secret` is its signing secret. `source` is the id of the source in the extension. The name of the export is the id that the page stores, and it may differ from `source`. `httpSource()` signs each call as Vitrant does, sends it only to `url`, and follows no redirect. It ends `search` after 3 seconds and `get` after 2 seconds, unless the option `deadlineMs` is set. It splits a `get` of more than 200 ids into more calls. A call that fails gives a missing record. A source of `httpSource()` serves only the render of pages. The endpoint of the frontend does not list it and does not answer `search` or `get` for it, so the standalone extension stays the one that serves it in the admin. See [Which extension answers a source](#which-extension-answers-a-source).
- **A frontend that is not JavaScript** sends the call itself: `POST <address>/record-source/get` with the body of [`get`](#get). It signs the call with the signing secret of the extension, by the rules of [The signature](#the-signature) and [The call signature](#the-call-signature), and sends the five headers of [Calls and signatures](#calls-and-signatures). It reads `items` and `maxAge` from the answer. [delivery/records.md](./delivery/records.md#the-record-step) holds the rules of the render step, and the file `custom-adapter.md` of the package `@vitrant/devkit` says what an adapter wires.

The render step asks all sources of a page at the same time, 200 ids at most in one call. It waits the deadline of the frontend, 2000 milliseconds by default. A source that fails or is late gives a missing record. A page shows nothing for a missing record. The step caps how long the page may be cached: the smallest `maxAge` of the page, and 30 seconds when a source failed. A page that renders on request shows a new value at once. A prerendered page keeps the values of its build.

When records change, tell Vitrant. See [Writes](#writes).

## Form destination

Read this when the extension takes the submissions of a form.

An extension may list `form-destination` entries, each `{ id, label }`. The admin shows the label. A site manager picks one of them as the kind **Extension** under **Settings**, **Forms**. A form block then sends each submission to it.

### `form-destination/submit`

Vitrant sends `POST <address>/form-destination/submit` for each submission of a visitor, and for each **Send test** of a site manager. The body is JSON:

```json
{
  "siteId": "<site>",
  "locale": "<locale>",
  "country": "<country>",
  "destination": "<destination-id>",
  "form": { "id": "<form id>", "name": "<form name>" },
  "entry": "<entry id>",
  "path": "<path of the page>",
  "submittedAt": "<time, ISO 8601>",
  "test": true,
  "values": { "<field name>": "<what the visitor typed>" },
  "fields": [{ "name": "<field name>", "label": "<label>", "input": "<input kind>" }]
}
```

- `destination` is the `id` of the entry in your description.
- `locale` is the language of the visitor. `country` is present only when `locale` has a country part. See [The body](#the-body).
- `entry` is the id of the page that holds the form. Every submission of one page has the same `entry`, so `entry` does not identify a submission.
- `path` is the page of the form.
- `values` holds what the visitor typed, by field name. `fields` lists the fields of the form in order.
- `test` is present only when it is `true`. An extension must not store, send, or act on a call with `"test": true`. It answers as it would for a valid submission, or with a refusal that says what a real one needs. A visitor submission never carries `test`.
- A **Send test** call has the form `{ "id": "test", "name": "test" }`, the `entry` `test`, no `path`, and the two fields `name` and `email`. Its `values` hold the name and the email address of the person who selected **Send test**. Its `locale` is the default language of the site. A real submission has other fields, so answer a test call before your own checks of fields. Or refuse it with a sentence that says what a real submission needs.
- Vitrant stores nothing of the submission. The extension is its only holder. A call to an extension in development waits in the database until the process fetches it, with its body sealed.

Answer within 10 seconds, with a status of 200 to 299 and a JSON object:

```json
{ "message": "<a sentence for the visitor>" }
```

- Every status from 200 to 299 means that the extension took the submission, so Vitrant never reports it as failed. Otherwise the visitor would send it again and the extension would store it twice.
- `message` is optional. It is plain text of 1 to 300 characters after trimming. The form block shows it in place of its own success sentence. A longer `message` is cut at 300 characters.
- `{}`, an answer with no body, an answer that is not a JSON object, and a `message` that is not text are all a delivery. The block then shows its own sentence. For **Send test**, such an answer reads as a test that was sent. The log of Vitrant gets one line with the name of the extension and the fault, never a value of the visitor. `vitrant-extension check` still fails these answers, so you see the fault before a visitor sends anything.
- Only `form-destination/submit` takes an answer with no body. Every other call needs a body.
- Write the sentence in the language of `locale`. The sentence is one language for every visitor of the call.
- An extension that checks the call signature, as [The call signature](#the-call-signature) says, accepts each call once, so it gets each submission once. A visitor who sends the form again makes a new call with a new `submittedAt`.

To refuse a submission, answer 400, 409, or 422 with a sentence that a visitor can act on:

```json
{ "error": { "message": "<what the visitor must change>" } }
```

- Vitrant shows this sentence to the visitor in place of the failure sentence of the form block. It shows the sentence as plain text and cuts it at 300 characters. It never adds anything of its own.
- Only these three statuses reach the visitor as a refusal. A 401 or a 403 is the signature refusal of an extension that does not know the secret, and a 404 is a wrong path. A visitor cannot act on them.
- Every other status fails the submission: a 4xx without a sentence, a 5xx, a deadline, a refused address, a redirect, and a network error. The visitor sees "The message could not be sent. Try again in a moment." Nothing tries again. When your own code fails, answer 500. A 502, 503, or 504 status is for your proxy, and Vitrant reads it as a lost connection.
- A refusal is a correct answer. It does not count as a failed call, and it does not mark the extension as unreachable.
- A switched-off extension, a removed extension, and an extension that no longer serves the site get no call. The submission fails for the visitor.

To test by hand, send a signed call with `"test": true` and fake values:

```sh
curl -X POST "<address>/form-destination/submit" \
  -H 'content-type: application/json' \
  -H "x-vitrant-extension-timestamp: $TIMESTAMP" \
  -H "x-vitrant-extension-signature: $SIGNATURE" \
  -H "x-vitrant-extension-call-signature: t=$TIMESTAMP,n=$ONCE,v1=$CALL_SIGNATURE" \
  -d '{"siteId":"<site>","locale":"<locale>","destination":"<destination-id>","form":{"id":"<form id>","name":"<form name>"},"entry":"<entry id>","path":"<path>","submittedAt":"<time>","test":true,"values":{},"fields":[]}'
```

How a frontend shows the sentence is in [Forms](./delivery/forms.md#forms).

## Events

Read this when the extension must learn what happens in Vitrant.

An extension that names events in its description gets a webhook subscription for each site that it serves. Vitrant sends each event with `POST <address>/events`.

The payload and the headers are those of a webhook delivery: `x-vitrant-event`, `x-vitrant-delivery`, `x-vitrant-timestamp`, and `x-vitrant-signature`. These names differ from the headers of a call, which start with `x-vitrant-extension-`.

Vitrant signs each delivery with the signing secret of the extension. It is the same secret as for a call, not a secret of a webhook that someone made. The timestamp is ISO 8601, as in a call. The signature is `sha256=` and the hex HMAC-SHA256 over the timestamp, a dot, and the raw body. A delivery carries one signature, also during the ten minutes of a new secret. Verify it as you verify a call, with the delivery headers. Answer 200 to 299. A delivery that fails is tried again as for any webhook. Use `x-vitrant-delivery` to recognise a delivery that you already handled.

The body is JSON. Every body has `event`, `deliveryId`, `siteId`, and `occurredAt`. A body may have `correlationId`. An event that names pages has `paths`, a list of `{ path, locale? }`, and may have `locales`. [delivery/modes-and-caching.md](./delivery/modes-and-caching.md#what-vitrant-sends) lists them for each event. A body can have other keys. Ignore each key that you do not know.

`entry.published` and `entry.unpublished` name the page with these keys:

| Key | `entry.published` | `entry.unpublished` | What it holds |
| --- | --- | --- | --- |
| `entryId` | Always | Always | The id of the page. A publish of several pages sends one event for each page. |
| `version` | Always | Never | The version of the page that is live after the publish, a text such as `1.2`. |
| `locale` | Always, except from a launch | Always, except from a launch | The language of the page. |
| `jobId` | Always | Only from a launch | The id of the job that sent the event. |
| `requestedBy` | Left out when nobody asked for the publish, as for a republish after a new version of a file | Always | The id of the person who asked. A scheduled change has the value `scheduler`. |
| `launchId` | Only from a launch | Only from a launch | The id of the launch. |

The event `site.republished` names no page and has no `entryId`. A background job sends it once for each site, when it has published pages again after a model change. It holds `stopped: true` when a person stopped that job. An extension gets it only when its description lists it, and a plain webhook gets it only when it lists it too. The name `entry.published` does not bring it.

Vitrant subscribes only to names that it sends. The outcome of the check lists the other names as skipped. It does not subscribe to `webhook.test`. A switched-off extension, an extension with no secret, and an extension in development get no subscription. An extension that drops a name from its description loses the subscription at the next check. An administrator changes the subscription under **Settings**, **Extensions**, never as a plain webhook.

The event `site.records-changed` is the answer of Vitrant to a call of your extension. See [Writes](#writes).

## Writes

Read this when the extension changes content or tells Vitrant that records changed.

An extension changes content with its own token, as a bearer token on the write surface of the API. The write surface is the routes under `<address of Vitrant>/api/v1/write`.

- The token starts with `vxt_`, then 32 random bytes in base64url. An administrator makes it under **Settings**, **Extensions**. It is shown one time. Vitrant keeps only a hash and the last four characters.
- The token has a role and scopes. They decide what the extension may do, as they do for an account. The role is `editor`, `author`, or `viewer`, never `administrator`. The scopes name only sites that the extension serves, and they lie inside the reach of the administrator who made the token.
- A replaced token stays valid for ten more minutes, so the extension can switch over. This holds only when the role and the scopes of the new token stay the same. Otherwise the old token stops at once.
- Every change is an operation. It is versioned, and a person can undo it.
- The audit log and the version history name the extension as the one who made the change.

### Change a page

The token acts as an account with its role and its scopes. A viewer reads. An author reads and saves drafts. An editor also publishes. A request outside the role or the scopes of the token gets 403 `forbidden`. To change a page, do these steps:

1. Find the page. `GET /api/v1/write/sites/<site-id>/entries` answers `{ "entries": [...] }`. Each entry has `id`, `title`, `locale`, `template`, and `version`, and `path` when the entry has one. The query `locale` and the query `kind` narrow the list.
2. Read the page. `GET /api/v1/write/entries/<id>` answers `{ "entry": { ... } }` and more. Keep `entry.version`.
3. Save a draft. `PUT /api/v1/write/entries/<id>/draft` takes `{ "root": [...], "properties": { ... }, "baseVersion": "<version>" }`. `root` is the whole list of top-level blocks, and `properties` is the whole set of entry properties. Send one of them or both. A part that you leave out stays as it is. `baseVersion` is the `version` that you read. The answer is 200 with `{ entry, version, changed, operations }`. It also has `replaced` or `lost` when your change and an unsaved change of an editor could not both stay. See [import.md](./import.md#update-an-entry).
4. Publish the draft. `POST /api/v1/write/entries/<id>/publish` takes a body of `{}`. The answer is 202. The publish runs as a job, so the page is not live yet when the answer comes. The answer holds `entry` and `job`.

A `baseVersion` that is not the version of the draft gets 409 `version-conflict`. Read the page again, apply your change to what you read, and send it again. A body with no `root` and no `properties`, and a `root` that does not parse, get 400 `invalid-body`. A block or a property that you leave out of a part is removed, so build `root` and `properties` from what you read in step 2. With `baseVersion`, what an editor typed and did not save yet stays. Without it, the call replaces the whole draft.

A body field that a call does not take gets 400 `unknown-field`. A property that the template does not declare and the page does not hold gets 422 `unknown-property`, and a value that does not fit its field gets 422 `invalid-property`. To create entries with all their fields, read [import.md](./import.md).

To tell Vitrant that records of a source changed, call `POST <address of Vitrant>/api/v1/intake/sites/<site-id>/records-changed` with the token as a bearer token and this body:

```json
{ "source": "<source-id>", "ids": ["<record id>"] }
```

`source` has 1 to 64 characters. `ids` holds 1 to 200 ids of 1 to 200 characters each. The answer is `{ "pages": <number> }`, the number of live pages that show one of the records and that the token may read. The token needs no role for this call. It must belong to the extension that answers the source on that site. Vitrant then sends the event `site.records-changed` to each subscription of the site that lists it, and a frontend drops the cached pages that show the records. An extension may list `site.records-changed` in its description for its own use. A frontend that wants the event lists it in its own webhook.

Call it for each batch of changes. Send at most 200 ids in one call, and send more ids in more calls. Repeated ids count once.

The call has four refusals. Read the status of each answer:

| Status and code | Meaning | What the extension does |
| --- | --- | --- |
| 401 `invalid-token` | One answer for every reason: an unknown token, a switched-off extension, a site that does not exist, a site the extension does not serve, or a site outside the scopes of the token | Check the token, the site id, and the state of the extension. Do not retry in a loop |
| 409 `site-archived` | The site is archived | Stop the calls for this site until an administrator restores it |
| 422 `invalid-records` | The body is not valid | Fix the body. It needs `source` and 1 to 200 `ids` |
| 403 `source-not-yours` | The extension does not answer this source on this site. A source that nobody offers gets the same answer | Check the source id and which extension answers it. See [Which extension answers a source](#which-extension-answers-a-source) |

## The state of an extension

Read this when you explain to a user what an administrator sees.

| State | Meaning |
| --- | --- |
| Connected | The last call worked. |
| Unreachable since a time | A call got no answer, or got the status 502, 503, or 504. Vitrant keeps the time of the first such call, and the status of the newest one. The body of the answer does not change this, so an own sentence of the extension does not either. A call that gets any other answer clears it, a failed one too, because the extension answered. A call that Vitrant did not send, such as a `busy` call, changes nothing. |
| Switched off | A person switched it off. Vitrant makes no call to it. |
| In development, running | A process holds the development connection. |
| In development, not running | No process held the connection for 35 seconds. A call fails at once. |

A failed call that is not a failure of transport, for example a 500 status, counts in the failed calls of the hour and gets a row. It does not mark the extension as unreachable.

The admin follows the state. For the state unreachable, the list shows "Unreachable since" and a time, also when the extension wrote its own sentence. When the last check was made at or after that time and got the status 502, 503, or 504, the list shows "Answered with status 503", with no time, because the time comes from the calls and the status from the check. Otherwise, when the newest failed call got a status, the list shows "Answered with status 503 since a time". A newest call that got no answer has no status, and keeps "Unreachable since". The details show the result "Not reached" for the outcome `unreachable` with no status, and "Answered with status 503" with one, and show the own sentence of the extension under its name. For the outcome `error`, the list and the details show "Answered with an error". The two marks have different icons. When the last check passed or is missing, the details start with the same "Unreachable since" mark and one sentence: the newest failed call since that time, such as "Search films failed. Film catalog answered with status 503.", or "Vitrant could not reach Film catalog." when no failed call is held. The advice of an unreachable check follows.

Vitrant keeps the newest 20 failed calls of each extension for two days. An administrator reads them in the extension. A row holds the time, the call, the source id, the status of the answer (none when no answer came), the failure, and a sentence. The sentence is the sentence of Vitrant, or the own words of the extension. The row of a failed form call never holds your sentence, because it may quote a submission. It reads `<name> answered with status <n>.` A row never holds the technical cause, a signature, or a part of the request body but the source id. Removing the extension removes the rows.

A secret and a token are shown one time and never again. An extension that came in with an import has no secret, and Vitrant makes no call to it until an administrator makes a new one.

## Develop and check

Read this when you build the extension or test it.

An extension in development connects outward to the API. It needs no public address and no tunnel. Vitrant puts each call in a table, with its body sealed, and removes it when the answer comes or the deadline passes. The extension fetches the calls and posts each answer back. A call of the development connection carries no signature header, because the development key authenticates the connection.

The package `@vitrant/devkit` has the command `vitrant-extension`. Both commands need Node 24.24.0 or later.

### `vitrant-extension dev`

An administrator makes a development key under **Settings**, **Extensions**. The key starts with `vxd_` and is shown one time. Then run:

```sh
export VITRANT_DEVELOPMENT_KEY=vxd_...
vitrant-extension dev --api <address of Vitrant> --target http://localhost:4500
```

The command holds the development connection and passes each call of Vitrant to your local server.

- The options are `--api`, `--key`, `--target`, and `--secret`. `--api` is required. The key comes from `VITRANT_DEVELOPMENT_KEY` or `--key`. A key on the command line shows in the list of processes, so prefer the variable. `--target` is `http://localhost:4500` when you give none.
- `GET` of the description goes to the target. `search` and `get` go to `POST <target>/record-source/<operation>`. A form submission goes to `POST <target>/form-destination/submit` with a deadline of 10 seconds. The command passes a refusal of the target with its status and its sentence. A picture is fetched from your machine, relative to the target.
- With `VITRANT_EXTENSION_SECRET` or `--secret`, each call to the target is signed as Vitrant signs it, with both signatures and a new one-time value. Without a secret, calls are not signed. The first line says which.
- The command waits until the target answers a valid description. It reads the description again every 2 seconds and announces it when it changed. A target that restarts is read again with no step by you.
- The first line shows the last four characters of the key. The command writes no other part of the key, no secret, and nothing a visitor typed.
- The command exits 2 for wrong arguments: a missing `--api`, an address that is not valid, no key (neither the variable nor `--key`), or a key that does not start with `vxd_`.
- A development extension gets no record call for a source id when an older switched-on extension serves the same id on that site. See [Which extension answers a source](#which-extension-answers-a-source). Switch off the connected extension while you develop, or your development extension gets no call for that source.
- Ctrl+C closes the connection and exits 0. The command exits 1 when the API ends the connection, for example when it refuses the key.

An extension in development that has not run for 30 days is removed with its key.

### `vitrant-extension check`

```sh
export VITRANT_EXTENSION_SECRET=...
vitrant-extension check <address of the extension>
```

The command tests an address against contract 1 and needs no Vitrant. It prints one line per check and a last line with the counts. The secret is required, because the command cannot test signed calls without it. The secret comes from `VITRANT_EXTENSION_SECRET` or `--secret`. Vitrant makes the signing secret only when an administrator connects the extension, so before the first connect there is none. Make a test secret yourself, and give it to your extension and to the command. After the connect, replace it in both with the secret that Vitrant shows. The address must be an `http:` or `https:` address with no user, no password, no query, and no fragment. The command refuses any other address. It exits 0 only when no check failed, 1 when a check failed or the secret is missing, and 2 for wrong arguments. Run it until it exits 0, before you connect the extension.

| Check | What it proves |
| --- | --- |
| `description` | A signed `GET` answers within 5 seconds with a valid description. A 3xx status fails. An answer over 1 MiB fails. |
| `refusals` | A wrong signature, a time an hour old, and a missing signature header get the same status and the same body. |
| `two-signatures` | A header with two signatures is accepted when one matches, in both orders. A header with three is refused. |
| `call-signature` | A call without the call signature header, with a call signature of a wrong secret, and with a call signature of another operation are all refused. |
| `replays` | A signed call is accepted once. The same call, with the same time and one-time value, sent a second time is refused. |
| `search:<source>` | `search` answers within 3 seconds for the limits 50 and 1, with valid items. A list longer than the limit is a note. |
| `get:<source>` | `get` answers within 5 seconds, leaves out an id that does not exist, and has valid values and `maxAge`. Each dropped preview is a note (10 at most). |
| `thumbnails:<source>` | Each picture that an item names (five at most) arrives within 5 seconds and 5 MiB as JPEG, PNG, WebP, AVIF, or GIF. |
| `form-destination:<id>` | One signed call with `"test": true` and fake values answers within 10 seconds. A 2xx with a valid answer passes. A 400, 409, or 422 with `{ "error": { "message": "..." } }` passes. A refusal without a sentence, any other status, an answer that is not JSON, and a `message` that is not text or is over 300 characters fail. A 2xx without `message` is a note. |
| `form-destination` | A note that the command cannot know whether the extension honors `"test": true`. Check it yourself. The command never sends a real submission. |
| `error-body` | A `search` call with `limit` 0 is not valid, and the extension must refuse it with a status outside 200 to 299 and `{ "error": { "message": "..." } }`. A refusal without a sentence is a note, and so is an answer of 200 to 299. |

The command follows no redirect. No finding holds the secret.

To connect the finished extension, give the administrator its public address and the sites it serves. An extension serves at most 200 sites. The administrator connects it under **Settings**, **Extensions**, and gives you the signing secret. Put the secret in the environment of the extension, then select **Check again**.

## Security duties

Read this before you ship the extension.

- Keep the signing secret and the `vxt_` token on the server of the extension. Never put them in a browser, in a repository, or in a log.
- Verify every call before you parse the body or act on it. Refuse a call with one answer for every reason: the same status and the same body. Do not tell the caller which check failed.
- Check the timestamp, the signature, and the call signature. Remember each one-time value for 5 minutes after its time, and refuse a call with a value that you remember. Do not use `x-vitrant-extension-call` to trust a call.
- Never log a secret, a token, or what a visitor typed.
- Treat a call with `"test": true` as a test. Never store it or act on it.
- Answer a refusal sentence only with text that a person may read. A visitor reads the sentence of a form destination.
- Put no secret in the address of a picture. Check the signature when a picture must stay private.
- Write sentences for visitors as plain text. Vitrant shows them as plain text.

## Limits and what is not available yet

Read this when a user asks for something that the contract does not give.

- Contract 1 grows only by additions. Ignore a field that you do not know, and Vitrant ignores a field that it does not know.
- A failed answer never blocks a save, a publish, or a page.
- The size of an answer is 1 MiB at most. A description lists 64 entries of a capability at most.
- Extension features are not available on sites of the theme library for now.
- A frontend with no server (a static export) has no endpoint, so it has no record source and no form destination. Use a standalone extension or a webhook destination.

### A frontend as an extension

A frontend that defines sources with `defineSource()` or form destinations with `defineFormDestination()` is an extension. Its adapter mounts one endpoint, `/_vitrant/extension`, with `extensionHandler({ sources, formDestinations, secret, name })`. Both kinds come from the sources file of the frontend. The name of an export is the id. An administrator connects its address like any other extension. The same sources feed the render step in the same process, so a page makes no HTTP call to read its own sources. See [Record sources](./delivery/records.md#record-sources) and [A form destination of the frontend](./delivery/records.md#a-form-destination-of-the-frontend).

- `GET /_vitrant/extension` answers the description with one record source for each key of `sources` and one form destination for each key of `formDestinations`.
- `extensionHandler()` refuses a source key or a destination key that breaks the id rule when it starts. It also throws at start for an empty secret, so never pass it one. A server with no secret never builds the handler. `VITRANT_EXTENSION_SECRET` is then unset or empty, as `extensionSecretOf()` reads it. Every request to `/_vitrant/extension` and the paths below it gets 404 with an empty body and `cache-control: no-store`. The server writes one log line, once for the process, that names `VITRANT_EXTENSION_SECRET`.
- A frontend with one source needs no `source` in the call. A frontend with several sources answers 422 to a call without `source`, and 404 to a source id that it does not have.
- The handler checks the timestamp, the signature, and the call signature, and it accepts a header with two signatures. It remembers each one-time value in the process with `createExtensionCallMemory()`. A frontend on several instances passes the option `callMemory`, an object with `remember(once, until)` that all instances share, so a call that one instance accepted fails on the others. `remember` answers `true` for a new value, or a promise of it. A memory that throws refuses the call.
- `extensionAnswerer()` answers the operations and checks no header. An endpoint of your own that uses it first checks both signatures and the one-time value, as [The call signature](#the-call-signature) says.
- Every refusal has one answer: the status 401 and one fixed body. A wrong method, a wrong path, a body over 256 KiB, a stale timestamp, a missing header, a wrong signature, a wrong call signature, and a call that was already accepted all get it.
- A source that throws, and a source that gives an answer that is not valid, give the status 500 and a sentence that names the source. The text of the error never leaves the process. The handler never answers 502, 503, or 504 for its own code.
- A form call names `destination`. The handler answers 404 to an id that it does not have, and 500 to a body that is not a valid submission. `submit` returns `{ message }` or nothing, and the handler answers 200. `submit` returns `{ refusal }` with a sentence, and the handler answers 422 with that sentence, cut at 300 characters. A refusal with no sentence and a `submit` that throws give 500. The handler never answers 400, 409, or 422 for a fault of the call, because Vitrant shows the sentence of those statuses to the visitor.
- The text of a thrown error and the values of the visitor never leave the process.

## Examples

Read this when you want to see the shape of an extension.

**Example only.** These examples show the shape of an extension, not a starting point. When a user asks for an extension, build what the user describes: take the system, the capabilities, the ids, the labels, the fields, the sentences, the events, and the rules from the user and from their system. Never copy an id, a label, a field, a sentence, an address, or a rule from an example, and never add a capability that the user did not ask for.

### A record source with live values

**Example only.** One capability: a record source. It answers `search` and `get`.

```ts
// Example only. Every name here comes from an imaginary system.
const description = {
  contract: 1,
  name: 'Example catalogue',
  capabilities: { 'record-source': [{ id: 'items', label: { one: 'item', other: 'items' } }] },
}

async function recordSource(operation: string, body: any) {
  if (operation === 'search') {
    const rows = await catalogue.find(body.text, body.limit, body.locale)
    return { items: rows.map((row) => ({ id: row.id, title: row.name, image: { url: row.picture } })) }
  }
  const rows = await catalogue.byIds(body.ids, body.country)
  return {
    items: Object.fromEntries(rows.map((row) => [row.id, { name: row.name, price: { amount: row.cents, currency: row.currency } }])),
    maxAge: 60,
  }
}
```

The ids that the system does not know are left out. The price is an amount and a currency code.

### A form destination that refuses with its own sentence

**Example only.** One capability: a form destination. It refuses a submission and gives a reason.

```ts
// Example only. The rule comes from an imaginary user. The user also gives each sentence in each language of the site.
async function submit(body: any) {
  const text = sentences(body.locale) // the sentences of the user, found by the language of the visitor
  if (body.test) {
    return { status: 200, json: { message: text.testReceived } }
  }
  if (!rulesAllow(body.values)) {
    return { status: 422, json: { error: { message: text.notAllowed } } }
  }
  await store(body)
  return { status: 200, json: { message: text.saved } }
}
```

A test call stores nothing. The code that receives the call checked both signatures and the one-time value first, so `submit` gets each call once. The refusal uses the status 422 with a sentence for the visitor, in the language of `body.locale`.

### An extension with events only

**Example only.** No record source and no form destination. It listens to one event.

```ts
// Example only. The event and the action come from an imaginary user.
const description = { contract: 1, name: 'Example listener', events: ['entry.published'] }

async function events(request: Request) {
  const raw = await request.text() // read the body one time, as text
  if (!verifyDelivery(request.headers, raw)) { // the signature covers the raw body
    return new Response('{"error":{"message":"The call was refused."}}', { status: 401 })
  }
  const delivered = request.headers.get('x-vitrant-delivery')
  if (!(await seen(delivered))) {
    await handleEvent(request.headers.get('x-vitrant-event'), JSON.parse(raw))
  }
  return new Response('{}', { status: 200 })
}
```

It reads the raw body one time, verifies the delivery with it, skips a delivery that it handled, and answers 200.

### An extension that writes with its token

**Example only.** It changes content with its own token and tells Vitrant that records changed.

```ts
// Example only. The source and the ids come from an imaginary system.
async function afterImport(siteId: string, changedIds: string[]) {
  for (let start = 0; start < changedIds.length; start += 200) { // at most 200 ids in a call
    const answer = await fetch(`${API}/api/v1/intake/sites/${siteId}/records-changed`, {
      method: 'POST',
      headers: { authorization: `Bearer ${process.env.VITRANT_EXTENSION_TOKEN}`, 'content-type': 'application/json' },
      body: JSON.stringify({ source: 'items', ids: changedIds.slice(start, start + 200) }),
    })
    if (!answer.ok) {
      throw new Error(`records-changed failed with status ${answer.status}`) // 401, 403, 409, 422: see the table
    }
  }
}
```

The ids go out in batches of 200, and a status outside 200 to 299 is an error. The token comes from the environment and is never logged.

### A frontend whose own sources are the extension

**Example only.** No second service. The frontend defines a source and its adapter serves it.

```ts
// Example only. The source reads an imaginary system.
import { defineSource } from '@vitrant/core/server'

export const items = defineSource<{ name: string }>({
  label: { one: 'item', other: 'items' },
  search: async (text, context) => (await catalogue.find(text, context.locale)).map((row) => ({ id: row.id, title: row.name })),
  get: async (ids, context) => ({ items: await catalogue.valuesOf(ids, context.country), maxAge: 60 }),
})
```

The export name `items` is the source id. It follows the id rule. The adapter mounts `/_vitrant/extension`, and the administrator connects the address of the frontend.
