# Delivery: pages, files, redirects, and the sitemap

This file is one of the topic files of the delivery docs: how a frontend reads published content and serves it. It is the same for every framework. Read [overview.md](../overview.md) and [content-model.md](../content-model.md) before this file. [llms.txt](../../llms.txt) says when to read each file.

## Contents

- [The decisions of a page](#the-decisions-of-a-page)
- [File routes](#file-routes)
- [Redirects](#redirects)
- [The sitemap](#the-sitemap)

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
| `sitePreview` | `boolean` | A page of the site preview. See [editing.md](../editing.md#the-site-preview). |
| `launch?` | `{ name, changes }` | The launch a preview shows. |
| `viewedAs?` | `string` | The words of the visitor a preview shows. See [editing.md](../editing.md#view-as). |
| `leaveAddress?` | `string` | Where leaving the preview goes. |
| `draftIssues` | `{ code?, message? }[]` | Not empty when the draft cannot render and the published page shows instead. |
| `head` | `VitrantHead` | Title, `lang`, meta, link, and script tags. See [The head of a page](./head-and-search.md#the-head-of-a-page). |
| `assetBaseUrl` | `string` | The base of image and file URLs. |
| `languageVersions` | `{ locale, href }[]` | The language switch. |
| `countryVersions` | `{ country, locale, href }[]` | The country switch. |
| `emptyLocales?` | `string[]` | The languages of the site with no published page besides the 404 entry. A language switch that lists all languages of the site leaves them out. Absent when every language has a page, and on the not-found page. |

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

The sample leaves out three things that an integration does: the redirects between address forms ([Languages](./languages-countries.md#redirects-between-address-forms)), file routes ([File routes](#file-routes)), and rules about the visitor ([Rules about the visitor](./visitor-rules.md#rules-about-the-visitor)). Add them in that order. It also does not catch an error of the source: catch it and answer 503.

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

A server in front of a framework can decide the status of a request before it renders. `requestDecisionOf(input, site, lookups)` returns `continue`, `rewrite`, `redirect`, `render`, `file`, or `unavailable`. [integration.md](../integration.md#the-catch-all-page) describes the routes that use it. `createTablesCache({ read, ttlMs, retryMs? })` and `readRouteTables(source, locale)` keep the published routes and redirects in memory for it. The cache reads once for concurrent requests, keeps the last good value when a read fails, tries again after 5 seconds, and `clear()` makes it stale.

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

[content-model.md](../content-model.md#templates) says how to declare the template.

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

`robots.txt` is yours. Take the origin from `siteOriginOf()`. A site on a temporary address (see [Several sites](./several-sites.md#several-sites)) must not be indexed.
