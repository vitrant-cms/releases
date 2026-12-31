# Delivery: addresses and route resolution

This file is one of the topic files of the delivery docs: how a frontend reads published content and serves it. It is the same for every framework. Read [overview.md](../overview.md) and [content-model.md](../content-model.md) before this file. [llms.txt](../../llms.txt) says when to read each file.

## Contents

- [Addresses and route resolution](#addresses-and-route-resolution)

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

A deployment for several sites keeps the base path of the app at `/`, see [Several sites](./several-sites.md#several-sites).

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

Options: `reservedPrefixes?: string[]` and `localePrefix?: string`, a language that the function adds as the first segment. The error codes are `empty`, `not-absolute`, `malformed-encoding`, `empty-segment`, `dot-segment`, `invalid-characters`, `reserved-prefix`, and `invalid-locale-prefix`.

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

Here `path` is `/de/about`, `parts` is `{ path: '/about', query: 'lang=de', origin: 'https://www.example.com' }`, and `full` is `https://www.example.com/de/about`. `origin` is the domain of the country, else the address of the site. It is absent when the site has neither.

| Function | Signature | Returns |
| --- | --- | --- |
| `sitePathUrl` | `(site, locale, path) => string` | The site address as one text, without app base. |
| `siteAddress` | `(site, locale, path) => { path, query?, origin? }` | The same in parts. `query` is a text, such as `lang=de`. |
| `siteUrl` | `(site, locale, path) => string` | The full URL when the site or the country has an origin. It adds the path after the domain of the site. |
| `siteLinkUrl` | `(site, fromLocale, toLocale, path) => string` | The link from a page of one language to a page of another. It crosses to a full URL when the target lives on another origin. |
| `splitSiteAddress` | `(site & { locales }, urlPath, search?, country?) => { locale, path, prefixed }` | The reverse: language and content path of a request. |
| `addressText` | `(address) => string` | Joins the parts of `siteAddress()`. |
| `addressWithSearch` | `(address, search, ...drop: string[]) => string` | Adds the query of a request to an address, without the names in `drop`. |
| `localePathPrefix`, `localeQuery` | `(site, locale)` | The path prefix, or the query text, of a language. |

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
| `page` | `snapshot`, `alternates?`, `emptyLocales?` | 200 and the page. |
| `file` | `snapshot`, `file` | The file. See [File routes](./pages.md#file-routes). |
| `redirect` | `to` (content path), `status` | The status with `Location` set to `redirectTargetOf()`. See [Redirects](./pages.md#redirects). |
| `not-found` | `snapshot?`, `unservedLocale?` | 404 with the not-found page of the answer, when it has one. |
| `site-not-found` | `message` | 503. The configuration is wrong. |

The order of resolution is fixed:

1. A path that is not canonical answers a 301 to its canonical form.
2. The exact page or file route.
3. The redirect table.
4. The 404 entry of the language.
5. The 404 entry of the default language. For a language of a country, the default language of that country.

`resolveServed(source, site, path, locale)` is `resolve()` for a deployment. It handles a language that your options still list and that the site no longer serves. With the API source, it answers `not-found` with the 404 entry of the default language of the deployment. It answers `not-found` without a snapshot when that language has no published 404 entry, is the asked language, or is no longer served either. With the snapshot source, it answers what `resolve()` answers. Use it in place of `resolve()` on a site with countries. `site` is `{ defaultLocale, notFoundPath, countries?, country? }`.

A server that reads the snapshot store itself, without a content source, can call `resolvePublishedRoute(store, { siteId, locale, path, notFoundPath })`.

### Alternates

`alternates` of a page lists the published language versions of the same entry, the page itself included, as `{ locale, path }`. It is absent when fewer than two versions are published. Turn it into links with the functions of [Languages](./languages-countries.md#languages). Do not build language links by changing the prefix of the current address, because each language can have its own path.

`emptyLocales` of a page lists the languages of the site that have no published page besides the 404 entry. It is absent when every language has a page. A language switch that lists all languages of the site leaves them out.

### Own pages

A project can answer some addresses itself, such as a search results page or a shop cart.

- A page that Vitrant publishes at the same address wins. Use your own component only when the resolution is `not-found`.
- Answer 200 for your own page, and send your own head.
- A route of your framework that is more specific than the catch-all route never asks Vitrant. An editor then cannot publish a page there.

The files of your stack say whether its binding has a hook for own pages. The field `ownPage` of a template is a different thing: it tells the admin to give entries of that template a path. See [content-model.md](../content-model.md#templates).
