# Delivery: forms

This file is one of the topic files of the delivery docs: how a frontend reads published content and serves it. It is the same for every framework. Read [overview.md](../overview.md) and [content-model.md](../content-model.md) before this file. [llms.txt](../../llms.txt) says when to read each file.

## Contents

- [Forms](#forms)

## Forms

Read this when your site has a contact form or a newsletter signup.

### Block types Vitrant knows

The API reads the form from the published page. It finds it by these names, so use them exactly:

| Name | Meaning |
| --- | --- |
| Block type `form` | A form with `name`, `destination`, and the slot `fields` |
| Field type `form-input` | A typed input on any block inside a form |
| Legacy block type `form-field` | One field in that slot, with `name`, `kind`, `label`, `required`, `options` |
| Block type `newsletter` | One required field `email`, with `destination`, `name?`, `emailLabel?` |
| Field type `form-destination` | The property `destination` that offers the destinations of the site |

For a legacy block, `kind` is `text`, `email`, `tel`, `textarea`, `select`, or `checkbox`. A field name is a lower case letter, then lower case letters, digits, `-`, or `_`, at most 64 characters, and never `website`. A form name is a lower case letter, then lower case letters, digits, or `-`. `options` of a select is one option per line (`optionsOf()` splits it). A field with a bad name or kind is left out, and of two fields with one name the first counts.

`buildFormDefinition(node, id)` of `@vitrant/core` returns the definition the API checks: `{ id, name, destination, fields, repeats? }`. A field is `{ name, label, kind, required, input?, options?, links? }`. `input` is missing for a legacy block. `kind` of a `radio` input is `select`. `firstOfEachName(items, nameOf)` gives `{ kept, repeats }`. Draw the same fields. Check `repeats` in edit mode and tell the editor.

### What publish writes into a form

Publish reads the inputs of each `form` block and writes them into its prop `_form`: `{ version: 1, fields, repeats }`. A `newsletter` block gets no `_form`. The API and `buildFormDefinition()` read `_form`. Never write it and never change it.

- `fields` holds the inputs that a visitor can answer, in the order of the page, also those in layout blocks. An input that is not complete or not valid, and an input without a valid name, is not in `fields`. A visitor does not see it, and the API does not check it.
- Of two inputs with one name, the first one counts. The other one goes into `repeats`, and its block gets the prop `_formRepeated`, a list of keys. `formInputOf(node, key)` answers `undefined` for such a key, so draw nothing for a visitor. In edit mode, tell the editor.
- A page that was published before `_form` existed has no `_form`. A `_form` that does not parse counts as missing. In both cases the API reads the legacy `form-field` blocks of the slot `fields`.
- A publish stops on `input-outside-form` and `nested-form`. Vitrant looks at the nearest `form` or `newsletter` block above a block. A block with a `form-input` field must have a `form` there, so a `newsletter` between the field and the `form` does not count. A `form` block must not have a `form` there. Both codes are errors when Vitrant publishes the page itself: a publish by a person, a scheduled publish, a launch, a republish of the page, a republish after a model change, and a publish that carries a `reason`, such as a new file. They are only warnings in a draft render, a launch preview, a render of a menu or of the settings, and a render of another page that a publish makes necessary. A republish of the whole site and the refresh after an unpublish give warnings too. A page that a republish after a model change cannot render keeps its live version, and the report of the job lists it with the sentence. Settings, Frontends and manifests links that report.

[What publish does with a form](../content-model.md#what-publish-does-with-a-form) lists each key of a field, the walk, and the sentences of the two placement problems.

### Read the form

Read a published form with `formDefinitionOf(node)`. Use `formInputOf(node, key)` to read one control. Use `formInputAttributes(input, id, invalid)` to connect its label, help, and error. All three are exports of `@vitrant/core`. A form reads controls inside layout blocks too, so draw each control where its block stands. The first field of each name counts.

### Draw the form

- Give each input the field `name` as its `name` attribute, and a visible label.
- Add a text input named `website` that people do not see and screen readers skip. It is the honeypot.
- Set `required` and the type from the definition.
- Remember the time when the form appeared (`startedAt`, milliseconds since 1970).
- On a `select`, add an empty first option.
- For a field without a name, draw nothing outside edit mode, because the API drops its answer. In edit mode, show a notice that the field has no **Field name**. Never invent a name, such as the node id.

### Send it

```ts
import { readFormValues, submitVitrantForm } from '@vitrant/core'

export async function send(appBase: string, form: HTMLFormElement, formId: string, locale: string, path: string, site: string, startedAt: number) {
  return submitVitrantForm(`${appBase.replace(/\/+$/, '')}/_vitrant/forms`, {
    site,
    locale,
    path,
    form: formId,
    values: readFormValues(form),
    startedAt,
  })
}
```

Each frontend package has a helper that calls `submitVitrantForm()` for a form block and fills `site`, `locale`, and `path` from the block context. Its Forms section in the render file of your stack names it. Call `submitVitrantForm()` yourself for a form in a menu.

| Payload key | Value |
| --- | --- |
| `site` | The site id. The relay sets it again. |
| `locale` | The language of the page |
| `path` | The content path of the page, such as `/contact`. Not the address of the visitor: a page in a second language can have the address `/de/contact` (an example) and the content path `/contact`. The address answers `form-not-found`. |
| `menu?` | The menu key, for a form in a menu such as a footer signup |
| `form` | The `occurrenceId` of the form block |
| `values` | From `readFormValues()`. Checkboxes are booleans. The honeypot goes along. |
| `startedAt` | The time when the form appeared |

Use the relay URL below your app base. Never post from the browser to the Vitrant API.

`submitVitrantForm(endpoint, payload, fetch?)` returns `{ ok: true, message? }` or `{ ok: false, code, message, issues, refusal? }`. `issues` is `{ field, code, message, max? }[]` with the codes `required`, `too-long`, `invalid-email`, `invalid-phone`, and `invalid-option`. Show each issue at its field, move focus to the first one, and show one sentence for the whole form. The theme library uses a linked error summary instead. The summary lists every issue, and each issue links to its field. The issue also shows at its field.

Vitrant writes the `message` of an issue in English and German only. A page in another language gets the English text. The `message` of the whole form is always English. `SUBMISSION_MESSAGE_LANGUAGES` of `@vitrant/core` lists the languages of the issue messages. So show your own words for each `code`, in every language of the site, and use `message` only for a code that your words do not have:

```ts
import type { SubmissionIssue } from '@vitrant/core'

export type IssueWords = Readonly<Record<SubmissionIssue['code'], (issue: SubmissionIssue) => string>>

export function issueTextOf(issue: SubmissionIssue, words: IssueWords): string {
  return words[issue.code]?.(issue) ?? issue.message
}

export const ENGLISH_ISSUES: IssueWords = {
  required: () => 'Fill in this field.',
  'too-long': (issue) => `Use ${issue.max} characters or fewer.`,
  'invalid-email': () => 'Enter an email address.',
  'invalid-phone': () => 'Enter a phone number.',
  'invalid-option': () => 'Choose one of the options.',
}
```

`ENGLISH_ISSUES` is an example. Keep one such object per language, next to [your own words](./languages-countries.md#the-words-your-own-code-writes). For the whole form, pick your sentence by the `code` of the table below. `too-fast` and `rate-limited` ask the visitor to wait.

| `code` | Status | `message` | Cause and fix |
| --- | --- | --- | --- |
| `network` | none | `The message could not be sent. Check the connection and try again.` | No connection. |
| `http-N` | N | `The message could not be sent.` | The answer was not a Vitrant error. Check the relay. |
| `invalid-json` | 400 | `Send the submission as JSON.` | Bad body. |
| `invalid-submission` | 400 | `The submission is not valid.` | A payload key is wrong or extra. |
| `too-fast` | 400 | `The form was sent too quickly. Wait a moment and send it again.` | Sent before the minimum fill time (3 seconds by default), or `startedAt` is missing. |
| `feature-disabled` | 404 | `Forms are disabled on this install.` | The operator switched forms off. |
| `unknown-locale` | 404 | `Site "x" does not serve the locale "y".` | Wrong language. |
| `site-not-found` | 404 | `Site "x" does not exist.` | Wrong site id. |
| `site-offline` | 410 | `Site "x" is offline. Its content is kept, and it serves no page.` | The site is offline. |
| `form-not-found` | 404 | `The form is not published.` | The page or the menu with the form is not published, or `form` or `path` is wrong. |
| `site-archived` | 410 | `Site "x" is archived and takes no form submissions.` | The site is archived. |
| `too-large` | 413 | `The submission is too large.` | More than 64 KiB. |
| `invalid-values` | 422 | `Some fields need attention.` | Read `issues`. |
| `destination-refused` | 422 | The sentence of the extension | An extension that runs the form destination refused the submission. `refusal` of the result holds the sentence. It is plain text for the visitor. |
| `rate-limited` | 429 | `Too many submissions. Wait a minute and send it again.` | More than 5 per minute and address by default. |
| `delivery-failed` | 502 | `The message could not be sent. Try again in a moment.` | The email, the webhook, or the extension failed. |
| `destination-missing` | 503 | `This form has no destination yet, so it cannot be sent.` | An administrator adds the destination. |

A filled honeypot answers success and sends nothing.

A form destination that an extension runs can add a sentence for the visitor. A sent form then has `message`, up to 300 characters of plain text, in the language of the page. A refused form has `code` `destination-refused` and the same kind of sentence as `refusal`, with no `issues`. Follow these rules:

- Show `message` in place of your own thank-you sentence when it is set, and `refusal` in place of your own failure sentence when it is set.
- Draw both as plain text. Never insert them as HTML.
- Keep your own sentence for a result without them. A destination of the kind email or webhook sends neither, and an older API sends no `message`.
- Do not show `message` of any other failure. It is Vitrant's sentence in English.

### The relay

An integration serves `POST /_vitrant/forms`. It forces the site of the frontend onto the submission and sends it to `POST /api/v1/read/forms` of the API (`FORM_SUBMIT_PATH`). `formRelayOf({ raw, siteId, declaredLength? })` returns `{ ok: true, body }` or the 413 and 400 answers above. The relay passes the address of the visitor on, so the rate limit counts per visitor. Behind a proxy of your own, set `VITRANT_TRUST_PROXY=true`.

### Destinations

An administrator adds destinations under **Forms** of the site settings with **Add destination**: an email (recipients and subject), a webhook (URL and secret), or an extension, which can be your own frontend (see [A form destination of the frontend](./records.md#a-form-destination-of-the-frontend)) or a service in any language (see [extensions.md](../extensions.md#form-destination)). **Spam limits** hold **Minimum fill time** and **Submissions per minute**. Email needs `VITRANT_SMTP_URL` on Vitrant. Without it, the admin shows a notice about the missing mail relay, only for a destination of the kind Email. Vitrant stores no submission.

### The message of a destination

Vitrant sends one message for each valid submission, to the destination that the form names. It sends it once. It sends nothing for a submission that fails the checks.

**Webhook.** Vitrant sends a `POST` with a JSON body and a time limit of 10 seconds. Answer with a 2xx status. Any other answer, and no answer, make the send fail, and the visitor gets `delivery-failed`. Vitrant does not try again. The headers are:

| Header | Value |
| --- | --- |
| `content-type` | `application/json` |
| `x-vitrant-event` | `form.submitted` |
| `x-vitrant-timestamp`, `x-vitrant-signature` | Only when the destination has a secret. The signature is the same as for the publish webhook, see [Verify a call](./modes-and-caching.md#verify-a-call). |

| Key of the body | Value |
| --- | --- |
| `event` | `form.submitted` |
| `site` | The id of the site |
| `locale` | The language of the page |
| `entry` | The id of the entry with the form |
| `path` | The address of the page, in the language form of the site, such as `/en/contact`. For a form in a menu, the page is the `path` that the visitor sent. |
| `form` | `{ id, name }`. `id` is the `occurrenceId` of the form block, and `name` is its `name`. |
| `submittedAt` | The time of the submission as an ISO 8601 text in UTC |
| `values` | The checked answers by field name. A text, a select, and a radio are strings. A select and a radio give the `value` of the choice. A checkbox is a boolean. A field with no answer is an empty string. |
| `fields` | One entry for each field of the form, in the order of the form |
| `test` | `true` only in the message of **Send test**. The key is missing in a real submission. |

An entry of `fields` is `{ name, label, input }`. `label` is the plain text of the label. `input` is the type of the input. A legacy block gives its `kind`. A checkbox entry has two more keys: `ticked`, a boolean, and `links`, a list of `{ text, href }` for the links in its label. Every checkbox is in `fields`, ticked or not. There is no `consents` key.

Vitrant writes a link address that starts with `/` as an absolute address. It puts the address of the site for the language of the page, and the path prefix of the site, before the link. A language with its own country domain gets the domain only, with no path prefix. It does not add the language to the link. A site with no address keeps the link as it is. Another address, such as `https://`, `mailto:`, or `tel:`, stays as it is.

This body is an example. The site, the ids, the language, and the labels are examples:

```json
{
  "event": "form.submitted",
  "site": "demo",
  "locale": "en",
  "entry": "e_2f9c1a",
  "path": "/en/contact",
  "form": { "id": "n_8d41b7", "name": "contact" },
  "submittedAt": "2026-12-10T13:05:41.123Z",
  "values": { "email": "ada@example.com", "topic": "support", "terms": true },
  "fields": [
    { "name": "email", "label": "Email address", "input": "email" },
    { "name": "topic", "label": "Topic", "input": "radio" },
    {
      "name": "terms",
      "label": "I accept the terms",
      "input": "checkbox",
      "ticked": true,
      "links": [{ "text": "terms", "href": "https://www.example.com/terms" }]
    }
  ]
}
```

Vitrant can add keys. Ignore a key that you do not know. A message of **Send test** has `test: true`, the form `{ id: 'test', name: 'test' }`, the entry `test`, no `path`, and the fields `name` and `email`.

**Email.** The message goes from `VITRANT_SMTP_FROM`. The subject is the subject of the destination. Without one, it is `Form "<heading or name>" on <site>`: the heading of the form block, or its name. The text has these parts:

1. The first line: `New submission of the form "<heading or name>" on <site> <path>.`
2. One line for each field, in the order of the form: `<label>: <answer>`. Vitrant removes the dots and colons at the end of the label. A select and a radio show the `value` of the choice. A checkbox shows `ticked` or `not ticked`. When its label has links, they follow the label in brackets: `<label> (<text>: <address>, <text>: <address>): ticked`.
3. The last line: `Sent <date> (<zone>).` The date follows the language and the country of the site, and the zone is the time zone of the site, or UTC. For example: `Sent 10 December 2026 at 14:05 (Europe/Vienna).`

`Reply-To` is the answer of the first field of the type `email`, when it is not empty.

The email of **Send test** differs in two places. The subject starts with `Test: `, then comes the subject of the destination, or `destination "<name>" of <site>` without one. The first line is `This is a test message for the destination "<name>" of <site>.`

To verify: publish a page with a form and a destination, send it, and check the destination. Do this in each language of the site. Then send it empty and check that each required field shows its message. The `required` attribute stops an empty send in the browser, so first set `noValidate` on the form in the developer tools: `document.querySelector('form').noValidate = true`.
