# Delivery: the head and site search

This file is one of the topic files of the delivery docs: how a frontend reads published content and serves it. It is the same for every framework. Read [overview.md](../overview.md) and [content-model.md](../content-model.md) before this file. [llms.txt](../../llms.txt) says when to read each file.

## Contents

- [The head of a page](#the-head-of-a-page)
- [Site search](#site-search)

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

### The language of the document

`<html lang>` names the language of the text that the page shows, else the language of the address. An integration writes it on every page. Without one, write it with these two functions of `@vitrant/core`:

```ts
import { documentLanguageOf, type LocaleSite, withDocumentLanguage } from '@vitrant/core'

export function documentOf(template: string, site: LocaleSite, url: URL, shown?: string): string {
  const route = { path: url.pathname, query: Object.fromEntries(url.searchParams) }
  return withDocumentLanguage(template, documentLanguageOf(site, route, shown))
}
```

`shown` is `state.head.htmlAttrs.lang`. Leave it out on a page that Vitrant does not answer. `withDocumentLanguage(html, language)` replaces a `lang` that the template has and keeps the other attributes of the tag. `documentLanguageOf()` gives the language of the draft on `/_vitrant/edit`.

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
- Alternates need two published versions. Each version has an `hreflang` link. `x-default` names the version in the default language of the site, when that version is published. With countries, the language alone also names the first country that has that language and no Global version. `hreflangsOf(site, locales)` and `hreflangLinks(site, appBase, versions)` build them.
- The 404 page has no canonical link and no alternates.

The site URL option takes an origin only: scheme, host, and port. `parseSiteUrl(value)` refuses other values with `The site URL must be an absolute http or https URL, such as https://www.example.com.` or with a sentence that starts `The site URL is the origin of the site alone`. A deployment below a path sets that path as the app base of the framework, never in the site URL.

To verify: view the source of a published page and check the title, the canonical link, and one alternate for each language.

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
- A new manifest that changes what the search reads, such as `searchable`, builds the index of each language again when it becomes active. You do not need to publish a page.

### The search route

An integration serves `GET /_vitrant/search?q=&locale=&limit=` from the content source, so the browser never calls Vitrant. [integration.md](../integration.md#the-search-route) describes it. `searchRequestOf(params, settings)` reads the parameters and refuses a locale that is not served.

A browser that reads the index itself, without a server, uses `queryPublishedIndex()` of `@vitrant/core` with a loader for the shards. `parseSearchAnswer(body, text)` reads the answer of the API.

To verify: publish two pages, wait a few seconds, and request `/_vitrant/search?q=` with a word that only one of them has. The answer has one hit with its path.
