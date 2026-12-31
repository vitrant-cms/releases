# Build a React frontend with Vite

This file tells you how to build a React 19 frontend for Vitrant with Vite, React Router, and `@vitrant/react`, without Next. Read [core/overview.md](core/overview.md) first, because this file uses its words. No package holds an integration for this stack, so your project writes the server and the routes. [core/integration.md](core/integration.md) is the contract of these duties. This file does each duty with Vite and React Router. For a Next project, read [next/setup.md](next/setup.md) instead.

## Contents

- [What you build](#what-you-build)
- [What you build yourself](#what-you-build-yourself)
- [Requirements](#requirements)
- [Set up the project](#set-up-the-project)
- [Environment variables](#environment-variables)
- [The server and its routes](#the-server-and-its-routes)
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

Read this when you start, to choose the setup and to know its limits.

The result is one Node server. React Router renders the pages on this server. The browser hydrates them. The same server answers all routes below `/_vitrant/`, keeps the secrets, and sets the status and the cache headers.

```text
browser or admin
  -> server.ts            Node HTTP server, static build files, Vite in development
  -> server/app.ts        decides each request
       -> server/handlers.server.ts   routes below /_vitrant/
       -> React Router                pages and the edit page
            -> server/page.server.ts  reads Vitrant
            -> app/vitrant/*              draws the snapshot with @vitrant/react
```

The folder `app/` holds code of React Router. The folder `server/` holds code that runs only on the server.

```text
package.json
tsconfig.json
vite.config.ts
react-router.config.ts
server.ts
vitrant.config.ts
.env
scripts/vitrant.ts
scripts/check-pages.ts
server/app.ts
server/runtime.server.ts
server/handlers.server.ts
server/http.server.ts
server/page.server.ts
server/visitor.server.ts
server/sitemap.server.ts
app/root.tsx
app/routes.ts
app/routes/page.tsx
app/routes/edit.tsx
app/vitrant/EntryPage.tsx
app/vitrant/SiteFrame.tsx
app/vitrant/EditCanvas.tsx
app/vitrant/blocks/<type>.schema.ts
app/vitrant/blocks/<type>.tsx
app/vitrant/templates/<name>.schema.ts
app/vitrant/generated/        written by scripts/vitrant.ts
app/app.css
```

### A server or a single-page app

Always use the server setup of this file. A single-page app on a static host cannot do most of the duties.

| Duty | Static files only, no server | This setup | Why it needs a server |
| --- | --- | --- | --- |
| Draw blocks with `VitrantSnapshotView` | Yes | Yes | It does not |
| Read published content | No | Yes | The browser must not read Vitrant, because the Vitrant address can be private |
| Show a draft in the canvas **Preview** and with a preview link | No | Yes | A server puts the preview token into an `HttpOnly` cookie and reads the draft |
| Show a publish on a cached site | No | Yes | The webhook needs a route and a secret |
| Answer 404, 301, and stored redirects | No | Yes | A single-page app answers 200 for each address |
| Title, description, and canonical link in the HTML | No | Yes | A crawler can read the HTML without JavaScript |
| Forms | No | Yes | The server forces the site onto the submission and relays it |
| Site search | No | Yes | The route `/_vitrant/search` reads Vitrant |
| File routes and original files | No | Yes | The answer is a redirect or a stream |
| Allow the editor to frame the edit page only from your admin | No | Yes | It is a response header |
| Audiences and experiments | No | Yes | The server decides them with a secret |
| Image addresses with `srcset` | Yes | Yes | The addresses are public and signed |

Edit mode runs in the browser. It still needs the routes `/_vitrant/menus` and `/_vitrant/settings` of a server for the header and the footer.

### Limits

These parts were not built or not tested for this stack. Test them before you rely on them.

| Part | State |
| --- | --- |
| Static HTML output | Not built. [core/integration.md](core/integration.md#static-output) says how it works |
| Several sites in one server | Not built. See [Several sites](#several-sites) |
| A deployment below a base path, such as `/shop` | Not built. The samples of this file set `basePath` to an empty text. Keep the Vitrant field **Path after the domain** empty. The build script of this file stops a push when it is set |
| A render cache inside the server | Not built. Put a cache in front of the server |
| The harness page `/_vitrant/harness` | Not built. It is optional |
| File routes, a form that arrives, audiences, experiments, countries | The code is in the samples of this file. It was not tested against content |
| HTTPS behind a reverse proxy | The code is there. It was not tested |

### Rules that hold everywhere

- Always import `@vitrant/react/server` only in server code, because it holds Node modules. In the browser, import `@vitrant/react`.
- Always name a server-only file `<name>.server.ts`, so that React Router stops the build when browser code uses it.
- Never put `VITRANT_MANIFEST_TOKEN`, `VITRANT_WEBHOOK_SECRET`, or `VITRANT_ASSIGNMENT_SECRET` into loader data, because loader data is in the HTML.
- Always check each value of `node.props` before you use it, because a draft can be incomplete.
- Always link content with a plain `a` element, not with the `Link` of React Router. The server decides redirects, files, previews, and visitor rules for a document request. A navigation in the browser skips these steps.

## What you build yourself

Read this when you know the Next integration, or to check that no duty is missing.

The package `@vitrant/react` has the entry `/next` and the command `vitrant-next` for Next. Without Next, do not import `/next`. Your project does the work of that entry.

| The Next integration does this | In this project you write | Section |
| --- | --- | --- |
| `withVitrant()` collects the schemas and writes the block registry | `scripts/vitrant.ts` | [Build](#build-manifest-and-ci-checks) |
| It pushes the manifest during the build | `npm run vitrant:push` | [Build](#build-manifest-and-ci-checks) |
| It writes the public configuration into the bundle | `publicConfigOf()` and `VitrantSiteConfigProvider` | [Server](#the-server-and-its-routes) |
| Its proxy decides each request | `server/app.ts` with `requestDecisionOf()` | [Server](#the-server-and-its-routes) |
| Its route handlers serve the paths below `/_vitrant/` | `server/handlers.server.ts` | [Server](#the-server-and-its-routes) |
| Its catch-all page reads and draws a page | `server/page.server.ts`, `app/routes/page.tsx` | [Page](#the-page-and-the-edit-frame) |
| It writes the head | `meta()` in `app/routes/page.tsx` | [Head](#search-files-redirects-and-the-head) |
| It has the edit page | `app/routes/edit.tsx`, `app/vitrant/EditCanvas.tsx` | [Page](#the-page-and-the-edit-frame) |
| It has the preview pages and the end of a preview | `server/page.server.ts` | [Previews](#previews) |
| It decides audiences and experiments | `server/visitor.server.ts` | [Rules about the visitor](#rules-about-the-visitor) |
| It serves the sitemap | `server/sitemap.server.ts` | [Sitemap](#search-files-redirects-and-the-head) |
| It marks blocks that run in the browser | Nothing. All components run on both sides | [Write a block](#write-a-block) |

The files of the binding carry `'use client'` lines. Vite ignores them. Do not set `client: true` in a block registration.

[core/integration.md](core/integration.md#the-duties) lists the same duties without a framework.

## Requirements

Read this when you set up the machine and Vitrant.

| Part | Version |
| --- | --- |
| Node | 24.24.0 or later. Older releases have known vulnerabilities |
| React and React DOM | 19 |
| React Router | 8, framework mode with `ssr: true` |
| Vite | 8 |
| TypeScript | 6.0 |
| npm | 11.21.3 or later. Node.js 24.24.0 comes with npm 11.21.3. Any package manager works. The commands in this file use npm |
| `@vitrant/react` and `@vitrant/devkit` | 0.41.0 |

You need these values from Vitrant.

| Value | Where you get it |
| --- | --- |
| The API address | The operator of Vitrant, such as `https://vitrant.example.com` |
| The manifest token | [core/overview.md](core/overview.md#tokens-secrets-and-where-they-live) |
| An admin account | The operator of Vitrant |
| The site id | You choose it when you create the site, see [step 5](#5-prepare-vitrant) |
| The webhook secret | The admin shows it when you add the webhook, see [Delivery modes and caching](#delivery-modes-and-caching) |

## Set up the project

Read this when you create the project. Do the steps in this order.

### 1. Create the package

Create an empty folder and go into it. Write `package.json`. A gap, a comment that starts with `...`, stands for a line that you do not copy from this guide: the first one for the `name` of your project, the other two for the packages of Vitrant, which the commands below add.

```json file=package.json
{
// ... the name of your project
  "private": true,
  "type": "module",
  "engines": {
    "node": ">=24.24.0"
  },
  "scripts": {
    "vitrant:generate": "node --env-file-if-exists=.env scripts/vitrant.ts",
    "vitrant:push": "node --env-file-if-exists=.env scripts/vitrant.ts --push",
    "dev": "npm run vitrant:generate && node --env-file-if-exists=.env server.ts",
    "build": "npm run vitrant:generate && react-router build",
    "start": "NODE_ENV=production node --env-file-if-exists=.env server.ts",
    "typecheck": "react-router typegen && tsc --noEmit",
    "check:pages": "node --env-file-if-exists=.env scripts/check-pages.ts"
  },
  "dependencies": {
    "@remix-run/node-fetch-server": "^1.1.0",
// ... the package of Vitrant for React
    "isbot": "^5.2.5",
    "react": "^19.2.8",
    "react-dom": "^19.2.8",
    "react-router": "^8.5.3",
    "sirv": "^3.0.2"
  },
  "devDependencies": {
    "@react-router/dev": "^8.5.3",
    "@types/node": "^24",
    "@types/react": "^19.2.18",
    "@types/react-dom": "~19.2.7",
// ... the development package of Vitrant
    "typescript": "~6.0.3",
    "vite": "^8.3.6"
  }
}
```

Add the packages of Vitrant at the version of the [requirements](#requirements). The list holds `isbot` because the default server entry of React Router needs it, and React Router adds it to `package.json` itself when it is missing.

```bash
npm install --save-exact @vitrant/react@0.41.0
npm install --save-exact --save-dev @vitrant/devkit@0.41.0
```

```json file=tsconfig.json
{
  "compilerOptions": {
    "target": "ES2023",
    "lib": ["ES2023", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noEmit": true,
    "allowImportingTsExtensions": true,
    "verbatimModuleSyntax": true,
    "resolveJsonModule": true,
    "skipLibCheck": true,
    "types": ["node", "vite/client"],
    "rootDirs": [".", "./.react-router/types"]
  },
  "include": ["app", "server", "scripts", "server.ts", "vitrant.config.ts", "vite.config.ts", ".react-router/types/**/*"]
}
```

`react-router typegen` writes the `Route` types of each route below `.react-router/types`. With `rootDirs`, a route imports them as if they were next to it: `app/routes/page.tsx` reads `app/routes/+types/page.ts`, and `app/routes/edit.tsx` reads `app/routes/+types/edit.ts`.

```ts file=vite.config.ts
import { reactRouter } from '@react-router/dev/vite'
import { defineConfig } from 'vite'

export default defineConfig({
  plugins: [reactRouter()],
  define: {
    'process.env.NEXT_PUBLIC_VITRANT_CONFIG': 'undefined',
  },
  optimizeDeps: {
    include: ['@vitrant/react', '@vitrant/react/edit'],
  },
  environments: {
    ssr: {
      build: {
        rollupOptions: { input: './server/app.ts' },
      },
    },
  },
})
```

```ts file=react-router.config.ts
import type { Config } from '@react-router/dev/config'

export default {
  ssr: true,
  routeDiscovery: { mode: 'initial' },
} satisfies Config
```

```text file=.gitignore
.env
node_modules
build
.react-router
```

Then install.

```bash
npm install
```

The settings of `vite.config.ts` have these reasons.

| Setting | Reason |
| --- | --- |
| `define` of `process.env.NEXT_PUBLIC_VITRANT_CONFIG` | Browser code of the package reads this name. A browser has no `process`, so the development server stops without the line |
| `optimizeDeps.include` | Without it, the first page load in development can fail to load modules |
| `environments.ssr.build.rollupOptions.input` | The server build must start at `server/app.ts`, which exports `handle()` |

`routeDiscovery: { mode: 'initial' }` puts all routes into the first document, so React Router asks no route for them later.

### 2. Add the server and the app

Create the files of [The server and its routes](#the-server-and-its-routes) and [The page and the edit frame](#the-page-and-the-edit-frame). Create `app/app.css` with your styles. It can be empty.

### 3. Add blocks, templates, and the build script

Create `vitrant.config.ts` and `scripts/vitrant.ts` from [Build, manifest, and CI checks](#build-manifest-and-ci-checks). Create at least one block of [Write a block](#write-a-block) and the template `page` of [Templates](#templates-menus-settings-and-collections).

### 4. Set the environment

Create `.env` with this content.

```dotenv file=.env.example
VITRANT_SITE_ID=main
VITRANT_API_URL=http://127.0.0.1:4400
VITRANT_ADMIN_ORIGINS=http://127.0.0.1:4400
# Local development only. In production the address comes from Site address in the admin.
# VITRANT_SITE_URL=http://127.0.0.1:3000
VITRANT_MANIFEST_TOKEN=
VITRANT_WEBHOOK_SECRET=
PORT=3000
HOST=127.0.0.1
```

Set `VITRANT_API_URL` and `VITRANT_ADMIN_ORIGINS` to the address of your Vitrant install. `VITRANT_SITE_URL` is for local development only: remove the `#` when the site has no **Site address** yet. In production leave it out, because a value wins over **Site address** of the admin.

### 5. Prepare Vitrant

Create the site before the first push, because the push of this project reads the languages of the site.

1. In the admin, open **Settings**, **Sites**, and choose **New site**.
2. Enter **Name of your website**, the **Site id** that you put into `VITRANT_SITE_ID`, **Languages**, and the **Frontend id** `react-vite`, which is `FRONTEND_ID` of `vitrant.config.ts`. Choose **Create site**. A site without a **Frontend id** of its own uses its site id. For a site that exists, read its **Frontend id** first, under **Frontend and delivery**: set `FRONTEND_ID` to this value, or change the site with **Change frontend**.
3. Push the manifest.

   ```bash
   npm run vitrant:push
   ```

4. Open the site settings, **Preview**. Enter the address of this server as the **Frontend URL** and choose **Save frontend URL**.
5. For production, set **Public address** under **Site address** to the address that visitors use. Without an address the pages have no alternate language links, and the sitemap is empty.

The push prints `[vitrant] The manifest is active.`

When your frontend declares delivery or site search values, apply them after the first push: in the site settings, **Frontend and delivery**, **Use the frontend's values**, **Save delivery**, and in **Site search**, **Use the website's values**, **Save search settings**.

### 6. Start and check

```bash
npm run dev
```

Check these answers.

| Check | Expected |
| --- | --- |
| Open the **Frontend URL** | 200 with your page, after you publish a home page in the admin |
| Open `/_vitrant/edit` in a browser tab | `This page is the editing surface. Open it from the admin.` |
| Open a page in the admin editor | The page shows in the canvas, and a click selects a block |
| `curl -I <your address>/nothing-here` | 404 |

## Environment variables

Read this when you configure a machine or a deployment.

`npm run dev`, `npm start`, and the scripts read `.env`. A variable of the process wins.

| Name | Required | Default | Effect | Example | May reach the browser |
| --- | --- | --- | --- | --- | --- |
| `VITRANT_SITE_ID` | Yes | none | The site that this server serves | `main` | Yes |
| `VITRANT_API_URL` | Yes | The server alone defaults to `http://127.0.0.1:4400` | The API origin | `https://vitrant.example.com` | Yes, as part of the asset base and the admin origins |
| `VITRANT_ASSET_BASE_URL` | When the browser cannot reach the API | `<VITRANT_API_URL>/assets` | The base of image and file addresses | `https://vitrant.example.com/assets` | Yes |
| `VITRANT_ADMIN_ORIGINS` | In production | Local admin ports and the API origin | The origins that can frame the edit page, with commas | `https://vitrant.example.com` | Yes |
| `VITRANT_SITE_URL` | No | **Site address** in the admin | Wins over the admin in canonical links and the sitemap. Leave it out in production. Set it for local development or a staging host. With `https:`, the server treats each request as HTTPS | `https://staging.example.com` | Yes |
| `VITRANT_MANIFEST_TOKEN` | To push | none | Lets `scripts/vitrant.ts` push the manifest | A long random text | Never |
| `VITRANT_WEBHOOK_SECRET` | For revalidation | none | Checks the webhook of Vitrant | The secret that the admin shows when you add the webhook | Never |
| `VITRANT_EXTENSION_SECRET` | For record sources or form destinations | none | Checks the calls of Vitrant to `/_vitrant/extension`. Without it every call gets 404, and the log names the variable once | The secret that the admin shows when you connect the address | Never |
| `VITRANT_DEVELOPMENT_KEY` | For `vitrant-extension dev` | none | The development key, which starts with `vxd_`. Set it in your shell, never in the server | `vxd_...` | Never |
| `VITRANT_DEPLOYMENT_ID` | No | A hash of the manifest | The id of the build | `build-412` | Yes |
| `VITRANT_ENVIRONMENT` | No | The default environment of Vitrant | The environment that the push activates | `staging` | No |
| `VITRANT_COUNTRY` | With a country domain | none | The country that this deployment serves | `at` | Yes |
| `VITRANT_TRUST_PROXY` | Behind your own proxy | `false` | Reads the forwarded host, protocol, and visitor address. `true` or `1` | `true` | No |
| `VITRANT_COUNTRY_HEADER` | For country rules | none | The header in which your proxy sends the visitor country | `x-visitor-country` | No |
| `VITRANT_SEGMENTS_HEADER` | For segment rules | none | The header in which your proxy sends the segments | `x-visitor-segments` | No |
| `VITRANT_TRUST_SIGNAL_HEADERS` | With one of these two headers | `false` | Reads them. Set it only when your proxy removes these headers from visitor requests | `true` | No |
| `VITRANT_ASSIGNMENT_SECRET` | For experiments | none | Signs the experiment cookie. 16 characters or more | A long random text | Never |
| `VITRANT_ASSIGNMENT_SECRET_PREVIOUS` | While you change the secret | none | The old secret, so that visitors keep their part | A long random text | Never |
| `VITRANT_ASSIGNMENT_CONSENT_COOKIE` | For experiments | none | The cookie that the consent tool of the site writes when the visitor agrees. The cookie counts as yes with the value `yes`, `true`, `granted`, `accepted`, or `1`, in any case. Without the variable or such a value, the visitor sees the first part of each experiment and gets no experiment cookie | `consent` | No |
| `PORT` | No | `3000` | The port of the server | `8080` | No |
| `HOST` | No | `127.0.0.1` | The interface of the server. Use `0.0.0.0` in a container | `0.0.0.0` | No |
| `NODE_ENV` | No | none | `production` serves the build. All other values start Vite. `npm start` sets it | `production` | No |

The check script reads more variables, see [Verify your frontend](#verify-your-frontend). All variables of the packages are in [core/delivery/production.md](core/delivery/production.md#environment-variables-and-runtime-options).

## The server and its routes

Read this when you create the server, or when a route answers wrongly.

| Route | Answers | Cache | Called by |
| --- | --- | --- | --- |
| `GET /<address>` | 200 page, 301 or stored redirect, 404 page, 503 | By delivery mode. 404 and redirects revalidate | Visitor |
| `GET /<address>` in a frame with the cookie `vitrant_preview` | The draft | `no-store` | Admin canvas in **Preview** |
| `GET /<path of a file route>` | 302 to the file, or the file | By delivery mode | Visitor |
| `GET /_vitrant/edit` | The edit page | `no-store`, `frame-ancestors` | Admin editor |
| `GET /_vitrant/preview?token=&to=` | 303 with the cookie, or 400 | `no-store` | Admin, preview link |
| `GET /_vitrant/preview/<entry id>` | The draft of one entry, 404, 403, or 410 | `no-store`, `noindex, nofollow` | Person with a preview link |
| `GET /_vitrant/leave-preview?to=` | 303, and the cookie is removed | `no-store` | The preview notice |
| `GET /_vitrant/site-preview/<address>` | The page of a launch, 404, 403, or 410 | `no-store`, `noindex, nofollow`, `frame-ancestors 'none'` | Person who previews a launch |
| `POST /_vitrant/revalidate` | `{ ok, event, paths }`, or `{ ok: false, reason }` with 400, 401, 413, or 503 | `no-store` | Webhook of Vitrant |
| `GET /_vitrant/extension`, `POST /_vitrant/extension/record-source/search`, `POST /_vitrant/extension/record-source/get`, `POST /_vitrant/extension/form-destination/submit` | The description of the record sources and form destinations, or their answers. 401 for every refused call. Only with record sources or form destinations | `no-store` | The Vitrant API |
| `GET /_vitrant/menus?locale=&edit=1&sitePreview=1` | `{ menus }` | `no-store` | Edit page |
| `GET /_vitrant/settings?locale=&edit=1` | `{ settings }` | `no-store` | Edit page |
| `GET /_vitrant/search?q=&locale=&limit=` | The search answer | `no-store` | Browser |
| `POST /_vitrant/forms` | The answer of the API, 400, or 413 | `no-store` | Browser |
| `GET /_vitrant/files?locale=` | The file route table of a language | `no-store` | Your own code |
| `GET`, `HEAD /_vitrant/assets/<asset id>/file` | The original file, 206, 416, 404, or 502 | As the API sends it | Visitor |
| `GET /sitemap.xml`, `/robots.txt` | The sitemap and the robots file | Revalidate | Search engine |
| `GET /assets/<file>` | A build file | One year, immutable | Browser |

The paths below `/_vitrant/` are fixed. The admin, the webhook, and the browser code of the package use them. Do not rename them.

### server.ts

This file is the Node server. In production, it serves the build files with `sirv` and passes all other requests to `handle()`. In development, it runs Vite as middleware.

```ts file=server.ts
import { createServer, type IncomingMessage, type ServerResponse } from 'node:http'
import { createRequestListener } from '@remix-run/node-fetch-server'

type Handle = (request: Request) => Promise<Response>

const production = process.env['NODE_ENV'] === 'production'
const port = Number(process.env['PORT'] ?? 3000)
const host = process.env['HOST'] ?? '127.0.0.1'
const protocol = process.env['VITRANT_SITE_URL']?.startsWith('https:') ? 'https:' : 'http:'

const server = createServer()
server.on('request', production ? await built() : await developed())
server.listen(port, host, () => console.log(`http://${host}:${port}`))

async function built(): Promise<(request: IncomingMessage, response: ServerResponse) => void> {
  const { default: sirv } = await import('sirv')
  const { handle } = (await import(new URL('./build/server/index.js', import.meta.url).href)) as { handle: Handle }
  const files = sirv('build/client', {
    etag: true,
    setHeaders: (response, path) => {
      if (path.startsWith('/assets/')) {
        response.setHeader('cache-control', 'public, max-age=31536000, immutable')
      }
    },
  })
  const pages = createRequestListener(handle, { protocol })
  return (request, response) => files(request, response, () => void pages(request, response))
}

async function developed(): Promise<(request: IncomingMessage, response: ServerResponse) => void> {
  const { createServer: createViteServer } = await import('vite')
  const vite = await createViteServer({ appType: 'custom', server: { middlewareMode: true, hmr: { server } } })
  const pages = createRequestListener(
    async (request) => {
      const app = (await vite.ssrLoadModule('./server/app.ts')) as { handle: Handle }
      return app.handle(request)
    },
    { protocol },
  )
  return (request, response) => vite.middlewares(request, response, () => void pages(request, response))
}
```

### server/app.ts

`handle()` takes a web `Request` and returns a web `Response`. It asks `requestDecisionOf()` for the status and the headers of a request before React Router renders. [core/integration.md](core/integration.md#one-decision-for-each-request) describes the decision.

```ts file=server/app.ts
import {
  cookieFromHeader,
  fetchDraft,
  frameAncestorsPolicy,
  PREVIEW_COOKIE,
  proxiedFileStatusOf,
  type RequestAnswer,
  type RequestLookups,
  requestDecisionOf,
  resolveServed,
  SOURCE_UNAVAILABLE,
  sitePreviewAnswerOf,
  upstreamFileHeaders,
  upstreamRequestHeaders,
} from '@vitrant/react'
import { createRequestHandler } from 'react-router'
import { handleVitrantRoute, isPageAddress } from './handlers.server.ts'
import { previewCookieFor } from './http.server.ts'
import { fileTables, type ServerSettings, serverSettings, source, tables } from './runtime.server.ts'
import { indexFile } from './sitemap.server.ts'

const pages = createRequestHandler(() => import('virtual:react-router/server-build'), import.meta.env.MODE)

export async function handle(request: Request): Promise<Response> {
  const url = new URL(request.url)
  const settings = await serverSettings().catch((error: unknown) => {
    console.error(error)
    return undefined
  })
  if (settings === undefined) {
    return unavailable()
  }
  if (url.pathname === '/sitemap.xml' || url.pathname === '/robots.txt') {
    return indexFile(request, settings, url.pathname).catch(() => unavailable())
  }
  if (!isPageAddress(url.pathname)) {
    return handleVitrantRoute(request, settings)
  }
  const decision = await requestDecisionOf(
    {
      method: request.method,
      pathname: url.pathname,
      search: url.search,
      previewCookie: cookieFromHeader(request.headers.get('cookie'), PREVIEW_COOKIE),
      framed: request.headers.get('sec-fetch-dest') === 'iframe',
      internal: false,
    },
    settings,
    lookupsOf(settings),
  )
  return answer(request, settings, decision)
}

function lookupsOf(settings: ServerSettings): RequestLookups {
  return {
    names: {
      editPage: '/_vitrant/edit',
      harnessPage: '/_vitrant/harness',
      entryPreviewPrefix: '/_vitrant/preview/',
      livePrefix: '/_vitrant/live',
      notFoundPage: '/_vitrant/not-found',
      frameworkPrefixes: ['/assets'],
      frameAncestors: frameAncestorsPolicy,
    },
    tablesOf: (locale) => tables.tablesOf(locale).catch(() => undefined),
    fileRoute: (locale, path, fresh) => fileTables.route(locale, path, { fresh }),
    entryPreview: ({ entryId, token }) => fetchDraft(settings.apiUrl, { entryId, token }).catch(() => undefined),
    sitePreview: (asked) =>
      sitePreviewAnswerOf(
        { apiUrl: settings.apiUrl, siteId: settings.siteId, notFoundPath: settings.notFoundPath, ...asked, now: Date.now() },
        { send: fetch, live: (path, locale) => resolveServed(source, settings, path, locale).catch(() => undefined) },
      ).catch(() => undefined),
  }
}

async function answer(request: Request, settings: ServerSettings, decision: RequestAnswer): Promise<Response> {
  if (decision.kind === 'unavailable') {
    return unavailable()
  }
  if (decision.kind === 'file') {
    return fileResponse(request, decision.answer)
  }
  if (decision.kind === 'redirect') {
    const moved = new Response(null, { status: decision.status, headers: { location: decision.location } })
    return withDecision(request, settings, moved, decision)
  }
  const page = await pages(request)
  return withDecision(request, settings, page, decision)
}

async function fileResponse(request: Request, file: { readonly url: string; readonly headers: Readonly<Record<string, string>> }) {
  const upstream = await fetch(file.url, { headers: upstreamRequestHeaders(Object.fromEntries(request.headers)) }).catch(() => undefined)
  const status = upstream === undefined ? undefined : proxiedFileStatusOf(upstream.status)
  if (upstream === undefined || status === undefined) {
    return new Response('The file cannot be read.', { status: 502, headers: { 'cache-control': 'no-store' } })
  }
  const headers = new Headers({ ...file.headers, ...upstreamFileHeaders(upstream.headers) })
  return new Response(request.method === 'HEAD' || status === 416 ? null : upstream.body, { status, headers })
}

function withDecision(
  request: Request,
  settings: ServerSettings,
  response: Response,
  decision: Exclude<RequestAnswer, { kind: 'file' | 'unavailable' }>,
): Response {
  const headers = new Headers(response.headers)
  for (const [name, value] of Object.entries(decision.headers)) {
    headers.set(name, value)
  }
  if ('cookie' in decision && decision.cookie !== undefined) {
    const set = decision.cookie.kind === 'set' ? decision.cookie : { value: '', maxAge: 0 }
    headers.append('set-cookie', previewCookieFor(request, settings, set.value, set.maxAge))
  }
  const status = decision.kind === 'render' ? decision.status : response.status
  return new Response(response.body, { status, headers })
}

function unavailable(): Response {
  return new Response(SOURCE_UNAVAILABLE.message, {
    status: SOURCE_UNAVAILABLE.status,
    headers: { ...SOURCE_UNAVAILABLE.headers, 'content-type': 'text/plain; charset=utf-8' },
  })
}
```

`isPageAddress()` sends the edit page and the preview pages to the decision and React Router, and all other paths below `/_vitrant/` to the handlers. A `rewrite` decision needs no work here, because the loader reads the address and the cookie itself.

### server/runtime.server.ts

This file holds the configuration, the content source, and the caches. It reads the description of the site again after 30 seconds, so a change of languages or delivery needs no restart.

```ts file=server/runtime.server.ts step
import {
  adminOriginsOf,
  assetBaseUrlOf,
  createApiContentSource,
  createFileTableCache,
  createTablesCache,
  DEFAULT_API_URL,
  fileRedirectBaseOf,
  nonEmpty,
  readRouteTables,
  type SignalMapping,
  type SiteDescription,
  signalMappingOf,
  siteUrlOf,
  type VitrantPublicConfig,
  variableSwitchOf,
  webhookSecretOf,
  webhookSecretWarning,
} from '@vitrant/react'
import manifest from '../app/vitrant/generated/manifest.json'
import { FRONTEND_ID } from '../vitrant.config.ts'

export interface ServerSettings extends SiteDescription {
  readonly siteId: string
  readonly apiUrl: string
  readonly assetBaseUrl: string
  readonly fileBaseUrl: string
  readonly basePath: string
  readonly siteUrl?: string
  readonly country?: string
  readonly adminOrigins: readonly string[]
  readonly webhookSecret?: string
  readonly trustProxy: boolean
  readonly trustSignalHeaders: boolean
  readonly visitors: {
    readonly mapping: SignalMapping
    readonly secrets: readonly string[]
    readonly consentCookie?: string
  }
}

const TTL_MS = 30_000

const env = process.env
const apiUrl = (nonEmpty(env['VITRANT_API_URL']) ?? DEFAULT_API_URL).replace(/\/+$/, '')
const siteId = requiredSiteId()

warnAtStart()

export const source = createApiContentSource({ baseUrl: apiUrl, siteId })
export const tables = createTablesCache({ read: (locale) => readRouteTables(source, locale), ttlMs: TTL_MS })
export const fileTables = createFileTableCache({ read: (locale) => source.files(locale), ttlMs: TTL_MS })

let described: { readonly expiresAt: number; readonly site: Promise<SiteDescription> } | undefined

export async function serverSettings(): Promise<ServerSettings> {
  if (described === undefined || described.expiresAt <= Date.now()) {
    const site = source.describeSite()
    described = { expiresAt: Date.now() + TTL_MS, site }
    site.catch(() => {
      described = undefined
    })
  }
  const site = await described.site
  const siteUrl = siteUrlOf({}, env)
  const country = nonEmpty(env['VITRANT_COUNTRY'])
  const webhookSecret = webhookSecretOf({}, env)
  const consentCookie = nonEmpty(env['VITRANT_ASSIGNMENT_CONSENT_COOKIE'])
  const countryHeader = nonEmpty(env['VITRANT_COUNTRY_HEADER'])
  const segmentsHeader = nonEmpty(env['VITRANT_SEGMENTS_HEADER'])
  return {
    ...site,
    siteId,
    apiUrl,
    assetBaseUrl: assetBaseUrlOf({}, apiUrl, env),
    fileBaseUrl: fileRedirectBaseOf({}, env),
    basePath: '',
    ...(siteUrl === undefined ? {} : { siteUrl }),
    ...(country === undefined ? {} : { country }),
    adminOrigins: adminOriginsOf({}, env, apiUrl),
    ...(webhookSecret === undefined ? {} : { webhookSecret }),
    trustProxy: variableSwitchOf(env['VITRANT_TRUST_PROXY']) ?? false,
    trustSignalHeaders: variableSwitchOf(env['VITRANT_TRUST_SIGNAL_HEADERS']) ?? false,
    visitors: {
      mapping: signalMappingOf({
        ...(countryHeader === undefined ? {} : { visitorCountry: { header: countryHeader } }),
        ...(segmentsHeader === undefined ? {} : { segments: { header: segmentsHeader } }),
      }),
      secrets: [env['VITRANT_ASSIGNMENT_SECRET'], env['VITRANT_ASSIGNMENT_SECRET_PREVIOUS']]
        .map(nonEmpty)
        .filter((secret) => secret !== undefined),
      ...(consentCookie === undefined ? {} : { consentCookie }),
    },
  }
}

export function forgetContent(locales: readonly string[]): void {
  described = undefined
  tables.clear(locales)
  fileTables.clear(locales)
}

export function publicConfigOf(settings: ServerSettings): VitrantPublicConfig {
  return {
    siteId: settings.siteId,
    frontendId: FRONTEND_ID,
    deploymentId: manifest.deploymentId,
    defaultLocale: settings.defaultLocale,
    locales: settings.locales,
    localePrefix: settings.localePrefix,
    ...(settings.localeParameter === undefined ? {} : { localeParameter: settings.localeParameter }),
    ...(settings.countries === undefined ? {} : { countries: settings.countries }),
    ...(settings.country === undefined ? {} : { country: settings.country }),
    ...(settings.url === undefined ? {} : { url: settings.url }),
    adminOrigins: settings.adminOrigins,
    assetBaseUrl: settings.assetBaseUrl,
    fileBaseUrl: settings.fileBaseUrl,
    ...(settings.siteUrl === undefined ? {} : { siteUrl: settings.siteUrl }),
    search: settings.search,
  }
}

function warnAtStart(): void {
  const secretWarning = webhookSecretWarning(webhookSecretOf({}, env), '[vitrant] VITRANT_WEBHOOK_SECRET')
  if (secretWarning !== undefined) {
    console.warn(secretWarning)
  }
  if (nonEmpty(env['VITRANT_ASSIGNMENT_SECRET']) !== undefined && nonEmpty(env['VITRANT_ASSIGNMENT_CONSENT_COOKIE']) === undefined) {
    console.warn(
      '[vitrant] VITRANT_ASSIGNMENT_SECRET is set and VITRANT_ASSIGNMENT_CONSENT_COOKIE is not, so no visitor is put into a group of an experiment.',
    )
  }
}

function requiredSiteId(): string {
  const value = nonEmpty(process.env['VITRANT_SITE_ID'])
  if (value === undefined) {
    throw new Error('Set VITRANT_SITE_ID.')
  }
  return value
}
```

`publicConfigOf()` returns the only configuration that reaches the browser.

### server/handlers.server.ts

```ts file=server/handlers.server.ts step
import {
  assetFileUpstreamOf,
  cookieFromHeader,
  FORM_BODY_LIMIT_BYTES,
  FORM_SUBMIT_PATH,
  filesRequestOf,
  formRelayOf,
  type HandlerTable,
  handlerDecisionOf,
  leavePreviewOf,
  menusRequestOf,
  PREVIEW_COOKIE,
  previewCookieOptions,
  previewExchangeOf,
  previewTokenOf,
  proxiedFileStatusOf,
  readSiteSettings,
  SOURCE_UNAVAILABLE,
  safeSitePath,
  searchRequestOf,
  setCookieHeader,
  settingsRequestOf,
  sitePreviewMenusOf,
  upstreamFileHeaders,
  upstreamRequestHeaders,
} from '@vitrant/react'
import { revalidatedLocalesOf, revalidatedPathsOf, verifyRevalidateCall, WEBHOOK_HEADERS } from '@vitrant/react/server'
import { boundedText, previewCookieFor } from './http.server.ts'
import { forgetContent, type ServerSettings, source } from './runtime.server.ts'
import { previewedMenus, visitorMenus } from './visitor.server.ts'

type Handler = (request: Request, settings: ServerSettings) => Promise<Response>

const NO_STORE = { 'cache-control': 'no-store' }
const REVALIDATE_BODY_LIMIT = 256 * 1024

const preview: Handler = async (request, settings) => {
  const exchange = previewExchangeOf({
    url: request.url,
    forwardedProto: settings.trustProxy ? request.headers.get('x-forwarded-proto') : null,
    basePath: '',
    safeSitePath,
  })
  if (!exchange.ok) {
    return new Response(exchange.message, { status: exchange.status, headers: NO_STORE })
  }
  const cookie = setCookieHeader({
    name: PREVIEW_COOKIE,
    value: exchange.token,
    ...previewCookieOptions(exchange.secure, exchange.maxAge),
  })
  return new Response(null, {
    status: exchange.status,
    headers: { ...NO_STORE, location: exchange.location, 'set-cookie': cookie, 'x-robots-tag': 'noindex' },
  })
}

const leavePreview: Handler = async (request, settings) => {
  const leave = leavePreviewOf({ url: request.url, basePath: '', safeSitePath })
  const cookie = previewCookieFor(request, settings, '', 0)
  return new Response(null, { status: leave.status, headers: { ...NO_STORE, location: leave.location, 'set-cookie': cookie } })
}

const menus: Handler = async (request, settings) => {
  const params = new URL(request.url).searchParams
  const asked = menusRequestOf(params, settings)
  if (!asked.ok) {
    return Response.json({ error: asked.message }, { status: asked.status, headers: NO_STORE })
  }
  const published = () => source.menus(asked.locale)
  if (!asked.sitePreview) {
    const read = await published()
    const decided = params.get('edit') === '1' ? previewedMenus(read) : visitorMenus(read, request, settings)
    return Response.json({ menus: decided }, { headers: NO_STORE })
  }
  const token = previewTokenOf(cookieFromHeader(request.headers.get('cookie'), PREVIEW_COOKIE), {
    framed: false,
    byEntry: false,
    sitePreview: true,
  })
  const drafts = await sitePreviewMenusOf(
    { apiUrl: settings.apiUrl, siteId: settings.siteId, locale: asked.locale, token },
    { send: fetch, published },
  )
  return Response.json({ menus: previewedMenus(drafts) }, { headers: NO_STORE })
}

const siteSettings: Handler = async (request, settings) => {
  const asked = settingsRequestOf(new URL(request.url).searchParams, settings)
  if (!asked.ok) {
    return Response.json({ error: asked.message }, { status: asked.status, headers: NO_STORE })
  }
  const read = await readSiteSettings(source, asked.locale, { assetBaseUrl: settings.assetBaseUrl })
  return Response.json({ settings: read }, { headers: NO_STORE })
}

const search: Handler = async (request, settings) => {
  const asked = searchRequestOf(new URL(request.url).searchParams, settings)
  if (!asked.ok) {
    return Response.json({ error: asked.message }, { status: asked.status, headers: NO_STORE })
  }
  return Response.json('answer' in asked ? asked.answer : await source.search(asked.request), { headers: NO_STORE })
}

const files: Handler = async (request, settings) => {
  const asked = filesRequestOf(new URL(request.url).searchParams, settings)
  if (!asked.ok) {
    return Response.json({ error: asked.message }, { status: asked.status, headers: NO_STORE })
  }
  return Response.json(await source.files(asked.locale), { headers: NO_STORE })
}

const forms: Handler = async (request, settings) => {
  const raw = await boundedText(request, FORM_BODY_LIMIT_BYTES)
  const relay = formRelayOf({
    raw: raw ?? '',
    siteId: settings.siteId,
    declaredLength: raw === undefined ? String(FORM_BODY_LIMIT_BYTES + 1) : request.headers.get('content-length'),
  })
  if (!relay.ok) {
    return Response.json({ error: relay.error }, { status: relay.status, headers: NO_STORE })
  }
  const visitor = settings.trustProxy ? request.headers.get('x-forwarded-for')?.split(',').at(-1)?.trim() : undefined
  const answer = await fetch(`${settings.apiUrl}${FORM_SUBMIT_PATH}`, {
    method: 'POST',
    headers: { 'content-type': 'application/json', ...(visitor ? { 'x-forwarded-for': visitor } : {}) },
    body: relay.body,
  })
  const retryAfter = answer.headers.get('retry-after')
  return Response.json(await answer.json(), {
    status: answer.status,
    headers: { ...NO_STORE, ...(retryAfter === null ? {} : { 'retry-after': retryAfter }) },
  })
}

const assets: Handler = async (request, settings) => {
  const url = new URL(request.url)
  const address = assetFileUpstreamOf(`${url.pathname}${url.search}`, settings.apiUrl)
  if (address === undefined) {
    return new Response('There is no such asset.', { status: 404, headers: NO_STORE })
  }
  const upstream = await fetch(address, {
    method: request.method,
    headers: upstreamRequestHeaders({
      range: request.headers.get('range') ?? undefined,
      'if-range': request.headers.get('if-range') ?? undefined,
    }),
  })
  const status = proxiedFileStatusOf(upstream.status)
  if (status === undefined) {
    return new Response('The asset cannot be read.', { status: 502, headers: NO_STORE })
  }
  const headers = new Headers(upstreamFileHeaders(upstream.headers))
  for (const name of ['content-type', 'content-disposition', 'cache-control', 'x-content-type-options']) {
    const value = upstream.headers.get(name)
    if (value !== null) {
      headers.set(name, value)
    }
  }
  return new Response(status === 416 || request.method === 'HEAD' ? null : upstream.body, { status, headers })
}

const revalidate: Handler = async (request, settings) => {
  const body = await boundedText(request, REVALIDATE_BODY_LIMIT)
  if (body === undefined) {
    return Response.json({ ok: false, reason: 'The body is too large.' }, { status: 413, headers: NO_STORE })
  }
  const verdict = verifyRevalidateCall(
    {
      body,
      timestamp: request.headers.get(WEBHOOK_HEADERS.timestamp) ?? undefined,
      signature: request.headers.get(WEBHOOK_HEADERS.signature) ?? undefined,
      secret: settings.webhookSecret,
    },
    new Date(),
  )
  if (!verdict.ok) {
    return Response.json({ ok: false, reason: verdict.reason }, { status: verdict.status, headers: NO_STORE })
  }
  forgetContent(revalidatedLocalesOf(settings, verdict.request))
  const paths = revalidatedPathsOf(settings, verdict.request.paths)
  console.log(`[vitrant] ${verdict.request.event}: ${paths.join(' ') || 'no page address'}`)
  return Response.json({ ok: true, event: verdict.request.event, paths }, { headers: NO_STORE })
}

const TABLE: HandlerTable<Handler> = {
  preview: { methods: { GET: preview }, below: 'none' },
  'leave-preview': { methods: { GET: leavePreview }, below: 'none' },
  revalidate: { methods: { POST: revalidate }, below: 'none' },
  menus: { methods: { GET: menus }, below: 'none' },
  settings: { methods: { GET: siteSettings }, below: 'none' },
  search: { methods: { GET: search }, below: 'none' },
  forms: { methods: { POST: forms }, below: 'none' },
  files: { methods: { GET: files }, below: 'none' },
  assets: { methods: { GET: assets, HEAD: assets }, below: 'some' },
}

export function isPageAddress(pathname: string): boolean {
  return (
    !pathname.startsWith('/_vitrant/') ||
    pathname === '/_vitrant/edit' ||
    pathname.startsWith('/_vitrant/preview/') ||
    pathname === '/_vitrant/site-preview' ||
    pathname.startsWith('/_vitrant/site-preview/')
  )
}

export async function handleVitrantRoute(request: Request, settings: ServerSettings): Promise<Response> {
  const segments = new URL(request.url).pathname.slice('/_vitrant/'.length).split('/')
  const decision = handlerDecisionOf(TABLE, request.method, segments)
  switch (decision.kind) {
    case 'options':
      return new Response(null, { status: 204, headers: { allow: decision.allow } })
    case 'not-allowed':
      return new Response('This address does not take this method.', { status: 405, headers: NO_STORE })
    case 'not-found':
      return new Response('There is nothing at this address.', { status: 404, headers: NO_STORE })
    case 'serve': {
      const served = await decision.handler(request, settings).catch((error: unknown) => {
        console.error(error)
        return Response.json({ error: SOURCE_UNAVAILABLE.message }, SOURCE_UNAVAILABLE)
      })
      return decision.withoutBody ? new Response(null, served) : served
    }
  }
}
```

### server/http.server.ts

```ts file=server/http.server.ts
import { PREVIEW_COOKIE, previewCookieOptions, setCookieHeader } from '@vitrant/react'
import type { ServerSettings } from './runtime.server.ts'

export function previewCookieFor(request: Request, settings: ServerSettings, value: string, maxAge: number): string {
  const secure = new URL(request.url).protocol === 'https:' || (settings.trustProxy && request.headers.get('x-forwarded-proto') === 'https')
  return setCookieHeader({ name: PREVIEW_COOKIE, value, ...previewCookieOptions(secure, maxAge) })
}

export async function boundedText(request: Request, limit: number): Promise<string | undefined> {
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
```

To verify the server after the setup, run these commands.

| Command | Expected |
| --- | --- |
| `curl -I http://127.0.0.1:3000/` | 200, `cache-control`, `content-language` |
| `curl -I http://127.0.0.1:3000/ABOUT` | 301 to the lower case path |
| `curl -I http://127.0.0.1:3000/_vitrant/edit` | `cache-control: no-store`, `content-security-policy: frame-ancestors <your admin>` |
| `curl -i "http://127.0.0.1:3000/_vitrant/preview"` | 400, `The preview link carries no token.` |

## The page and the edit frame

Read this when you create the app files.

```ts file=app/routes.ts
import { index, type RouteConfig, route } from '@react-router/dev/routes'

export default [
  route('_vitrant/edit', 'routes/edit.tsx'),
  index('routes/page.tsx', { id: 'home' }),
  route('*', 'routes/page.tsx'),
] satisfies RouteConfig
```

The `index` line is necessary. The splat route `*` alone does not match `/`.

`lang` below is the `language` of the loader data. The loader of a Vitrant page gives the language of the text. The loader of your own route returns the `language` it is written in. `und` means that no language is known, for a page whose loader gives none. Never write a fixed language there, because the site settings decide the languages. A server that fills an HTML template in place of this component writes the language with `withDocumentLanguage(html, language)` of `@vitrant/react`.

```tsx file=app/root.tsx
import { VitrantConsentContext } from '@vitrant/react'
import { type ReactNode, useState } from 'react'
import { Links, Meta, Outlet, Scripts, useMatches } from 'react-router'
import styles from './app.css?url'
import { CookieBanner } from './vitrant/CookieBanner.tsx'
import { createLinkedConsent } from './vitrant/consent.ts'

export function links() {
  return [{ rel: 'stylesheet', href: styles }]
}

export function Layout({ children }: { readonly children: ReactNode }) {
  const matches = useMatches()
  const language = matches.map((match) => (match.loaderData as { language?: string } | undefined)?.language).find(Boolean)
  return (
    <html lang={language ?? 'und'} suppressHydrationWarning>
      <head>
        <meta charSet="utf-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1" />
        <Meta />
        <Links />
      </head>
      <body>
        {children}
        <Scripts />
      </body>
    </html>
  )
}

export default function App() {
  const [consent] = useState(createLinkedConsent)
  return (
    <VitrantConsentContext value={consent}>
      <Outlet />
      <CookieBanner question="May we set cookies for videos, maps, and page tests?" yes="Yes" no="No" />
    </VitrantConsentContext>
  )
}
```

[Consent for experiments](#consent-for-experiments) gives `app/vitrant/consent.ts` and `app/vitrant/CookieBanner.tsx`. The words of the banner here are examples.

`suppressHydrationWarning` is on `html`, because the edit page sets the language of the document in the browser.

### The catch-all route

This route answers every address that the CMS has. Add no catch-all route of your own to `app/routes.ts`, and no route with one parameter such as `route(':slug', ...)`. A route under a fixed prefix, such as `route('blog/:slug', ...)`, takes only the addresses under that prefix from this route. Use a prefix that the CMS has no pages under. Keep the one `route('*', ...)` that is below.

The loader runs on the server for each document. It returns data, a status, and headers, or it throws a redirect.

```tsx file=app/routes/page.tsx
import { data } from 'react-router'
import { loadPage } from '../../server/page.server.ts'
import { EntryPage } from '../vitrant/EntryPage.tsx'
import type { Route } from './+types/page'

export async function loader({ request, url }: Route.LoaderArgs) {
  const found = await loadPage(request, url)
  if (found instanceof Response) {
    throw found
  }
  return data(found.data, { status: found.status, headers: found.headers })
}

export function headers({ loaderHeaders }: Route.HeadersArgs) {
  return loaderHeaders
}

export function meta({ loaderData }: Route.MetaArgs) {
  if (loaderData?.kind !== 'page') {
    return [{ name: 'robots', content: 'noindex, nofollow' }]
  }
  const { head } = loaderData.page.state
  return [
    ...(head.title === undefined ? [] : [{ title: head.title }]),
    ...head.meta,
    ...head.link.map((link) =>
      link.rel === 'canonical'
        ? { tagName: 'link' as const, rel: link.rel, href: link.href }
        : { tagName: 'link' as const, rel: link.rel, hrefLang: link.hreflang, href: link.href },
    ),
    ...head.script.map((script) => ({ 'script:ld+json': JSON.parse(script.innerHTML) })),
  ]
}

export default function Page({ loaderData }: Route.ComponentProps) {
  if (loaderData.kind === 'missing') {
    return (
      <main className="notice">
        <h1>Page not found</h1>
        <a href={loaderData.home}>Go to the start page</a>
        {loaderData.search === undefined ? null : <a href={loaderData.search}>Search the site</a>}
      </main>
    )
  }
  if (loaderData.kind === 'preview-ended') {
    return (
      <main className="notice">
        <h1>{loaderData.end === 'launch-closed' ? 'This preview is closed' : 'This preview ended'}</h1>
        <p>Ask for a new preview link.</p>
        <a href="/_vitrant/leave-preview?to=/">Go to the website</a>
      </main>
    )
  }
  return <EntryPage data={loaderData} />
}
```

- Keep `headers()`. Without it, React Router drops the headers of the loader, and the cache rules are lost.
- Draw your own words in the pages for "not found" and "preview ended". The page for "not found" shows only when the site has no published 404 page at the path `/404`.
- Always give a way on from that page: a link to the home page, and to the search results page when the site has search, see [core/editing.md](core/editing.md#look-and-layout).

### server/page.server.ts

`loadPage()` chooses the read for the request.

| Request | Read | Render mode |
| --- | --- | --- |
| A live address | The published page | `production` |
| A live address in a frame with the preview cookie | The draft of that address | `preview` |
| `/_vitrant/preview/<entry id>` with the cookie | The draft of that entry | `preview` |
| Below `/_vitrant/site-preview/` with the cookie | The page as the launch leaves it | `preview` |

```ts file=server/page.server.ts step
import {
  cookieFromHeader,
  type DraftLookup,
  draftResolutionOf,
  fetchDraft,
  fileBaseUnder,
  fileNavigationOf,
  fromSitePreviewAddress,
  isSitePreviewAddress,
  livePageStateOf,
  PREVIEW_COOKIE,
  PREVIEW_END_CODES,
  pagePropsOf,
  previewTokenOf,
  type ResolveResponse,
  readSiteSettings,
  redirectCacheControl,
  redirectTargetOf,
  requestOriginOf,
  requestPageStateOf,
  resolveServed,
  type SiteSettings,
  sitePathUrl,
  sitePreviewAddress,
  sitePreviewAnswerOf,
  sitePreviewMenusOf,
  splitSiteAddress,
  unavailableOf,
  type VitrantPageProps,
  type VitrantPreviewEnd,
  type VitrantPublicConfig,
} from '@vitrant/react'
import { publicConfigOf, type ServerSettings, serverSettings, source } from './runtime.server.ts'
import { type Menus, previewedMenus, previewedPage, visitorMenus, visitorPage } from './visitor.server.ts'

export type PageData =
  | {
      readonly kind: 'page'
      readonly language: string
      readonly page: VitrantPageProps
      readonly config: VitrantPublicConfig
      readonly menus: Menus
      readonly settings: SiteSettings
    }
  | { readonly kind: 'missing'; readonly language: string; readonly home: string; readonly search?: string }
  | { readonly kind: 'preview-ended'; readonly language: string; readonly end: VitrantPreviewEnd }

export interface PageAnswer {
  readonly data: PageData
  readonly status: number
  readonly headers: Readonly<Record<string, string>>
}

export async function loadPage(request: Request, url: URL): Promise<PageAnswer | Response> {
  const settings = await serverSettings()
  const cookie = cookieFromHeader(request.headers.get('cookie'), PREVIEW_COOKIE)
  if (url.pathname.startsWith('/_vitrant/preview/')) {
    return entryPreview(request, settings, url.pathname.slice('/_vitrant/preview/'.length), cookie)
  }
  if (isSitePreviewAddress(url.pathname)) {
    return sitePreview(request, settings, url, cookie)
  }
  const framed = request.headers.get('sec-fetch-dest') === 'iframe'
  const token = previewTokenOf(cookie, { framed, byEntry: false, sitePreview: false })
  return token === undefined ? publishedPage(request, settings, url) : draftPage(request, settings, url, token)
}

async function publishedPage(request: Request, settings: ServerSettings, url: URL): Promise<PageAnswer | Response> {
  const split = splitSiteAddress(settings, url.pathname, url.search, settings.country)
  const resolution = await published(settings, split.path, split.locale)
  const moved = redirectOf(settings, split.locale, resolution)
  if (moved !== undefined) {
    return moved
  }
  if (resolution.snapshot === undefined) {
    return missing(settings, split.locale)
  }
  const decided = visitorPage(resolution.snapshot, request, settings, split.path)
  const state = livePageStateOf({ ...resolution, snapshot: decided.snapshot }, decided.snapshot, settings, split)
  return {
    status: resolution.kind === 'not-found' ? 404 : 200,
    headers: {
      ...(resolution.kind === 'not-found' ? {} : decided.headers),
      ...(decided.setCookie === undefined ? {} : { 'set-cookie': decided.setCookie }),
    },
    data: {
      kind: 'page',
      language: split.locale,
      page: { ...pagePropsOf(state, settings, split), ...(decided.experiments ? { experiments: decided.experiments } : {}) },
      config: publicConfigOf(settings),
      menus: visitorMenus(await source.menus(split.locale), request, settings),
      settings: await readSiteSettings(source, split.locale, { assetBaseUrl: settings.assetBaseUrl }),
    },
  }
}

async function draftPage(request: Request, settings: ServerSettings, url: URL, token: string): Promise<PageAnswer | Response> {
  const split = splitSiteAddress(settings, url.pathname, url.search, settings.country)
  const draft = await fetchDraft(settings.apiUrl, { siteId: settings.siteId, locale: split.locale, path: split.path, token }).catch(
    (): DraftLookup => ({ kind: 'not-found' }),
  )
  const live = await published(settings, split.path, split.locale)
  const resolution: ResolveResponse =
    draft.kind === 'page'
      ? draftResolutionOf(draft.snapshot, true, live, draft.launch, draft.viewAs)
      : draft.kind === 'render-failed'
        ? { ...live, renderMode: 'preview', draftIssues: draft.issues, framed: true }
        : live
  const moved = redirectOf(settings, split.locale, resolution)
  if (moved !== undefined) {
    return moved
  }
  return previewAnswer(request, settings, resolution, split, url.pathname)
}

async function entryPreview(
  request: Request,
  settings: ServerSettings,
  entryId: string,
  cookie: string | undefined,
): Promise<PageAnswer | Response> {
  const token = previewTokenOf(cookie, { framed: false, byEntry: true, sitePreview: false })
  const draft: DraftLookup =
    token === undefined
      ? { kind: 'not-found' }
      : await fetchDraft(settings.apiUrl, { entryId, token }).catch((): DraftLookup => ({ kind: 'not-found' }))
  if (draft.kind === 'token-rejected' || draft.kind === 'ended') {
    return ended(settings.defaultLocale, draft.kind === 'ended' ? PREVIEW_END_CODES.closed : PREVIEW_END_CODES.ended)
  }
  if (draft.kind !== 'page') {
    return missing(settings, settings.defaultLocale)
  }
  const { path, locale } = draft.snapshot
  const live = await published(settings, path ?? '/', locale)
  const framed = request.headers.get('sec-fetch-dest') === 'iframe'
  const resolution: ResolveResponse = {
    ...draftResolutionOf(draft.snapshot, framed, live, draft.launch, draft.viewAs),
    renderMode: 'preview',
  }
  const moved = redirectOf(settings, locale, resolution)
  if (moved !== undefined) {
    return moved
  }
  return previewAnswer(request, settings, resolution, { locale, path: path ?? '/' }, `/_vitrant/preview/${entryId}`)
}

async function sitePreview(
  request: Request,
  settings: ServerSettings,
  url: URL,
  cookie: string | undefined,
): Promise<PageAnswer | Response> {
  const inner = fromSitePreviewAddress(url.pathname)
  if (inner === undefined) {
    return missing(settings, settings.defaultLocale, true)
  }
  const split = splitSiteAddress(settings, inner, url.search, settings.country)
  const token = previewTokenOf(cookie, { framed: false, byEntry: false, sitePreview: true })
  const answer = await sitePreviewAnswerOf(
    {
      apiUrl: settings.apiUrl,
      siteId: settings.siteId,
      notFoundPath: settings.notFoundPath,
      path: split.path,
      locale: split.locale,
      token,
      now: Date.now(),
    },
    { send: fetch, live: (path, locale) => resolveServed(source, settings, path, locale).catch(() => undefined) },
  )
  if (answer.kind === 'ended') {
    return ended(split.locale, answer.end)
  }
  const resolution: ResolveResponse = { ...answer.resolution, renderMode: 'preview', sitePreview: true, framed: false }
  if (resolution.kind === 'redirect' || resolution.kind === 'file') {
    return missing(settings, split.locale, true)
  }
  const menus = await sitePreviewMenusOf(
    { apiUrl: settings.apiUrl, siteId: settings.siteId, locale: split.locale, token },
    { send: fetch, published: () => source.menus(split.locale) },
  )
  return previewAnswer(request, settings, resolution, split, url.pathname, menus)
}

async function previewAnswer(
  request: Request,
  settings: ServerSettings,
  resolution: ResolveResponse,
  split: { readonly locale: string; readonly path: string },
  address: string,
  menus?: Menus,
): Promise<PageAnswer> {
  if (resolution.snapshot === undefined) {
    return missing(settings, split.locale, resolution.sitePreview === true)
  }
  const { viewAs, ...rest } = resolution
  const decided = previewedPage(resolution.snapshot, viewAs)
  const { origin, hosted } = requestOriginOf(request.headers, { trustProxy: settings.trustProxy })
  const state = requestPageStateOf(
    { ...rest, snapshot: decided.snapshot, ...(viewAs === undefined ? {} : { viewedAs: viewAs.label }) },
    decided.snapshot,
    settings,
    { origin, hosted, pageUrl: `${origin}${address}` },
  )
  return {
    status: resolution.kind === 'not-found' ? 404 : 200,
    headers: { 'cache-control': 'no-store' },
    data: {
      kind: 'page',
      language: split.locale,
      page: { ...pagePropsOf(state, settings, split), ...(decided.experiments ? { experiments: decided.experiments } : {}) },
      config: publicConfigOf(settings),
      menus: previewedMenus(menus ?? (await source.menus(split.locale)), viewAs),
      settings: await readSiteSettings(source, split.locale, { assetBaseUrl: settings.assetBaseUrl }),
    },
  }
}

async function published(settings: ServerSettings, path: string, locale: string): Promise<ResolveResponse> {
  const resolution = await resolveServed(source, settings, path, locale)
  const unavailable = unavailableOf(resolution)
  if (unavailable !== undefined || resolution.kind === 'site-not-found') {
    throw new Response(unavailable?.statusMessage, { status: unavailable?.statusCode ?? 503 })
  }
  return resolution
}

function redirectOf(settings: ServerSettings, locale: string, resolution: ResolveResponse): Response | undefined {
  const headers = { 'cache-control': redirectCacheControl() }
  if (resolution.kind === 'redirect' && resolution.to !== undefined) {
    const location = encodeURI(redirectTargetOf(settings, locale, { ...resolution, to: resolution.to }))
    return new Response(null, { status: resolution.status ?? 301, headers: { ...headers, location } })
  }
  const file = fileNavigationOf(resolution, fileBaseUnder('/', settings.fileBaseUrl))
  return file === undefined ? undefined : new Response(null, { status: file.redirectCode, headers: { ...headers, location: file.to } })
}

function missing(settings: ServerSettings, language: string, inSitePreview = false): PageAnswer {
  const address = (path: string): string => {
    const url = sitePathUrl(settings, language, path)
    return inSitePreview ? sitePreviewAddress(url) : url
  }
  const { mode, resultsPath } = settings.search
  const search = mode === 'off' || resultsPath === undefined ? {} : { search: address(resultsPath) }
  return { status: 404, headers: {}, data: { kind: 'missing', language, home: address('/'), ...search } }
}

function ended(language: string, end: VitrantPreviewEnd): PageAnswer {
  return {
    status: end === PREVIEW_END_CODES.closed ? 410 : 403,
    headers: { 'cache-control': 'no-store' },
    data: { kind: 'preview-ended', language, end },
  }
}
```

[core/integration.md](core/integration.md#the-answers-of-a-draft-read) lists each answer of a draft read.

### EntryPage

This component draws the notice, the frame of the site, and the blocks.

```tsx file=app/vitrant/EntryPage.tsx
import {
  describeDraftIssues,
  type VitrantPageProps,
  VitrantSiteConfigProvider,
  VitrantSnapshotView,
  vitrantPageFactsOf,
  vitrantPreviewStateOf,
} from '@vitrant/react'
import type { PageData } from '../../server/page.server.ts'
import { imageWidths, registry } from './generated/registry.ts'
import { SiteFrame } from './SiteFrame.tsx'

export function EntryPage({ data }: { readonly data: Extract<PageData, { kind: 'page' }> }) {
  const { page, config, menus, settings } = data
  const { state, address, experiments } = page
  return (
    <VitrantSiteConfigProvider config={config}>
      <PreviewNotice page={page} />
      <SiteFrame menus={menus} settings={settings} route={address} locale={state.snapshot.locale} languages={<Languages page={page} />}>
        <VitrantSnapshotView
          snapshot={state.snapshot}
          registry={registry}
          imageWidths={imageWidths}
          renderMode={state.renderMode}
          assetBaseUrl={state.assetBaseUrl}
          route={address}
          page={vitrantPageFactsOf(state, experiments)}
          {...(experiments === undefined ? {} : { experiments })}
        />
      </SiteFrame>
    </VitrantSiteConfigProvider>
  )
}

function Languages({ page }: { readonly page: VitrantPageProps }) {
  const versions = page.state.languageVersions
  if (versions.length < 2) {
    return null
  }
  return (
    <nav aria-label="Language">
      <ul>
        {versions.map((version) => (
          <li key={version.locale}>
            <a
              href={version.href}
              hrefLang={version.locale}
              aria-current={version.locale === page.state.snapshot.locale ? 'true' : undefined}
            >
              {new Intl.DisplayNames([version.locale], { type: 'language' }).of(version.locale)}
            </a>
          </li>
        ))}
      </ul>
    </nav>
  )
}

function PreviewNotice({ page }: { readonly page: VitrantPageProps }) {
  const preview = vitrantPreviewStateOf(page.state, { path: page.address, basePath: '/' })
  if (!preview.isPreview) {
    return null
  }
  return (
    <aside className="preview-notice" aria-label="Preview">
      <p>
        {preview.sitePreview ? `You see the preview of ${preview.launch?.name ?? 'the site'}.` : 'You see a draft that is not published.'}
        {preview.viewedAs === undefined ? null : ` Viewed as ${preview.viewedAs}.`}
        {preview.issues.length === 0 ? null : ` ${describeDraftIssues(preview.issues)}`}
      </p>
      <a href={preview.leaveUrl}>Leave preview</a>
    </aside>
  )
}
```

`VitrantSnapshotView` adds no element of its own. `route` is the address of the page. `page` gives blocks the facts of `vitrantPageOf()`.

### SiteFrame

The published page and the edit page draw the same header and footer. The header is a `header` element and the footer is a `footer` element, so that the right-click menu of the admin finds them.

**Example only.** The keys `primary` and `footer`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

```tsx file=app/vitrant/SiteFrame.tsx
import {
  type EntrySnapshot,
  hasText,
  sitePathUrl,
  useVitrantPublicConfig,
  VitrantSnapshotView,
  vitrantSettingsAssetUrl,
} from '@vitrant/react'
import type { ReactNode } from 'react'
import { imageWidths, registry } from './generated/registry.ts'

export interface SiteFrameProps {
  readonly menus: Readonly<Record<string, EntrySnapshot>>
  readonly settings: Readonly<Record<string, unknown>>
  readonly route: string
  readonly locale: string
  readonly languages?: ReactNode
  readonly children: ReactNode
}

export function SiteFrame(props: SiteFrameProps) {
  const config = useVitrantPublicConfig()
  const header = Object.values(props.menus).find((menu) => menu.properties['key'] === 'primary')
  const footerMenu = Object.values(props.menus).find((menu) => menu.properties['key'] === 'footer')
  const footer = props.settings['footerText']
  const name = props.settings['siteName']
  const brand = hasText(name) ? name : 'Home'
  const logo = vitrantSettingsAssetUrl(props.settings, props.settings['logo'])
  const menuView = (menu: EntrySnapshot) => (
    <VitrantSnapshotView
      snapshot={menu}
      registry={registry}
      imageWidths={imageWidths}
      assetBaseUrl={config.assetBaseUrl}
      route={props.route}
    />
  )
  return (
    <>
      <header className="site-header">
        <a href={sitePathUrl(config, props.locale, '/')}>{logo === undefined ? brand : <img src={logo} alt={brand} />}</a>
        {header === undefined || header.root.length === 0 ? null : (
          <nav aria-label="Main">
            <ul>{menuView(header)}</ul>
          </nav>
        )}
        {props.languages}
      </header>
      <main>{props.children}</main>
      {footerMenu === undefined && !hasText(footer) ? null : (
        <footer>
          {footerMenu === undefined || footerMenu.root.length === 0 ? null : (
            <nav aria-label="Footer">
              <ul>{menuView(footerMenu)}</ul>
            </nav>
          )}
          {hasText(footer) ? <p>{footer}</p> : null}
        </footer>
      )}
    </>
  )
}
```

### The edit page

The editor loads `/_vitrant/edit?route=&locale=&kind=&template=` in a frame. The route renders only in the browser, because an edit session needs `window`.

```tsx file=app/routes/edit.tsx
import { type VitrantPublicConfig, VitrantSiteConfigProvider } from '@vitrant/react'
import { useEffect, useState } from 'react'
import { publicConfigOf, serverSettings } from '../../server/runtime.server.ts'
import { EditCanvas } from '../vitrant/EditCanvas.tsx'
import type { Route } from './+types/edit'

export async function loader() {
  return { config: publicConfigOf(await serverSettings()) as VitrantPublicConfig }
}

export function meta() {
  return [{ title: 'Edit' }, { name: 'robots', content: 'noindex, nofollow' }]
}

export default function Edit({ loaderData }: Route.ComponentProps) {
  const [inBrowser, setInBrowser] = useState(false)
  useEffect(() => setInBrowser(true), [])
  return inBrowser ? (
    <VitrantSiteConfigProvider config={loaderData.config}>
      <EditCanvas config={loaderData.config} />
    </VitrantSiteConfigProvider>
  ) : null
}
```

```tsx file=app/vitrant/EditCanvas.tsx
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
  queryText,
  resolveSettings,
  type SessionState,
  type SiteSettings,
  sitePathUrl,
  type VitrantPublicConfig,
} from '@vitrant/react'
import { useVitrantMenus, useVitrantSettings, VitrantEditView } from '@vitrant/react/edit'
import { useEffect, useMemo, useRef, useState } from 'react'
import manifest from './generated/manifest.json'
import { imageWidths, registry } from './generated/registry.ts'
import { SiteFrame } from './SiteFrame.tsx'

export function EditCanvas({ config }: { readonly config: VitrantPublicConfig }) {
  const query = useMemo(() => Object.fromEntries(new URLSearchParams(window.location.search)), [])
  const locale = editLocaleOf(config, query)
  const route = editPathOf(config, query)
  const kind = queryText(query['kind'])
  const framed = window.parent !== window
  const root = useRef<HTMLDivElement>(null)
  const [session, setSession] = useState<EditSession>()
  const [state, setState] = useState<SessionState>()
  const [draftSettings, setDraftSettings] = useState<SiteSettings>()
  const [shownRoute, setShownRoute] = useState(route)
  const menus = useVitrantMenus(locale) ?? {}
  const publishedSettings = useVitrantSettings(locale) ?? {}

  useEffect(() => {
    document.documentElement.lang = locale
    const style = document.createElement('style')
    style.textContent = EDIT_PAGE_STYLES
    document.head.append(style)
    return () => style.remove()
  }, [locale])

  useEffect(() => {
    if (!framed || root.current === null) {
      return undefined
    }
    const opened = createEditSession({
      transport: createWindowTransport({
        self: window,
        peer: window.parent,
        allowedOrigins: config.adminOrigins,
        peerOriginHint: parentOriginHint(window),
      }),
      frontendId: config.frontendId,
      deploymentId: config.deploymentId,
      route,
      root: root.current,
      window,
    })
    opened.onState(setState)
    opened.subscribe((_roots, edit) => {
      setShownRoute(edit.path ?? route)
      const values = kind === 'settings' ? edit.properties : edit.settings
      setDraftSettings(
        values === undefined
          ? undefined
          : resolveSettings(values, {
              assets: edit.assets,
              links: edit.links,
              assetToken: edit.assetToken,
              assetBaseUrl: config.assetBaseUrl,
            }),
      )
    })
    setSession(opened)
    return () => {
      opened.dispose()
      setSession(undefined)
    }
  }, [framed, config, route, kind])

  const status = describeSessionState(state, framed)
  const view =
    session === undefined ? null : (
      <VitrantEditView
        session={session}
        registry={registry}
        site={{
          siteId: asSiteId(config.siteId),
          locale,
          route,
          assetBaseUrl: config.assetBaseUrl,
          manifest: manifest as unknown as Manifest,
          imageWidths,
        }}
      />
    )
  return (
    <div className="vitrant-edit-page">
      <p className="vitrant-edit-page__status" role="status" hidden={status.length === 0}>
        {status}
      </p>
      <div ref={root}>
        <SiteFrame
          menus={kind === 'menu' ? {} : menus}
          settings={draftSettings ?? publishedSettings}
          route={sitePathUrl(config, locale, shownRoute)}
          locale={locale}
        >
          {kind === 'menu' ? (
            <nav aria-label="Menu">
              <ul>{view}</ul>
            </nav>
          ) : (
            view
          )}
        </SiteFrame>
      </div>
    </div>
  )
}
```

The canvas does these tasks. Keep each of them.

| Task | Code |
| --- | --- |
| Take the language and the path from the query | `editLocaleOf()`, `editPathOf()` |
| Add the styles of the editor | `EDIT_PAGE_STYLES` |
| Talk only to your admin | `createWindowTransport()` with `config.adminOrigins` |
| Give the session the element that holds the blocks | `root` of `createEditSession()` |
| End the session when the page goes away | `session.dispose()` |
| Draw the draft | `VitrantEditView` |
| Give the frame the address of the page with its language, also after a move or a rename | `sitePathUrl()`, `edit.path` in `session.subscribe()` |
| Show the draft settings in the frame | `session.subscribe()` and `resolveSettings()` |
| Show a menu entry inside a `nav` and `ul` | `kind === 'menu'` |

Give the element that holds `VitrantEditView` a minimum height of at least 240 px, with a class of your own on it. For an entry without blocks, the admin draws a box 180 px high, 24 px below your `header` element, and it covers your footer if the element is lower.

The settings of a draft arrive in `edit.settings` on a page, and in `edit.properties` when the editor edits the settings entry itself. `useVitrantSettings()` returns only the published settings in this setup.

To verify, open a page in the admin editor. Select a block, type into a text, add a block with the button of a slot, drag a block, and right-click a block. [core/editing.md](core/editing.md#verify-your-frontend) has the full list.

## Write a block

Read this when you add a block that editors can place.

A block is two files with the same base name in `app/vitrant/blocks/`: `<type>.schema.ts` and `<type>.tsx`. The schema says which fields an editor fills. The component is the default export and draws them. A schema without a component stops the build, and so does a schema with two. A template schema has no component. [core/content-model.md](core/content-model.md#block-schemas) describes every key of a schema.

```ts
interface BlockProps {
  readonly node: ProjectedNode
  readonly context: BlockContext
}
```

`node.props` holds the field values by name. Each value is `unknown`. `context` holds the language, the render mode, and the helpers for links and assets, see [core/content-model.md](core/content-model.md#the-block-context).

After you add or change a schema, run `npm run vitrant:generate` to renew the registry, and `npm run vitrant:push` to renew the manifest in Vitrant.

### Mark the elements

`annotatorOf(props)` returns a function. Call it without a name for the block element, and with a field name for the element of an inline field or of an image field. Outside edit mode it returns an empty object.

- Always spread `annotate()` on the root element of the block, because a click selects the block there.
- Always keep the element of an inline field in edit mode, also when the field is empty, because the editor types into it.
- Never put other elements or text inside the element of an inline field.
- Always spread `annotate('image')`, with the key of the field, on the element that shows an image field: the `img`, a `picture`, or a `video`. Never put it on a wrapper around the `img`. The mark makes the picture selectable on the canvas, and it lets the **Edit photo** dialog show the picture in the frame that the page draws it in, with the `object-fit` and `object-position` of the element. For a CSS background, put it on the element that paints it, and the dialog assumes `cover` and uses the focal point. It exists only in edit mode, so production markup stays clean.
- Mark only an image field of the block itself, and not the picture of another entry, such as the cover of an article in a list. When the block draws a placeholder for an empty image field in edit mode, mark the placeholder.
- In edit mode, never put an inline field inside a `<button>` or a `<summary>`, because a typed space presses it, see [core/editing.md](core/editing.md#the-element-of-an-inline-field).
- Add the CSS of [Empty fields](core/editing.md#empty-fields) to your global stylesheet, because the editor sets `display: inline-block` on an empty field, also on a heading or a table cell.

### A block with a heading, a text, and a link

```ts file=app/vitrant/blocks/hero.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'hero',
  label: 'Hero',
  description: 'The headline of a page with a short introduction and one link.',
  useWhen: 'Use it as the first block of a page.',
  schemaVersion: 1,
  category: 'layout',
  placeholder: 'Write the headline.',
  titleField: 'title',
  fields: {
    title: {
      type: 'text',
      required: true,
      inline: true,
      max: 80,
      label: 'Headline',
      description: 'The largest words of the page.',
      example: 'Bikes that last',
      semantics: { role: 'heading', level: 1 },
    },
    intro: {
      type: 'text',
      inline: true,
      multiline: true,
      max: 240,
      label: 'Introduction',
      description: 'One or two sentences below the headline.',
      example: 'We repair and sell city bikes in the old town.',
      semantics: { role: 'summary' },
    },
    link: {
      type: 'link',
      kinds: ['internal', 'external'],
      label: 'Link',
      description: 'The page the link below the introduction opens.',
      semantics: { role: 'primaryLink' },
    },
    linkText: {
      type: 'text',
      inline: true,
      max: 40,
      label: 'Link text',
      description: 'The words of the link. A link without words does not show.',
      example: 'Read about us',
      semantics: { role: 'none' },
    },
  },
}

export default schema
```

```tsx file=app/vitrant/blocks/hero.tsx
import { annotatorOf, type BlockProps, hasText, isEditMode, isLinkRef } from '@vitrant/react'

export default function Hero(props: BlockProps) {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const editing = isEditMode(context)
  const { title, intro, linkText } = node.props
  const link = isLinkRef(node.props['link']) ? context.resolveLink(node.props['link']) : undefined
  return (
    <header className="hero" {...annotate()}>
      <h1 {...annotate('title')}>{hasText(title) ? title : null}</h1>
      {hasText(intro) || editing ? <p {...annotate('intro')}>{hasText(intro) ? intro : null}</p> : null}
      {link !== undefined && (hasText(linkText) || editing) ? (
        <a className="button" href={link.href} rel={link.rel?.join(' ')}>
          <span {...annotate('linkText')}>{hasText(linkText) ? linkText : null}</span>
        </a>
      ) : null}
    </header>
  )
}
```

### A block with a slot

```ts file=app/vitrant/blocks/section.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'section',
  label: 'Section',
  description: 'A part of a page with a heading and its own blocks.',
  useWhen: 'Use it to group text and images below one heading.',
  schemaVersion: 1,
  category: 'layout',
  placeholder: 'Write the heading of the section.',
  titleField: 'title',
  fields: {
    title: {
      type: 'text',
      inline: true,
      max: 80,
      label: 'Heading',
      description: 'Shown above the blocks of the section.',
      example: 'Our workshop',
      semantics: { role: 'heading', level: 2 },
    },
  },
  slots: {
    items: {
      label: 'Blocks of the section',
      allow: ['rich-text', 'image'],
      max: 12,
      addLabel: 'Add block to section',
    },
  },
}

export default schema
```

```tsx file=app/vitrant/blocks/section.tsx
import { annotatorOf, type BlockProps, hasText, isEditMode, VitrantSlot } from '@vitrant/react'

export default function Section(props: BlockProps) {
  const annotate = annotatorOf(props)
  const { title } = props.node.props
  return (
    <section className="section" {...annotate()}>
      {hasText(title) || isEditMode(props.context) ? <h2 {...annotate('title')}>{hasText(title) ? title : null}</h2> : null}
      <VitrantSlot {...props} name="items" />
    </section>
  )
}
```

`VitrantSlot` draws the child blocks. In edit mode it adds one `div` with the marks of the slot. When your own container must carry the marks, spread `slotAnnotatorOf(props)('items')` on it and pass `annotated` to `VitrantSlot`.

The editor gives an empty slot element `display: block` and a minimum height of 40 px, and no width. Where the width of your container comes from its content, such as in a flex row, set it on your own class, such as `.section-items:empty { min-inline-size: 8rem; }`. A slot of width zero takes no click and no drop.

### A rich text block

```ts file=app/vitrant/blocks/rich-text.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'rich-text',
  label: 'Text',
  description: 'Paragraphs, headings, lists, and links.',
  useWhen: 'Use it for running text.',
  schemaVersion: 1,
  category: 'text',
  placeholder: 'Write the text.',
  fields: {
    body: {
      type: 'richtext',
      required: true,
      inline: true,
      nodes: ['paragraph', 'heading', 'bulletList', 'orderedList', 'listItem'],
      marks: ['bold', 'italic', 'link'],
      label: 'Body text',
      description: 'The words of this block.',
      semantics: { role: 'body' },
    },
  },
}

export default schema
```

```tsx file=app/vitrant/blocks/rich-text.tsx
import { annotatorOf, type BlockProps, VitrantRichText } from '@vitrant/react'

export default function RichText(props: BlockProps) {
  const annotate = annotatorOf(props)
  return (
    <div className="text" {...annotate()}>
      <div {...annotate('body')}>
        <VitrantRichText value={props.node.props['body']} />
      </div>
    </div>
  )
}
```

### An image block

`sizes` describes the layout of the sample. Do not copy the value: give the real width of the image in your layout.

```ts file=app/vitrant/blocks/image.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'image',
  label: 'Image',
  description: 'One picture with an optional caption.',
  useWhen: 'Use it for a photo or a drawing.',
  schemaVersion: 1,
  category: 'media',
  placeholder: 'Pick an image.',
  fields: {
    image: {
      type: 'asset',
      accept: ['image'],
      required: true,
      label: 'Image',
      description: 'The picture of this block.',
      semantics: { role: 'media' },
    },
    caption: {
      type: 'text',
      inline: true,
      max: 160,
      label: 'Caption',
      description: 'A line below the picture.',
      example: 'The workshop in May.',
      semantics: { role: 'none' },
    },
  },
  breakpoints: [640, 1024, 1536],
}

export default schema
```

```tsx file=app/vitrant/blocks/image.tsx
import { annotatorOf, type BlockProps, blockImageOf, hasText, isEditMode } from '@vitrant/react'

export default function Image(props: BlockProps) {
  const annotate = annotatorOf(props)
  const editing = isEditMode(props.context)
  const { caption } = props.node.props
  const image = blockImageOf(props, props.node.props['image'], { sizes: '(min-width: 48rem) 46rem, 100vw' })
  if (image === undefined && !editing) {
    return null
  }
  return (
    <figure className="image" {...annotate()}>
      {image === undefined ? (
        <div {...annotate('image')}>No image</div>
      ) : (
        <img {...image.attributes} alt={image.attributes.alt} {...annotate('image')} />
      )}
      {hasText(caption) || editing ? <figcaption {...annotate('caption')}>{hasText(caption) ? caption : null}</figcaption> : null}
    </figure>
  )
}
```

### What a block must handle

| Case | What the block does |
| --- | --- |
| An empty field | Draw nothing for it in `production` and `preview`. Keep the element in `edit` |
| A link to an unpublished page | `context.resolveLink()` returns `undefined`. Draw the words without a link |
| A listing with no item | Hide the block for visitors. Keep it in `edit` |
| An image that is not set | `blockImageOf()` returns `undefined` |
| A block type without a component | The package draws nothing for visitors, and a placeholder in edit mode |
| A component that throws | The package keeps the rest of the page and reports the failure to the editor |

A short block between other blocks, such as a table row or a menu link, gets the toolbar of the editor inside it, over its text. In edit mode, give it at least 48 px of space above the text with a class of your own. See [core/editing.md](core/editing.md#the-toolbar-of-a-short-block).

More block patterns are in [next/blocks.md](next/blocks.md#write-a-block): a choice field, numbers, dates, lists, and the value readers. They use the same package and run in this setup with these changes.

| In next/blocks.md | In this project |
| --- | --- |
| `SiteLink` | A plain `a` element with the same attributes |
| `'use client'` at the top of a file | Remove the line |
| A path `src/blocks/Name.tsx` | `app/vitrant/blocks/<type>.tsx` |
| An import of `@vitrant/react/next` or of `next/` | Not available. Use the samples of this file |

## Render content

Read this when a block shows rich text, tables, images, links, embeds, or forms.

| Content | Use | Notes |
| --- | --- | --- |
| Rich text | `VitrantRichText` | Pass `components` to change elements, see [next/render.md](next/render.md#rich-text) |
| Table | `VitrantTable` | See [next/render.md](next/render.md#tables) |
| Image of an asset field | `blockImageOf()`, then `img` with `image.attributes` | The address carries a signature. Never change its query |
| Image outside a block | `vitrantImageOf()` | Needs a render environment |
| Link field | `context.resolveLink()` | Returns `{ href, external, rel? }`. `rel` is a list, so write `rel={link.rel?.join(' ')}` |
| Embed, such as a video | `useVitrantEmbed()` | It loads a provider only after consent, see [next/render.md](next/render.md#embeds-and-consent) |
| Form | `formSubmitterOf()`, `readFormValues()` | It posts to `/_vitrant/forms`, see [next/render.md](next/render.md#forms) |
| Field of a form | `useVitrantFormInput(node, key)`, `formInputAttributes()` | One input of a form from a field of the type `form-input`, see [next/render.md](next/render.md#forms) |

[core/delivery/rendering.md](core/delivery/rendering.md#rendering-helpers) has the rules behind each helper.

A form block needs these things in this frontend, in addition to the sample of [next/render.md](next/render.md#forms):

- Call `formSubmitterOf(context)` with the whole context of the block. It sends the content path of the entry, which the render environment of `VitrantSnapshotView` holds. On a page in a second language the address of the visitor differs from that path.
- A field without a name draws nothing for a visitor, and a notice in edit mode, as the sample of [next/render.md](next/render.md#forms) shows.
- Always pass `startedAt`, the time at which the form appeared. The helper does not fill it.
- `formSubmitterOf()` takes no menu key. For a form in a menu, call `submitVitrantForm()` of `@vitrant/react` and set `menu`.
- Set `noValidate` on the `form` element. Then the browser shows no bubbles of its own, and the messages of the issues are the only messages.
- Show the `message` of the whole form only when the answer has no `issues`. For an issue with a field, show only the message at the field.
- The result is `{ ok: true, message? }` or `{ ok: false, code, message, issues, refusal? }`. Show `message` in place of your own thank-you text and `refusal` in place of your own failure line, as the sample of [next/render.md](next/render.md#forms) does. Draw both as text, never with `dangerouslySetInnerHTML`.
- `useVitrantFormInput(node, key)` is a plain function, not a React hook. It calls no hook, so a server block can call it, and you can call it inside a condition. It returns the value of the field `key`, or `undefined` when the value is not complete or an earlier field of the form has the same name. Draw nothing for a visitor then.
- `readFormValues()` skips a radio input that is not selected. A group of radio inputs gives the value of the selected input, and nothing when none is selected.

- Always set `breakpoints` in the schema of an image block, because they are the widths of `srcset`.
- Never use an image component that rewrites the address, because the changed address answers 401.
- The browser must reach the asset base. When the API is private, set `VITRANT_ASSET_BASE_URL` to a public address.

To verify, open a page with an image. The `img` has a `srcset` with the widths of the schema, and each address loads.

## Templates, menus, settings, and collections

Read this when you declare what editors can create.

To fill a template with content of another system, a script uses the import calls of [core/import.md](core/import.md).

A template is one file `app/vitrant/templates/<name>.schema.ts`. [core/content-model.md](core/content-model.md#templates) lists the keys.

A template field is never typed on the page. The editor changes the title, the description, a date, and every other template field in the panel at the right side, while no block is selected. For a headline and a date on an article page, choose one way:

- The editor writes them once, in the panel: draw them from `context.entry.properties` in a block, which holds the draft values on the edit page. Give that template no block with a headline of its own.
- The editor types the headline on the page: use an inline field of a block, and require the block with `root.require`. The page title is then a second value for the browser tab, search results, and lists.

### A page template

```ts file=app/vitrant/templates/page.schema.ts
import type { TemplateSchema } from '@vitrant/react'

const schema: TemplateSchema = {
  name: 'page',
  label: 'Page',
  description: 'A page of the website.',
  schemaVersion: 1,
  kind: 'page',
  titleField: 'title',
  fields: {
    title: {
      type: 'text',
      required: true,
      max: 120,
      label: 'Title',
      description: 'The name of the page in the browser tab and in search results.',
      example: 'About us',
      semantics: { role: 'none' },
    },
    description: {
      type: 'text',
      max: 200,
      label: 'Description',
      description: 'The summary that search results show.',
      example: 'Who repairs your bike and when the shop is open.',
      semantics: { role: 'summary' },
    },
  },
  root: { label: 'Page content', allow: ['hero', 'section', 'rich-text', 'image', 'article-list'], max: 40 },
}

export default schema
```

`root.allow` lists the blocks that an editor can add at the top level of a page. Add each new block type here, or to a slot.

### A collection and its list block

A data template with `ownPage: true` has entries with their own address. The collection in `vitrant.config.ts` gives them a list in the admin.

```ts file=app/vitrant/templates/article.schema.ts
import type { TemplateSchema } from '@vitrant/react'

const schema: TemplateSchema = {
  name: 'article',
  label: 'Article',
  description: 'A dated article that the article list picks up by itself.',
  schemaVersion: 1,
  kind: 'data',
  ownPage: true,
  titleField: 'title',
  fields: {
    title: {
      type: 'text',
      required: true,
      max: 120,
      label: 'Title',
      description: 'The name of the article.',
      example: 'Choose a chain that lasts',
      semantics: { role: 'none' },
    },
    publishedAt: {
      type: 'date',
      withTime: false,
      required: true,
      label: 'Published on',
      description: 'The article list sorts by this day.',
    },
  },
  root: { label: 'Article content', allow: ['rich-text', 'image'], max: 40 },
}

export default schema
```

```ts file=app/vitrant/blocks/article-list.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'article-list',
  label: 'Article list',
  description: 'A list of articles that fills itself when an article is published.',
  useWhen: 'Use it to show the newest articles on a page.',
  schemaVersion: 1,
  category: 'listing',
  placeholder: 'The articles appear here once you pick how many to show.',
  fields: {
    title: {
      type: 'text',
      inline: true,
      max: 80,
      label: 'Heading',
      description: 'Shown above the list.',
      example: 'Latest articles',
      semantics: { role: 'heading', level: 2 },
    },
    articles: {
      type: 'query',
      required: true,
      maxLimit: 20,
      fixed: { filters: { templates: ['article'] }, sort: { field: 'publishedAt', direction: 'desc' } },
      label: 'Articles to show',
      description: 'Pick how many articles the list shows.',
    },
  },
}

export default schema
```

```tsx file=app/vitrant/blocks/article-list.tsx
import { annotatorOf, type BlockProps, hasText, isEditMode, isResolvedListing, type ListingItem, vitrantPageOf } from '@vitrant/react'

export default function ArticleList(props: BlockProps) {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const editing = isEditMode(context)
  const { title, articles } = node.props
  const items = isResolvedListing(articles) ? articles.items : []
  const base = vitrantPageOf(context)?.basePath ?? ''
  if (items.length === 0 && !editing) {
    return null
  }
  return (
    <section className="articles" {...annotate()}>
      {hasText(title) || editing ? <h2 {...annotate('title')}>{hasText(title) ? title : null}</h2> : null}
      {items.length === 0 ? (
        <p>The articles appear here after the next save.</p>
      ) : (
        <ul>
          {items.map((item) => (
            <li key={item.entryId}>
              <ArticleLink item={item} base={base} />
            </li>
          ))}
        </ul>
      )}
    </section>
  )
}

function ArticleLink({ item, base }: { readonly item: ListingItem; readonly base: string }) {
  const title = hasText(item.properties['title']) ? item.properties['title'] : item.entryId
  if (item.path === undefined) {
    return <span>{title}</span>
  }
  return <a href={item.path.startsWith('/') ? `${base}${item.path}` : item.path}>{title}</a>
}
```

Publish fills `articles` with the items. `item.path` is the public address with its language prefix. It is absolute for another domain.

### Menus

A menu entry has a `key`. Your layout shows the menu in a fixed place by that key.

**Example only.** The key `primary`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

```ts file=app/vitrant/templates/menu.schema.ts
import { MENU_KEY_PATTERN, type TemplateSchema } from '@vitrant/react'

const schema: TemplateSchema = {
  name: 'menu',
  label: 'Menu',
  description: 'A list of links that the website shows in a fixed place.',
  schemaVersion: 1,
  kind: 'menu',
  titleField: 'title',
  fields: {
    title: {
      type: 'text',
      required: true,
      max: 80,
      label: 'Title',
      description: 'The name of the menu in the admin.',
      example: 'Header',
      semantics: { role: 'none' },
    },
    key: {
      type: 'text',
      required: true,
      max: 40,
      pattern: MENU_KEY_PATTERN.source,
      label: 'Key',
      description: 'The place of the menu on the website. The header shows the menu with the key "primary".',
      example: 'primary',
      semantics: { role: 'none' },
    },
  },
  root: { label: 'Links', itemType: 'menu-item', allow: ['menu-item'], max: 20 },
}

export default schema
```

```ts file=app/vitrant/blocks/menu-item.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'menu-item',
  label: 'Menu link',
  description: 'One link of a menu.',
  schemaVersion: 1,
  internal: true,
  placeholder: 'Write the words of the link.',
  titleField: 'label',
  fields: {
    label: {
      type: 'text',
      required: true,
      inline: true,
      max: 40,
      label: 'Link text',
      description: 'The words a visitor clicks.',
      example: 'About us',
      semantics: { role: 'none' },
    },
    link: {
      type: 'link',
      kinds: ['internal', 'external'],
      label: 'Link',
      description: 'The page the link opens.',
      semantics: { role: 'primaryLink' },
    },
  },
}

export default schema
```

```tsx file=app/vitrant/blocks/menu-item.tsx
import { annotatorOf, type BlockProps, hasText, isEditMode, isLinkRef } from '@vitrant/react'

export default function MenuItem(props: BlockProps) {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const { label } = node.props
  const link = isLinkRef(node.props['link']) ? context.resolveLink(node.props['link']) : undefined
  if (!hasText(label) && !isEditMode(context)) {
    return null
  }
  const text = <span {...annotate('label')}>{hasText(label) ? label : null}</span>
  return (
    <li {...annotate()}>
      {link === undefined ? (
        text
      ) : (
        <a href={link.href} rel={link.rel?.join(' ')} aria-current={link.href === context.route ? 'page' : undefined}>
          {text}
        </a>
      )}
    </li>
  )
}
```

`internal: true` keeps the menu link out of the block list of pages. `root.itemType` names the block that the menu editor adds.

`SiteFrame` finds the menu with `properties.key === 'primary'` and draws it with `VitrantSnapshotView`. A site can have no such menu. Then draw no navigation. `primary` is an example. First read the menus that the site has and use their keys. Write the key into the description of the template.

To verify: in the admin, create a **Menu** with the key `primary`, add a link, publish, and reload the page.

### Settings

```ts file=app/vitrant/templates/site-settings.schema.ts
import type { TemplateSchema } from '@vitrant/react'

const schema: TemplateSchema = {
  name: 'site-settings',
  label: 'Site settings',
  description: 'Values of the whole website. Everything here is public.',
  schemaVersion: 1,
  kind: 'settings',
  fields: {
    siteName: {
      type: 'text',
      max: 40,
      label: 'Name on your website',
      description: 'Shown as the home link in the header.',
      semantics: { role: 'none' },
    },
    logo: { type: 'asset', accept: ['image'], label: 'Logo', description: 'Shown in the header in place of the name.' },
    footerText: {
      type: 'text',
      max: 160,
      label: 'Footer text',
      description: 'The line at the end of every page.',
      example: 'Mill Lane 4, open Tuesday to Saturday.',
      semantics: { role: 'none' },
    },
  },
  root: { allow: [] },
}

export default schema
```

A template of kind `settings` declares values for the whole site. Each site has one settings entry. Read the values on the server with `readSiteSettings()`, as `server/page.server.ts` does. `SiteFrame` reads the name, the logo, and the footer text from them. Never give a settings field a `default` with a name, an address, or a text of one business. Vitrant stores the default as the value of the site.

- Never put a secret into a settings field, because each visitor can read it.

To verify: change the footer text in the site settings, publish, and reload the page.

### Header and footer

Read this when you build the header or the footer of the site. [Header and footer](./core/content-model.md#header-and-footer) holds the parts and the rules that do not depend on the framework.

| Part | Where it is in this file |
| --- | --- |
| The header, the page, and the footer in one component | [SiteFrame](#siteframe) |
| The template of a menu, for the header and for the footer | [Menus](#menus) |
| The name, the logo, and the footer text | [Settings](#settings) |
| The page on the edit page | [The edit page](#the-edit-page) |

`SiteFrame` finds the menus by the key of each entry, `primary` for the header and `footer` for the footer, and draws each with `VitrantSnapshotView` in a `nav` inside the `header` element and the `footer` element. It draws no region for a menu that is missing or empty. On the edit page, `SiteFrame` draws the published menus around the draft. While an editor edits a menu, it draws no published menu, and the draft menu stands in the page.

The generic template of [Menus](#menus) serves any key. A template for the footer alone gives the footer its own name, limits, and blocks.

**Example only.** The key `footer`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

```ts file=app/vitrant/templates/site-footer.schema.ts
import { MENU_KEY_PATTERN, type TemplateSchema } from '@vitrant/react'

const schema: TemplateSchema = {
  name: 'site-footer',
  label: 'Footer menu',
  description: 'The links at the end of every page, such as the imprint and the privacy page.',
  schemaVersion: 1,
  kind: 'menu',
  titleField: 'title',
  fields: {
    title: {
      type: 'text',
      required: true,
      max: 60,
      label: 'Name',
      description: 'The name that editors see in the list of menus.',
      example: 'Footer',
      semantics: { role: 'none' },
    },
    key: {
      type: 'text',
      required: true,
      max: 40,
      pattern: MENU_KEY_PATTERN.source,
      label: 'Place',
      description: 'The place on the site that shows this menu. The footer shows the menu with the key "footer".',
      example: 'footer',
      semantics: { role: 'none' },
    },
  },
  root: { label: 'Links', itemType: 'menu-item', allow: ['menu-item'], addLabel: 'Add link', min: 1, max: 40 },
}

export default schema
```

- Always read the keys of the menus that the site has. When the site names its footer menu otherwise, change the key in `SiteFrame`.
- Never write a name, a link, or a footer text into `SiteFrame`. Read them from the menus and the [settings](#settings).

## Languages and countries

Read this when the site has more than one language or country.

The languages, the default language, and the address form are settings of the site in the admin. The server reads them, so your code names no language. [core/delivery/languages-countries.md](core/delivery/languages-countries.md#languages) has the rules of the addresses.

| Task | Code |
| --- | --- |
| Take the language and the content path from a request | `splitSiteAddress()` in `server/page.server.ts` |
| Set `lang` of the document | `app/root.tsx` reads `language` of the loader data |
| Link the other language versions | `page.state.languageVersions`, each `{ locale, href }` |
| Format dates, numbers, and money in a block | `Intl` with `context.locale`, see below |
| Words of your own layout and pages | A table of your own, keyed by the language, see below |

`EntryPage` draws the language switch from `languageVersions`. A language shows there only when the page is published in it.

For a deployment that serves a country domain, set `VITRANT_COUNTRY`. A country switch uses `page.state.countryVersions`. See [core/delivery/languages-countries.md](core/delivery/languages-countries.md#countries) and the block samples in [next/site.md](next/site.md#the-language-and-country-switch).

The samples of this file write their own words, such as `Page not found` and `Leave preview`, in English to stay short. English is an example. Put each of these words into one module with an entry for each language of the site, as [The words your own code writes](./core/delivery/languages-countries.md#the-words-your-own-code-writes) shows. Call it with the locale of the page, and with `useVitrantPublicConfig().defaultLocale` as the default language. These words are the only place where your project lists languages.

The languages and countries of the site decide every format. Never write a fixed locale, currency, or time zone into your code. [core/delivery/languages-countries.md](core/delivery/languages-countries.md#dates-numbers-and-zones) has the rules:

- Give `Intl` the `context.locale` of the block.
- A day without a time takes `timeZone: 'UTC'`. A time takes `localeTimeZone(site, locale)`.
- Money takes `currencyOfLocale(useVitrantPublicConfig(), locale)` of `@vitrant/react`. It returns nothing on a Global page. Then take the currency from a field of the block, or write the number alone.
- The public configuration has the countries with their zones, but not the time zone of the site. The server settings have it as `timeZone`. Give it to the page in the loader data when a block writes a time.

After a change of languages or countries, run `npm run vitrant:push` again.

To verify: publish the home page in two languages. Select the other language on the page. The address, the text, and `lang` change.

## Previews

Read this when editors preview drafts, share links, or preview a launch.

The admin and each preview link open `/_vitrant/preview?token=<token>&to=<address>`. The server puts the token into the cookie `vitrant_preview` and redirects to the address. The cookie alone shows no draft, see [core/integration.md](core/integration.md#where-a-draft-shows).

| What the editor does | What your frontend answers |
| --- | --- |
| Selects **Preview** in the editor | The live address in a frame, with the draft, without a notice |
| Opens **More actions**, **Share a preview link** | `/_vitrant/preview/<entry id>` with the draft and the notice |
| Selects **Preview the site** in a launch | Pages below `/_vitrant/site-preview/` with the notice, and links that stay below it |
| Opens an expired or revoked link | 403 with your page for the end |
| Opens a link of a closed launch | 410 with your page for the end |

The notice is `PreviewNotice` in `app/vitrant/EntryPage.tsx`. It shows when `vitrantPreviewStateOf()` returns `isPreview: true`. It must hold a normal link to `leaveUrl`.

Put the notice text in the same column as the page content. Style `.preview-notice` so that its text has the maximum width and the side padding of your page container. Only the background uses the full width. Without this, the text starts at the screen edge and the page content starts further in.

A draft that cannot render shows the published page in the canvas and in a site preview. As a preview of one entry it answers 404. The notice of a site preview names the reasons with `describeDraftIssues()`.

- Always serve production over HTTPS. The browser sends `sec-fetch-dest` only over HTTPS and to `localhost`. Over plain HTTP on another host, the canvas **Preview** shows the published page.
- Behind a proxy that ends TLS, set `VITRANT_TRUST_PROXY=true`. Else the cookie is `SameSite=Lax`, and a frame of an admin on another site does not send it.

To verify: create a preview link of a changed page and open it in a private window. You see the draft and the notice. Select **Leave preview** and see the published page.

## Search, files, redirects, and the head

Read this when you add a search box or file addresses, or check the head of a page.

### Site search

The server answers `GET /_vitrant/search`. In a component, call `useVitrantSearch()`. [next/site.md](next/site.md#site-search) has a full search block, which runs in this setup with the changes of [Write a block](#write-a-block). Turn the search on in the site settings of the admin. [core/delivery/head-and-search.md](core/delivery/head-and-search.md#site-search) describes the answer.

To verify: `curl "http://127.0.0.1:3000/_vitrant/search?q=<a word of a page>"`.

### File routes

An editor can publish a file at an address of the site. `requestDecisionOf()` answers it through `fileRoute` of the lookups. `server/app.ts` streams the file for **Serve from this address**, and redirects for **Redirect to the file**. A file template is necessary, see [core/content-model.md](core/content-model.md#a-file-template).

### Redirects

The server needs no code for a redirect of an editor. The route tables hold them. The tables live 30 seconds, and the webhook clears them. [core/delivery/pages.md](core/delivery/pages.md#redirects) says who creates them.

### The head

`meta()` in `app/routes/page.tsx` turns `page.state.head` into the title, the meta tags, the canonical link, the alternate links, and structured data. Add the fields for search engines to your page template, see [core/delivery/head-and-search.md](core/delivery/head-and-search.md#the-fields-an-editor-fills).

Pages that are not published pages carry `noindex`.

### Sitemap and robots

```ts file=server/sitemap.server.ts
import { sitemapOf, siteOriginOf } from '@vitrant/react'
import { type ServerSettings, source } from './runtime.server.ts'

const XML_ESCAPES: Readonly<Record<string, string>> = { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&apos;' }

export async function indexFile(request: Request, settings: ServerSettings, pathname: string): Promise<Response> {
  const origin = siteOriginOf(settings, request)
  const cache = 'max-age=0, must-revalidate'
  if (pathname === '/robots.txt') {
    const sitemap = origin === undefined ? '' : `Sitemap: ${origin}/sitemap.xml\n`
    return new Response(`User-agent: *\nAllow: /\n${sitemap}`, {
      headers: { 'cache-control': cache, 'content-type': 'text/plain; charset=utf-8' },
    })
  }
  const entries = await sitemapOf(source, settings, origin, '/')
  const urls = entries.map((entry) => {
    const alternates = entry.alternates
      .map((other) => `<xhtml:link rel="alternate" hreflang="${escapeXml(other.hreflang)}" href="${escapeXml(other.href)}"/>`)
      .join('')
    const modified = entry.lastModified === undefined ? '' : `<lastmod>${escapeXml(entry.lastModified)}</lastmod>`
    return `<url><loc>${escapeXml(entry.loc)}</loc>${modified}${alternates}</url>`
  })
  return new Response(
    `<?xml version="1.0" encoding="UTF-8"?><urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9" xmlns:xhtml="http://www.w3.org/1999/xhtml">${urls.join('')}</urlset>`,
    { headers: { 'cache-control': cache, 'content-type': 'application/xml; charset=utf-8' } },
  )
}

function escapeXml(value: string): string {
  return value.replace(/[&<>"']/g, (character) => XML_ESCAPES[character] ?? character)
}
```

The sitemap is empty until the site has an address: **Site address** in the admin, or `VITRANT_SITE_URL` for local development.

`sitemapOf()` lists pages that are hidden from search engines too, and an entry holds no robots value. To leave such pages out, filter `entries`: by `path` for pages that you know, or with `indexableEntries(source, entries)` of [core/delivery/pages.md](core/delivery/pages.md#the-sitemap) to follow the **Robots** field.

To verify: open `/sitemap.xml` and `/robots.txt`.

## Record sources

Read this when an editor must pick a record of your own system, for example a product, in a `record` field. The page shows the current values of the record on each request, and no publish is needed when they change. [core/delivery/records.md](core/delivery/records.md#record-sources) holds the model. The server is your own, so you wire the parts.

Do the steps in this order.

1. Write the sources file, `server/sources.ts`. Each export is a source, and the export name is its id.

```ts file=server/sources.ts step
import { defineSource } from '@vitrant/react/server'
// ... your own product store with findProducts and loadProducts
export const products = defineSource<{ name: string; price: { amount: number; currency: string } }>({
  label: { one: 'product', other: 'products' },
  search: (text, context) => findProducts(text, context.limit),
  get: (ids) => ({ items: loadProducts(ids) }),
})
```

The gap comment stands for your own product store. `findProducts` and `loadProducts` read it. Do not copy it.

`search` returns `{ id, title, subtitle?, image? }` rows for the picker. `get` returns `{ items }`, an object that holds the values of each id it knows. An id it does not know is left out. Add `maxAge` (whole seconds) to the answer of `get` when a page may keep its values only for that time. Add `previews`, a map of id to `{ title, subtitle?, image? }`, so a picked record shows its picture and second line in the admin after a reload. The render of a page ignores `previews`.

2. Read the sources and the settings once, in `server/runtime.server.ts`. Add `extensionSecret` and `recordDeadlineMs` to `ServerSettings`.

```ts file=server/runtime.server.ts step
import { extensionSecretOf, recordDeadlineOf, recordSourcesOf } from '@vitrant/react/server'
import * as exported from './sources.ts'

const extensionSecret = extensionSecretOf(env)
const recordDeadlineMs = recordDeadlineOf(undefined, 'recordDeadlineMs')

export const sources = recordSourcesOf(exported, (line) => console.warn(`[vitrant] ${line}`))
```

3. Answer the endpoint in `server/handlers.server.ts`. Call `extensionHandler()` for the first segment `extension` before `handlerDecisionOf()`, because the table cannot name an address that also takes a segment below it. Without a secret, never call `extensionHandler()`. Answer 404 with no body and `cache-control: no-store` to every request at `/_vitrant/extension` and below, and write one line to the log, once for the process, that names `VITRANT_EXTENSION_SECRET`.

```ts file=server/handlers.server.ts step
import { extensionHandler } from '@vitrant/react/server'

let extension: ((request: Request) => Promise<Response>) | undefined
// ... the start of handleVitrantRoute() and its segments
  if (segments[0] === 'extension') {
    extension ??= extensionHandler({ sources, secret: settings.extensionSecret ?? crypto.randomUUID(), name: 'my-site' })
    return extension(request)
  }
```

`let extension` stands at the top of the file, and the `if` stands first in `handleVitrantRoute()`. The `??=` builds the handler once for each server. The route answers `GET /_vitrant/extension` and `POST /_vitrant/extension/record-source/search` and `.../get`. `isPageAddress()` already treats the path as no page.

4. Run the record step in `server/page.server.ts`, after `visitorPage()` and `previewedPage()`, in each read of a page: the published page, the draft, the entry preview, and the site preview.

```ts file=server/page.server.ts step
import { cacheControlWithin, snapshotRecordStepOf } from '@vitrant/react/server'

const decided = await withRecords(settings, visitorPage(resolution.snapshot, request, settings, split.path))
const decided = await withRecords(settings, previewedPage(resolution.snapshot, viewAs))

async function withRecords<Decided extends { readonly snapshot: EntrySnapshot; readonly headers?: Readonly<Record<string, string>> }>(
  settings: ServerSettings,
  decided: Decided,
): Promise<Decided> {
  const step = await snapshotRecordStepOf(decided.snapshot, sources, { deadlineMs: settings.recordDeadlineMs })
  const control = decided.headers?.['cache-control']
  return {
    ...decided,
    snapshot: step.snapshot,
    ...(decided.headers === undefined || control === undefined || step.validForSeconds === undefined
      ? {}
      : { headers: { ...decided.headers, 'cache-control': cacheControlWithin(control, step.validForSeconds) } }),
  }
}
```

The first `decided` line is in the published page, and the second is in the preview reads. `withRecords()` puts the values into `decided.snapshot`. When `step.validForSeconds` is set, `cacheControlWithin()` caps `s-maxage` and `stale-while-revalidate` to it, and 0 gives `no-store`. The preview reads send `no-store`, so they need the snapshot only. A page with no `record` place passes as it is. A project with no source gets `null` for every record.

5. In production, open Settings, under Extensions, and connect the address `<your site>/_vitrant/extension`. Vitrant makes the signing secret and shows it once. Set it as `VITRANT_EXTENSION_SECRET` in the environment of the server, and restart the server.
6. In development, make a development key in Settings, under Extensions. Start your server with `VITRANT_EXTENSION_SECRET` set to any text, and run `vitrant-extension dev` from `@vitrant/devkit` with the same variable in its shell. The command signs each call as Vitrant does.

```bash
export VITRANT_DEVELOPMENT_KEY=vxd_...
export VITRANT_EXTENSION_SECRET=<any text>
npx vitrant-extension dev --api http://localhost:4400 --target http://localhost:5173/_vitrant/extension
```

The sources show in Settings, under Extensions. A restart of your server is read again within 2 seconds. `vitrant-extension check <address>` tests the endpoint against contract 1.
7. Add a `record` field to a block schema with `source: 'products'`. The value of the prop is `RecordValue<T> | null`. Show your own text for `null`: a record that is late (more than `recordDeadlineMs`, 2000 by default), fails, or is gone gives `null`.
8. Format money and dates with the language and the country of the site, not with a fixed language or currency.
9. In the editor, the prop holds the stored value `{ source, id, label }` until the values arrive, and keeps it when a source fails. Read `values` only when it is there, and show `label` until then.

A page with a record field must render for each request, or follow a cache window. A cache in front of the server keeps the page for its own window, also when a source gives a shorter `maxAge`. A webhook that lists `site.records-changed` drops the cached render of each page that shows a changed record. See [Set up the publish webhook](#set-up-the-publish-webhook).

## Form destinations

Read this when a form must send its submissions to code of your own frontend, for example to save a reservation in your own system. Your frontend is an extension already when it serves record sources, and it serves form destinations from the same sources file, at the same endpoint, with the same secret. [core/delivery/records.md](core/delivery/records.md#a-form-destination-of-the-frontend) holds the model.

Do the steps in this order.

1. Export a form destination from the sources file, `server/sources.ts`, beside the sources. The export name is its id. The id uses lowercase letters, digits, `-`, and `.`.

```ts file=server/sources.ts step
import { defineFormDestination } from '@vitrant/react/server'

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

2. Read the destinations in `server/runtime.server.ts`, from the same exports as the sources.

```ts file=server/runtime.server.ts step
import { formDestinationsOf } from '@vitrant/react/server'

export const formDestinations = formDestinationsOf(exported, (line) => console.warn(`[vitrant] ${line}`))
```

Then pass them to `extensionHandler()` in `server/handlers.server.ts`.

```ts file=server/handlers.server.ts step
extension ??= extensionHandler({ sources, formDestinations, secret: settings.extensionSecret ?? crypto.randomUUID(), name: 'my-site' })
```

3. Connect the frontend as for record sources, steps 5 and 6 of [Record sources](#record-sources). The route needs no change, because it passes every path below `/_vitrant/extension/`. `vitrant-extension dev` passes a submission to `POST <target>/form-destination/submit`, and `vitrant-extension check` calls each destination once with `test: true`.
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

Read this when you put a cache in front of the server.

This server renders each request. It keeps no rendered page. It sends the headers of the delivery mode, so a CDN or a proxy in front can keep pages. [core/integration.md](core/integration.md#cache-rules-per-delivery-mode) lists the headers of each case.

`DELIVERY_SUPPORT` in `vitrant.config.ts` tells the admin what the server does for each mode.

| Mode in the admin | Value | What the editor reads |
| --- | --- | --- |
| **Prerendered** | `cache-in-front` | The frontend renders a page for each request. A cache in front of it keeps the page. A publish shows after that cache is purged. |
| **On demand** | `cache-in-front` | The same |
| **Server rendered** | `full` | The frontend renders these pages on its server. A publish shows at once. |

The server follows the delivery settings of the site in the admin.

| Your hosting | Do this |
| --- | --- |
| No cache in front | Nothing. The server reads each page from Vitrant for each request. Without the webhook, a new address or a redirect can take 30 seconds |
| A cache that obeys `s-maxage` | Add a purge by path, by `surrogate-key`, or by `cache-tag` to the `revalidate` handler |
| A cache that cannot purge | Set the site to **On demand** with a short time |

- Never let a cache keep a request with the cookie `vitrant_preview` or a path below `/_vitrant/`, because another visitor then reads a draft.

### Set up the publish webhook

1. In the admin, open **Webhooks** in the settings of the site and choose **Add webhook**.
2. Enter `https://<your site>/_vitrant/revalidate`.
3. Choose the events `entry.published`, `entry.unpublished`, `site.languages-changed`, `site.redirects-changed`, and `site.republished`. Add `site.records-changed` when the server serves record sources.
4. Copy the secret, set it as `VITRANT_WEBHOOK_SECRET`, and restart the server.
5. Choose **Send test**. The server logs `[vitrant] webhook.test: no page address`.

A secret with fewer than 16 characters works, and the server warns at start. Use the secret of the admin, which is long and random.

Vitrant sends only to public addresses. For a frontend on a private network, see [core/delivery/modes-and-caching.md](core/delivery/modes-and-caching.md#set-up-the-webhook).

The `revalidate` handler clears the tables of this process and logs the paths. Add the purge of your cache there. With several server processes, one call reaches one process. The other processes renew their tables after 30 seconds.

To verify: publish a page. The log shows `[vitrant] entry.published: /<path>`.

## Rules about the visitor

Read this when editors use audiences, experiments, or rules by date, country, or device.

`server/visitor.server.ts` decides these rules on the server, before the page renders.

```ts file=server/visitor.server.ts
import { cookiesFromHeader, deliveryModeOfSnapshot, type EntrySnapshot, type RequestReader, type SignalSet } from '@vitrant/react'
import {
  type ViewAs,
  type VisitorPage,
  viewAsPreviewOf,
  visitorPageOf,
  visitorPreviewOf,
  visitorSeedFromBytes,
} from '@vitrant/react/server'
import type { ServerSettings } from './runtime.server.ts'

export type Menus = Readonly<Record<string, EntrySnapshot>>

const CONSENT_YES = new Set(['yes', 'true', 'granted', 'accepted', '1'])

export function readerOf(request: Request): RequestReader {
  const query = new URL(request.url).searchParams
  const cookies = cookiesFromHeader(request.headers.get('cookie'))
  return {
    header: (name) => request.headers.get(name) ?? undefined,
    query: (name) => query.get(name) ?? undefined,
    cookie: (name) => cookies[name],
  }
}

export function visitorPage<Page extends EntrySnapshot>(
  snapshot: Page,
  request: Request,
  settings: ServerSettings,
  address: string,
  drawSeed: () => string = newSeed,
): VisitorPage<Page> {
  const read = readerOf(request)
  const { consentCookie, mapping, secrets } = settings.visitors
  const picked = deliveryModeOfSnapshot(settings.delivery, {
    path: snapshot.path ?? '/',
    ...(snapshot.requestPhase === undefined ? {} : { requestPhase: snapshot.requestPhase }),
    ...(snapshot.file === undefined ? {} : { file: snapshot.file }),
  })
  return visitorPageOf(snapshot, read, {
    mapping,
    context: { now: new Date(), trustedProxy: settings.trustSignalHeaders },
    assignment: {
      secrets,
      drawSeed,
      consent: () => consentCookie !== undefined && CONSENT_YES.has(read.cookie(consentCookie)?.toLowerCase() ?? ''),
      secure: new URL(request.url).protocol === 'https:' || (settings.trustProxy && request.headers.get('x-forwarded-proto') === 'https'),
    },
    cache: {
      siteCacheKey: settings.siteId,
      address,
      tags: snapshot.tags,
      mode: picked.mode,
      revalidateSeconds: picked.revalidateSeconds,
    },
  })
}

function newSeed(): string {
  return visitorSeedFromBytes(crypto.getRandomValues(new Uint8Array(16)))
}

export function previewedPage<Page extends EntrySnapshot>(
  snapshot: Page,
  viewAs?: ViewAs,
): { snapshot: Page; experiments?: Readonly<Record<string, string>> } {
  if (snapshot.deferred === undefined) {
    return { snapshot }
  }
  const page = viewAs === undefined ? visitorPreviewOf(snapshot, {} as SignalSet) : viewAsPreviewOf(snapshot, viewAs)
  return { snapshot: page.snapshot, experiments: page.experiments }
}

export function visitorMenus(menus: Menus, request: Request, settings: ServerSettings): Menus {
  return Object.fromEntries(
    Object.entries(menus).map(([key, menu]) => [
      key,
      menu.deferred === undefined ? menu : visitorPage(menu, request, settings, 'menus', () => '').snapshot,
    ]),
  )
}

export function previewedMenus(menus: Menus, viewAs?: ViewAs): Menus {
  return Object.fromEntries(Object.entries(menus).map(([key, menu]) => [key, previewedPage(menu, viewAs).snapshot]))
}
```

| Case | Behaviour |
| --- | --- |
| A page without rules | The snapshot passes through |
| A page with rules | The rules are decided for this request, and the cache headers are `private` or `no-store` |
| A menu with rules | Decided with an empty seed, and no cookie |
| A draft | Decided with **View as** of the editor, and no cookie |
| An experiment without `VITRANT_ASSIGNMENT_SECRET`, without `VITRANT_ASSIGNMENT_CONSENT_COOKIE`, or without a yes in that cookie | Each visitor sees the first part, and the server sets no experiment cookie |

`scripts/vitrant.ts` declares with `withRequestRules()` that this frontend decides rules. Keep that line only while the server runs this file. [core/delivery/visitor-rules.md](core/delivery/visitor-rules.md#rules-about-the-visitor) lists the signals and the cookie.

For country and segment rules, set the header names and `VITRANT_TRUST_SIGNAL_HEADERS`.

### Consent for experiments

A visitor goes into a part only with consent, and the default is no. Without it the visitor sees the first part and gets no `vitrant_assignment` cookie. Build all four steps. Ask the user for the look and the words of the banner, or for the consent tool that the site has. The cookie `site_consent` is an example.

1. The store. Save the module of [core/delivery/visitor-rules.md](core/delivery/visitor-rules.md#consent) as `app/vitrant/consent.ts`. Import `createSessionConsent` and `VitrantConsentHook` from `@vitrant/react` in it.
2. The banner. It has no look of its own. `App` in `app/root.tsx` draws it. Give it words in the language of the page. Save as `app/vitrant/CookieBanner.tsx`:

```tsx file=app/vitrant/CookieBanner.tsx
import { useEffect, useState } from 'react'
import { asksForConsent, storeConsent } from './consent.ts'

export function CookieBanner(props: { readonly question: string; readonly yes: string; readonly no: string }) {
  const [shown, setShown] = useState(false)
  useEffect(() => setShown(asksForConsent()), [])
  if (!shown) {
    return null
  }
  const answer = (given: boolean) => (): void => {
    storeConsent(given)
    setShown(false)
  }
  return (
    <aside>
      <p>{props.question}</p>
      <button type="button" onClick={answer(true)}>
        {props.yes}
      </button>
      <button type="button" onClick={answer(false)}>
        {props.no}
      </button>
    </aside>
  )
}
```

3. The server. Set `VITRANT_ASSIGNMENT_CONSENT_COOKIE=site_consent` in the environment of the server. `server/visitor.server.ts` reads that cookie.
4. The embeds. `App` gives `createLinkedConsent()` to `VitrantConsentContext`. Without this, each embed still asks on its own.

A server that has `VITRANT_ASSIGNMENT_SECRET` and no `VITRANT_ASSIGNMENT_CONSENT_COOKIE` warns at start.

Check: load a page with an experiment in a private window. No `vitrant_assignment` cookie is set. Choose yes in the banner and load the page again: the cookie is set.

## Several sites

Read this when you have more than one site.

Run one server for each site, each with its own `VITRANT_SITE_ID` and `VITRANT_WEBHOOK_SECRET`. The address of each site comes from its **Site address** in the admin. All can use one build when they share the manifest.

One server for several sites is not built in this file. [core/integration.md](core/integration.md#several-sites-in-one-deployment) lists the steps. The change touches `server/runtime.server.ts`, which then needs one source and one set of caches for each site.

## Build, manifest, and CI checks

Read this when you build, push, or add checks to a pipeline.

```ts file=vitrant.config.ts
import type { CollectionDeclaration, DeliverySupportTable } from '@vitrant/react'

export const FRONTEND_ID = 'react-vite'

export const COLLECTIONS: readonly CollectionDeclaration[] = [
  {
    key: 'articles',
    label: 'Articles',
    templates: ['article'],
    defaultSort: { field: 'publishedAt', direction: 'desc' },
    columns: ['title', 'publishedAt'],
  },
]

export const DELIVERY_SUPPORT: DeliverySupportTable = {
  prerendered: { support: 'cache-in-front' },
  'on-demand': { support: 'cache-in-front' },
  'server-rendered': { support: 'full' },
}
```

```ts file=scripts/vitrant.ts
import { mkdir, writeFile } from 'node:fs/promises'
import { dirname, relative, resolve, sep } from 'node:path'
import { buildFrontendManifest, findFrontend, formatLintReport, lintManifest, manifestContentHash, pushManifest } from '@vitrant/devkit'
import { frontendDeclarationOf, imageWidthTable, nonEmpty, withRequestRules, withSiteLanguages } from '@vitrant/react'
import { COLLECTIONS, DELIVERY_SUPPORT, FRONTEND_ID } from '../vitrant.config.ts'

const DIRECTORIES = [resolve('app/vitrant/blocks'), resolve('app/vitrant/templates')]
const OUTPUT = resolve('app/vitrant/generated')

const push = process.argv.includes('--push')
const siteId = required('VITRANT_SITE_ID')
const apiUrl = required('VITRANT_API_URL')

const found = await findFrontend(DIRECTORIES, { componentSuffixes: ['.tsx'], fresh: true })
if (!found.ok) {
  throw new Error(found.error.join('\n'))
}

const options = await withSiteLanguages(
  { siteId, frontendId: FRONTEND_ID, source: 'api', apiUrl, notFoundPath: '/404' },
  {
    mode: push ? 'must' : 'try',
    variablePrefix: 'VITRANT_',
    basePath: { setting: 'the base path of this server', value: '', development: !push },
  },
  process.env,
  (note) => console.warn(`[vitrant] ${note.text}`),
)
const frontend = withRequestRules(frontendDeclarationOf({ ...options, deliverySupport: DELIVERY_SUPPORT }, process.env), {
  resolves: true,
  assignsArms: true,
})
const draft = buildFrontendManifest({
  frontendId: FRONTEND_ID,
  deploymentId: 'unset',
  discovered: found.value,
  collections: COLLECTIONS,
  frontend,
})
const manifest = { ...draft, deploymentId: nonEmpty(process.env['VITRANT_DEPLOYMENT_ID']) ?? manifestContentHash(draft) }

const report = lintManifest(manifest)
if (report.findings.length > 0) {
  console.log(formatLintReport(report))
}
if (report.errors > 0) {
  throw new Error('The manifest has errors. Correct the schema files that the report names.')
}

await mkdir(OUTPUT, { recursive: true })
await writeFile(resolve(OUTPUT, 'manifest.json'), `${JSON.stringify(manifest, null, 2)}\n`)
await writeFile(resolve(OUTPUT, 'registry.ts'), registryModule())
console.log(
  `[vitrant] ${found.value.blocks.length} blocks and ${found.value.templates.length} templates, deployment ${manifest.deploymentId}.`,
)

if (push) {
  const environment = nonEmpty(process.env['VITRANT_ENVIRONMENT'])
  await pushManifest(apiUrl, required('VITRANT_MANIFEST_TOKEN'), manifest, {
    activate: true,
    ...(environment === undefined ? {} : { environment }),
  })
  console.log('[vitrant] The manifest is active.')
}

function required(name: string): string {
  const value = nonEmpty(process.env[name])
  if (value === undefined) {
    throw new Error(`Set ${name}.`)
  }
  return value
}

function registryModule(): string {
  const blocks = [...(found.ok ? found.value.blocks : [])].sort((left, right) => left.type.localeCompare(right.type))
  const imports = blocks.map((block, index) => {
    const path = relative(dirname(resolve(OUTPUT, 'registry.ts')), block.componentFile)
      .split(sep)
      .join('/')
    return `import Block${index} from '${path}'`
  })
  return [
    "import { createBlockRegistry, createImageWidthPolicy } from '@vitrant/react'",
    ...imports,
    '',
    'export const registry = createBlockRegistry({',
    ...blocks.map((block, index) => `  '${block.type}': { component: Block${index} },`),
    '})',
    '',
    `export const imageWidths = createImageWidthPolicy(${JSON.stringify(imageWidthTable(manifest))})`,
    '',
  ].join('\n')
}
```

The script does these steps.

1. It finds the schemas in `app/vitrant/blocks` and `app/vitrant/templates`.
2. It reads the languages of the site from the API.
3. It builds and checks the manifest. An error stops it.
4. It writes `app/vitrant/generated/manifest.json` and `app/vitrant/generated/registry.ts`.
5. With `--push`, it sends the manifest and activates it.

| Command | Does | Needs the API |
| --- | --- | --- |
| `npm run vitrant:generate` | Steps 1 to 4 | For the languages. Without it, the script warns and writes English alone, a last resort that you must not ship |
| `npm run vitrant:push` | Steps 1 to 5 | Yes |
| `npm run dev` | Generates, then starts the development server | For the languages and the pages |
| `npm run build` | Generates, then builds | For production, yes. A build without it has another manifest and another deployment id |
| `npm run typecheck` | Types of the routes and the project | No |

The deployment id of the running server and the active manifest must be equal, because the editor refuses another id. The default id is a hash of the manifest, so equal schemas and settings give an equal id.

- Always run `npm run vitrant:push` after you deploy a build with changed schemas.
- Always run a production build against the API of the site. English alone is a built-in last resort of the package, not a default to keep. `npm run build` runs `vitrant:generate`, which does not stop without the API.
- For a build that cannot reach the API, add `locales`, `defaultLocale`, and `localePrefix` with the values of the site to the first argument of `withSiteLanguages()` in `scripts/vitrant.ts`.
- Always run `npm run build` and `npm run vitrant:push` with the same variables, because the languages are part of the manifest.
- Never commit `.env`.
- Never edit `app/vitrant/generated/`, because each generate writes it again.

A pipeline runs these commands, with `VITRANT_SITE_ID` and `VITRANT_API_URL` set.

```bash
npm ci
npm run build
npm run typecheck
```

[core/content-model.md](core/content-model.md#lint-budgets-and-ci-checks) adds a release check against the active manifest. [core/content-model.md](core/content-model.md#the-promotion-gate) says why a push can be refused.

## Deploy

Read this when you put the site on a server.

1. Build with `npm run build`, with the variables of production.
2. Copy `package.json`, `package-lock.json`, `server.ts`, and `build/` to the server.
3. Install the production dependencies there with `npm ci --omit=dev`.
4. Set the variables of [Environment variables](#environment-variables).
5. Start with `npm start`, under a process manager that restarts it.
6. Run `npm run vitrant:push` from the build machine.
7. Set the **Frontend URL** of the site to the public address, and add the webhook.

| Check before go-live | Reason |
| --- | --- |
| HTTPS | The preview cookie and `sec-fetch-dest` need it |
| `VITRANT_ADMIN_ORIGINS` names the admin | Else the editor cannot frame the page |
| The browser reaches the asset base | Else images are broken |
| **Site address** is set in the admin, and `VITRANT_SITE_URL` is not set | Canonical links and the sitemap need the real address |
| `VITRANT_TRUST_PROXY=true` behind your proxy | Forms count the limit per visitor |

`server.ts` loads TypeScript directly, which needs Node 24.24.0 or later.

[core/delivery/production.md](core/delivery/production.md#running-in-production) has the checklist for all frontends.

## Verify your frontend

Read this when you finish the frontend, and before each release.

```ts file=scripts/check-pages.ts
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
  const body = await (await fetch(url)).text()
  const canonical = /<link rel="canonical" href="([^"]+)"/.exec(body)?.[1] ?? url
  problems.push(
    ...adapterMarkupProblems(body).map((problem) => `${path}: ${problem}`),
    ...pageLanguageProblems(body, { locale, canonical }).map((problem) => `${path}: ${problem}`),
  )
}

if (previewLink !== undefined) {
  const entered = await fetch(previewLink, { redirect: 'manual' })
  const cookie = entered.headers
    .getSetCookie()
    .map((line) => line.split(';')[0])
    .join('; ')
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
FRONTEND_URL=http://127.0.0.1:3000 CHECK_PATHS=/,/about CHECK_LOCALE=en npm run check:pages
FRONTEND_URL=http://127.0.0.1:3000 CHECK_PATHS=/de CHECK_LOCALE=de npm run check:pages
FRONTEND_URL=http://127.0.0.1:3000 CHECK_LOCALE=en PREVIEW_LINK='<link from the admin>' npm run check:pages
```

English (`en`) as the default and German (`de`) are examples. Run it once for each language of your site.

| Name | Required | Default | Effect | Example | May reach the browser |
| --- | --- | --- | --- | --- | --- |
| `FRONTEND_URL` | No | `http://127.0.0.1:3000` | The server to check | `https://www.example.com` | No |
| `CHECK_PATHS` | No | `/` | Paths of published pages, with commas | `/,/about` | No |
| `CHECK_LOCALE` | Yes | none | The language of those paths | `de`, as an example | No |
| `PREVIEW_LINK` | No | none | A preview link. Keep it out of files and logs | | No |

No output and exit code 0 mean that the pages pass. Give only paths of published pages, because the 404 page has no canonical link.

Then check the layout as [Look and layout](core/editing.md#look-and-layout) says: each slot with each count up to its maximum, each table at 390 px, and the 404 page.

Then check these items in the admin and the browser.

1. The block list of the editor shows each block with its label.
2. A published page renders with JavaScript off, and the console shows no hydration error with JavaScript on.
3. The editor selects, types, adds into a slot, drags, and opens the menu of a right-click.
4. A preview link shows the draft and the notice, and the leave link works.
5. An unknown address answers 404.
6. A publish appears in the server log.
7. Open the site in every language and country that the site settings list. A language without words of your own shows the words of the default language. Dates, numbers, and currencies follow the page.
8. No word breaks inside a heading, button, label, or menu link at any width from 360 px to 1920 px. Use no `word-break: break-all` and no `overflow-wrap: anywhere` on them. Set `hyphens: auto` only on body text in a language that needs it, with a `:lang()` selector such as `:lang(de)`. Never set it on a heading, button, label, or link. To check, read these texts at 360, 390, 768, 1024, 1280, 1440, and 1920 px, and search your CSS for `break-all` and `anywhere`.

Then do the list of [core/editing.md](core/editing.md#verify-your-frontend).

## Troubleshooting

Read this when something fails. The messages are exact.

### Build and push

| Message | Cause | Fix |
| --- | --- | --- |
| `Set VITRANT_SITE_ID.`, `Set VITRANT_API_URL.`, `Set VITRANT_MANIFEST_TOKEN.` | The variable is empty | Set it in `.env` |
| `The languages of site "<id>" could not be read from the content API at <url>: <reason>. Start the API and create the site first, or name the languages in the configuration of the frontend (locales, defaultLocale, localePrefix) for a build without them.` | The API does not answer, or the site does not exist. A push stops. `vitrant:generate` adds `Until then this run serves English alone.` and continues. English is the last resort of the package, not a default | Start the API, create the site, and build again |
| `Block "<type>" has the schema <file> but no component <files>.` | A component is missing | Add `<type>.tsx` next to the schema |
| `Schema files are not valid:` or `Schema files could not be loaded:` | A schema breaks a rule, or the file does not load | Read the lines below the message |
| `The manifest has errors. Correct the schema files that the report names.` | The lint found errors | Correct the named schemas |
| `Template "menu" only allows internal blocks at its root, so the palette offers nothing.` | The menu template has no `root.itemType` | Set `itemType` to your menu link block |
| `The API refused the manifest with status <status>. <reason>` | The token is wrong, or stored content does not pass the new schemas | Check the token, or read [core/content-model.md](core/content-model.md#the-promotion-gate) |

### The server

| Message | Cause | Fix |
| --- | --- | --- |
| `Set VITRANT_SITE_ID.` at start | No site id | Set it |
| `The content source cannot be reached. Try again in a few seconds.` (503) | The API does not answer, or the site id is unknown | Start the API, check `VITRANT_API_URL` and `VITRANT_SITE_ID`. Read the server log |
| `The preview link carries no token.` (400) | `/_vitrant/preview` without a token | Open the preview from the admin |
| `The locale "<language>" is not served.` (404) | Wrong `locale` in a `/_vitrant/` request | Use a language of the site |
| `There is nothing at this address.` (404) | Unknown path below `/_vitrant/` | None |
| `This address does not take this method.` (405) | Wrong method | None |
| `Send the submission as JSON.` (400) | A form body that is no JSON | Use `formSubmitterOf()` |
| `The submission is too large.` (413) | A form body above 64 KiB | Send less |
| `There is no such asset.` (404), `The asset cannot be read.` (502) | A wrong asset address, or the API refused the file | Use the address of the package |
| `The file cannot be read.` (502) | The file of a file route did not load | Check the asset base |
| `The call carries no timestamp or signature.` (401) | Not a call of Vitrant | None |
| `The signature does not match.` (401) | Wrong secret | Copy the secret again |
| `The timestamp is too old or too new.` (401) | The clocks differ by more than 5 minutes | Set the clock |
| `This site has no webhook secret, so it accepts no revalidation. Set VITRANT_WEBHOOK_SECRET to the secret of the webhook in the environment of the server, and start the server again.` (503) | The server has no secret | Do what the message says |
| `The body is too large.` (413) | A webhook body above 256 KiB | None |

### The development server

| Message | Cause | Fix |
| --- | --- | --- |
| `process is not defined` in the browser | The `define` line of `vite.config.ts` is missing | Add it |
| `504 (Outdated Optimize Dep)`, `Failed to fetch dynamically imported module` | Vite found a dependency late | Add `optimizeDeps.include`, restart, and reload |

### The editor and the page

| Message or symptom | Cause | Fix |
| --- | --- | --- |
| `This page is the editing surface. Open it from the admin.` | `/_vitrant/edit` is open in a normal tab | Open the page in the editor |
| `The page preview did not load, so you cannot edit on the page.` | The edit page did not answer or refused the frame | Check the **Frontend URL** and `VITRANT_ADMIN_ORIGINS`. The server reads the variable at start, so restart it. No build is necessary |
| `No admin answered. Open this page from the editor.` | The admin origin is not in the list | Set `VITRANT_ADMIN_ORIGINS` |
| `The admin refused this frontend: deployment-mismatch.` | The build and the active manifest differ | Build and push with the same variables |
| `Unknown block type "<type>"` in the canvas | The registry has no component for it | Run `npm run vitrant:generate` and restart |
| `Block "<type>" failed to render.` | The component threw | Handle empty values |
| The **Edit photo** dialog says `The page does not mark this picture. This view cannot show where the picture sits on the page. Ask your developer to mark it.` | The element that shows the image field has no field annotation, or a wrapper has it and the `img` has not | Spread `annotate('image')`, with the key of the field, on the `img`. See [Mark the elements](#mark-the-elements). |
| `The variant placed here cannot be found: restore it from the trash, or delete this placement.` or another sentence about a [placed variant](core/editing.md#what-differs-from-the-production-render) | The variant is gone, or variants hold each other | Do what the sentence says |
| `The block context was not built by the Vitrant adapter. Render the block through VitrantNodeList or VitrantSlot.` | Your code called a block component itself | Draw blocks with `VitrantSlot` or `VitrantSnapshotView` |
| `The public configuration of Vitrant is missing. Wrap next.config.ts in withVitrant() and build the project again.` | A component read the configuration outside `VitrantSiteConfigProvider`. The text names Next, also in this setup | Draw the component inside the provider. Never call `vitrantPublicConfig()` |
| `/` is empty, other pages work | The `index` route is missing in `app/routes.ts` | Add it |
| A published change does not show | A cache in front, or no webhook | See [Delivery modes and caching](#delivery-modes-and-caching) |
| The canvas **Preview** shows the published page | Plain HTTP on a host that is not `localhost`, or a `Lax` cookie | Serve HTTPS, see [Previews](#previews) |

## API reference

Read this when you need the signature of a name. The type declarations of each package hold the full types.

### @vitrant/react

The tables of this section list the names of the React binding. The entry also exports every name of `@vitrant/core`, and the later tables list the names that this file uses.

Components and functions.

| Name | Signature | Effect |
| --- | --- | --- |
| `createBlockRegistry` | `(registrations: Record<string, BlockRegistration>) => BlockRegistry` | The map from block type to component. `BlockRegistration` is `{ component, client? }` |
| `mergeBlockRegistries` | `(...registries: BlockRegistry[]) => BlockRegistry` | Joins registries |
| `createImageWidthPolicy` | `(table: ImageWidthTable) => ImageWidthPolicy` | The image widths of each block, from `imageWidthTable(manifest)` |
| `VitrantSnapshotView` | `(props: VitrantSnapshotViewProps)` | Draws the blocks of a snapshot without an element of its own |
| `snapshotEnvironmentOf` | `(snapshot, options) => VitrantEnvironment` | The render environment of a snapshot |
| `VitrantNodeList` | `({ nodes, environment })` | Draws projected nodes |
| `VitrantSlot` | `(props: BlockProps & { name: string; annotated?: boolean })` | Draws one slot |
| `annotatorOf` | `(props: BlockProps) => (field?: string) => AnnotationAttributes` | Marks of the block, its inline fields, and its image fields |
| `slotAnnotatorOf` | `(props: BlockProps) => (slot: string) => AnnotationAttributes` | Marks of a slot container |
| `VitrantRichText` | `({ value: unknown; components?: RichTextComponents })` | Draws rich text |
| `VitrantTable` | `({ value: unknown; components?: TableComponents })` | Draws a table. A value that is no table draws nothing |
| `blockImageOf` | `(props: BlockProps, reference: unknown, options?: VitrantImageOptions) => VitrantImage \| undefined` | The image of an asset field |
| `vitrantImageOf` | `(environment, reference, options?, blockType?) => VitrantImage \| undefined` | The same outside a block |
| `useVitrantEmbed` | `(address: unknown, options?: VitrantEmbedOptions) => VitrantEmbed` | The state of an embed: `unknown`, `consent`, or `granted` |
| `embedOf` | `(target, granted, options, grant) => VitrantEmbed` | The same without a hook |
| `createSessionConsent` | `() => VitrantConsentHook` | Consent that lasts for the session. A `VitrantConsentHook` has `granted(provider)`, `request(provider)`, and `subscribe(listener)` |
| `formSubmitterOf` | `(context: BlockContext, endpoint?: string) => ({ form, values, startedAt }) => Promise<FormSubmitResult>` | Posts a form. The result has `message?` on success and `refusal?` on a failure. The default endpoint is `FORMS_ENDPOINT`. It never throws |
| `readFormValues` | `(form: { elements }) => Record<string, string \| boolean>` | Reads the values of a form element. A checkbox is a boolean. It skips a radio input that is not selected |
| `useVitrantFormInput` | `(node: FormTreeNode, key: string) => FormInputValue \| undefined` | Reads the `form-input` field `key` of a node. It is a plain function, not a hook. It is the function `formInputOf` of `@vitrant/core` under another name |
| `formInputAttributes` | `(input: FormInputValue, id: string, invalid?: boolean) => { id, name, required, type?, autocomplete?, 'aria-invalid'?, 'aria-describedby'? }` | The semantic attributes of one input, without a class or a style. It gives no `type` for `select` and `textarea` |
| `formInputProblems` | `(value: unknown, field?: FieldDefinition) => FormInputProblem[]` | What is wrong with a stored `form-input` value. A `FormInputProblem` has a `message`, and a `setting` (`FormInputSetting`) when one setting caused it |
| `formDefinitionOf` | `(node: FormTreeNode) => FormDefinition \| undefined` | The fields of a published `form` node in the order of the page |
| `useVitrantSearch` | `(locale?: string, write?: (address: string) => string) => VitrantSearch` | Site search in a component. It never throws |
| `hasText` | `(value: unknown) => value is string` | A string with content |

`VitrantSnapshotViewProps`:

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `snapshot` | `EntrySnapshot` | required | What to draw |
| `registry` | `BlockRegistry` | required | The components |
| `renderMode` | `'production' \| 'preview' \| 'edit'` | `production` | Where the blocks render |
| `assetBaseUrl` | `string` | The default of the package | The base of asset addresses. Always pass it |
| `route` | `string` | The path of the snapshot, or `/` | The address of the page |
| `imageWidths` | `ImageWidthPolicy` | none | The widths of `srcset` |
| `page` | `VitrantPageFacts` | none | The facts for `vitrantPageOf()` |
| `experiments` | `Record<string, string>` | none | The experiment parts of the visitor |

`VitrantImageOptions` has `widths`, `sizes`, `format`, `alt`, and `loading` (`'lazy'` or `'eager'`). `VitrantImage` has `reference`, `attributes` for `img`, `placeholder?`, and `focal?`.

`VitrantSearch` has `answer`, `pending`, `failed`, `resultsPath`, `resultsAddress`, `anchorResultsAddress`, `hrefOf(hit)`, `anchorHrefOf(hit)`, and `run(text, limit?)`. The plain addresses are for the link component of a router that writes the base path, and the `anchor` ones for a plain `a`. Without a base path the two are equal.

Page and preview.

| Name | Signature | Effect |
| --- | --- | --- |
| `VitrantPageProps` | `{ state: VitrantPageState; address: string; experiments?; site? }` | What a page component gets |
| `vitrantPageFactsOf` | `(state, experiments?, site?) => VitrantPageFacts` | The facts that blocks can read |
| `vitrantPageOf` | `(context: BlockContext) => VitrantPageFacts \| undefined` | `status`, `framed`, `sitePreview`, `launch`, `languageVersions`, `countryVersions`, `experiments?`, `basePath?`. `undefined` for a block outside a page |
| `vitrantPreviewStateOf` | `(state, { path, basePath? }) => VitrantPreviewState` | `isPreview`, `leaveUrl`, `issues`, `viewedAs?`, `launch?`, `sitePreview`. Always pass `basePath: '/'` |
| `describeDraftIssues` | `(issues) => string` | One text for the reasons |
| `vitrantLanguageVersionsOf`, `vitrantCountryVersionsOf` | `(context) => version[]` | The other versions of the page |
| `vitrantAddressOf` | `(page) => (address: string) => string` | Keeps an address below the site preview |

Configuration.

| Name | Signature | Effect |
| --- | --- | --- |
| `VitrantPublicConfig` | `siteId`, `frontendId`, `deploymentId`, `defaultLocale`, `locales`, `localePrefix`, `adminOrigins`, `assetBaseUrl`, `search`, and optional `localeParameter`, `formerLocaleParameter`, `countries`, `country`, `url`, `fileBaseUrl`, `siteUrl`, `basePath` | What browser code can know about the site |
| `VitrantSiteConfigProvider` | `({ config, children })` | Gives the configuration to components below it. Always wrap each page and the edit page |
| `useVitrantPublicConfig` | `() => VitrantPublicConfig` | Reads it. Without a provider it throws |
| `useVitrantSiteConfig` | `() => VitrantPublicConfig \| undefined` | Reads it, or nothing |
| `vitrantPublicConfig` | `() => VitrantPublicConfig` | For the Next integration. Do not use it here |

More names.

| Name | Signature | Effect |
| --- | --- | --- |
| `vitrantSettingsAssetUrl` | `(settings, reference) => string \| undefined` | The address of a file that a setting holds |
| `vitrantSettingsLink` | `(settings, reference) => ResolvedLink \| undefined` | The address of a link that a setting holds |
| `VitrantConsentContext` | `Context<VitrantConsentHook \| undefined>` | Gives your consent to embeds below it |
| `VitrantEmbedProvidersContext` | `Context<registry \| undefined>` | Your own list of embed providers |
| `DEFAULT_RICH_TEXT_COMPONENTS`, `DEFAULT_TABLE_COMPONENTS` | Maps | The default elements |

The attribute helpers `annotationAttributes`, `slotAttributes`, `isHiddenNode`, `unknownBlockAttributes`, `blockErrorAttributes`, and `unresolvedAttributes` are for code that draws nodes itself. `VitrantNodeList` and `VitrantSlot` call them for you.

### @vitrant/react/edit

| Name | Signature | Effect |
| --- | --- | --- |
| `VitrantEditView` | `({ session: EditSession; site: EditViewSite; registry: BlockRegistry })` | Draws the draft of a session and reports each render |
| `useVitrantMenus` | `(locale: string) => VitrantMenus \| undefined` | The menus from `/_vitrant/menus`. `undefined` while they load |
| `useVitrantSettings` | `(locale: string) => SiteSettings \| undefined` | The published settings from `/_vitrant/settings` |
| `sessionViewStoreOf` | `(session) => { subscribe, getSnapshot }` | The draft as a store, for `useSyncExternalStore` |

`EditViewSite`:

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `siteId` | `SiteId` | required | From `asSiteId()` |
| `locale` | `string` | required | The language of the canvas |
| `route` | `string` | required | The path of the canvas |
| `assetBaseUrl` | `string` | The default of the package | The base of asset addresses. Always pass it |
| `headings` | `SnapshotHeading[]` | From `manifest` | The headings of the page |
| `manifest` | `Manifest` | none | Gives headings and anchors. Pass the generated manifest |
| `imageWidths` | `ImageWidthPolicy` | none | The widths of `srcset` |

### @vitrant/react/conformance

This entry is for tests of the binding itself with `@vitrant/devkit/conformance`. A site does not need it.

| Name | Signature | Effect |
| --- | --- | --- |
| `createReactAdapter` | `(options: ReactAdapterOptions) => AdapterUnderTest` | The binding as the subject of the conformance tests |
| `ReactAdapterOptions` | `{ registry, entryId, document?, links?, assets?, strictMode? }` | The input of `createReactAdapter()` |
| `REACT_ADAPTER_NAME` | `'adapter-react'` | The name in test reports |
| `applyPatch` | `(roots, patch, entryId) => ProjectedNode[]` | Applies a change of the editor to nodes. Throws for a refused change |
| `conformanceBlockRegistry` | `BlockRegistry` | The blocks that the tests draw |

### Names for the server

The server of your project uses these names. `@vitrant/react/server` exports all of them, and you import it in server code only. `@vitrant/react` exports all of them but `verifyRevalidateCall`, `WEBHOOK_HEADERS`, `revalidatedPathsOf`, `revalidatedLocalesOf`, `visitorPageOf`, `visitorPreviewOf`, `viewAsPreviewOf`, and `visitorSeedFromBytes`, which need Node. [core/delivery/sources.md](core/delivery/sources.md#content-sources) and [core/integration.md](core/integration.md#the-routes-of-an-integration) describe the behaviour.

Configuration.

| Name | Signature | Effect |
| --- | --- | --- |
| `nonEmpty` | `(value?: string) => string \| undefined` | An empty variable counts as not set |
| `variableSwitchOf` | `(value?: string) => boolean \| undefined` | `true`, `1`, `false`, `0` |
| `DEFAULT_API_URL` | `string` | `http://127.0.0.1:4400` |
| `assetBaseUrlOf` | `({ assetBaseUrl? }, apiUrl, env) => string` | Option, then `VITRANT_ASSET_BASE_URL`, then `<api>/assets` |
| `fileRedirectBaseOf` | `({ assetBaseUrl? }, env) => string` | The same, else `/_vitrant/assets` |
| `siteUrlOf` | `({ siteUrl? }, env) => string \| undefined` | Option or `VITRANT_SITE_URL` |
| `webhookSecretOf` | `({ webhookSecret? }, env) => string \| undefined` | Option or `VITRANT_WEBHOOK_SECRET` |
| `signalMappingOf` | `(overrides?) => SignalMapping` | Where each visitor signal comes from |

Content.

| Name | Signature | Effect |
| --- | --- | --- |
| `createApiContentSource` | `({ baseUrl, siteId }) => ContentSource` | Reads Vitrant |
| `createTablesCache` | `({ read, ttlMs }) => TablesCache` | Route and redirect tables, with `tablesOf(locale)` and `clear(locales?)` |
| `readRouteTables` | `(source, locale) => Promise<RouteTables>` | The read for that cache |
| `createFileTableCache` | `({ read, ttlMs }) => FileTableCache` | File route tables, with `route(locale, path, { fresh })` |
| `resolveServed` | `(source, site, path, locale) => Promise<ContentResolution>` | The published page of a content path |
| `unavailableOf` | `(resolution) => ServiceUnavailable \| undefined` | The 503 for a source that failed |
| `readSiteSettings` | `(source, locale, { assetBaseUrl? }) => Promise<SiteSettings>` | The settings of a language |
| `fetchDraft` | `(apiUrl, query, send?) => Promise<DraftLookup>` | `page`, `not-found`, `render-failed`, `token-rejected`, `ended`. `query` has `token` and either `entryId`, or `siteId`, `locale`, `path` |
| `sitePreviewAnswerOf` | `(request, { send, live }) => Promise<SitePreviewAnswer>` | A page of a launch |
| `sitePreviewMenusOf` | `(request, { send, published }) => Promise<menus>` | The menus of a launch |

Requests and answers.

| Name | Signature | Effect |
| --- | --- | --- |
| `requestDecisionOf` | `(input, site, lookups: RequestLookups) => Promise<RequestAnswer>` | `continue`, `rewrite`, `redirect`, `render`, `file`, or `unavailable` |
| `handlerDecisionOf` | `(table: HandlerTable, method, segments) => HandlerDecision` | `serve`, `options`, `not-allowed`, `not-found` |
| `menusRequestOf`, `settingsRequestOf`, `filesRequestOf`, `searchRequestOf` | `(params: URLSearchParams, settings)` | Checks the query of that route |
| `formRelayOf` | `({ raw, siteId, declaredLength? }) => FormRelay` | The body to send on, or the error |
| `FORM_SUBMIT_PATH`, `FORM_BODY_LIMIT_BYTES` | Constants | The API path of forms, and the limit |
| `assetFileUpstreamOf` | `(urlPath, apiUrl) => string \| undefined` | The API address of an original file |
| `upstreamRequestHeaders`, `upstreamFileHeaders`, `proxiedFileStatusOf` | See [core/integration.md](core/integration.md#file-routes-and-the-file-base) | Headers and status of a streamed file |
| `verifyRevalidateCall` | `({ body, timestamp, signature, secret }, now) => RevalidateVerdict` | Checks the webhook |
| `WEBHOOK_HEADERS` | `{ timestamp, signature, ... }` | The header names |
| `revalidatedPathsOf`, `revalidatedLocalesOf` | `(site, ...)` | What a publish changed |
| `defineSource` | `<T>(source: RecordSource<T>) => RecordSource<T>` | Declares a record source. See [Record sources](#record-sources) |
| `recordSourcesOf` | `(exports, warn) => RecordSources` | The sources of a sources file: each export with `search` and `get` |
| `extensionHandler` | `({ sources, secret, name, version?, imageBase? }) => (request: Request) => Promise<Response>` | Answers `/_vitrant/extension`. Only in `@vitrant/react/server` |
| `extensionSecretOf`, `recordDeadlineOf` | `(env) => string \| undefined`, `(value, optionName) => number` | `VITRANT_EXTENSION_SECRET`, and the deadline from 100 to 30000, default 2000 |
| `snapshotRecordStepOf` | `(snapshot, sources, { deadlineMs }) => Promise<{ snapshot, validForSeconds? }>` | The record step on a snapshot. Only in `@vitrant/react/server` |
| `cacheControlWithin` | `(control, seconds) => string` | Caps `s-maxage` and `stale-while-revalidate`. 0 gives `no-store` |
| `previewExchangeOf` | `({ url, forwardedProto?, basePath, safeSitePath }) => PreviewExchange` | Token, address, and cookie life of `/_vitrant/preview` |
| `leavePreviewOf` | `({ url, basePath, safeSitePath }) => { status: 303, location }` | The way out |
| `previewTokenOf` | `(cookie, { framed, byEntry, sitePreview }) => string \| undefined` | The token, only where a draft can show |
| `PREVIEW_COOKIE`, `previewCookieOptions`, `setCookieHeader`, `cookieFromHeader`, `cookiesFromHeader` | Cookie helpers | `vitrant_preview` |
| `PREVIEW_END_CODES`, `VitrantPreviewEnd` | `preview-ended`, `launch-closed` | Why a preview ended |
| `SOURCE_UNAVAILABLE` | `{ status: 503, message, headers }` | The answer without a source |
| `isSitePreviewAddress`, `fromSitePreviewAddress` | `(address)` | The addresses below `/_vitrant/site-preview` |

Page state.

| Name | Signature | Effect |
| --- | --- | --- |
| `livePageStateOf` | `(resolution, snapshot, settings, split) => VitrantPageState` | State of a published page |
| `requestPageStateOf` | `(resolution, snapshot, settings, { origin, hosted, pageUrl }) => VitrantPageState` | State of a draft |
| `pagePropsOf` | `(state, settings, split) => { state, address }` | The props of a page |
| `draftResolutionOf` | `(snapshot, framed, published?, launch?, viewAs?) => ResolveResponse` | A draft as a resolution |
| `requestOriginOf` | `(headers, { trustProxy }) => { origin, hosted }` | The origin of a request |
| `redirectTargetOf`, `redirectCacheControl` | `(site, locale, resolution)`, `()` | A redirect of a resolution |
| `fileNavigationOf`, `fileBaseUnder` | `(resolution, base)`, `(appBase, base)` | A file as a redirect |
| `siteOriginOf` | `(site, request?) => string \| undefined` | The public origin |
| `sitemapOf` | `(source, site, origin, appBase) => Promise<entries>` | Sitemap entries |

Rules and build.

| Name | Signature | Effect |
| --- | --- | --- |
| `visitorPageOf` | `(snapshot, read: RequestReader, options) => VisitorPage` | Decides rules: `snapshot`, `headers`, `experiments?`, `setCookie?` |
| `visitorPreviewOf`, `viewAsPreviewOf` | `(snapshot, signals)`, `(snapshot, viewAs?)` | The same for a draft |
| `visitorSeedFromBytes` | `(bytes) => string` | A seed for an experiment |
| `deliveryModeOfSnapshot` | `(config, snapshot) => { mode, revalidateSeconds }` | The mode of a page |
| `withSiteLanguages` | `(options, { mode, variablePrefix }, env, say) => Promise<options>` | The languages of the site for a build. `mode: 'must'` stops without the API |
| `frontendDeclarationOf`, `withRequestRules` | `(options, env?)`, `(declaration, rules)` | What the frontend declares in the manifest |

### Names for both sides

`@vitrant/react` exports these names. Browser code and server code use them.

| Name | Signature | Effect |
| --- | --- | --- |
| `editLocaleOf`, `editPathOf` | `(site, query) => string` | The language and path of the edit page |
| `queryText` | `(value: unknown) => string \| undefined` | One text from a query value |
| `resolveSettings` | `(properties, { assets, links, assetBaseUrl, assetToken }) => SiteSettings` | Draft settings with addresses |
| `splitSiteAddress` | `(site, urlPath, search?, country?) => { locale, path }` | Reads an address |
| `asSiteId` | `(value: string) => SiteId` | The typed site id |
| `imageWidthTable` | `(manifest) => ImageWidthTable` | The widths of each block |
| `isEditMode` | `(context) => boolean` | Edit mode |
| `isLinkRef`, `isResolvedListing` | Type guards | A link value, a listing with items |
| `MENU_KEY_PATTERN` | `RegExp` | The allowed menu keys |
| `BlockSchema`, `TemplateSchema`, `Manifest`, `EntrySnapshot`, `ListingItem`, `SignalSet` | Types | See [core/content-model.md](core/content-model.md#entries-nodes-and-snapshots) |
| `CollectionDeclaration` | `{ key, label, templates, defaultSort?, columns? }` | One collection |
| `DeliverySupportTable` | One `{ support }` for `prerendered`, `on-demand`, `server-rendered` | What the server does |

### Edit session and manifest

| Name | Entry | Signature | Effect |
| --- | --- | --- | --- |
| `adminOriginsOf` | `@vitrant/react` | `({ adminOrigins? }, env, apiUrl?) => string[]` | Option, `VITRANT_ADMIN_ORIGINS`, or the default |
| `frameAncestorsPolicy` | `@vitrant/react` | `(adminOrigins) => string` | The header value |
| `safeSitePath` | `@vitrant/react` | `(target) => string` | A path of this site, else `/` |
| `createEditSession`, `createWindowTransport`, `parentOriginHint` | `@vitrant/react` | See [core/integration.md](core/integration.md#the-edit-page) | The edit session |
| `describeSessionState` | `@vitrant/react` | `(state: SessionState \| undefined, framed) => string` | The status text, or empty |
| `EDIT_PAGE_STYLES` | `@vitrant/react` | `string` | The styles of the edit page |
| `findFrontend` | `@vitrant/devkit` | `(directories, { componentSuffixes, fresh }) => Promise<Result>` | Finds schemas and components |
| `buildFrontendManifest` | `@vitrant/devkit` | `({ frontendId, deploymentId, discovered, collections, frontend }) => Manifest` | Builds the manifest |
| `manifestContentHash` | `@vitrant/devkit` | `(manifest) => string` | A hash for the deployment id |
| `lintManifest`, `formatLintReport` | `@vitrant/devkit` | `(manifest) => LintReport`, `(report) => string` | Checks the manifest |
| `pushManifest` | `@vitrant/devkit` | `(apiUrl, token, manifest, { activate?, environment? }) => Promise` | Sends it. Throws when the API refuses |

`@vitrant/devkit/conformance` gives `adapterMarkupProblems`, `pageLanguageProblems`, and `previewNoticeProblems`, see [core/integration.md](core/integration.md#markup-rules-and-how-to-check-them).

### Names of React Router and Vite

| Name | Entry | Effect |
| --- | --- | --- |
| `createRequestHandler` | `react-router` | Turns the server build into a function of `Request` |
| `data` | `react-router` | A loader result with status and headers |
| `virtual:react-router/server-build` | Vite module | The server build |
| `createRequestListener` | `@remix-run/node-fetch-server` | Turns that function into a Node listener |
