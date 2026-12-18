# Delivery

This file tells you how a frontend reads published content and serves it: content sources, addresses, cache rules, rendering helpers, search, forms, rules about the visitor, several sites, and production. It is the same for every framework. Read [overview.md](./overview.md) and [content-model.md](./content-model.md) before this file.

## Contents

- [Content sources](#content-sources)
- [Addresses and route resolution](#addresses-and-route-resolution)
- [Languages](#languages)
- [Countries](#countries)
- [Delivery modes](#delivery-modes)
- [Cache headers and revalidation](#cache-headers-and-revalidation)
- [Static generation](#static-generation)
- [The decisions of a page](#the-decisions-of-a-page)
- [File routes](#file-routes)
- [Redirects](#redirects)
- [The sitemap](#the-sitemap)
- [The head of a page](#the-head-of-a-page)
- [Rendering helpers](#rendering-helpers)
- [Record sources](#record-sources)
- [Site search](#site-search)
- [Forms](#forms)
- [Rules about the visitor](#rules-about-the-visitor)
- [Several sites](#several-sites)
- [Environment variables and runtime options](#environment-variables-and-runtime-options)
- [Running in production](#running-in-production)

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

The setting is `source: 'api'` (default) or `source: 'snapshot'`. Drafts and previews always go to the API, also with a snapshot source. The browser loads images from the asset route of Vitrant in both cases, so set a public asset base URL (see [Environment variables and runtime options](#environment-variables-and-runtime-options)).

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

The languages in this sample, English (`en`) and German (`de`), are examples. Give the languages of your site, as [Languages](#languages) tells. `/404` is an example too: give **Path of the not-found page** of the site.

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
| `locales`, `defaultLocale`, `localePrefix`, `localeParameter`, `countries`, `url` | see [Languages](#languages) | The description of the site. The snapshot source uses these values, because the store of one site holds no site record. |
| `notFoundPath` | `string` | The content path of the 404 entry: **Path of the not-found page** of the site. |
| `delivery` | `DeliveryConfig` | See [Delivery modes](#delivery-modes). |
| `search` | `SiteSearchSettings` | See [Site search](#site-search). |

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
| `resolve(path, locale)` | A `ContentResolution` for one content path | See [Resolution results](#resolution-results). A status of 500 or higher throws. |
| `menus(locale)` | The published menus of one language, by menu key, each an `EntrySnapshot` | Any status other than 200 gives `{}`. A table that cannot be parsed throws. |
| `settings?(locale)` | The published settings snapshot, or `undefined` | Any status other than 200 gives `undefined`. |
| `files(locale)` | The file table of one language | Any status other than 200 gives an empty table. A table that cannot be parsed throws. |
| `redirects(locale)` | `{ from, to, status }[]` | Any status other than 200, or an unreadable body, gives `[]`. |
| `listRoutes(locale?)` | `{ path, locale, publishedAt?, translationKey? }[]` for every published page, all pages of the list | Throws. File routes are not in the list. |
| `describeSite()` | The `SiteDescription` | Throws `Site "my-site" answered 404.` |
| `search({ text, locale, limit? })` | A `SiteSearchAnswer` | See [Site search](#site-search). |

A `SiteDescription` holds `id`, `locales`, `defaultLocale`, `localePrefix`, `localeParameter?`, `url?`, `pathPrefix?`, `timeZone?`, `countries?`, `notFoundPath`, `delivery`, and `search`.

### The snapshot of a page

A page is a `Snapshot`: one published entry with everything it needs to render. [content-model.md](./content-model.md#entries-nodes-and-snapshots) describes the nodes. Delivery uses these keys:

| Key | Meaning |
| --- | --- |
| `snapshotVersion` | `2`. |
| `siteId`, `locale`, `path`, `entryId`, `entryVersion`, `kind`, `template` | What the page is. |
| `properties` | The values of the template fields, such as `title`. |
| `root` | The blocks of the page, as a list of nodes. |
| `links` | A table from entry id to the address of that entry. See [Which values are addresses](#which-values-are-addresses). |
| `headings` | The headings of the page with their anchors. |
| `assets` | The resolved images and files of the page, with their signatures. |
| `file` | Set on a file route. |
| `tags` | The cache tags of the page. |
| `renderedAt`, `validUntil` | When publish rendered the page, and when it expires, if it does. `isPastValidity(snapshot)` checks it. |
| `requestPhase`, `deferred` | Set when the page has rules about the visitor. See [Rules about the visitor](#rules-about-the-visitor). |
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
| `GET /search?site=&locale=&q=&limit=` | See [Site search](#site-search) | Revalidation time of the site. `no-store` for 503 | Frontend server |
| `GET /sites/:id` | The public description of a site | `no-store` | Build, frontend server |
| `GET /site-addresses` | The addresses of all sites that have one | `no-store` | Frontend with several sites |
| `GET /snapshots/*key` | One immutable snapshot object | One year, immutable | A frontend that reads shards of the search index |
| `GET /link-graph?site=&locale=` | The outbound links of one language | Revalidation time of the site, tag of the language | A link checker |
| `POST /forms` | See [Forms](#forms) | None | Frontend server |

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
| Preview token | Drafts and previews | It arrives in a URL once and then lives in an `HttpOnly` cookie. See [editing.md](./editing.md#previews-and-the-preview-notice). |

[overview.md](./overview.md#tokens-secrets-and-where-they-live) says where each value comes from.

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

## Addresses and route resolution

Read this when you turn a request URL into a Vitrant page, or write a link, a redirect, or a canonical URL.

### Four terms

| Term | Meaning | Example |
| --- | --- | --- |
| Content path | The path of an entry inside a site, without language and without base | `/about` |
| Site address | The content path in the form of one language, as the site configured it | For example `/de/about` or `/about?lang=de` |
| App base | The path under which your app is mounted | `/shop/` |
| Site URL | The public origin of the site | `https://www.example.com` |

### The base path

The Vitrant field **Path after the domain** (card **Site address** in **Settings**, **Sites**) is the source of truth for the base path of a deployment of one site. The `SiteDescription` holds it as `pathPrefix`. Your framework has its own base path setting. The two must be equal. `/shop` and `/shop/` are equal, and an empty field is equal to `/`.

| When | A difference |
| --- | --- |
| Build | Stops the build |
| Development run | Warns, and adds `A production build stops for this difference.` |
| The site cannot be read | Warns that the base path was not checked, and goes on |

The messages:

- `The Vitrant field "Path after the domain" of site "my-site" is "/shop", and <setting> is "/". The two values must be equal. Set <setting> to "/shop", or clear the field in Vitrant. The field is on the card "Site address" in Settings, Sites.`
- `The base path was not checked, because site "my-site" could not be read from the content API at <url>: <reason>. Make sure that <setting> ("/shop") is equal to the Vitrant field "Path after the domain" of the site.`

`my-site` and `/shop` are examples. An integration of your own runs this check in its build with `basePathProblemOf(siteId, pathPrefix, { setting, value })`, which returns the first message or `undefined`, and `uncheckedBasePathMessage({ siteId, apiUrl }, { setting, value }, error)` of `@vitrant/core`. `basePathKeyOf(value)` writes a base path with one slash in front and none at the end, and nothing for the root.

A deployment for several sites keeps the base path of the app at `/`, see [Several sites](#several-sites).

### Which values are addresses
| Value | Form |
| --- | --- |
| `path` of a snapshot, of `listRoutes()`, of `alternates`, of a file route, and of a search hit | Content path |
| `from` and `to` of a redirect, `to` of a redirect resolution, `resultsPath` of the search | Content path |
| `path` of a webhook payload | Content path, with `locale` beside it |
| `links` of a snapshot, of a menu, of the settings, and the `path` of a listing item | Site address of the target, without the app base. For a target on another country domain it is a full URL. |
| `href` of language versions and country versions | Address with the app base, or a full URL |

- Never put the app base or the language into a value that you send to a content source.
- Always pass a content path of the left column through `sitePathUrl()` before you use it as a link.
- Never pass a value of `links` through `sitePathUrl()`, because it already has the language.

### Canonical content paths

`normalizePath(input, options?)` of `@vitrant/core` returns the canonical form of a content path. The canonical form is lower case, decoded, in Unicode NFC, with a leading slash and no trailing slash.

```ts
import { normalizePath } from '@vitrant/core'

export function canonicalOf(input: string): string | undefined {
  const result = normalizePath(input)
  return result.ok ? result.value : undefined
}
```

Options: `reservedPrefixes?: string[]` and `localePrefix?: boolean`. The error codes are `empty`, `not-absolute`, `malformed-encoding`, `empty-segment`, `dot-segment`, `invalid-characters`, `reserved-prefix`, and `invalid-locale-prefix`.

Vitrant reserves `/admin`, `/api`, `/_preview`, `/_vitrant`, and `/.well-known`. No entry has a path below them. Never create your own pages below `/_vitrant`.

You do not need to redirect non-canonical paths yourself. The resolution of `/About/` answers a 301 to `/about`.

### Write an address

All functions are in `@vitrant/core`. The `site` argument is `{ defaultLocale, localePrefix, localeParameter?, countries?, url?, pathPrefix? }`, which a `SiteDescription` satisfies. English (`en`) and German (`de`) below are examples. In your project, give the values of the site and the language of the page.

```ts
import { siteAddress, sitePathUrl, siteUrl } from '@vitrant/core'

const site = { defaultLocale: 'en', localePrefix: 'non-default' as const, url: 'https://www.example.com' }

const path = sitePathUrl(site, 'de', '/about')
const parts = siteAddress({ ...site, localeParameter: 'lang' }, 'de', '/about')
const full = siteUrl(site, 'de', '/about')
```

Here `path` is `/de/about`, `parts` is `{ path: '/about', query: { lang: 'de' } }` with an `origin` only on a country domain, and `full` is `https://www.example.com/de/about`.

| Function | Signature | Returns |
| --- | --- | --- |
| `sitePathUrl` | `(site, locale, path) => string` | The site address as one text, without app base. |
| `siteAddress` | `(site, locale, path) => { path, query?, origin? }` | The same in parts, for a router that takes a query object. |
| `siteUrl` | `(site, locale, path) => string` | The full URL when the site or the country has an origin. It adds the path after the domain of the site. |
| `siteLinkUrl` | `(site, fromLocale, toLocale, path) => string` | The link from a page of one language to a page of another. It crosses to a full URL when the target lives on another origin. |
| `splitSiteAddress` | `(site & { locales }, urlPath, search?, country?) => { locale, path, prefixed }` | The reverse: language and content path of a request. |
| `addressText` | `(address) => string` | Joins the parts of `siteAddress()`. |
| `addressWithSearch` | `(address, search, ...drop: string[]) => string` | Adds the query of a request to an address, without the names in `drop`. |
| `localePathPrefix`, `localeQuery` | `(site, locale)` | The path prefix, or the query object, of a language. |

Write the app base in front of the result yourself, without a double slash: `appBase.replace(/\/+$/, '') + sitePathUrl(site, locale, path)`.

### Read a request

`splitLocale(site, urlPath, search?)` of `@vitrant/core` reads the language and the content path of a request. Remove the app base from the path first. Pass the query string when the site uses a language parameter. Never import `@vitrant/core/server` into browser code: it can stop the build, for example with `Could not resolve "node:fs/promises"`.

```ts
import { type LocaleSite, splitLocale } from '@vitrant/core'

export function readRequest(site: LocaleSite, url: URL) {
  return splitLocale(site, decodeURI(url.pathname), url.search)
}
```

`LocaleSite` is `{ locales, defaultLocale, localePrefix, localeParameter?, countries?, country? }`. The answer is `{ locale, path, prefixed }`. `prefixed` says that the request named the language.

For a catch-all route that gets path segments, use these functions of `@vitrant/core`:

| Function | Returns |
| --- | --- |
| `splitOfSegments(site, segments, country?)` | The language and the content path of the segments. |
| `languageOfSegments(site, segments)` | The language alone. |
| `isNeverContentSegments(site, segments, frameworkPrefixes?)` | `true` for a path below a reserved prefix of Vitrant or a prefix that your framework serves, such as a build asset folder. Answer 404 and do not ask the source. Write the prefixes in lower case. |
| `isNeverContentPath(path, frameworkPrefixes?)` | The same for a path as one text. |
| `addressOfSegments(segments)` | The segments as a path again. |
| `prerenderedSegmentsOf(site, routes)` | The segments of every address a build renders. |

### Resolution results

`resolve(path, locale)` answers one of these:

| `kind` | Keys | What to answer |
| --- | --- | --- |
| `page` | `snapshot`, `alternates?` | 200 and the page. |
| `file` | `snapshot`, `file` | The file. See [File routes](#file-routes). |
| `redirect` | `to` (content path), `status` | The status with `Location` set to `redirectTargetOf()`. See [Redirects](#redirects). |
| `not-found` | `snapshot?`, `unservedLocale?` | 404 with the not-found page of the answer, when it has one. |
| `site-not-found` | `message` | 503. The configuration is wrong. |

The order of resolution is fixed:

1. A path that is not canonical answers a 301 to its canonical form.
2. The exact page or file route.
3. The redirect table.
4. The 404 entry of the language.
5. The 404 entry of the default language. For a language of a country, the default language of that country.

`resolveServed(source, site, path, locale)` is `resolve()` for a deployment. It adds the country rules: a language that this deployment does not serve answers without a snapshot. Use it in place of `resolve()` on a site with countries. `site` is `{ defaultLocale, notFoundPath, countries?, country? }`.

A server that reads the snapshot store itself, without a content source, can call `resolvePublishedRoute(store, { siteId, locale, path, notFoundPath })`.

### Alternates

`alternates` of a page lists the published language versions of the same entry, the page itself included, as `{ locale, path }`. It is absent when fewer than two versions are published. Turn it into links with the functions of [Languages](#languages). Do not build language links by changing the prefix of the current address, because each language can have its own path.

### Own pages

A project can answer some addresses itself, such as a search results page or a shop cart.

- A page that Vitrant publishes at the same address wins. Use your own component only when the resolution is `not-found`.
- Answer 200 for your own page, and send your own head.
- A route of your framework that is more specific than the catch-all route never asks Vitrant. An editor then cannot publish a page there.

The files of your stack say whether its binding has a hook for own pages. The field `ownPage` of a template is a different thing: it tells the admin to give entries of that template a path. See [content-model.md](./content-model.md#templates).

## Languages

Read this when the site has more than one language, or will have more later.

### Where the settings live

An administrator sets the languages of each site in the admin under **Languages**, and its countries under **Countries**. A site can have any languages and any countries. Your frontend reads them from Vitrant and works with what the administrator sets. Every language and country in these files is an example, such as English (`en`), German (`de`), and Austria (`at`). Never take one as the default or as the full list.

The card **Language in addresses** has three choices:

| Choice in the admin | `localePrefix` and `localeParameter` | Example: `/about` in German (`de`), with English (`en`) as the default |
| --- | --- | --- |
| **In the path** | `non-default` (default) | `/de/about`, and `/about` for the default |
| **In the path**, with **Name the language in addresses of the default language too** | `always` | `/de/about`, and `/en/about` for the default |
| **As a parameter**, with **Parameter name** | `non-default` or `always`, plus `localeParameter: 'lang'` | `/about?lang=de` |
| **Not in the address** | `never` | `/about` only. The other languages have no address. |

A language is a lower case BCP 47 tag, such as `de` or `de-at`. The code calls the tag `locale`.

A parameter name is a lower case letter, then lower case letters, digits, `-`, or `_`, at most 32 characters. `q`, `locale`, `path`, `entry`, `route`, `kind`, `template`, `token`, `to`, `block`, `capture`, `limit`, `constructor`, and `prototype` are reserved. A parameter cannot be used with a prerendered delivery mode.

### The languages of a build

An integration reads the languages from the site record when it builds. A change in the admin takes effect with the next build.

- When the options of your frontend name one of `locales`, `defaultLocale`, `localePrefix`, `localeParameter`, or `countries`, they are the source of all of them, and nothing is read. A missing `defaultLocale` is then `en`, and a missing `localePrefix` is `non-default`. So name `locales` and `defaultLocale` together.
- Name them only for a build that runs before the site exists or without the API. Keep them equal to the admin yourself. The admin shows a note when they differ.

`withSiteLanguages(options, run, env, say)` of `@vitrant/core` implements this for a build. `run` is `{ mode: 'skip' | 'try' | 'must', variablePrefix: string, fetch? }`. `skip` reads nothing, `try` continues with English alone when the read fails, and `must` stops the build.

English alone is a built-in last resort of the package for a run that knows no language. It is not a default to keep. A production build must read the languages of the site from the API, or name them in the configuration with `locales`, `defaultLocale`, and `localePrefix`. The files of your stack give the names of its options and variables, and says which of its runs stops. To verify a build, open one published page in each language of the site.

| Message | Cause | Fix |
| --- | --- | --- |
| `The languages of site "x" could not be read from the content API at U: R. Start the API and create the site first, or name the languages in the configuration of the frontend (locales, defaultLocale, localePrefix) for a build without them.` | The build cannot read the site record. In development it adds `Until then this run serves English alone.` | Start the API and create the site, or name the languages. |
| `The site URL of this build is A, and the address of site "x" is B. The pages of this build name A. Remove siteUrl and VITRANT_SITE_URL to use the address of the site.` | You set a site URL that differs from the admin. | Remove the override, unless this deployment is a staging host. |
| `A prerendered page is one file per path, so a parameter cannot choose its language. Set the delivery to on demand or server rendered, or keep the language in the path.` | A language parameter with a prerendered mode. | Change one of the two. |
| `A site with no language in its addresses takes no language parameter.` | `localeParameter` with `localePrefix: 'never'`. | Remove the parameter. |
| `The former language parameter is the name the addresses carried before. It cannot be the name of the language parameter in use.` | Both options have the same name. | Remove `formerLocaleParameter`. |

### Redirects between address forms

The server answers these before it shows a page:

| Case | Function | Status |
| --- | --- | --- |
| `always` mode, a page or file opened without a language | `localePrefixRedirectOf(site, split, resolution, search)` | 301 to the default language |
| The request carries the former parameter, set as `formerLocaleParameter` | `formerAddressOf()` then `formerAddressRedirectOf()` | 301 |
| The language moved from the path to a parameter, and nothing is at the old path | The same two functions | 301 |

`formerAddressOf(site, request, { kind }, appBase)` returns an attempt, or nothing. Resolve the attempt, then pass both to `formerAddressRedirectOf(attempt, resolution)`. It returns a redirect only when the new address is a page or a file. A redirect that an editor stored answers before this.

Send the header `Content-Language` with the language of the answer. `answerLanguageOf(split, resolution, moved?)` gives the value. For a not-found page in another language than requested it gives both, such as `de, en`.

### The language switch

```ts
import { languageVersionsOf, type LocaleSite, type ResolveResponse } from '@vitrant/core'

export function languageSwitch(site: LocaleSite, appBase: string, resolution: ResolveResponse) {
  return languageVersionsOf(site, appBase, resolution)
}
```

The pages of an integration already carry the result as `languageVersions` of the page state. It is `{ locale, href }[]`.

- The list is empty when fewer than two versions are published, on a 404 page, and on a file. Hide the switch then.
- Link only to the versions in the list. A language without a published version has no entry.
- In `never` mode the list holds the default language alone.
- Mark the entry whose `locale` equals the `locale` of the snapshot as current.
- In a preview the list shows the versions of the published page.
- Vitrant gives no language names. Name a language in your code, for example with `Intl.DisplayNames`.

`languageOf(locale)` of `@vitrant/core` returns the language part of a tag: `de` for `de-at`.

To verify: publish a page in two languages, open each address, and use the switch in both directions. Then set `<html lang>` from `head.htmlAttrs.lang` and check it.

### The words your own code writes

Content, menus, and settings come from Vitrant in each language. Some words come from your code, such as the preview notice, the text of a search box, or a message next to a form field. These words are the only place where your project lists languages. The list must follow the languages of the site.

```ts
import { languageOf } from '@vitrant/core'

const ENGLISH = { search: 'Search', send: 'Send' }

export type Words = typeof ENGLISH

const GERMAN: Words = { search: 'Suchen', send: 'Senden' }

const WORDS: Readonly<Record<string, Words>> = { en: ENGLISH, de: GERMAN }

export function wordsOf(locale: string, defaultLocale: string): Words {
  const entryOf = (tag: string) => (Object.hasOwn(WORDS, languageOf(tag)) ? WORDS[languageOf(tag)] : undefined)
  return entryOf(locale) ?? entryOf(defaultLocale) ?? ENGLISH
}
```

- The two entries are examples. Write one entry for each language of the site, and remove an entry that no site of yours uses.
- A language without an entry reads the words of the default language of the site. Take `defaultLocale` from the configuration that your integration gives, or from `source.describeSite()`.
- The last `ENGLISH` only keeps the types complete. Write words for the default language of the site, so visitors never get it.
- After an administrator adds a language, add its words.

## Countries

Read this when the site serves different content or different domains for different countries.

### The model

An administrator adds countries under **Countries** in the admin. Each country is `{ code, languages, defaultLanguage, domain?, timeZone? }`, with an ISO 3166 code in lower case.

- A page of a country has one tag of language and country, such as `de-at`.
- The Global version of a page has the language alone, such as `de`. A country shows the Global page when it has no version of its own.
- A site with countries needs the language in the path of its addresses. A language parameter and `never` mode are not possible.

| Where the country lives | Example: `/about` in German (`de`) for Austria (`at`) | What you deploy |
| --- | --- | --- |
| On the address of the site | `/de-at/about` | Nothing new. Build and deploy again after the countries change. |
| On its own domain `https://example.at` | `https://example.at/about`, or `https://example.at/en/about` for a second language | One more deployment with the country option, such as `VITRANT_COUNTRY=at`. |

### A deployment serves one origin

A deployment without a country serves the address of the site: the Global tags and every country without a domain. A deployment with a country serves the tags of that country alone, on its domain.

| Function of `@vitrant/core` | Returns |
| --- | --- |
| `servedLocales(site, country?)` | The language tags this deployment serves. |
| `servesLocale(site, locale, country?)` | Whether it serves one tag. |
| `deploymentCountryOf(site, country)` | The country record of the deployment, or `undefined`. |
| `deploymentCountryProblem(site, country)` | A sentence when the country option cannot be served, else `undefined`. |
| `deploymentOrigin(site, country?, named?)` | The origin of this deployment. `named` wins. |

A request for a tag that another deployment serves answers a 301 to the full address on that origin. Its resolution holds only `kind`, no content. The integrations do this. When you build your own server, use `resolveServed()` and pass `country`.

| Message | Cause | Fix |
| --- | --- | --- |
| `The option "country" names a country the site does not list. Add the country to the site under Countries, or remove the option.` | Wrong code. | Correct the code or add the country. |
| `The option "country" names a country without a domain. A deployment for one country serves its domain. Give the country a domain under Countries, or remove the option, so this deployment serves the country on the address of the site.` | The country has no domain. | Give it a domain, or remove the option. |
| `A site with countries names the language in the path of an address. Put the language in the path first, under Languages.` | An editor adds a country to a site with a language parameter. | Change **Language in addresses** to **In the path**. |
| `A site with countries needs the language in its addresses. Choose "In the path" under Languages first.` | An editor adds a country to a site with `never` mode. | The same. |

### The country switch

`countryVersions` of the page state lists the versions of the current page by country: `{ country, locale, href }[]`. `country` is a country code or `global`. `countryVersionsOf(site, origin, appBase, resolution)` gives the same list.

- Show the switch only when the list has entries.
- `href` can be a full URL on another domain. Use a plain anchor for it, never a client router link.
- A Global page that a country shows has the address of the country and is its own canonical URL.

```ts
import { countryNameOf, countryOfLocale, GLOBAL_COUNTRY, localeTimeZone, type SiteCountry } from '@vitrant/core'

export function describeLocale(site: { countries?: readonly SiteCountry[]; timeZone?: string }, locale: string) {
  const code = countryOfLocale(site, locale) ?? GLOBAL_COUNTRY
  return { country: countryNameOf(code), timeZone: localeTimeZone(site, locale) }
}
```

### Dates, numbers, and zones

The languages and countries of the site decide every format. There is no separate setting for formats. Never write a fixed locale, currency, or time zone into your code.

| Value | Format it with |
| --- | --- |
| Number, date, time | `Intl` and the `locale` of the page, such as `context.locale` |
| A day without a time (`YYYY-MM-DD`) | `timeZone: 'UTC'`, so the day stays the same day everywhere |
| A time | `timeZone: localeTimeZone(site, locale)`: the zone of the country, else the zone of the site, else UTC |
| An amount of money | `currencyOfLocale(site, locale)` of `@vitrant/core`: the currency of the country in the tag |

- `site` is an object with `countries` and `timeZone`. `source.describeSite()` returns both. The public configuration of some integrations has the countries and not `timeZone`. The files of your stack say so.
- `currencyOfLocale()` returns nothing for a Global page, whose tag names no country. Then take the currency from the content, for example from a field of the block, or write the number without a currency.
- A country that shows the Global page shows the amount of that page. Give the country its own version when its amount or currency differs.
- Never use the zone of the server.

To verify: open an address of each country, check the canonical link and the switch, and open a Global page that a country shows.

## Delivery modes

Read this when you decide whether a page is built once, cached for a time, or rendered for each request.

### The three modes

| Mode | Label in the admin | When the page renders | After a publish |
| --- | --- | --- | --- |
| `prerendered` (default) | **Prerendered** | At build, or at the first request and then cached | Changes after the revalidation call, or with the next build for static files |
| `on-demand` | **On demand** | At a request, then cached for `revalidateSeconds` | Changes after the call, or after the cache time |
| `server-rendered` | **Server rendered** | At each request in the server | Changes at once |

### Choose a mode

| Situation | Mode |
| --- | --- |
| Few pages that change rarely, and a build can follow a change | `prerendered` |
| Many pages, or frequent publishes | `on-demand` |
| The answer depends on the request, such as rules about the visitor | `server-rendered`, which Vitrant forces for such a page |
| A static host without a server | `prerendered` for all routes, see [Static generation](#static-generation) |
| A language parameter | `on-demand` or `server-rendered` |

### The configuration

```ts
import { deliveryModeFor, parseDeliveryConfig } from '@vitrant/core'

const delivery = parseDeliveryConfig({
  defaultMode: 'prerendered',
  routes: [{ pattern: '/articles/**', mode: 'on-demand', revalidateSeconds: 300 }],
})

const mode = deliveryModeFor(delivery, '/articles/first')
```

| Key | Type | Default | Effect |
| --- | --- | --- | --- |
| `defaultMode` | `'prerendered' \| 'on-demand' \| 'server-rendered'` | `prerendered` | The mode of every path without a rule. |
| `routes` | `{ pattern, mode, revalidateSeconds? }[]` | `[]` | Rules for paths. |
| `revalidateSeconds` | `number` | `60` | The cache time of an on-demand page. |

A pattern is a content path. `*` matches one segment. `**` matches any depth, the path before it included, so `/articles/**` also matches `/articles`. The most specific rule wins. `parseDeliveryConfig()` throws `The delivery configuration is not valid: ...` for a bad value.

`deliveryModeFor(config, path)` returns `{ mode, revalidateSeconds, rule? }`. Pass a content path, not an address.

### How a page decides its mode

Use `deliveryModeOfSnapshot(config, snapshot)` after you read the page. It returns `server-rendered` for a page with `requestPhase` and for a file route with delivery `proxy`. Else it returns the result of `deliveryModeFor()`.

- Never cache a page with `requestPhase` as the setting of the site says. It holds rules for each visitor.

### Admin and frontend declare modes

The card **Delivery** in the site settings, section **Frontend and delivery**, has **Default mode**, **Route rules**, and **Revalidate after**. The frontend declares its own `delivery` in its options, and the manifest carries it. The admin shows a note when they differ, and offers **Use the frontend's values**. The server serves what the frontend was built with. A change in the admin alone changes no cache behaviour of the frontend.

The manifest can also say how an integration serves each mode (`deliverySupport`): `full`, `per-instance`, `cache-in-front`, or `unsupported` with `servedAs`. The API refuses a save that newly uses an unsupported mode. The files of your stack name the values of its integration.

`recommendDeliveryMode(inputs)` returns `{ mode, occupancy, threshold, reasons, inputs }` from `{ medianRenderSeconds, pathsPerPublish, publishesPerHour, fullRebuildSeconds?, deployWindowSeconds?, requestPhaseConditions? }`.

## Cache headers and revalidation

Read this when you set cache headers, put a CDN in front, or receive the publish webhook.

### The headers

| Function of `@vitrant/core` | `cache-control` | Use for |
| --- | --- | --- |
| `pointerCacheHeaders(tags, 'prerendered', seconds)` | `public, max-age=0, must-revalidate, s-maxage=31536000` | A page that changes with a publish and is purged by the webhook |
| `pointerCacheHeaders(tags, 'on-demand', seconds)` | `public, max-age=0, must-revalidate, s-maxage=N, stale-while-revalidate=N` | A page with a cache time. `server-rendered` gives the same form. |
| `immutableCacheHeaders()` | `public, max-age=31536000, immutable` | A versioned object that never changes |
| `noStoreHeaders()` | `no-store` | Previews and drafts |
| `redirectCacheControl(existing?)` | `max-age=0, must-revalidate`, or `max-age=0` in front of an existing rule | Every redirect |

`pointerCacheHeaders()` also sets `surrogate-key` (tags with spaces) and `cache-tag` (tags with commas).

```ts
import { type DeliveryConfig, deliveryModeOfSnapshot, pointerCacheHeaders, type Snapshot } from '@vitrant/core'

export function pageHeaders(delivery: DeliveryConfig, snapshot: Snapshot & { path: string }) {
  const { mode, revalidateSeconds } = deliveryModeOfSnapshot(delivery, snapshot)
  return pointerCacheHeaders(snapshot.tags, mode, revalidateSeconds)
}
```

- Never give a redirect a long cache life. A browser keeps a bare 301 for ever and can loop after the site changes its address form. `redirectControlOf(status, currentCacheControl)` returns the header a redirect must get, or `undefined` when nothing must change.
- Never cache a preview, a draft, or the edit page.
- A 404 answer gets `max-age=0, must-revalidate` and `x-robots-tag: noindex`.
- A page with rules about the visitor gets the headers of [The cache rule](#the-cache-rule).

### Cache tags

| Tag | Meaning |
| --- | --- |
| `site:<siteId>` | Everything of one site |
| `entry:<entryId>` | Every page that shows the entry |
| `template:<name>` | Pages of one template |
| `asset:<assetId>` | Pages that show an asset |
| `query:<hash>` | Pages with a listing of that query |
| `locale:<siteId>:<locale>` | Every read answer of one language |

`@vitrant/core` builds them with `siteTag`, `entryTag`, `templateTag`, `assetTag`, `queryShapeTag`, and `localeTag`.

### Set up the webhook

A publish sends a signed webhook to the frontend. The route of an integration is `POST /_vitrant/revalidate` (`REVALIDATE_ROUTE`).

1. In the admin, open **Webhooks** in the settings of the site and choose **Add webhook**.
2. Enter the URL `https://www.example.com/_vitrant/revalidate`.
3. Choose the events `entry.published`, `entry.unpublished`, `site.languages-changed`, and `site.redirects-changed`. Add `site.records-changed` when the frontend serves record sources.
4. Copy the secret. The admin shows it once. It is long and random.
5. Set the secret as `VITRANT_WEBHOOK_SECRET` for the frontend server and restart it.
6. Choose **Send test**. The delivery shows as delivered.
7. Publish a page and check that the new content is on the site.

A webhook belongs to one site. A frontend that serves three sites needs one webhook in each. For one deployment that serves them, read [One webhook secret for several sites](#one-webhook-secret-for-several-sites) first.

The API sends only to public addresses. For a frontend on a private network or on `localhost`, the operator of Vitrant must set `VITRANT_WEBHOOK_ALLOW_TARGETS` to its exact origin, or `VITRANT_WEBHOOK_ALLOW_PRIVATE=allow`. When Vitrant cannot reach the public address of a site, an administrator sets **Origin the server calls** under **Internal address** of the card **Site address**. Vitrant then sends the webhooks under the public address to that origin.

| Message in the delivery log | Cause | Fix |
| --- | --- | --- |
| `The receiver has a private or reserved address. The server sends webhooks only to public addresses. To allow private addresses, the operator sets VITRANT_WEBHOOK_ALLOW_PRIVATE=allow, or lists the exact target in VITRANT_WEBHOOK_ALLOW_TARGETS.` | A private target. | Allow the target on Vitrant. |
| `The receiver answered 307 with a redirect. A webhook does not follow a redirect. Enter the final address as the URL.` | The URL redirects. The number is the status. | Enter the final URL. |
| Status 401 | Wrong secret, or a clock that differs by more than 5 minutes. | Set the secret of this webhook, and check the clock. |
| Status 503 | The frontend has no secret. | Set `VITRANT_WEBHOOK_SECRET`. |

A secret that someone sets through the write API can be shorter than 16 characters. It works. The answer of that call then has a `warnings` field, `secretHint` shows no characters, and the frontend server warns at start. Use 16 or more random characters.

Vitrant tries a delivery six times, with waits of 30 seconds, 2, 8, 32, and 128 minutes. Each attempt times out after 10 seconds. Answer 2xx quickly.

### What Vitrant sends

The request is a `POST` with a JSON body and these headers:

| Header | Value |
| --- | --- |
| `x-vitrant-event` | The event name |
| `x-vitrant-delivery` | The id of the delivery |
| `x-vitrant-timestamp` | The time of sending |
| `x-vitrant-signature` | `sha256=` and the hex HMAC-SHA256 of the timestamp, a dot, and the raw body, with the secret of the webhook |

Every body has `event`, `deliveryId`, `siteId`, and `occurredAt`. A body has `correlationId` when the request that started the change had an id. A publish adds `paths`, a list of `{ path, locale? }`, and so does `site.republished`. When a publish would name more than 200 pages, `paths` is empty and `locales` names the languages.

`entry.published` and `entry.unpublished` also name the page and who changed it. `site.republished` names no page and has no `entryId`. It holds `jobId`, `deploymentId`, and `pages`, the number of pages it published again.

| Key | `entry.published` | `entry.unpublished` | What it holds |
| --- | --- | --- | --- |
| `entryId` | Always | Always | The id of the page. A publish of several pages sends one event for each page. |
| `version` | Always | Never | The version of the page that is live after the publish, a text such as `1.2`. |
| `locale` | Always, except from a launch | Always, except from a launch | The language of the page. |
| `jobId` | Always | Only from a launch | The id of the job that sent the event. |
| `requestedBy` | Left out when nobody asked for the publish: a republish after a new version of a file, or after a change of countries or rules | Always | The id of the person who asked. A scheduled change has the value `scheduler`. |
| `launchId` | Only from a launch | Only from a launch | The id of the launch. |

Ignore each key that you do not know. To drop a cache, use `paths` and `locales`.

A background job sends `site.republished` once for each site, when an activation that raises a schema version has published its live pages again. A subscription that lists `entry.published` and belongs to no extension gets it too, so the webhook of a frontend needs no change. The three adapters drop each path and each language of the call, whatever the event is.

| Event | `paths` | `locales` | What to drop |
| --- | --- | --- | --- |
| `entry.published`, `entry.unpublished` | Every page that changed: the page, the old address of a move, listings, pages that link it, and other language versions when an address is new or gone | Languages, in place of paths, for more than 200 pages | The cached renders of the paths, or of the languages. Also the menus, redirects, and file table of those languages. |
| `site.redirects-changed` | Each changed redirect address per language | Languages, in place of paths, for more than 200 | The redirect table and the cached render of each address |
| `site.records-changed` | Each live page that shows a changed record | Languages, in place of paths, for more than 200 pages | The cached render of each path. See [Record sources](#record-sources) |
| `site.languages-changed` | Empty | The languages whose pages are wrong now. `tags` holds their language tags and `changed` the changed settings. | Every cached render of those languages. Prerendered files need a new build. |
| `site.republished` | Each page that a model change published again | The languages whose settings it published again. For more than 200 pages: the languages of all pages, in place of paths | The cached render of each path, or of each language. Also the menus, redirects, and file table of those languages |
| `webhook.test` | None | None | Nothing |

A subscription can also list `asset.replaced`, `review.requested`, `review.withdrawn`, `review.approved`, `review.rejected`, `entry.assigned`, `launch.activated`, and `launch.rolled-back`. A frontend needs none of them. `asset.replaced` is never sent: a new version of an asset publishes the pages again, and those send `entry.published`. Answer 2xx for an event you do not know, and purge by `paths` and `locales` alone.

A language change of the address form does not reach the build of a frontend. Build and deploy again after a change of **Languages**, **Countries**, or **Site address**.

### Verify a call

`verifyRevalidateCall()` is in the Node entry only. Read the body as raw text. Never parse and serialize it before the check, because the signature covers the bytes.

```ts
import { revalidatedLocalesOf, revalidatedPathsOf, type RevalidateSite, verifyRevalidateCall, WEBHOOK_HEADERS } from '@vitrant/core/server'

export async function revalidate(
  request: Request,
  site: RevalidateSite,
  basePath: string,
  secret: string | undefined,
  purge: (paths: readonly string[], locales: readonly string[]) => Promise<void>,
): Promise<Response> {
  const verdict = verifyRevalidateCall(
    {
      body: await request.text(),
      timestamp: request.headers.get(WEBHOOK_HEADERS.timestamp) ?? undefined,
      signature: request.headers.get(WEBHOOK_HEADERS.signature) ?? undefined,
      secret,
    },
    new Date(),
  )
  if (!verdict.ok) {
    return new Response(verdict.reason, { status: verdict.status })
  }
  await purge(revalidatedPathsOf(site, verdict.request.paths, basePath), revalidatedLocalesOf(site, verdict.request))
  return new Response(null, { status: 204 })
}
```

The verdict is `{ ok: true, request: { paths, locales, event, siteId? } }` or `{ ok: false, status, reason }`:

| Status | Reason | Cause |
| --- | --- | --- |
| 503 | `This site has no webhook secret, so it accepts no revalidation. Set VITRANT_WEBHOOK_SECRET to the secret of the webhook in the environment of the server, and start the server again.` | No secret is set. |
| 401 | `The call carries no timestamp or signature.` | Headers are missing. |
| 401 | `The timestamp is too old or too new.` | More than 5 minutes difference. |
| 401 | `The signature does not match.` | Wrong secret, or a changed body. |
| 400 | `The body is not JSON.` | Bad body. |

`revalidatedPathsOf(site, paths, basePath?)` turns content paths into the addresses this deployment serves, without a query. With `basePath`, each address starts with it, as a cache names the page. It leaves out languages the deployment does not serve. With a language parameter, all languages of a path share one pathname. `revalidatedLocalesOf(site, request)` lists each language the call concerns once. Purge by tags with your own cache, if it supports them.

The lower functions are `signWebhookBody(timestamp, body, secret)`, `verifyWebhookSignature(timestamp, body, secret, signature)`, and `isFreshTimestamp(timestamp, now, maxSkewMs?)`. `webhookSecretOf(options, env)` returns the option `webhookSecret`, else `VITRANT_WEBHOOK_SECRET`. `webhookSecretWarning(secret, subject)` returns the warning sentence for a secret of fewer than 16 characters (`RECOMMENDED_WEBHOOK_SECRET_LENGTH`), else `undefined`. Log it at start. `subject` names the secret, such as `VITRANT_WEBHOOK_SECRET`.

- Never accept a revalidation call without the check.
- Never use the webhook secret for anything else.

## Static generation

Read this when you build the site into files for a static host.

### What a build writes

A static build lists the published pages with `listRoutes()` of the content source and renders each one. The API or the snapshot store must be reachable and must hold the published site.

- Every published page of every served language is listed, whatever its delivery mode. A page with a mode that renders on request becomes a file that changes only with the next build.
- A site with `never` mode lists the default language only.
- File routes are not in the list. See [File routes](#file-routes).
- The not-found page of the default language is written as `/404.html`. Each language with a path prefix gets `/<prefix>/404.html`.

### What cannot be static

| Feature | In static files |
| --- | --- |
| A language parameter | Not possible. The build stops. |
| Previews, the site preview, the edit page with drafts | Need a server |
| The revalidation route, the forms relay, the search route | Need a server |
| Rules about the visitor | Decided once at build, for a visitor in no audience with the first part of each experiment |
| Several sites by address | Not possible. A static build serves one site. |
| File routes with delivery `proxy` | Need a server |
| Redirects | Only if your host can apply them |

An editor who needs the canvas needs a server deployment. Keep a server for the editor when you publish static files for visitors. [integration.md](./integration.md#static-output) says what your integration writes.

### The functions

`generationRoutesOf(input, source)` returns `{ pages, notFound, frozen }`. `input` is `{ static, siteId, site, delivery, appBaseUrl }`. `pages` are addresses below the app base. `notFound` is `{ route, fileName }[]`. `frozen` counts pages whose mode renders on request. It answers no route when `static` is `false`. `generationSourceOf(config, env, variablePrefix)` builds the source from the configuration, with the variables `<prefix>SOURCE`, `<prefix>API_URL`, and `<prefix>SNAPSHOT_DIRECTORY` applied. Both are in the Node entry.

`notFoundRoutesOf(site, appBaseUrl)` lists the not-found routes: the address of the content path `/_vitrant/not-found` in each language. The route resolves to `not-found` and renders the 404 entry. `generatedFileOf(notFound, route, status?, shellRoute?)` names the file the build writes for a route.

| Message | Cause | Fix |
| --- | --- | --- |
| `A generated site is one file per path, so a parameter cannot choose its language. Keep the language in the path, or serve the site from a server that renders on request.` | A language parameter. Your framework can word the last part differently. | Use paths, or a server. |
| `The generation stopped, because ... did not list the published pages of site "x" in "l" (reason): start it, or set VITRANT_API_URL to the source that holds the site.` | The source is not reachable. For a snapshot source the variable is `VITRANT_SNAPSHOT_DIR`. | Start the API, or set the variable. |
| `The generation stopped, because ... lists no published page of site "x" in its default language "l": publish the site, or set VITRANT_API_URL to the source that holds it.` | Nothing is published. | Publish the home page. |

To verify: count the pages the build wrote against the published pages in the admin, open `/404.html`, and open a page of each language.

## The decisions of a page

Read this when you write a server or a page component that is not given by an integration, or when you need to know what your page component receives.

An integration makes these decisions for you. Your page component receives a `VitrantPageState`.

### The page state

```ts
import type { VitrantPageState } from '@vitrant/core'

export function describePage(state: VitrantPageState): string {
  return `${state.status} ${state.snapshot.path ?? ''} ${state.renderMode}`
}
```

| Key | Type | Meaning and what you do |
| --- | --- | --- |
| `status` | `'page' \| 'not-found'` | `not-found` means that `snapshot` is the 404 entry. Render it like a page. The server answers 404. |
| `snapshot` | `Snapshot` | The content. |
| `renderMode` | `'production' \| 'preview' \| 'edit'` | Show the preview notice in `preview`. Annotate blocks in `edit`. |
| `framed` | `boolean` | A preview inside a frame of the admin. |
| `sitePreview` | `boolean` | A page of the site preview. See [editing.md](./editing.md#the-site-preview). |
| `launch?` | `{ name, changes }` | The launch a preview shows. |
| `viewedAs?` | `string` | The words of the visitor a preview shows. See [editing.md](./editing.md#view-as). |
| `leaveAddress?` | `string` | Where leaving the preview goes. |
| `draftIssues` | `{ code?, message? }[]` | Not empty when the draft cannot render and the published page shows instead. |
| `head` | `VitrantHead` | Title, `lang`, meta, link, and script tags. See [The head of a page](#the-head-of-a-page). |
| `assetBaseUrl` | `string` | The base of image and file URLs. |
| `languageVersions` | `{ locale, href }[]` | The language switch. |
| `countryVersions` | `{ country, locale, href }[]` | The country switch. |

`describeDraftIssues(issues)` gives the sentence for a preview notice. It starts with `The draft cannot render, so the published page is shown.` Never show draft issues to a visitor of the live site. They occur only in a preview.

### Build the state yourself

```ts
import {
  type ContentSource,
  livePageStateOf,
  type LocaleSite,
  type PageInputSettings,
  pagePropsOf,
  redirectTargetOf,
  resolveServed,
  splitLocale,
  unavailableOf,
} from '@vitrant/core'

export async function answerPage(source: ContentSource, settings: PageInputSettings & LocaleSite & { notFoundPath: string }, url: URL) {
  const split = splitLocale(settings, decodeURI(url.pathname), url.search)
  const resolution = await resolveServed(source, settings, split.path, split.locale)
  const unavailable = unavailableOf(resolution)
  if (unavailable !== undefined || resolution.kind === 'site-not-found') {
    return { status: 503 as const }
  }
  if (resolution.kind === 'redirect') {
    const location = redirectTargetOf(settings, split.locale, resolution)
    return { status: resolution.status, location: settings.basePath.replace(/\/+$/, '') + location }
  }
  if (resolution.snapshot === undefined) {
    return { status: 404 as const }
  }
  const state = livePageStateOf(resolution, resolution.snapshot, settings, split)
  return { status: resolution.kind === 'not-found' ? 404 : 200, props: pagePropsOf(state, settings, split) }
}
```

`PageInputSettings` is the language and address settings of the site plus `assetBaseUrl` and `basePath`, and `siteUrl` and `country` when you have them. `LocaleSite` adds the list of `locales`.

The sample leaves out three things that an integration does: the redirects between address forms ([Languages](#redirects-between-address-forms)), file routes ([File routes](#file-routes)), and rules about the visitor ([Rules about the visitor](#rules-about-the-visitor)). Add them in that order. It also does not catch an error of the source: catch it and answer 503.

| Function | Use it for |
| --- | --- |
| `livePageStateOf(resolution, snapshot, settings, split)` | A published page. The canonical origin comes from the settings, never from the request. |
| `requestPageStateOf(resolution, snapshot, settings, { origin, hosted, pageUrl })` | A page that is rendered for one request, such as a preview. |
| `pageStateOf(resolution, snapshot, input)` | The lower function with every input named. |
| `pagePropsOf(state, settings, split)` | `{ state, address }`, the props of a page component. |
| `requestOriginOf(headers, { trustProxy, protocol? })` | `{ origin, hosted }` of a request. It reads `X-Forwarded-Host` and `X-Forwarded-Proto` only with `trustProxy: true`. |
| `siteOriginOf(site, request?)` | The origin for `robots.txt` and other absolute addresses. |
| `unavailableOf(resolution)` | `{ statusCode: 503, statusMessage: 'This site is not available.' }` for `site-not-found`. |

### Not found, errors, and an empty site

| Case | Status | What the visitor sees |
| --- | --- | --- |
| No page, and a 404 entry exists | 404 | The 404 entry in its language |
| No page and no 404 entry | 404 | Your own plain error page. Always provide one. |
| The content source cannot be reached | 503 with `retry-after: 5` and `no-store` | An error page |
| The site does not exist in Vitrant | 503 | `This site is not available.` |
| A language the deployment does not serve, in a handler route | 404 | `The locale "x" is not served.` |
| An unknown block type | 200 | The block is left out |
| An empty page | 200 | The layout with no blocks |

Never answer 404 when the content source fails. A search engine and a CDN would drop a page that exists. `SOURCE_UNAVAILABLE` holds the 503 answer of the handler routes: status, sentence `The content source cannot be reached. Try again in a few seconds.`, and headers.

### The request before the page

A server in front of a framework can decide the status of a request before it renders. `requestDecisionOf(input, site, lookups)` returns `continue`, `rewrite`, `redirect`, `render`, `file`, or `unavailable`. [integration.md](./integration.md#the-catch-all-page) describes the routes that use it. `createTablesCache({ read, ttlMs, retryMs? })` and `readRouteTables(source, locale)` keep the published routes and redirects in memory for it. The cache reads once for concurrent requests, keeps the last good value when a read fails, tries again after 5 seconds, and `clear()` makes it stale.

To verify: request a page, a redirected address, and a missing address with `curl -I`, and check the status of each.

## File routes

Read this when editors publish files, such as a price list, at an address of the site.

### What the editor sees

A template of the kind `file` makes a file route. The editor fills:

| Field | Meaning |
| --- | --- |
| **File** | The asset (required). |
| **Download name** | The file name of the download, up to 255 characters. |
| **In the browser** | **Open in the browser** (default) or **Download**. |
| **Delivery** | **Redirect to the file** (default) or **Serve from this address**. |
| **List in the sitemap** | Off by default. |
| **Also serve without the language in the address** | For a printed address that must keep working. |

Types that a browser cannot show safely always download. PDF, plain text, images other than SVG, common audio, and MP4 and WebM video can open in the browser. A site can limit which types it serves.

[content-model.md](./content-model.md#templates) says how to declare the template.

### What the frontend answers

The server answers a file route for GET and HEAD requests, before the page. A request in a frame with the preview cookie goes to the page instead, so the editor sees the draft.

| Delivery | Answer |
| --- | --- |
| Redirect | 302 to the signed original below the file base, with the cache headers of the delivery mode of the path |
| Proxy | The bytes of the original from the asset base, with `content-type`, `content-disposition`, `x-content-type-options: nosniff`, and the headers of the `server-rendered` mode. Byte ranges pass in both directions. An upstream error answers 502. |

The file base is the base URL of redirects: the asset base URL, else `VITRANT_ASSET_BASE_URL`, else `/_vitrant/assets` on your own site (`fileRedirectBaseOf(options, env)`). With `/_vitrant/assets`, your server proxies the originals. `assetFileUpstreamOf(urlPath, apiUrl)` maps only `/_vitrant/assets/<assetId>/file` to the API and nothing else, so the route cannot be used to load other URLs.

```ts
import {
  type ContentSource,
  createFileTableCache,
  type DeliveryConfig,
  fileAnswerOf,
  fileRequestOf,
  findFileRoute,
  type LocaleSite,
} from '@vitrant/core'

export function fileHandler(source: ContentSource, site: LocaleSite, delivery: DeliveryConfig, siteId: string, assetBaseUrl: string) {
  const tables = createFileTableCache({ read: (locale) => source.files(locale), ttlMs: 60_000 })
  return async (method: string, urlPath: string) => {
    const asked = fileRequestOf(method, urlPath, site)
    if (asked === undefined) {
      return undefined
    }
    const route = await findFileRoute(site, asked, (locale, path) => tables.route(locale, path, { fresh: false }))
    return route === undefined ? undefined : fileAnswerOf(route, { siteId, assetBaseUrl, delivery })
  }
}
```

`urlPath` is the path and query of the request without the app base. Pass the prefixes your framework serves as the fourth argument of `fileRequestOf()`, in lower case.

| Function | Returns |
| --- | --- |
| `fileRequestOf(method, urlPath, site, frameworkPrefixes?)` | `{ locale, path, prefixed }`, or `undefined` when this cannot be a file. |
| `findFileRoute(site, request, route)` | The published file route. It also looks for a route without language in the other languages. |
| `fileAnswerOf(route, { siteId, assetBaseUrl, redirectBaseUrl?, delivery })` | `{ kind: 'redirect', status, location, headers }` or `{ kind: 'proxy', url, headers }`. |
| `upstreamRequestHeaders(headers)` | The `range` and `if-range` of the visitor for the upstream request. |
| `upstreamFileHeaders(response.headers)` | The headers of the upstream answer to copy. |
| `proxiedFileStatusOf(status)` | 200, 206, or 416. `undefined` means answer 502. |
| `fileBaseUnder(appBaseUrl, redirectBaseUrl)` | A relative file base with the app base in front. |
| `fileTableReadOf(cookie, framed)` | Whether to read the table, and fresh or not. |
| `formerFileRedirectOf(site, request, route, appBaseUrl)` | The redirect of an old address of a file with the former language parameter. |
| `createFileTableCache({ read, ttlMs })` | `route(locale, path, { fresh })` and `clear(locales?)`. Clear it on the revalidation call. |

A file route is also a resolution of `kind: 'file'`. A client router that meets it must load the file, not render a page: `fileNavigationOf(resolution, assetBaseUrl)` gives `{ to, redirectCode: 302 }`. Link to a file route with a plain anchor.

To verify: publish a file route, then run `curl -I https://www.example.com/your-file.pdf`.

## Redirects

Read this when pages move, or when you import redirects from an old site.

### Who creates them

| Source | How |
| --- | --- |
| A rename | An editor changes the path of a published page. Vitrant stores a 301 from the old path. It is live with the publish of the page. |
| The admin | **Add redirect** under **Redirects**. The change is live at once. |
| A CSV import | Columns `locale,from,to,status` in any order. `status` is optional and defaults to 301. |

`from` and `to` are content paths of one language. A status is from 300 to 399. A country takes the Global redirects of its language.

### How the frontend answers

A redirect is a resolution of `kind: 'redirect'` with `to` and `status`. The address of `to` gets the language form with `redirectTargetOf(site, locale, resolution)`, and then your app base. Keep the status of the editor. Set `cache-control` with `redirectCacheControl()`.

- Always answer a redirect from the server. A client-only redirect is not seen by a search engine.
- A page that is published at `from` wins over the redirect, because the exact page is first in the order of resolution.
- An address that no longer has a page and has no redirect answers 404.

To keep a redirect table in memory, read `source.redirects(locale)` and clear it on `site.redirects-changed` and on publish events. A frontend that asks `resolve()` on each request needs no table.

To verify: add a redirect in the admin, then `curl -I` the old address. It answers the status and the `location`.

## The sitemap

Read this when your site serves `sitemap.xml` or `robots.txt`.

`sitemapOf(source, site, origin, appBase)` returns the entries of this deployment. `site` is a `LocaleSite` plus `notFoundPath`, `url?`, and `country?`.

```ts
import { type ContentSource, type SiteDescription, sitemapOf } from '@vitrant/core'

const XML_ESCAPES: Record<string, string> = { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&apos;' }

const escapeXml = (value: string) => value.replace(/[&<>"']/g, (char) => XML_ESCAPES[char] ?? char)

export async function sitemapXml(source: ContentSource, site: SiteDescription, origin: string, appBase: string) {
  const entries = await sitemapOf(source, site, origin, appBase)
  const urls = entries.map((entry) => {
    const alternates = entry.alternates
      .map((alternate) => `<xhtml:link rel="alternate" hreflang="${escapeXml(alternate.hreflang)}" href="${escapeXml(alternate.href)}"/>`)
      .join('')
    const lastModified = entry.lastModified === undefined ? '' : `<lastmod>${escapeXml(entry.lastModified)}</lastmod>`
    return `<url><loc>${escapeXml(entry.loc)}</loc>${lastModified}${alternates}</url>`
  })
  return `<?xml version="1.0" encoding="UTF-8"?><urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9" xmlns:xhtml="http://www.w3.org/1999/xhtml">${urls.join('')}</urlset>`
}
```

An entry is `{ loc, locale, path, lastModified?, alternates: { hreflang, href }[] }`.

- It lists every published page of the served languages, and file routes with **List in the sitemap**.
- It leaves out the not-found page.
- It lists pages that are hidden from search engines too. An entry holds no robots value, and `sitemapOf()` does not read the robots field of a page.
- Without an origin it is empty and asks the source nothing. Set the site address in the admin.

To leave `noindex` pages out, filter the entries before you write the file. For pages that you know, such as the search results page, filter by `path`. To follow the **Robots** field that an editor sets, read each page from a content source. This costs one read for each entry, so cache the answer of the route.

```ts
import type { ContentSource, VitrantSitemapEntry } from '@vitrant/core'

export async function indexableEntries(source: ContentSource, entries: readonly VitrantSitemapEntry[]): Promise<VitrantSitemapEntry[]> {
  const kept = await Promise.all(
    entries.map(async (entry) => {
      const answer = await source.resolve(entry.path, entry.locale)
      const robots = answer.kind === 'page' || answer.kind === 'file' ? answer.snapshot.properties['robots'] : undefined
      return typeof robots === 'string' && robots.startsWith('noindex') ? [] : [entry]
    }),
  )
  return kept.flat()
}
```

An integration can give you the entries through its own route or function. The files of your stack say which. `sitemapRoutesOf(source, locales)`, `sitemapRoutes(pages, tables)`, and `sitemapEntries({ site, country?, appBase, routes })` are the lower functions.

`robots.txt` is yours. Take the origin from `siteOriginOf()`. A site on a temporary address (see [Several sites](#several-sites)) must not be indexed.

## The head of a page

Read this when you set `<title>`, meta tags, the canonical link, or structured data.

### What Vitrant gives you

`state.head` is a `VitrantHead`: `{ title?, htmlAttrs: { lang }, meta, link, script }`. Pass all of it to the head function of your framework. An integration does this itself.

```ts
import { seoHead, type SeoHeadInput, type Snapshot } from '@vitrant/core'

export function headOf(snapshot: Snapshot, input: SeoHeadInput) {
  return seoHead(snapshot, input)
}
```

`seoHead(snapshot, input?)` returns `{ title?, meta, link, script }`.

| Input | Type | Default | Effect |
| --- | --- | --- | --- |
| `pageUrl` | `string` | none | Canonical link and `og:url`. `og:url` is written only for an absolute URL. |
| `assetBaseUrl` | `string` | none | The base for the share image. |
| `alternates` | `{ hreflang, href }[]` | none | The `hreflang` links. |
| `noindex` | `boolean` | `false` | `robots: noindex, nofollow`, for previews. |
| `temporaryAddress` | `boolean` | `false` | `robots: noindex`. |
| `withoutCanonical` | `boolean` | `false` | No canonical link, for the site preview. |

`vitrantHeadOf(snapshot, input)` adds `htmlAttrs.lang` from the `locale` of the snapshot.

### The fields an editor fills

The head reads these properties of the page. Declare them in your templates to give editors the controls.

| Property | Head output |
| --- | --- |
| `title` | `<title>` and `og:title` |
| `description` | `meta name="description"` and `og:description` |
| `canonical` | The canonical link. An editor value wins over `pageUrl`. |
| `robots` | `meta name="robots"`: `index,follow`, `noindex,follow`, `index,nofollow`, or `noindex,nofollow` |
| `ogTitle`, `ogDescription` | Override the Open Graph values |
| `ogImage` | An asset. `og:image` at width 1200. |
| `structuredData` | JSON text, written as a script of type `application/ld+json`. Invalid JSON is dropped. The `<` character is escaped. |

`structuredDataScript(value)` gives the safe text of such a script. Never write the raw property into a script yourself.

### Canonical and alternates

- The origin of the canonical link is the site URL of the options, else the domain of the country, else the site address. The request origin is used only for a request that is rendered for one visitor on a host. Set **Public address** under **Site address** in the admin.
- Without an origin the canonical link has no origin, and no `og:url` and no alternate links are written.
- Alternates need two published versions. A country adds `hreflang` for its tag, the language alone for the first country without a Global version, and `x-default`. `hreflangsOf(site, locales)` and `hreflangLinks(site, appBase, versions)` build them.
- The 404 page has no canonical link and no alternates.

The site URL option takes an origin only: scheme, host, and port. `parseSiteUrl(value)` refuses other values with `The site URL must be an absolute http or https URL, such as https://www.example.com.` or with a sentence that starts `The site URL is the origin of the site alone`. A deployment below a path sets that path as the app base of the framework, never in the site URL.

To verify: view the source of a published page and check the title, the canonical link, and one alternate for each language.

## Rendering helpers

Read this when you render a value of a block: rich text, a table, an image, a link, an embed.

`@vitrant/core` turns Vitrant values into plain data. A framework binding adds elements, components, and injection around it. Use the component or hook of your binding when it has one, because it fills the render environment for you. The files of your stack name them.

| Helper | The binding adds |
| --- | --- |
| `richTextPlanOf()` | A component that maps each item to an element, with a map you can override |
| `tablePlanOf()` | A component that draws `table`, `thead`, `tbody` |
| `vitrantImageOf()` | A hook that returns the image attributes with the environment of the page |
| `embedOf()` | A hook with consent state that updates the view |
| `createBlockContext()` | The injection of `context` into each block |
| `nodeListDecisionOf()` | The component that draws a list of nodes and slots |
| `readFormValues()`, `submitVitrantForm()` | A hook with pending and error state |

Import these names from `@vitrant/core`, which is safe in a browser bundle. The Node entry `@vitrant/core/server` loads Node modules and does not belong in a browser bundle.

A plan is plain data without functions. It survives `JSON.stringify()`, so a server can pass it to the browser. Every item of a list has a `key` that is unique among its siblings and the same on server and browser. Use it as the list key.

### Rich text

```ts
import { type RichTextPlan, richTextPlanOf } from '@vitrant/core'

const ELEMENTS: Record<string, string> = {
  paragraph: 'p',
  bulletList: 'ul',
  orderedList: 'ol',
  listItem: 'li',
  blockquote: 'blockquote',
  bold: 'strong',
  italic: 'em',
  underline: 'u',
  strike: 's',
  code: 'code',
}

const ESCAPES: Record<string, string> = { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;' }

const escapeHtml = (value: string) => value.replace(/[&<>"]/g, (char) => ESCAPES[char] ?? char)

export function planToHtml(plan: RichTextPlan): string {
  return plan
    .map((item) => {
      if (item.kind === 'text') {
        return escapeHtml(item.text)
      }
      if (item.type === 'hardBreak') {
        return '<br>'
      }
      const children = planToHtml(item.children)
      if (item.type === 'link') {
        return `<a href="${escapeHtml(item.href)}">${children}</a>`
      }
      const tag = item.type === 'heading' ? `h${item.level}` : ELEMENTS[item.type]
      return tag === undefined ? children : `<${tag}>${children}</${tag}>`
    })
    .join('')
}

export function richTextHtml(value: unknown): string {
  return planToHtml(richTextPlanOf(value))
}
```

The sample builds HTML text. In a framework, build elements instead.

`richTextPlanOf(value): RichTextPlan` returns a list of items:

| Item | Keys |
| --- | --- |
| Text | `kind: 'text'`, `key`, `text` |
| Node | `kind: 'node'`, `key`, `type`: `paragraph`, `heading`, `bulletList`, `orderedList`, `listItem`, `blockquote`, or `hardBreak`, and `children`. A heading has `level` 1 to 6. |
| Mark | `kind: 'mark'`, `key`, `type`: `bold`, `italic`, `underline`, `strike`, `code`, or `link`, and `children`. A link has `href`. |

- A plain string plans as paragraphs. Any other value that is no document plans as an empty list.
- A node type the format does not know plans its children in place.
- A link with an unsafe `href` stays plain text.
- A heading level other than 1 to 6 becomes 2.
- When your element map leaves a type out, draw its children in place.

`hasText(value)` is `true` for a string with content. `textFromDocument(value)` of `@vitrant/core` returns the plain text of a document, and `isRichTextDocument(value)` checks the shape.

Never write a rich text value or a string of Vitrant as raw HTML.

### Tables

`tablePlanOf(value)` returns `{ caption?, header, rows }`, or `undefined` for a value that is no table.

| Part | Keys |
| --- | --- |
| `header[]` | `key`, `column` (`{ key, label, align?, format? }`), `align` (default `start`), `scope: 'col'`, `label` |
| `rows[]` | `key`, `cells[]` |
| `cells[]` | `key`, `column`, `align`, `content` (a rich text plan, empty for a missing cell) |

Draw `caption` as the table caption and each header as a header cell with its `scope`. A table has at most 50 columns, 500 rows, 2000 characters per cell, and 300 characters of caption. Put a wide table in a container that scrolls sideways.

A column can have a number `format`: `{ style: 'number' | 'percent' | 'currency', decimals?, currency?, compact?, unit? }`. The plan does not apply it, and the cells show as typed. To apply it, read the number with `readTableNumber(text, locale, format)` and write it with `formatTableNumber(value, format, locale)`, both of `@vitrant/core`. Keep the typed text when `readTableNumber()` returns `undefined`. A percent cell holds a fraction after the read.

### Images

An asset field holds an `AssetRef`: `{ assetId, assetVersion?, crop?, focal?, rotate?, mirror?, format?, alt? }`. An empty `alt` means a decorative image.

```ts
import { type RenderEnvironment, vitrantImageOf } from '@vitrant/core'

export function heroImage(environment: RenderEnvironment, reference: unknown) {
  return vitrantImageOf(environment, reference, { widths: [640, 1024, 1536, 1920], sizes: '100vw', loading: 'eager' }, 'hero')
}
```

`vitrantImageOf(environment, reference, options?, blockType?)` returns `{ reference, attributes, placeholder?, focal? }`, or `undefined` when the value is no asset reference.

| Option | Type | Default | Effect |
| --- | --- | --- | --- |
| `widths` | `number[]` | The `breakpoints` of the block, else the default widths | The widths of `srcset` |
| `sizes` | `string` | `100vw` | The `sizes` attribute |
| `format` | `'auto' \| 'jpeg' \| 'webp' \| 'avif' \| 'png'` | Negotiated by the server | Forces a format |
| `alt` | `string` | Reference, then library, then empty | The alt text |
| `loading` | `'lazy' \| 'eager'` | `lazy` | The `loading` attribute |

`attributes` is `src` (the largest width), `srcset`, `sizes`, `alt`, `width?`, `height?` (after the crop), `loading`, and `decoding: 'async'`. `placeholder` is `{ colour, dataUri? }`. `focal` is `{ x, y }` from 0 to 1.

Rules:

- Always set `width` and `height` on the element, so nothing moves when the image loads.
- Always keep the `alt` of the attributes, also when it is empty.
- Set `sizes` to the real width of the image on the page.
- Use `loading: 'eager'` only for the first large image of a page.
- Paint `placeholder.colour` behind the image.
- Use `focal` for `object-position` when your layout crops: `${focal.x * 100}% ${focal.y * 100}%`.
- A missing image gives `undefined`. Draw the layout without it.

#### Allowed widths

The asset route serves only allowed widths: 64 and 160 (thumbnails), the default widths 320, 480, 640, 768, 1024, 1280, 1536, 1920, and 2560, and every width that a block schema declares in `breakpoints` of an active manifest. Any other width answers 400. A new width works after its manifest is active. A width larger than the source image is not requested.

`createImageWidthPolicy(imageWidthTable(manifest), warn?)` keeps requested widths inside the list. The integrations set it in the environment as `imageWidths`. A refused width is left out and reported once: `An image of the block "x" asks for the widths N, which the API refuses with 400. Declare them in the breakpoints of a block schema, or use widths of the default ladder: 320, 480, ...`. Fix it as the message says. `widthAllowlist(manifests)` and `imageWidths(declared, sourceWidth)` of `@vitrant/core` give the lists.

#### Asset URLs

`assetUrl(baseUrl, ref, options?, tables?)` returns a URL. `options` is `{ width?, format? }`. `tables` is `{ assets?, assetToken? }` of the snapshot.

- A URL of the asset route needs a signature that publish put into the `assets` table of the snapshot, or the asset token of the edit page. Always pass the tables. A URL that you build without them answers 401.
- Never change the query of a returned URL. The signature covers it.
- Never build an asset URL from the asset id alone.

`context.assetUrl(ref, options?)` in a block passes the tables itself. `buildSrcSet()` and `buildAssetUrl()` of `@vitrant/core` are the lower functions.

### Links

A link field holds a `LinkRef`:

| Kind | Keys |
| --- | --- |
| `internal` | `entryId`, `anchor?` |
| `external` | `href` (`http`, `https`, `mailto`, or `tel`), `rel?` |
| `asset` | `assetId` |

`resolveLink(environment, ref)` returns `{ href, external, rel? }` or `undefined`. In a block use `context.resolveLink(ref)`.

- An internal link to a page without an address returns `undefined`. Never write an anchor then: draw the text alone, or nothing.
- The `href` of an internal link has the language and not the app base. Your binding or your router adds the base.
- Join `rel` with spaces and write it as the `rel` attribute.
- An `external` link or an asset link is a plain anchor, never a client router link.

### Embeds

An embed field holds a URL. Resolve it against the provider list. Never put the URL itself into a frame.

```ts
import { createEmbedProviderRegistry, createSessionConsent, embedOf, resolveEmbed } from '@vitrant/core'

const providers = createEmbedProviderRegistry()
const consent = createSessionConsent()

export function videoEmbed(url: string) {
  const target = resolveEmbed(providers, url)
  const granted = target !== undefined && consent.granted(target.provider)
  return embedOf(target, granted, {}, async () => {
    if (target !== undefined) {
      await consent.request(target.provider)
    }
  })
}
```

`resolveEmbed(registry, url)` returns `{ provider, label, src, aspect, consent, allow?, title? }` or `undefined`. It accepts `https` only. It also takes the iframe code a provider gives, such as `<iframe src="https://..."></iframe>`, and reads its `src` first. An embed field stores what the editor pasted, so pass the stored value to it as it is. The built-in providers are YouTube (`youtube`, served from the no-cookie domain, 16:9), Vimeo (`vimeo`, with tracking off, 16:9), Google Maps (`google-maps`, 4:3), OpenStreetMap (`openstreetmap`, 4:3), CodePen (`codepen`, 16:9), and Spotify (`spotify`, 5:2). All of them need consent.

`embedOf(target, granted, { title?, loading? }, grant)` returns:

| `state` | What to draw |
| --- | --- |
| `unknown` | Nothing. The value is of no known provider. Do not link it, because it can be iframe code. |
| `consent` | A button with the provider `label` that calls `grant()`. Keep the box at the `aspect` ratio. |
| `granted` | A frame with all keys of `frame` |

`frame` is `{ src, title, loading, allow?, allowfullscreen, referrerpolicy, sandbox }`. The sandbox is `allow-scripts allow-same-origin allow-popups` and the referrer policy `strict-origin-when-cross-origin`. Write all of them.

- Never render the granted state on the server for a provider that needs consent. The server and the first browser render draw `consent`.
- `createSessionConsent()` remembers a grant for the browser tab. To use your consent tool, implement `{ granted(provider), request(provider): Promise<boolean>, subscribe(listener) }` and give it to your binding.
- This consent covers embeds only. Experiments have their own check on the server. [Consent](#consent) shows how to link the two.
- A site can allow fewer providers in the admin. The frontend must still handle `unknown`.

The administrator chooses the providers of the site under **Embeds**. Keep all built-in providers in the frontend. `requires.embedProviders` is a hard need: a site that does not allow one of these providers refuses your manifest. Leave it out. Use it only when your frontend cannot work without a provider.

### The block context

`createBlockContext(node, environment)` builds what a block receives:

| Key | Meaning |
| --- | --- |
| `siteId`, `locale`, `route`, `renderMode` | The page |
| `nodeId`, `occurrenceId` | The node. `occurrenceId` is unique on the page, also when one node appears twice. |
| `headings` | `{ nodeId, occurrenceId, anchor, level, text }[]` of the page |
| `entry.properties` | The properties of the page |
| `experiments` | See [What a block sees](#what-a-block-sees) |
| `assetUrl(ref, options?)` | A signed asset URL |
| `resolveLink(ref)` | A link |

The `RenderEnvironment` behind it is `{ siteId, locale, route, renderMode, links, headings?, properties?, experiments?, imageWidths?, assetBaseUrl, assets?, assetToken? }`. Build it from the snapshot when you render without a binding.

Use `headings` for a table of contents, and set `id` on each heading to its anchor. `isEditMode(renderMode)` is `true` on the edit page.

### Nodes and the registry

`createBlockRegistry(components)` and `mergeBlockRegistries(...registries)` map a block type to your component. A later registry wins.

`nodeListDecisionOf(node, renderMode, registry)` says what to draw for one node:

| `action` | Outside edit mode | In edit mode |
| --- | --- | --- |
| `omit` | A hidden block, an unresolved reference, a quarantined block, or an unknown type | Not used for these |
| `block` | Draw the component | Draw the component with annotations |
| `reference` | Draw the `content` slot | Draw the slot inside an annotated element |
| `unresolved-reference` | Never | Draw a placeholder with the `reason` |
| `unknown-block` | Never | Draw a placeholder with the `type` |

A custom node renderer must follow this table. See [editing.md](./editing.md#annotations).

## Record sources

Read this when a block shows records of a system outside Vitrant, for example products with a price. The content stores only `{ source, id, label }` for each record. The page reads the values when it renders, so a change of a price shows with no publish. [content-model.md](content-model.md#record) describes the field. A service in any language can offer the records too. See [extensions.md](extensions.md).

### Sources

A record source has a `label` (`{ one, other }`), a `search(text, context)` function for the picker, and a `get(ids, context)` function for the render. `defineSource<T>()` returns its input and types `T`, the values of a record. `get` returns an object that maps each id it knows to its values, or `{ items, maxAge? }`. An id it does not know is left out. `maxAge` is a whole number of seconds that a page may keep the values. `context` is `{ siteId, locale, country?, limit? }`.

A project keeps its sources in one file. Each export is a source, and the export name is the source id. The id uses lowercase letters, digits, `-`, and `.`. `recordSourcesOf(exports, warn)` reads the exports and leaves out an export that is no source.

A source is also an extension when an administrator connects its address, or when a development connection announces it. In both cases Vitrant calls it over HTTP. Your frontend calls its own sources in the same process, with no HTTP call.

To show the records of a standalone extension, export `httpSource({ url, secret, source })` of `@vitrant/core/server` from the sources file. It has the shape of `defineSource()` and calls that extension over HTTP, signed as Vitrant signs a call. See [The values on a page](extensions.md#the-values-on-a-page).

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
- A server that runs on several instances passes `callMemory`, an object with `remember(once, until)` that all instances share, such as a table with a unique key. It answers `true` for a new value and `false` for a value it holds, or a promise of either. See [The call signature](./extensions.md#the-call-signature).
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
    ...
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

## Site search

Read this when visitors search the site.

### The settings

An administrator sets the search under **Search** in the settings of the site:

| Mode | Label in the admin | Meaning |
| --- | --- | --- |
| `off` (default) | **Off** | Visitors cannot search. |
| `published` | **Published index** | Publish writes an index into the snapshot store. No extra service. |
| `server` | **Server index** | The API answers from its own index. The API must run. |

**Results path** is the content path of your results page, such as `/search`. It is the same path in every language, so a visitor opens `sitePathUrl(site, locale, resultsPath)`.

The frontend declares the search it serves with the option `search: { mode, resultsPath? }`. The declaration goes into the manifest.

### The answer

```ts
import type { ContentSource } from '@vitrant/core'

export async function search(source: ContentSource, text: string, locale: string) {
  const answer = await source.search({ text, locale, limit: 20 })
  return answer.available ? answer.hits : []
}
```

| Answer | Keys |
| --- | --- |
| Available | `available: true`, `mode`, `query`, `hits`: `{ path, title, summary?, score }[]` |
| Not available | `available: false`, `mode`, `reason`, `hits: []` |

| `reason` | Meaning | What to show |
| --- | --- | --- |
| `search-off` | The mode is off | Hide the search box, or say that search is off |
| `not-indexed` | The index is not built yet | "Search is not ready" |
| `index-unavailable` | The server index is down, or a snapshot source reads a site in server mode | "Search is not available now". The API answers 503. |

- `path` of a hit is a content path. Write the link with `sitePathUrl()` and the app base.
- All words must match. The last word also matches as a prefix. At most 8 words count.
- The default limit is 10 and the maximum is 50.
- An empty query gives no hits. Show no results list then.
- `title` and `summary` are plain text. Write them as text.
- A page with `noindex` in its robots field is not in the index.
- Text of a block for an audience, or of another part of an experiment than the first, is not in the index.
- The index updates after a publish or an unpublish, in a background job. The job builds the index of that language again from all published pages, with the active manifest.
- A new manifest alone does not change the index. After you change `searchable`, change one page in each language and publish it.

### The search route

An integration serves `GET /_vitrant/search?q=&locale=&limit=` from the content source, so the browser never calls Vitrant. [integration.md](./integration.md#the-search-route) describes it. `searchRequestOf(params, settings)` reads the parameters and refuses a locale that is not served.

A browser that reads the index itself, without a server, uses `queryPublishedIndex()` of `@vitrant/core` with a loader for the shards. `parseSearchAnswer(body, text)` reads the answer of the API.

To verify: publish two pages, wait a few seconds, and request `/_vitrant/search?q=` with a word that only one of them has. The answer has one hit with its path.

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
- A publish stops on `input-outside-form` and `nested-form`. Vitrant looks at the nearest `form` or `newsletter` block above a block. A block with a `form-input` field must have a `form` there, so a `newsletter` between the field and the `form` does not count. A `form` block must not have a `form` there. Both codes are errors when Vitrant publishes the page itself: a publish by a person, a scheduled publish, a launch, a republish of the page, a republish after a model change, and a publish that carries a `reason`, such as a new file. They are only warnings in a draft render, a launch preview, a render of a menu or of the settings, and a render of another page that a publish makes necessary. A republish of the whole site and the refresh after an unpublish give warnings too. A page that a republish after a model change cannot render keeps its live version, and the report of the job lists it with the sentence. Settings, Frontends links that report.

[What publish does with a form](content-model.md#what-publish-does-with-a-form) lists each key of a field, the walk, and the sentences of the two placement problems.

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

`ENGLISH_ISSUES` is an example. Keep one such object per language, next to [your own words](#the-words-your-own-code-writes). For the whole form, pick your sentence by the `code` of the table below. `too-fast` and `rate-limited` ask the visitor to wait.

| `code` | Status | `message` | Cause and fix |
| --- | --- | --- | --- |
| `network` | none | `The message could not be sent. Check the connection and try again.` | No connection. |
| `http-N` | N | `The message could not be sent.` | The answer was not a Vitrant error. Check the relay. |
| `invalid-json` | 400 | `Send the submission as JSON.` | Bad body. |
| `invalid-submission` | 400 | `The submission is not valid.` | A payload key is wrong or extra. |
| `too-fast` | 400 | `The form was sent too quickly. Wait a moment and send it again.` | Sent before the minimum fill time (3 seconds by default), or `startedAt` is missing. |
| `feature-disabled` | 404 | `Forms are disabled on this install.` | The operator switched forms off. |
| `unknown-locale` | 404 | `Site "x" does not serve the locale "y".` | Wrong language. |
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

An administrator adds destinations under **Forms** of the site settings with **Add destination**: an email (recipients and subject), a webhook (URL and secret), or an extension, which can be your own frontend (see [A form destination of the frontend](#a-form-destination-of-the-frontend)) or a service in any language (see [extensions.md](extensions.md#form-destination)). **Spam limits** hold **Minimum fill time** and **Submissions per minute**. Email needs `VITRANT_SMTP_URL` on Vitrant. Without it, the admin shows a notice about the missing mail relay, only for a destination of the kind Email. Vitrant stores no submission.

### The message of a destination

Vitrant sends one message for each valid submission, to the destination that the form names. It sends it once. It sends nothing for a submission that fails the checks.

**Webhook.** Vitrant sends a `POST` with a JSON body and a time limit of 10 seconds. Answer with a 2xx status. Any other answer, and no answer, make the send fail, and the visitor gets `delivery-failed`. Vitrant does not try again. The headers are:

| Header | Value |
| --- | --- |
| `content-type` | `application/json` |
| `x-vitrant-event` | `form.submitted` |
| `x-vitrant-timestamp`, `x-vitrant-signature` | Only when the destination has a secret. The signature is the same as for the publish webhook, see [Verify a call](#verify-a-call). |

| Key of the body | Value |
| --- | --- |
| `event` | `form.submitted` |
| `site` | The id of the site |
| `locale` | The language of the page |
| `entry` | The id of the entry with the form |
| `path` | The address of the page, in the language form of the site, such as `/en/contact`. For a form in a menu, it is the `path` that the visitor sent. |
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

## Rules about the visitor

Read this when editors show a block to an audience, or run an experiment.

### What a rule is

An editor makes audiences and experiments under **Audiences and experiments**, and adds a rule to a block under **Visibility**: **Only for an audience** or **Part of an experiment**. An experiment has two to four parts with shares.

Publish writes the page once, with all blocks and a table of the rules (`snapshot.deferred`), and sets `requestPhase`. The frontend decides the table on its server for each request.

**A rule is not a permission.** The API answers the whole page, with every block, to anyone who asks. Nothing confidential belongs behind an audience. What you must guarantee: a block that a visitor is not shown never reaches the browser of that visitor.

### What an integration must do

1. Decide the delivery mode with `deliveryModeOfSnapshot()`. A page with a table is `server-rendered`.
2. If `snapshot.deferred` is absent, render the page as before. Set no cookie.
3. Else read the signals, assign the parts, and decide the page with `visitorPageOf()`.
4. Render `result.snapshot`, and pass `result.experiments` to the render environment.
5. Never put the unresolved `snapshot` into HTML, a hydration payload, or a data response.
6. Send `result.headers`.
7. Send `result.setCookie` as `Set-Cookie` when it is present, and never store it with a cached body.
8. Keep a rendered answer only when `result.renderCache.store` is `true`, under `renderCache.key`, and never after `renderCache.notAfter`.
9. In a preview, use `viewAsPreviewOf()`, set no cookie, and send `no-store`.
10. Declare in the manifest that you decide rules.

The files of your stack say what its integration does and which options it has.

```ts
import { randomBytes } from 'node:crypto'
import {
  assignmentSecretProblem,
  cookieFromHeader,
  signalMappingOf,
  siteCacheKeyOf,
  type SiteResolution,
  type Snapshot,
  visitorPageOf,
  visitorSeedFromBytes,
} from '@vitrant/core/server'

const mapping = signalMappingOf()

export function decide(request: Request, snapshot: Snapshot, site: SiteResolution, secret: string | undefined) {
  const url = new URL(request.url)
  const usable = secret !== undefined && assignmentSecretProblem(secret) === undefined
  return visitorPageOf(
    snapshot,
    {
      header: (name) => request.headers.get(name) ?? undefined,
      query: (name) => url.searchParams.get(name) ?? undefined,
      cookie: (name) => cookieFromHeader(request.headers.get('cookie'), name),
    },
    {
      mapping,
      context: { now: new Date(), ownHosts: [url.host] },
      ...(usable
        ? {
            assignment: {
              secrets: [secret],
              drawSeed: () => visitorSeedFromBytes(randomBytes(16)),
              consent: () => cookieFromHeader(request.headers.get('cookie'), 'site_consent') === 'yes',
              secure: url.protocol === 'https:',
            },
          }
        : {}),
      cache: { siteCacheKey: siteCacheKeyOf(site), address: url.pathname, tags: [...snapshot.tags], mode: 'server-rendered', revalidateSeconds: 60 },
    },
  )
}
```

For a deployment of one site, give any stable text for `siteCacheKey`, such as the site id.

`visitorPageOf(snapshot, read, options)`:

| Option | Type | Default | Effect |
| --- | --- | --- | --- |
| `mapping` | `SignalMapping` | required | Where each signal comes from, from `signalMappingOf()` |
| `context.now` | `Date` | required | The time of the request |
| `context.ownHosts` | `string[]` | none | Hosts of the site. A referrer from one of them is no referrer. |
| `context.trustedProxy` | `boolean` | `false` | Allows the country and segment headers |
| `assignment.secrets` | `string[]` | none | The secret, then the previous one |
| `assignment.drawSeed` | `() => string` | required with `assignment` | A new random visitor seed from a secure source |
| `assignment.consent` | `() => boolean` | no | The answer of the visitor. Only `true` puts the visitor into a part. See [Consent](#consent) |
| `assignment.secure` | `boolean` | `false` | The `Secure` flag of the cookie |
| `assignment.path` | `string` | `/` | The path of the cookie. Use the site prefix with several sites. |
| `cache` | `{ siteCacheKey, address, tags, mode, revalidateSeconds }` | required | What the cache rule needs |
| `deciders` | `Record<string, RuleDecider>` | none | The decide function of your own rule type. It cannot replace a built-in one. |

It returns:

| Key | Meaning |
| --- | --- |
| `snapshot` | The page with every block decided, without `deferred` and `requestPhase`. Hidden blocks, their headings, and links and assets that only they use are gone. |
| `experiments` | The part of each experiment this visitor sees |
| `headers`, `renderCache` | See [The cache rule](#the-cache-rule) |
| `setCookie?`, `cookie?` | The cookie to set |
| `varianceKey`, `versions` | The name of this page build, and how many builds the page has |
| `nextBoundary?` | The next moment a date window changes |
| `signalsRead` | The signals the rules read |
| `hadTable` | Whether the page had rules |
| `undecided` | Rules that could not be decided: `{ occurrenceId, type, reason }`. Their blocks show. Log them. |

The single steps are `signalsOf(read, mapping, context)`, `experimentsOfSnapshot(snapshot)`, `assignmentOf(experiments, options)`, `resolveForRequest(snapshot, signals, options?)`, `visitorCacheOf(resolved, input)`, and `setCookieHeaderOf(cookie)`. `resolveForBuild(snapshot, { now? })` decides for a build that writes files. `visitorPreviewOf(snapshot, signals)` and `viewAsPreviewOf(snapshot, viewAs)` decide for a preview. `versionsOfSnapshot(snapshot)` counts the page builds. All of these are in the Node entry `@vitrant/core` and not in the browser entry.

Menus can hold rules too. Decide each menu snapshot with `visitorPageOf()`, give `drawSeed: () => ''`, and never send the cookie of that call. A visitor with a cookie then sees their part, and a visitor without one sees the first part.

### The signals

| Admin label | Signal | Default source |
| --- | --- | --- |
| **Language of the visitor** | `visitorLanguage` | `Accept-Language` |
| **Device of the visitor** | `deviceClass` (`phone` or `desktop`) | `Sec-CH-UA-Mobile`, then `User-Agent` |
| **Site the visitor came from** | `referrerHost` | `Referer` |
| **Campaign source**, **Campaign medium**, **Campaign name** | `campaignSource`, `campaignMedium`, `campaignName` | `utm_source`, `utm_medium`, `utm_campaign` |
| **Country of the visitor** | `visitorCountry` | None |
| **Audiences of your own system** | `segments` | None |

The country and the segments are read only when you name a header and set `trustedProxy: true`. The segments header is a list of names with commas, at most 50.

```ts
import { signalMappingOf } from '@vitrant/core'

export const mapping = signalMappingOf({ visitorCountry: { header: 'x-country' }, segments: { header: 'x-segments' } })
```

A name that is no header or parameter name throws `The signal mapping of "x" names "y", which is not the name of a header or a parameter.`

- Always make your proxy remove these headers from the request of a visitor and write its own, or a visitor can claim any country or audience.
- A signal that is not known never matches "is one of". It matches "is none of" and "is not known".
- Vitrant never looks up an IP address.

### Consent

A visitor goes into a part of an experiment only with consent. The default is no. Without consent the visitor sees the first part, gets no `vitrant_assignment` cookie, and loses a cookie that the browser holds. Audience rules need no consent.

Build the whole path, or no experiment ever splits a visitor:

1. Your project shows its own cookie banner. Vitrant has none. Ask the user for the look, the words, and what the banner names. Offer yes and no. Do not show it on a `/_vitrant/` page.
2. The banner stores the answer where the server reads it, which is a cookie.
3. Your server answers `true` in `assignment.consent` only when that cookie says yes. The files of your stack give the name of its hook, option, or variable.
4. The embeds have their own consent store. Vitrant does not link the two. To link them, give the embeds a consent hook that reads the answer of the banner.

This module does steps 2 and 4 with no framework. The cookie name `site_consent` and the value `yes` are examples:

```ts
import { createSessionConsent, type VitrantConsentHook } from '@vitrant/core'

const COOKIE = 'site_consent'
const listeners = new Set<() => void>()

/**
 * Tells whether a Cookie header, or `document.cookie`, holds a yes.
 */
export function hasConsent(cookies: string): boolean {
  return cookies.split(';').some((part) => part.trim() === `${COOKIE}=yes`)
}

/**
 * Tells the banner whether to show: not after an answer, and never on a tool page.
 */
export function asksForConsent(): boolean {
  return !location.pathname.includes('/_vitrant/') && !document.cookie.split(';').some((part) => part.trim().startsWith(`${COOKIE}=`))
}

/**
 * Keeps the answer for 180 days, for the server and for the embeds.
 */
export function storeConsent(yes: boolean): void {
  document.cookie = `${COOKIE}=${yes ? 'yes' : 'no'}; Path=/; Max-Age=15552000; SameSite=Lax`
  for (const listener of listeners) {
    listener()
  }
}

/**
 * Gives the embeds the answer of the banner. Without a yes, the visitor can still allow one provider for the tab.
 */
export function createLinkedConsent(): VitrantConsentHook {
  const own = createSessionConsent()
  return {
    granted: (provider) => (typeof document !== 'undefined' && hasConsent(document.cookie)) || own.granted(provider),
    request: (provider) => own.request(provider),
    subscribe: (listener) => {
      listeners.add(listener)
      const stop = own.subscribe(listener)
      return () => {
        listeners.delete(listener)
        stop()
      }
    },
  }
}
```

- With the linked hook, one yes loads every embed. So the banner text must name the embeds and the experiments. For two separate answers, store two cookies.
- The server reads the answer with the next page request.
- Give the visitor a way to change the answer later, such as a link that calls `storeConsent(false)`.
- A site that has a consent tool uses the cookie of that tool in place of this one. Ask the user which tool the site has.

### The cookie of an experiment

| Property | Value |
| --- | --- |
| Name | `vitrant_assignment` (`ASSIGNMENT_COOKIE`) |
| Holds | A random number, the time of the last write, the parts, and a signature. No signal and no personal data. |
| Life | 90 days. Written again after 45 days. |
| Flags | `HttpOnly`, `SameSite=Lax`, no `Domain`, `Secure` on `https` |
| Limits | 2048 characters and 20 experiments |

The secret is `VITRANT_ASSIGNMENT_SECRET`, at least 16 characters, never the webhook secret. To change it, put the old one into `VITRANT_ASSIGNMENT_SECRET_PREVIOUS` and remove that after 90 days.

| Message | Cause | Fix |
| --- | --- | --- |
| `No assignment secret is set, so every visitor sees the first part of each experiment.` | No secret | Set `VITRANT_ASSIGNMENT_SECRET`. |
| `The assignment secret has N characters, and it needs at least 16. Until then every visitor sees the first part of each experiment.` | A short secret | Use a longer one. Some integrations stop the start with this. |

### The cache rule

A page with a table gets `cache-control: private, max-age=0, must-revalidate`, no surrogate keys, and no validator. A shared cache must not store it. A CDN or a proxy in front must keep this header, pass `Cookie` to the server, and pass `Set-Cookie` to the visitor.

A page without a table keeps its normal headers.

### What a block sees

A block sees no signal and no rule. It receives only `context.experiments`, a map from experiment id to the part id the visitor sees. Use it to record the exposure in your analytics. Vitrant measures nothing. The map is empty on a page without experiments and in the editor without **View as**.

### Declare it in the manifest

A frontend that does not decide rules shows every block to every visitor. The admin tells editors so. A frontend that decides them declares it with `withRequestRules(declaration, { resolves: true, assignsArms: true })` on the declaration of `frontendDeclarationOf()`. Set `assignsArms` to `true` only when you write the cookie. The integrations declare this themselves.

To verify: publish a page with an experiment, then run `curl -s -D - -o /dev/null -H 'cookie: site_consent=yes' URL`, with your consent cookie. The answer has `cache-control: private, max-age=0, must-revalidate` and, with a secret, `set-cookie: vitrant_assignment=`. Without the consent cookie, it has no `set-cookie`. Check that the HTML does not hold the text of the other part.

## Several sites

Read this when one Vitrant install holds several sites, or one deployment serves more than one.

### Choose

| Choice | How | Use it when |
| --- | --- | --- |
| One deployment per site (default) | Set the site id of each deployment | Always, unless the sites share one build and one server |
| One deployment for several sites | `VITRANT_SITES=by-address` or the matching option, at build | The sites share the blocks, the build, and the server |

An administrator gives each site its address under **Site address**: **Public address**, and **Path after the domain**, the path that the site lives under. The path has up to three segments of lower case letters, digits, `-`, and `_`, needs an address, and is not `/admin` or `/api`. A site with a path cannot have country domains. With the path, two sites can share one host.

A deployment of one site must use the same value as its base path, see [The base path](#the-base-path).

### Rules for one deployment per site

- Set a different `siteId` and webhook secret in each.
- Add one webhook per site.
- Never share a render cache between two deployments.
- When an administrator renames a site id, the old id keeps answering. Set the new id and deploy.

### One webhook secret for several sites

This is a limit of the product today, in a deployment for several sites.

- The server reads one `VITRANT_WEBHOOK_SECRET`.
- The admin makes a new secret for each webhook, and it has no field to enter one. So the webhooks of two sites that you add in the admin have two secrets.
- Works: the calls of the one webhook whose secret is in `VITRANT_WEBHOOK_SECRET`.
- Does not work: the calls of the other webhooks. They answer 401, so a publish on those sites does not clear what your frontend holds in its cache for them.
- The write API of Vitrant accepts a `secret` of 1 to 200 characters for a webhook, and 16 or more are recommended. The admin has no screen for it, and this documentation does not describe that API.

One deployment per site does not have this limit. Tell the owner about it before you choose one deployment for several sites.

### How a deployment for several sites decides

It builds an index from the addresses of all sites and resolves each request:

```ts
import { createSiteIndexCache, requestHostOf, resolveSite, siteAddressSourceFor, siteBaseOf, siteCacheKeyOf } from '@vitrant/core/server'

const addresses = siteAddressSourceFor({ source: 'api', apiUrl: 'http://127.0.0.1:4400', snapshotDirectory: '' })
const index = createSiteIndexCache({ read: () => addresses.read(), ttlMs: 60_000 })

export async function siteOf(request: Request, appBase: string, trustProxy: boolean) {
  const url = new URL(request.url)
  const host = requestHostOf(Object.fromEntries(request.headers), { trustForwardedHost: trustProxy })
  if (host === undefined) {
    return undefined
  }
  const resolution = resolveSite(await index.indexOf(), { host, path: url.pathname })
  return resolution === undefined ? undefined : { ...resolution, basePath: siteBaseOf(appBase, resolution), cacheKey: siteCacheKeyOf(resolution) }
}
```

`resolveSite(index, { host, path, protocol? })` returns `{ siteId, origin?, country?, prefix, path }` or `undefined`.

| Rule | Reason |
| --- | --- |
| A host that no site declares gets a 404, `No site answers at this address.` | No site is the default. |
| The longest path prefix on a host wins, by whole segments. | `/b2b` is not `/b2bx`. |
| `www.example.com` and `example.com` are two hosts. | The site record names one. |
| Take origin, country, and prefix from the answer, never from the request. | The `Host` header comes from the visitor. |
| Key every cache by `siteCacheKeyOf()`. | A cache keyed by the raw host can mix sites. |
| Trust `X-Forwarded-Host` only behind your own proxy. | Any visitor can send it. |
| Use the prefix as part of the base path (`siteBaseOf()`). | Pages hold no prefix. |

`buildSiteIndex(entries, overrides?)` builds the index. `overrides` maps `host` or `host/path` to a site id, or to `{ siteId, country? }`, for a staging host. A problem of the index is listed in `problems`, such as `The address H is claimed by the sites a and b, so it resolves to no site.` or an override that names a site without an address. Log these.

The description of each site (languages, countries, delivery, search, not-found path) comes from `siteDescriptionSourceFor(settings).read(siteId)`. Keep it in `createKeyedCache({ read, ttlMs })`, which gives `get(siteId)` and `clear(siteId?)`. From a snapshot store, a missing description throws `The snapshot store has no description of site "x". The site does not exist, is offline, or has no address, or the API did not write it yet. Give the site an address, or start the API once.`

### What changes in this mode

- The build needs no site and no site id.
- Languages and search come from the site description at request time.
- The API must run, unless the snapshot store holds the descriptions.
- The app base stays `/`. The path of a site is added per request. Write your own addresses through the helper of your binding.
- Prerendered routes render on request. Static output is not possible.
- A webhook call names its site in the body. Use `freshRevalidateSiteOf(verdict.request, index)` with the index cache of the sample above. It reads the index again for an unknown site. Answer 404 with `The call names no site this deployment serves.` for `unknown`, and 503 for `unavailable`. Never decide the site of a webhook from its host, because Vitrant can call an internal address.
- Cookies of two sites on one host by path are shared by the browser. Give a site its own host where that matters.

### Temporary addresses

A site whose address is an IP address or `localhost` in this mode is temporary. Its pages get `robots: noindex` (`isTemporarySite()`).

## Environment variables and runtime options

Read this when you configure a build or a server.

Each integration reads these names, but not every integration reads every one, and some add prefixed forms. Some are read at build and baked in, some at start. The files of your stack are the authority for each. A blank variable counts as not set. An option in the configuration wins over its variable.

| Name | Required | Default | Effect | Example |
| --- | --- | --- | --- | --- |
| `VITRANT_API_URL` | In production | `http://127.0.0.1:4400` | The API origin. Server only. | `https://vitrant.example.com` |
| `VITRANT_SITE_ID` | In production | From the options | The site this deployment serves. | `my-site` |
| `VITRANT_SOURCE` | No | `api` | `api` or `snapshot`. | `snapshot` |
| `VITRANT_SNAPSHOT_DIR` | With `snapshot` | In the project | The snapshot directory. Server only. | `/srv/vitrant/data/snapshots` |
| `VITRANT_ASSET_BASE_URL` | When the browser cannot reach the API URL | `<API URL>/assets` | The base of images and files. Reaches the browser. | `https://vitrant.example.com/assets` |
| `VITRANT_SITE_URL` | No | The site address of the admin | An origin that wins, for staging. Reaches the browser in links. | `https://staging.example.com` |
| `VITRANT_MANIFEST_TOKEN` | To push a manifest | none | Authorizes the push. Never in the browser. | A long random text |
| `VITRANT_PUSH_MANIFEST` | No | off | `true` pushes the manifest after a production build. Some integrations need you to connect it to their option. | `true` |
| `VITRANT_DEPLOYMENT_ID` | No | `local-<time>` | The id on the manifest. Use the build id. | `build-412` |
| `VITRANT_ADMIN_ORIGINS` | In production | Local admin ports and the API origin | The origins that may frame the edit page, with commas. An entry that is no origin stops the build or the start. | `https://vitrant.example.com` |
| `VITRANT_EXTENSION_SECRET` | For record sources or form destinations | none | Signs the calls of the API to `/_vitrant/extension`. Without it the route answers 404 to every call and names the variable once in the log. Never in the browser. | The secret that the admin shows when you connect the address |
| `VITRANT_WEBHOOK_SECRET` | For revalidation | none | Checks the webhook. Without it the route answers 503. Never in the browser. | The secret that the admin shows when you add the webhook |
| `VITRANT_TRUST_PROXY` | Behind your own proxy | `false` | Reads forwarded host, protocol, and visitor address. In most integrations it also trusts the two headers below. | `true` |
| `VITRANT_COUNTRY` | For a country deployment | none | The country whose domain this deployment serves. | `at` |
| `VITRANT_SITES` | For several sites | one site | `by-address`. Read at build. | `by-address` |
| `VITRANT_SITE_OVERRIDES` | No | none | JSON from host to site id. | `{"staging.example.com":"my-site"}` |
| `VITRANT_ASSIGNMENT_SECRET` | For experiments | none | Signs the cookie. At least 16 characters. Never in the browser. | A long random text |
| `VITRANT_ASSIGNMENT_SECRET_PREVIOUS` | During a change of secret | none | The old secret. Never in the browser. | |
| `VITRANT_COUNTRY_HEADER`, `VITRANT_SEGMENTS_HEADER` | For those signals | none | The header names of your proxy. They count only while the server trusts them. | `x-country` |
| `VITRANT_TRUST_SIGNAL_HEADERS` | No | `false` | Trusts the two headers above without trust in the forwarded headers. Only some integrations read it. The files of your stack say which variable counts. Set it only when your proxy removes these headers from the request of the visitor. | `true` |

The default admin origins are `http://127.0.0.1:5173`, `http://localhost:5173`, `http://127.0.0.1:4400`, `http://localhost:4400`, and the origin of the API URL with its `localhost` or `127.0.0.1` twin.

Vitrant itself has variables of its own that concern your frontend: `VITRANT_WEBHOOK_ALLOW_TARGETS`, `VITRANT_WEBHOOK_ALLOW_PRIVATE`, `VITRANT_SMTP_URL`, and `VITRANT_DISABLED_FEATURES`. The operator sets them on Vitrant, not on the frontend.

Never put any `VITRANT_*` secret into a variable that your framework exposes to the browser.

### Options of every integration

`FrontendOptions` of `@vitrant/core` is the base of the options of each integration. The files of your stack list the defaults.

| Option | Effect |
| --- | --- |
| `siteId`, `frontendId`, `deploymentId` | Which site, which frontend of the site, which build. `frontendId` must equal the frontend id of the site in the admin. |
| `source`, `apiUrl`, `snapshotDirectory`, `assetBaseUrl` | Where content and files come from |
| `siteUrl` | An origin that wins over the site address |
| `notFoundPath` | The content path of the 404 entry. Default `/404`. An integration of one site does not read the value of the admin, so give **Path of the not-found page** of the site. |
| `locales`, `defaultLocale`, `localePrefix`, `localeParameter`, `formerLocaleParameter`, `countries`, `country`, `timeZone` | See [Languages](#languages) and [Countries](#countries) |
| `delivery`, `search` | See [Delivery modes](#delivery-modes) and [Site search](#site-search) |
| `manifestToken`, `environment` | The manifest push, and the environment the manifest is activated for. The Vitrant default is `production`. |
| `adminOrigins`, `webhookSecret`, `trustProxy` | The same as the variables |
| `requires`, `collections`, `customFieldValues`, `canvasWidth`, `design`, `sectionStyles`, `samples`, `examplesDir` | Declarations for the admin. See [content-model.md](./content-model.md#the-manifest). |

Readers for a server of your own, all in `@vitrant/core`: `nonEmpty()`, `localesOf()`, `siteUrlOf()`, `assetBaseUrlOf()`, `fileRedirectBaseOf()`, `webhookSecretOf()`, and `searchSettingsOf()`. For variables, `variableListOf()`, `variableSwitchOf()` (`true`, `1`, `false`, `0`), `variableSourceOf()`, `variableLocalePrefixOf()`, and `variableCountriesOf()` (a JSON list) read variables and name the variable in their message. `runtimeOptionProblem(publicOptions, prefix)` says why an option set at start cannot be served.

| Message | Cause | Fix |
| --- | --- | --- |
| `VITRANT_SOURCE is "v". Set it to "api" to read the content API or to "snapshot" to read the snapshot store.` | A wrong value. The name can have the prefix of your integration. | Use `api` or `snapshot`. |
| `VITRANT_COUNTRIES is not JSON. ...` or `VITRANT_COUNTRIES is not a list of countries: ...` | A wrong list of countries. | Write a JSON list of countries. |
| `The Vitrant module needs at least one admin origin. Set "adminOrigins" or VITRANT_ADMIN_ORIGINS.` | An empty list. | Name the origin of the admin. |

## Running in production

Read this when you deploy a frontend.

### Checklist

1. The API URL, site id, and admin origins are set, and the admin origin is the one your editors use.
2. The browser can reach the asset base URL.
3. The webhook exists and **Send test** succeeds.
4. The **Site address** of the site is set, and the canonical link of a page shows it.
5. Secrets are server variables only.
6. A 503 and a 404 page of your own exist.
7. A CDN keeps `private` and `no-store` and passes `Cookie` and `Set-Cookie`.

### The server you run

- The frontend is your own project and image. The Vitrant image holds no frontend. Build it with your framework and run it behind your proxy with HTTPS.
- Build with the content source that holds the published site, or name the languages in the options.
- A value that is read at build needs a new build to change. A value that is read at start needs a restart.
- Never rebuild into the folder that a running server serves from.
- A health check can request a page or a static file of your server. It must not fail only because Vitrant is down.
- Keep the API URL on the private network when you can. Only the asset base must be public.
- Run one instance, or give every instance the webhook. A cache per instance is cleared only where the call arrives. Put a shared cache in front, or accept the cache time.

### Behaviour when Vitrant is down

A stopped Vitrant looks different from the frontend: nothing listens on the port, the host name does not resolve (a stopped container in Docker Compose), or the address never answers (a proxy, a dropped packet). A slow Vitrant answers late. A frontend with the API source answers within a few seconds in all four cases:

1. A read of the API source waits 2.5 seconds for the headers of the answer. The option `readDeadlineMs` of your integration changes that deadline. The body of the answer has 30 seconds, so a large answer is never cut.
2. A build and a prerender wait 30 seconds, or `readDeadlineMs` when it is longer. A slow CMS does not fail a build.
3. A refused connection, an unknown host, and an answer of 502, 503, or 504 from a proxy mean that Vitrant is down. Every read then fails at once for 1 second. The first read after that second asks the API again.
4. A read without an answer within the deadline ends only its page. The other reads of that page fail at once, so the page waits for one deadline at most. The pages of other visitors go on reading.
5. An answer of 500 is a fault of the API and stays an error.
6. A page with a last good copy serves that copy. Without one, the page answers 503 with `Retry-After: 5` and `Cache-Control: no-store`, and your error page says that the content is not available for a moment.
7. A search without an answer says "search not available". It does not make the page answer 503.
8. When Vitrant answers again, the next request gets fresh content. The server needs no restart.
9. The server log says once that the API does not answer, and once that it answers again. The log line shows the API address without user, password, and query.

`isSourceUnavailable(error)` of `@vitrant/core/server` is `true` for an error of the API source that means "Vitrant does not answer". Answer it with 503 and `Retry-After` in a server that has no integration. In such a server, run each request in `runInReadScope(() => handle(request), request)` of `@vitrant/core/server`, so a read without an answer ends only the reads of that request.

| Part | API source | Snapshot source |
| --- | --- | --- |
| Published pages | The last good copy serves. Others answer 503 with `Retry-After`. | Serve |
| Images and files | Not served unless cached | Not served unless cached |
| Search in published mode | Not served | Serves |
| Search in server mode, forms, previews | Not served | Not served |

The last good copy is what your stack keeps already: a prerendered page of the build, a render in the cache of the server, and the route and file tables read last. The integrations build no other cache. A cache in the memory of the server is empty after a restart. The files of your stack say which cache survives one.

A task at start that needs the API, such as the push of the manifest, runs in the background with a deadline. It never holds back the first answer. It logs one sentence when the API does not answer, and tries again later.

### Logs

Log these, because they show a wrong configuration:

- The messages of [Messages of the content sources](#messages-of-the-content-sources).
- The refused image widths of [Allowed widths](#allowed-widths).
- `undecided` rules of a visitor page, and the problems of a site index.
- A revalidation call that failed, with its status and reason.

Never log a secret, a cookie, or the signals of a visitor.

### Upgrades

- Upgrade Vitrant first, then the frontend. A newer manifest format is refused by an older Vitrant version with a message that says so, and the previous manifest stays active.
- Give each `@vitrant` package in your project the version range that your adapter lists.
- A rollback of the frontend is a deploy of the previous build.

[overview.md](./overview.md#versions-and-compatibility) says which versions work together.

To verify a deployment: open the home page, a second language, a redirect, a missing address, and a form. Publish a change and see it within the cache time. Open the page in the admin and edit a block.
