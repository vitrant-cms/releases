# Delivery: content sources

This file is one of the topic files of the delivery docs: how a frontend reads published content and serves it. It is the same for every framework. Read [overview.md](../overview.md) and [content-model.md](../content-model.md) before this file. [llms.txt](../../llms.txt) says when to read each file.

## Contents

- [Content sources](#content-sources)

## Content sources

Read this when your server reads pages, menus, settings, or any other published value.

A content source is the one object that answers questions about published content of one site. The files of your stack tell you how its integration creates the source. Create it yourself only in a server that has no integration, or in a script.

### Choose a source

| Question | API source | Snapshot source |
| --- | --- | --- |
| Where does it read? | The read routes of the API over HTTP | The snapshot store: files on a local disk |
| Needs the API to run at request time | Yes | No, for a deployment of one site |
| Needs access to the data directory of Vitrant | No | Yes, a mounted or copied directory |
| Server search mode of the site | Works | Answers `index-unavailable` |
| Use it when | The frontend runs on another machine than Vitrant | The frontend and Vitrant share a disk, and pages must serve while the API is down |

The setting is `source: 'api'` (default) or `source: 'snapshot'`. Drafts and previews always go to the API, also with a snapshot source. The browser loads images from the asset route of Vitrant in both cases, so set a public asset base URL (see [Environment variables and runtime options](./production.md#environment-variables-and-runtime-options)).

### Create a source

```ts
import { createApiContentSource, createLocalDiskStore, createSnapshotContentSource, withReleases } from '@vitrant/core/server'

const api = createApiContentSource({ baseUrl: 'http://127.0.0.1:4400', siteId: 'my-site' })

const snapshots = createSnapshotContentSource({
  store: withReleases(createLocalDiskStore({ directory: '/srv/vitrant/data/snapshots' })),
  site: await api.describeSite(),
})
```

`contentSourceFor()` builds one of the two from plain settings. Only the Node entry `@vitrant/core/server` has it, because the snapshot source reads the disk.

The languages in this sample, English (`en`) and German (`de`), are examples. Give the languages of your site, as [Languages](./languages-countries.md#languages) tells. `/404` is an example too: give **Path of the not-found page** of the site.

```ts
import { contentSourceFor, parseDeliveryConfig } from '@vitrant/core/server'

const source = contentSourceFor({
  source: 'snapshot',
  apiUrl: 'http://127.0.0.1:4400',
  siteId: 'my-site',
  snapshotDirectory: '/srv/vitrant/data/snapshots',
  locales: ['en', 'de'],
  defaultLocale: 'en',
  localePrefix: 'non-default',
  notFoundPath: '/404',
  delivery: parseDeliveryConfig({ defaultMode: 'on-demand' }),
  search: { mode: 'off' },
})
```

| Setting of `contentSourceFor()` | Type | Effect |
| --- | --- | --- |
| `source` | `'api' \| 'snapshot'` | Selects the source. |
| `apiUrl` | `string` | The origin of the Vitrant API. The API source reads it. |
| `siteId` | `string` | The one site the source answers for. |
| `snapshotDirectory` | `string` | The directory of the snapshot store. The snapshot source reads it. |
| `locales`, `defaultLocale`, `localePrefix`, `localeParameter`, `countries`, `url` | see [Languages](./languages-countries.md#languages) | The description of the site. The snapshot source uses these values, because the store of one site holds no site record. |
| `notFoundPath` | `string` | The content path of the 404 entry: **Path of the not-found page** of the site. |
| `delivery` | `DeliveryConfig` | See [Delivery modes](./modes-and-caching.md#delivery-modes). |
| `search` | `SiteSearchSettings` | See [Site search](./head-and-search.md#site-search). |

`createApiContentSource()` takes `{ baseUrl, siteId, fetch? }`. `createSnapshotContentSource()` takes `{ store, site }`, where `site` is a `SiteDescription`.

### Release mode

A site can switch on **Release mode** in the admin. The site then serves all pages from one release pointer, so a set of pages goes live at one moment.

- Always wrap a snapshot store with `withReleases(store)` before you read it. Without the wrapper the frontend keeps serving the pages of the moment release mode was switched on.
- `contentSourceFor()` adds the wrapper itself.
- The API source needs nothing.

The stores are `createLocalDiskStore({ directory, publicBaseUrl? })`, `createObjectStorageStore(client)`, and `openSnapshotStore(config, options?)`. The `config` is `{ driver: 'local-disk', directory, publicBaseUrl? }` or `{ driver: 'object-storage', endpoint, region, bucket, accessKeyId, secretAccessKey, sessionToken?, forcePathStyle?, publicBaseUrl? }`. `withReleases(store, { keep? })` keeps 10 earlier releases by default. The frontend integrations configure a local directory. For object storage, build the store yourself and pass it to `createSnapshotContentSource()`.

### The methods of a source

```ts
import type { ContentSource } from '@vitrant/core'

export async function readShell(source: ContentSource, locale: string) {
  const [menus, redirects, files] = await Promise.all([source.menus(locale), source.redirects(locale), source.files(locale)])
  return { menus, redirects, files }
}
```

| Method | Answers | When the value is missing or the read fails |
| --- | --- | --- |
| `resolve(path, locale)` | A `ContentResolution` for one content path | See [Resolution results](./addresses.md#resolution-results). A status of 500 or higher throws. |
| `menus(locale)` | The published menus of one language, by menu key, each an `EntrySnapshot` | Any status other than 200 gives `{}`. A table that cannot be parsed throws. |
| `settings?(locale)` | The published settings snapshot, or `undefined` | Any status other than 200 gives `undefined`. |
| `files(locale)` | The file table of one language | Any status other than 200 gives an empty table. A table that cannot be parsed throws. |
| `redirects(locale)` | `{ from, to, status }[]` | Any status other than 200, or an unreadable body, gives `[]`. |
| `listRoutes(locale?)` | `{ path, locale, publishedAt?, translationKey? }[]` for every published page, all pages of the list | Throws. File routes are not in the list. |
| `describeSite()` | The `SiteDescription` | Throws `Site "my-site" answered 404.` |
| `search({ text, locale, limit? })` | A `SiteSearchAnswer` | See [Site search](./head-and-search.md#site-search). |

A `SiteDescription` holds `id`, `locales`, `defaultLocale`, `localePrefix`, `localeParameter?`, `url?`, `pathPrefix?`, `timeZone?`, `countries?`, `notFoundPath`, `delivery`, and `search`.

### The snapshot of a page

A page is a `Snapshot`: one published entry with everything it needs to render. [content-model.md](../content-model.md#entries-nodes-and-snapshots) describes the nodes. Delivery uses these keys:

| Key | Meaning |
| --- | --- |
| `snapshotVersion` | `2`. |
| `siteId`, `locale`, `path`, `entryId`, `entryVersion`, `kind`, `template` | What the page is. |
| `properties` | The values of the template fields, such as `title`. |
| `root` | The blocks of the page, as a list of nodes. |
| `links` | A table from entry id to the address of that entry. See [Which values are addresses](./addresses.md#which-values-are-addresses). |
| `headings` | The headings of the page with their anchors. |
| `assets` | The resolved images and files of the page, with their signatures. |
| `file` | Set on a file route. |
| `tags` | The cache tags of the page. |
| `renderedAt`, `validUntil` | When publish rendered the page, and when it expires, if it does. `isPastValidity(snapshot)` checks it. |
| `requestPhase`, `deferred` | Set when the page has rules about the visitor. See [Rules about the visitor](./visitor-rules.md#rules-about-the-visitor). |
| `designTokens` | Theme values of the theme library, on a settings snapshot. The site of a custom frontend has none after a publish of its settings. |

### Menus and settings

A menu is an `EntrySnapshot` with the same `root` and `links` as a page. Render it with your block components.

- A language without a menu of its own gets the menu of the fallback language: the default language of its country, then the default language of the site. The snapshot then has the `locale` of the fallback, and its links lead into that language.
- A menu key that no published menu has is not in the answer. Always handle a missing key.
- A menu publish does not change a cached page. Read menus with their own cache entry.

Read the settings of the site with `readSiteSettings()`. Pass `assetBaseUrl`, or asset fields and internal links cannot be resolved.

```ts
import { type ContentSource, readSiteSettings, settingsAssetUrl, settingsLink, settingsUnder } from '@vitrant/core'

export async function readHeader(source: ContentSource, locale: string, assetBaseUrl: string, appBase: string) {
  const settings = settingsUnder(await readSiteSettings(source, locale, { assetBaseUrl }), appBase)
  return {
    logo: settingsAssetUrl(settings, settings['logo']),
    legal: settingsLink(settings, settings['legalLink']),
  }
}
```

| Function | Signature | Returns |
| --- | --- | --- |
| `readSiteSettings` | `(source, locale, options?: { assetBaseUrl?: string }) => Promise<SiteSettings>` | The settings values. `{}` when none are published. |
| `settingsAssetUrl` | `(settings, reference: unknown) => string \| undefined` | The URL of an asset field. |
| `settingsLink` | `(settings, reference: unknown) => { href, external, rel? } \| undefined` | A link field. `undefined` for an internal link to a page that has no address. |
| `settingsUnder` | `(settings, base: string) => SiteSettings` | The settings with the base path in front of internal link paths. Use it when you write plain anchors. Do not use it when your router adds the base. |

The design of the theme library is not for your frontend, and you need no reader for it. Keys of the settings that start with `_` are reserved tables. Skip them when you iterate over the settings. The field names `logo` and `legalLink` in the sample are examples: your settings template names the fields.

### The read routes

The API source calls these routes. Call them yourself only from a server or a script. All start with `/api/v1/read`.

| Route | Answers | Cache | Called by |
| --- | --- | --- | --- |
| `GET /resolve?site=&locale=&path=` | A page, a file, a redirect, or 404 with the not-found page | Delivery mode of the path, with cache tags | Frontend server |
| `GET /entries/:id?site=` | The published snapshot of one entry | Delivery mode of the path | Frontend server |
| `GET /routes?site=&locale=&cursor=&limit=` | Published page paths, paged by cursor | `no-store` | Builds, sitemaps |
| `GET /menus?site=&locale=` | `{ menus }` | Revalidation time of the site, tags of the menus and of the language | Frontend server |
| `GET /settings?site=&locale=` | The settings snapshot, or 404 `settings-not-found` | Revalidation time of the site, with tags | Frontend server |
| `GET /files?site=&locale=` | `{ files }` | Revalidation time of the site, tag of the language | Frontend server |
| `GET /redirects?site=&locale=` | The redirect table | Revalidation time of the site, tag of the language | Frontend server |
| `GET /search?site=&locale=&q=&limit=` | See [Site search](./head-and-search.md#site-search) | Revalidation time of the site. `no-store` for 503 | Frontend server |
| `GET /sites/:id` | The public description of a site | `no-store` | Build, frontend server |
| `GET /site-addresses` | The addresses of all sites that have one | `no-store` | Frontend with several sites |
| `GET /snapshots/*key` | One immutable snapshot object | One year, immutable | A frontend that reads shards of the search index |
| `GET /link-graph?site=&locale=` | The outbound links of one language | Revalidation time of the site, tag of the language | A link checker |
| `POST /forms` | See [Forms](./forms.md#forms) | None | Frontend server |

Errors of every route that names a site: 404 `site-not-found` for an unknown id, and 410 `site-offline` for a site that is offline. Both carry `no-store`.

### Tokens and secrets

Published content is public. The read routes need no session and no token, and the content sources send no credential.

| Value | Needed for | May it reach the browser |
| --- | --- | --- |
| API URL | Content sources, previews, forms relay | Do not send it. It can be an internal address. |
| Asset base URL | Images and files | Yes. The browser loads from it. |
| Manifest token | The push of the manifest at build or in development | Never. |
| Webhook secret | The check of revalidation calls | Never. |
| Assignment secret | The experiment cookie | Never. |
| Preview token | Drafts and previews | It arrives in a URL once and then lives in an `HttpOnly` cookie. See [editing.md](../editing.md#previews-and-the-preview-notice). |

[overview.md](../overview.md#tokens-secrets-and-where-they-live) says where each value comes from.

### Messages of the content sources

| Message | Cause | Fix |
| --- | --- | --- |
| `Site "x" does not exist in Vitrant at U. Create the site in the admin, or check "siteId" and VITRANT_API_URL.` | `resolve()` got `site-not-found`. The resolution has `kind: 'site-not-found'`. | Create the site, or correct the site id or the API URL. Answer 503 until then. |
| `The content API answered N for URL.` | The API answered 500 or higher. | Check the API log. |
| `The content API returned a snapshot this adapter cannot read: ...` | Vitrant is newer than your packages, or the object is damaged. | Upgrade your packages, or publish the page again. |
| `The site object "menu-snapshots" of site "x" in locale "y" cannot be read: ...` | The menu table is damaged. The same message names `file-routes` for files. | Publish a menu or a file route of that language again. |
| `The route list answered N.`, `The route list answered without a routes array.`, `The route list repeated a cursor, so the listing cannot finish.` | `listRoutes()` could not read the list. | Check the API. Never treat this as an empty site. |
| `Site "x" answered N.` | `describeSite()` failed. | Check the site id and the API. |

To verify a source, run `curl "$VITRANT_API_URL/api/v1/read/resolve?site=my-site&locale=en&path=/"`. A published home page answers `"kind":"page"`. `en` is an example. Give a language of your site.
