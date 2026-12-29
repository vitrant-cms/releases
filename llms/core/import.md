# Import content

This file tells you how a script brings content from another system into Vitrant: articles, pages, or any other entry of a template. It is the same for every framework. Read [overview.md](./overview.md) first. [content-model.md](./content-model.md) explains templates, fields, and blocks.

## Contents

- [What an import uses](#what-an-import-uses)
- [Before you import](#before-you-import)
- [The API key](#the-api-key)
- [Create an entry](#create-an-entry)
- [Find and read an entry](#find-and-read-an-entry)
- [Update an entry](#update-an-entry)
- [Publish an entry](#publish-an-entry)
- [Answers and errors](#answers-and-errors)
- [Example](#example)

## What an import uses

Read this when a user asks you to move content into Vitrant with a script.

An import uses five calls of the write API of Vitrant, with one API key:

1. **Create an entry.** One call makes the entry with all its fields and blocks.
2. **List the entries of a site.** One call finds the entries that an earlier run created.
3. **Read an entry.** One call gives the entry with its current `version`.
4. **Update an entry.** One call replaces the fields, the blocks, or both, of the draft of an entry.
5. **Publish an entry.** One call starts the publish of the draft.

The write API is under `<address of Vitrant>/api/v1/write`. These five calls are the public import surface. They change only by addition, so a script keeps working after an update of Vitrant. Use no other route of `/api/v1/write` in an import.

Every call checks the body before it writes. A field that the call does not take, a property that the template does not declare, and a value that does not fit its field are refused with a sentence. Nothing is dropped without an error.

## Before you import

Read this before you write the script.

An import is made of facts that only the user and the CMS know. Get each fact from the user or from the CMS. Never invent it. When a fact is missing, ask.

| Fact | Where it comes from |
| --- | --- |
| The address of Vitrant | The user. For example `https://cms.example.com` |
| The site id | The user. `GET <address>/api/v1/read/sites/<site-id>` answers the site with its languages, so the script can check the id |
| The language of each entry | A language of the site, such as `en` or `de`. Without one, the entry gets the default language of the site |
| The template of each entry, and its field keys | The templates of the frontend of the site. Each field key and field type is in the template schema of the project |
| The address of each page | The path of the page, such as `/articles/first-import`. A page and a file route need one |
| Which entries to publish | The user. A created or updated entry stays a draft until it is published |

The site ids, languages, template names, and field keys in this file are examples only. Read the real ones from the CMS and the project.

## The API key

Read this when the script signs in to Vitrant.

The script signs in with an API key, sent as a bearer token in every call:

```
authorization: Bearer <API key>
```

An administrator makes the key in the admin:

1. Open **Settings**, then **API keys**. The page is in the group **Developer**.
2. Select **Make an API key**.
3. Give the key a name, such as `Import`. The audit log shows this name.
4. Choose the role. **Editor** creates, updates, and publishes. **Author** creates and updates, but does not publish. **Viewer** only reads.
5. Tick the sites of the import. The key reaches no other site.
6. Copy the key. It starts with `vak_` and shows one time only.

The key acts as an account with its role on its sites. A call outside them gets 403, and no answer names an entry of another site. A key works only on the write API. It cannot manage accounts, settings, keys, or extensions.

Keep the key in an environment variable of the script. Never put it in a repository, in a browser, or in a log. After the import, the administrator selects **Remove** next to the key. A removed key gets 401 `api-key-invalid` at once. The version history and the audit log name the key, with its name and its last four characters, as the author of each change.

## Create an entry

Read this when the script makes a new entry.

`POST <address>/api/v1/write/sites/<site-id>/entries` makes one entry as a draft. **Example only.** The template `article` and its fields `title`, `description`, and `date` come from an imaginary project:

```json
{
  "template": "article",
  "locale": "en",
  "path": "/articles/first-import",
  "properties": {
    "title": "First import",
    "description": "One request with every field.",
    "date": "2026-12-01"
  }
}
```

The body takes these fields and no other:

| Field | Required | Value |
| --- | --- | --- |
| `template` | yes | The name of a template of the site |
| `locale` | no | A language of the site. Without it, the default language of the site |
| `path` | for a page and a file route | The address of the entry, starting with `/` |
| `properties` | no | The values of the template fields, by field key. Every key must be a field of the template. A field that you leave out gets the default of the template, or stays empty |
| `title` | no | The title, as a plain text. It goes into the title field of the template |
| `root` | no | The top-level blocks, as a list of nodes. See [content-model.md](./content-model.md#entries-nodes-and-snapshots). A page whose template requires blocks gets them added. Without `root`, the entry starts with the `start` of the template root, see [content-model.md](./content-model.md#starting-blocks). Send `"root": []` for an entry without these blocks |

Send the title in `title` or in `properties`. When both hold a title, the two values must be the same, else the call is refused with 422 `title-conflict`.

Each value must fit the type of its field, as [content-model.md](./content-model.md#field-types) describes. Examples: a `date` field without a time takes `2026-12-01`, a `date` field with a time takes an ISO 8601 time such as `2026-12-01T09:30:00Z`, a `text` field takes a string within its limits, and an `asset` field takes `{ "assetId": "<id>" }`. An empty value passes, and the publish check refuses a required field that is empty.

The answer is 201 with `{ "entry": { ... } }`. Keep `entry.id` and `entry.version` for the next calls.

## Find and read an entry

Read this when the script updates an entry that an earlier run created.

`GET <address>/api/v1/write/sites/<site-id>/entries` lists the entries of a site that the key may read. The answer is 200 with `{ "entries": [...] }`. Each entry has `id`, `title`, `locale`, `template`, and `version`, and `path` when the entry has one. The query `locale` narrows the list to one language, for example `?locale=en`. Find the entry by its `path` and `locale`, or by the `id` that the script kept.

`GET <address>/api/v1/write/entries/<id>` reads one entry. The answer is 200 with `{ "entry": { ... } }` and more fields. `entry.properties` holds the field values, `entry.root` holds the blocks, and `entry.version` is the current version.

Read the entry just before the update, and send its `version` as `baseVersion`. The update then changes only what differs from that version, and what an editor typed and did not save yet stays. When a newer version was saved after the read, the call answers 409 `version-conflict`.

## Update an entry

Read this when the script changes an entry that it created before. Read the entry first, see [Find and read an entry](#find-and-read-an-entry).

`PUT <address>/api/v1/write/entries/<id>/draft` writes the draft of one entry. **Example only.**

```json
{
  "baseVersion": "0.1",
  "properties": {
    "title": "First import",
    "description": "Changed in a second run.",
    "date": "2026-12-02"
  }
}
```

| Field | Required | Value |
| --- | --- | --- |
| `properties` | `properties`, `root`, or both | The whole set of field values. A key that you leave out is cleared |
| `root` | `properties`, `root`, or both | The whole list of top-level blocks |
| `baseVersion` | no | The `version` of the entry that the script read last. Send it. Without it, the call replaces the whole draft, also what an editor did not save yet |

A part that the body leaves out stays as it is.

The languages of one page hold the same blocks. When a page has more than one language, a `root` that adds, moves, removes, or hides a block changes the blocks of every language. The API key needs a role and sites that reach every language of the page, else the call answers 403 `layout-needs-every-language`. Keep the `id` and the `layoutId` of each block that you read. This is the safest way. A block without a `layoutId` takes the one of the block with the same `id`, else of the block with the same type at the same place. Thus a block with a new id at the same place keeps its link to the other languages. When you move blocks and also give them new ids, Vitrant can link the wrong blocks. A key that cannot change every language must keep the ids, because a new id answers 403.

`properties` follows the rules of the create call. A key that the template does not declare is refused, unless the entry holds it already. A value that the entry holds already and that does not change passes as it is.

The answer is 200 with `{ entry, version, changed, operations }`. `version` is the new version. An editor who has the entry open sees the change at once.

Read the entry again before the next update. The draft can hold changes of an editor that the script did not send.

The script and an editor can change the same value while the change of the editor is not saved. A text then keeps the letters of both. For a value that cannot merge, such as a choice, the value of the script wins. The answer then has `replaced`, the places where a change of the editor is gone because of the script. The value of the script won there, or the script removed a list item, a table row, or a table column with that change in it. A list item or a table row that the script only moves keeps the change at its new place. One that the script changes in every field while it adds or removes one beside it can be replaced, and `replaced` names it. The same is true for one that the script moves and changes at the same time, and for a moved one that is empty or equal to another one. A format of the editor, such as a link or a heading, is also gone when the script changes it or removes its text. The answer has `lost`, the places where a change of the script did not go in, because the editor removed the list item, table row, or column that holds it, or because a table caption would get longer than 300 characters. Both are lists of `{ nodeId, key? }`, and each is there only when it is not empty. `nodeId` is a block, or `$entry` for `properties`. Tell the user which places these are.

A block that the editor moved and did not save stays where the editor put it, also when the script adds, removes, or changes other blocks. The move of the editor is gone when the script moves the same block, or changes the order of the blocks around it. It is also gone when the script removes that block or the block that the editor moved it into, or when the two moves together would put a block into itself. `replaced` then names the block that the editor moved.

A block that the script removes goes, also with what the editor typed in it. A block that the editor removed comes back when the script changed it. `replaced` names both.

## Publish an entry

Read this when the script puts an entry live.

`POST <address>/api/v1/write/entries/<id>/publish` publishes the draft. The body is empty:

```json
{}
```

The API key needs the role **Editor**. The answer is 202 with `{ entry, job }`. The publish runs as a job on the server, so the entry is not live yet when the answer comes. It is live when the job finished.

Before the job starts, the publish runs the checks of the editor. A required field that is empty, or a value that does not fit, refuses the publish with 422 and a sentence for each problem.

## Answers and errors

Read this when a call does not answer 200, 201, or 202.

Every error answers `{ "error": { "code": "<code>", "message": "<sentence>" } }`. The sentence names the field, the key, or the template.

| Status and code | When | What to do |
| --- | --- | --- |
| 400 `invalid-body` | The body is no JSON object, a required field is missing, `properties` is no object, or `root` does not parse | Fix the body |
| 400 `unknown-field` | The body holds a field that the call does not take. The sentence lists the fields that it takes | Remove the field, or move a field value into `properties` |
| 401 `unauthenticated` | The request has no key | Send the key as `Authorization: Bearer <key>`. Do not retry in a loop |
| 401 `api-key-invalid` | The key was removed, or it was never made. The sentence does not say which | Ask the administrator for a new key. Do not retry in a loop |
| 403 `forbidden` | The role or the sites of the API key do not allow the call | Ask the administrator for a key with the role and the site |
| 403 `layout-needs-every-language` | `root` changes the blocks of a page, and the key cannot change every language of it | Send the block `id` and `layoutId` that you read, or use a key that reaches every language |
| 404 `entry-not-found` | No entry has this id, for example because someone deleted it | Check the id. List the entries of the site again |
| 409 `path-taken` | Another entry of the site uses the path in this language | Choose another path, or update the entry that holds it |
| 409 `version-conflict` | The entry changed since the `baseVersion`, for example because an editor saved it | Do not send the update again. Tell the user which entry an editor changed |
| 409 `entry-locked` | A publish of the entry is still running | Wait, then publish again |
| 409 `being-changed` | A bulk change, a folder move, or a launch changes the page now. The sentence says who and how far it is | Wait, then call again |
| 422 `unknown-template` | The site has no template of that name | Use a template of the site |
| 422 `unknown-locale` | The site has no such language | Use a language of the site |
| 422 `unknown-property` | `properties` holds a key that the template does not declare. The sentence lists the field keys | Use the field keys of the template |
| 422 `invalid-property` | A value does not fit its field. The sentence names the key | Send a value of the type of the field |
| 422 `title-conflict` | `title` and the title field in `properties` hold two values | Send the title once |
| 422 `entry-invalid`, `publish-blocked`, `quality-blocked` | The publish checks refuse the draft | Fix each problem that the sentence names, update the entry, then publish again |
| 502 `draft-partial`, or another code whose sentence ends with "The draft can hold a part of the change." | The update stopped after a part of it went in, and that part could not be taken back | Read the entry. Fix what the sentence names, then send the update again with the `version` you read as `baseVersion` |

## Example

Read this when you write the import script.

**Example only.** It creates the entries of an imaginary list of articles, or updates the entries that an earlier run created, then publishes them. The site id, the language, the template, and the field keys come from the CMS and the project.

```ts
// Example only. The articles, the site id, and the field keys are imaginary.
const API = process.env.VITRANT_URL
const headers = { authorization: `Bearer ${process.env.VITRANT_API_KEY}`, 'content-type': 'application/json' }

async function call(method: string, path: string, body?: unknown) {
  const init = body === undefined ? { method, headers } : { method, headers, body: JSON.stringify(body) }
  const answer = await fetch(`${API}/api/v1/write${path}`, init)
  const json = await answer.json()
  if (!answer.ok) {
    throw new Error(`${method} ${path}: ${answer.status} ${json.error.code}: ${json.error.message}`)
  }
  return json
}

type Article = { slug: string; title: string; summary: string; day: string }

async function importArticles(articles: Article[]) {
  const listed = await call('GET', '/sites/news/entries?locale=en')
  const idOfPath = new Map<string, string>(listed.entries.map((entry: { id: string; path?: string }) => [entry.path, entry.id]))
  for (const article of articles) {
    const path = `/articles/${article.slug}`
    const properties = { title: article.title, description: article.summary, date: article.day }
    let id = idOfPath.get(path)
    if (id === undefined) {
      const created = await call('POST', '/sites/news/entries', { template: 'article', locale: 'en', path, properties })
      id = created.entry.id
    } else {
      const read = await call('GET', `/entries/${id}`)
      await call('PUT', `/entries/${id}/draft`, { properties, baseVersion: read.entry.version })
    }
    await call('POST', `/entries/${id}/publish`, {})
  }
}
```

The script stops at the first error and prints the sentence. A second run finds each entry by its path, reads it, and updates it with `PUT /entries/<id>/draft` instead of creating it again. The script lists the entries of the site once per run, not once per article.
