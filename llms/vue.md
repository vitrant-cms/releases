# Vitrant frontend with Vue and Vite

Use this file to build a Vitrant frontend with Vue 3, Vite, and vue-router, without Nuxt, on the package `@vitrant/vue`. The result is a server-rendered site with the visual editor, previews, search, forms, and the publish webhook. Read [core/overview.md](core/overview.md) first. If your project uses Nuxt, stop here and read [nuxt/setup.md](nuxt/setup.md).

## Contents

- [What you build](#what-you-build)
- [What you build yourself](#what-you-build-yourself)
- [Requirements](#requirements)
- [Set up the project](#set-up-the-project)
- [Environment variables](#environment-variables)
- [The page and the edit frame](#the-page-and-the-edit-frame)
- [Write a block](#write-a-block)
- [Render content](#render-content)
- [Templates, menus, settings, and collections](#templates-menus-settings-and-collections)
- [Languages and countries](#languages-and-countries)
- [Previews](#previews)
- [Search, files, redirects, and the head](#search-files-redirects-and-the-head)
- [Record sources](#record-sources)
- [Form destinations](#form-destinations)
- [Delivery modes and caching](#delivery-modes-and-caching)
- [Rules about the visitor](#rules-about-the-visitor)
- [Several sites](#several-sites)
- [Build, manifest, and CI checks](#build-manifest-and-ci-checks)
- [Deploy](#deploy)
- [Verify your frontend](#verify-your-frontend)
- [Troubleshooting](#troubleshooting)
- [API reference](#api-reference)

## What you build

Read this when you start. It names the setup and the order of the work.

You build four things.

1. Block schemas, block components, and templates. These are the content model of the site.
2. A Vue app that renders one page from one data object, and an edit view for the admin.
3. A Node server that decides the answer for each address, reads content, renders the app, and serves the `/_vitrant/` routes.
4. A manifest script that describes your schemas to Vitrant.

The data object is the **boot data** (`Boot`). The server builds it, renders the app from it, and writes it into the document. The browser reads it and takes over the same page. The browser never reads content from the Vitrant API.

vue-router only selects the view: the edit view for `/_vitrant/edit`, the page view for all other addresses. Content links are plain `<a>` elements, so each navigation loads a new document. Never use `<RouterLink>` for a content link: the server decides the status, the redirects, the files, the cache headers, and the preview cookie of each address. Add no catch-all route of your own to the router, and no route with one parameter such as `/:slug`: the page view answers every address, and a second route that matches every address, or every address with one part, takes the page away. A route under a fixed prefix, such as `/blog/:slug`, takes only the addresses under that prefix from the page view. Use a prefix that the CMS has no pages under.

### Pick the setup

Use the server setup of this file. A single-page app (SPA) without a server cannot do large parts of the work.

| Duty | Vite with a Node server | SPA without a server |
| --- | --- | --- |
| Content in the first HTML | Yes | No. The HTML is empty until the script runs |
| Status 404 and 301, stored redirects | Yes | No. The host answers 200 with `index.html` for every address |
| File routes | Yes | No. A file address answers with `index.html` |
| Read content in the browser | Not needed | Only through a reverse proxy on the same origin. The read API sends no CORS headers, so a browser on another origin cannot read it |
| Editor canvas | Yes | Yes, when the host serves the app at `/_vitrant/edit` and sends `Content-Security-Policy: frame-ancestors <admin origin>` |
| **Preview** tab and preview links | Yes | No. The preview cookie is `httpOnly`, so only a server can read it. The tab shows the published page |
| Site preview of a launch | Yes | No, for the same reason |
| Rules about the visitor | Yes | No. The browser would receive every variant of a page |
| Search and forms | Yes | Only through a reverse proxy for the API routes |
| Sitemap and `robots.txt` | Yes | Only as files that you generate |
| Publish webhook | Yes | Nothing to receive it |
| Manifest token and webhook secret | Stay on the server | The webhook secret has no place. Never put a secret into the SPA |

The SPA column follows from how Vitrant works. No SPA build was run for this file. This file does not give SPA code.

### Build in this order

Do the steps in this order. Each section ends with a check.

1. [Set up the project](#set-up-the-project) and connect the site.
2. Add [one block](#write-a-block) and the page template. While you build, keep only block types that exist in `root.allow` of a template.
3. Add the [page and the edit frame](#the-page-and-the-edit-frame).
4. Push the manifest, create a page in the admin, and edit it on the canvas.
5. Add more blocks, [templates, menus, and settings](#templates-menus-settings-and-collections).
6. Add [search, files, and the head](#search-files-redirects-and-the-head).
7. Connect the [publish webhook](#delivery-modes-and-caching).
8. Run [Verify your frontend](#verify-your-frontend).

### Rules that always apply

- Always keep `VITRANT_MANIFEST_TOKEN`, `VITRANT_WEBHOOK_SECRET`, and `VITRANT_ASSIGNMENT_SECRET` on the server. The browser receives only the boot data and the manifest.
- Never put a secret into the boot data, into a schema, or into a variable that starts with `VITE_`. All three reach the browser.
- Never use `v-html` for a value of Vitrant. Use `{{ }}`, `VitrantRichText`, and `VitrantTable`, which escape text.
- Always spread `annotate()` on the root element of a block. Without it the editor cannot select the block.
- Never add markup that exists only in edit mode. The editor must show the page that visitors see.
- Always keep the site header a `<header>` element outside the blocks, and the page content inside one `<main>`.

## What you build yourself

Read this when you know the Nuxt module, or when you estimate the work. The table lists what the module does and where this project does it.

| Duty of the Nuxt module | Your file |
| --- | --- |
| Find schemas and pair components | `src/vitrant/registry.ts`, `scripts/manifest.ts` |
| Build and push the manifest | `scripts/manifest.ts` |
| Read options, languages, and variables | `vitrant.config.ts`, `server/settings.ts` |
| Decide status, redirects, and headers | `server/server.ts` |
| Resolve addresses, drafts, and visitor rules | `server/content.ts` |
| `/_vitrant/` routes, sitemap, `robots.txt` | `server/routes.ts` |
| Cookies, file streaming | `server/http.ts` |
| Server rendering and hydration | `server/server.ts`, `src/entry-server.ts`, `src/entry-client.ts`, `src/app.ts` |
| The edit page | `src/views/EditView.vue` |
| The page and the head | `src/views/PageView.vue`, `src/views/EntryPage.vue` |
| `useVitrantMenus`, `useVitrantSettings`, `useVitrantPreviewState`, `useFormSubmit`, `useVitrantSite` | `src/vitrant/composables.ts` |
| `useVitrantSearch` | `src/views/SearchPage.vue` |
| The preview notice and the language switch | `src/components/` |
| Provide the block registry and image widths | `src/App.vue` |

`@vitrant/vue` still gives you the rendering: `VitrantSnapshotView`, `VitrantSlot`, `VitrantRichText`, `VitrantTable`, `VitrantEditView`, `VitrantPageHost`, and the composables of a block. The auto-imports of Nuxt do not exist here. Import every name.

This project does not have these parts of the module:

| Missing | Effect | Reason |
| --- | --- | --- |
| A render cache | Every request renders | A CDN in front of the server can cache by the headers |
| Static output (`prerendered`) | The manifest declares it as served by `server-rendered` | There is no generator in this setup |
| `on-demand` rendering | The same | The same |
| Several sites in one deployment | One deployment serves one site | See [Several sites](#several-sites) |
| `/_vitrant/harness` | The block example images of the admin cannot be captured from this frontend | Optional route |
| Site Design | Library themes do not apply | Site Design works only with the theme library, never with a frontend of your own |

For the duties that no framework owns, read [core/integration.md](core/integration.md#what-an-integration-adds-to-a-binding).

## Requirements

Read this when you install the tools.

| Item | Version | Note |
| --- | --- | --- |
| Node.js | 24.24.0 or later | Older releases have security defects. Node runs the `.ts` files of the server directly |
| npm | 11.21.3 or later | Node.js 24.24.0 comes with npm 11.21.3. Any package manager works. The commands in this file use npm |
| `vue` | 3.5 | |
| `vue-router` | 5 | |
| `vite` | 8 | With `@vitejs/plugin-vue` 6 |
| `@unhead/vue` | 3 | The head of the page |
| `sirv` | 3 | Serves the built client files |
| `typescript` | `~6.0.3` | With `vue-tsc` 3 |
| `@vitrant/vue` | 0.41 | This file describes this version |
| `@vitrant/devkit` | 0.41 | The manifest script, and checks of served pages |
| Vitrant API and admin | 0.41 | The install that these packages come with |

Get these facts from the operator of Vitrant before you start. Do not guess them.

| Fact | Where it comes from |
| --- | --- |
| API address | A standalone install on your machine answers at `http://127.0.0.1:4400` |
| Admin address | The API address with `/admin/` |
| An admin account | The operator, or the first visit of a new install |
| Manifest token | Set `VITRANT_MANIFEST_TOKEN` on the container and the frontend. See the Docker setup in the core overview. |

Verify: `node -v` prints `v24.24.0` or later.

## Set up the project

Read this when you create the project.

### Install

1. Create an empty folder and go into it.
2. Write `package.json`. A gap, a comment that starts with `...`, stands for lines that you do not copy from this guide. The first one stands for the `name` of your project. The second one stands for the `dependencies` and `devDependencies` that step 3 adds.

```json file=package.json
{
// ... the name of your project
  "private": true,
  "type": "module",
  "scripts": {
    "manifest": "node --env-file-if-exists=.env scripts/manifest.ts",
    "manifest:push": "node --env-file-if-exists=.env scripts/manifest.ts --push",
    "dev": "node --env-file-if-exists=.env server/server.ts --dev",
    "build": "vite build --outDir dist/client && vite build --ssr src/entry-server.ts --outDir dist/server",
    "start": "node --env-file-if-exists=.env server/server.ts",
    "typecheck": "vue-tsc --noEmit"
  },
// ... the dependencies and devDependencies of the project
  "engines": {
    "node": ">=24.24.0"
  }
}
```

3. Install the packages. Nuxt is an optional peer dependency of `@vitrant/vue`, so npm does not install it.

```bash
npm install @vitrant/vue @vitrant/devkit
npm install vue@^3.5 vue-router@^5 @unhead/vue@^3 sirv@^3
npm install -D vite@^8 @vitejs/plugin-vue@^6 typescript@~6.0.3 vue-tsc@^3 @types/node@^24
```

### The configuration files

`vitrant.config.ts` holds the options of the frontend. `siteId` must be the id of the site in the admin. `frontendId` must be the **Frontend id** of that site.

```ts file=vitrant.config.ts
import type { FrontendOptions } from '@vitrant/vue'

const siteId = process.env['VITRANT_SITE_ID']?.trim()
if (siteId === undefined || siteId === '') {
  throw new Error('Set VITRANT_SITE_ID to the id of the site in the admin.')
}

const config: FrontendOptions = {
  siteId,
  frontendId: 'web',
  source: 'api',
// ... the languages and the language prefix of the site
  notFoundPath: '/404',
  delivery: { defaultMode: 'server-rendered', revalidateSeconds: 60 },
  search: { mode: 'published', resultsPath: '/search' },
}

export default config
```

The gap comment stands for the language options of your project. Do not copy it. Add `search` only for a site with search. `mode` and `resultsPath` must equal **Mode** and **Results path** under **Site search** in the site settings, so read them there first. `/search` is an example.

| Option | Type | Default | Effect |
| --- | --- | --- | --- |
| `siteId` | `string` | required | The site this deployment serves |
| `frontendId` | `string` | required | The name of this frontend |
| `source` | `'api' \| 'snapshot'` | required | Declared to Vitrant. The server reads its content as `VITRANT_SOURCE` says |
| `notFoundPath` | `string` | required | The server takes the path from **Path of the not-found page** of the site, at start. Only a snapshot source reads this value, so keep the two equal there |
| `delivery` | `{ defaultMode, revalidateSeconds? }` | see [core/delivery/modes-and-caching.md](core/delivery/modes-and-caching.md#delivery-modes) | See [Delivery modes and caching](#delivery-modes-and-caching) |
| `search` | `{ mode, resultsPath? }` | search off | `mode: 'published'` searches published pages. `resultsPath` is the content path of your results page |

For all other options, such as `locales`, `defaultLocale`, `localePrefix`, `countries`, and `timeZone`, see [core/delivery/production.md](core/delivery/production.md#options-of-every-integration). Without `locales`, the languages come from the site record. This server does not read the options `apiUrl`, `snapshotDirectory`, `deploymentId`, and `trustProxy`. Set these with their variables.

`vite.config.ts` puts the built files below `/_vitrant/app/`, where no content path can be. `ssr.noExternal` makes Vite bundle the `@vitrant` packages into the server build.

```ts file=vite.config.ts
import vue from '@vitejs/plugin-vue'
import { defineConfig } from 'vite'

export default defineConfig({
  plugins: [vue()],
  build: { assetsDir: '_vitrant/app' },
  ssr: { noExternal: [/^@vitrant\//] },
})
```

```json file=tsconfig.json
{
  "compilerOptions": {
    "target": "es2023",
    "module": "esnext",
    "moduleResolution": "bundler",
    "strict": true,
    "noEmit": true,
    "allowImportingTsExtensions": true,
    "verbatimModuleSyntax": true,
    "erasableSyntaxOnly": true,
    "resolveJsonModule": true,
    "skipLibCheck": true,
    "types": ["node", "vite/client"]
  },
  "include": ["vitrant.config.ts", "server", "scripts", "src", "vite.config.ts"]
}
```

`index.html` is the document. The server fills `<html>`, `</head>`, `<!--app-html-->`, and `<!--app-boot-->`. Keep these four marks. `<html>` can carry attributes of your own. A `lang` there is replaced by the language of the page, through `withDocumentLanguage(html, language)` of `@vitrant/vue`. Do not add a `<title>` or a robots tag here, because the head of each page writes them.

```html file=index.html
<!doctype html>
<html>
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
  </head>
  <body>
    <div id="app"><!--app-html--></div>
    <!--app-boot-->
    <script type="module" src="/src/entry-client.ts"></script>
  </body>
</html>
```

```text file=.gitignore
node_modules
dist
.env
src/generated
```

### The folders

| Path | Content |
| --- | --- |
| `src/blocks/` | One `Name.schema.ts` and one `Name.vue` for each block |
| `src/templates/` | One `name.schema.ts` for each template |
| `src/vitrant/` | Registry, composables, boot type |
| `src/views/`, `src/components/` | Views and site parts |
| `src/generated/` | `manifest.json`, written by the manifest script. Do not edit it and do not commit it |
| `server/` | The Node server |
| `scripts/` | The manifest script and the page checks |
| `public/` | Optional. Vite copies it into the build. A file in it wins over a content path of the same name, so keep it small |

A schema module must be plain data. It may import from `@vitrant/vue` and from relative files with their extension. It must not import Vue, an alias, or a style.

### Connect the site

First add every file that this file shows with a path. The server and the templates import files of other sections. Then do these steps.

1. In the admin, create the site with **New site**. Use the value of `siteId` as the id. Choose the languages. Set **Frontend id** to the value of `frontendId`. A site without a **Frontend id** of its own uses its site id. For a site that exists, read its **Frontend id** first, under **Frontend and delivery**: set `frontendId` to this value, or change the site with **Change frontend**.
2. In the settings of the site, open **Sites**, the site, then **Preview**. Set **Frontend URL** to the address of your frontend, such as `http://127.0.0.1:3000`.
3. Set **Public address** under **Site address**, on the **Overview** of the site, to the address that visitors use, before you build. Without it the pages have no alternate language links, and the sitemap is empty. On a development machine this can be the local address.
4. Copy `.env.example` to `.env` and set the values. See [Environment variables](#environment-variables).
5. Push the manifest and start the development server.

```bash
npm run manifest:push
npm run dev
```

The first command ends with `Manifest <id> is active in <API address>.` The second prints `[web] http://127.0.0.1:3000 (development)`.

When your frontend declares delivery or site search values, apply them after the first push: in the site settings, **Frontend and delivery**, **Use the frontend's values**, **Save delivery**, and in **Site search**, **Use the website's values**, **Save search settings**.

6. In the admin, create a page from your page template and publish it. Create one more page at `/404` in each language and publish it.
7. Open `http://127.0.0.1:3000/`. You see the published page. Open the page in the editor. The canvas shows it inside your layout.

For local work, open the admin and the frontend on the same host name, `127.0.0.1` for both. The preview cookie needs that over plain HTTP.

Verify: the **Overview** of the site lists no open setup item about the frontend.

## Environment variables

Read this when you configure a machine, a build, or a server.

```dotenv file=.env.example
VITRANT_API_URL=http://127.0.0.1:4400
VITRANT_SITE_ID=demo
VITRANT_MANIFEST_TOKEN=
VITRANT_WEBHOOK_SECRET=
VITRANT_ADMIN_ORIGINS=http://127.0.0.1:4400
VITRANT_ASSIGNMENT_SECRET=
# VITRANT_COUNTRY_HEADER=x-country
# VITRANT_TRUST_PROXY=true
PORT=3000
```

All variables are read when a command starts. Only the manifest script and the server read them. A blank variable counts as not set. The options `assetBaseUrl`, `siteUrl`, `adminOrigins`, `webhookSecret`, and `country` of `vitrant.config.ts` win over their variables.

| Name | Required | Default | Effect | Example | Reaches the browser |
| --- | --- | --- | --- | --- | --- |
| `VITRANT_API_URL` | In production | `http://127.0.0.1:4400` | The API address that the server and the script call | `https://vitrant.example.com` | Inside the default asset base only |
| `VITRANT_SITE_ID` | Yes | none | The site. `demo` in `.env.example` is an example: use **Site id** of your site | `my-site` | Yes |
| `VITRANT_MANIFEST_TOKEN` | To push | none | Authorizes the manifest push | A long random text | Never |
| `VITRANT_DEPLOYMENT_ID` | No | `web-<hash of the manifest>` | The id of this build in the manifest | `build-412` | Yes |
| `VITRANT_ADMIN_ORIGINS` | In production | Local admin ports and the API origin | The origins that may frame the edit page, with commas | `https://vitrant.example.com` | Yes |
| `VITRANT_WEBHOOK_SECRET` | For revalidation | none | Checks the webhook. Without it the route answers 503 | The secret that the admin shows when you add the webhook | Never |
| `VITRANT_EXTENSION_SECRET` | For record sources or form destinations | none | Checks the calls of Vitrant to `/_vitrant/extension`. Without it every call gets 404, and the log names the variable once | The secret that the admin shows when you connect the address | Never |
| `VITRANT_DEVELOPMENT_KEY` | For `vitrant-extension dev` | none | The development key, which starts with `vxd_`. Set it in your shell, never in the server | `vxd_...` | Never |
| `VITRANT_ASSET_BASE_URL` | When the browser cannot reach the API address | `<API address>/assets` for images, `/_vitrant/assets` for file routes | The base of images and files. A value changes both | `https://vitrant.example.com/assets` | Yes |
| `VITRANT_SITE_URL` | No | The **Site address** of the site | Wins over the admin in canonical links. Set it for a staging host only | `https://staging.example.com` | Yes |
| `VITRANT_SOURCE` | No | `api` | `api` or `snapshot` | `snapshot` | No |
| `VITRANT_SNAPSHOT_DIR` | With `snapshot` | `data/snapshots` | The snapshot directory | `/srv/vitrant/snapshots` | No |
| `VITRANT_COUNTRY` | For a country domain | none | The country that this deployment serves | `at` | Yes |
| `VITRANT_TRUST_PROXY` | Behind your own proxy | `false` | Reads the forwarded host, protocol, and visitor address | `true` | No |
| `VITRANT_TRUST_SIGNAL_HEADERS` | No | `false` | Reads the country and segment headers without trusting the other forwarded headers | `true` | No |
| `VITRANT_COUNTRY_HEADER` | For the country signal | none | The header in which your proxy sends the country of the visitor | `x-country` | No |
| `VITRANT_SEGMENTS_HEADER` | For the segment signal | none | The header in which your proxy sends the segments | `x-segments` | No |
| `VITRANT_ASSIGNMENT_SECRET` | For experiments | none | Signs the experiment cookie. At least 16 characters | A long random text | Never |
| `VITRANT_ASSIGNMENT_SECRET_PREVIOUS` | While you change the secret | none | The old secret | | Never |
| `PORT` | No | `3000` | The port of the server | `8080` | No |

- Always set `VITRANT_TRUST_PROXY=true` behind a proxy that ends TLS and sets `x-forwarded-proto`. Without it the preview cookie is not `Secure`, and a browser drops it when the admin and the site are on different sites.
- Never set it when visitors reach the server directly. They could then forge the headers.

Verify: `npm run manifest` prints `The languages of site "<id>" come from the site: ...` and `Manifest <id>: <n> blocks, <n> templates.`

## The page and the edit frame

Read this when you write the app and the server.

### How a request becomes a page

1. `server/server.ts` answers a built client file, or goes on.
2. `server/routes.ts` answers the `/_vitrant/` routes, the sitemap, and `robots.txt`.
3. `requestDecisionOf` decides redirects, files, status, and headers.
4. `server/content.ts` reads the published page, or the draft.
5. The server builds the boot data, renders the app, and writes the document.
6. The browser creates the same app from the boot data and hydrates it.

For the edit page, step 4 does not run and the server renders an empty app. The browser draws the edit view, which gets its content from the admin.

### The routes

| Route | Answers | Cache | Called by |
| --- | --- | --- | --- |
| `GET /<address>` | 200 page, 301 or stored redirect, 404 page | By delivery mode. A 404 revalidates | Visitor |
| `GET /<address>` in a frame with the cookie `vitrant_preview` | The draft | `no-store` | **Preview** tab of the editor |
| `GET /<file address>` | 302 to `/_vitrant/assets/...`, or the file | By delivery mode | Visitor |
| `GET /<search results path>` | The search page, when no content has this path | `no-store` | Visitor |
| `GET /_vitrant/edit` | The edit page | `no-store`, `frame-ancestors` | Editor canvas |
| `GET /_vitrant/preview?token=&to=` | 303 and the cookie, or 400 | `no-store` | Preview link |
| `GET /_vitrant/preview/<entry id>` | The draft of one entry, or 403, 404, 410 | `no-store`, `noindex, nofollow` | Person with a preview link |
| `GET /_vitrant/leave-preview?to=` | 303, and removes the cookie | `no-store` | Preview notice |
| `GET /_vitrant/site-preview/<address>` | The page of a launch | `no-store` | Person who previews a launch |
| `POST /_vitrant/revalidate` | `{ ok, event, paths, locales }`, or 400, 401, 405, 413, 503 | `no-store` | Webhook of Vitrant |
| `GET /_vitrant/extension`, `POST /_vitrant/extension/record-source/search`, `POST /_vitrant/extension/record-source/get`, `POST /_vitrant/extension/form-destination/submit` | The description of the record sources and form destinations, or their answers. 401 for every refused call. Only with record sources or form destinations | `no-store` | The Vitrant API |
| `GET /_vitrant/search?q=&locale=&limit=` | The search answer | `no-store` | Search page |
| `POST /_vitrant/forms` | The answer of the API, or 400, 405, 413 | `no-store` | Form block |
| `GET /_vitrant/assets/<asset id>/file` | The original file, 206, 416, 404, or 502 | As the API sends it | Visitor |
| `GET /_vitrant/app/*` | Built client files | As `sirv` sends it | Browser |
| `GET /sitemap.xml` | The sitemap | `public, max-age=300` | Search engine |
| `GET /robots.txt` | Rules and the sitemap address | none | Search engine |

The paths below `/_vitrant/` are fixed. Do not rename them. This server needs no routes for menus, settings, or address resolution, because the boot data holds them.

### The app

`createVitrantApp` creates the app on both sides. The edit view mounts as a new app. Every other view hydrates the server HTML.

```ts file=src/app.ts
import { createApp, createSSRApp } from 'vue'
import type { RouterHistory } from 'vue-router'
import App from './App.vue'
import { createVitrantRouter } from './router.ts'
import { BOOT_KEY } from './vitrant/composables.ts'
import type { Boot } from './vitrant/types.ts'

export function createVitrantApp(boot: Boot, history: RouterHistory) {
  const app = boot.view === 'edit' ? createApp(App) : createSSRApp(App)
  const router = createVitrantRouter(history)
  app.use(router)
  app.provide(BOOT_KEY, boot)
  return { app, router }
}
```

```ts file=src/entry-client.ts
import { createHead } from '@unhead/vue/client'
import { createWebHistory } from 'vue-router'
import { createVitrantApp } from './app.ts'
import type { Boot } from './vitrant/types.ts'
import './styles.css'

const boot = JSON.parse(document.getElementById('vitrant-boot')?.textContent ?? 'null') as Boot
const { app, router } = createVitrantApp(boot, createWebHistory())
app.use(createHead())
await router.isReady()
app.mount('#app')
```

```ts file=src/entry-server.ts
import { createHead, renderSSRHead } from '@unhead/vue/server'
import { renderToString } from 'vue/server-renderer'
import { createMemoryHistory } from 'vue-router'
import { createVitrantApp } from './app.ts'
import type { Boot } from './vitrant/types.ts'

export async function render(boot: Boot): Promise<{ html: string; headTags: string; htmlAttrs: string }> {
  const head = createHead({ disableDefaults: true })
  let html = ''
  if (boot.view !== 'edit') {
    const { app, router } = createVitrantApp(boot, createMemoryHistory())
    app.use(head)
    await router.push(boot.url)
    await router.isReady()
    html = await renderToString(app)
  }
  const { headTags, htmlAttrs } = await renderSSRHead(head)
  return { html, headTags, htmlAttrs }
}
```

```ts file=src/router.ts
import { createRouter, type RouterHistory } from 'vue-router'
import PageView from './views/PageView.vue'

export function createVitrantRouter(history: RouterHistory) {
  return createRouter({
    history,
    routes: [
      { path: '/_vitrant/edit', component: () => import('./views/EditView.vue') },
      { path: '/:path(.*)*', component: PageView },
    ],
  })
}
```

`App.vue` provides the block registry and the image widths to every view. `createImageWidthPolicy` stops an image from asking for a width that the API refuses.

```vue file=src/App.vue
<script setup lang="ts">
import {
  createImageWidthPolicy,
  imageWidthTable,
  type Manifest,
  provideBlockRegistry,
  provideImageWidths,
  provideVitrantConsent,
} from '@vitrant/vue'
import { RouterView } from 'vue-router'
import manifest from './generated/manifest.json'
import CookieBanner from './vitrant/CookieBanner.vue'
import { createLinkedConsent } from './vitrant/consent.ts'
import { registry } from './vitrant/registry.ts'

provideBlockRegistry(registry)
provideImageWidths(createImageWidthPolicy(imageWidthTable(manifest as unknown as Manifest)))
provideVitrantConsent(createLinkedConsent())
</script>

<template>
  <RouterView />
  <CookieBanner
    question="May we set cookies for videos, maps, and page tests?"
    yes="Yes"
    no="No"
  />
</template>
```

[Consent for experiments](#consent-for-experiments) gives `src/vitrant/consent.ts` and `src/vitrant/CookieBanner.vue`. The words of the banner here are examples.

```ts file=src/env.d.ts
/// <reference types="vite/client" />
```

### The boot data and the composables

```ts file=src/vitrant/types.ts
import type { EntrySnapshot, SiteSettings, VitrantPageState, VitrantPublicConfig } from '@vitrant/vue'

/**
 * Everything one document needs. The server builds it, renders from it, and writes it into the document for the browser.
 */
export interface Boot {
  readonly site: VitrantPublicConfig
  readonly view: 'page' | 'edit' | 'search' | 'error'
  readonly url: string
  readonly locale: string
  readonly path: string
  readonly page?: VitrantPageState
  readonly experiments?: Readonly<Record<string, string>>
  readonly menus: Readonly<Record<string, EntrySnapshot>>
  readonly settings: SiteSettings
  readonly message?: string
}
```

| Member | Content |
| --- | --- |
| `site` | The public settings of the site. It has no secret |
| `view` | `page`, `edit`, `search`, or `error` |
| `url` | The path and query of the request |
| `locale`, `path` | The language and the content path of the address |
| `page` | The page state. Only for `page` |
| `experiments` | The experiment parts of this visitor |
| `menus` | The menus of the language, by key |
| `settings` | The values of the settings entry of the language |
| `message` | The text of an error view |

```ts file=src/vitrant/composables.ts
import {
  previewStateOf,
  type SiteSettings,
  type SubmissionIssue,
  submitVitrantForm,
  useVitrantPage,
  type VitrantPreviewState,
  type VitrantPublicConfig,
} from '@vitrant/vue'
import { type ComputedRef, computed, type InjectionKey, inject, type Ref } from 'vue'
import type { Boot } from './types.ts'

export const BOOT_KEY: InjectionKey<Boot> = Symbol('boot')
export const FORM_ISSUES_KEY: InjectionKey<Ref<readonly SubmissionIssue[]>> = Symbol('form-issues')
export const DRAFT_SETTINGS_KEY: InjectionKey<Ref<SiteSettings | undefined>> = Symbol('draft-settings')

export function useBoot(): Boot {
  const boot = inject(BOOT_KEY)
  if (boot === undefined) {
    throw new Error('No boot data is provided. Create the app with createVitrantApp.')
  }
  return boot
}

export function useVitrantSite(): VitrantPublicConfig {
  return useBoot().site
}

export function useVitrantMenus(): Boot['menus'] {
  return useBoot().menus
}

export function useVitrantSettings(): ComputedRef<SiteSettings> {
  const boot = useBoot()
  const draft = inject(DRAFT_SETTINGS_KEY, undefined)
  return computed(() => draft?.value ?? boot.settings)
}

export function useVitrantPreviewState(): VitrantPreviewState {
  const boot = useBoot()
  return previewStateOf(useVitrantPage(), {
    baseUrl: '/',
    path: boot.url,
    insideFrame: typeof window !== 'undefined' && window.parent !== window,
  })
}

export function useFormSubmit(form: () => string) {
  const boot = useBoot()
  const startedAt = Date.now()
  return (values: Readonly<Record<string, string | boolean>>) =>
    submitVitrantForm('/_vitrant/forms', {
      site: boot.site.siteId,
      locale: boot.locale,
      path: boot.path,
      form: form(),
      values,
      startedAt,
    })
}
```

### The page view

`PageView` selects the view. `VitrantPageHost` provides the page state to `EntryPage`, where `useVitrantPage()` reads it.

```vue file=src/views/PageView.vue
<script setup lang="ts">
import { useHead } from '@unhead/vue'
import { sitePathUrl, VitrantPageHost } from '@vitrant/vue'
import SiteShell from '../components/SiteShell.vue'
import { useBoot } from '../vitrant/composables.ts'
import EntryPage from './EntryPage.vue'
import SearchPage from './SearchPage.vue'

const boot = useBoot()
const home = sitePathUrl(boot.site, boot.locale, '/')
const { mode, resultsPath } = boot.site.search
const search = mode === 'off' || resultsPath === undefined ? undefined : sitePathUrl(boot.site, boot.locale, resultsPath)
if (boot.view === 'error') {
  useHead({ title: boot.message, htmlAttrs: { lang: boot.locale }, meta: [{ name: 'robots', content: 'noindex' }] })
}
</script>

<template>
  <SearchPage v-if="boot.view === 'search'" />
  <VitrantPageHost
    v-else-if="boot.view === 'page' && boot.page"
    :state="boot.page"
    :page="EntryPage"
    :experiments="boot.experiments"
  />
  <SiteShell v-else>
    <main>
      <h1>{{ boot.message }}</h1>
      <p>
        <a :href="home">Go to the start page</a>
      </p>
      <p v-if="search">
        <a :href="search">Search the site</a>
      </p>
    </main>
  </SiteShell>
</template>
```

`EntryPage` is the page of one entry. `useHead(page.head)` writes the title, the language, the meta tags, and the canonical and alternate links.

```vue file=src/views/EntryPage.vue
<script setup lang="ts">
import { useHead } from '@unhead/vue'
import { useVitrantPage, VitrantSnapshotView } from '@vitrant/vue'
import PreviewNotice from '../components/PreviewNotice.vue'
import SiteShell from '../components/SiteShell.vue'

const page = useVitrantPage()
useHead(page.head)
</script>

<template>
  <PreviewNotice />
  <SiteShell :versions="page.languageVersions">
    <main>
      <h1 v-if="page.snapshot.template === 'article'">
        {{ page.snapshot.properties['title'] }}
      </h1>
      <VitrantSnapshotView :snapshot="page.snapshot" :render-mode="page.renderMode" :asset-base-url="page.assetBaseUrl" />
    </main>
  </SiteShell>
</template>
```

`VitrantSnapshotView` renders the blocks of a snapshot with your registry. The article template has no hero, so the view writes the `h1` from the entry title. Each page must have exactly one `h1`.

### The shell

The shell holds the header, the menu, the language switch, and the footer. The page view and the edit view both use it, so the canvas looks like the site.

**Example only.** The keys `primary` and `footer`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

```vue file=src/components/SiteShell.vue
<script setup lang="ts">
import { sitePathUrl, type VitrantLanguageVersion, VitrantSnapshotView } from '@vitrant/vue'
import { computed } from 'vue'
import { useBoot, useVitrantMenus, useVitrantSettings } from '../vitrant/composables.ts'
import LanguageSwitch from './LanguageSwitch.vue'

const props = defineProps<{ versions?: readonly VitrantLanguageVersion[]; route?: string }>()
const boot = useBoot()
const shown = computed(() => props.route ?? sitePathUrl(boot.site, boot.locale, boot.path))
const settings = useVitrantSettings()
const menu = computed(() => useVitrantMenus()['primary'])
const footerMenu = computed(() => useVitrantMenus()['footer'])
const home = sitePathUrl(boot.site, boot.locale, '/')
</script>

<template>
  <header class="site-header">
    <a class="site-name" :href="home">{{ settings['siteName'] ?? 'Home' }}</a>
    <nav v-if="menu" aria-label="Main">
      <ul>
        <VitrantSnapshotView :snapshot="menu" :route="shown" :asset-base-url="boot.site.assetBaseUrl" />
      </ul>
    </nav>
    <LanguageSwitch v-if="versions" :versions="versions" />
  </header>
  <slot />
  <footer
    v-if="footerMenu || settings['footerNote']"
    class="site-footer"
  >
    <nav v-if="footerMenu" aria-label="Footer">
      <ul>
        <VitrantSnapshotView :snapshot="footerMenu" :route="shown" :asset-base-url="boot.site.assetBaseUrl" />
      </ul>
    </nav>
    <p v-if="settings['footerNote']">{{ settings['footerNote'] }}</p>
  </footer>
</template>
```

### The edit view

The admin loads `/_vitrant/edit` in a frame and sends the draft over messages. `createEditSession` runs that exchange. `VitrantEditView` draws the draft and follows each change.

```vue file=src/views/EditView.vue
<script setup lang="ts">
import { useHead } from '@unhead/vue'
import {
  asSiteId,
  createEditSession,
  createWindowTransport,
  describeSessionState,
  EDIT_PAGE_STYLES,
  type EditSession,
  editLocaleOf,
  editPathOf,
  type Manifest,
  parentOriginHint,
  resolveSettings,
  type SessionState,
  type SiteSettings,
  sitePathUrl,
  VitrantEditView,
} from '@vitrant/vue'
import { computed, onBeforeUnmount, onMounted, provide, ref, shallowRef, useTemplateRef } from 'vue'
import { useRoute } from 'vue-router'
import SiteShell from '../components/SiteShell.vue'
import manifest from '../generated/manifest.json'
import { DRAFT_SETTINGS_KEY, useVitrantSite } from '../vitrant/composables.ts'

const config = useVitrantSite()
const route = useRoute()
const query = Object.fromEntries(Object.entries(route.query).flatMap(([name, value]) => (typeof value === 'string' ? [[name, value]] : [])))
const locale = editLocaleOf(config, query)
const path = editPathOf(config, query)
const kind = query['kind']
const framed = window.parent !== window
const site = {
  siteId: asSiteId(config.siteId),
  locale,
  route: path,
  assetBaseUrl: config.assetBaseUrl,
  manifest: manifest as unknown as Manifest,
}

const session = shallowRef<EditSession>()
const state = shallowRef<SessionState>()
const draftSettings = ref<SiteSettings>()
const shownPath = ref(path)
const root = useTemplateRef<HTMLElement>('editRoot')
const status = computed(() => describeSessionState(state.value, framed))
provide(DRAFT_SETTINGS_KEY, draftSettings)
useHead({ title: 'Editing', htmlAttrs: { lang: locale }, style: [{ innerHTML: EDIT_PAGE_STYLES }] })

onMounted(() => {
  if (!framed || root.value === null) {
    return
  }
  const transport = createWindowTransport({
    self: window,
    peer: window.parent,
    allowedOrigins: config.adminOrigins,
    peerOriginHint: parentOriginHint(window),
  })
  const opened = createEditSession({
    transport,
    frontendId: config.frontendId,
    deploymentId: config.deploymentId,
    route: path,
    root: root.value,
    window,
  })
  opened.onState((next) => {
    state.value = next
  })
  opened.subscribe((_roots, edit) => {
    shownPath.value = edit.path ?? path
    if (edit.settings !== undefined) {
      draftSettings.value = resolveSettings(edit.settings, {
        assets: edit.assets,
        links: edit.links,
        assetToken: edit.assetToken,
        assetBaseUrl: config.assetBaseUrl,
      }) as SiteSettings
    }
  })
  session.value = opened
})
onBeforeUnmount(() => session.value?.dispose())
</script>

<template>
  <div class="vitrant-edit-page">
    <p class="vitrant-edit-page__status" role="status" :hidden="status.length === 0">{{ status }}</p>
    <div ref="editRoot">
      <template v-if="session">
        <nav v-if="kind === 'menu'" aria-label="Menu">
          <ul>
            <VitrantEditView :session="session" :site="site" />
          </ul>
        </nav>
        <SiteShell
          v-else
          :route="sitePathUrl(config, locale, shownPath)"
        >
          <main>
            <VitrantEditView :session="session" :site="site" />
          </main>
        </SiteShell>
      </template>
    </div>
  </div>
</template>
```

| Part | Rule |
| --- | --- |
| `allowedOrigins` | Always pass `config.adminOrigins`. Never pass `*` |
| `EDIT_PAGE_STYLES` | Add it only in this view. It draws the hints of the editor |
| `vitrant-edit-page`, `vitrant-edit-page__status` | Keep these class names. The styles use them |
| `describeSessionState` | The text for a person who opens the page without the admin |
| `kind === 'menu'` | The admin edits a menu alone, so the view draws a list |
| `draftSettings` | The settings entry on the canvas changes the shell at once |
| `route` of `SiteShell` | The address of the page on the canvas, with its language, so the menu marks the current page. `edit.path` holds the new path after a move or a rename |
| `session.dispose()` | Call it when the view goes away |

The view reads the query parameters `route`, `locale`, `kind`, and `template`, which the admin sets. See [core/integration.md](core/integration.md#the-edit-page).

Give the `main` of this view a minimum height of at least 240 px, with a class of your own on it. For an entry without blocks, the admin draws a box 180 px high, 24 px below your `header` element, and it covers your footer if `main` is lower.

Selection, inline typing, **Add** in a slot, drag and drop, and the context menu of a block need no code beyond the annotations of your blocks. For each control of the editor and what your frontend does for it, see [core/editing.md](core/editing.md#every-vitrant-control-and-what-your-frontend-does-for-it).

### Styles

Your styles are yours. `entry-client.ts` imports `src/styles.css`, so Vite writes it into the head of the production build. In development the styles load with the script. This sheet ships no look. It holds what a function needs, and each `--your-` name stands for a value of your design. When the user gave no design, ask the user before you write styles, see [core/editing.md](core/editing.md#who-decides-the-look). Make the preview notice stand out from the page.

```text file=src/styles.css
body {
  /* your styles here */
}
main,
.site-header,
.site-footer {
  max-width: var(--your-page-width);
  margin-inline: auto;
  padding-inline: var(--your-page-padding);
}
img {
  max-width: 100%;
  height: auto;
}
.columns-items {
  display: grid;
  gap: var(--your-gap);
}
@media (min-width: 48rem) {
  .columns-items {
    grid-auto-flow: column;
    grid-auto-columns: minmax(0, 1fr);
  }
  .columns-items:has(> :nth-child(4)) {
    grid-auto-flow: row;
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}
.preview-notice {
  max-width: var(--your-page-width);
  margin-inline: auto;
  padding-inline: var(--your-page-padding);
}
.table-scroll {
  max-height: min(40rem, 80vh);
  overflow: auto;
  scroll-padding: 7rem 0.5rem 0.5rem;
}
.table-scroll th,
.table-scroll td {
  vertical-align: top;
}
.table-scroll th {
  position: sticky;
  top: 0;
  background: Canvas;
}
.honeypot {
  position: absolute;
  left: -10000px;
}
iframe {
  width: 100%;
  aspect-ratio: 16 / 9;
  border: 0;
}
```

### The server

`server/settings.ts` reads the options once at start. It reads the languages from the site, and the manifest from `src/generated/manifest.json`.

```ts file=server/settings.ts step
import { readFile } from 'node:fs/promises'
import { adminOriginsOf, type Manifest, type VitrantPublicConfig } from '@vitrant/vue'
import {
  assetBaseUrlOf,
  assignmentSecretProblem,
  type ContentSource,
  createApiContentSource,
  createLocalDiskStore,
  createSnapshotContentSource,
  DEFAULT_API_URL,
  type DeliveryConfig,
  fileRedirectBaseOf,
  nonEmpty,
  parseDeliveryConfig,
  type RequestSite,
  type SignalMapping,
  searchSettingsOf,
  signalMappingOf,
  siteUrlOf,
  variableSourceOf,
  variableSwitchOf,
  webhookSecretOf,
  webhookSecretWarning,
  withReleases,
  withSiteLanguages,
} from '@vitrant/vue/server'
import config from '../vitrant.config.ts'

export interface VitrantServer {
  readonly apiUrl: string
  readonly site: VitrantPublicConfig
  readonly requestSite: RequestSite
  readonly delivery: DeliveryConfig
  readonly source: ContentSource
  readonly trustProxy: boolean
  readonly webhookSecret: string | undefined
  readonly assignmentSecrets: readonly string[]
  readonly signalMapping: SignalMapping
  readonly trustSignals: boolean
}

export async function loadVitrant(env: NodeJS.ProcessEnv = process.env): Promise<VitrantServer> {
  const apiUrl = (nonEmpty(env['VITRANT_API_URL']) ?? DEFAULT_API_URL).replace(/\/+$/, '')
  const manifest = JSON.parse(await readFile(new URL('../src/generated/manifest.json', import.meta.url), 'utf8')) as Manifest
  const options = await withSiteLanguages(config, { mode: 'must', variablePrefix: 'VITRANT_' }, env, (note) => console.log(note.text))
  const delivery = parseDeliveryConfig(options.delivery)
  const search = searchSettingsOf(options.search)
  const siteUrl = siteUrlOf(options, env)
  const site: VitrantPublicConfig = {
    siteId: options.siteId,
    frontendId: manifest.frontendId,
    deploymentId: manifest.deploymentId,
    locales: options.locales ?? [options.defaultLocale],
    defaultLocale: options.defaultLocale,
    localePrefix: options.localePrefix,
    ...(options.localeParameter === undefined ? {} : { localeParameter: options.localeParameter }),
    ...(options.countries === undefined ? {} : { countries: options.countries }),
    ...(options.country === undefined ? {} : { country: options.country }),
    ...(options.timeZone === undefined ? {} : { timeZone: options.timeZone }),
    ...(options.url === undefined ? {} : { url: options.url }),
    ...(siteUrl === undefined ? {} : { siteUrl }),
    adminOrigins: adminOriginsOf(options, env, apiUrl),
    assetBaseUrl: assetBaseUrlOf(options, apiUrl, env),
    fileBaseUrl: fileRedirectBaseOf(options, env),
    search,
  }
  const siteRecord = {
    id: site.siteId,
    locales: site.locales,
    defaultLocale: site.defaultLocale,
    localePrefix: site.localePrefix,
    ...(site.localeParameter === undefined ? {} : { localeParameter: site.localeParameter }),
    ...(site.countries === undefined ? {} : { countries: site.countries }),
    notFoundPath: config.notFoundPath,
    delivery,
    search,
  }
  const source =
    variableSourceOf(env['VITRANT_SOURCE'], 'VITRANT_SOURCE') === 'snapshot'
      ? createSnapshotContentSource({
          store: withReleases(createLocalDiskStore({ directory: env['VITRANT_SNAPSHOT_DIR'] ?? 'data/snapshots' })),
          site: siteRecord,
        })
      : createApiContentSource({ baseUrl: apiUrl, siteId: site.siteId })
  const { notFoundPath } = await source.describeSite()
  const secrets = [env['VITRANT_ASSIGNMENT_SECRET'], env['VITRANT_ASSIGNMENT_SECRET_PREVIOUS']].flatMap((secret) => {
    const value = nonEmpty(secret)
    const problem = value === undefined ? undefined : assignmentSecretProblem(value)
    if (problem !== undefined) {
      console.warn(`[vitrant] ${problem}`)
    }
    return value === undefined || problem !== undefined ? [] : [value]
  })
  const secretWarning = webhookSecretWarning(webhookSecretOf(config, env), '[vitrant] VITRANT_WEBHOOK_SECRET')
  if (secretWarning !== undefined) {
    console.warn(secretWarning)
  }
  const trustProxy = variableSwitchOf(env['VITRANT_TRUST_PROXY']) === true
  const country = nonEmpty(env['VITRANT_COUNTRY_HEADER'])
  const segments = nonEmpty(env['VITRANT_SEGMENTS_HEADER'])
  return {
    apiUrl,
    site,
    requestSite: { ...site, notFoundPath, delivery, basePath: '' },
    delivery,
    source,
    trustProxy,
    webhookSecret: webhookSecretOf(config, env),
    assignmentSecrets: secrets,
    signalMapping: signalMappingOf({
      ...(country === undefined ? {} : { visitorCountry: { header: country } }),
      ...(segments === undefined ? {} : { segments: { header: segments } }),
    }),
    trustSignals: trustProxy || variableSwitchOf(env['VITRANT_TRUST_SIGNAL_HEADERS']) === true,
  }
}
```

`server/http.ts` holds the helpers of Node requests and answers. `proxyFile` passes byte ranges both ways, so a video can seek.

```ts file=server/http.ts
import type { IncomingMessage, ServerResponse } from 'node:http'
import { Readable } from 'node:stream'
import {
  cookieFromHeader,
  PREVIEW_COOKIE,
  previewCookieOptions,
  proxiedFileStatusOf,
  RANGE_NOT_SATISFIABLE_STATUS,
  setCookieHeader,
  upstreamFileHeaders,
  upstreamRequestHeaders,
} from '@vitrant/vue'

export type Headers = Readonly<Record<string, string>>

export function header(request: IncomingMessage, name: string): string | undefined {
  const value = request.headers[name]
  return Array.isArray(value) ? value[0] : value
}

export function cookie(request: IncomingMessage, name: string): string | undefined {
  return cookieFromHeader(request.headers.cookie, name)
}

export function isFramed(request: IncomingMessage): boolean {
  return header(request, 'sec-fetch-dest') === 'iframe'
}

export function isSecure(request: IncomingMessage, trustProxy: boolean): boolean {
  return trustProxy && header(request, 'x-forwarded-proto')?.split(',')[0]?.trim() === 'https'
}

export function requestHeaders(request: IncomingMessage): { get(name: string): string | null } {
  return { get: (name) => header(request, name.toLowerCase()) ?? null }
}

export function previewCookie(value: string, maxAge: number, secure: boolean): string {
  return setCookieHeader({ name: PREVIEW_COOKIE, value, ...previewCookieOptions(secure, maxAge) })
}

export function send(response: ServerResponse, status: number, headers: Headers, body = ''): void {
  response.writeHead(status, headers)
  response.end(response.req.method === 'HEAD' ? undefined : body)
}

export function sendText(response: ServerResponse, status: number, message: string, headers: Headers = {}): void {
  send(response, status, { 'content-type': 'text/plain; charset=utf-8', 'cache-control': 'no-store', ...headers }, message)
}

export function sendJson(response: ServerResponse, status: number, value: unknown, headers: Headers = {}): void {
  send(response, status, { 'content-type': 'application/json', 'cache-control': 'no-store', ...headers }, JSON.stringify(value))
}

export async function readBody(request: IncomingMessage, limit: number): Promise<string | undefined> {
  const chunks: Buffer[] = []
  let size = 0
  for await (const chunk of request) {
    size += (chunk as Buffer).length
    if (size > limit) {
      return undefined
    }
    chunks.push(chunk as Buffer)
  }
  return Buffer.concat(chunks).toString('utf8')
}

/**
 * Streams a file of Vitrant to the visitor. A byte range passes through both ways, so a video can seek.
 */
export async function proxyFile(
  request: IncomingMessage,
  response: ServerResponse,
  url: string,
  headers: Headers = {},
  passed: readonly string[] = [],
): Promise<void> {
  const asked = upstreamRequestHeaders({ range: header(request, 'range'), 'if-range': header(request, 'if-range') })
  const upstream = await fetch(url, { headers: asked }).catch(() => undefined)
  const status = upstream === undefined ? undefined : proxiedFileStatusOf(upstream.status)
  if (upstream === undefined || status === undefined || upstream.body === null) {
    await upstream?.body?.cancel()
    sendText(response, 502, 'The file of this address could not be fetched.')
    return
  }
  const kept = passed.flatMap((name) => {
    const value = upstream.headers.get(name)
    return value === null ? [] : [[name, value]]
  })
  response.writeHead(status, { ...Object.fromEntries(kept), ...upstreamFileHeaders(upstream.headers), ...headers })
  if (request.method === 'HEAD' || status === RANGE_NOT_SATISFIABLE_STATUS) {
    await upstream.body.cancel()
    response.end()
    return
  }
  Readable.fromWeb(upstream.body as import('node:stream/web').ReadableStream).pipe(response)
}
```

`server/content.ts` turns an address into page content. It decides between the published page and the draft, applies the rules about the visitor, and builds the page state.

```ts file=server/content.ts step
import { randomBytes } from 'node:crypto'
import {
  alternateLinksOf,
  countryVersionsOf,
  type DraftLookup,
  deliveryModeOfSnapshot,
  deploymentOriginOf,
  draftResolutionOf,
  fetchDraft,
  fetchPreviewViewAs,
  isTemporarySite,
  languageVersionsOf,
  pageStateOf,
  pageUrlOf,
  previewTokenOf,
  type ResolveResponse,
  requestPageStateOf,
  resolveServed,
  routeSplitOf,
  servedElsewhereOf,
  servesLocale,
  sitePreviewAnswerOf,
  sitePreviewMenusOf,
  type VitrantPageState,
  viewAsPreviewOf,
  visitorPageOf,
  visitorPreviewOf,
  visitorSeedFromBytes,
} from '@vitrant/vue/server'
import type { VitrantServer } from './settings.ts'

export interface Visit {
  readonly pathname: string
  readonly search: string
  readonly origin: string
  readonly framed: boolean
  readonly secure: boolean
  readonly previewCookie: string | undefined
  readonly header: (name: string) => string | undefined
  readonly cookie: (name: string) => string | undefined
}

export interface PageContent {
  readonly resolution: ResolveResponse
  readonly state: VitrantPageState | undefined
  readonly experiments: Readonly<Record<string, string>>
  readonly headers: Readonly<Record<string, string>>
  readonly setCookie: string | undefined
  readonly dropPreview?: boolean
}

export class SiteUnavailableError extends Error {}

export function splitOf(vitrant: VitrantServer, visit: Pick<Visit, 'pathname' | 'search'>): { locale: string; path: string } {
  const query = Object.fromEntries(new URLSearchParams(visit.search))
  return routeSplitOf(vitrant.site, { path: visit.pathname, query })
}

async function published(vitrant: VitrantServer, path: string, locale: string): Promise<ResolveResponse> {
  const resolution = await resolveServed(vitrant.source, vitrant.requestSite, path, locale)
  if (resolution.kind === 'site-not-found') {
    console.warn(`[vitrant] ${resolution.message}`)
    throw new SiteUnavailableError('This site is not available.')
  }
  return resolution
}

async function livePage(vitrant: VitrantServer, path: string, locale: string) {
  if (!servesLocale(vitrant.site, locale, vitrant.site.country)) {
    return undefined
  }
  return resolveServed(vitrant.source, vitrant.requestSite, path, locale).catch(() => undefined)
}

type Resolved = ResolveResponse & { readonly dropPreview?: boolean }

async function resolveAddress(vitrant: VitrantServer, visit: Visit, sitePreview: boolean): Promise<Resolved> {
  const { locale, path } = splitOf(vitrant, visit)
  const token = previewTokenOf(visit.previewCookie, { framed: visit.framed, byEntry: false, sitePreview })
  if (!servesLocale(vitrant.site, locale, vitrant.site.country)) {
    return servedElsewhereOf(await published(vitrant, path, locale))
  }
  if (sitePreview) {
    const answer = await sitePreviewAnswerOf(
      {
        apiUrl: vitrant.apiUrl,
        siteId: vitrant.site.siteId,
        notFoundPath: vitrant.requestSite.notFoundPath,
        path,
        locale,
        token,
        now: Date.now(),
      },
      { send: fetch, live: (at, language) => livePage(vitrant, at, language) },
    )
    if (answer.kind === 'ended') {
      return { kind: 'not-found' }
    }
    return { ...answer.resolution, renderMode: 'preview', sitePreview: true, framed: false }
  }
  if (token !== undefined) {
    const draft = await fetchDraft(vitrant.apiUrl, { siteId: vitrant.site.siteId, locale, path, token }).catch(
      (): DraftLookup => ({ kind: 'not-found' }),
    )
    if (draft.kind === 'page') {
      return draftResolutionOf(draft.snapshot, visit.framed, await livePage(vitrant, path, locale), draft.launch, draft.viewAs)
    }
    if (draft.kind === 'render-failed') {
      return { ...(await published(vitrant, path, locale)), renderMode: 'preview', draftIssues: draft.issues, framed: visit.framed }
    }
    if (draft.kind === 'token-rejected') {
      return { ...(await published(vitrant, path, locale)), dropPreview: true }
    }
  }
  return published(vitrant, path, locale)
}

function decide(vitrant: VitrantServer, visit: Visit, resolution: ResolveResponse): PageContent {
  const snapshot = resolution.snapshot
  if (snapshot === undefined) {
    return { resolution, state: undefined, experiments: {}, headers: {}, setCookie: undefined }
  }
  if (resolution.renderMode === 'preview') {
    const decided = resolution.viewAs === undefined ? visitorPreviewOf(snapshot, {}) : viewAsPreviewOf(snapshot, resolution.viewAs)
    const { viewAs, ...rest } = resolution
    return {
      resolution: { ...rest, snapshot: decided.snapshot, ...(viewAs === undefined ? {} : { viewedAs: viewAs.label }) },
      state: undefined,
      experiments: decided.experiments,
      headers: {},
      setCookie: undefined,
    }
  }
  const { locale, path } = splitOf(vitrant, visit)
  const delivery = deliveryModeOfSnapshot(vitrant.delivery, snapshot)
  const decided = visitorPageOf(
    snapshot,
    {
      header: visit.header,
      query: (name) => new URLSearchParams(visit.search).get(name) ?? undefined,
      cookie: visit.cookie,
    },
    {
      mapping: vitrant.signalMapping,
      context: { now: new Date(), ownHosts: [new URL(visit.origin).host], trustedProxy: vitrant.trustSignals },
      assignment: {
        secrets: vitrant.assignmentSecrets,
        drawSeed: () => visitorSeedFromBytes(randomBytes(16)),
        consent: () => visit.cookie('site_consent') === 'yes',
        secure: visit.secure,
        path: '/',
      },
      cache: {
        siteCacheKey: vitrant.site.siteId,
        address: `/${locale}${path}`,
        tags: snapshot.tags,
        mode: delivery.mode,
        revalidateSeconds: delivery.revalidateSeconds,
      },
    },
  )
  return {
    resolution: { ...resolution, snapshot: decided.snapshot },
    state: undefined,
    experiments: decided.experiments,
    headers: decided.headers,
    setCookie: decided.setCookie,
  }
}

export async function pageContent(vitrant: VitrantServer, visit: Visit, sitePreview = false): Promise<PageContent> {
  const { dropPreview, ...resolved } = await resolveAddress(vitrant, visit, sitePreview)
  const content = {
    ...decide(vitrant, visit, resolved),
    ...(dropPreview === undefined ? {} : { dropPreview }),
  }
  const { resolution } = content
  const snapshot = resolution.snapshot
  if (snapshot === undefined) {
    return content
  }
  const origin = deploymentOriginOf(vitrant.site, { origin: visit.origin, hosted: true })
  const state = pageStateOf(resolution, snapshot, {
    pageUrl: sitePreview ? `${visit.origin}${visit.pathname}` : pageUrlOf(vitrant.site, origin, '', splitOf(vitrant, visit)),
    assetBaseUrl: vitrant.site.assetBaseUrl,
    ...(sitePreview ? {} : { alternates: alternateLinksOf(vitrant.site, origin, '', resolution) }),
    versions: languageVersionsOf(vitrant.site, '', resolution),
    countries: countryVersionsOf(vitrant.site, origin, '', resolution),
    temporaryAddress: isTemporarySite(vitrant.site),
  })
  return { ...content, state }
}

export async function entryContent(vitrant: VitrantServer, visit: Visit, entryId: string): Promise<PageContent> {
  const token = previewTokenOf(visit.previewCookie, { framed: false, byEntry: true, sitePreview: false })
  const draft: DraftLookup =
    token === undefined
      ? { kind: 'not-found' }
      : await fetchDraft(vitrant.apiUrl, { entryId, token }).catch((): DraftLookup => ({ kind: 'not-found' }))
  if (draft.kind !== 'page') {
    const issues = draft.kind === 'render-failed' ? { draftIssues: draft.issues } : {}
    return { resolution: { kind: 'not-found', ...issues }, state: undefined, experiments: {}, headers: {}, setCookie: undefined }
  }
  const live = await livePage(vitrant, draft.snapshot.path, draft.snapshot.locale)
  const resolution = draftResolutionOf(draft.snapshot, visit.framed, live, draft.launch, draft.viewAs)
  const content = decide(vitrant, visit, { ...resolution, renderMode: 'preview' })
  const snapshot = content.resolution.snapshot
  if (snapshot === undefined) {
    return content
  }
  const state = requestPageStateOf(
    content.resolution,
    snapshot,
    { ...vitrant.site, basePath: '' },
    {
      origin: visit.origin,
      hosted: true,
      pageUrl: `${visit.origin}${visit.pathname}`,
    },
  )
  return { ...content, state }
}

export type MenuUse = 'page' | 'edit' | 'site-preview'

export async function menusFor(vitrant: VitrantServer, visit: Visit, locale: string, use: MenuUse) {
  const token = previewTokenOf(visit.previewCookie, { framed: visit.framed, byEntry: false, sitePreview: use === 'site-preview' })
  if (use === 'site-preview') {
    return sitePreviewMenusOf(
      { apiUrl: vitrant.apiUrl, siteId: vitrant.site.siteId, locale, token },
      { send: fetch, published: () => vitrant.source.menus(locale) },
    )
  }
  const menus = await vitrant.source.menus(locale)
  const viewAs =
    use === 'edit' || token === undefined
      ? undefined
      : await fetchPreviewViewAs(vitrant.apiUrl, { siteId: vitrant.site.siteId, token }).catch(() => undefined)
  const decided = Object.entries(menus).map(([key, menu]) => {
    if (menu.deferred === undefined) {
      return [key, menu] as const
    }
    if (use === 'edit') {
      return [key, visitorPreviewOf(menu, {}).snapshot] as const
    }
    if (viewAs !== undefined) {
      return [key, viewAsPreviewOf(menu, viewAs).snapshot] as const
    }
    const forVisitor = visitorPageOf(
      menu,
      { header: visit.header, query: () => undefined, cookie: visit.cookie },
      {
        mapping: vitrant.signalMapping,
        context: { now: new Date(), ownHosts: [new URL(visit.origin).host], trustedProxy: vitrant.trustSignals },
        assignment: { secrets: vitrant.assignmentSecrets, drawSeed: () => '', secure: visit.secure, path: '/' },
        cache: { siteCacheKey: vitrant.site.siteId, address: '/', tags: menu.tags, mode: 'server-rendered', revalidateSeconds: 0 },
      },
    )
    return [key, forVisitor.snapshot] as const
  })
  return Object.fromEntries(decided)
}
```

`server/server.ts` is the entry. In development it runs Vite as middleware. In production it serves `dist/client` and renders with `dist/server`.

```ts file=server/server.ts
import { readFile } from 'node:fs/promises'
import { createServer, type IncomingMessage, type ServerResponse } from 'node:http'
import { fileURLToPath } from 'node:url'
import {
  createFileTableCache,
  createTablesCache,
  describeDraftIssues,
  editLocaleOf,
  editPathOf,
  fetchDraft,
  fileNavigationOf,
  frameAncestorsPolicy,
  PREVIEW_COOKIE,
  previewTokenOf,
  type RequestAnswer,
  type RequestLookups,
  readRouteTables,
  readSiteSettings,
  redirectTargetOf,
  requestDecisionOf,
  requestOriginOf,
  resolveServed,
  SOURCE_UNAVAILABLE,
  sitePreviewAnswerOf,
  withDocumentLanguage,
} from '@vitrant/vue'
import sirv from 'sirv'
import type { ViteDevServer } from 'vite'
import type { Boot } from '../src/vitrant/types.ts'
import { entryContent, menusFor, type PageContent, pageContent, SiteUnavailableError, splitOf, type Visit } from './content.ts'
import { cookie, header, isFramed, isSecure, previewCookie, proxyFile, requestHeaders, send, sendText } from './http.ts'
import { answerRoute, type Caches } from './routes.ts'
import { loadVitrant, type VitrantServer } from './settings.ts'

const dev = process.argv.includes('--dev')
const port = Number(process.env['PORT'] ?? 3000)
const root = new URL('..', import.meta.url)
const EDIT_PAGE = '/_vitrant/edit'
const ENTRY_PREVIEW_PREFIX = '/_vitrant/preview/'

const vitrant = await loadVitrant()
const ttlMs = vitrant.delivery.revalidateSeconds === undefined ? 60_000 : vitrant.delivery.revalidateSeconds * 1000
const caches: Caches = {
  tables: createTablesCache({ read: (locale) => readRouteTables(vitrant.source, locale), ttlMs }),
  files: createFileTableCache({ read: (locale) => vitrant.source.files(locale), ttlMs }),
}

const lookups: RequestLookups = {
  names: {
    editPage: EDIT_PAGE,
    harnessPage: '/_vitrant/harness',
    entryPreviewPrefix: ENTRY_PREVIEW_PREFIX,
    livePrefix: '/_vitrant/live',
    notFoundPage: '/_vitrant/not-found',
    frameworkPrefixes: dev ? ['/@', '/src', '/node_modules'] : [],
    frameAncestors: frameAncestorsPolicy,
  },
  tablesOf: (locale) => caches.tables.tablesOf(locale).catch(() => undefined),
  fileRoute: (locale, path, fresh) => caches.files.route(locale, path, { fresh }).catch(() => undefined),
  sitePreview: ({ path, locale, token }) =>
    sitePreviewAnswerOf(
      {
        apiUrl: vitrant.apiUrl,
        siteId: vitrant.site.siteId,
        notFoundPath: vitrant.requestSite.notFoundPath,
        path,
        locale,
        token,
        now: Date.now(),
      },
      { send: fetch, live: (at, language) => resolveServed(vitrant.source, vitrant.requestSite, at, language).then(liveOnly) },
    ).catch(() => undefined),
  entryPreview: ({ entryId, token }) => fetchDraft(vitrant.apiUrl, { entryId, token }).catch(() => undefined),
}

function liveOnly<T extends { kind: string }>(resolution: T): Exclude<T, { kind: 'site-not-found' }> | undefined {
  return resolution.kind === 'site-not-found' ? undefined : (resolution as Exclude<T, { kind: 'site-not-found' }>)
}

const vite: ViteDevServer | undefined = dev
  ? await (await import('vite')).createServer({ server: { middlewareMode: true }, appType: 'custom' })
  : undefined
const assets = dev ? undefined : sirv(fileURLToPath(new URL('dist/client', root)), { dev: false, etag: true, extensions: [] })

async function templateAndRender(url: string): Promise<{ template: string; render: typeof import('../src/entry-server.ts').render }> {
  if (vite !== undefined) {
    const template = await vite.transformIndexHtml(url, await readFile(new URL('index.html', root), 'utf8'))
    const module = (await vite.ssrLoadModule('/src/entry-server.ts')) as typeof import('../src/entry-server.ts')
    return { template, render: module.render }
  }
  const template = await readFile(new URL('dist/client/index.html', root), 'utf8')
  const module = (await import(new URL('dist/server/entry-server.js', root).href)) as typeof import('../src/entry-server.ts')
  return { template, render: module.render }
}

async function html(response: ServerResponse, status: number, headers: Record<string, string | string[]>, boot: Boot): Promise<void> {
  const { template, render } = await templateAndRender(boot.url)
  const page = await render(boot)
  const data = JSON.stringify(boot).replace(/</g, '\\u003c')
  const body = template
    .replace(/<html[^>]*>/, (tag) => withDocumentLanguage(`<html${page.htmlAttrs}${tag.slice('<html'.length)}`, boot.locale))
    .replace('</head>', () => `${page.headTags}</head>`)
    .replace('<!--app-html-->', () => page.html)
    .replace('<!--app-boot-->', () => `<script type="application/json" id="vitrant-boot">${data}</script>`)
  response.writeHead(status, { 'content-type': 'text/html; charset=utf-8', ...headers })
  response.end(response.req.method === 'HEAD' ? undefined : body)
}

function visitOf(request: IncomingMessage, url: URL): Visit {
  return {
    pathname: url.pathname,
    search: url.search,
    origin: url.origin,
    framed: isFramed(request),
    secure: isSecure(request, vitrant.trustProxy),
    previewCookie: cookie(request, PREVIEW_COOKIE),
    header: (name) => header(request, name),
    cookie: (name) => cookie(request, name),
  }
}

function editSplitOf(visit: Visit): { locale: string; path: string } {
  const query = Object.fromEntries(new URLSearchParams(visit.search))
  return { locale: editLocaleOf(vitrant.site, query), path: editPathOf(vitrant.site, query) }
}

async function bootOf(visit: Visit, view: Boot['view'], content?: PageContent, sitePreview = false): Promise<Boot> {
  const split = view === 'edit' ? editSplitOf(visit) : splitOf(vitrant, visit)
  const locale = content?.state?.snapshot.locale ?? split.locale
  const [menus, settings] = await Promise.all([
    menusFor(vitrant, visit, locale, view === 'edit' ? 'edit' : sitePreview ? 'site-preview' : 'page').catch(() => ({})),
    readSiteSettings(vitrant.source, locale, { assetBaseUrl: vitrant.site.assetBaseUrl }).catch(() => ({})),
  ])
  return {
    site: vitrant.site,
    view,
    url: `${visit.pathname}${visit.search}`,
    locale,
    path: split.path,
    menus,
    settings,
    ...(content?.state === undefined ? {} : { page: content.state, experiments: content.experiments }),
  }
}

function headersOf(decided: RequestAnswer, content: PageContent | undefined, secure: boolean): Record<string, string | string[]> {
  const fromDecision = 'headers' in decided ? decided.headers : {}
  const cookies: string[] = []
  if ('cookie' in decided && decided.cookie !== undefined) {
    const change = decided.cookie
    cookies.push(change.kind === 'set' ? previewCookie(change.value, change.maxAge, secure) : previewCookie('', 0, secure))
  }
  if (content?.dropPreview === true) {
    cookies.push(previewCookie('', 0, secure))
  }
  if (content?.setCookie !== undefined) {
    cookies.push(content.setCookie)
  }
  return { ...content?.headers, ...fromDecision, ...(cookies.length === 0 ? {} : { 'set-cookie': cookies }) }
}

function movedOf(content: PageContent | undefined): { to: string; status: number } | undefined {
  const resolution = content?.resolution
  if (resolution === undefined) {
    return undefined
  }
  if (resolution.kind === 'redirect' && resolution.to !== undefined) {
    const to = redirectTargetOf(vitrant.site, vitrant.site.defaultLocale, { ...resolution, to: resolution.to })
    return { to, status: resolution.status ?? 301 }
  }
  const file = fileNavigationOf(resolution, vitrant.site.fileBaseUrl ?? vitrant.site.assetBaseUrl)
  return file === undefined ? undefined : { to: file.to, status: file.redirectCode }
}

async function page(request: IncomingMessage, response: ServerResponse, url: URL): Promise<void> {
  const visit = visitOf(request, url)
  const decided = await requestDecisionOf(
    {
      method: request.method ?? 'GET',
      pathname: url.pathname,
      search: url.search,
      previewCookie: visit.previewCookie,
      framed: visit.framed,
      internal: false,
    },
    vitrant.requestSite,
    lookups,
  )
  if (decided.kind === 'unavailable') {
    sendText(response, SOURCE_UNAVAILABLE.status, SOURCE_UNAVAILABLE.message, SOURCE_UNAVAILABLE.headers)
    return
  }
  if (decided.kind === 'redirect') {
    send(response, decided.status, {
      ...(headersOf(decided, undefined, visit.secure) as Record<string, string>),
      location: decided.location,
    })
    return
  }
  if (decided.kind === 'file') {
    await proxyFile(request, response, decided.answer.url, decided.answer.headers)
    return
  }
  const headers = headersOf(decided, undefined, visit.secure)
  if (url.pathname === EDIT_PAGE) {
    await html(response, 200, headers, await bootOf(visit, 'edit'))
    return
  }
  if (request.method !== 'GET' && request.method !== 'HEAD') {
    sendText(response, 405, 'Send a GET.')
    return
  }
  const sitePreview = url.pathname === '/_vitrant/site-preview' || url.pathname.startsWith('/_vitrant/site-preview/')
  if (decided.kind === 'render' && (decided.status === 403 || decided.status === 410)) {
    const message = 'The preview link expired. Open the preview again from the admin.'
    await html(response, decided.status, headers, { ...(await bootOf(visit, 'error')), message })
    return
  }
  const content = url.pathname.startsWith(ENTRY_PREVIEW_PREFIX)
    ? await entryContent(vitrant, visit, url.pathname.slice(ENTRY_PREVIEW_PREFIX.length))
    : url.pathname.startsWith('/_vitrant/') && !sitePreview
      ? undefined
      : await pageContent(vitrant, visit, sitePreview)
  const moved = movedOf(content)
  if (moved !== undefined) {
    send(response, moved.status, { location: moved.to, 'cache-control': 'no-store' })
    return
  }
  const status = decided.kind === 'render' ? decided.status : content?.state?.status === 'not-found' ? 404 : 200
  const all = headersOf(decided, content, visit.secure)
  const split = splitOf(vitrant, visit)
  if (split.path === vitrant.site.search.resultsPath && content?.resolution.kind === 'not-found') {
    await html(response, 200, { 'cache-control': 'no-store' }, await bootOf(visit, 'search'))
    return
  }
  const boot = await bootOf(visit, 'page', content, sitePreview)
  if (content?.state === undefined) {
    const issues = content?.resolution.draftIssues
    const message = url.pathname.startsWith(ENTRY_PREVIEW_PREFIX)
      ? issues === undefined
        ? 'The preview link expired. Open the preview again from the admin.'
        : describeDraftIssues(issues)
      : 'Page not found'
    await html(response, 404, all, { ...boot, view: 'error', message })
    return
  }
  const previewing = previewTokenOf(visit.previewCookie, { framed: visit.framed, byEntry: false, sitePreview: false }) !== undefined
  await html(response, status, previewing ? { ...all, 'cache-control': 'no-store' } : all, boot)
}

async function answer(request: IncomingMessage, response: ServerResponse): Promise<void> {
  const from = requestOriginOf(requestHeaders(request), { trustProxy: vitrant.trustProxy })
  const origin = from.hosted ? from.origin : `http://127.0.0.1:${port}`
  const url = new URL(`${origin}${request.url ?? '/'}`)
  if (await answerRoute(vitrant, caches, url, request, response)) {
    return
  }
  await page(request, response, url)
}

function handle(request: IncomingMessage, response: ServerResponse): void {
  const render = (): void => {
    answer(request, response).catch((error: unknown) => {
      vite?.ssrFixStacktrace(error as Error)
      console.error(error)
      if (response.headersSent) {
        response.end()
      } else if (error instanceof SiteUnavailableError) {
        sendText(response, 503, error.message)
      } else {
        sendText(response, 500, 'The page could not be rendered.')
      }
    })
  }
  if (vite !== undefined) {
    vite.middlewares(request, response, render)
  } else if (request.url === undefined || /^\/(index\.html)?(\?|$)/.test(request.url)) {
    render()
  } else {
    assets?.(request, response, render)
  }
}

createServer(handle).listen(port, () => console.log(`[web] http://127.0.0.1:${port} (${dev ? 'development' : 'production'})`))
```

- Always pass `internal: false` to `requestDecisionOf`. This server renders without a second request.
- Always escape `<` in the boot JSON, as `html()` does. A text of an editor could otherwise close the script element.
- Always send the headers of the decision with the response. They carry the cache rules and `frame-ancestors`.

The file `server/routes.ts` is in [Search, files, redirects, and the head](#search-files-redirects-and-the-head).

Verify these commands against a running server with one published page and the 404 entry.

| Command | Expected |
| --- | --- |
| `curl -sI http://127.0.0.1:3000/` | 200, `cache-control`, `content-language` |
| `curl -sI http://127.0.0.1:3000/ABOUT` | 301 to `/about` |
| `curl -sI http://127.0.0.1:3000/no-such-page` | 404, `x-robots-tag: noindex` |
| `curl -sI http://127.0.0.1:3000/_vitrant/edit` | 200, `content-security-policy` with your admin origin, `no-store` |
| `curl -s http://127.0.0.1:3000/ \| grep -c data-vitrant-` | `0` |

## Write a block

Read this when you add or change a block.

A block is a schema and a component with the same base name in `src/blocks/`. The schema names the type, the fields, and the slots. The component renders one node. For the schema format and all field types, read [core/content-model.md](core/content-model.md#block-schemas).

### The registry

The registry pairs each `*.schema.ts` with the `.vue` file of the same name, under the `type` of the schema.

```ts file=src/vitrant/registry.ts
import { type BlockSchema, createBlockRegistry } from '@vitrant/vue'
import type { Component } from 'vue'

const schemas = import.meta.glob<BlockSchema>('../blocks/*.schema.ts', { eager: true, import: 'default' })
const components = import.meta.glob<Component>('../blocks/*.vue', { eager: true, import: 'default' })

export const registry = createBlockRegistry(
  Object.fromEntries(
    Object.entries(schemas).map(([file, schema]) => {
      const component = components[file.replace(/\.schema\.ts$/, '.vue')]
      if (component === undefined) {
        throw new Error(`The schema ${file} has no component of the same name.`)
      }
      return [schema.type, component]
    }),
  ),
)
```

### A block with text, an image, and a link

`sizes` describes the layout of the sample. Do not copy the value: give the real width of the image in your layout.

```ts file=src/blocks/Hero.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'hero',
  label: 'Hero',
  description: 'The first block of a page: a headline, a short introduction, an image, and one link.',
  useWhen: 'Open a page with its main message.',
  synonyms: ['header', 'banner'],
  schemaVersion: 1,
  category: 'Content',
  breakpoints: [480, 1024, 1536],
  fields: {
    title: {
      type: 'text',
      label: 'Headline',
      required: true,
      inline: true,
      max: 80,
      semantics: { role: 'heading', level: 1 },
      example: 'Bread from our own oven',
    },
    intro: { type: 'text', label: 'Introduction', inline: true, multiline: true, max: 240, example: 'We bake every morning from four.' },
    image: { type: 'asset', label: 'Image', accept: ['image'] },
    link: { type: 'link', label: 'Link', kinds: ['internal', 'external'] },
    linkLabel: { type: 'text', label: 'Link text', max: 40, example: 'Read the news' },
  },
}

export default schema
```

```vue file=src/blocks/Hero.vue
<script setup lang="ts">
import { type BlockProps, isLinkRef, useAnnotate, useVitrantImage } from '@vitrant/vue'
import { computed } from 'vue'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()

const image = useVitrantImage(() => props.node.props['image'], { sizes: '(min-width: 1100px) 1040px, 100vw', loading: 'eager' })
const link = computed(() => {
  const ref = props.node.props['link']
  return isLinkRef(ref) ? props.context.resolveLink(ref) : undefined
})
</script>

<template>
  <section class="hero" v-bind="annotate()">
    <h1 v-bind="annotate('title')">{{ node.props['title'] }}</h1>
    <p v-bind="annotate('intro')">{{ node.props['intro'] }}</p>
    <p v-if="link">
      <a :href="link.href" :rel="link.rel?.join(' ')">{{ node.props['linkLabel'] || link.href }}</a>
    </p>
    <img
      v-if="image"
      v-bind="{ ...image.attributes, ...annotate('image') }"
    >
  </section>
</template>
```

In your project, make `linkLabel` inline, because an editor sees it as the link text. Add `inline: true` to the field, and wrap the text of the link in a `span` with `v-bind="annotate('linkLabel')"`. In edit mode, show the stored value alone, without the fallback `link.href`.

| Part | Effect |
| --- | --- |
| `defineProps<BlockProps>()` | A block gets `node` (type, props, slots) and `context` (render mode, language, route, link resolver) |
| `annotate()` | Marks the root element. In published mode it returns an empty object |
| `annotate('title')` | Marks the element of one field. The editor selects it, and for `inline: true` types into it |
| `annotate('image')` | Marks the element that shows an image field, as the `img` of the sample does |
| `useVitrantImage` | Returns the image attributes, or `undefined` without an image |
| `context.resolveLink` | Turns a link value into `{ href, rel? }`, or `undefined` when the target is not published |
| `breakpoints` | The image widths that this block may ask for |

Mark the element that shows an image field with `annotate('image')`, with the key of the field: the `img`, a `picture`, or a `video`. The mark makes the picture selectable on the canvas, and it lets the **Edit photo** dialog show the picture in the frame that the page draws it in, with the `object-fit` and `object-position` of the element. For a CSS background, mark the element that paints it, and the dialog assumes `cover` and uses the focal point. The mark exists only in edit mode, so production markup stays clean. Mark only an image field of the block itself, and not the picture of another entry. When the block draws a placeholder for an empty image field in edit mode, mark the placeholder.

An inline text element must hold the text of the field and nothing else. Do not add a unit, an icon, or a space inside it. Render the element also when the field is empty, so an editor can click it. In edit mode, never put it inside a `<button>` or a `<summary>`, because a typed space presses it, see [core/editing.md](core/editing.md#the-element-of-an-inline-field). The editor sets `display: inline-block` on an empty field, so add the CSS of [Empty fields](core/editing.md#empty-fields) to your global stylesheet.

### A block with rich text

```ts file=src/blocks/TextBlock.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'text',
  label: 'Text',
  description: 'A heading and formatted running text.',
  useWhen: 'Explain something in paragraphs and lists.',
  synonyms: ['copy', 'paragraph'],
  schemaVersion: 1,
  category: 'Content',
  fields: {
    heading: { type: 'text', label: 'Heading', inline: true, max: 80, semantics: { role: 'heading', level: 2 }, example: 'How we work' },
    body: {
      type: 'richtext',
      label: 'Body text',
      inline: true,
      nodes: ['paragraph', 'bulletList', 'orderedList', 'listItem', 'blockquote', 'hardBreak'],
      marks: ['bold', 'italic', 'link'],
    },
  },
}

export default schema
```

```vue file=src/blocks/TextBlock.vue
<script setup lang="ts">
import { type BlockProps, useAnnotate, VitrantRichText } from '@vitrant/vue'

defineProps<BlockProps>()
const annotate = useAnnotate()
</script>

<template>
  <section class="text" v-bind="annotate()">
    <h2 v-bind="annotate('heading')">{{ node.props['heading'] }}</h2>
    <div v-bind="annotate('body')">
      <VitrantRichText :value="node.props['body']" />
    </div>
  </section>
</template>
```

### A block with a slot

A slot holds child blocks. `annotateSlot` marks your own container of the slot, and `VitrantSlot` with `annotated` then adds no container of its own.

```ts file=src/blocks/Columns.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'columns',
  label: 'Card row',
  description: 'A heading above a row of cards.',
  useWhen: 'Show two to four short items side by side.',
  synonyms: ['grid', 'teasers'],
  schemaVersion: 1,
  category: 'Layout',
  fields: {
    heading: { type: 'text', label: 'Heading', inline: true, max: 80, semantics: { role: 'heading', level: 2 }, example: 'What we offer' },
  },
  slots: {
    items: { label: 'Cards', itemType: 'card', addLabel: 'Add card', max: 4 },
  },
}

export default schema
```

```vue file=src/blocks/Columns.vue
<script setup lang="ts">
import { type BlockProps, useAnnotate, useAnnotateSlot, VitrantSlot } from '@vitrant/vue'

defineProps<BlockProps>()
const annotate = useAnnotate()
const annotateSlot = useAnnotateSlot()
</script>

<template>
  <section class="columns" v-bind="annotate()">
    <h2 v-bind="annotate('heading')">{{ node.props['heading'] }}</h2>
    <div class="columns-items" v-bind="annotateSlot('items')">
      <VitrantSlot name="items" annotated />
    </div>
  </section>
</template>
```

```ts file=src/blocks/Card.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'card',
  label: 'Card',
  description: 'A title, one sentence, and an optional link.',
  useWhen: 'One item of a card row.',
  synonyms: ['teaser', 'tile'],
  schemaVersion: 1,
  category: 'Content',
  fields: {
    title: {
      type: 'text',
      label: 'Title',
      required: true,
      inline: true,
      max: 60,
      semantics: { role: 'heading', level: 3 },
      example: 'Sourdough',
    },
    text: { type: 'text', label: 'Card text', inline: true, multiline: true, max: 160, example: 'Two days of slow rising.' },
    link: { type: 'link', label: 'Link', kinds: ['internal', 'external'] },
  },
}

export default schema
```

```vue file=src/blocks/Card.vue
<script setup lang="ts">
import { type BlockProps, isLinkRef, useAnnotate } from '@vitrant/vue'
import { computed } from 'vue'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const link = computed(() => {
  const ref = props.node.props['link']
  return isLinkRef(ref) ? props.context.resolveLink(ref) : undefined
})
</script>

<template>
  <article class="card" v-bind="annotate()">
    <h3 v-bind="annotate('title')">{{ node.props['title'] }}</h3>
    <p v-bind="annotate('text')">{{ node.props['text'] }}</p>
    <a v-if="link" :href="link.href" :rel="link.rel?.join(' ')">{{ node.props['title'] }}</a>
  </article>
</template>
```

The slot takes four cards at most. The styles of [Styles](#styles) put one to three cards on one row, and four cards in two rows of two, so no card stands alone. Do this for each slot that you draw as a grid, see [core/editing.md](core/editing.md#look-and-layout).

The editor gives an empty slot element `display: block` and a minimum height of 40 px, and no width. Where the width of your container comes from its content, such as in a flex row, set it on your own class, such as `.columns-items:empty { min-width: 8rem; }`. A slot of width zero takes no click and no drop.

### The cases a component must handle

| Case | What to render |
| --- | --- |
| A field is empty | The element, empty. For a link or an image, nothing |
| A slot is empty | The container |
| A list has one item or many | A layout that works with both |
| The image is missing or not published | No `img` element |
| A link target is not published | No link. `resolveLink` returns `undefined` |
| A stored block type has no component | The adapter skips it on the site and shows `Unknown block type "x"` in the editor |
| A component throws | The editor shows `Block "x" failed to render.` |

A short block between other blocks, such as a table row or a menu link, gets the toolbar of the editor inside it, over its text. In edit mode, give it at least 48 px of space above the text with a class of your own. See [core/editing.md](core/editing.md#the-toolbar-of-a-short-block).

Verify:

1. Run `npm run manifest:push`. Restart `npm run dev`, because the server reads the manifest at start.
2. In the editor, add the block. The palette shows its label, description, and category.
3. Click each text on the canvas and type. The panel shows the new value.
4. Add, drag, and delete a child of a slot.

## Render content

Read this when a block shows rich text, an image, a link, a table, an embed, or a form.

The props of a published node hold resolved values: image data, listing items, and link references. Read them through the helpers below. For their rules, read [core/delivery/rendering.md](core/delivery/rendering.md#rendering-helpers). For the signatures, see [nuxt/api-reference.md](nuxt/api-reference.md#api-reference), which lists the same package.

| Value | Use | Never |
| --- | --- | --- |
| Text | `{{ node.props['x'] }}` | `v-html` |
| Rich text | `<VitrantRichText :value="node.props['x']" />` | Build HTML text yourself |
| Image | `useVitrantImage(() => node.props['x'], options)` | Build an asset URL |
| Link | `isLinkRef(value)`, then `context.resolveLink(value)` | Use the id as an address |
| Table | `<VitrantTable :value="node.props['x']" />` | |
| Listing | `isResolvedListing(value)`, then `value.items` | Read the API from the block |
| Embed | `useVitrantEmbed(() => url, () => options)` | Write the `iframe` source yourself |

### Tables

Cells of a `table` field are never typed on the canvas. The editor fills them in the panel, or pastes them from a spreadsheet. When a task needs cells that are typed on the page, build a table block with a slot of row blocks on a `tbody` (`annotateSlot('rows')` and `VitrantSlot` with `annotated`), and a row block with a `tr` root and one inline `text` field in each `td`. Your code then fixes the columns. The toolbar of a selected row can cover a cell, see [core/editing.md](core/editing.md#the-toolbar-of-a-short-block).

```ts file=src/blocks/TableBlock.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'table',
  label: 'Table',
  description: 'A table with a caption, rows, and columns.',
  useWhen: 'Compare values, such as prices or opening hours.',
  synonyms: ['prices', 'opening hours'],
  schemaVersion: 1,
  category: 'Content',
  fields: {
    table: { type: 'table', label: 'Table', required: true },
  },
}

export default schema
```

```vue file=src/blocks/TableBlock.vue
<script setup lang="ts">
import { type BlockProps, hasText, isTableValue, useAnnotate, VitrantTable } from '@vitrant/vue'
import { computed } from 'vue'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const table = computed(() => (isTableValue(props.node.props['table']) ? props.node.props['table'] : undefined))
</script>

<template>
  <section class="table" v-bind="annotate()">
    <figure class="table-figure" v-bind="annotate('table')">
      <figcaption v-if="hasText(table?.caption)">{{ table?.caption }}</figcaption>
      <div v-if="table" class="table-scroll" tabindex="0">
        <VitrantTable :value="{ columns: table.columns, rows: table.rows }" />
      </div>
    </figure>
  </section>
</template>
```

The sample draws the caption outside the box that scrolls, and `.table-scroll` of [Styles](#styles) is that box. Add your sign that it scrolls, see [core/editing.md](core/editing.md#wide-tables).

In the editor, a table of more than 200 rows can have more than one `<tbody>`, so style the rows and the cells, not the `<tbody>`. Give `VitrantTable` the row objects of `node.props`. If your block builds new row objects, the editor draws the whole table again after each edit.

### Embeds

The block type `embed` with a text field `url` and the validator `embed-url` is the type that Vitrant knows. The component loads nothing from the other service until the visitor agrees. `embed.state` is `consent`, `granted`, or `unknown` for an address of no known provider. For `unknown`, show nothing. The stored value can be iframe code, so never link it. `App.vue` gives the embeds the answer of the cookie banner, see [Consent for experiments](#consent-for-experiments). Without a yes there, the visitor can allow one provider for the browser tab. To connect another consent tool, see [core/delivery/rendering.md](core/delivery/rendering.md#embeds).

```ts file=src/blocks/EmbedBlock.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'embed',
  label: 'Video or map',
  description: 'A video or a map of another service, loaded after the visitor agrees.',
  useWhen: 'Show content that another service hosts.',
  synonyms: ['youtube', 'iframe'],
  schemaVersion: 1,
  category: 'Media',
  fields: {
    url: {
      type: 'text',
      label: 'Address',
      validators: ['embed-url'],
      required: true,
      max: 500,
      example: 'https://www.youtube.com/watch?v=aqz-KE-bpKQ',
    },
    title: { type: 'text', label: 'Title', required: true, max: 120, semantics: { role: 'none' }, example: 'How we shape a loaf' },
  },
}

export default schema
```

```vue file=src/blocks/EmbedBlock.vue
<script setup lang="ts">
import { type BlockProps, useAnnotate, useVitrantEmbed } from '@vitrant/vue'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const embed = useVitrantEmbed(
  () => props.node.props['url'],
  () => ({ title: String(props.node.props['title'] ?? '') }),
)
</script>

<template>
  <section class="embed" v-bind="annotate()">
    <iframe
      v-if="embed.state === 'granted' && embed.frame"
      v-bind="embed.frame"
    />
    <p v-else-if="embed.state === 'consent'">
      {{ embed.label }} is loaded from its service only after you agree.
      <button type="button" @click="embed.grant()">Load it</button>
    </p>
    <p v-else>
      <a :href="String(node.props['url'] ?? '')" rel="noopener noreferrer">{{ node.props['title'] }}</a>
    </p>
  </section>
</template>
```

### Forms

Build a form from field blocks. A field block has one field of the type `form-input`, and it draws one input. The `form` block takes these blocks in its slot `fields`. It can also take a text block or a row block that holds field blocks. The old block `form-field` still works, but never use it for a new form. Keep it in `allow`, so a form that exists keeps its old fields. See [core/delivery/forms.md](core/delivery/forms.md#forms). The rules of the value are in [core/content-model.md](core/content-model.md#typed-form-inputs).

```ts file=src/blocks/ContactForm.schema.ts
import { type BlockSchema, FORM_NAME_PATTERN } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'form',
  label: 'Form',
  description: 'A form that sends what a visitor writes to a destination of the site.',
  useWhen: 'Collect a message, an order, or a request.',
  synonyms: ['contact'],
  schemaVersion: 1,
  category: 'Forms',
  fields: {
    heading: { type: 'text', label: 'Heading', inline: true, max: 120, semantics: { role: 'heading', level: 2 }, example: 'Write to us' },
    name: {
      type: 'text',
      label: 'Form name',
      searchable: false,
      required: true,
      max: 64,
      pattern: FORM_NAME_PATTERN.source,
      patternMessage: 'Use small letters, numbers, and hyphens.',
      example: 'contact',
    },
    destination: { type: 'form-destination', label: 'Send to', required: true },
  },
  slots: {
    fields: {
      label: 'Fields',
      allow: [
        'form-text',
        'form-email',
        'form-tel',
        'form-textarea',
        'form-select',
        'form-checkbox',
        'form-radio',
        'form-field',
        'text',
        'form-row',
      ],
      defaultItem: { type: 'form-text', props: { answer: { label: 'Your name', name: 'name', input: 'text', required: true } } },
      addLabel: 'Add field',
      min: 1,
      max: 20,
    },
  },
}

export default schema
```

```vue file=src/blocks/ContactForm.vue
<script setup lang="ts">
import { type BlockProps, HONEYPOT_FIELD, isEditMode, readFormValues, type SubmissionIssue, useAnnotate, VitrantSlot } from '@vitrant/vue'
import { provide, ref } from 'vue'
import { FORM_ISSUES_KEY, useFormSubmit } from '../vitrant/composables.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const submit = useFormSubmit(() => props.context.occurrenceId)
const issues = ref<readonly SubmissionIssue[]>([])
const status = ref('')
const sent = ref(false)
provide(FORM_ISSUES_KEY, issues)

async function send(event: Event): Promise<void> {
  if (isEditMode(props.context)) {
    return
  }
  const form = event.target as HTMLFormElement
  const result = await submit(readFormValues(form))
  sent.value = result.ok
  issues.value = result.ok ? [] : result.issues
  status.value = result.ok
    ? (result.message ?? 'Thank you. Your message is sent.')
    : result.issues.length > 0
      ? ''
      : (result.refusal ?? result.message)
  if (!result.ok && result.issues[0] !== undefined) {
    ;(form.elements.namedItem(result.issues[0].field) as HTMLElement | null)?.focus()
  }
}
</script>

<template>
  <section class="form" v-bind="annotate()">
    <h2 v-bind="annotate('heading')">{{ node.props['heading'] }}</h2>
    <form
      v-if="!sent"
      method="post"
      novalidate
      @submit.prevent="send"
    >
      <VitrantSlot name="fields" />
      <label class="honeypot" aria-hidden="true">Leave this empty
        <input :name="HONEYPOT_FIELD" tabindex="-1" autocomplete="off">
      </label>
      <button type="submit">Send</button>
    </form>
    <p role="status">{{ status }}</p>
  </section>
</template>
```

Each field block has the same shape. Only `type`, `label`, `description`, and `input` change. Declare one block type for each input type. The block type names are examples. Vitrant reads the field type `form-input`, not the name of the block.

| Block type | Files | `input` |
| --- | --- | --- |
| `form-text` | `FormText.schema.ts`, `FormText.vue` | `text` |
| `form-email` | `FormEmail.schema.ts`, `FormEmail.vue` | `email` |
| `form-tel` | `FormTel.schema.ts`, `FormTel.vue` | `tel` |
| `form-textarea` | `FormTextarea.schema.ts`, `FormTextarea.vue` | `textarea` |
| `form-select` | `FormSelect.schema.ts`, `FormSelect.vue` | `select` |
| `form-checkbox` | `FormCheckbox.schema.ts`, `FormCheckbox.vue` | `checkbox` |
| `form-radio` | `FormRadio.schema.ts`, `FormRadio.vue` | `radio` |

```ts file=src/blocks/FormText.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'form-text',
  label: 'Short text',
  description: 'A short text field for a form.',
  schemaVersion: 1,
  internal: true,
  category: 'interaction',
  fields: { answer: { type: 'form-input', input: 'text', label: 'Form input', required: true } },
}
export default schema
```

```ts file=src/blocks/FormEmail.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'form-email',
  label: 'Email address',
  description: 'An email address field for a form.',
  schemaVersion: 1,
  internal: true,
  category: 'interaction',
  fields: { answer: { type: 'form-input', input: 'email', label: 'Form input', required: true } },
}
export default schema
```

```ts file=src/blocks/FormTel.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'form-tel',
  label: 'Phone number',
  description: 'A phone number field for a form.',
  schemaVersion: 1,
  internal: true,
  category: 'interaction',
  fields: { answer: { type: 'form-input', input: 'tel', label: 'Form input', required: true } },
}
export default schema
```

```ts file=src/blocks/FormTextarea.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'form-textarea',
  label: 'Long text',
  description: 'A long text field for a form.',
  schemaVersion: 1,
  internal: true,
  category: 'interaction',
  fields: { answer: { type: 'form-input', input: 'textarea', label: 'Form input', required: true } },
}
export default schema
```

```ts file=src/blocks/FormSelect.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'form-select',
  label: 'Choice',
  description: 'A choice field for a form.',
  schemaVersion: 1,
  internal: true,
  category: 'interaction',
  fields: { answer: { type: 'form-input', input: 'select', label: 'Form input', required: true } },
}
export default schema
```

```ts file=src/blocks/FormCheckbox.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'form-checkbox',
  label: 'Checkbox',
  description: 'A checkbox field for a form.',
  schemaVersion: 1,
  internal: true,
  category: 'interaction',
  fields: { answer: { type: 'form-input', input: 'checkbox', label: 'Form input', required: true } },
}
export default schema
```

```ts file=src/blocks/FormRadio.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'form-radio',
  label: 'Radio group',
  description: 'A radio group field for a form.',
  schemaVersion: 1,
  internal: true,
  category: 'interaction',
  fields: { answer: { type: 'form-input', input: 'radio', label: 'Form input', required: true } },
}
export default schema
```

The seven components are the same. Each one draws the shared component `VisitorInput.vue`:

```vue file=src/blocks/FormText.vue
<template>
  <VisitorInput :node="node" :context="context" />
</template>
<script setup lang="ts">
import type { BlockProps } from '@vitrant/vue'
import VisitorInput from '../components/VisitorInput.vue'

defineProps<BlockProps>()
</script>
```

Write `FormEmail.vue`, `FormTel.vue`, `FormTextarea.vue`, `FormSelect.vue`, `FormCheckbox.vue`, and `FormRadio.vue` with the same content.

`src/components/VisitorInput.vue` draws each input type, the help, the issue, and the notice of edit mode:

```vue file=src/components/VisitorInput.vue
<template>
  <div
    v-if="answer"
    class="form-field"
    :class="`form-field--${answer.input}`"
    v-bind="annotate()"
  >
    <fieldset
      v-if="answer.input === 'radio'"
      class="form-field__group"
      :aria-describedby="attributes?.['aria-describedby']"
    >
      <legend class="form-field__label">
        {{ answer.label }}<span v-if="answer.required" aria-hidden="true"> *</span>
      </legend>
      <label v-for="choice in answer.choices" :key="choice.value" class="form-field__check">
        <input
          type="radio"
          :name="answer.name"
          :value="choice.value"
          :required="answer.required"
        >
        <span>{{ choice.label }}</span>
      </label>
    </fieldset>
    <label v-else-if="answer.input === 'checkbox'" class="form-field__check" :for="id">
      <input v-bind="attributes">
      <span>
        <VitrantRichText :value="answer.label" :components="labelComponents" />
        <span v-if="answer.required" aria-hidden="true">&nbsp;*</span>
      </span>
    </label>
    <template v-else>
      <label :for="id" class="form-field__label">
        {{ answer.label }}<span v-if="answer.required" aria-hidden="true"> *</span>
      </label>
      <textarea
        v-if="answer.input === 'textarea'"
        rows="5"
        v-bind="attributes"
        :placeholder="answer.placeholder"
      />
      <select v-else-if="answer.input === 'select'" v-bind="attributes">
        <option value="">{{ answer.placeholder ?? 'Choose' }}</option>
        <option v-for="choice in answer.choices" :key="choice.value" :value="choice.value">{{ choice.label }}</option>
      </select>
      <input v-else v-bind="attributes" :placeholder="answer.placeholder">
    </template>
    <p v-if="answer.help" :id="`${id}-help`" class="form-field__note">{{ answer.help }}</p>
    <p
      v-if="issue"
      :id="`${id}-error`"
      class="form-field__error"
      role="alert"
    >
      {{ issue.message }}
    </p>
  </div>
  <div v-else-if="isEditMode(context)" class="form-field" v-bind="annotate()">
    <p class="form-field__incomplete">
      <template v-if="repeated">Another field of this form has this name, so visitors do not see this field.</template>
      <template v-else-if="gap">Visitors do not see this field. Its
        <strong>{{ gap }}</strong>
        setting is not complete.</template>
      <template v-else>Visitors do not see this field. Its settings are not complete.</template>
    </p>
  </div>
</template>

<script setup lang="ts">
import {
  type BlockProps,
  formInputAttributes,
  formInputProblems,
  isEditMode,
  type RichTextComponents,
  useAnnotate,
  useVitrantFormInput,
  VitrantRichText,
} from '@vitrant/vue'
import { computed, inject } from 'vue'
import { FORM_ISSUES_KEY } from '../vitrant/composables.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const answer = useVitrantFormInput('answer')
const repeated = computed(() => {
  const repeats = props.node.props['_formRepeated']
  return Array.isArray(repeats) && repeats.includes('answer')
})
const issues = inject(FORM_ISSUES_KEY, undefined)
const issue = computed(() => issues?.value.find((item) => item.field === answer.value?.name))
const id = computed(() => `field-${props.node.occurrenceId}-answer`)
const attributes = computed(() => answer.value && formInputAttributes(answer.value, id.value, Boolean(issue.value)))
const labelComponents: RichTextComponents = { nodes: {}, marks: { bold: 'strong', italic: 'em', link: 'a' } }
const SETTING_LABELS: Readonly<Record<string, string>> = { name: 'Field name', label: 'Label', choices: 'Choices' }
const gap = computed(() => SETTING_LABELS[formInputProblems(props.node.props['answer'])[0]?.setting ?? ''])
</script>
```

`useVitrantFormInput(key)` takes the key of the field and returns a computed value. The value is `undefined` when the stored value is not complete, or when an earlier field of the form has the same name. Draw nothing for a visitor then, and a notice in edit mode. Otherwise it holds `input`, `name`, `label`, `required`, and, when set, `help`, `placeholder`, `autocomplete`, and `choices`. `formInputAttributes(answer, id, invalid)` gives `id`, `name`, `required`, `type`, `autocomplete`, `aria-invalid`, and `aria-describedby` for an `input`. It adds no class and no style. `formInputProblems(value)` lists what is wrong with a stored value. Each problem has a `message`, and a `setting` when one setting caused it. Use it to name the setting in the notice of edit mode.

Draw each input type as follows.

| `answer.input` | Draw |
| --- | --- |
| `text`, `email`, `tel` | An `input`. `formInputAttributes` sets its `type` |
| `textarea` | A `textarea`. Give it the `name`, `id`, and `required` of the attributes, and no `type` |
| `select` | A `select` with a first empty `option` and one `option` for each of `choices`. Use `answer.placeholder` as the text of the empty option |
| `checkbox` | An `input type="checkbox"` and a `label` that holds `<VitrantRichText :value="answer.label" />`. The label of a checkbox is rich text, not a string |
| `radio` | A `fieldset` with a `legend` of `answer.label`, and one `input type="radio"` with `name`, `value`, and a `label` for each of `choices` |

Show `answer.help` under the input in an element with the id `<id>-help`, and the issue in an element with the id `<id>-error`. `formInputAttributes` points `aria-describedby` at these ids. For a radio group, set `name`, `value`, and `required` on each radio input yourself, because `formInputAttributes` gives no `value`.

A form can hold a row block that has slots of its own, and each slot holds field blocks. Draw the slots with `VitrantSlot`. Vitrant reads the fields of a form in the order of the page, also inside rows.

```ts file=src/blocks/FormRow.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const fields = {
  allow: ['form-text', 'form-email', 'form-tel', 'form-textarea', 'form-select', 'form-checkbox', 'form-radio', 'form-field', 'text'],
  max: 1,
}
const schema: BlockSchema = {
  type: 'form-row',
  label: 'Row of fields',
  description: 'Two cells for questions in the same form.',
  schemaVersion: 1,
  internal: true,
  fields: {},
  slots: { first: { label: 'First cell', ...fields }, second: { label: 'Second cell', ...fields } },
}
export default schema
```

```vue file=src/blocks/FormRow.vue
<template>
  <div class="form-row" v-bind="annotate()">
    <div>
      <VitrantSlot name="first" />
    </div>
    <div>
      <VitrantSlot name="second" />
    </div>
  </div>
</template>
<script setup lang="ts">
import { type BlockProps, useAnnotate, VitrantSlot } from '@vitrant/vue'

defineProps<BlockProps>()
const annotate = useAnnotate()
</script>
```

The old block `form-field` stays for forms that exist. Do not use it for a new form.

```ts file=src/blocks/FormField.schema.ts
import { type BlockSchema, FORM_FIELD_NAME_SCHEMA_PATTERN } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'form-field',
  label: 'Old form field',
  description: 'The old way to add a field. New forms use the field blocks, such as Short text or Checkbox.',
  useWhen: 'Ask the visitor for one value.',
  synonyms: ['input'],
  schemaVersion: 1,
  category: 'Forms',
  fields: {
    label: { type: 'text', label: 'Label', required: true, inline: true, max: 80, example: 'Your email' },
    name: {
      type: 'text',
      label: 'Field name',
      searchable: false,
      required: true,
      max: 64,
      pattern: FORM_FIELD_NAME_SCHEMA_PATTERN,
      patternMessage: 'Start with a letter. Use letters, numbers, - and _.',
      example: 'email',
    },
    kind: { type: 'enum', label: 'Kind', required: true, options: ['text', 'email', 'tel', 'textarea', 'select', 'checkbox'] },
    required: { type: 'boolean', label: 'Required' },
    options: {
      type: 'text',
      label: 'Choices',
      searchable: false,
      description: 'One choice on each line, for a select.',
      multiline: true,
      max: 600,
    },
  },
}

export default schema
```

```vue file=src/blocks/FormField.vue
<script setup lang="ts">
import { type BlockProps, isEditMode, optionsOf, useAnnotate } from '@vitrant/vue'
import { computed, inject } from 'vue'
import { FORM_ISSUES_KEY } from '../vitrant/composables.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const issues = inject(FORM_ISSUES_KEY, undefined)
const name = computed(() => String(props.node.props['name'] ?? ''))
const kind = computed(() => String(props.node.props['kind'] ?? 'text'))
const required = computed(() => props.node.props['required'] === true)
const id = computed(() => `field-${props.context.occurrenceId}`)
const issue = computed(() => issues?.value.find((item) => item.field === name.value))
</script>

<template>
  <p v-if="name" v-bind="annotate()">
    <label :for="id">
      <span v-bind="annotate('label')">{{ node.props['label'] }}</span>
    </label>
    <textarea
      v-if="kind === 'textarea'"
      :id="id"
      :name="name"
      :required="required"
      :aria-invalid="issue !== undefined"
    />
    <select
      v-else-if="kind === 'select'"
      :id="id"
      :name="name"
      :required="required"
      :aria-invalid="issue !== undefined"
    >
      <option value="" />
      <option
        v-for="option in optionsOf(node.props['options'])"
        :key="option"
      >
        {{ option }}
      </option>
    </select>
    <input
      v-else
      :id="id"
      :name="name"
      :type="kind"
      :required="required"
      :aria-invalid="issue !== undefined"
    >
    <span v-if="issue">{{ issue.message }}</span>
  </p>
  <p v-else-if="isEditMode(context)" v-bind="annotate()">Give this field a name.</p>
</template>
```

The browser posts to your own route `/_vitrant/forms`, and the server relays to the API. The `form` value of the submission is the occurrence id of the form block. The API reads the fields of the published block and refuses everything else.

| Part | Rule |
| --- | --- |
| A field without a name | Draws nothing for a visitor, and a notice in edit mode. Never use the id of the node as the name, because the API refuses it |
| Honeypot | Always render the input with the name `HONEYPOT_FIELD`, hidden by style, not by `type="hidden"` |
| `novalidate` | Always set `novalidate` on the `form` element. Then the browser shows no bubbles of its own, and the messages of the issues are the only messages |
| `readFormValues(form)` | Reads the named inputs of the form element. A checkbox is a boolean. A radio group gives the value of the selected radio input, and nothing when none is selected |
| Summary of the form | Show the `message` of the whole form only when the answer has no `issues`. For an issue with a field, show only the message at the field |
| `startedAt` | `useFormSubmit` takes it when the block mounts. The API refuses a submission that comes too fast |
| `path` | `useFormSubmit` sends `boot.path`, the content path. Never send `boot.url` or an address with a language prefix: the API answers 404 `form-not-found` |
| Menu | `useFormSubmit` sends no `menu`. For a form in a menu, add the menu key to the payload |
| Button text | A text that an editor types into a button needs two markups, see [core/editing.md](core/editing.md#the-element-of-an-inline-field) |
| Result | `{ ok: true, message? }`, or `{ ok: false, code, message, issues, refusal? }`. Each issue has `field`, `code`, and `message` |
| Sentence of an extension | A destination of the kind Extension can send a `message` with a sent form and a `refusal` for a submission it refuses. Show `message` in place of your own success text, and `refusal` in place of your own failure line, as the sample does. Write both as text with `{{ }}`, never with `v-html`. Without them, show your own sentence |
| Words | The `message` of an issue exists in English and German only, and the `message` of the whole form in English only. The sample shows it to stay short. Show your own words per `code` in each language of the site, see [core/delivery/forms.md](core/delivery/forms.md#send-it) |
| Edit mode | Do not send |

The editor chooses **Send to** from the destinations of the site. To add one, open **Forms** in the settings of the site and choose **Add destination**. Without a destination the form block cannot be published.

Verify:

1. Publish a page with a form, an email field that is required, and a destination.
2. Send the empty form. Each required field shows its message, and the focus goes to the first one.
3. Send valid values. The status line says that the message is sent, and the destination receives it.

## Templates, menus, settings, and collections

Read this when you add a kind of entry, a menu, site settings, or a list of entries.

To fill a template with content of another system, a script uses the import calls of [core/import.md](core/import.md).

A template is a schema in `src/templates/`. For the format, read [core/content-model.md](core/content-model.md#templates).

A template field is never typed on the page. The editor changes the title, the description, a date, and every other template field in the panel at the right side, while no block is selected. For a headline and a date on an article page, choose one way:

- The editor writes them once, in the panel: draw them from `context.entry.properties` in a block, which holds the draft values on the edit page. Give that template no block with a headline of its own.
- The editor types the headline on the page: use an inline field of a block, and require the block with `root.require`. The page title is then a second value for the browser tab, search results, and lists.

The page template names the blocks that a page may hold. Add each new block to `root.allow`. Its fields `title`, `description`, `canonical`, `robots`, and `ogImage` feed the head of the page.

```ts file=src/templates/page.schema.ts
import type { TemplateSchema } from '@vitrant/vue'

const schema: TemplateSchema = {
  name: 'page',
  label: 'Page',
  description: 'A page of the site, built from blocks.',
  schemaVersion: 1,
  kind: 'page',
  fields: {
    title: { type: 'text', label: 'Title', required: true, max: 80, semantics: { role: 'heading', level: 1 } },
    description: { type: 'text', label: 'Search description', multiline: true, max: 160 },
    canonical: { type: 'text', label: 'Canonical address', max: 300 },
    robots: { type: 'enum', label: 'Search engines', options: ['index,follow', 'noindex,follow', 'index,nofollow', 'noindex,nofollow'] },
    ogImage: { type: 'asset', label: 'Share image', accept: ['image'] },
  },
  titleField: 'title',
  root: { allow: ['hero', 'text', 'columns', 'article-list', 'table', 'embed', 'form'] },
}

export default schema
```

### Menus

A menu template has `kind: 'menu'` and a `key` field. The editor creates one menu entry for each key and each language. The shell reads the menus `primary` and `footer` from `useVitrantMenus()` and renders each with `VitrantSnapshotView`, so a menu item is a normal block. `primary` and `footer` are examples. First read the menus that the site has and use their keys. Write the key into the description of the template.

**Example only.** The keys `primary` and `footer`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

```ts file=src/templates/menu.schema.ts
import type { TemplateSchema } from '@vitrant/vue'

const schema: TemplateSchema = {
  name: 'menu',
  label: 'Menu',
  description: 'A list of links the layout shows on every page.',
  schemaVersion: 1,
  kind: 'menu',
  fields: {
    title: { type: 'text', label: 'Name', required: true, max: 60 },
    key: {
      type: 'text',
      label: 'Key',
      description: 'The header shows the menu with the key primary, the footer the menu with the key footer.',
      required: true,
      max: 40,
    },
  },
  titleField: 'title',
  root: { allow: ['menu-item'], itemType: 'menu-item', addLabel: 'Add menu item' },
}

export default schema
```

```ts file=src/blocks/MenuItem.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'menu-item',
  label: 'Menu item',
  description: 'One link of a menu.',
  useWhen: 'Add a page or an address to a menu.',
  synonyms: ['navigation link'],
  schemaVersion: 1,
  category: 'Menus',
  internal: false,
  fields: {
    label: { type: 'text', label: 'Label', required: true, inline: true, max: 40, example: 'News' },
    link: { type: 'link', label: 'Link', required: true, kinds: ['internal', 'external'] },
  },
}

export default schema
```

```vue file=src/blocks/MenuItem.vue
<script setup lang="ts">
import { type BlockProps, isLinkRef, useAnnotate } from '@vitrant/vue'
import { computed } from 'vue'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const link = computed(() => {
  const ref = props.node.props['link']
  return isLinkRef(ref) ? props.context.resolveLink(ref) : undefined
})
</script>

<template>
  <li v-bind="annotate()">
    <a
      :href="link?.href"
      :rel="link?.rel?.join(' ')"
      :aria-current="link?.href === context.route ? 'page' : undefined"
    >
      <span v-bind="annotate('label')">{{ node.props['label'] }}</span>
    </a>
  </li>
</template>
```

| Case | Result |
| --- | --- |
| No menu with the key `primary` or `footer` | The shell shows no navigation there |
| A menu without items | An empty list |
| A language without its menu | No navigation in that language. Create the menu in each language |
| An item whose target is not published | A link without `href`. Hide the item if you prefer |

### Settings

A template with `kind: 'settings'` holds values that all pages share. Each language has one settings entry. `useVitrantSettings()` returns a computed object, so the canvas follows a change.

```ts file=src/templates/settings.schema.ts
import type { TemplateSchema } from '@vitrant/vue'

const schema: TemplateSchema = {
  name: 'settings',
  label: 'Site settings',
  description: 'What every page of the site shares.',
  schemaVersion: 1,
  kind: 'settings',
  fields: {
    siteName: { type: 'text', label: 'Site name', required: true, max: 60 },
    footerNote: { type: 'text', label: 'Footer line', max: 160 },
  },
  titleField: 'siteName',
  root: { allow: [] },
}

export default schema
```

An empty or missing value is not in the object. Always give a fallback that names no business, as the shell does with the interface word `Home` in `settings['siteName'] ?? 'Home'`. Never give a settings field a `default` with a name, an address, or a text of one business. Vitrant stores the default as the value of the site.

### Header and footer

Read this when you build the header or the footer of the site. [Header and footer](./core/content-model.md#header-and-footer) holds the parts and the rules that do not depend on the framework.

| Part | Where it is in this file |
| --- | --- |
| The header, the page slot, and the footer in one component | `SiteShell.vue` in [The shell](#the-shell) |
| The template of a menu, for the header and for the footer | [Menus](#menus) |
| Reading a menu by key | `useVitrantMenus()` in [The shell](#the-shell) |
| The name and the footer line | [Settings](#settings) |
| The page on the edit page | [The edit view](#the-edit-view) |

`SiteShell.vue` reads the menus `primary` and `footer` and draws each with `VitrantSnapshotView` in a `nav` inside the `header` element and the `footer` element. It draws the footer when it has a menu or a footer line. The edit view draws the draft between the header and the footer of the shell, and the right-click menu of the admin still finds both elements.

The generic template of [Menus](#menus) serves any key. A template for the footer alone gives the footer its own name, limits, and blocks.

**Example only.** The key `footer`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

```ts file=src/templates/site-footer.schema.ts
import type { TemplateSchema } from '@vitrant/vue'

const schema: TemplateSchema = {
  name: 'site-footer',
  label: 'Footer menu',
  description: 'The links at the end of every page, such as the imprint and the privacy page.',
  schemaVersion: 1,
  kind: 'menu',
  titleField: 'title',
  fields: {
    title: { type: 'text', label: 'Name', description: 'The name that editors see in the list of menus.', required: true, max: 60 },
    key: {
      type: 'text',
      label: 'Place',
      description: 'The place on the site that shows this menu. The footer shows the menu with the key "footer".',
      example: 'footer',
      required: true,
      max: 40,
      pattern: '^[a-z][a-z0-9-]*$',
    },
  },
  root: { itemType: 'menu-item', allow: ['menu-item'], addLabel: 'Add link', min: 1, max: 40 },
}

export default schema
```

- Always read the keys of the menus that the site has. When the site names its footer menu otherwise, change the key in `SiteShell.vue`.
- Never write a name, a link, or a footer line into the shell. Read them from the menus and the [settings](#settings).

### Data entries with their own page

`kind: 'data'` with `ownPage: true` makes entries that have an address, such as articles.

```ts file=src/templates/article.schema.ts
import type { TemplateSchema } from '@vitrant/vue'

const schema: TemplateSchema = {
  name: 'article',
  label: 'Article',
  description: 'A news article with its own address.',
  schemaVersion: 1,
  kind: 'data',
  ownPage: true,
  fields: {
    title: { type: 'text', label: 'Title', required: true, max: 80, semantics: { role: 'heading', level: 1 } },
    summary: { type: 'text', label: 'Summary', multiline: true, max: 200 },
    publishedAt: { type: 'date', label: 'Publication date', required: true },
  },
  titleField: 'title',
  root: { allow: ['text', 'table', 'embed'] },
}

export default schema
```

### Lists

A field of the type `query` returns entries. The block gets the resolved listing. `item.path` is already the address in the language of the page. An entry without its own page has no `path`.

```ts file=src/blocks/ArticleList.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'article-list',
  label: 'Article list',
  description: 'The newest articles, each with its title and summary.',
  useWhen: 'Show what was published last.',
  synonyms: ['news', 'blog list'],
  schemaVersion: 1,
  category: 'Listings',
  fields: {
    heading: { type: 'text', label: 'Heading', inline: true, max: 80, semantics: { role: 'heading', level: 2 }, example: 'News' },
    articles: { type: 'query', label: 'Articles', maxLimit: 12, fixed: { filters: { templates: ['article'] } } },
  },
}

export default schema
```

```vue file=src/blocks/ArticleList.vue
<script setup lang="ts">
import { type BlockProps, isResolvedListing, useAnnotate } from '@vitrant/vue'
import { computed } from 'vue'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const items = computed(() => {
  const listing = props.node.props['articles']
  return isResolvedListing(listing) ? listing.items : []
})
</script>

<template>
  <section class="article-list" v-bind="annotate()">
    <h2 v-bind="annotate('heading')">{{ node.props['heading'] }}</h2>
    <ul v-if="items.length > 0" v-bind="annotate('articles')">
      <li v-for="item in items" :key="item.entryId">
        <a v-if="item.path" :href="item.path">{{ item.properties['title'] }}</a>
        <span v-else>{{ item.properties['title'] }}</span>
        <p>{{ item.properties['summary'] }}</p>
      </li>
    </ul>
    <p v-else v-bind="annotate('articles')">No article is published yet.</p>
  </section>
</template>
```

A listing holds at most the limit that the editor chose, up to `maxLimit`. For collections, references, and filters, read [core/content-model.md](core/content-model.md#collections-listings-and-references).

### Files with their own address

A template of the kind `FILE_KIND` gives an uploaded file an address, such as `/prices.pdf`. Your frontend needs no component for it. The server answers the address.

```ts file=src/templates/document.schema.ts
import { FILE_KIND, FILE_TEMPLATE_FIELDS, type TemplateSchema } from '@vitrant/vue'

const schema: TemplateSchema = {
  name: 'document',
  label: 'Document',
  description: 'A file with its own address, such as a price list.',
  schemaVersion: 1,
  kind: FILE_KIND,
  fields: {
    title: { type: 'text', label: 'Title', required: true, max: 120 },
    ...FILE_TEMPLATE_FIELDS,
  },
  titleField: 'title',
  root: { allow: [] },
}

export default schema
```

Verify: publish a menu with the key `primary`, the settings entry, and two articles. The header shows the menu and the site name. The article list shows both, the newest first when the editor sorts by date.

## Languages and countries

Read this when the site has more than one language, or serves countries.

The languages come from the site record, unless `vitrant.config.ts` names `locales`, `defaultLocale`, and `localePrefix`. The manifest script and the server read them at start. After a change of **Languages**, **Country versions**, or **Site address**, run `npm run manifest:push`, run `npm run build`, and restart the server.

The server does the address work: `requestDecisionOf` redirects old language forms, and `routeSplitOf` in `content.ts` splits an address into language and path. With the default setting, the default language has no prefix, and each other language is below its tag, for example German below `/de`.

| Need | Use |
| --- | --- |
| The language of the page | `useBoot().locale` |
| A link to a content path in a language | `sitePathUrl(site, locale, path)` of `@vitrant/vue` |
| The other language versions of this page | `useVitrantPage().languageVersions`: `{ locale, href }[]` |
| The other country versions | `useVitrantPage().countryVersions`: `{ country, locale, href }[]`, empty without countries |
| `<html lang>` | The server writes `boot.locale`: the language of the text, else the language of the address. For a page of your own in another language, give its `Boot` that `locale` |
| `hreflang` links | `useHead(page.head)` writes them |

```vue file=src/components/LanguageSwitch.vue
<script setup lang="ts">
import type { VitrantLanguageVersion } from '@vitrant/vue'
import { useBoot } from '../vitrant/composables.ts'

defineProps<{ versions: readonly VitrantLanguageVersion[] }>()
const boot = useBoot()
const names = new Intl.DisplayNames([boot.locale], { type: 'language' })
</script>

<template>
  <nav v-if="versions.length > 1" aria-label="Language" class="languages">
    <ul>
      <li v-for="version in versions" :key="version.locale">
        <a
          :href="version.href"
          :hreflang="version.locale"
          :aria-current="version.locale === boot.locale ? 'true' : undefined"
        >
          {{ names.of(version.locale) }}
        </a>
      </li>
    </ul>
  </nav>
</template>
```

A page without a translation lists only the languages in which it is published, so the switch hides when one is left.

The languages and countries of the site decide every format. Never write a fixed locale, currency, or time zone into your code. Format with `Intl` and the language of the page. A time takes `localeTimeZone(useVitrantSite(), locale)`, and a day without a time takes `timeZone: 'UTC'`. Money takes `currencyOfLocale(useVitrantSite(), locale)` of `@vitrant/vue`. It returns nothing on a Global page. Then take the currency from a field of the block, or write the number alone. See [core/delivery/languages-countries.md](core/delivery/languages-countries.md#dates-numbers-and-zones).

The samples of this file write their own words, such as `Leave preview`, `Search`, and `Send`, in English to stay short. English is an example. Put each of these words into one module with an entry for each language of the site, as [The words your own code writes](./core/delivery/languages-countries.md#the-words-your-own-code-writes) shows. Call it with `useBoot().locale` and `useVitrantSite().defaultLocale`. These words are the only place where your project lists languages.

Language parameters in place of path prefixes, and country domains, go through the same helpers of `@vitrant/vue/server`. They were not run with this server. Check them with the table of [Verify your frontend](#verify-your-frontend) before you rely on them.

Verify, with English (default) and German as an example: publish a page in both, then `curl -s http://127.0.0.1:3000/de | grep -o '<html[^>]*>'` prints `lang="de"`, and the switch links `/` and `/de`. Do this with the languages of your site.

## Previews

Read this when drafts do not show, or when you change the preview notice.

A draft shows only in three places. A normal visit shows the published page, also with the preview cookie.

| Place | Address | How the server knows |
| --- | --- | --- |
| The **Preview** tab of the editor | `/<address>` in a frame | The cookie and the header `sec-fetch-dest: iframe` |
| A preview link | `/_vitrant/preview/<entry id>` | The cookie and the address |
| The site preview of a launch | `/_vitrant/site-preview/<address>` | The cookie and the address |

The way in is `/_vitrant/preview?token=...&to=...`. The server stores the token in the cookie `vitrant_preview` (`httpOnly`, 15 minutes) and redirects to `to`. **Share a preview link** and **Create link** in the admin give such an address.

The preview notice shows when a person sees a draft outside the admin.

Put the notice text in the same column as the page content, with the maximum width and the side padding of your page container. Only the background uses the full width. The rule `.preview-notice` in `src/styles.css` does this for the column of `main`. Change both rules together.

```vue file=src/components/PreviewNotice.vue
<script setup lang="ts">
import { describeDraftIssues } from '@vitrant/vue'
import { useVitrantPreviewState } from '../vitrant/composables.ts'

const preview = useVitrantPreviewState()
</script>

<template>
  <p v-if="preview.isPreview" role="status" class="preview-notice">
    Preview. This page shows changes that are not published.
    <span v-if="preview.launch">Launch: {{ preview.launch.name }}.</span>
    <span v-if="preview.viewedAs">Viewed as: {{ preview.viewedAs }}.</span>
    <a :href="preview.leaveUrl">Leave preview</a>
  </p>
  <p v-if="preview.issues.length > 0" role="alert" class="preview-notice">{{ describeDraftIssues(preview.issues) }}</p>
</template>
```

| `VitrantPreviewState` member | Meaning |
| --- | --- |
| `isPreview` | A draft, and not inside the admin |
| `leaveUrl` | The address of **Leave preview** |
| `issues` | Why the published page shows in place of the draft |
| `viewedAs` | The visitor that the editor chose with **View as** |
| `launch` | `{ name, changes }` of a launch preview |
| `sitePreview` | The page is part of a site preview |

| Case | Answer |
| --- | --- |
| The draft cannot render | The published page, with `issues` in the notice |
| An expired or unknown token on `/_vitrant/preview/<id>` | 403, 404, or 410 with `The preview link expired. Open the preview again from the admin.` |
| An expired token in the **Preview** tab | The published page, and the cookie is removed |
| `/_vitrant/preview` without `token` | 400 `The preview link carries no token.` |

A CDN in front of the server must not answer from its cache when a request has the cookie `vitrant_preview`, and must not cache `/_vitrant/`.

Verify:

1. Change a published page and do not publish it.
2. The **Preview** tab shows the change.
3. Create a preview link and open it in a private window. The page shows the change and the notice.
4. Choose **Leave preview**. The published page shows.

## Search, files, redirects, and the head

Read this when you write the other routes, the search page, or the head.

### The routes file

```ts file=server/routes.ts step
import type { IncomingMessage, ServerResponse } from 'node:http'
import { safeSitePath } from '@vitrant/vue'
import {
  ASSET_FILES_ROUTE,
  assetFileUpstreamOf,
  type createFileTableCache,
  type createTablesCache,
  deploymentOriginOf,
  FORM_BODY_LIMIT_BYTES,
  FORM_SUBMIT_PATH,
  formRelayOf,
  leavePreviewOf,
  previewExchangeOf,
  REVALIDATE_ROUTE,
  requestOriginOf,
  revalidatedLocalesOf,
  revalidatedPathsOf,
  SOURCE_UNAVAILABLE,
  searchRequestOf,
  sitemapOf,
  verifyRevalidateCall,
  WEBHOOK_HEADERS,
} from '@vitrant/vue/server'
import { header, previewCookie, proxyFile, readBody, requestHeaders, send, sendJson, sendText } from './http.ts'
import type { VitrantServer } from './settings.ts'

export interface Caches {
  readonly tables: ReturnType<typeof createTablesCache>
  readonly files: ReturnType<typeof createFileTableCache>
}

const REVALIDATE_BODY_LIMIT_BYTES = 256 * 1024

function previewExchange(vitrant: VitrantServer, url: URL, request: IncomingMessage, response: ServerResponse): void {
  const answer = previewExchangeOf({
    url: url.href,
    forwardedProto: vitrant.trustProxy ? header(request, 'x-forwarded-proto') : null,
    basePath: '',
    safeSitePath,
  })
  if (!answer.ok) {
    sendText(response, answer.status, answer.message)
    return
  }
  send(response, answer.status, {
    location: answer.location,
    'set-cookie': previewCookie(answer.token, answer.maxAge, answer.secure),
    'cache-control': 'no-store',
    'referrer-policy': 'no-referrer',
  })
}

function leavePreview(vitrant: VitrantServer, url: URL, request: IncomingMessage, response: ServerResponse): void {
  const answer = leavePreviewOf({ url: url.href, basePath: '', safeSitePath })
  send(response, answer.status, {
    location: answer.location,
    'set-cookie': previewCookie('', 0, vitrant.trustProxy && header(request, 'x-forwarded-proto') === 'https'),
    'cache-control': 'no-store',
  })
}

async function revalidate(vitrant: VitrantServer, caches: Caches, request: IncomingMessage, response: ServerResponse): Promise<void> {
  if (request.method !== 'POST') {
    sendText(response, 405, 'Send a POST.')
    return
  }
  const body = await readBody(request, REVALIDATE_BODY_LIMIT_BYTES)
  if (body === undefined) {
    sendText(response, 413, 'The call is too large.')
    return
  }
  const verdict = verifyRevalidateCall(
    {
      body,
      timestamp: header(request, WEBHOOK_HEADERS.timestamp),
      signature: header(request, WEBHOOK_HEADERS.signature),
      secret: vitrant.webhookSecret,
    },
    new Date(),
  )
  if (!verdict.ok) {
    sendText(response, verdict.status, verdict.reason)
    return
  }
  if (verdict.request.siteId !== undefined && verdict.request.siteId !== vitrant.site.siteId) {
    sendJson(response, 200, { ok: true, event: verdict.request.event, paths: [], locales: [] })
    return
  }
  const paths = revalidatedPathsOf(vitrant.site, verdict.request.paths)
  const locales = revalidatedLocalesOf(vitrant.site, verdict.request)
  caches.tables.clear(locales)
  caches.files.clear(locales)
  console.log(`[vitrant] Revalidated ${locales.join(', ')} after ${verdict.request.event}.`)
  sendJson(response, 200, { ok: true, event: verdict.request.event, paths, locales })
}

async function search(vitrant: VitrantServer, url: URL, response: ServerResponse): Promise<void> {
  const asked = searchRequestOf(url.searchParams, vitrant.site)
  if (!asked.ok) {
    sendText(response, asked.status, asked.message)
    return
  }
  if ('answer' in asked) {
    sendJson(response, 200, asked.answer)
    return
  }
  try {
    sendJson(response, 200, await vitrant.source.search(asked.request))
  } catch {
    sendText(response, SOURCE_UNAVAILABLE.status, SOURCE_UNAVAILABLE.message, SOURCE_UNAVAILABLE.headers)
  }
}

async function form(vitrant: VitrantServer, request: IncomingMessage, response: ServerResponse): Promise<void> {
  if (request.method !== 'POST') {
    sendText(response, 405, 'Send a POST.')
    return
  }
  const raw = await readBody(request, FORM_BODY_LIMIT_BYTES)
  const relay = formRelayOf({
    raw: raw ?? '',
    siteId: vitrant.site.siteId,
    declaredLength: header(request, 'content-length') ?? null,
  })
  if (!relay.ok) {
    sendJson(response, relay.status, { error: relay.error })
    return
  }
  const visitor = vitrant.trustProxy ? header(request, 'x-forwarded-for') : request.socket.remoteAddress
  const upstream = await fetch(`${vitrant.apiUrl}${FORM_SUBMIT_PATH}`, {
    method: 'POST',
    headers: { 'content-type': 'application/json', ...(visitor === undefined ? {} : { 'x-forwarded-for': visitor }) },
    body: relay.body,
  })
  const retryAfter = upstream.headers.get('retry-after')
  send(
    response,
    upstream.status,
    { 'content-type': 'application/json', 'cache-control': 'no-store', ...(retryAfter ? { 'retry-after': retryAfter } : {}) },
    await upstream.text(),
  )
}

async function assetFile(vitrant: VitrantServer, url: URL, request: IncomingMessage, response: ServerResponse): Promise<void> {
  const upstreamUrl = assetFileUpstreamOf(`${url.pathname}${url.search}`, vitrant.apiUrl)
  if (upstreamUrl === undefined) {
    sendText(response, 404, 'This address serves original files only.')
    return
  }
  const passed = ['content-type', 'content-disposition', 'cache-control', 'x-content-type-options']
  await proxyFile(request, response, upstreamUrl, {}, passed)
}

function originOf(vitrant: VitrantServer, request: IncomingMessage): string | undefined {
  return deploymentOriginOf(vitrant.site, requestOriginOf(requestHeaders(request), { trustProxy: vitrant.trustProxy }))
}

function xml(value: string): string {
  return value.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;')
}

async function sitemap(vitrant: VitrantServer, request: IncomingMessage, response: ServerResponse): Promise<void> {
  const entries = await sitemapOf(
    vitrant.source,
    { ...vitrant.site, notFoundPath: vitrant.requestSite.notFoundPath },
    originOf(vitrant, request),
    '',
  )
  const urls = entries.map((entry) => {
    const alternates = entry.alternates
      .map((link) => `<xhtml:link rel="alternate" hreflang="${xml(link.hreflang)}" href="${xml(link.href)}"/>`)
      .join('')
    const modified = entry.lastModified === undefined ? '' : `<lastmod>${xml(entry.lastModified)}</lastmod>`
    return `<url><loc>${xml(entry.loc)}</loc>${modified}${alternates}</url>`
  })
  send(
    response,
    200,
    { 'content-type': 'application/xml; charset=utf-8', 'cache-control': 'public, max-age=300' },
    `<?xml version="1.0" encoding="UTF-8"?>\n<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9" xmlns:xhtml="http://www.w3.org/1999/xhtml">${urls.join('')}</urlset>\n`,
  )
}

function robots(vitrant: VitrantServer, request: IncomingMessage, response: ServerResponse): void {
  const origin = originOf(vitrant, request)
  const lines = ['User-agent: *', 'Disallow: /_vitrant/preview', 'Disallow: /_vitrant/edit']
  if (origin !== undefined) {
    lines.push(`Sitemap: ${origin}/sitemap.xml`)
  }
  send(response, 200, { 'content-type': 'text/plain; charset=utf-8' }, `${lines.join('\n')}\n`)
}

/**
 * Answers the routes of the integration that render no page. Returns false for every other address.
 */
export async function answerRoute(
  vitrant: VitrantServer,
  caches: Caches,
  url: URL,
  request: IncomingMessage,
  response: ServerResponse,
): Promise<boolean> {
  const path = url.pathname
  if (path === '/_vitrant/preview') {
    previewExchange(vitrant, url, request, response)
  } else if (path === '/_vitrant/leave-preview') {
    leavePreview(vitrant, url, request, response)
  } else if (path === REVALIDATE_ROUTE) {
    await revalidate(vitrant, caches, request, response)
  } else if (path === '/_vitrant/search') {
    await search(vitrant, url, response)
  } else if (path === '/_vitrant/forms') {
    await form(vitrant, request, response)
  } else if (path.startsWith(`${ASSET_FILES_ROUTE}/`)) {
    await assetFile(vitrant, url, request, response)
  } else if (path === '/sitemap.xml') {
    await sitemap(vitrant, request, response)
  } else if (path === '/robots.txt') {
    robots(vitrant, request, response)
  } else {
    return false
  }
  return true
}
```

- Never pass `request.url` to `previewExchangeOf` or `leavePreviewOf`. They need an absolute address, such as `url.href`.
- Always keep the query of an asset address when you forward it. It holds the signature.
- Always escape values that you write into XML, as `sitemap()` does.
- Leave pages that are hidden from search engines out of `entries` yourself, because `sitemapOf()` lists them and an entry holds no robots value. Filter by `path` for pages that you know, or use `indexableEntries(vitrant.source, entries)` of [core/delivery/pages.md](core/delivery/pages.md#the-sitemap) to follow the **Robots** field.

### Site search

The results page is yours. The server renders it when the address is `search.resultsPath` and no content has that path. The browser then asks `/_vitrant/search`, also when the address already has `?q=`.

```vue file=src/views/SearchPage.vue
<script setup lang="ts">
import { useHead } from '@unhead/vue'
import { type SiteSearchAnswer, sitePathUrl } from '@vitrant/vue'
import { onMounted, ref } from 'vue'
import SiteShell from '../components/SiteShell.vue'
import { useBoot } from '../vitrant/composables.ts'

const boot = useBoot()
const text = ref(new URLSearchParams(boot.url.split('?')[1]).get('q') ?? '')
const answer = ref<SiteSearchAnswer>()
const failed = ref(false)
useHead({ title: 'Search', htmlAttrs: { lang: boot.locale }, meta: [{ name: 'robots', content: 'noindex,follow' }] })

async function run(): Promise<void> {
  failed.value = false
  answer.value = undefined
  if (text.value.trim() === '') {
    return
  }
  const query = new URLSearchParams({ q: text.value.trim(), locale: boot.locale })
  const response = await fetch(`/_vitrant/search?${query}`)
  if (!response.ok) {
    failed.value = true
    return
  }
  const result = (await response.json()) as SiteSearchAnswer
  failed.value = !result.available
  answer.value = result.available ? result : undefined
}

onMounted(run)
</script>

<template>
  <SiteShell>
    <main>
      <h1>Search</h1>
      <form role="search" method="get" @submit.prevent="run">
        <label>Search the site
          <input v-model="text" type="search" name="q">
        </label>
        <button type="submit">Search</button>
      </form>
      <p v-if="failed" role="alert">Search is not available now.</p>
      <ul v-else-if="answer">
        <li v-for="hit in answer.hits" :key="hit.path">
          <a :href="sitePathUrl(boot.site, boot.locale, hit.path)">
            {{ hit.title }}
          </a>
        </li>
        <li v-if="answer.hits.length === 0">Nothing found.</li>
      </ul>
    </main>
  </SiteShell>
</template>
```

| Case | The page shows |
| --- | --- |
| An empty query | No list |
| No hit | `Nothing found.` |
| `available: false`, or the route does not answer | `Search is not available now.` |

An available answer has `hits`: `{ path, title, summary?, score }[]`. A hit path is a content path, so build the link with `sitePathUrl`. For the reasons of an unavailable answer, see [core/delivery/head-and-search.md](core/delivery/head-and-search.md#site-search).

### Redirects, files, and not found

| Request | What happens |
| --- | --- |
| A stored redirect of the site | The decision answers its status and target |
| A page that moved | 301 to the new address |
| `/About` or `/about/` | 301 to `/about` |
| A file route with inline delivery | The server streams the file, with `content-disposition` |
| A file route with download delivery | 302 to `/_vitrant/assets/<id>/file?...`, which sends the file as an attachment |
| An unknown address | 404 with the entry at `notFoundPath` |
| An unknown address without that entry | 404 with the heading `Page not found` |

The error view of [The page view](#the-page-view) gives a way on: a link to the home page, and to the search results page when the site has search, see [core/editing.md](core/editing.md#look-and-layout). Keep both links in your design.

### The head

`useHead(page.head)` of `@unhead/vue` writes the head from the page state. The server renders it with `renderSSRHead`. `createHead({ disableDefaults: true })` keeps the head free of tags that `index.html` has already. The search and error views set their own `robots` tag. For the values, read [core/delivery/head-and-search.md](core/delivery/head-and-search.md#the-head-of-a-page).

The canonical and alternate links need an origin. Set **Site address** on the site. Use `VITRANT_SITE_URL` only for a staging or local host.

Verify:

| Command | Expected |
| --- | --- |
| `curl -s http://127.0.0.1:3000/sitemap.xml` | Every published page |
| `curl -s "http://127.0.0.1:3000/_vitrant/search?q=<word>&locale=<language>"` | A JSON answer with hits |
| `curl -sI http://127.0.0.1:3000/<file address>` | 200 with `content-disposition`, or 302 |

## Record sources

Read this when an editor must pick a record of your own system, for example a product, in a `record` field. The page shows the current values of the record on each request, and no publish is needed when they change. [core/delivery/records.md](core/delivery/records.md#record-sources) holds the model. The server is your own, so you wire the parts.

Do the steps in this order.

1. Write the sources file, `server/sources.ts`. Each export is a source, and the export name is its id.

```ts file=server/sources.ts step
import { defineSource } from '@vitrant/vue/server'
// ... your own product store with findProducts and loadProducts
export const products = defineSource<{ name: string; price: { amount: number; currency: string } }>({
  label: { one: 'product', other: 'products' },
  search: (text, context) => findProducts(text, context.limit),
  get: (ids) => ({ items: loadProducts(ids) }),
})
```

The gap comment stands for your own product store. `findProducts` and `loadProducts` read it. Do not copy it.

`search` returns `{ id, title, subtitle?, image? }` rows for the picker. `get` returns `{ items }`, an object that holds the values of each id it knows. An id it does not know is left out. Add `maxAge` (whole seconds) to the answer of `get` when a page may keep its values only for that time. Add `previews`, a map of id to `{ title, subtitle?, image? }`, so a picked record shows its picture and second line in the admin after a reload. The render of a page ignores `previews`.

2. Read the sources and the secret once, in `loadVitrant()` of `server/settings.ts`. Add `sources`, `extension`, and `recordDeadlineMs` to `VitrantServer`. Without a secret, never call `extensionHandler()`. Answer 404 with no body and `cache-control: no-store` to every request at `/_vitrant/extension` and below, and write one line to the log, once for the process, that names `VITRANT_EXTENSION_SECRET`. `name` is the name of your frontend in the admin. `my-site` is an example.

```ts file=server/settings.ts step
import { extensionHandler, extensionSecretOf, recordDeadlineOf, recordSourcesOf } from '@vitrant/vue/server'
import * as exported from './sources.ts'

const sources = recordSourcesOf(exported, (line) => console.warn(`[vitrant] ${line}`))
const extension = extensionHandler({ sources, secret: extensionSecretOf(env) ?? crypto.randomUUID(), name: 'my-site' })
const recordDeadlineMs = recordDeadlineOf(undefined, 'recordDeadlineMs')
```

3. Answer the endpoint in `server/routes.ts`. In `answerRoute()`, test `path === '/_vitrant/extension'` and `path.startsWith('/_vitrant/extension/')` before the other routes. Turn the Node request into a Web `Request`, call `vitrant.extension`, and send its answer as it is.

```ts file=server/routes.ts step
async function extension(vitrant: VitrantServer, url: URL, request: IncomingMessage, response: ServerResponse): Promise<void> {
  const body = request.method === 'POST' ? await readBody(request, 262_144) : undefined
  if (request.method === 'POST' && body === undefined) {
    sendText(response, 413, 'The call is too large.')
    return
  }
  const headers = new Headers(
    Object.entries(request.headers).flatMap(([name, value]) =>
      value === undefined ? [] : [[name, [value].flat().join(', ')] as [string, string]],
    ),
  )
  const answer = await vitrant.extension(
    new Request(url, { method: request.method ?? 'GET', headers, ...(body === undefined ? {} : { body }) }),
  )
  send(response, answer.status, Object.fromEntries(answer.headers), await answer.text())
}
```

The route answers `GET /_vitrant/extension` and `POST /_vitrant/extension/record-source/search` and `.../get`.

4. Run the record step in `server/content.ts`, after `decide()`, in `pageContent()` and in `entryContent()`. Together they read the published page, the draft, the site preview, and the entry preview.

```ts file=server/content.ts step
import { cacheControlWithin, snapshotRecordStepOf } from '@vitrant/vue/server'

async function withRecords(vitrant: VitrantServer, content: PageContent): Promise<PageContent> {
  const snapshot = content.resolution.snapshot
  if (snapshot === undefined) {
    return content
  }
  const step = await snapshotRecordStepOf(snapshot, vitrant.sources, { deadlineMs: vitrant.recordDeadlineMs })
  const control = content.headers['cache-control']
  return {
    ...content,
    resolution: { ...content.resolution, snapshot: step.snapshot },
    headers:
      step.validForSeconds === undefined || control === undefined
        ? content.headers
        : { ...content.headers, 'cache-control': cacheControlWithin(control, step.validForSeconds) },
  }
}
```

Wrap the result of `decide()` with `await withRecords(vitrant, ...)` in both functions, before `pageStateOf()` reads the snapshot. When `step.validForSeconds` is set, `cacheControlWithin()` caps `s-maxage` and `stale-while-revalidate` to it, and 0 gives `no-store`. A page with no `record` place passes as it is. A project with no source gets `null` for every record.

5. In production, open Settings, under Extensions, and connect the address `<your site>/_vitrant/extension`. Vitrant makes the signing secret and shows it once. Set it as `VITRANT_EXTENSION_SECRET` in the environment of the server, and restart the server.
6. In development, make a development key in Settings, under Extensions. Start your server with `VITRANT_EXTENSION_SECRET` set to any text, and run `vitrant-extension dev` from `@vitrant/devkit` with the same variable in its shell. `--target` is the address of the route on your dev server. The command signs each call as Vitrant does.

```bash
export VITRANT_DEVELOPMENT_KEY=vxd_...
export VITRANT_EXTENSION_SECRET=<any text>
npx vitrant-extension dev --api http://localhost:4400 --target http://localhost:3000/_vitrant/extension
```

The sources show in Settings, under Extensions. A restart of your server is read again within 2 seconds. `vitrant-extension check <address>` tests the endpoint against contract 1.
7. Add a `record` field to a block schema with `source: 'products'`. The value of the prop is `RecordValue<T> | null`. Show your own text for `null`: a record that is late (more than `recordDeadlineMs`, 2000 by default), fails, or is gone gives `null`.
8. Format money and dates with the language and the country of the site, not with a fixed language or currency.
9. In the editor, the prop holds the stored value `{ source, id, label }` until the values arrive, and keeps it when a source fails. Read `values` only when it is there, and show `label` until then.

A page with a record field must render for each request, or follow a cache window. A cache in front of the server keeps the page for its own window, also when a source gives a shorter `maxAge`. A webhook that lists `site.records-changed` drops the cached render of each page that shows a changed record. See [The publish webhook](#the-publish-webhook).

## Form destinations

Read this when a form must send its submissions to code of your own frontend, for example to save a reservation in your own system. Your frontend is an extension already when it serves record sources, and it serves form destinations from the same sources file, at the same endpoint, with the same secret. [core/delivery/records.md](core/delivery/records.md#a-form-destination-of-the-frontend) holds the model.

Do the steps in this order.

1. Export a form destination from the sources file, `server/sources.ts`, beside the sources. The export name is its id. The id uses lowercase letters, digits, `-`, and `.`.

```ts file=server/sources.ts step
import { defineFormDestination } from '@vitrant/vue/server'

export const reservation = defineFormDestination({
  label: 'Reservation',
  submit: async (values, context) => {
    if (context.test) {
      return { message: 'Test received.' }
    }
    return saveReservation(values, context)
  },
})
```

`saveReservation` stands for your own storage. Do not copy it.

2. Read the destinations in `loadVitrant()` of `server/settings.ts`, from the same exports as the sources, and pass them to `extensionHandler()`. Add nothing to `server/routes.ts`, because the route already passes every path below `/_vitrant/extension/`.

```ts file=server/settings.ts step
import { extensionHandler, formDestinationsOf } from '@vitrant/vue/server'

const formDestinations = formDestinationsOf(exported, (line) => console.warn(`[vitrant] ${line}`))
const extension = extensionHandler({ sources, formDestinations, secret: extensionSecretOf(env) ?? crypto.randomUUID(), name: 'my-site' })
```

3. Connect the frontend as for record sources, steps 5 and 6 of [Record sources](#record-sources). The development connection of `vitrant-extension dev` passes a submission to `POST <target>/form-destination/submit`, and `vitrant-extension check` calls each destination once with `test: true`.
4. In the admin, open **Settings**, **Forms**, add a destination of the kind **Extension**, and pick the frontend and the form destination. The label of the destination shows in the list. **Send test** calls `submit` with `context.test` set to `true`.

What `submit` does:

- `values` holds what the visitor typed, by field name: a text, or `true` or `false` for a checkbox. `context` is `{ siteId, locale, country?, destination, form: { id, name }, entry, path?, submittedAt, test, fields }`.
- It returns `{ message }` to show a sentence to the visitor, or nothing. Both count as sent. `message` is plain text of at most 300 characters, in the language of the page. A longer one is cut.
- It returns `{ refusal }` to refuse, with a sentence that a visitor can act on. The visitor sees it in place of the failure sentence of the form block.
- Vitrant waits 10 seconds for the answer. After that the visitor sees the failure sentence, and nothing is sent again.
- A call with `context.test` set to `true` comes from **Send test** or from `vitrant-extension check`. Store nothing, send nothing, and act on nothing for it.
- Write no value of the visitor in a log, and none in the text of an error.
- A `submit` that throws gives the visitor the failure sentence, and the text of the error never leaves the process.

A host that serves no server code has no endpoint and no form destination. A site manager then uses a webhook destination or a standalone extension.

## Delivery modes and caching

Read this when you set cache headers, the webhook, or a CDN.

This server renders every request. The manifest script declares `server-rendered` as supported and the other modes as served by it. An editor who chooses another mode for a page still gets a server-rendered page.

The server keeps two things in memory for `revalidateSeconds` (60 seconds in the example): the table of published paths and redirects, and the table of file routes. Page content, menus, and settings are read on every request.

A published page answers with headers of this form:

```text
cache-control: public, max-age=0, must-revalidate, s-maxage=60, stale-while-revalidate=60
content-language: en
surrogate-key: <tags>
cache-tag: <tags>
```

So a browser asks again each time, and a shared cache may keep the page for 60 seconds. If you have a CDN, you can purge it by these tags in `revalidate()` of `server/routes.ts`. The example only clears its own tables.

### The publish webhook

1. Open **Webhooks** in the settings of the site and choose **Add webhook**.
2. Enter `https://<your-site>/_vitrant/revalidate`.
3. Choose `entry.published`, `entry.unpublished`, `site.languages-changed`, `site.redirects-changed`, and `site.republished`. Add `site.records-changed` when the server serves record sources.
4. Copy the secret. The admin shows it once. Set it as `VITRANT_WEBHOOK_SECRET` and restart the server.
5. Choose **Send test**.

A secret with fewer than 16 characters works, and the server warns at start. Use the secret of the admin, which is long and random.

Vitrant sends only to public addresses. For a local frontend, the operator sets `VITRANT_WEBHOOK_ALLOW_TARGETS` on Vitrant to its exact origin. For the delivery log, see [core/delivery/modes-and-caching.md](core/delivery/modes-and-caching.md#set-up-the-webhook).

With more than one server process, one webhook call clears the tables of one process. The others follow after `revalidateSeconds`.

Verify: publish a new page, then request its address. It answers 200 within `revalidateSeconds`, at once for the process that got the call, and the server log shows `[vitrant] Revalidated en after entry.published.`

## Rules about the visitor

Read this when editors show different content by country, language, device, campaign, or segment, or run experiments.

The server decides before it renders, with `visitorPageOf` in `server/content.ts`. The browser receives only the chosen content. For the signals and the editor controls, read [core/delivery/visitor-rules.md](core/delivery/visitor-rules.md#rules-about-the-visitor).

| Setting | Effect |
| --- | --- |
| `VITRANT_ASSIGNMENT_SECRET` | Without it every visitor sees the first part of each experiment, and no cookie is set |
| The consent of the visitor | Without a yes the visitor sees the first part and gets no experiment cookie |
| `VITRANT_COUNTRY_HEADER`, `VITRANT_SEGMENTS_HEADER` | Without them there is no country and no segment signal |
| `VITRANT_TRUST_PROXY` or `VITRANT_TRUST_SIGNAL_HEADERS` | Without one of them the two headers are ignored |

The headers of such a page come from `visitorPageOf`. Send them as they are. They stop a shared cache from giving one visitor the page of another.

In a preview the server shows the content for no particular visitor, or the one of **View as**.

Verify: add a rule on a block, publish, and request the page with and without the signal. For a country rule, send your header: `curl -s -H "x-country: at" http://127.0.0.1:3000/`. The server needs `VITRANT_COUNTRY_HEADER=x-country` and `VITRANT_TRUST_SIGNAL_HEADERS=true`.

### Consent for experiments

A visitor goes into a part only with consent, and the default is no. Build all four steps. Ask the user for the look and the words of the banner, or for the consent tool that the site has. The cookie `site_consent` with the value `yes` is an example.

1. The store. Save the module of [core/delivery/visitor-rules.md](core/delivery/visitor-rules.md#consent) as `src/vitrant/consent.ts`. Import `createSessionConsent` and `VitrantConsentHook` from `@vitrant/vue` in it.
2. The banner. It has no look of its own. `App.vue` draws it. Give it words in the language of the page. Save as `src/vitrant/CookieBanner.vue`:

```vue file=src/vitrant/CookieBanner.vue
<script setup lang="ts">
import { onMounted, ref } from 'vue'
import { asksForConsent, storeConsent } from './consent.ts'

defineProps<{ question: string; yes: string; no: string }>()
const shown = ref(false)
onMounted(() => {
  shown.value = asksForConsent()
})

/**
 * Stores the answer of the visitor and closes the banner.
 */
function answer(given: boolean): void {
  storeConsent(given)
  shown.value = false
}
</script>

<template>
  <aside v-if="shown">
    <p>{{ question }}</p>
    <button type="button" @click="answer(true)">{{ yes }}</button>
    <button type="button" @click="answer(false)">{{ no }}</button>
  </aside>
</template>
```

3. The server. `consent` in the `assignment` object of `decide()` in `server/content.ts` returns `true` only for a visitor whose cookie holds yes.
4. The embeds. `App.vue` calls `provideVitrantConsent(createLinkedConsent())`. Without this line each embed still asks on its own.

Check: load a page with an experiment in a private window. No `vitrant_assignment` cookie is set. Choose yes in the banner and load the page again: the cookie is set.

## Several sites

Read this when one project serves more than one site.

This server serves one site. Run one deployment for each site, each with its own `VITRANT_SITE_ID`, `VITRANT_WEBHOOK_SECRET`, and webhook. The sites must use the same `frontendId`. Run `npm run manifest:push` for each site, because the manifest holds the languages of the site.

One process for several sites needs a lookup from the host to the site, and separate tables for each site. This file does not give that code. See [core/integration.md](core/integration.md#several-sites-in-one-deployment).

Verify: each deployment answers the home page of its own site.

## Build, manifest, and CI checks

Read this when you set up the build or continuous integration.

The manifest describes your blocks, templates, and delivery support to Vitrant. See [core/content-model.md](core/content-model.md#the-manifest). The command `vitrant-schema collect` declares no languages and no request rules, so the project has a script. To write TypeScript types of your blocks, call `generateManifestTypes(manifest, { contentModelImport: '@vitrant/vue' })` of `@vitrant/devkit`. Without this option the written file imports `@vitrant/core`, which your project does not install by itself.

```ts file=scripts/manifest.ts
import { mkdir, writeFile } from 'node:fs/promises'
import { fileURLToPath } from 'node:url'
import {
  buildFrontendManifest,
  discoverFrontend,
  formatLintReport,
  lintBlocks,
  lintManifest,
  manifestContentHash,
  pushManifest,
} from '@vitrant/devkit'
import { frontendDeclarationOf, withRequestRules, withSiteLanguages } from '@vitrant/vue'
import config from '../vitrant.config.ts'

const root = new URL('..', import.meta.url)
const path = (name: string): string => fileURLToPath(new URL(name, root))
const apiUrl = process.env['VITRANT_API_URL'] ?? 'http://127.0.0.1:4400'

const options = await withSiteLanguages(
  config,
  {
    mode: 'must',
    variablePrefix: 'VITRANT_',
    basePath: { setting: 'the base path of this server', value: '', development: !process.argv.includes('--push') },
  },
  process.env,
  (note) => console.log(note.text),
)
const discovered = await discoverFrontend([path('src/blocks'), path('src/templates')], { componentSuffixes: ['.vue'] })
const declaration = frontendDeclarationOf(
  {
    ...options,
    deliverySupport: {
      prerendered: { support: 'unsupported', servedAs: 'server-rendered' },
      'on-demand': { support: 'unsupported', servedAs: 'server-rendered' },
      'server-rendered': { support: 'full' },
    },
  },
  process.env,
)
const built = buildFrontendManifest({
  frontendId: options.frontendId,
  deploymentId: 'pending',
  discovered,
  frontend: withRequestRules(declaration, { resolves: true, assignsArms: true }),
})
const manifest = { ...built, deploymentId: process.env['VITRANT_DEPLOYMENT_ID'] || `web-${manifestContentHash(built)}` }

const lint = lintManifest(manifest)
if (lint.findings.length > 0) {
  console.log(formatLintReport(lint))
}
if (lintBlocks(lint)) {
  throw new Error('The manifest has lint errors. Fix the schemas named above.')
}

await mkdir(path('src/generated'), { recursive: true })
await writeFile(path('src/generated/manifest.json'), `${JSON.stringify(manifest, null, 2)}\n`)
console.log(`Manifest ${manifest.deploymentId}: ${discovered.blocks.length} blocks, ${discovered.templates.length} templates.`)

if (process.argv.includes('--push')) {
  const token = process.env['VITRANT_MANIFEST_TOKEN']
  if (!token) {
    throw new Error('Set VITRANT_MANIFEST_TOKEN to push the manifest.')
  }
  await pushManifest(apiUrl, token, manifest, { activate: true })
  console.log(`Manifest ${manifest.deploymentId} is active in ${apiUrl}.`)
}
```

| Command | Does | Needs the API |
| --- | --- | --- |
| `npm run manifest` | Reads the schemas, lints them, writes `src/generated/manifest.json` | For the languages |
| `npm run manifest:push` | The same, then pushes and activates the manifest | Yes |
| `npm run typecheck` | Checks the types | No |
| `npm run build` | Builds the client and the server | No |

Run them in this order: `manifest`, `typecheck`, `build`. The build and the type check import the manifest file. The manifest script and the server stop when they cannot read the languages of the site. To run CI without the API, name `locales`, `defaultLocale`, and `localePrefix` in `vitrant.config.ts`, with the values of the site.

A push can be refused when the new schemas would break stored content. The message lists the reasons, and the previous manifest stays active. See [core/content-model.md](core/content-model.md#the-promotion-gate).

For checks of the served HTML, copy `scripts/check-pages.ts` from [core/integration.md](core/integration.md#markup-rules-and-how-to-check-them). Run it against a running server:

```bash
FRONTEND_URL=http://127.0.0.1:3000 CHECK_PATHS=/,/about CHECK_LOCALE=en node scripts/check-pages.ts
FRONTEND_URL=http://127.0.0.1:3000 CHECK_PATHS=/de,/de/about CHECK_LOCALE=de node scripts/check-pages.ts
```

English (`en`) as the default and German (`de`) are examples. Run it once for each language of your site.

No output and exit code 0 mean that the pages pass. Do not list an address that answers 404, because a 404 page has no canonical link.

## Deploy

Read this when you put the site on a server.

The server needs Node 24.24.0 or later. Besides the installed packages it reads `vitrant.config.ts`, `server/`, `dist/`, and `src/generated/manifest.json`. Copy the project without `.env` and `node_modules`, and install and build on the server or in your image. Keep `package-lock.json` in the copy.

1. Set `VITRANT_API_URL`, `VITRANT_SITE_ID`, `VITRANT_MANIFEST_TOKEN`, `VITRANT_ADMIN_ORIGINS`, `VITRANT_WEBHOOK_SECRET`, and, behind a proxy, `VITRANT_TRUST_PROXY=true`.
2. Run `npm ci`, `npm run manifest`, and `npm run build`.
3. Start the new server with `npm start`.
4. Run `npm run manifest:push` when the new server answers.
5. Send traffic to it.

Push after the new version answers, so the editor never offers a block that the running site cannot draw. `npm run manifest:push` writes the same file again, so run it on the same sources as the build.

| Rule | Reason |
| --- | --- |
| Always serve the site over HTTPS | The preview cookie in the admin needs `Secure` and `SameSite=None` |
| Always set `VITRANT_ADMIN_ORIGINS` to the real admin origin | The edit frame is blocked otherwise |
| Always set `VITRANT_ASSET_BASE_URL` when the API address is internal | The browser loads images from that base |
| Never cache `/_vitrant/` or requests with `vitrant_preview` in a CDN | Drafts would reach visitors |

After the deploy, set **Frontend URL** of the site to the public address.

This server serves a site at the root of its origin. Keep the Vitrant field **Path after the domain** on the card **Site address** empty. When it is set, `npm run manifest:push` stops and `npm run manifest` warns.

## Verify your frontend

Read this when you think the frontend is done.

Run the commands, then do the admin steps. See also [core/editing.md](core/editing.md#verify-your-frontend).

| Command | Expect |
| --- | --- |
| `npm run manifest` | No lint error. Read each warning |
| `npm run typecheck` | No error |
| `npm run build` | No error |
| `curl -s http://127.0.0.1:3000/ \| grep -c data-vitrant-` | `0` |
| `curl -sI http://127.0.0.1:3000/_vitrant/edit` | A `content-security-policy` with `frame-ancestors` and your admin origin |
| `curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:3000/no-such-page` | `404`, with your 404 entry |
| `curl -s http://127.0.0.1:3000/sitemap.xml` | Every published page |
| `node scripts/check-pages.ts` with the variables of [Build, manifest, and CI checks](#build-manifest-and-ci-checks) | No output |

Open the browser console on a published page and on a page of `npm run dev`. It shows no hydration warning.

For every block, on a test page:

- [ ] The palette shows label, description, and category.
- [ ] A new block shows something to click, also with all fields empty.
- [ ] Every visible text can be typed on the canvas, or is clearly a field of the panel.
- [ ] Every image and link can be changed.
- [ ] Every slot accepts a block when empty, and works with one item and with the maximum.
- [ ] Drag a block and a slot item to a new place. The layout stays correct.
- [ ] The context menu of a block offers **Duplicate** and **Delete**, and both work.
- [ ] A very long word and a very long text do not break the layout.
- [ ] No word breaks inside a heading, button, label, or menu link at any width from 360 px to 1920 px. Use no `word-break: break-all` and no `overflow-wrap: anywhere` on them. Set `hyphens: auto` only on body text in a language that needs it, with a `:lang()` selector such as `:lang(de)`. Never set it on a heading, button, label, or link. To check, read these texts at the test widths, and search your CSS for `break-all` and `anywhere`.

For the site:

- [ ] The menu and the settings can be edited on the canvas, and show after publish.
- [ ] The preview of a draft shows your notice, and **Leave preview** works.
- [ ] A rename of a page updates links after publish, and the old address redirects.
- [ ] Each language of the site has a menu, a settings entry, a 404 entry, and a working language switch.
- [ ] A language without words of your own shows the words of the default language. Dates, numbers, and currencies follow the language and the country of the page.
- [ ] Search finds a published page.
- [ ] A form sends, and shows errors next to the fields.
- [ ] An embed asks for consent first.
- [ ] A publish shows on the site without a restart.

Test at the widths 360, 390, 768, 1024, 1280, 1440, and 1920. Then check the layout as [Look and layout](core/editing.md#look-and-layout) says: each slot with each count up to its maximum, each table at 390 px, and the 404 page.

## Troubleshooting

Read this when a command, the server, the canvas, or a page fails.

### Messages

| Message | Cause | Fix |
| --- | --- | --- |
| `The languages of site "x" could not be read from the content API at <url>: ...` | The API is down, or the site is missing | Start the API, create the site, or name the languages in `vitrant.config.ts` |
| `The manifest has lint errors. Fix the schemas named above.` | A schema error | Read the report above the line |
| `Set VITRANT_MANIFEST_TOKEN to push the manifest.` | No token | Set it in `.env` |
| `The API refused the manifest with status <n>. ...` | Wrong token, or the gate found content that would break | Read the rest of the message |
| `The schema <file> has no component of the same name.` | A schema without its `.vue` file | Add or rename the component |
| `Schema files could not be loaded:` | A schema imports an alias, Vue, or a file without extension | Use relative imports with extensions |
| `ENOENT ... src/generated/manifest.json` at start | The manifest script did not run | Run `npm run manifest` |
| `This site is not available.` (503) | The API does not know the site | Check `VITRANT_SITE_ID`. The log names the site |
| `The content source cannot be reached. Try again in a few seconds.` (503) | The API does not answer | Start it, check `VITRANT_API_URL` |
| `The page could not be rendered.` (500) | An error in the server or a component | Read the server log |
| `No boot data is provided. Create the app with createVitrantApp.` | A composable of this project outside the app | Create the app with `createVitrantApp` |
| `No Vitrant block registry is provided. Install the adapter plugin or provide one.` | `App.vue` does not call `provideBlockRegistry` | Call it |
| `No Vitrant page is provided. ...` | `useVitrantPage()` outside `VitrantPageHost` | Call it in `EntryPage` or a child |
| `useAnnotate must be called inside a block component.` | Called elsewhere | Call it in the `setup` of a block |
| `VitrantSlot must be rendered inside a block component.` | `VitrantSlot` in a layout | Use it only in blocks |
| `[vitrant] An image of the block "x" asks for the widths W, which the API refuses with 400. ...` | A width outside `breakpoints` | Add it to the `breakpoints` of the schema |
| `The signature does not match.` (401, webhook log) | Wrong secret | Copy the secret again |
| `This site has no webhook secret, so it accepts no revalidation. Set VITRANT_WEBHOOK_SECRET to the secret of the webhook in the environment of the server, and start the server again.` (503) | No `VITRANT_WEBHOOK_SECRET` | Do what the message says |
| `Send a POST.` (405), `Send a GET.` (405) | A wrong method | Use the named method |
| `The call is too large.` (413) | A revalidation body above 256 KiB | None |
| `This address serves original files only.` (404) | A wrong asset address | Use the addresses of Vitrant |
| `The file of this address could not be fetched.` (502) | The API did not deliver the file | Check the API |

For the messages of the form relay and of other routes, see [core/integration.md](core/integration.md#messages-of-the-routes).

### Symptoms

| Symptom | Cause | Fix |
| --- | --- | --- |
| The canvas says **The page preview did not load** | The frontend is down, **Frontend URL** is wrong, or the admin origin is not allowed | Check all three, then restart the server. The server reads `VITRANT_ADMIN_ORIGINS` at start, so no build is necessary |
| A new block is not in the palette | The manifest was not pushed | Run `npm run manifest:push` |
| A change in `server/` has no effect | Node does not reload | Restart the server |
| A changed schema renders old data | The server read the manifest at start | Push, then restart. In production, build too |
| The **Preview** tab shows the published page on a real server | The cookie is not `Secure` | Use HTTPS and `VITRANT_TRUST_PROXY=true` |
| The **Edit photo** dialog says `The page does not mark this picture. This view cannot show where the picture sits on the page. Ask your developer to mark it.` | The element that shows the image field has no field annotation, so the page reports no frame for it | Add `annotate('image')`, with the key of the field, to the `img` with `v-bind`. See [A block with text, an image, and a link](#a-block-with-text-an-image-and-a-link). |
| Images load locally but not in production | The browser cannot reach the API address | Set `VITRANT_ASSET_BASE_URL` |
| `Sourcemap for ... points to missing source files` in `npm run dev` | The packages ship maps without sources | No action |
| A publish does not show | No webhook and the cache still holds the page, or a CDN | Connect the webhook, purge the CDN |
| The canonical link has no origin | No **Site address** | Set it in the admin, and restart |
| A draft does not show on a normal visit | By design | Use the preview |

## API reference

Read this when you need a signature or the meaning of a name that the samples import.

### Names that this project defines

| Name | File | Signature | Result |
| --- | --- | --- | --- |
| `createVitrantApp` | `src/app.ts` | `(boot: Boot, history: RouterHistory) => { app, router }` | The app with router and boot data |
| `render` | `src/entry-server.ts` | `(boot: Boot) => Promise<{ html, headTags, htmlAttrs }>` | The server HTML |
| `registry` | `src/vitrant/registry.ts` | `BlockRegistry` | Components by block type. Throws for a schema without component |
| `useBoot` | `src/vitrant/composables.ts` | `() => Boot` | Throws without boot data |
| `useVitrantSite` | | `() => VitrantPublicConfig` | Public site settings |
| `useVitrantMenus` | | `() => Boot['menus']` | Menus by key |
| `useVitrantSettings` | | `() => ComputedRef<SiteSettings>` | Settings values |
| `useVitrantPreviewState` | | `() => VitrantPreviewState` | Only below `VitrantPageHost` |
| `useFormSubmit` | | `(form: () => string) => (values: Readonly<Record<string, string \| boolean>>) => Promise<FormSubmitResult>` | Sends one submission |
| `useVitrantFormInput` | | `(key: string) => ComputedRef<FormInputValue \| undefined>` | Reads the `form-input` field `key` of the current block. Comes from `@vitrant/vue` |
| `loadVitrant` | `server/settings.ts` | `(env?) => Promise<VitrantServer>` | Options and content source. Throws when the languages or the manifest cannot be read |
| `pageContent`, `entryContent`, `menusFor`, `splitOf` | `server/content.ts` | See the file | Content of an address, of an entry preview, and the menus |
| `answerRoute` | `server/routes.ts` | `(vitrant, caches, url, request, response) => Promise<boolean>` | `false` when the address is a page |

### Package names and where they are described

Import the Vue names from `@vitrant/vue`. Never import from `@vitrant/vue/nuxt` in this setup. [nuxt/api-reference.md](nuxt/api-reference.md#api-reference) gives the signature of each component, composable, and type of the package. Its notes about auto-imports and `useVitrantSearch` apply to Nuxt only.

| Import path | Names in the samples | Described in |
| --- | --- | --- |
| `@vitrant/vue` | `VitrantSnapshotView`, `VitrantPageHost`, `VitrantEditView`, `VitrantSlot`, `VitrantRichText`, `VitrantTable`, `useVitrantPage`, `useAnnotate`, `useAnnotateSlot`, `useVitrantImage`, `useVitrantEmbed`, `createBlockRegistry`, `provideBlockRegistry`, `provideImageWidths`, `createImageWidthPolicy`, `describeDraftIssues`, `readFormValues`, `submitVitrantForm`, `useVitrantFormInput`, and types | [nuxt/api-reference.md](nuxt/api-reference.md#api-reference) |
| `@vitrant/vue` | Schema types, `isLinkRef`, `isResolvedListing`, `isEditMode`, `sitePathUrl`, `optionsOf`, `imageWidthTable`, `asSiteId`, `HONEYPOT_FIELD`, `FILE_KIND`, `FILE_TEMPLATE_FIELDS`, `FORM_INPUTS`, `formInputAttributes`, `formInputProblems`, `formDefinitionOf`, `FormInputValue`, `FormInputProblem`, `FormInputSetting` | [core/content-model.md](core/content-model.md) |
| `@vitrant/vue`, `@vitrant/vue/server` | The request, content, preview, search, form, file, and visitor helpers | [core/integration.md](core/integration.md), [core/delivery/sources.md](core/delivery/sources.md), [core/delivery/head-and-search.md](core/delivery/head-and-search.md), [core/delivery/forms.md](core/delivery/forms.md), [core/delivery/visitor-rules.md](core/delivery/visitor-rules.md) |
| `@vitrant/vue/server` | `defineSource`, `recordSourcesOf`, `extensionHandler`, `extensionSecretOf`, `recordDeadlineOf`, `snapshotRecordStepOf`, `cacheControlWithin` | [Record sources](#record-sources), [core/delivery/records.md](core/delivery/records.md#record-sources) |
| `@vitrant/vue` | `adminOriginsOf`, `frameAncestorsPolicy`, `safeSitePath` | [core/integration.md](core/integration.md) |
| `@vitrant/vue` | `createEditSession`, `createWindowTransport`, `parentOriginHint`, `describeSessionState`, `EDIT_PAGE_STYLES` | [core/integration.md](core/integration.md#the-edit-page) |
| `@vitrant/devkit` | `discoverFrontend`, `buildFrontendManifest`, `lintManifest`, `lintBlocks`, `formatLintReport`, `pushManifest` | [core/integration.md](core/integration.md#the-build-discover-collect-and-push) |

Use `@vitrant/vue` in code that runs in the browser. `@vitrant/vue/server` holds server code.

### Names that only this file describes

| Name | Import path | Signature | Meaning |
| --- | --- | --- | --- |
| `manifestContentHash` | `@vitrant/devkit` | `(manifest: unknown) => string` | A hash of the manifest without its deployment id. Two builds of the same schemas share it |
| `servedElsewhereOf` | `@vitrant/vue` | `(resolution: Pick<ResolveResponse, 'kind'>) => ResolveResponse` | The answer for a language that another origin of the site serves: only whether the path exists there |
| `RequestAnswer` | `@vitrant/vue` | A union with `kind`: `continue`, `rewrite`, `redirect`, `render`, `file`, `unavailable` | The result of `requestDecisionOf` |
| `DraftLookup` | `@vitrant/vue` | A union with `kind`: `page`, `not-found`, `render-failed`, `token-rejected`, `ended` | The result of `fetchDraft` |
| `RANGE_NOT_SATISFIABLE_STATUS` | `@vitrant/vue` | `416` | The status of a byte range outside the file. Send no body |
| `EditSession` | `@vitrant/vue` | `{ state, store, subscribe(listener), onState(listener), dispose(), ... }` | The result of `createEditSession`. `subscribe` gives the roots and the edit state, and returns a function that stops it |
| `SessionState` | `@vitrant/vue` | `{ handshake, edit, inline, ready }` | The value that `onState` gives. Pass it to `describeSessionState` |
