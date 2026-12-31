# Integration

This file is the contract of an integration. It lists all that a frontend does around the code that draws blocks, so that Vitrant can control it. Use it to build an integration with any server and any router. Read [overview.md](./overview.md), then [content-model.md](./content-model.md), then the files of `core/delivery/` that your task needs, starting with [sources.md](./delivery/sources.md), then this file. [editing.md](./editing.md) tells you what the editor sees.

## Contents

- [What an integration adds to a binding](#what-an-integration-adds-to-a-binding)
- [The routes of an integration](#the-routes-of-an-integration)
- [The catch-all page](#the-catch-all-page)
- [The edit page](#the-edit-page)
- [The preview pages](#the-preview-pages)
- [The site preview page](#the-site-preview-page)
- [File routes and the file base](#file-routes-and-the-file-base)
- [The handlers below /_vitrant/](#the-handlers-below-_vitrant)
- [The search route](#the-search-route)
- [The revalidation route](#the-revalidation-route)
- [Cache rules per delivery mode](#cache-rules-per-delivery-mode)
- [Static output](#static-output)
- [Several sites in one deployment](#several-sites-in-one-deployment)
- [The build: discover, collect, and push](#the-build-discover-collect-and-push)
- [Markup rules and how to check them](#markup-rules-and-how-to-check-them)
- [Messages of the routes](#messages-of-the-routes)

## What an integration adds to a binding

Read this when you plan the integration, and again when you think that it is complete.

A binding is the code that draws a snapshot with your components: blocks, slots, rich text, images, links, and the marks of edit mode. An integration is the rest: the server, the routes, the headers, the cookies, and the build.

- Always call the functions of `@vitrant/core` for a decision, because the admin expects the same behaviour from each frontend.
- Never write such a rule again in your own code, because your copy does not change with the packages.
- Always run drafts, secrets, and rules about the visitor on a server.

### The duties

| Duty | Published functions | Section |
| --- | --- | --- |
| Decide the status of each request | `requestDecisionOf` | [The routes](#the-routes-of-an-integration) |
| Read published content | `createApiContentSource`, `contentSourceFor`, `resolveServed` | [The catch-all page](#the-catch-all-page) |
| Build the page state and the head | `splitLocale`, `pageStateOf`, `requestPageStateOf` | [The catch-all page](#the-catch-all-page) |
| Send redirects, old addresses, and 404 pages | `requestDecisionOf`, `redirectTargetOf` | [The catch-all page](#the-catch-all-page) |
| Decide rules about the visitor | `visitorPageOf`, `viewAsPreviewOf` | [The catch-all page](#the-catch-all-page) |
| Set cache headers | `deliveryModeOfSnapshot`, `pointerCacheHeaders` | [Cache rules](#cache-rules-per-delivery-mode) |
| Serve the edit page | `createEditSession` and `createWindowTransport` of `@vitrant/core` | [The edit page](#the-edit-page) |
| Exchange preview tokens and show drafts | `previewExchangeOf`, `leavePreviewOf`, `fetchDraft` | [The preview pages](#the-preview-pages) |
| Give the data of the preview notice | `previewStateOf` | [The preview pages](#the-preview-pages) |
| Serve the site preview of a launch | `sitePreviewAnswerOf`, `sitePreviewMenusOf` | [The site preview page](#the-site-preview-page) |
| Serve file routes and original files | `fileAnswerOf`, `assetFileUpstreamOf` | [File routes](#file-routes-and-the-file-base) |
| Serve menus, settings, files, search, and forms to the browser | `menusRequestOf`, `settingsRequestOf`, `searchRequestOf`, `formRelayOf` | [The handlers](#the-handlers-below-_vitrant) |
| Drop caches after a publish | `verifyRevalidateCall` | [The revalidation route](#the-revalidation-route) |
| Serve the sitemap and `robots.txt` | `sitemapOf`, `siteOriginOf` | [delivery/pages.md](./delivery/pages.md#the-sitemap) |
| Write files for a static host | `generationRoutesOf` | [Static output](#static-output) |
| Serve several sites | `resolveSite` | [Several sites](#several-sites-in-one-deployment) |
| Build and push the manifest | `discoverFrontend`, `buildFrontendManifest`, `pushManifest` of `@vitrant/devkit` | [The build](#the-build-discover-collect-and-push) |
| Keep your pages free of Vitrant markup | `adapterMarkupProblems`, `previewNoticeProblems` of `@vitrant/devkit/conformance` | [Markup rules](#markup-rules-and-how-to-check-them) |

Two entry points matter. `@vitrant/core/server` is for the server. `@vitrant/core` is for code that runs in the browser and holds no Node module. Never import `@vitrant/core/server` into browser code.

### The reference server

This file holds a complete server for one site, in the files below. It uses the `Request` and `Response` of the web platform, so you can move it to any server that has them. Copy the files, then replace `server/project-binding.ts` with your binding.

| File | Content | Section |
| --- | --- | --- |
| `server/vitrant.ts` | Settings, content source, caches, lookups | This section |
| `server/binding.ts` | What your binding gives the server | This section |
| `server/html.ts`, `server/project-binding.ts` | A minimal binding | This section |
| `server/main.ts` | The Node server | This section |
| `server/respond.ts`, `server/handle.ts` | The request handler | [The routes](#the-routes-of-an-integration) |
| `server/pages.ts`, `server/visitor.ts` | The pages | [The catch-all page](#the-catch-all-page) |
| `browser/edit.ts`, `browser/main.ts` | The edit page in the browser | [The edit page](#the-edit-page) |
| `server/api.ts` | The handlers below `/_vitrant/` | [The handlers](#the-handlers-below-_vitrant) |
| `scripts/static.ts` | Static output | [Static output](#static-output) |
| `scripts/manifest.ts` | The manifest build | [The build](#the-build-discover-collect-and-push) |
| `scripts/check-pages.ts` | The markup check | [Markup rules](#markup-rules-and-how-to-check-them) |

The server does not hold these parts. Add them when your project needs them: a render cache, the harness page, a deployment below a base path, several sites, and a snapshot source.

Node 24.24.0 or later runs the TypeScript files directly. Do not use an older version.

```bash
npm install @vitrant/core @vitrant/devkit
npm install --save-dev esbuild typescript @types/node
node scripts/manifest.ts
npx esbuild browser/main.ts --bundle --format=esm --platform=browser --outfile=dist/edit.js
node --env-file=.env server/main.ts
```

Set `"type": "module"` in `package.json`.

```dotenv
VITRANT_SITE_ID=my-site
VITRANT_API_URL=http://localhost:4400
VITRANT_WEBHOOK_SECRET=
VITRANT_MANIFEST_TOKEN=
VITRANT_PUSH_MANIFEST=true
```

`node scripts/manifest.ts` does not read `.env` by itself. Run it with `node --env-file=.env scripts/manifest.ts`.

| Name | Required | Default | Effect | Example |
| --- | --- | --- | --- | --- |
| `VITRANT_SITE_ID` | Yes | none | The site this server serves | `my-site` |
| `VITRANT_API_URL` | In production | `http://127.0.0.1:4400` | The API origin | `https://vitrant.example.com` |
| `VITRANT_ASSET_BASE_URL` | When the browser cannot reach the API URL | `<API URL>/assets` | The base of image and file addresses. It reaches the browser. | `https://vitrant.example.com/assets` |
| `VITRANT_SITE_URL` | No | The site address of the admin | An origin that wins in canonical links | `https://staging.example.com` |
| `VITRANT_ADMIN_ORIGINS` | In production | Local admin ports and the API origin | The origins that may frame the edit page | `https://vitrant.example.com` |
| `VITRANT_WEBHOOK_SECRET` | For revalidation | none | Checks the webhook. Never in the browser. | The secret that the admin shows when you add the webhook |
| `VITRANT_TRUST_PROXY` | Behind your own proxy | `false` | Reads the forwarded protocol, host, and visitor address | `true` |
| `VITRANT_ASSIGNMENT_SECRET`, `VITRANT_ASSIGNMENT_SECRET_PREVIOUS` | For experiments | none | Signs the experiment cookie. Never in the browser. | 16 characters or more |
| `VITRANT_COUNTRY_HEADER`, `VITRANT_SEGMENTS_HEADER` | For those rules | none | The header names of your proxy | `x-country` |
| `VITRANT_TRUST_SIGNAL_HEADERS` | With the two headers | `false` | Reads them. Set it only when your proxy removes the headers of visitors. | `true` |
| `VITRANT_MANIFEST_TOKEN` | To push | none | The build script only. Never in the browser. | A long random text |
| `VITRANT_PUSH_MANIFEST` | No | off | `true` makes the build script push and activate | `true` |
| `VITRANT_DEPLOYMENT_ID` | No | `local-<time>` | The id of the build | `build-412` |
| `PORT` | No | `3000` | The port of `server/main.ts` | `8080` |

All variables of the Vitrant integrations are in [delivery/production.md](./delivery/production.md#environment-variables-and-runtime-options).

In the admin, set the **Frontend URL** of the site to the address of this server. Set the **Frontend id** to the `frontendId` of your build. See [overview.md](./overview.md#how-the-admin-edits-your-page).

### server/vitrant.ts

```ts
import {
  adminOriginsOf,
  assetBaseUrlOf,
  createApiContentSource,
  createFileTableCache,
  createTablesCache,
  DEFAULT_API_URL,
  fetchDraft,
  fileRedirectBaseOf,
  frameAncestorsPolicy,
  nonEmpty,
  NOT_FOUND_ROUTE_PATH,
  readRouteTables,
  type RequestLookups,
  type RequestSite,
  resolveServed,
  signalMappingOf,
  sitePreviewAnswerOf,
  webhookSecretOf,
} from '@vitrant/core'

const TABLE_TTL_MS = 30_000

export async function createVitrant(env: NodeJS.ProcessEnv) {
  const siteId = nonEmpty(env['VITRANT_SITE_ID'])
  if (siteId === undefined) {
    throw new Error('Set VITRANT_SITE_ID to the id of the site in the admin.')
  }
  const apiUrl = (nonEmpty(env['VITRANT_API_URL']) ?? DEFAULT_API_URL).replace(/\/+$/, '')
  const source = createApiContentSource({ baseUrl: apiUrl, siteId })
  const described = await source.describeSite()
  const assetBaseUrl = assetBaseUrlOf({}, apiUrl, env)
  const siteUrl = nonEmpty(env['VITRANT_SITE_URL'])
  const secrets = [env['VITRANT_ASSIGNMENT_SECRET'], env['VITRANT_ASSIGNMENT_SECRET_PREVIOUS']]
  const countryHeader = nonEmpty(env['VITRANT_COUNTRY_HEADER'])
  const segmentsHeader = nonEmpty(env['VITRANT_SEGMENTS_HEADER'])
  const site = {
    siteId,
    locales: described.locales,
    defaultLocale: described.defaultLocale,
    localePrefix: described.localePrefix,
    ...(described.localeParameter === undefined ? {} : { localeParameter: described.localeParameter }),
    ...(described.countries === undefined ? {} : { countries: described.countries }),
    ...(described.url === undefined ? {} : { url: described.url }),
    ...(siteUrl === undefined ? {} : { siteUrl }),
    notFoundPath: described.notFoundPath,
    delivery: described.delivery,
    assetBaseUrl,
    fileBaseUrl: fileRedirectBaseOf({}, env),
    basePath: '',
    adminOrigins: adminOriginsOf({}, env, apiUrl),
  } satisfies RequestSite & { readonly siteUrl?: string }
  const tables = createTablesCache({ read: (locale) => readRouteTables(source, locale), ttlMs: TABLE_TTL_MS })
  const files = createFileTableCache({ read: (locale) => source.files(locale), ttlMs: TABLE_TTL_MS })
  const lookups: RequestLookups = {
    names: {
      editPage: '/_vitrant/edit',
      harnessPage: '/_vitrant/harness',
      entryPreviewPrefix: '/_vitrant/preview/',
      livePrefix: '/_vitrant/live',
      notFoundPage: NOT_FOUND_ROUTE_PATH,
      frameworkPrefixes: ['/assets'],
      frameAncestors: frameAncestorsPolicy,
    },
    tablesOf: (locale) => tables.tablesOf(locale).catch(() => undefined),
    fileRoute: (locale, path, fresh) => files.route(locale, path, { fresh }).catch(() => undefined),
    entryPreview: (asked) => fetchDraft(apiUrl, asked).catch(() => undefined),
    sitePreview: (asked) =>
      sitePreviewAnswerOf(
        { apiUrl, siteId, notFoundPath: described.notFoundPath, ...asked, now: Date.now() },
        { send: fetch, live: (path, locale) => resolveServed(source, site, path, locale).catch(() => undefined) },
      ).catch(() => undefined),
  }
  return {
    apiUrl,
    source,
    site,
    tables,
    files,
    lookups,
    search: described.search,
    webhookSecret: webhookSecretOf({}, env),
    static: env['VITRANT_STATIC'] === 'true',
    trustProxy: env['VITRANT_TRUST_PROXY'] === 'true',
    trustSignalHeaders: env['VITRANT_TRUST_SIGNAL_HEADERS'] === 'true',
    assignmentSecrets: secrets.flatMap((secret) => (nonEmpty(secret) === undefined ? [] : [secret as string])),
    signals: signalMappingOf({
      ...(countryHeader === undefined ? {} : { visitorCountry: { header: countryHeader } }),
      ...(segmentsHeader === undefined ? {} : { segments: { header: segmentsHeader } }),
    }),
  }
}

export type Vitrant = Awaited<ReturnType<typeof createVitrant>>
```

The server reads the description of the site one time, at its start. It stops when the API does not answer, so run it with a restart policy. Restart it after a change of languages, countries, delivery, search, or the site address.

### The binding

`server/binding.ts` names the four things that the server cannot know. All other output comes from Vitrant or from this file.

```ts
import type { VitrantPageState, VitrantPreviewEnd, VitrantPreviewState } from '@vitrant/core'

export interface PageView {
  readonly state: VitrantPageState
  readonly preview: VitrantPreviewState
  readonly experiments: Readonly<Record<string, string>>
}

export interface Binding {
  readonly page: (view: PageView) => string
  readonly ownPage: (pathname: string) => string | undefined
  readonly previewEnded: (end: VitrantPreviewEnd | undefined) => string
  readonly editPage: () => string
}
```

| Member | Must return |
| --- | --- |
| `page(view)` | The whole HTML document of a snapshot: published page, 404 entry, or draft. |
| `ownPage(pathname)` | The HTML of a page that your project answers itself, or `undefined`. |
| `previewEnded(end)` | The HTML for a preview that ended. `end` is `preview-ended` or `launch-closed`. |
| `editPage()` | The HTML shell of the edit page. |

`view.state` is a `VitrantPageState`: `status`, `snapshot`, `renderMode`, `framed`, `sitePreview`, `launch`, `viewedAs`, `draftIssues`, `head`, `assetBaseUrl`, `languageVersions`, and `countryVersions`. See [delivery/pages.md](./delivery/pages.md#the-decisions-of-a-page). `view.experiments` goes into the context of your blocks.

- Always escape each value of Vitrant before it goes into HTML, an attribute, or a script element, because editors write these values.

```ts
import type { VitrantHead } from '@vitrant/core'

export function escapeHtml(value: string): string {
  return value.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;')
}

export function inlineJson(value: unknown): string {
  return JSON.stringify(value).replace(/</g, '\\u003c')
}

function tag(name: string, attributes: object): string {
  const written = Object.entries(attributes)
    .filter(([, value]) => value !== undefined)
    .map(([key, value]) => ` ${key}="${escapeHtml(String(value))}"`)
  return `<${name}${written.join('')}>`
}

export function headHtml(head: VitrantHead): string {
  return [
    `<title>${escapeHtml(head.title ?? '')}</title>`,
    ...head.meta.map((meta) => tag('meta', meta)),
    ...head.link.map((link) => tag('link', link)),
    ...head.script.map((script) => `<script type="${script.type}">${script.innerHTML.replace(/</g, '\\u003c')}</script>`),
  ].join('')
}
```

The file `server/project-binding.ts` is a minimal binding. It draws the title only. Replace `page()` with a render of `view.state.snapshot.root` by your blocks, and add your preview notice, header, and footer. Its English words are examples. Write your own words in each language of the site, as [delivery/languages-countries.md](./delivery/languages-countries.md#the-words-your-own-code-writes) tells.

```ts
import type { Binding } from './binding.ts'
import type { Vitrant } from './vitrant.ts'
import { escapeHtml, headHtml, inlineJson } from './html.ts'

function document(lang: string, head: string, body: string): string {
  return `<!doctype html><html lang="${escapeHtml(lang)}"><head><meta charset="utf-8">${head}</head><body>${body}</body></html>`
}

export function binding(vitrant: Vitrant): Binding {
  return {
    page: ({ state, preview }) => {
      const notice = preview.isPreview ? `<p><a href="${escapeHtml(preview.leaveUrl)}">Leave preview</a></p>` : ''
      const title = escapeHtml(state.head.title ?? '')
      return document(state.head.htmlAttrs.lang, headHtml(state.head), `${notice}<main><h1>${title}</h1></main>`)
    },
    ownPage: () => undefined,
    previewEnded: () => document(vitrant.site.defaultLocale, '<title>Preview</title>', '<main><h1>This preview ended</h1></main>'),
    editPage: () => {
      const config = { adminOrigins: vitrant.site.adminOrigins, frontendId: 'my-frontend', deploymentId: 'local', site: vitrant.site }
      return document(
        vitrant.site.defaultLocale,
        '<title>Editing</title>',
        `<p id="edit-status" role="status"></p><main id="edit-root"></main><script id="edit-config" type="application/json">${inlineJson(config)}</script><script type="module" src="/assets/edit.js"></script>`,
      )
    },
  }
}
```

### server/main.ts

```ts
import { readFile } from 'node:fs/promises'
import { createServer, type IncomingMessage } from 'node:http'
import { Readable } from 'node:stream'
import { binding } from './project-binding.ts'
import { createVitrant } from './vitrant.ts'
import { createHandler } from './handle.ts'
import { text } from './respond.ts'

function requestOf(incoming: IncomingMessage): Request {
  const url = new URL(incoming.url ?? '/', `http://${incoming.headers.host ?? 'localhost'}`)
  const method = incoming.method ?? 'GET'
  const headers = new Headers()
  for (const [name, value] of Object.entries(incoming.headers)) {
    for (const one of Array.isArray(value) ? value : [value ?? '']) {
      headers.append(name, one)
    }
  }
  const init: RequestInit & { duplex?: 'half' } =
    method === 'GET' || method === 'HEAD' ? { method, headers } : { method, headers, body: Readable.toWeb(incoming) as ReadableStream, duplex: 'half' }
  return new Request(url, init)
}

const vitrant = await createVitrant(process.env)
const editBundle = await readFile('dist/edit.js', 'utf8')
const handle = createHandler(vitrant, binding(vitrant), () => undefined)

async function ownFile(url: string): Promise<Response | undefined> {
  if (url === '/assets/edit.js') {
    return new Response(editBundle, { headers: { 'content-type': 'text/javascript; charset=utf-8', 'cache-control': 'no-cache' } })
  }
  const example = /^\/_vitrant\/examples\/([a-z0-9_-]+\.(webp|png))$/i.exec(url)
  if (example === null) {
    return undefined
  }
  const file = await readFile(`public/_vitrant/examples/${example[1]}`).catch(() => undefined)
  return file === undefined ? undefined : new Response(new Uint8Array(file), { headers: { 'content-type': `image/${example[2]}` } })
}

createServer(async (incoming, outgoing) => {
  const response =
    (await ownFile(incoming.url ?? '/')) ??
    (await handle(requestOf(incoming)).catch((error: unknown) => {
      console.error(error)
      return text('Internal error', 500, { 'cache-control': 'no-store' })
    }))
  const cookies = response.headers.getSetCookie()
  outgoing.writeHead(response.status, { ...Object.fromEntries(response.headers), ...(cookies.length === 0 ? {} : { 'set-cookie': cookies }) })
  if (response.body === null) {
    outgoing.end()
    return
  }
  Readable.fromWeb(response.body as Parameters<typeof Readable.fromWeb>[0]).pipe(outgoing)
}).listen(Number(process.env['PORT'] ?? 3000))
```

Answer your own files and server routes before you call the handler, as `ownFile()` does. The handler treats each other address as content and answers 404 for it. The admin loads example images from `/_vitrant/examples/` of your frontend, so serve that folder. Serve `/sitemap.xml` and `/robots.txt` here too, with the sample of [delivery/pages.md](./delivery/pages.md#the-sitemap).

Never put `incoming.url` into a file path without a check, because a visitor writes it. The pattern in `ownFile()` accepts one plain file name only.

## The routes of an integration

Read this when you set up the router, a proxy, or a firewall.

### All routes

| Route | Answers | Cache | Called by |
| --- | --- | --- | --- |
| `GET /<address>` | 200 page, 301 or stored redirect, 404 page | By delivery mode, 404 revalidates | Visitor, search engine |
| `GET /<address>` in a frame with the cookie `vitrant_preview` | The draft | `no-store` | Admin canvas in **Preview** |
| `GET`, `HEAD /<path of a file route>` | 302 to the file, or the file | By delivery mode | Visitor |
| `GET /_vitrant/edit?route=&locale=&kind=&template=` | The edit page | `no-store`, `frame-ancestors` | Admin editor |
| `GET /_vitrant/harness?block=<type>&capture=1` | One block with sample content. Optional. | `no-store`, `frame-ancestors` | You, to make example images |
| `GET /_vitrant/preview?token=&to=` | 303 and the cookie, or 400 | `no-store` | Admin, preview link |
| `GET /_vitrant/preview/<entry id>` | The draft of one entry, 404, 403, or 410 | `no-store`, `noindex, nofollow` | Person with a preview link |
| `GET /_vitrant/leave-preview?to=` | 303, and the cookie is removed | `no-store` | Link of your preview notice |
| `GET /_vitrant/site-preview/<address>` | The page of a launch, 404, 403, 410, or a redirect | `no-store`, `noindex, nofollow`, `frame-ancestors 'none'` | Person who previews a launch |
| `POST /_vitrant/revalidate` | `{ ok, event, paths, locales }`, 400, 401, 413, or 503 | `no-store` | Webhook of Vitrant |
| `GET /_vitrant/extension`, `POST /_vitrant/extension/record-source/search`, `POST /_vitrant/extension/record-source/get`, `POST /_vitrant/extension/form-destination/submit` | The description of the record sources and form destinations, or their answers. 401 for every refused call. Only for a frontend that serves record sources or form destinations. See [Record sources](./delivery/records.md#record-sources) and [A form destination of the frontend](./delivery/records.md#a-form-destination-of-the-frontend) | `no-store` | The Vitrant API |
| `GET /_vitrant/menus?locale=&edit=1&sitePreview=1` | `{ menus }` | `no-store`, or `private` with rules | Browser |
| `GET /_vitrant/settings?locale=&edit=1` | `{ settings }` | `no-store` | Browser |
| `GET /_vitrant/files?locale=` | The file route table of a language | `no-store` | Browser or your own code |
| `GET /_vitrant/search?q=&locale=&limit=` | The search answer | `no-store` | Browser |
| `POST /_vitrant/forms` | The answer of the API, 400, or 413 | `no-store` | Browser |
| `GET`, `HEAD /_vitrant/assets/<asset id>/file` | The original file, 206, 416, 404, or 502 | As the API sends it | Visitor |
| `GET /_vitrant/resolve?address=` | `page`, `redirect`, `not-found`, `document`, or 400. Only for a router in the browser. | `no-store` | Browser |
| `GET /_vitrant/examples/<file>` | A static example image | As you like | Admin block panel |
| `GET /sitemap.xml`, `/robots.txt` | Yours | Revalidate | Search engine |

The paths below `/_vitrant/` are fixed. The admin, the webhook, and the browser helpers of the adapter packages use them. Do not rename them.

`/_vitrant/extension` and the paths below it are called by the server of Vitrant, signed with `VITRANT_EXTENSION_SECRET`. They belong to no site. In the mode for several sites, let them pass before the step that finds the site, as `/_vitrant/revalidate` does. A proxy or firewall must let the Vitrant API reach them.

The paths `/_vitrant/board` and `/_vitrant/samples/` belong to the theme library. A frontend of your own does not serve them.

A deployment below a base path serves all routes below it. The value comes from the Vitrant field **Path after the domain** of the site, such as `/shop` (an example). Set `basePath` of the request site to it, put it into the **Frontend URL**, give it to `revalidatedPathsOf()`, and compare it at build, see [The base path](./delivery/addresses.md#the-base-path).

### Reserved paths

No content has a path below `/admin`, `/api`, `/_preview`, `/_vitrant`, or `/.well-known`. `DEFAULT_RESERVED_PATH_PREFIXES` of `@vitrant/core` is this list. Add the folder of your build files as a framework prefix, in lower case, so that no file route can take it.

### One decision for each request

`requestDecisionOf(input, site, lookups)` of `@vitrant/core` decides the status, the headers, and the kind of each request, before a page renders.

| `input` member | Type | Meaning |
| --- | --- | --- |
| `method` | `string` | The method |
| `pathname` | `string` | The path without the base path |
| `search` | `string` | The query with `?`, or an empty text |
| `previewCookie` | `string \| undefined` | The value of the cookie `vitrant_preview` |
| `framed` | `boolean` | `true` when the header `sec-fetch-dest` is `iframe` |
| `internal` | `boolean` | `true` only for a request that your server sends to itself after a `rewrite` |

- Always pass `internal: false` when your server renders without a second request.
- Never let a visitor set `internal`. If you mark internal requests with a header, put a secret value into it.

`site` is a `RequestSite`:

| Member | Required | Meaning |
| --- | --- | --- |
| `siteId` | Yes | The site |
| `locales`, `defaultLocale`, `localePrefix` | Yes | The languages |
| `localeParameter`, `formerLocaleParameter` | No | The query parameter of the language, and the old one |
| `countries`, `country`, `url` | No | The countries, the country of this deployment, the site address |
| `notFoundPath` | Yes | The content path of the 404 entry |
| `delivery` | Yes | The `DeliveryConfig` |
| `assetBaseUrl` | Yes | The base of asset addresses |
| `fileBaseUrl` | No | The base of file route redirects. Without it, the asset base. |
| `basePath` | Yes | The base path of the app, or an empty text |
| `adminOrigins` | Yes | From `adminOriginsOf()` of `@vitrant/core` |

`lookups` holds your names and your reads:

| Member | Meaning |
| --- | --- |
| `names.editPage`, `names.harnessPage` | `/_vitrant/edit` and `/_vitrant/harness` |
| `names.entryPreviewPrefix` | `/_vitrant/preview/` |
| `names.livePrefix` | The marker of a draft in a `rewrite`. You choose it below `/_vitrant/`. |
| `names.notFoundPage` | The marker of the 404 page. `NOT_FOUND_ROUTE_PATH` is `/_vitrant/not-found`. |
| `names.frameworkPrefixes` | The path prefixes of your build files |
| `names.frameAncestors` | `frameAncestorsPolicy` of `@vitrant/core` |
| `tablesOf(locale)` | The published paths and redirects, from `createTablesCache` and `readRouteTables`. `undefined` when they cannot be read. |
| `fileRoute(locale, path, fresh)` | From `createFileTableCache` |
| `entryPreview({ entryId, token })` | `fetchDraft()`, or `undefined` when it throws |
| `sitePreview({ path, locale, token })` | `sitePreviewAnswerOf()`, or `undefined` when it throws |

The decision takes this order. The first step that matches wins.

| Order | Request | Answer |
| --- | --- | --- |
| 1 | A path with a broken encoding | `render` 404 |
| 2 | The edit page or the harness page | `continue` with `frame-ancestors` and `no-store` |
| 3 | The preview of one entry | Without cookie `render` 404. Rejected token `render` 403 and delete the cookie. Ended `render` 410. Unknown `render` 404. Else `continue`. |
| 4 | Below `/_vitrant/site-preview` | See [The site preview page](#the-site-preview-page) |
| 5 | Any other path below `/_vitrant/` | `continue` with `no-store` |
| 6 | `internal` | `continue` |
| 7 | The preview cookie, in a frame | `rewrite` to `livePrefix` and the path: render the draft |
| 8 | A method other than GET and HEAD | `continue` |
| 9 | A published file route | `redirect` or `file` |
| 10 | A path that is not canonical, such as `/About` or `/about/` | `redirect` 301 |
| 11 | The tables cannot be read | `unavailable` |
| 12 | An address in an old form of the languages | `redirect` 301 |
| 13 | A published page | Under the `always` mode without prefix `redirect` 301. With a language parameter `rewrite` to `/<language><path>`. Else `continue` with `content-language`. |
| 14 | A stored redirect | `redirect` with its status |
| 15 | All else | `render` 404 |

| Answer | Members | What you do |
| --- | --- | --- |
| `continue` | `headers`, `cookie?` | Render what the path names, with these headers |
| `rewrite` | `pathname`, `headers` | For `livePrefix`, render the draft. Else render the published page. |
| `redirect` | `location`, `status`, `headers`, `cookie?` | Send it. The location already holds the base path. |
| `render` | `status`, `headers`, `page?`, `cookie?` | Render a page with this status. With `page`, it is `<notFoundPage>/<language>`: the 404 page. |
| `file` | `route`, `answer` | Stream `answer.url` with `answer.headers` |
| `unavailable` | none | Answer `SOURCE_UNAVAILABLE`: 503 with `retry-after: 5` |

A `cookie` is `{ kind: 'set', value, maxAge }` or `{ kind: 'delete' }`. Apply it to the response of each kind.

### server/respond.ts

```ts
import { type CookieChange, PREVIEW_COOKIE, previewCookieOptions, setCookieHeader, SOURCE_UNAVAILABLE } from '@vitrant/core'

export function html(body: string, status: number, headers: Readonly<Record<string, string>>): Response {
  return new Response(body, { status, headers: { ...headers, 'content-type': 'text/html; charset=utf-8' } })
}

export function text(body: string, status: number, headers: Readonly<Record<string, string>> = {}): Response {
  return new Response(body, { status, headers: { ...headers, 'content-type': 'text/plain; charset=utf-8' } })
}

export function json(body: unknown, status = 200, headers: Readonly<Record<string, string>> = {}): Response {
  return new Response(JSON.stringify(body), {
    status,
    headers: { 'cache-control': 'no-store', ...headers, 'content-type': 'application/json' },
  })
}

export function unavailable(): Response {
  return text(SOURCE_UNAVAILABLE.message, SOURCE_UNAVAILABLE.status, SOURCE_UNAVAILABLE.headers)
}

export function previewCookieHeader(change: CookieChange, secure: boolean): string {
  return setCookieHeader({
    name: PREVIEW_COOKIE,
    value: change.kind === 'set' ? change.value : '',
    ...previewCookieOptions(secure, change.kind === 'set' ? change.maxAge : 0),
  })
}
```

### server/handle.ts

```ts
import {
  cookieFromHeader,
  isSitePreviewAddress,
  PREVIEW_COOKIE,
  PREVIEW_END_CODES,
  proxiedFileStatusOf,
  requestDecisionOf,
  upstreamFileHeaders,
  upstreamRequestHeaders,
} from '@vitrant/core'
import { apiResponse, type Purge } from './api.ts'
import type { Binding } from './binding.ts'
import type { Vitrant } from './vitrant.ts'
import { entryPreviewPage, framedDraftPage, notFoundPage, publishedPage, sitePreviewPage } from './pages.ts'
import { html, previewCookieHeader, text, unavailable } from './respond.ts'

export function createHandler(vitrant: Vitrant, binding: Binding, purge: Purge): (request: Request) => Promise<Response> {
  const { names } = vitrant.lookups
  return async (request) => {
    const url = new URL(request.url)
    const pathname = url.pathname.slice(vitrant.site.basePath.length) || '/'
    const decision = await requestDecisionOf(
      {
        method: request.method,
        pathname,
        search: url.search,
        previewCookie: cookieFromHeader(request.headers.get('cookie') ?? undefined, PREVIEW_COOKIE),
        framed: request.headers.get('sec-fetch-dest') === 'iframe',
        internal: false,
      },
      vitrant.site,
      vitrant.lookups,
    )
    const context = { vitrant, binding, request }
    const respond = async (): Promise<Response> => {
      switch (decision.kind) {
        case 'unavailable':
          return unavailable()
        case 'redirect':
          return new Response(null, { status: decision.status, headers: { ...decision.headers, location: decision.location } })
        case 'file': {
          const { answer } = decision
          const upstream = await fetch(answer.url, { headers: upstreamRequestHeaders(Object.fromEntries(request.headers)) }).catch(
            () => undefined,
          )
          const status = upstream === undefined ? undefined : proxiedFileStatusOf(upstream.status)
          if (upstream === undefined || status === undefined) {
            return text('The file cannot be read.', 502)
          }
          const headers = new Headers({ ...answer.headers, ...upstreamFileHeaders(upstream.headers) })
          return new Response(request.method === 'HEAD' || status === 416 ? null : upstream.body, { status, headers })
        }
        case 'rewrite':
          return decision.pathname.startsWith(names.livePrefix)
            ? framedDraftPage(context, decision.headers)
            : publishedPage(context, decision.headers)
        case 'render': {
          const own = pathname.startsWith('/_vitrant/') || decision.status !== 404 ? undefined : binding.ownPage(pathname)
          if (own !== undefined) {
            return html(own, 200, { 'cache-control': 'max-age=0, must-revalidate' })
          }
          if (decision.page !== undefined) {
            return notFoundPage(context, decision.page.slice(names.notFoundPage.length + 1), decision.headers)
          }
          if (decision.status === 404 && isSitePreviewAddress(pathname)) {
            return sitePreviewPage(context, 404, decision.headers)
          }
          const end = decision.status === 410 ? PREVIEW_END_CODES.closed : PREVIEW_END_CODES.ended
          return html(binding.previewEnded(end), decision.status, decision.headers)
        }
        case 'continue': {
          if (pathname === names.editPage) {
            return html(binding.editPage(), 200, decision.headers)
          }
          if (pathname.startsWith(names.entryPreviewPrefix)) {
            const entryId = decodeURIComponent(pathname.slice(names.entryPreviewPrefix.length))
            return entryPreviewPage(context, entryId, decision.headers)
          }
          if (isSitePreviewAddress(pathname)) {
            return sitePreviewPage(context, 200, decision.headers)
          }
          if (pathname.startsWith('/_vitrant/')) {
            return apiResponse(vitrant, purge, request)
          }
          if (request.method !== 'GET' && request.method !== 'HEAD') {
            return text('This address does not take this method.', 405, { allow: 'GET, HEAD' })
          }
          return publishedPage(context, decision.headers)
        }
      }
    }
    const response = await respond()
    if ((decision.kind === 'continue' || decision.kind === 'redirect' || decision.kind === 'render') && decision.cookie !== undefined) {
      const secure = url.protocol === 'https:' || (vitrant.trustProxy && request.headers.get('x-forwarded-proto') === 'https')
      response.headers.append('set-cookie', previewCookieHeader(decision.cookie, secure))
    }
    return request.method === 'HEAD' ? new Response(null, { status: response.status, headers: response.headers }) : response
  }
}
```

To verify, run these commands against the server and compare the status and the headers.

| Command | Expected |
| --- | --- |
| `curl -I http://localhost:3000/` | 200, `cache-control`, `content-language` |
| `curl -I http://localhost:3000/ABOUT` | 301 to the lower case path |
| `curl -I http://localhost:3000/no-such-page` | 404, `x-robots-tag: noindex` |
| `curl -I http://localhost:3000/_vitrant/edit` | 200, `content-security-policy` with the admin origin, `no-store` |
| `curl -I http://localhost:3000/_vitrant/nothing` | 404 |

## The catch-all page

Read this when you render published pages.

One route answers all content addresses. It does these steps.

1. Split the address into language and content path with `splitLocale(site, pathname, search)`.
2. Read the page with `resolveServed(source, site, path, locale)`. A `not-found` answer carries the 404 entry of the site when one is published.
3. For `site-not-found`, answer 503 with `This site is not available.` and write `resolution.message` to your log. Never show that message to a visitor, because it names the API address.
4. When the source throws, answer 503 with `SOURCE_UNAVAILABLE`.
5. For `redirect`, send `redirectTargetOf()` with its status. For `file`, send `fileNavigationOf()`.
6. When your project owns the address and Vitrant has no page there, draw your page with 200.
7. Without a snapshot, answer 404.
8. Decide the rules about the visitor on the snapshot.
9. Build the page state, and render it.
10. Send the status, `content-language`, and the cache headers.

`requestDecisionOf()` makes the redirects of old addresses, of the `always` mode, and of stored redirects before the page. A server that does not call it must call `formerAddressOf()`, `formerAddressRedirectOf()`, and `localePrefixRedirectOf()` itself, in this order, after the stored redirect.

| Resolution | Status | Render |
| --- | --- | --- |
| `page` | 200 | The page |
| `not-found` with a snapshot | 404 | The 404 entry |
| `not-found` without a snapshot | 404 | Your own page with a way on, see [editing.md](./editing.md#look-and-layout). The reference server answers the text `Page not found` only, to stay short. |
| `redirect` | Its status | Nothing |
| `file` | 302 | Nothing |
| `site-not-found` | 503 | Nothing |

An empty site, with no published page, answers 404 on each address. That is correct.

### The order of the rules about the visitor

Decide the rules after the resolution and before the page state, the render, and each data payload. [delivery/visitor-rules.md](./delivery/visitor-rules.md#rules-about-the-visitor) has the options and the result.

- Always put `decided.snapshot` into the HTML and into each hydration payload, and never the snapshot of the source, because the source holds all blocks.
- Always decide the menus too, with a `drawSeed` that returns an empty text, and send no cookie for a menu.
- Never store a response that sets the experiment cookie.

```ts
import { randomBytes } from 'node:crypto'
import {
  cookieFromHeader,
  deliveryModeOfSnapshot,
  type EntrySnapshot,
  resolveForBuild,
  viewAsPreviewOf,
  visitorPageOf,
  visitorSeedFromBytes,
} from '@vitrant/core/server'
import type { Vitrant } from './vitrant.ts'

export interface Decided<Page extends EntrySnapshot> {
  readonly snapshot: Page
  readonly headers: Readonly<Record<string, string>>
  readonly experiments: Readonly<Record<string, string>>
  readonly setCookie?: string
}

export function visitorStep<Page extends EntrySnapshot>(
  vitrant: Vitrant,
  request: Request,
  snapshot: Page,
  part: 'page' | 'menu' = 'page',
): Decided<Page> {
  if (vitrant.static) {
    const built = resolveForBuild(snapshot)
    return { snapshot: built.snapshot, headers: {}, experiments: built.experiments }
  }
  const url = new URL(request.url)
  const { mode, revalidateSeconds } = deliveryModeOfSnapshot(vitrant.site.delivery, {
    path: snapshot.path ?? '/',
    ...(snapshot.requestPhase === true ? { requestPhase: true } : {}),
  })
  const page = visitorPageOf(
    snapshot,
    {
      header: (name) => request.headers.get(name) ?? undefined,
      query: (name) => url.searchParams.get(name) ?? undefined,
      cookie: (name) => cookieFromHeader(request.headers.get('cookie') ?? undefined, name),
    },
    {
      mapping: vitrant.signals,
      context: { now: new Date(), ownHosts: [url.host], trustedProxy: vitrant.trustSignalHeaders },
      assignment: {
        secrets: vitrant.assignmentSecrets,
        drawSeed: part === 'menu' ? () => '' : () => visitorSeedFromBytes(randomBytes(16)),
        consent: () => cookieFromHeader(request.headers.get('cookie') ?? undefined, 'site_consent') === 'yes',
        secure: url.protocol === 'https:' || (vitrant.trustProxy && request.headers.get('x-forwarded-proto') === 'https'),
      },
      cache: { siteCacheKey: vitrant.site.siteId, address: url.pathname, tags: snapshot.tags, mode, revalidateSeconds },
    },
  )
  return {
    snapshot: page.snapshot,
    headers: page.headers,
    experiments: page.experiments,
    ...(page.setCookie === undefined || part === 'menu' ? {} : { setCookie: page.setCookie }),
  }
}

export function previewStep<Page extends EntrySnapshot>(snapshot: Page, viewAs: Parameters<typeof viewAsPreviewOf>[1]): Decided<Page> {
  const page = viewAsPreviewOf(snapshot, viewAs)
  return { snapshot: page.snapshot, headers: page.headers, experiments: page.experiments }
}
```

The `consent` line is the answer of the visitor. Without it, no visitor goes into a part of an experiment. The cookie `site_consent` is an example: your cookie banner writes it, see [Consent](./delivery/visitor-rules.md#consent).

### server/pages.ts

```ts
import {
  alternateLinksOf,
  cookieFromHeader,
  countryVersionsOf,
  deploymentOriginOf,
  describeDraftIssues,
  draftResolutionOf,
  fetchDraft,
  fileNavigationOf,
  fromSitePreviewAddress,
  languageVersionsOf,
  pageStateOf,
  pageUrlOf,
  PREVIEW_COOKIE,
  previewStateOf,
  previewTokenOf,
  redirectCacheControl,
  redirectTargetOf,
  requestOriginOf,
  requestPageStateOf,
  type ResolveResponse,
  resolveServed,
  type Snapshot,
  splitLocale,
  unavailableOf,
} from '@vitrant/core'
import type { Binding } from './binding.ts'
import type { Vitrant } from './vitrant.ts'
import { html, text, unavailable } from './respond.ts'
import { previewStep, visitorStep } from './visitor.ts'

type HeaderRecord = Readonly<Record<string, string>>

interface Split {
  readonly locale: string
  readonly path: string
}

export interface PageContext {
  readonly vitrant: Vitrant
  readonly binding: Binding
  readonly request: Request
}

function cookieOf(request: Request): string | undefined {
  return cookieFromHeader(request.headers.get('cookie') ?? undefined, PREVIEW_COOKIE)
}

function stateOf({ vitrant, request }: PageContext, resolution: ResolveResponse, snapshot: Snapshot, split: Split) {
  const seen = requestOriginOf(request.headers, {
    trustProxy: vitrant.trustProxy,
    protocol: new URL(request.url).protocol === 'https:' ? 'https' : 'http',
  })
  const origin = deploymentOriginOf(vitrant.site, seen)
  const pageUrl = pageUrlOf(vitrant.site, origin, vitrant.site.basePath, split)
  if (resolution.renderMode === 'preview') {
    return requestPageStateOf(resolution, snapshot, vitrant.site, { ...seen, pageUrl })
  }
  return pageStateOf(resolution, snapshot, {
    pageUrl,
    assetBaseUrl: vitrant.site.assetBaseUrl,
    alternates: alternateLinksOf(vitrant.site, origin, vitrant.site.basePath, resolution),
    versions: languageVersionsOf(vitrant.site, vitrant.site.basePath, resolution),
    countries: countryVersionsOf(vitrant.site, origin, vitrant.site.basePath, resolution),
  })
}

function show(context: PageContext, resolution: ResolveResponse, split: Split, status: number, headers: HeaderRecord): Response {
  const { vitrant, binding, request } = context
  const snapshot = resolution.snapshot
  if (snapshot === undefined) {
    const issues = resolution.draftIssues
    const message = issues === undefined ? 'Page not found' : `${describeDraftIssues(issues)} No published page exists at this path yet.`
    return text(message, 404, headers)
  }
  const preview = resolution.renderMode === 'preview'
  const decided = preview ? previewStep(snapshot, resolution.viewAs) : visitorStep(vitrant, request, snapshot)
  const { viewAs, ...rest } = resolution
  const shown: ResolveResponse = {
    ...rest,
    snapshot: decided.snapshot,
    ...(viewAs === undefined ? {} : { viewedAs: viewAs.label }),
  }
  const state = stateOf(context, shown, decided.snapshot, split)
  const body = binding.page({
    state,
    preview: previewStateOf(state, { baseUrl: vitrant.site.basePath, path: new URL(request.url).pathname, insideFrame: false }),
    experiments: decided.experiments,
  })
  const decidedWins = !preview && (status === 200 || snapshot.deferred !== undefined)
  const response = html(body, status, decidedWins ? { ...headers, ...decided.headers } : { ...decided.headers, ...headers })
  if (!response.headers.has('content-language')) {
    response.headers.set('content-language', decided.snapshot.locale)
  }
  if (decided.setCookie !== undefined) {
    response.headers.append('set-cookie', decided.setCookie)
  }
  return response
}

function moved(vitrant: Vitrant, resolution: ResolveResponse, split: Split): Response | undefined {
  const headers = { 'cache-control': redirectCacheControl() }
  if (resolution.kind === 'redirect' && resolution.to !== undefined) {
    const to = redirectTargetOf(vitrant.site, split.locale, { ...resolution, to: resolution.to })
    return new Response(null, { status: resolution.status ?? 301, headers: { ...headers, location: encodeURI(`${vitrant.site.basePath}${to}`) } })
  }
  const file = fileNavigationOf(resolution, vitrant.site.fileBaseUrl)
  return file === undefined
    ? undefined
    : new Response(null, { status: file.redirectCode, headers: { ...headers, location: file.to } })
}

export async function publishedPage(context: PageContext, headers: HeaderRecord): Promise<Response> {
  const { vitrant, request } = context
  const url = new URL(request.url)
  const split = splitLocale(vitrant.site, url.pathname, url.search)
  const published = await resolveServed(vitrant.source, vitrant.site, split.path, split.locale).catch(() => undefined)
  if (published === undefined) {
    return unavailable()
  }
  if (published.kind === 'site-not-found') {
    const refusal = unavailableOf(published)
    console.error(published.message)
    return text(refusal?.statusMessage ?? '', refusal?.statusCode ?? 503, { 'cache-control': 'no-store' })
  }
  return moved(vitrant, published, split) ?? show(context, published, split, published.kind === 'not-found' ? 404 : 200, headers)
}

export async function framedDraftPage(context: PageContext, headers: HeaderRecord): Promise<Response> {
  const { vitrant, request } = context
  const url = new URL(request.url)
  const split = splitLocale(vitrant.site, url.pathname, url.search)
  const published = await resolveServed(vitrant.source, vitrant.site, split.path, split.locale).catch(() => undefined)
  if (published === undefined || published.kind === 'site-not-found') {
    return unavailable()
  }
  const token = previewTokenOf(cookieOf(request), { framed: true, byEntry: false, sitePreview: false })
  const draft =
    token === undefined
      ? undefined
      : await fetchDraft(vitrant.apiUrl, { siteId: vitrant.site.siteId, locale: split.locale, path: split.path, token }).catch(() => undefined)
  const resolution: ResolveResponse =
    draft?.kind === 'page'
      ? draftResolutionOf(draft.snapshot, true, published, draft.launch, draft.viewAs)
      : { ...published, framed: true, ...(draft?.kind === 'render-failed' ? { draftIssues: draft.issues } : {}) }
  return moved(vitrant, resolution, split) ?? show(context, resolution, split, resolution.kind === 'not-found' ? 404 : 200, headers)
}

export async function notFoundPage(context: PageContext, locale: string, headers: HeaderRecord): Promise<Response> {
  const { vitrant } = context
  const found = await resolveServed(vitrant.source, vitrant.site, vitrant.site.notFoundPath, locale).catch(() => undefined)
  if (found === undefined || found.kind === 'site-not-found') {
    return unavailable()
  }
  const resolution: ResolveResponse =
    found.kind === 'page' ? { kind: 'not-found', snapshot: found.snapshot } : { kind: 'not-found' }
  return show(context, resolution, { locale, path: vitrant.site.notFoundPath }, 404, headers)
}

export async function entryPreviewPage(context: PageContext, entryId: string, headers: HeaderRecord): Promise<Response> {
  const { vitrant, request } = context
  const token = previewTokenOf(cookieOf(request), { framed: false, byEntry: true, sitePreview: false })
  const draft = token === undefined ? undefined : await fetchDraft(vitrant.apiUrl, { entryId, token }).catch(() => undefined)
  if (draft?.kind !== 'page') {
    return text('The preview link expired. Open the preview again from the admin.', 404, headers)
  }
  const resolution = draftResolutionOf(draft.snapshot, false, undefined, draft.launch, draft.viewAs)
  return show(context, resolution, { locale: draft.snapshot.locale, path: draft.snapshot.path ?? '/' }, 200, headers)
}

export async function sitePreviewPage(context: PageContext, status: number, headers: HeaderRecord): Promise<Response> {
  const { vitrant, binding, request } = context
  const url = new URL(request.url)
  const inner = new URL(fromSitePreviewAddress(`${url.pathname}${url.search}`) ?? '/', url)
  const split = splitLocale(vitrant.site, inner.pathname, inner.search)
  const token = previewTokenOf(cookieOf(request), { framed: false, byEntry: false, sitePreview: true })
  const answer = await vitrant.lookups.sitePreview({ path: split.path, locale: split.locale, token })
  if (answer === undefined) {
    return unavailable()
  }
  if (answer.kind === 'ended') {
    return html(binding.previewEnded(answer.end), status, headers)
  }
  return show(context, answer.resolution, split, status, headers)
}
```

The page state of a published page needs the origin of the deployment. `deploymentOriginOf()` takes the site URL, then the domain of the country, then the site address, and then the host of the request. A render that has no host, such as a cached or a static render, writes a canonical link without an origin. Set the site address in the admin.

`state.head` holds the title, the meta tags, the links, and the JSON-LD script. Write all of it, and write `state.head.htmlAttrs.lang` into the `html` element. For a document from a template, use `withDocumentLanguage(html, language)`. See [delivery/head-and-search.md](./delivery/head-and-search.md#the-head-of-a-page).

### Pages that your project answers

A published page at an address wins over your page. In the reference server, `ownPage()` runs only when the decision is a 404, so a stored redirect also wins. A server route that you answer before the handler never asks Vitrant, and an editor cannot publish a page there. See [delivery/addresses.md](./delivery/addresses.md#own-pages).

### Navigation in the browser

A server that renders each page with a document load needs no more. A router in the browser must ask the server before each navigation, because only the server knows redirects, rules, and drafts. The reference route is `GET /_vitrant/resolve?address=<path and query with base path>`, in `server/api.ts`.

| Answer | The router does this |
| --- | --- |
| `{ kind: 'page', snapshot, alternates? }` | Renders it |
| `{ kind: 'not-found', snapshot? }` | Renders the 404 page |
| `{ kind: 'redirect', to, status }` | Navigates to `to`. Load the document when `to` is another origin. Stop after 8 redirects in a row and load the document. |
| `{ kind: 'document' }` | Loads the address as a document |
| Any other status | Loads the address as a document |

The route never answers a draft. It answers `document` for a file route, for an address below `/_vitrant/`, and for a page with rules about the visitor.

- Always parse a `page` answer in the browser with `parseResolution()` of `@vitrant/core`.
- Always keep a navigation inside the site preview with `sitePreviewNavigationOf(from, to)`.
- On a static host the route does not exist. Load each address as a document there.

## The edit page

Read this when the admin editor must show your page. [editing.md](./editing.md#how-edit-mode-works) tells you what the editor does there.

The admin loads `<Frontend URL>/_vitrant/edit` in a frame with these query parameters: `route` (the content path), `locale`, `kind`, and `template`. The page holds no content. The admin sends the draft over `postMessage`, and the page draws it.

### Rules of the server

- Always send `content-security-policy: frame-ancestors <admin origins>` and `cache-control: no-store`. `requestDecisionOf()` returns both.
- Never send `X-Frame-Options`, because it stops the frame.
- Never redirect from this address.
- Never require a login, a consent, or a cookie on this address.
- Never load the edit script on a visitor page, because it holds the edit session that visitors do not need.

### Rules of the browser code

1. Start only inside a frame (`window.parent !== window`).
2. Take the language with `editLocaleOf()` and the path with `editPathOf()`.
3. Create the transport with `createWindowTransport()` and the admin origins. Messages of other origins are dropped.
4. Create the session with `createEditSession()`.
5. On each call of `subscribe`, draw the roots in the render mode `edit`.
6. After the DOM changed, call `reportRendered()`. Never call it before.
7. Report a block that throws with `reportError()`, and a type without a component with `reportUnknownBlocks()`.
8. Show `describeSessionState()` in an element with `role="status"`, and hide the element when the text is empty.
9. Add `EDIT_PAGE_STYLES` to the page.

`createEditSession(options)` of `@vitrant/core`:

| Option | Type | Default | Effect |
| --- | --- | --- | --- |
| `transport` | `Transport` | required | From `createWindowTransport()` |
| `frontendId` | `string` | required | The frontend id of your manifest |
| `deploymentId` | `string` | required | The deployment id of this build, the same as in the manifest |
| `route` | `string` | required | The content path |
| `root` | `Element \| Document` | required | The element that holds the blocks |
| `window` | `Window` | required | The window of the page |
| `capabilities`, `surface`, `versions`, `retryMs`, `maxAttempts` | | Defaults of the package | Leave them out |

The session has `state`, `subscribe(listener)`, `onState(listener)`, `reportRendered()`, `reportError(error)`, `reportUnknownBlocks(type, occurrenceIds)`, and `dispose()`. Call `dispose()` when your page removes the edit view. `createWindowTransport({ self, peer, allowedOrigins, peerOriginHint? })` throws for an empty list of origins.

Your binding marks blocks, fields, and slots. See [editing.md](./editing.md#annotations). Draw the header and the footer of your site around the root, and use `kind` and `template` to place a menu entry in its place. See [editing.md](./editing.md#the-edit-frame).

The menus of the page come from `/_vitrant/menus?locale=<language>&edit=1`. The settings come from `session.state.edit.settings` when the admin sends them, and else from `/_vitrant/settings?locale=<language>&edit=1`. With `edit=1`, the routes answer each language of the site.

```ts
import {
  asSiteId,
  createEditSession,
  createWindowTransport,
  describeSessionState,
  EDIT_PAGE_STYLES,
  editLocaleOf,
  editPathOf,
  type OccurrenceId,
  parentOriginHint,
  type ProjectedNode,
  resolveSettings,
} from '@vitrant/core'

export interface DrawInput {
  readonly roots: readonly ProjectedNode[]
  readonly environment: Readonly<Record<string, unknown>>
  readonly settings: Readonly<Record<string, unknown>> | undefined
  readonly kind: string
  readonly template: string
  readonly onError: (error: unknown, occurrenceId: OccurrenceId) => void
  readonly onUnknownBlock: (type: string, occurrenceId: OccurrenceId) => void
}

export type Draw = (root: HTMLElement, input: DrawInput) => void | Promise<void>

export function startEditPage(draw: Draw): void {
  const config = JSON.parse(document.getElementById('edit-config')?.textContent ?? '{}')
  const root = document.getElementById('edit-root')
  const status = document.getElementById('edit-status')
  if (root === null || status === null) {
    throw new Error('The edit page needs the elements "edit-root" and "edit-status".')
  }
  const styles = document.createElement('style')
  styles.textContent = EDIT_PAGE_STYLES
  document.head.append(styles)
  if (window.parent === window) {
    status.textContent = describeSessionState(undefined, false)
    return
  }
  const query = Object.fromEntries(new URLSearchParams(window.location.search))
  const locale = editLocaleOf(config.site, query)
  const route = editPathOf(config.site, query)
  document.documentElement.lang = locale
  const session = createEditSession({
    transport: createWindowTransport({
      self: window,
      peer: window.parent,
      allowedOrigins: config.adminOrigins,
      peerOriginHint: parentOriginHint(window),
    }),
    frontendId: config.frontendId,
    deploymentId: config.deploymentId,
    route,
    root,
    window,
  })
  session.subscribe(async (roots, edit) => {
    const token = edit.assetToken === undefined ? {} : { assetToken: edit.assetToken }
    await draw(root, {
      roots,
      environment: {
        siteId: asSiteId(config.site.siteId),
        locale,
        route,
        renderMode: 'edit',
        links: edit.links,
        assets: edit.assets,
        assetBaseUrl: config.site.assetBaseUrl,
        properties: edit.properties,
        experiments: edit.experiments,
        ...token,
      },
      settings:
        edit.settings === undefined
          ? undefined
          : resolveSettings(edit.settings, { assets: edit.assets, links: edit.links, assetBaseUrl: config.site.assetBaseUrl, ...token }),
      kind: query['kind'] ?? '',
      template: query['template'] ?? '',
      onError: (error, occurrenceId) => session.reportError({ code: 'block-failed', message: String(error), occurrenceId }),
      onUnknownBlock: (type, occurrenceId) => session.reportUnknownBlocks(type, [occurrenceId]),
    })
    session.reportRendered()
  })
  session.onState((state) => {
    status.textContent = describeSessionState(state, true)
    status.hidden = status.textContent === ''
  })
}
```

`browser/main.ts` connects the session to your binding. The sample writes the block types only.

```ts
import { startEditPage } from './edit.ts'

startEditPage((root, input) => {
  root.textContent = input.roots.map((node) => node.type).join(', ')
})
```

The config in the shell holds the admin origins, the frontend id, the deployment id, and the site. Use the same two ids as `scripts/manifest.ts`. The sample binding writes `my-frontend` and `local`: take both from one place, such as `VITRANT_DEPLOYMENT_ID`.

- Never put a token or a secret into this config, because each visitor can open the page.

To verify: open `/_vitrant/edit` in a browser tab. It shows `This page is the editing surface. Open it from the admin.` Then open a page in the admin editor, select a block, and type into a text.

| Message | Cause | Fix |
| --- | --- | --- |
| `The page preview did not load, so you cannot edit on the page.` (admin) | The edit page did not answer or refused the frame | Check the **Frontend URL** and `VITRANT_ADMIN_ORIGINS` |
| `The admin refused this frontend: deployment-mismatch.` | The page and the active manifest have other deployment ids | Use one deployment id for the build and the page, and push again |
| `No admin answered. Open this page from the editor.` | The admin origin is not in the list | Set `VITRANT_ADMIN_ORIGINS` |

### The harness page

The harness page is optional. It is a development page, and your integration decides whether a production build serves `/_vitrant/harness` too. It draws one block with sample content, so that you can develop a block and capture its example image. No admin screen calls it. To build it:

1. Read the query `block`. Find the schema in your manifest.
2. Make a node with `sampleNode(schema, manifest.blocks)` of `@vitrant/core`. It gives a `richtext` field a plain string, not a document. Project it with `projectPlain([node], asEntryId(HARNESS_ENTRY_ID))` of `@vitrant/core`.
3. With `capture` in the query, draw it in the render mode `production`, with `sampleLinks()` and `sampleHeadings()`.
4. Else connect `createMemoryTransportPair()`, `startHarnessAdmin()`, and `createEditSession()`, which gives inline editing without an admin.
5. Serve it only in development, unless you want visitors to see sample blocks.

See [content-model.md](./content-model.md#guidance-and-example-images) for the example images.

## The preview pages

Read this when editors preview drafts or share a preview link.

### The cookie

The admin and each preview link open `/_vitrant/preview?token=<token>&to=<address>`. `to` is the address of the page, or `/_vitrant/preview/<entry id>`. A shared link and a page without an address use the second form.

`previewExchangeOf({ url, forwardedProto, basePath, safeSitePath })` answers 400 without a token, and else 303 with the token, the address, `secure`, and `maxAge`. `safeSitePath` of `@vitrant/core` makes each `to` that leaves the site into `/`.

| Property of the cookie | Value |
| --- | --- |
| Name | `vitrant_preview` (`PREVIEW_COOKIE`) |
| Life | 900 seconds (`PREVIEW_COOKIE_SECONDS`) |
| Flags | `HttpOnly`, `Path=/` |
| Over HTTPS | `SameSite=None; Secure`, so a frame of the admin sends it |
| Over HTTP | `SameSite=Lax` |

- Behind a proxy that ends TLS, set `VITRANT_TRUST_PROXY=true`. Else the server sets a `Lax` cookie, and a frame of the admin on another site does not send it.
- Never put the token into HTML, a payload, or a log.

`leavePreviewOf({ url, basePath, safeSitePath })` answers 303 to the `to` path. Remove the cookie with `maxAge` 0 on that response.

### Where a draft shows

The cookie alone shows no draft. `previewTokenOf(cookie, { framed, byEntry, sitePreview })` returns the token only when one of the three is true. A normal tab on a live address shows the published page.

| Case | Request | Draft read |
| --- | --- | --- |
| Admin canvas in **Preview** | The live address, in a frame, with cookie | `fetchDraft(apiUrl, { siteId, locale, path, token })` |
| Preview of one entry | `/_vitrant/preview/<entry id>`, with cookie | `fetchDraft(apiUrl, { entryId, token })` |
| Site preview | Below `/_vitrant/site-preview/`, with cookie | `sitePreviewAnswerOf()` |

A browser sends `sec-fetch-dest` only over HTTPS and to `localhost`. Over plain HTTP on another host, the canvas **Preview** shows the published page.

### The answers of a draft read

| `fetchDraft()` answer | Cause | In the frame | At `/_vitrant/preview/<entry id>` |
| --- | --- | --- | --- |
| `page` with `snapshot`, `launch?`, `viewAs?` | The draft | Render it as `preview` | Render it |
| `render-failed` with `issues` | The draft cannot render | The published page with `draftIssues` | 404 |
| `not-found` | No such entry or path | The published page | 404 |
| `token-rejected` | Expired or revoked | The published page | 403 `preview-ended`, remove the cookie |
| `ended` | The launch closed | The published page | 410 `launch-closed` |
| It throws | The API does not answer | The published page | 503 |

- Always send `no-store` for a draft, and `x-robots-tag: noindex, nofollow` for an entry preview.
- Always decide rules with `viewAsPreviewOf(snapshot, resolution.viewAs)` for a draft, keep only its label as `viewedAs`, and set no cookie.

A draft can be incomplete. Your components must render it without an error.

### The preview notice

`previewStateOf(state, { baseUrl, path, insideFrame })` gives `isPreview`, `leaveUrl`, `issues`, `viewedAs?`, `launch?`, and `sitePreview`. Draw the notice when `isPreview` is `true`. It is `false` in the admin frame. `insideFrame` is `false` on the server. In the browser it is `window.parent !== window`.

The notice needs a normal link to `leaveUrl`. [editing.md](./editing.md#the-preview-notice) lists what it must hold.

To verify: in the admin, open **More actions**, then **Share a preview link**, create a link, and open it in a private window. You see the draft, the notice, and the way out. Select the leave link and see the published page.

## The site preview page

Read this when editors preview a launch.

A launch preview shows the whole site as the launch will leave it. All its addresses are below `/_vitrant/site-preview`, so a live address never shows it. The admin and each shared link open `/_vitrant/preview?token=&to=/_vitrant/site-preview/...`.

### The steps

1. Take the address of the site with `fromSitePreviewAddress(pathname + search)`, and split it with `splitLocale()`.
2. Take the token with `previewTokenOf(cookie, { framed: false, byEntry: false, sitePreview: true })`.
3. Call `sitePreviewAnswerOf({ apiUrl, siteId, notFoundPath, path, locale, token, now }, { send, live })`.
4. For `ended`, answer `previewEndErrorOf(answer.end).statusCode`, remove the cookie when `dropCookie` is `true`, and draw your page for the end.
5. For `answer`, render `answer.resolution` like a page. It is already a `preview` render with links below the prefix.
6. When `renewSeconds` is set, set the cookie again with that life.

| API answer | Status | Page |
| --- | --- | --- |
| The draft | 200 | The page with `launch` |
| No such page in the launch | 404 | The 404 entry as the launch leaves it |
| The draft cannot render | 200 | The published page with `draftIssues` |
| Token refused, or no cookie | 403 `preview-ended` | Your page for the end |
| Launch closed | 410 `launch-closed` | Your page for the end |
| The API fails | 503 | `SOURCE_UNAVAILABLE`. Never show the published page instead. |

`requestDecisionOf()` makes these statuses, the cookie changes, and the redirects. It keeps each redirect below the prefix.

### Rules

- Always send `no-store`, `x-robots-tag: noindex, nofollow`, and `content-security-policy: frame-ancestors 'none'`.
- Always write each link of your layout below the prefix with `sitePreviewHrefOf(appBase, href)` while `state.sitePreview` is `true`. Do the same for the `action` of each form. Snapshot links are below the prefix already.
- Always read the menus of the page with `sitePreview=1`.
- Always key a payload with `sitePreviewKeyOf(locale, path)`, so that a preview and a live page never share an entry.
- Draw the notice on each page, also on the 404 page.

`isSitePreviewAddress(address)`, `sitePreviewAddress(address)`, and `fromSitePreviewAddress(address)` hold the address rules. `previewEndErrorOf(code)` returns `{ statusCode, statusMessage, data: { code } }`, and `vitrantPreviewEndOf(error)` reads the code from such an error. All are also in `@vitrant/core`.

To verify: in a launch, select **Preview the site**. Follow a link and see that the address stays below `/_vitrant/site-preview/`.

## File routes and the file base

Read this when editors publish files at an address of the site.

A file route is an entry that puts a file at a path. `requestDecisionOf()` answers it before the page, through `fileRoute()` of the lookups. [delivery/pages.md](./delivery/pages.md#file-routes) lists all functions and what the editor sets.

| Delivery of the route | Decision | You do this |
| --- | --- | --- |
| **Redirect to the file** | `redirect` 302 | Send it |
| **Serve from this address** | `file` | Fetch `answer.url`, send `answer.headers`, and stream the body |

For a streamed file:

1. Send the `range` and `if-range` of the visitor with `upstreamRequestHeaders()`.
2. Map the status with `proxiedFileStatusOf()`: 200, 206, or 416. For `undefined`, answer 502.
3. Add `upstreamFileHeaders()` to `answer.headers`.
4. Send no body for HEAD and for 416.

### The file base

The file base is where a file redirect points. `fileRedirectBaseOf(options, env)` returns the option `assetBaseUrl`, else `VITRANT_ASSET_BASE_URL`, else `/_vitrant/assets`. With `/_vitrant/assets`, the visitor stays on your origin, and your server proxies originals.

`GET /_vitrant/assets/<asset id>/file` maps to the API with `assetFileUpstreamOf(pathAndQuery, apiUrl)`. It returns `undefined` for every other path. Answer 404 then.

- Never proxy any other path or an address from the query, because the route then loads what a visitor names.

Image addresses use `assetBaseUrl`, not the file base. The browser of a visitor must reach it.

### Keep the file tables

`createFileTableCache({ read, ttlMs })` keeps the table of each language. It reads again for a request with the preview cookie. Call `clear(locales)` in the revalidation route.

To verify: publish a file route, then run `curl -I http://localhost:3000/<its path>`. It answers 302 or the file.

## The handlers below /_vitrant/

Read this when you write the routes for menus, settings, files, forms, assets, and navigation.

`handlerDecisionOf(table, method, segments)` decides which handler serves a path below `/_vitrant/`. `segments` are the path parts after `_vitrant`. It returns `serve` (with `handler` and `withoutBody` for HEAD), `options` (204 with `allow`), `not-allowed` (405), or `not-found` (404).

| Route | Steps |
| --- | --- |
| Menus | `menusRequestOf(params, site)`, then `source.menus(locale)`, or `sitePreviewMenusOf()` with `sitePreview=1`. Then decide the rules of each menu. |
| Settings | `settingsRequestOf(params, site)`, then `readSiteSettings(source, locale, { assetBaseUrl })`. A site without settings answers `{ settings: {} }`. |
| Files | `filesRequestOf(params, site)`, then `source.files(locale)` |
| Forms | `formRelayOf({ raw, siteId, declaredLength })`, then `POST` the body to `FORM_SUBMIT_PATH` of the API. Pass `retry-after` back. |
| Assets | `assetFileUpstreamOf()`, see [File routes](#file-routes-and-the-file-base) |

A missing `locale` means the default language. A language that the deployment does not serve answers 404 with `The locale "<language>" is not served.`

The forms relay replaces the site of the body with your site. It forwards `x-forwarded-for` only when you trust your proxy, because Vitrant limits submissions by address. See [delivery/forms.md](./delivery/forms.md#forms). The relay passes the answer and its status on as they are, so `message` of a success and the refusal `destination-refused` reach the browser.

- Always give the browser these routes. Never let the browser call Vitrant for content, because the Vitrant address can be private.

```ts
import {
  assetFileUpstreamOf,
  cookieFromHeader,
  type EntrySnapshot,
  fetchPreviewViewAs,
  filesRequestOf,
  FORM_BODY_LIMIT_BYTES,
  FORM_SUBMIT_PATH,
  formRelayOf,
  handlerDecisionOf,
  type HandlerTable,
  leavePreviewOf,
  menusRequestOf,
  PREVIEW_COOKIE,
  previewExchangeOf,
  proxiedFileStatusOf,
  readSiteSettings,
  requestDecisionOf,
  resolveServed,
  revalidatedLocalesOf,
  revalidatedPathsOf,
  safeSitePath,
  searchRequestOf,
  settingsRequestOf,
  sitePreviewMenusOf,
  splitLocale,
  upstreamFileHeaders,
  upstreamRequestHeaders,
  verifyRevalidateCall,
  WEBHOOK_HEADERS,
} from '@vitrant/core/server'
import type { Vitrant } from './vitrant.ts'
import { json, previewCookieHeader, text, unavailable } from './respond.ts'
import { previewStep, visitorStep } from './visitor.ts'

const REVALIDATE_BODY_LIMIT_BYTES = 256 * 1024

export type Purge = (paths: readonly string[], locales: readonly string[]) => void | Promise<void>

interface ApiContext {
  readonly vitrant: Vitrant
  readonly purge: Purge
  readonly request: Request
  readonly url: URL
}

type ApiHandler = (context: ApiContext) => Promise<Response>

async function boundedText(request: Request, limit: number): Promise<string | undefined> {
  const chunks: Uint8Array[] = []
  let size = 0
  for await (const chunk of request.body ?? []) {
    size += chunk.byteLength
    if (size > limit) {
      return undefined
    }
    chunks.push(chunk)
  }
  return Buffer.concat(chunks).toString('utf8')
}

function secureOf({ vitrant, request, url }: ApiContext): boolean {
  return url.protocol === 'https:' || (vitrant.trustProxy && request.headers.get('x-forwarded-proto') === 'https')
}

const preview: ApiHandler = async (context) => {
  const { vitrant, request } = context
  const exchange = previewExchangeOf({
    url: request.url,
    forwardedProto: vitrant.trustProxy ? request.headers.get('x-forwarded-proto') : null,
    basePath: vitrant.site.basePath,
    safeSitePath,
  })
  if (!exchange.ok) {
    return text(exchange.message, exchange.status)
  }
  return new Response(null, {
    status: exchange.status,
    headers: {
      location: exchange.location,
      'cache-control': 'no-store',
      'set-cookie': previewCookieHeader({ kind: 'set', value: exchange.token, maxAge: exchange.maxAge }, exchange.secure),
    },
  })
}

const leavePreview: ApiHandler = async (context) => {
  const left = leavePreviewOf({ url: context.request.url, basePath: context.vitrant.site.basePath, safeSitePath })
  return new Response(null, {
    status: left.status,
    headers: {
      location: left.location,
      'cache-control': 'no-store',
      'set-cookie': previewCookieHeader({ kind: 'delete' }, secureOf(context)),
    },
  })
}

const revalidate: ApiHandler = async ({ vitrant, purge, request }) => {
  const body = await boundedText(request, REVALIDATE_BODY_LIMIT_BYTES)
  if (body === undefined) {
    return json({ ok: false, reason: 'The body is too large.' }, 413)
  }
  const verdict = verifyRevalidateCall(
    {
      body,
      timestamp: request.headers.get(WEBHOOK_HEADERS.timestamp) ?? undefined,
      signature: request.headers.get(WEBHOOK_HEADERS.signature) ?? undefined,
      secret: vitrant.webhookSecret,
    },
    new Date(),
  )
  if (!verdict.ok) {
    return json({ ok: false, reason: verdict.reason }, verdict.status)
  }
  const locales = revalidatedLocalesOf(vitrant.site, verdict.request)
  const paths = revalidatedPathsOf(vitrant.site, verdict.request.paths, vitrant.site.basePath)
  vitrant.tables.clear(locales.length === 0 ? undefined : locales)
  vitrant.files.clear(locales.length === 0 ? undefined : locales)
  await purge(paths, locales)
  return json({ ok: true, event: verdict.request.event, paths, locales })
}

const menus: ApiHandler = async ({ vitrant, request, url }) => {
  const asked = menusRequestOf(url.searchParams, vitrant.site)
  if (!asked.ok) {
    return text(asked.message, asked.status)
  }
  const token = asked.sitePreview ? cookieFromHeader(request.headers.get('cookie') ?? undefined, PREVIEW_COOKIE) : undefined
  const table = asked.sitePreview
    ? await sitePreviewMenusOf(
        { apiUrl: vitrant.apiUrl, siteId: vitrant.site.siteId, locale: asked.locale, token },
        { send: fetch, published: () => vitrant.source.menus(asked.locale) },
      )
    : await vitrant.source.menus(asked.locale)
  const viewAs = token === undefined ? undefined : await fetchPreviewViewAs(vitrant.apiUrl, { siteId: vitrant.site.siteId, token })
  const shown: Record<string, EntrySnapshot> = {}
  let headers: Readonly<Record<string, string>> = { 'cache-control': 'no-store' }
  for (const [key, menu] of Object.entries(table)) {
    if (asked.sitePreview) {
      shown[key] = previewStep(menu, viewAs).snapshot
    } else {
      const decided = visitorStep(vitrant, request, menu, 'menu')
      shown[key] = decided.snapshot
      headers = menu.deferred === undefined ? headers : decided.headers
    }
  }
  return json({ menus: shown }, 200, headers)
}

const settings: ApiHandler = async ({ vitrant, url }) => {
  const asked = settingsRequestOf(url.searchParams, vitrant.site)
  if (!asked.ok) {
    return text(asked.message, asked.status)
  }
  return json({ settings: await readSiteSettings(vitrant.source, asked.locale, { assetBaseUrl: vitrant.site.assetBaseUrl }) })
}

const files: ApiHandler = async ({ vitrant, url }) => {
  const asked = filesRequestOf(url.searchParams, vitrant.site)
  return asked.ok ? json(await vitrant.source.files(asked.locale)) : text(asked.message, asked.status)
}

const search: ApiHandler = async ({ vitrant, url }) => {
  const asked = searchRequestOf(url.searchParams, { ...vitrant.site, search: vitrant.search })
  if (!asked.ok) {
    return 'status' in asked ? text(asked.message, asked.status) : unavailable()
  }
  return json('answer' in asked ? asked.answer : await vitrant.source.search(asked.request))
}

const forms: ApiHandler = async ({ vitrant, request }) => {
  const raw = await boundedText(request, FORM_BODY_LIMIT_BYTES)
  const relay = formRelayOf({
    raw: raw ?? '',
    siteId: vitrant.site.siteId,
    declaredLength: raw === undefined ? String(FORM_BODY_LIMIT_BYTES + 1) : request.headers.get('content-length'),
  })
  if (!relay.ok) {
    return json({ error: relay.error }, relay.status)
  }
  const forwarded = vitrant.trustProxy ? request.headers.get('x-forwarded-for') : null
  const answer = await fetch(`${vitrant.apiUrl}${FORM_SUBMIT_PATH}`, {
    method: 'POST',
    headers: { 'content-type': 'application/json', ...(forwarded === null ? {} : { 'x-forwarded-for': forwarded }) },
    body: relay.body,
  })
  const retryAfter = answer.headers.get('retry-after')
  return new Response(await answer.text(), {
    status: answer.status,
    headers: {
      'content-type': answer.headers.get('content-type') ?? 'application/json',
      'cache-control': 'no-store',
      ...(retryAfter === null ? {} : { 'retry-after': retryAfter }),
    },
  })
}

const assets: ApiHandler = async ({ vitrant, request, url }) => {
  const upstream = assetFileUpstreamOf(`${url.pathname.slice(vitrant.site.basePath.length)}${url.search}`, vitrant.apiUrl)
  if (upstream === undefined) {
    return text('There is no such asset.', 404)
  }
  const answer = await fetch(upstream, { headers: upstreamRequestHeaders(Object.fromEntries(request.headers)) }).catch(() => undefined)
  const status = answer === undefined ? undefined : proxiedFileStatusOf(answer.status)
  if (answer === undefined || status === undefined) {
    return text('The asset cannot be read.', 502)
  }
  const headers = new Headers({ ...upstreamFileHeaders(answer.headers), 'x-content-type-options': 'nosniff' })
  for (const name of ['content-type', 'content-disposition', 'cache-control']) {
    const value = answer.headers.get(name)
    if (value !== null) {
      headers.set(name, value)
    }
  }
  return new Response(request.method === 'HEAD' || status === 416 ? null : answer.body, { status, headers })
}

const resolve: ApiHandler = async ({ vitrant, url }) => {
  const address = url.searchParams.get('address') ?? ''
  if (!address.startsWith('/') || address.startsWith('//')) {
    return text('Send the address of a page of this site.', 400)
  }
  const asked = new URL(address, url)
  const pathname = asked.pathname.slice(vitrant.site.basePath.length) || '/'
  if (pathname.startsWith('/_vitrant/')) {
    return json({ kind: 'document' })
  }
  const decision = await requestDecisionOf(
    { method: 'GET', pathname, search: asked.search, previewCookie: undefined, framed: false, internal: false },
    vitrant.site,
    vitrant.lookups,
  )
  if (decision.kind === 'unavailable') {
    return unavailable()
  }
  if (decision.kind === 'redirect') {
    return json({ kind: 'redirect', to: decision.location, status: decision.status })
  }
  if (decision.kind === 'file') {
    return json({ kind: 'document' })
  }
  const split = splitLocale(vitrant.site, pathname, asked.search)
  const missing = decision.kind === 'render'
  const found = await resolveServed(vitrant.source, vitrant.site, missing ? vitrant.site.notFoundPath : split.path, split.locale)
  if (found.kind === 'site-not-found') {
    return unavailable()
  }
  const snapshot = found.kind === 'redirect' ? undefined : found.snapshot
  if (found.kind === 'redirect' || found.kind === 'file' || snapshot?.deferred !== undefined) {
    return json({ kind: 'document' })
  }
  return json(missing ? { ...found, kind: 'not-found' } : found)
}

const TABLE: HandlerTable<ApiHandler> = {
  preview: { methods: { GET: preview }, below: 'none' },
  'leave-preview': { methods: { GET: leavePreview }, below: 'none' },
  revalidate: { methods: { POST: revalidate }, below: 'none' },
  menus: { methods: { GET: menus }, below: 'none' },
  settings: { methods: { GET: settings }, below: 'none' },
  files: { methods: { GET: files }, below: 'none' },
  search: { methods: { GET: search }, below: 'none' },
  forms: { methods: { POST: forms }, below: 'none' },
  assets: { methods: { GET: assets }, below: 'some' },
  resolve: { methods: { GET: resolve }, below: 'none' },
}

export async function apiResponse(vitrant: Vitrant, purge: Purge, request: Request): Promise<Response> {
  const url = new URL(request.url)
  const segments = url.pathname
    .slice(vitrant.site.basePath.length)
    .split('/')
    .filter((segment) => segment !== '')
    .slice(1)
  const decision = handlerDecisionOf(TABLE, request.method, segments)
  switch (decision.kind) {
    case 'serve': {
      const answer = await decision.handler({ vitrant, purge, request, url }).catch(() => unavailable())
      return decision.withoutBody ? new Response(null, { status: answer.status, headers: answer.headers }) : answer
    }
    case 'options':
      return new Response(null, { status: 204, headers: { allow: decision.allow, 'cache-control': 'no-store' } })
    case 'not-allowed':
      return text('This address does not take this method.', 405, { 'cache-control': 'no-store' })
    case 'not-found':
      return text('There is nothing at this address.', 404, { 'cache-control': 'no-store' })
  }
}
```

## The search route

Read this when your site has a search box.

`GET /_vitrant/search?q=<text>&locale=<language>&limit=<n>` answers from the content source.

1. Call `searchRequestOf(params, { ...site, search })` with the search settings of the site.
2. For `ok: false` with `status`, send it.
3. For `answer`, send it. The search is off then.
4. Else send `source.search(request)`. When it throws, answer 503.

| Search settings | Answer |
| --- | --- |
| Off | `{ "available": false, "mode": "off", "reason": "search-off", "hits": [] }` |
| On | `{ available, mode, query, hits }` |

The browser helpers of the adapter packages call this path. See [delivery/head-and-search.md](./delivery/head-and-search.md#site-search) for the hits and the results page. A static host cannot serve this route.

To verify: `curl 'http://localhost:3000/_vitrant/search?q=about'`.

## The revalidation route

Read this when a publish must show on a site that keeps pages.

Vitrant calls `POST /_vitrant/revalidate` after a publish. [delivery/modes-and-caching.md](./delivery/modes-and-caching.md#cache-headers-and-revalidation) has the events, the headers, and the setup in the admin.

1. Accept `POST` only.
2. Read the raw body, and stop at 256 KiB with 413.
3. Check it with `verifyRevalidateCall({ body, timestamp, signature, secret }, new Date())`. `x-vitrant-timestamp` is an ISO 8601 time. Send `verdict.reason` with `verdict.status` on failure, and change nothing.
4. Take `revalidatedPathsOf(site, request.paths)` and `revalidatedLocalesOf(site, request)`.
5. Drop what the table names.
6. Answer 2xx fast. Vitrant stops waiting after 10 seconds.

| What you keep | Drop it |
| --- | --- |
| Route and redirect tables | `tables.clear(locales)` |
| File tables | `files.clear(locales)` |
| Rendered pages | Each path of `paths`, and each render whose `content-language` names a language of `locales` |
| Kept menus and settings | The languages of `locales` |
| Decided pages with visitor rules | All of them |
| A list of sites, in a deployment of several sites | For an event that starts with `site.` |

`locales` holds the language of each path too, so the drop by language is wide. To drop less, purge by paths when `paths` is not empty and by languages when it is empty. Always drop the tables.

`purge` of `createHandler()` is the place for your render cache and your CDN. The reference server has no render cache, so it passes an empty function.

- Always give a new webhook secret to the server and restart it, because the admin shows the secret one time.
- At start, log `webhookSecretWarning(secret, 'VITRANT_WEBHOOK_SECRET')` of `@vitrant/core` when it returns a sentence. A secret of fewer than 16 characters works, but it is easier to guess.
- With several server processes, one call reaches one process. Use a shared cache, or a short life time.

To verify: in the admin, open **Webhooks**, then **Send test**. The delivery shows as delivered. Publish a change, and load the page.

## Cache rules per delivery mode

Read this when you set headers or keep rendered pages.

| Page | Delivery mode | `cache-control` | May your render cache keep it |
| --- | --- | --- | --- |
| Published | **Prerendered** | `public, max-age=0, must-revalidate, s-maxage=31536000` | Until the webhook or a new build |
| Published | **On demand** | `public, max-age=0, must-revalidate, s-maxage=N, stale-while-revalidate=N` | N seconds, or until the webhook |
| Published | **Server rendered** | The same form | Optional |
| With rules about the visitor | Always server rendered | `private, max-age=0, must-revalidate`, or `no-store` | Only under `renderCache.key` and only when `renderCache.store` is `true` |
| 404 page | | `max-age=0, must-revalidate` and `x-robots-tag: noindex` | Better not |
| Redirect | | `max-age=0, must-revalidate` | The tables only |
| Draft, preview, edit page | | `no-store` | Never |

`deliveryModeOfSnapshot(delivery, snapshot)` returns `{ mode, revalidateSeconds }`. `pointerCacheHeaders(snapshot.tags, mode, revalidateSeconds)` returns the headers with `surrogate-key` and `cache-tag`. `redirectControlOf(status, cacheControl)` returns the rule that a redirect of your own code must get.

A render cache must follow these rules.

- Always skip the cache for a request with the preview cookie and for each path below `/_vitrant/`, because another visitor then reads a draft.
- Always keep the key free of the cookie, and use the site, the path, and the language parameter. `pageKeyOf(site, { path, query })` gives the part of the address.
- Never key a cache by the raw `Host` header, because a visitor writes it.
- Never keep a page past `snapshot.validUntil`.
- Always keep the `content-language` of a kept render, because the revalidation call drops by language.

## Static output

Read this when a build writes files for a static host. [delivery/modes-and-caching.md](./delivery/modes-and-caching.md#static-generation) says what cannot be static.

A static build serves no draft, no preview, no search, no forms, no revalidation, and no rules for single visitors. The edit page needs drafts, so the sample build does not write it. The **Frontend URL** of the site must then point at a server, so that editors can work. A static host also sends no redirect of Vitrant, unless you write its redirect rules from `source.redirects(locale)`.

`generationRoutesOf(input, source)` returns the routes.

| Member | Type | Meaning |
| --- | --- | --- |
| `input.static` | `boolean` | `false` returns no route |
| `input.siteId`, `input.site`, `input.delivery` | | The site |
| `input.appBaseUrl` | `string` | The base path, or `/` |
| `source.label`, `source.setting` | `string` | Names for the failure message, such as the API and `VITRANT_API_URL` |
| `source.listRoutes` | function | `listRoutes(locale)` of the content source |
| result `pages` | `string[]` | The addresses to render |
| result `notFound` | `{ route, fileName }[]` | `/404.html`, and one for each language with a prefix |
| result `frozen` | `number` | Pages that change only with the next build |

The list holds the 404 entry as a page. Skip it, because the not-found routes write it. In a static build, decide the rules with `resolveForBuild()`, as `server/visitor.ts` does for `VITRANT_STATIC`.

```ts
import { mkdir, writeFile } from 'node:fs/promises'
import { dirname, join } from 'node:path'
import { generatedFileOf, generationRoutesOf, splitLocale } from '@vitrant/core/server'
import { createVitrant } from '../server/vitrant.ts'
import { createHandler } from '../server/handle.ts'
import { binding } from '../server/project-binding.ts'

const vitrant = await createVitrant({ ...process.env, VITRANT_STATIC: 'true' })
const handle = createHandler(vitrant, binding(vitrant), () => undefined)
const routes = await generationRoutesOf(
  { static: true, siteId: vitrant.site.siteId, site: vitrant.site, delivery: vitrant.site.delivery, appBaseUrl: '/' },
  { label: `the content API at ${vitrant.apiUrl}`, setting: 'VITRANT_API_URL', listRoutes: (locale) => vitrant.source.listRoutes(locale) },
)

const pages = routes.pages.filter((route) => splitLocale(vitrant.site, route).path !== vitrant.site.notFoundPath)

for (const route of [...pages, ...routes.notFound.map((page) => page.route)]) {
  const response = await handle(new Request(new URL(route, 'http://static.invalid')))
  const file = generatedFileOf(routes.notFound, route, response.status)
  if (file !== undefined && 'skip' in file) {
    continue
  }
  if (file === undefined && response.status !== 200) {
    throw new Error(`The generation stopped, because ${route} answered ${response.status}.`)
  }
  const name = file === undefined ? join(decodeURIComponent(route), 'index.html') : file.fileName
  const target = join('dist/static', name)
  await mkdir(dirname(target), { recursive: true })
  await writeFile(target, await response.text())
}

if (routes.frozen > 0) {
  console.warn(`${routes.frozen} pages have a mode that renders on request. They change only with the next generation.`)
}
```

Run it with `node --env-file=.env scripts/static.ts`. Copy `public/_vitrant/examples/` and your assets to the output. To verify: open `dist/static/index.html` and `dist/static/404.html`, and compare the number of pages with the published pages in the admin.

| Message | Cause | Fix |
| --- | --- | --- |
| `A generated site is one file per path, so a parameter cannot choose its language. Keep the language in the path, or serve the site from a server that renders on request.` | A language parameter | Use paths, or a server |
| `The generation stopped, because <source> did not list the published pages of site "<id>" in "<language>" (<reason>): start it, or set <setting> to the source that holds the site.` | The source does not answer | Start the API |
| `The generation stopped, because <source> lists no published page of site "<id>" in its default language "<language>": publish the site, or set <setting> to the source that holds it.` | Nothing is published | Publish the home page |

## Several sites in one deployment

Read this when one server answers more than one site. The default is one deployment for each site. [delivery/several-sites.md](./delivery/several-sites.md#several-sites) has the rules of the resolution.

A server of several sites puts one step in front of `requestDecisionOf()`. The server reads one `VITRANT_WEBHOOK_SECRET`, and the admin makes a different secret for each webhook. So today only the calls of one webhook pass, and the calls of the others answer 401. This is a limit of the product. See [delivery/several-sites.md](./delivery/several-sites.md#one-webhook-secret-for-several-sites).

1. Read the host with `requestHostOf(headers, { trustForwardedHost })`.
2. Resolve with `resolveSite(index, { host, path })`. Keep the index with `createSiteIndexCache()`.
3. Answer 404 with `No site answers at this address.` when nothing resolves.
4. Read the description of the site with `siteDescriptionSourceFor()`, and keep it with `createKeyedCache()`.
5. Build the request site, the source, and the caches for that site id. Keep one set for each site.
6. Set `basePath` to `siteBaseOf(appBase, resolution)`, and give the decision `resolution.path`.

- Always use `siteCacheKeyOf(resolution)` for each cache of renders and payloads.
- Always set the path of the preview cookie and of the experiment cookie to the prefix of the site.
- Always answer `not-found` for an entry preview whose snapshot names another site.
- Let your build files answer at each host.
- In the revalidation route, take the site from the signed body with `freshRevalidateSiteOf()`, never from the host.

The edit page of this mode needs the site of its request in its config. Take the app base `/`. Static output is not possible.

## The build: discover, collect, and push

Read this when you connect the build to Vitrant. [content-model.md](./content-model.md#the-manifest) describes the manifest, the gate, and the lint rules.

The admin builds its forms and its block panel from the active manifest. A build without a push changes nothing in the admin.

### Layout of the files

```text
src/blocks/hero.schema.ts
src/blocks/hero.ts
src/templates/page.schema.json
public/_vitrant/examples/hero.webp
generated/
```

Each block schema `X.schema.ts`, `.mts`, `.js`, `.mjs`, or `.json` needs one component `X` with one of your component suffixes in the same folder. A template needs no component. The example image of a block is `<type>.webp` or `<type>.png`, with each `/` of the type as `__`.

### The steps

1. `discoverFrontend(directories, { componentSuffixes, fresh? })` finds the schemas and the components. It throws on the first problem. `findFrontend()` returns all problems. `fresh: true` reads changed schema modules again, in a development server.
2. `discoverExampleFiles(directory)` lists the example images. A missing folder is an empty list.
3. `frontendDeclarationOf(options, env)` builds the `frontend` section: languages, delivery, search, canvas width. `withRequestRules()` declares that you decide the rules about the visitor. Declare it only when you do.
4. `buildFrontendManifest()` builds the manifest. It throws with all problems.
5. `lintManifest()` checks it. Stop the build when `lintBlocks(report)` is `true`.
6. Write the files that the server needs: the manifest, the image widths of `imageWidthTable()`, the types of `generateManifestTypes()`, and the JSON Schemas of `jsonSchemaTemplates()`.
7. Push with `pushManifest(apiUrl, token, manifest, { activate: true, environment?, onWarning? })`. It throws when the API refuses. `onWarning` gets each warning of an accepted push, such as a removed field that stored entries still hold. Log it.

```ts
import { mkdir, writeFile } from 'node:fs/promises'
import { dirname, join } from 'node:path'
import {
  DEFAULT_API_URL,
  type FrontendBuildOptions,
  frontendDeclarationOf,
  imageWidthTable,
  nonEmpty,
  withRequestRules,
} from '@vitrant/core'
import {
  buildFrontendManifest,
  discoverExampleFiles,
  discoverFrontend,
  formatLintReport,
  generateManifestTypes,
  jsonSchemaTemplates,
  lintBlocks,
  lintManifest,
  pushManifest,
} from '@vitrant/devkit'

const siteId = nonEmpty(process.env['VITRANT_SITE_ID'])
if (siteId === undefined) {
  throw new Error('Set VITRANT_SITE_ID to the id of the site in the admin.')
}

const options: FrontendBuildOptions = {
  siteId,
  frontendId: 'my-frontend',
  source: 'api',
  notFoundPath: '/404',
  locales: ['en'],
  defaultLocale: 'en',
  localePrefix: 'non-default',
}

const discovered = await discoverFrontend(['src/blocks', 'src/templates'], { componentSuffixes: ['.ts'] })
const manifest = buildFrontendManifest({
  frontendId: options.frontendId,
  deploymentId: nonEmpty(process.env['VITRANT_DEPLOYMENT_ID']) ?? `local-${Date.now()}`,
  discovered,
  examples: { base: '/_vitrant/examples/', files: await discoverExampleFiles('public/_vitrant/examples') },
  frontend: withRequestRules(frontendDeclarationOf(options, process.env), { resolves: true, assignsArms: true }),
})
const report = lintManifest(manifest)
console.log(formatLintReport(report))
if (lintBlocks(report)) {
  throw new Error('The manifest has lint errors. Fix the schemas named above.')
}

const outputs = new Map<string, string>([
  ['generated/manifest.json', `${JSON.stringify(manifest, null, 2)}\n`],
  ['generated/image-widths.json', `${JSON.stringify(imageWidthTable(manifest))}\n`],
  ['generated/blocks.ts', generateManifestTypes(manifest)],
  ...jsonSchemaTemplates(() => manifest).map((file) => [join('generated', file.filename), file.getContents()] as const),
])
for (const [file, content] of outputs) {
  await mkdir(dirname(file), { recursive: true })
  await writeFile(file, content)
}

if (process.env['VITRANT_PUSH_MANIFEST'] === 'true') {
  const token = nonEmpty(process.env['VITRANT_MANIFEST_TOKEN'])
  if (token === undefined) {
    throw new Error('Pushing the manifest needs the manifest token (VITRANT_MANIFEST_TOKEN).')
  }
  await pushManifest(nonEmpty(process.env['VITRANT_API_URL']) ?? DEFAULT_API_URL, token, manifest, {
    activate: true,
    ...(options.environment === undefined ? {} : { environment: options.environment }),
  })
  console.log(`Manifest ${manifest.deploymentId} is active.`)
}
```

Change `frontendId` and the languages to the values of your site. `notFoundPath` is a required field of the options, and the manifest does not hold it: your server takes the path from `describeSite()`. `en` in this script is an example, not a default. Name every language of your site, or read them from the API with `withSiteLanguages()` of `@vitrant/core` and its mode `must`, as [delivery/languages-countries.md](./delivery/languages-countries.md#the-languages-of-a-build) tells.

`componentSuffixes: ['.ts']` also names the files that hold your components. Do not put a helper file with the name of a block next to its schema unless it is the component.

Give your image helper the widths with `createImageWidthPolicy(table, warn)`. The API refuses other widths with 400. See [delivery/rendering.md](./delivery/rendering.md#rendering-helpers).

### Development

Use `developmentDeploymentId(root, environment)` for the development manifest. Use `developmentSync(apiUrl, variable, option)` for the sync switch. It answers `enabled`, the `delay` in milliseconds to wait after a save, and the `notice` to print once when sync is off for a remote API.

A development server pushes after each schema change with `syncManifestInDevelopment({ apiUrl, token, manifest, environment?, log })`. `log` has `info`, `warn`, `error`, and `success`. It returns `activated`, `unchanged`, `refused`, `skipped`, or `unreachable`, and it never throws for a refusal. `affectsManifest(path, blocksDir, templatesDir, componentSuffixes)` tells a file watcher whether a change matters.

- Always sync only when `isLoopbackUrl(apiUrl)` is `true`, because a sync to a shared server activates unfinished schemas. A developer can ask for it explicitly.

### What fails a build

| Message | Cause | Fix |
| --- | --- | --- |
| `Block "<type>" has the schema <file> but no component <files>.` | No component | Add it |
| `Block "<type>" has the schema <file> and more than one component: <files>. Keep one of them.` | Two components | Remove one |
| `Schema files could not be loaded:` | A module throws or has no default export | Export the schema as default |
| `Schema files are not valid:` | A schema breaks a rule | Follow the lines below the message |
| `The manifest is not valid:` | A cross reference is wrong | Follow the lines |
| A lint error | See the report | Fix the schema |
| `The API refused the manifest with status <status>. <blockers>` | Token wrong (401), or the promotion gate (409) | Check the token, or make the schema change additive |
| `Pushing the manifest needs the manifest token (VITRANT_MANIFEST_TOKEN).` | No token | Set it |

The published packages measure no block budget. The `budget` key of a block is a declaration that the lint reads.

To verify: run the script. It prints the lint report and `Manifest <id> is active.` Then open the admin editor and add one of your blocks.

## Markup rules and how to check them

Read this when you write your layout, and before each release.

The integration adds no element, no class, no inline style, and no sentence to the page of a visitor. Your project writes each of them.

| Rule | Reason |
| --- | --- |
| No class that starts with `vitrant-` on a visitor page | The prefix is for the editor |
| No attribute that starts with `data-vitrant-` outside the render mode `edit` | It shows the structure of your content, and the edit mode marks belong to the editor |
| No inline style that sets more than custom properties and `display: none` | Your stylesheet owns the look |
| No words of the integration on a page | The site has its own language |
| A preview outside a frame has your notice with a link to `/_vitrant/leave-preview` | A reader takes the draft for the live site |
| A page of the site preview links only below the prefix | A link outside it shows the live site without a notice |

### The check functions

All are in `@vitrant/devkit/conformance`. Each returns a list of sentences. An empty list passes.

| Function | Checks |
| --- | --- |
| `adapterMarkupProblems(html, { styleAllowedOn? })` | The body of a visitor page. `styleAllowedOn` lists classes whose inline style a library writes. |
| `previewNoticeProblems(html, pageUrl)` | The leave link of a preview render |
| `sitePreviewProblems(html, pageUrl)` | Links and forms of a site preview page, and its leave link |
| `pageLanguageProblems(html, { locale, canonical, hreflang?, alternates? })` | `lang`, the canonical link, and the alternate links. `alternates` is `{ hreflang: string; href: string }[]` |

Two more functions test your own resolution code with fixed cases: `siteResolutionProblems(resolve)` for several sites, and `visitorRuleProblems(hook, tools)` for rules about the visitor. Read their input types in the package.

```ts
import { adapterMarkupProblems, pageLanguageProblems, previewNoticeProblems } from '@vitrant/devkit/conformance'

const base = (process.env['FRONTEND_URL'] ?? 'http://127.0.0.1:3000').replace(/\/+$/, '')
const paths = (process.env['CHECK_PATHS'] ?? '/').split(',')
const locale = process.env['CHECK_LOCALE'] ?? ''
if (locale === '') {
  throw new Error('Set CHECK_LOCALE to the language of the paths in CHECK_PATHS.')
}
const previewLink = process.env['PREVIEW_LINK']
const problems: string[] = []

for (const path of paths) {
  const url = `${base}${path}`
  const page = await fetch(url)
  const body = await page.text()
  const canonical = /<link rel="canonical" href="([^"]+)"/.exec(body)?.[1] ?? url
  problems.push(
    ...adapterMarkupProblems(body).map((problem) => `${path}: ${problem}`),
    ...pageLanguageProblems(body, { locale, canonical }).map((problem) => `${path}: ${problem}`),
  )
}

if (previewLink !== undefined) {
  const entered = await fetch(previewLink, { redirect: 'manual' })
  const cookie = entered.headers.getSetCookie().map((line) => line.split(';')[0]).join('; ')
  const url = new URL(entered.headers.get('location') ?? '/', previewLink).href
  const body = await (await fetch(url, { headers: { cookie } })).text()
  problems.push(...adapterMarkupProblems(body), ...previewNoticeProblems(body, url))
}

for (const problem of problems) {
  console.error(problem)
}
process.exitCode = problems.length === 0 ? 0 : 1
```

```bash
FRONTEND_URL=http://localhost:3000 CHECK_PATHS=/,/about CHECK_LOCALE=en node scripts/check-pages.ts
FRONTEND_URL=http://localhost:3000 CHECK_PATHS=/de,/de/about CHECK_LOCALE=de node scripts/check-pages.ts
FRONTEND_URL=http://localhost:3000 CHECK_PATHS=/ CHECK_LOCALE=en PREVIEW_LINK='<link from the admin>' node scripts/check-pages.ts
```

English (`en`) as the default and German (`de`) are examples. Use the languages of your site, one run for each.

| Name | Required | Default | Effect | Example |
| --- | --- | --- | --- | --- |
| `FRONTEND_URL` | No | `http://127.0.0.1:3000` | The server to check | `https://www.example.com` |
| `CHECK_PATHS` | No | `/` | Paths with commas | `/,/about,/de` |
| `CHECK_LOCALE` | Yes | none | The language of those paths | `de`, as an example |
| `PREVIEW_LINK` | No | none | A link from **Share a preview link**. Keep it out of files and logs. | |

Exit code 0 and no output means that the pages pass. Run it for each language, with `CHECK_LOCALE`. Then run the list of [editing.md](./editing.md#verify-your-frontend).

## Messages of the routes

Read this when a route answers an error.

| Message | Status | Cause | Fix |
| --- | --- | --- | --- |
| `The content source cannot be reached. Try again in a few seconds.` | 503 | The API or the snapshot store does not answer | Start it, check `VITRANT_API_URL` |
| `This site is not available.` | 503 | Vitrant does not know the site | Check `VITRANT_SITE_ID` and the log |
| `Site "<id>" does not exist in Vitrant at <url>. Create the site in the admin, or check "siteId" and VITRANT_API_URL.` | Log | The same | The same |
| `The preview link carries no token.` | 400 | `/_vitrant/preview` without `token` | Open the preview from the admin |
| `The preview link expired. Open the preview again from the admin.` | 404 | No usable draft for the entry | Open it again |
| `The locale "<language>" is not served.` | 404 | Wrong `locale` | Use a language of the site |
| `Send the address of a page of this site.` | 400 | `/_vitrant/resolve` without a path | Send `address` |
| `The submission is too large.` | 413 | A form body above 64 KiB | Send less |
| `Send the submission as JSON.` | 400 | A form body that is no JSON | Use `submitVitrantForm()` |
| `This site has no webhook secret, so it accepts no revalidation. ...` | 503 | No secret | Set `VITRANT_WEBHOOK_SECRET` |
| `The call carries no timestamp or signature.` | 401 | Not a call of Vitrant | None |
| `The timestamp is too old or too new.` | 401 | Clocks differ by more than 5 minutes | Set the clock |
| `The signature does not match.` | 401 | Wrong secret, or a changed body | Copy the secret again |
| `The body is not JSON.` | 400 | A bad body | Send the raw body to the check |
| `The body is too large.` | 413 | A revalidation body above 256 KiB | None |
| `The call names no site this deployment serves.` | 404 | Several sites, and the site is unknown | Check the address of the site |
| `No site answers at this address.` | 404 | Several sites, and the host is unknown | Set the address of the site |
| `There is no such asset.` | 404 | A path that is no original file | None |
| `The asset cannot be read.`, `The file cannot be read.` | 502 | The asset origin failed | Check `VITRANT_ASSET_BASE_URL` and the API |
| `There is nothing at this address.` | 404 | An unknown path below `/_vitrant/` | None |
| `This address does not take this method.` | 405 | Wrong method | None |
