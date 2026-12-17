# Angular frontend

This file shows how to build an Angular website for Vitrant with `@vitrant/angular`: Angular CLI, server rendering with `@angular/ssr`, standalone components, and signals. Read [core/overview.md](./core/overview.md) first for the parts of Vitrant and the words. Then read this file from the top the first time, and use [Troubleshooting](#troubleshooting) and [API reference](#api-reference) later.

For a remote development API, set `VITRANT_SYNC_MANIFEST=true` or set `syncManifest: true` in the development builder. On save, the API activates a compatible schema immediately. The visible admin follows it at its next five-second check.
The dev server reloads components in the preview frame. If the API refuses a change, the terminal lists the blockers.
The previous manifest stays active.

## Contents

- [What you build](#what-you-build)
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
- [Upgrade the packages](#upgrade-the-packages)
- [Verify your frontend](#verify-your-frontend)
- [Troubleshooting](#troubleshooting)
- [API reference](#api-reference)

## What you build

Read this when you start a project, to know what the adapter does and what you write.

You build one Angular application with a Node server. Editors write content in the Vitrant admin. Your application reads the published content from the Vitrant API and draws it with your components. The same application also is the editing surface: the admin shows your edit page in a frame.

The adapter gives you data, behaviour, and editing. You own every element that a visitor sees. A production render has no class, no inline style, and no attribute from the adapter.

| Part | Who writes it | Where |
| --- | --- | --- |
| Block runtime: node list, slots, rich text, table, image, embed, form, head | Adapter | `@vitrant/angular` |
| Routes, resolvers, edit page, preview pages, menus, settings, search | Adapter | `@vitrant/angular/router` |
| Request handler: redirects, 404, previews, every route below `/_vitrant/`, sitemap, robots | Adapter | `@vitrant/angular/server` |
| Build step: block registry, route list, manifest | Adapter | Builders `@vitrant/angular:application` and `@vitrant/angular:dev-server` |
| Blocks: one schema and one component each | You | `src/app/blocks/` |
| Templates: what a page, a menu, or a data entry holds | You | `src/app/templates/` |
| Page component, layout, styles | You | `src/app/vitrant/`, `src/app/components/` |
| Not-found page, preview-ended page, preview notice, edit frame | You | `src/app/vitrant/`, `src/app/components/` |
| Words that your site writes itself (buttons, error texts) | You | Your own module |

A request goes through your application in this order:

```text
browser
  -> Express server (src/server.ts)
       1. static files of the build
       2. request handler of Vitrant: /_vitrant/*, /sitemap.xml, /robots.txt,
          redirects, 404, file routes, previews
       3. Angular handler: renders the page
  -> Angular router: vitrantRoutes() -> resolver -> your page component
       -> *vitrantSnapshotView -> your block components
```

Always do these four things. Each one has a reason.

| Rule | Reason |
| --- | --- |
| Always mount the static files before the request handler. | The handler redirects a path with an upper case letter. A hashed file of the build must never be redirected. |
| Always mount the request handler before the Angular handler. | The Angular handler would answer redirects, 404 pages, and previews wrongly. |
| Always keep every block renderable on the server. | A page renders on the server first. A browser global in a constructor stops that render. |
| Never write the Vitrant API address, the webhook secret, or the manifest token into browser code. | The browser gets only the public settings. A token in a bundle is public. |

## Requirements

Read this when you create the project, or when an install or a build fails with a version error.

| Software | Version |
| --- | --- |
| Node.js | 24.24.0 or later. Older releases have known vulnerabilities. |
| Angular: every `@angular/*` package | 22.2.1 or later in the 22 line. Pin every `@angular/*` package to the same exact version, for example `22.2.2`, because they peer-depend on each other. |
| Angular CLI | The same 22.2.1 or later |
| TypeScript | 6.0 |
| RxJS | 7.4 or later in the 7 line |
| Express | 5 (the Angular generator writes it) |
| zone.js | Optional. The adapter works with zone.js and without it. |

The adapter supports standalone components only. It does not support NgModule declarations of block components.

This guide describes these package versions. Read the versions that you installed from `node_modules/@vitrant/<name>/package.json`.

| Package | Version | Add it to `dependencies` when |
| --- | --- | --- |
| `@vitrant/angular` | 0.36.0 | `dependencies`, always. `ng add` does it. |
| `@vitrant/devkit` | The version of `@vitrant/angular` | `devDependencies`, only for the checks in CI. |

Your code imports no other Vitrant package. The main entry of `@vitrant/angular` also exports every name of `@vitrant/core`, and `@vitrant/angular/server` every name of `@vitrant/core/server`.

A schema file runs in Node during the build, and Node cannot load the main entry, which holds Angular components. In a schema file, import types with `import type` from `@vitrant/angular`, and import values from `@vitrant/angular/server`.

The Vitrant API and the admin must be the same release as these packages. See [Versions and compatibility](./core/overview.md#versions-and-compatibility).

You need a running Vitrant install and these facts about it before you start:

| Fact | Where you find it | Used by |
| --- | --- | --- |
| API address, for example `http://127.0.0.1:4400` | The operator | Build and server |
| Site id | The site record in the admin | Build and server |
| Manifest token | Set `VITRANT_MANIFEST_TOKEN` on the container and the frontend. See the Docker setup in the core overview. | Build and dev server |
| Admin origin | The address of the admin in the browser | Server |
| Webhook secret | The admin makes it and shows it once, when you add the webhook | Server |

See [Tokens, secrets, and where they live](./core/overview.md#tokens-secrets-and-where-they-live).

## Set up the project

Read this when you create a new project or add Vitrant to an existing Angular application.

### Create the application

1. Create an Angular application with server rendering.

```bash
ng new my-site --ssr
cd my-site
```

2. Add the adapter. Every option is optional.

```bash
ng add @vitrant/angular --site-id=my-site --api-url=http://127.0.0.1:4400
```

With pnpm 11, a clean install stops with `ERR_PNPM_IGNORED_BUILDS` until you allow or refuse every dependency that has a build script. Write this in `pnpm-workspace.yaml` of the project. `esbuild` needs its script. The other three work without theirs.

```text
allowBuilds:
  '@parcel/watcher': false
  esbuild: true
  lmdb: false
  msgpackr-extract: false
```

3. `ng add` creates the folders `src/app/blocks` and `src/app/templates`, and sets `projects.<name>.architect.build.options.vitrant.templates` to `src/app/templates`. For a project that an earlier version of the package set up, run `mkdir -p src/app/blocks src/app/templates` and set that option yourself.

4. Write at least one block ([Write a block](#write-a-block)) and one page template ([Templates, menus, settings, and collections](#templates-menus-settings-and-collections)).

5. Write the generated folder once, so that your editor finds the imports.

```bash
node node_modules/@vitrant/angular/dist/build/bin.js collect
```

6. In the admin, set up the site before the first build, because the build reads its languages and its address.
   - A new site: open **Settings**, **Sites**, choose **New site**, use your site id, set **Frontend id** to the value of `vitrant.frontendId` in `angular.json`, and choose **Create site**.
   - A site that exists: read its **Frontend id** in the site settings under **Frontend and delivery**, and set `vitrant.frontendId` in `angular.json` to this value. A site without a **Frontend id** of its own uses its site id. `ng add` writes the project name, which is often another value.
   - Then set **Public address** under **Site address** in the site settings to the address that visitors use. Without it the pages have no alternate language links, and `/sitemap.xml` is empty.

7. Start the development server with the manifest token of your Vitrant install.

```bash
VITRANT_MANIFEST_TOKEN=<manifest token> ng serve
```

8. In the admin, open the site settings, section **Preview**, and set **Frontend URL** to the address of your frontend, for example `http://localhost:4200`. The editor then loads your edit page. In development, use the same host name for the admin and the frontend: `localhost` and `127.0.0.1` count as two sites for cookies. Serve the frontend on another origin than the admin.

To verify: the terminal prints `Vitrant build step: ... blocks and ... templates for site "my-site"`. The number of templates is at least 1, and the terminal prints no warning that starts with `No template was found`. Then it prints `Vitrant manifest ... is active in the API`. `http://localhost:4200/_vitrant/config` answers JSON with your site id.

When your frontend declares delivery or site search values, apply them after the first push: in the site settings, **Frontend and delivery**, **Use the frontend's values**, **Save delivery**, and in **Site search**, **Use the website's values**, **Save search settings**.

### What ng add writes

`ng add` takes these options.

| Option | Type | Default | Effect |
| --- | --- | --- | --- |
| `--project` | string | The only application, or the current project | The application to set up |
| `--site-id` | string | `site` | Written as `vitrant.siteId` |
| `--frontend-id` | string | The project name | Written as `vitrant.frontendId` |
| `--api-url` | string | Not written | Written as `vitrant.apiUrl` only when you give it. Without it the build and the server use `VITRANT_API_URL`, then `http://127.0.0.1:4400`. |

It changes these files.

| File | Change |
| --- | --- |
| `angular.json` | Build builder becomes `@vitrant/angular:application`. Serve builder becomes `@vitrant/angular:dev-server`. Adds the `vitrant` options with `siteId`, `frontendId`, `templates` set to `src/app/templates`, and `apiUrl` when given. An existing value stays. Adds `localhost` and `127.0.0.1` to `security.allowedHosts`. |
| `src/server.ts` | Adds the request handler of Vitrant before the Angular middleware. |
| `src/app/app.config.ts` | Adds `provideVitrant()` and `provideVitrantBlocks(vitrantRegistry)`. Changes `provideClientHydration()` to `provideClientHydration(withEventReplay())`. |
| `src/app/app.config.server.ts` | Adds `provideVitrantServer(sharedVitrantServer(vitrantBuild, process.env, { visitors: visitorOptions }))`. |
| `src/app/app.routes.ts` | Sets the routes to `vitrantRoutes(...)`, only when the routes are an empty list. |
| `src/app/app.routes.server.ts` | Sets the server routes to `vitrantServerRouteTable(vitrantServerRouteList)`. |
| `.gitignore` | Adds `src/generated/` and `.vitrant/`. |

It writes these files only when they do not exist.

| File | Content |
| --- | --- |
| `src/app/vitrant/entry-page.ts` | A starter page that draws the blocks. It does not write the head of the page. Replace it, see [The page component](#the-page-component). |
| `src/app/vitrant/not-found.ts` | A starter not-found component with the inputs `place`, `language`, and `address`. |
| `src/app/vitrant/visitor-options.ts` | `export const visitorOptions: VitrantVisitorOptions = {}` |
| `src/app/blocks/.gitkeep` | An empty file, only when the folder `src/app/blocks` holds no file. The folder is the default of the option `blocks`. |
| `src/app/templates/.gitkeep` | An empty file, only when the folder `src/app/templates` holds no file. The option `templates` names this folder. |

`ng add` does not write `collections`, `requires`, `delivery`, or `search`. Add these yourself.

A second run of `ng add` changes nothing. `ng add` changes a file only when the file is what the Angular generator writes. For any other file it prints `<path> was not changed. <reason> Write these lines by hand:` and the lines. Copy those lines, or use the complete files in this section.

### The finished project

This is the file tree of a finished project. The build writes the files that are marked as generated.

```text
my-site/
  angular.json
  package.json
  tsconfig.json
  tsconfig.app.json
  .gitignore
  .vitrant/                        generated: manifest and editor JSON Schemas
  public/
    favicon.ico
    _vitrant/examples/             example images of your blocks
  src/
    index.html
    main.ts                    Angular generator, unchanged
    main.server.ts             Angular generator, unchanged
    server.ts
    base-href.ts               only for the server.ts of this guide
    styles.css
    generated/                 generated: do not edit, do not commit
      vitrant-registry.ts
      vitrant-build.ts
      vitrant-routes.ts
      vitrant-manifest.ts
    app/
      app.ts                   Angular generator: a router outlet
      app.html
      app.config.ts
      app.config.server.ts
      app.routes.ts
      app.routes.server.ts
      vitrant/
        entry-page.ts
        not-found.ts
        preview-ended.ts
        edit-frame.ts
        visitor-options.ts
        consent-cookie.ts      only for experiments
      components/              your layout and helpers
      blocks/
        heading.schema.ts
        heading.ts
        ...
      templates/
        landing.schema.json
        menu.schema.json
        ...
```

### TypeScript settings

The samples in this file that name a file import local modules with the extension `.ts`, for example `from './app.config.ts'`. To copy them as they are, set these compiler options in `tsconfig.json`. Without them, remove the extension from the local imports.

```json
{
  "compilerOptions": {
    "rewriteRelativeImportExtensions": true,
    "experimentalDecorators": true
  }
}
```

Keep `strict` and `angularCompilerOptions.strictTemplates` on. The adapter types compile with `exactOptionalPropertyTypes` and `noUncheckedIndexedAccess`.

### The server file

`ng add` writes the Vitrant lines into the `src/server.ts` of the Angular generator. This is the complete result for one site. Use it when your deployment serves one site.

```ts
import {
  AngularNodeAppEngine,
  createNodeRequestHandler,
  createWebRequestFromNodeRequest,
  isMainModule,
  writeResponseToNodeResponse,
} from '@angular/ssr/node'
import { createVitrantRequestHandler, sharedVitrantServer, webRequestOf } from '@vitrant/angular/server'
import express from 'express'
import { join } from 'node:path'
import { visitorOptions } from './app/vitrant/visitor-options'
import { vitrantBuild } from './generated/vitrant-build'

const browserDistFolder = join(import.meta.dirname, '../browser')

const app = express()
const angularApp = new AngularNodeAppEngine()

app.use(
  express.static(browserDistFolder, {
    maxAge: '1y',
    index: false,
    redirect: false,
  }),
)

const vitrant = createVitrantRequestHandler({
  server: sharedVitrantServer(vitrantBuild, process.env, { exitCodeOnError: true, visitors: visitorOptions }),
  render: (request) => angularApp.handle(request),
})

app.use((req, res, next) => {
  const request = webRequestOf(() => createWebRequestFromNodeRequest(req))
  if (request instanceof Response) {
    writeResponseToNodeResponse(request, res).catch(next)
    return
  }
  vitrant(request)
    .then((response) => (response ? writeResponseToNodeResponse(response, res) : next()))
    .catch(next)
})

app.use((req, res, next) => {
  angularApp
    .handle(req)
    .then((response) => (response ? writeResponseToNodeResponse(response, res) : next()))
    .catch(next)
})

if (isMainModule(import.meta.url) || process.env['pm_id']) {
  const port = process.env['PORT'] || 4000
  app.listen(port, (error) => {
    if (error) {
      throw error
    }
    console.log(`Node Express server listening on http://localhost:${port}`)
  })
}

export const reqHandler = createNodeRequestHandler(app)
```

- `sharedVitrantServer()` reads the settings of the build and the variables of the process. With `exitCodeOnError: true` a bad variable prints one sentence and the process exits with code 1.
- `webRequestOf()` answers 404 for a request that the platform cannot read, such as one with a broken `Host` header. Without it that request fails the process.
- The handler answers `null` for a request that is not its own. Then call `next()`.
- Add your own routes before the handler when their path is not a page of Vitrant. The handler can redirect or answer 404 for any other path.

For an application below a base path (`baseHref`), serve the static files below that path. The next sample does that, and it also serves [several sites](#several-sites). It works without the multi-site mode too.

```ts file=src/server.ts
import { readFileSync } from 'node:fs'
import { join } from 'node:path'
import {
  AngularNodeAppEngine,
  createNodeRequestHandler,
  createWebRequestFromNodeRequest,
  isMainModule,
  writeResponseToNodeResponse,
} from '@angular/ssr/node'
import {
  createVitrantRequestHandler,
  createVitrantSiteHandler,
  createVitrantSites,
  sharedVitrantServer,
  type VitrantSite,
  webRequestOf,
} from '@vitrant/angular/server'
import express from 'express'
import { projectFormDestinations, projectSources } from './app/vitrant/project-sources.ts'
import { visitorOptions } from './app/vitrant/visitor-options.ts'
import { baseHrefOf } from './base-href.ts'
import { vitrantBuild } from './generated/vitrant-build.ts'

const browserDistFolder = join(import.meta.dirname, '../browser')
const baseHref = baseHrefOf(readIndex())

/**
 * Reads the page the build wrote next to the server. The development server has none, so a site served by it has no base.
 */
function readIndex(): string {
  try {
    return readFileSync(join(import.meta.dirname, 'index.server.html'), 'utf8')
  } catch {
    return ''
  }
}

const app = express()
const angularApp = new AngularNodeAppEngine()
const server = sharedVitrantServer(vitrantBuild, process.env, {
  exitCodeOnError: true,
  visitors: visitorOptions,
  sources: projectSources,
  formDestinations: projectFormDestinations,
})

/**
 * The mode "by-address" (the build was made with VITRANT_SITES=by-address): one process answers every site of the install. It is off for a build without the mode.
 */
const sites =
  server.settings.sites === undefined
    ? undefined
    : createVitrantSites(vitrantBuild, process.env, {
        visitors: visitorOptions,
        sources: projectSources,
        formDestinations: projectFormDestinations,
      })
const siteHandler = createVitrantSiteHandler({ render: (request, context) => angularApp.handle(request, context) })
const siteOf = (response: express.Response): VitrantSite | undefined => response.locals['vitrantSite'] as VitrantSite | undefined
const siteRequestOf = (response: express.Response): Request | undefined => response.locals['vitrantSiteRequest'] as Request | undefined

/**
 * Read the request first. A request the platform cannot read, such as one with a host that is no address, is answered here with 404, in both modes.
 */
app.use((req, res, next) => {
  const request = webRequestOf(() => createWebRequestFromNodeRequest(req))
  if (request instanceof Response) {
    writeResponseToNodeResponse(request, res).catch(next)
    return
  }
  res.locals['vitrantRequest'] = request
  next()
})

/**
 * Find the site next. A host no site claims is answered here with 404, and the path of the request becomes the path inside the site, so the files
 * below the prefix of a site are found where the build wrote them. A signed revalidation call names its site in its body and comes with the request
 * the step rebuilt. A path of the sample sets belongs to no site, so it goes on with no site.
 */
if (sites !== undefined) {
  app.use((req, res, next) => {
    sites
      .step(res.locals['vitrantRequest'] as Request)
      .then((step) => {
        if (step.kind === 'answer') {
          return writeResponseToNodeResponse(step.response, res)
        }
        if (step.kind === 'free') {
          return next()
        }
        res.locals['vitrantSite'] = step.site
        res.locals['vitrantSiteRequest'] = step.request
        req.url = step.address
        return next()
      })
      .catch(next)
  })
}

/**
 * Serve static files from /browser, below the base href the site was built for.
 */
app.use(
  baseHref,
  express.static(browserDistFolder, {
    maxAge: '1y',
    index: false,
    redirect: false,
  }),
)

/**
 * Answer the routes of Vitrant: the redirects and the 404 page of a request, the preview, the revalidate route, the menus, the search, the
 * forms, the files, and the sitemap. Everything else goes on to Angular.
 */
const vitrant = createVitrantRequestHandler({ server, render: (request) => angularApp.handle(request) })

app.use((req, res, next) => {
  const site = siteOf(res)
  const request = siteRequestOf(res) ?? createWebRequestFromNodeRequest(req)
  const answer = site === undefined ? vitrant(request) : siteHandler(request, site)
  answer.then((response) => (response ? writeResponseToNodeResponse(response, res) : next())).catch(next)
})

/**
 * Handle all other requests by rendering the Angular application. A request of a site was rendered above.
 */
app.use((req, res, next) => {
  if (siteOf(res) !== undefined) {
    next()
    return
  }
  angularApp
    .handle(req)
    .then((response) => (response ? writeResponseToNodeResponse(response, res) : next()))
    .catch(next)
})

/**
 * Start the server if this module is the main entry point, or it is ran via PM2.
 * The server listens on the port defined by the `PORT` environment variable, or defaults to 4000.
 */
if (isMainModule(import.meta.url) || process.env['pm_id']) {
  const port = process.env['PORT'] || 4000
  app.listen(port, (error) => {
    if (error) {
      throw error
    }

    console.log(`Node Express server listening on http://localhost:${port}`)
  })
}

/**
 * Request handler used by the Angular CLI (for dev-server and during build) or Firebase Cloud Functions.
 */
export const reqHandler = createNodeRequestHandler(app)
```

```ts file=src/base-href.ts
/**
 * Reads the base href of a built page, which is the path the site is served below. A page without one is served at the root.
 */
export function baseHrefOf(html: string): string {
  const found = /<base\s+href="([^"]*)"/i.exec(html)?.[1]
  return found === undefined || !found.startsWith('/') ? '/' : found
}
```

### The application providers

`app.config.ts` holds the providers of the browser and of the server render.

```ts file=src/app/app.config.ts
import { type ApplicationConfig, ErrorHandler, provideBrowserGlobalErrorListeners } from '@angular/core'
import { provideClientHydration, withEventReplay } from '@angular/platform-browser'
import { provideRouter } from '@angular/router'
import { provideVitrantBlocks } from '@vitrant/angular'
import { provideVitrant } from '@vitrant/angular/router'
import { vitrantRegistry } from '../generated/vitrant-registry.ts'
import { routes } from './app.routes.ts'
import { provideSiteConsent } from './components/consent.ts'
import { provideSiteEmbedProviders } from './components/embed-providers.ts'
import { SiteErrorHandler } from './components/error-handler.ts'
import { provideSiteImageWidths } from './components/image-widths.ts'

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    { provide: ErrorHandler, useClass: SiteErrorHandler },
    provideVitrant(),
    provideVitrantBlocks(vitrantRegistry),
    provideSiteImageWidths(() => import('../generated/vitrant-manifest.ts').then((module) => module.manifest)),
    provideSiteConsent(),
    provideSiteEmbedProviders(),
    provideRouter(routes),
    provideClientHydration(withEventReplay()),
  ],
}
```

| Provider | Required | What it does |
| --- | --- | --- |
| `provideVitrant()` | Yes | Gives the application the public settings of Vitrant: from the server, from the transfer state, or from `/_vitrant/config`. |
| `provideVitrantBlocks(vitrantRegistry)` | Yes | Maps each block type to your component. |
| `provideRouter(routes)` | Yes | The routes of `vitrantRoutes()`. |
| `provideClientHydration(withEventReplay())` | Yes | Hydration. Event replay keeps a click that came before the browser code loaded. |
| `provideSiteImageWidths(...)` | Recommended | Your wrapper around `provideVitrantImageWidths()`, see [Images](#images). |
| `provideSiteConsent()` | When you embed content | Your consent store, see [Embeds](#embeds). |
| `provideSiteEmbedProviders()` | No | The adapter uses all built-in providers without it. See [Embeds](#embeds). |
| `{ provide: ErrorHandler, useClass: SiteErrorHandler }` | Optional | Your error handler. The adapter reports a failed block to it. |

The error handler of the sample ignores one browser notice that the edit page causes.

```ts file=src/app/components/error-handler.ts
import { ErrorHandler, Injectable } from '@angular/core'

const BENIGN = /^ResizeObserver loop/

/**
 * Reports errors as Angular does, except the loop notice of a resize observer. A browser sends it when a layout settles in two steps, and
 * the rects the edit page reports to the admin make it settle that way. It is no fault of the page.
 */
@Injectable()
export class SiteErrorHandler extends ErrorHandler {
  override handleError(error: unknown): void {
    if (error instanceof Error && BENIGN.test(error.message)) {
      return
    }
    super.handleError(error)
  }
}
```

`app.config.server.ts` adds server rendering and the server of Vitrant.

```ts file=src/app/app.config.server.ts
import { type ApplicationConfig, mergeApplicationConfig } from '@angular/core'
import { provideServerRendering, withRoutes } from '@angular/ssr'
import { provideVitrantServer, provideVitrantSiteServer } from '@vitrant/angular/router'
import { sharedVitrantServer } from '@vitrant/angular/server'
import { vitrantBuild } from '../generated/vitrant-build.ts'
import { appConfig } from './app.config.ts'
import { serverRoutes } from './app.routes.server.ts'
import { projectFormDestinations, projectSources } from './vitrant/project-sources.ts'
import { visitorOptions } from './vitrant/visitor-options.ts'

const server = sharedVitrantServer(vitrantBuild, process.env, {
  visitors: visitorOptions,
  sources: projectSources,
  formDestinations: projectFormDestinations,
})

/**
 * A build for one site binds the render to the server of the process. A build for the mode "by-address" takes the server of the site in the request context of each render.
 */
const serverConfig: ApplicationConfig = {
  providers: [
    provideServerRendering(withRoutes(serverRoutes)),
    server.settings.sites === undefined ? provideVitrantServer(server) : provideVitrantSiteServer(server),
  ],
}

export const config = mergeApplicationConfig(appConfig, serverConfig)
```

For one site you can write `provideVitrantServer(server)` only. Call `sharedVitrantServer()` with the same `visitors` options in `server.ts` and here. The first call of the process builds the server, and later calls get that server with the options of the first call.

### The routes

`vitrantRoutes()` builds all routes of Vitrant from your components.

```ts file=src/app/app.routes.ts
import type { Routes } from '@angular/router'
import { vitrantRoutes } from '@vitrant/angular/router'
import { vitrantServerRouteList } from '../generated/vitrant-routes.ts'
import { withLazyEditFrame } from './components/edit-route.ts'
import { EntryPage } from './vitrant/entry-page.ts'
import { NotFound } from './vitrant/not-found.ts'
import { PreviewEnded } from './vitrant/preview-ended.ts'

export const routes: Routes = withLazyEditFrame(
  vitrantRoutes({
    page: EntryPage,
    notFound: NotFound,
    previewEnded: PreviewEnded,
    serverRoutes: vitrantServerRouteList,
    manifest: () => import('../generated/vitrant-manifest.ts').then((module) => module.manifest),
  }),
  () => import('./vitrant/edit-frame.ts').then((module) => module.EditFrame),
)
```

`withLazyEditFrame()` is a helper of your project. It loads your edit frame only when the edit route is asked for, so a visitor never loads it.

```ts file=src/app/components/edit-route.ts
import type { Type } from '@angular/core'
import type { Route, Routes } from '@angular/router'

export const EDIT_ROUTE_PATH = '_vitrant/edit'

/**
 * Replaces the component of the edit route with the frame of the site, loaded when the route is asked for. A visitor's browser
 * then never loads the frame or the edit view.
 */
export function withLazyEditFrame(routes: Routes, load: () => Promise<Type<unknown>>): Routes {
  return routes.map((route): Route => {
    if (route.path !== EDIT_ROUTE_PATH) {
      return route
    }
    const { component: _component, loadComponent: _load, ...rest } = route
    return { ...rest, loadComponent: load }
  })
}
```

Without that helper, pass your frame as the option `editFrame` of `vitrantRoutes()`. Without both, the adapter draws its own edit page, which shows the entry without your layout.

| Option of `vitrantRoutes()` | Required | Effect |
| --- | --- | --- |
| `page` | Yes | The component that draws a page |
| `notFound` | Yes | The component for a missing page without a 404 entry, and for a content source that does not answer |
| `previewEnded` | No | The component for a preview that ended. Without it `notFound` draws it. |
| `editFrame` | No | The component of the edit route. Default: the edit page of the adapter, loaded lazily. |
| `manifest` | No | A loader of the generated manifest. The harness page needs it. |
| `serverRoutes` | No | The generated list `vitrantServerRouteList`. Give it: a tool route that the list does not name gets no router route, so a static output holds no page that cannot work. |

The router paths are: `_vitrant/edit`, `_vitrant/harness`, `_vitrant/preview/:entry`, `_vitrant/site-preview`, `_vitrant/site-preview/**`, `_vitrant/live/**`, `_vitrant/not-found/:locale`, one route for each delivery rule of the build, and `**`. Every path of the server routes has a router route of the same path.

Never add a route of your own below `_vitrant/`. A route of your own that is not a Vitrant page goes before the Vitrant routes in the list, and the request handler must also let it pass: see [Troubleshooting](#troubleshooting).

`app.routes.server.ts` maps the generated list to the render modes of `@angular/ssr`.

```ts file=src/app/app.routes.server.ts
import type { ServerRoute } from '@angular/ssr'
import { vitrantServerRouteTable } from '@vitrant/angular/router'
import { vitrantServerRouteList } from '../generated/vitrant-routes.ts'

export const serverRoutes: ServerRoute[] = vitrantServerRouteTable(vitrantServerRouteList)
```

Do not write render modes by hand. Set them with the `delivery` option, see [Delivery modes and caching](#delivery-modes-and-caching).

### The vitrant options

The options sit in `angular.json` under `projects.<name>.architect.build.options.vitrant`. A variable of the environment wins over the option. The dev server reads the options of its build target. This is an example with the common options. Add `search` only for a site with search. `mode` and `resultsPath` must equal **Mode** and **Results path** under **Site search** in the site settings, so read them there first. `/search` is an example.

```json
{
  "builder": "@vitrant/angular:application",
  "options": {
    "browser": "src/main.ts",
    "tsConfig": "tsconfig.app.json",
    "assets": [{ "glob": "**/*", "input": "public" }],
    "styles": ["src/styles.css"],
    "server": "src/main.server.ts",
    "outputMode": "server",
    "security": { "allowedHosts": ["localhost", "127.0.0.1"] },
    "ssr": { "entry": "src/server.ts" },
    "vitrant": {
      "siteId": "my-site",
      "frontendId": "my-site",
      "templates": "src/app/templates",
      "canvasWidth": 1280,
      "delivery": {
        "defaultMode": "prerendered",
        "routes": [
          { "pattern": "/articles/**", "mode": "on-demand" },
          { "pattern": "/live/**", "mode": "server-rendered" }
        ]
      },
      "search": { "mode": "published", "resultsPath": "/search" },
      "collections": [
        {
          "key": "articles",
          "label": "Articles",
          "templates": ["article"],
          "defaultSort": { "field": "publishedAt", "direction": "desc" },
          "columns": ["title", "publishedAt"]
        }
      ]
    }
  }
}
```

| Option | Type | Default | Effect | Variable that wins |
| --- | --- | --- | --- | --- |
| `siteId` | string | `site` | The site this frontend serves | `VITRANT_SITE_ID` |
| `frontendId` | string | `web` | The name of this frontend in the manifest. Keep it stable: Vitrant keeps one active manifest per frontend id. | `VITRANT_FRONTEND_ID` |
| `source` | `api` or `snapshot` | `api` | Where the server reads content. See [Content sources](./core/delivery.md#content-sources). | `VITRANT_SOURCE` |
| `apiUrl` | string | `http://127.0.0.1:4400` | The Vitrant API, as the build and the server reach it | `VITRANT_API_URL` |
| `assetBaseUrl` | string | `<apiUrl>/assets` | Where the browser loads images and files | `VITRANT_ASSET_BASE_URL` |
| `siteUrl` | string (origin) | The address in the site record | The public origin of the site for canonical and alternate links | `VITRANT_SITE_URL` |
| `snapshotDirectory` | string | `data/snapshots` | The folder of the snapshot store for `source: "snapshot"` | `VITRANT_SNAPSHOT_DIR` |
| `notFoundPath` | string | `/404` | The path of the 404 entry. A deployment of one site does not read this from the admin. Set the value of **Path of the not-found page** of the site, and build again after a change. In the mode `by-address`, the server reads it for each site. | None |
| `locales` | string list | From the site record | The languages | `VITRANT_LOCALES` (comma list) |
| `defaultLocale` | string | From the site record | The default language | `VITRANT_DEFAULT_LOCALE` |
| `localePrefix` | `never`, `non-default`, or `always` | From the site record | When an address names the language | `VITRANT_LOCALE_PREFIX` |
| `localeParameter` | string | None | The language is in this query parameter, not in the path | `VITRANT_LOCALE_PARAMETER` |
| `formerLocaleParameter` | string | None | The parameter name that addresses carried before. Old addresses redirect. | `VITRANT_FORMER_LOCALE_PARAMETER` |
| `countries` | list of countries | From the site record | The countries of the site | `VITRANT_COUNTRIES` (JSON) |
| `country` | string | None | The country whose domain this deployment serves | `VITRANT_COUNTRY` |
| `delivery` | object | `{"defaultMode":"prerendered"}` | Render modes per route, see [Delivery modes and caching](#delivery-modes-and-caching) | None |
| `search` | `{ "mode": "off" \| "published" \| "server", "resultsPath"?: string }` | `{"mode":"off"}` | The site search | None |
| `environment` | string | None | The environment name that the build and the dev sync send with the manifest | None |
| `adminOrigins` | list of origins | Local defaults and the origin of the API | Who may frame the edit page | `VITRANT_ADMIN_ORIGINS` (comma list, at server start) |
| `canvasWidth` | integer 320 to 3840 | None | The desktop width of the editing canvas | None |
| `pushManifest` | boolean | `false` | Push and activate the manifest after a successful build | `VITRANT_PUSH_MANIFEST` |
| `blocks` | folder | `src/app/blocks` | The folder of the block pairs | None |
| `templates` | folder | None | The folder of the templates. Without it the manifest has no templates, editors cannot create a page, and the build step warns. `ng add` writes `src/app/templates`. | None |
| `generated` | folder | `src/generated` | Where the build writes its modules | None |
| `basePath` | string | The `baseHref` of the build, else empty | The path below which the site is served. It must equal the Vitrant field **Path after the domain**, see [A site below a path](#a-site-below-a-path) | None |
| `collections` | list of `{ key, label, templates, defaultSort?, columns? }` | None | Collections that editors browse | None |
| `requires` | `{ fieldTypes?, conditionTypes?, querySources?, embedProviders? }` | None | Registry keys that the manifest pins. `requires.embedProviders` is a hard need: a site that does not allow one of these providers refuses your manifest. Leave it out. | None |
| `sources` | file | first of `sources.ts`, `sources.mts`, `sources.js`, `sources.mjs` in `src/app/vitrant` | The file that exports the record sources, see [Record sources](#record-sources) | None |
| `extensionName` | string | the `frontendId` | The name of the extension for `ng serve` and for `/_vitrant/extension` | None |
| `sectionStyles` | list | None | Section styles of your frontend, see [Layouts and section styles](./core/content-model.md#layouts-and-section-styles) | None |
| `design` | object | None | **Site Design** of the theme library. Never set it: `ng build` stops | None |
| `sites` | `by-address` | None | One deployment serves every site, see [Several sites](#several-sites) | `VITRANT_SITES` |
| `siteOverrides` | object: host to site id, or to `{ siteId, country? }` | None | Hosts that your deployment maps itself | `VITRANT_SITE_OVERRIDES` (JSON) |

The schema of the builder refuses an option that is not in this table. A build with no language option and no language variable reads the languages, the address, and the countries from the site record. When one language setting is named, the build takes all of them from the options and variables and does not read the record.

### The generated folder

The build step writes these files, only when their content changes. Never edit them, and never commit them.

| File | Export | Used by |
| --- | --- | --- |
| `src/generated/vitrant-registry.ts` | `vitrantRegistry` | `provideVitrantBlocks()` |
| `src/generated/vitrant-build.ts` | `vitrantBuild: VitrantBuildConfig` | `sharedVitrantServer()`, `createVitrantSites()` |
| `src/generated/vitrant-routes.ts` | `vitrantServerRouteList` | `vitrantRoutes()`, `vitrantServerRouteTable()` |
| `src/generated/vitrant-manifest.ts` | `manifest` | The harness page, the image widths |
| `.vitrant/vitrant-manifest.json` | The manifest as JSON | CI checks |
| `.vitrant/json-schema/` | JSON Schemas for template files | Your editor |

To verify the setup: run `ng build`. It exits 0 and prints the `Vitrant build step` line. Then start the server and open `/_vitrant/config`.

```bash
ng build
NG_ALLOWED_HOSTS=localhost node dist/my-site/server/server.mjs
```

## Environment variables

Read this when you build or start the application, or when a setting does not take effect.

The server reads its variables when it starts. The build reads its variables when it runs. The browser bundle reads no variable. A variable that is set and empty counts as not set. A bad value stops the start or the build with one sentence that names the variable.

| Name | Required | Default | Effect | Example |
| --- | --- | --- | --- | --- |
| `VITRANT_API_URL` | For every API that is not local | `http://127.0.0.1:4400`, or the build value at start | The Vitrant API. Build and start. Server only. | `https://vitrant-api.example.internal` |
| `VITRANT_SITE_ID` | No | The option `siteId` | The site. Build and start. Not used in the multi-site mode. | `my-site` |
| `VITRANT_FRONTEND_ID` | No | The option `frontendId` | The frontend id. Build only. | `my-site` |
| `VITRANT_DEPLOYMENT_ID` | No | `local-<time>` | The name of this build in the manifest. Build only. | `2026-12-07-a1b2c3d` |
| `VITRANT_SOURCE` | No | `api` | `api` or `snapshot`. Build and start. | `api` |
| `VITRANT_SNAPSHOT_DIR` | No | `data/snapshots` | Snapshot folder. Build and start. | `/srv/snapshots` |
| `VITRANT_ASSET_BASE_URL` | When the browser cannot reach the API | `<VITRANT_API_URL>/assets` | Where the browser loads images. Build and start. Set it at build too: a prerendered page keeps the value of the build. | `https://assets.example.com` |
| `VITRANT_SITE_URL` | No | The address of the site record at build | Public origin of the site. Build and start. Wins over the admin, so set it for a staging host only. | `https://staging.example.com` |
| `VITRANT_LOCALES` | No | From the site record at build | Comma list of languages. Build and start. | `en,de` |
| `VITRANT_DEFAULT_LOCALE` | No | From the site record | Default language. Build and start. | `en` |
| `VITRANT_LOCALE_PREFIX` | No | From the site record | `never`, `non-default`, `always`. Build and start. | `non-default` |
| `VITRANT_LOCALE_PARAMETER` | No | None | Language in a query parameter. Build and start. | `lang` |
| `VITRANT_FORMER_LOCALE_PARAMETER` | No | None | The former parameter. Build and start. | `locale` |
| `VITRANT_COUNTRIES` | No | From the site record | JSON list of countries. Build and start. | `[{"code":"at","languages":["de"],"defaultLanguage":"de"}]` |
| `VITRANT_COUNTRY` | For a country domain | None | The country this deployment serves. Build and start. | `at` |
| `VITRANT_MANIFEST_TOKEN` | To push or sync the manifest | None | Secret. Build and dev server only. Never set it on the production server. | |
| `VITRANT_PUSH_MANIFEST` | No | `false` | `true` or `1` pushes and activates the manifest after a successful build. Build only. | `true` |
| `VITRANT_SYNC_MANIFEST` | No | On only when the API is on this machine | Whether `ng serve` syncs the manifest on save. | `true` |
| `VITRANT_SCHEMA_LOAD_TIMEOUT_MS` | No | `180000` | Time limit to load the schema files. Build only. | `300000` |
| `VITRANT_ADMIN_ORIGINS` | In production | The option `adminOrigins`, else local addresses and the origin of the API | Comma list of origins that may frame the edit page. Start. | `https://admin.example.com` |
| `VITRANT_EXTENSION_SECRET` | For record sources or form destinations | None | Secret that the admin shows when you connect the address `<your site>/_vitrant/extension`. Without it the route answers 404 to every call, and the log names the variable once. Start. | |
| `VITRANT_WEBHOOK_SECRET` | To receive publishes | None | Secret. Checks `POST /_vitrant/revalidate`. Without it the route answers 503. With fewer than 16 characters it works, and the server warns. Start. | |
| `VITRANT_TRUST_PROXY` | Behind a proxy | `false` | `true` or `1` lets the server read `X-Forwarded-*` headers and the visitor headers. Set it only when your proxy sets and removes them. Start. | `true` |
| `VITRANT_TABLE_TTL_MS` | No | `30000` | How long the redirect and route tables stay in memory. Start. | `10000` |
| `VITRANT_ASSIGNMENT_SECRET` | For experiments | None | Secret of at least 16 characters that signs the experiment cookie. Start. | |
| `VITRANT_ASSIGNMENT_SECRET_PREVIOUS` | During a secret change | None | The former secret. Needs `VITRANT_ASSIGNMENT_SECRET`. Start. | |
| `VITRANT_COUNTRY_HEADER` | No | None | Header in which your proxy sends the country of the visitor. Needs `VITRANT_TRUST_PROXY`. Start. | `x-country` |
| `VITRANT_SEGMENTS_HEADER` | No | None | Header in which your proxy sends the segments of the visitor. Needs `VITRANT_TRUST_PROXY`. Start. | `x-segments` |
| `VITRANT_SITES` | For the multi-site mode | None | `by-address`. Build and start. | `by-address` |
| `VITRANT_SITE_OVERRIDES` | No | The option `siteOverrides` | JSON object, host to site. Build and start. | `{"staging.example.com":"my-site"}` |
| `PORT` | No | `4000` (the line in `server.ts`) | Port of the server. | `4000` |
| `NG_ALLOWED_HOSTS` | In production | The `security.allowedHosts` of the build, which Angular always adds | Angular: every host name that the deployment answers to, separated by commas. Bare names only, with no scheme, port, or path. Start, and read once: restart after a change. A host that is not on the list gets 400. See [Allowed hosts](#allowed-hosts). | `www.example.com,example.com` |
| `NG_TRUST_PROXY_HEADERS` | No | Angular default | Angular: which forwarded headers to trust. Never list `x-forwarded-prefix` in the multi-site mode. | |

`VITRANT_FRONTEND_ID` and `VITRANT_DEPLOYMENT_ID` are written into the build. All other values that the build and the server both read can change at start without a new build.

The browser gets only the public settings, from the transfer state or `GET /_vitrant/config`: `siteId`, `frontendId`, `deploymentId`, `locales`, `defaultLocale`, `localePrefix`, `localeParameter`, `formerLocaleParameter`, `countries`, `country`, `url`, `siteUrl`, `notFoundPath`, `assetBaseUrl`, `basePath`, `staticOutput`, `adminOrigins`, and `search`. The API address, the webhook secret, and the snapshot folder stay on the server.

`assetBaseUrl` reaches the browser. By default it contains the API address. When the API is not open to visitors, set `VITRANT_ASSET_BASE_URL` to a public address that serves the asset route of the API.

To verify: start the server and read `/_vitrant/config`. It shows the values that the server runs with.

## The page and the edit frame

Read this when you write the page component, the layout, the error pages, or the edit frame.

### The page state

The resolver of a route reads the content, sets the page state, and then your component draws. Read the state with `injectVitrantPage()`. It is a signal of `VitrantPageState`.

| Field | Type | Meaning |
| --- | --- | --- |
| `status` | `'page'` or `'not-found'` | `not-found`: the snapshot is the 404 entry of the language |
| `snapshot` | Snapshot of the entry | The input of `*vitrantSnapshotView`. `snapshot.locale`, `snapshot.path`, `snapshot.properties`, `snapshot.root`, `snapshot.headings` |
| `renderMode` | `'production'`, `'preview'`, or `'edit'` | `preview`: the page shows a draft |
| `framed` | boolean | The page is inside the frame of the admin |
| `sitePreview` | boolean | The page is a page of the site preview of a launch |
| `launch` | `{ name, changes }` or absent | The launch of a site preview |
| `viewedAs` | string or absent | The label of the visitor that a preview shows the page for |
| `leaveAddress` | string or absent | Where leaving the preview goes |
| `draftIssues` | list of `{ code?, message? }` | Why a draft could not render. The page then shows the published version. |
| `head` | `VitrantHead` | Title, language, meta, links, and structured data |
| `assetBaseUrl` | string | Where images of this page load from |
| `languageVersions` | list of `{ locale, href }` | The page in the other languages |
| `countryVersions` | list of `{ country, locale, href }` | The page for the other countries |

`injectVitrantPage()` throws on a page that has no state: the not-found component and the preview-ended component. There, use `inject(VITRANT_PAGE_STATE)`, which is a signal of the state or `undefined`.

### The page component

The page component must do three things: draw the snapshot, write the head, and give the blocks the route. This is a complete page.

```ts file=src/app/vitrant/entry-page.ts
import { Component, computed, effect, inject, type Signal } from '@angular/core'
import { toSignal } from '@angular/core/rxjs-interop'
import { ActivatedRoute } from '@angular/router'
import { injectVitrantExperiments, injectVitrantPage, VitrantHeadService, VitrantSnapshotView } from '@vitrant/angular'
import { map } from 'rxjs'
import { SITE_SEARCH_QUERY } from '../blocks/lib/site-search.ts'
import { injectCurrentRoute } from '../components/current-route.ts'
import { SiteLayout } from '../components/site-layout.ts'

/**
 * The page of the site: the layout around the blocks of the entry. It writes the head of the page, names the parts of the experiments the
 * visitor sees, and hands the search words of the address to the search block.
 */
@Component({
  selector: 'app-entry-page',
  imports: [VitrantSnapshotView, SiteLayout],
  template: `
    <app-site-layout [attr.data-vitrant-versions]="versions()">
      <ng-container *vitrantSnapshotView="page().snapshot; renderMode: page().renderMode; route: route()" />
    </app-site-layout>
  `,
})
export class EntryPage {
  protected readonly page = injectVitrantPage()
  protected readonly route = injectCurrentRoute()
  private readonly experiments = injectVitrantExperiments()
  protected readonly versions: Signal<string | null> = computed(() => {
    const pairs = Object.entries(this.experiments()).map(([id, arm]) => `${id}=${arm}`)
    return pairs.length === 0 ? null : pairs.join(' ')
  })

  constructor() {
    const head = inject(VitrantHeadService)
    effect(() => head.apply(this.page().head))
    const query = inject(SITE_SEARCH_QUERY)
    const words: Signal<string> = toSignal(inject(ActivatedRoute).queryParamMap.pipe(map((params) => params.get('q')?.trim() ?? '')), {
      initialValue: inject(ActivatedRoute).snapshot.queryParamMap.get('q')?.trim() ?? '',
    })
    effect(() => query.set(words()))
  }
}
```

- `*vitrantSnapshotView="snapshot; renderMode: mode; route: route"` draws the whole tree of the entry. It adds no element.
- `renderMode` defaults to `production`. Always pass the render mode of the page state, or a preview looks like the live page to your blocks.
- `route` is the address of the visitor. Blocks read it as `context.route` to mark the current link and to build anchors.
- `VitrantHeadService.apply(head)` writes the head on the server and in the browser. Call it in an `effect`, so a client navigation updates it.
- `SITE_SEARCH_QUERY` and `injectCurrentRoute()` are helpers of your project. See [Search](#search) and the next sample.

The address of the page comes from the router. The handler renders a 404 page at an internal route with the asked address in the query, so a helper must read that.

```ts file=src/app/components/current-route.ts
import { inject, type Signal } from '@angular/core'
import { toSignal } from '@angular/core/rxjs-interop'
import { NavigationEnd, Router } from '@angular/router'
import { filter, map } from 'rxjs'

const BEFORE_QUERY = /[?#].*$/s

/**
 * Cuts the query and the fragment off an address of the router, which leaves the address of the page as a visitor wrote it.
 */
export function pathOf(url: string): string {
  return url.replace(BEFORE_QUERY, '')
}

/**
 * Reads the address the visitor asked for. The handler renders a 404 page at an internal route and names the address in its query,
 * so that address wins over the route. Every other URL gives its path.
 */
export function visitorAddressOf(url: string): string {
  const match = /^\/_vitrant\/not-found\/[^/?#]+\?(?:[^#]*&)?address=([^&#]*)/.exec(url)
  const asked = match?.[1] === undefined ? undefined : safeDecode(match[1])
  return asked?.startsWith('/') && !asked.startsWith('//') ? pathOf(asked) : pathOf(url)
}

function safeDecode(text: string): string | undefined {
  try {
    return decodeURIComponent(text)
  } catch {
    return undefined
  }
}

/**
 * Returns the address of the page in the router, without query and fragment, as a signal that follows every navigation.
 */
export function injectCurrentRoute(): Signal<string> {
  const router = inject(Router)
  return toSignal(
    router.events.pipe(
      filter((event) => event instanceof NavigationEnd),
      map(() => visitorAddressOf(router.url)),
    ),
    { initialValue: visitorAddressOf(router.url) },
  )
}
```

An error page has no page state, so its language comes from the address. `routeLocaleOf()` of `@vitrant/angular` reads it with the public settings.

```ts file=src/app/components/page-locale.ts
import { computed, inject, type Signal } from '@angular/core'
import { routeLocaleOf, VITRANT_PAGE_STATE } from '@vitrant/angular'
import { injectVitrantConfig } from '@vitrant/angular/router'
import { injectCurrentRoute } from './current-route.ts'

/**
 * Returns the language the page speaks as a signal: the language it is told, else the language of the page, else the one the address names.
 * An error page has no page, so the address decides, also below the prefix of the site preview.
 */
export function injectPageLocale(language?: Signal<string>): Signal<string> {
  const config = injectVitrantConfig()
  const page = inject(VITRANT_PAGE_STATE)
  const route = injectCurrentRoute()
  return computed(() => (language?.() ?? '') || page()?.snapshot.locale || routeLocaleOf(config, { path: route(), query: {} }))
}
```

The address of the home page of a language comes from `sitePathUrl()`. On a page of the site preview it needs the prefix of the preview.

```ts file=src/app/components/home-address.ts
import { sitePathUrl, sitePreviewAddress } from '@vitrant/angular'

export interface HomeAddressInput {
  readonly config: Parameters<typeof sitePathUrl>[0]
  readonly language: string
  readonly sitePreview: boolean
}

/**
 * Writes the address of the home page of a language, below the prefix of the site preview when the page is a page of it.
 */
export function homeAddressOf(input: HomeAddressInput): string {
  const address = sitePathUrl(input.config, input.language, '/')
  return input.sitePreview ? sitePreviewAddress(address) : address
}
```

### The layout

The layout is your component. This sample has the skip link, the preview notice, the header with the primary menu, the main region, and the footer. The edit frame reuses it.

The name, the logo, the footer line, and the contact link come from the [site settings](#site-settings). Never write them into your code. Without a name, the header shows the words of the home link.

**Example only.** The keys `primary` and `footer`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

File `src/app/components/site-layout.ts`:

```ts
import { Location, NgTemplateOutlet } from '@angular/common'
import {
  Component,
  computed,
  ElementRef,
  type InputSignal,
  inject,
  input,
  type Signal,
  signal,
  type TemplateRef,
  type WritableSignal,
} from '@angular/core'
import { VITRANT_PAGE_STATE, VitrantSnapshotView, hasText } from '@vitrant/angular'
import {
  vitrantSettingsAssetUrl,
  vitrantSettingsLink,
  injectVitrantConfig,
  injectVitrantMenus,
  injectVitrantSettings,
  type NotFoundPlace,
} from '@vitrant/angular/router'
import { SiteLink } from '../blocks/lib/site-link.ts'
import { siteCopy } from '../copy/site-copy.ts'
import { injectCurrentRoute } from './current-route.ts'
import { homeAddressOf } from './home-address.ts'
import { injectPageLocale } from './page-locale.ts'
import { PreviewNotice } from './preview-notice.ts'
import type { Region } from './regions.ts'
import { siteNameOf } from './site-name.ts'

/**
 * The frame of every page of the site: the skip link, the preview notice, the header with the primary menu, the main region, and the
 * footer with the footer menu. The edit frame passes a template for the region an editor edits as a menu.
 */
@Component({
  selector: 'app-site-layout',
  imports: [VitrantSnapshotView, NgTemplateOutlet, PreviewNotice, SiteLink],
  host: { '(keydown.escape)': 'escape($event)' },
  template: `
    <a class="site-skip" [href]="skipAddress()">{{ copy().skipLink }}</a>
    <app-preview-notice [place]="place()" [language]="locale()" />
    <header class="site-header">
      <div class="site-bar">
        <app-site-link class="site-brand" [href]="homeAddress()">
          @if (logo(); as source) {
            <img [src]="source" [alt]="brand()" />
          } @else {
            {{ brand() }}
          }
        </app-site-link>
        @if (hasHeaderMenu()) {
          <button
            #toggle
            class="site-menu-toggle"
            type="button"
            aria-controls="site-navigation"
            [attr.aria-expanded]="open()"
            (click)="open.set(!open())"
          >
            {{ copy().menuButton }}
          </button>
        }
      </div>
      @if (hasHeaderMenu()) {
        <nav
          id="site-navigation"
          class="site-nav"
          [class.site-nav--open]="open()"
          [attr.aria-label]="copy().mainNavigation"
          (click)="followed($event)"
        >
          @if (edited() === 'header' && editTemplate(); as template) {
            <ng-container *ngTemplateOutlet="template" />
          } @else if (menus()['primary']; as menu) {
            <ng-container *vitrantSnapshotView="menu; route: route()" />
          }
        </nav>
      }
    </header>
    <main id="main" class="site-main" tabindex="-1">
      @if (edited() === 'main' && editTemplate(); as template) {
        <ng-container *ngTemplateOutlet="template" />
      } @else {
        <ng-content />
      }
    </main>
    <footer class="site-footer">
      @if (hasFooterMenu()) {
        <nav class="site-footer-nav" [attr.aria-label]="copy().footerNavigation">
          @if (edited() === 'footer' && editTemplate(); as template) {
            <ng-container *ngTemplateOutlet="template" />
          } @else if (menus()['footer']; as menu) {
            <ng-container *vitrantSnapshotView="menu; route: route()" />
          }
        </nav>
      }
      @if (contact(); as link) {
        <app-site-link [href]="link.href" [external]="link.external" [rel]="link.rel">{{ contactLabel() }}</app-site-link>
      }
      @if (footerNote(); as note) {
        <p class="site-footer-line">{{ note }}</p>
      }
    </footer>
  `,
})
export class SiteLayout {
  readonly language: InputSignal<string> = input('')
  readonly current: InputSignal<string> = input('')
  readonly withMenus: InputSignal<boolean> = input(true)
  readonly place: InputSignal<NotFoundPlace | undefined> = input<NotFoundPlace | undefined>(undefined)
  readonly edited: InputSignal<Region | undefined> = input<Region | undefined>(undefined)
  readonly editTemplate: InputSignal<TemplateRef<unknown> | undefined> = input<TemplateRef<unknown> | undefined>(undefined)

  protected readonly open: WritableSignal<boolean> = signal(false)

  private readonly config = injectVitrantConfig()
  private readonly page = inject(VITRANT_PAGE_STATE)
  private readonly location = inject(Location)
  private readonly host = inject<ElementRef<HTMLElement>>(ElementRef)

  protected readonly locale: Signal<string> = injectPageLocale(this.language)
  protected readonly copy = computed(() => siteCopy(this.locale()))
  protected readonly menus = injectVitrantMenus(this.locale)
  private readonly settings = injectVitrantSettings(this.locale)
  protected readonly brand: Signal<string> = computed(() => siteNameOf(this.settings()) || this.copy().homeLink)
  protected readonly logo: Signal<string | undefined> = computed(() => vitrantSettingsAssetUrl(this.settings(), this.settings()['logo']))
  protected readonly footerNote: Signal<string> = computed(() => textOf(this.settings()['footerNote']))
  protected readonly contactLabel: Signal<string> = computed(() => textOf(this.settings()['contactLabel']))
  protected readonly contact = computed(() =>
    this.contactLabel() === '' ? undefined : vitrantSettingsLink(this.settings(), this.settings()['contact']),
  )
  protected readonly route: Signal<string> = injectCurrentRoute()
  protected readonly skipAddress: Signal<string> = computed(
    () => `${this.location.prepareExternalUrl(this.current() || this.route())}#main`,
  )
  protected readonly homeAddress: Signal<string> = computed(() =>
    homeAddressOf({
      config: this.config,
      language: this.locale(),
      sitePreview: this.page()?.sitePreview === true || this.place() === 'site-preview',
    }),
  )
  protected readonly hasHeaderMenu: Signal<boolean> = computed(
    () => this.edited() === 'header' || (this.withMenus() && hasItems(this.menus()['primary'])),
  )
  protected readonly hasFooterMenu: Signal<boolean> = computed(
    () => this.edited() === 'footer' || (this.withMenus() && hasItems(this.menus()['footer'])),
  )

  protected escape(event: Event): void {
    const target = event.target
    if (this.open() && target instanceof Element && target.closest('[appmenupanel]') === null) {
      this.open.set(false)
      this.host.nativeElement.querySelector<HTMLElement>('.site-menu-toggle')?.focus()
    }
  }

  protected followed(event: Event): void {
    if (event.target instanceof Element && event.target.closest('a') !== null) {
      this.open.set(false)
    }
  }
}

function textOf(value: unknown): string {
  return hasText(value) ? value : ''
}

function hasItems(menu: { readonly root: readonly unknown[] } | undefined): boolean {
  return menu !== undefined && menu.root.length > 0
}
```

File `src/app/components/site-name.ts`:

```ts
import { hasText } from '@vitrant/angular'

export function siteNameOf(settings: Readonly<Record<string, unknown>>): string {
  const name = settings['siteName']
  return hasText(name) ? name : ''
}
```

The words of the sample layout and error pages come from `siteCopy(locale)`, a plain module of your project. These word modules are the only place where your project lists languages. English (`en`) and German (`de`) are examples: write one object for each language of the site, as the site settings list them. A language without an object reads the words of the default language of the site.

File `src/app/copy/default-language.ts`:

```ts
import { languageOf } from '@vitrant/angular'

let defaultLanguage = ''

export function setDefaultLanguage(locale: string): void {
  defaultLanguage = languageOf(locale)
}

export function copyOf<Copy>(entries: Readonly<Record<string, Copy>>, locale: string, last: Copy): Copy {
  const entryOf = (language: string): Copy | undefined => (Object.hasOwn(entries, language) ? entries[language] : undefined)
  return entryOf(languageOf(locale)) ?? entryOf(defaultLanguage) ?? last
}
```

The root component gives the module the default language of the site. File `src/app/app.ts`:

```ts
import { Component } from '@angular/core'
import { RouterOutlet } from '@angular/router'
import { injectVitrantConfig } from '@vitrant/angular/router'
import { setDefaultLanguage } from './copy/default-language.ts'

@Component({
  imports: [RouterOutlet],
  selector: 'app-root',
  template: '<router-outlet />',
})
export class App {
  constructor() {
    setDefaultLanguage(injectVitrantConfig().defaultLocale)
  }
}
```

In the mode `by-address`, one process renders many sites at the same time, so a value in a module is not safe there. Give `copyOf()` the default language as a parameter, and pass `injectVitrantConfig().defaultLocale` from each component.

File `src/app/copy/site-copy.ts`. The gap holds the same words in the second language:

```ts
import { copyOf } from './default-language.ts'

export interface SiteCopy {
  readonly skipLink: string
  readonly menuButton: string
  readonly mainNavigation: string
  readonly footerNavigation: string
  readonly homeLink: string
  readonly searchLink: string
  readonly notFoundTitle: string
  readonly notFoundText: (address: string) => string
  readonly notFoundHint: string
  readonly unavailableTitle: string
  readonly unavailableText: string
  readonly tryAgain: string
  readonly launchClosedTitle: string
  readonly launchClosedText: string
  readonly previewEndedTitle: string
  readonly previewEndedText: string
  readonly leavePreview: string
  readonly openLiveSite: string
  readonly noticeLabel: string
  readonly noticeDraft: string
  readonly noticeLaunch: (launch: string) => string
  readonly noticeChanges: string
  readonly noticeUnchanged: string
  readonly noticeFreed: string
  readonly noticeNoPage: string
  readonly noticeViewedAs: (visitor: string) => string
  readonly unnamedLaunch: string
  readonly draftProblems: string
}

const ENGLISH: SiteCopy = {
  skipLink: 'Skip to the content',
  menuButton: 'Menu',
  mainNavigation: 'Main',
  footerNavigation: 'Footer',
  homeLink: 'Go to the home page',
  searchLink: 'Search the site',
  notFoundTitle: 'Page not found',
  notFoundText: (address) => `Nothing is published at ${address}.`,
  notFoundHint: 'The address may have changed.',
  unavailableTitle: 'This page is not available now',
  unavailableText: 'The site could not read its content. Try again in a minute.',
  tryAgain: 'Try again',
  launchClosedTitle: 'This preview is over',
  launchClosedText: 'The launch went live or was cancelled, so its preview closed. Open the live site to see the pages.',
  previewEndedTitle: 'This preview link does not work now',
  previewEndedText:
    'The link ended, was withdrawn, or the person who shared it is no longer active. Ask that person for a new link, or open the live site.',
  leavePreview: 'Leave the preview',
  openLiveSite: 'Open the live site',
  noticeLabel: 'Preview',
  noticeDraft: 'You see a draft. Visitors see the published page.',
  noticeLaunch: (launch) => `Preview of ${launch}.`,
  noticeChanges: 'This page changes with the launch.',
  noticeUnchanged: 'The launch does not change this page.',
  noticeFreed: 'The launch changes what this address shows.',
  noticeNoPage: 'No page is at this address.',
  noticeViewedAs: (visitor) => `Viewed as: ${visitor}`,
  unnamedLaunch: 'a launch',
  draftProblems: 'The draft has a problem.',
}

...
const COPY: Readonly<Record<string, SiteCopy>> = { en: ENGLISH, de: GERMAN }

/**
 * Returns the words the layout and the error pages of the site write, by the language of the locale. A language without words reads the default language.
 */
export function siteCopy(locale: string): SiteCopy {
  return copyOf(COPY, locale, ENGLISH)
}
```

`ENGLISH` as the last argument only keeps the types complete. Write words for the default language of the site, so visitors never get it.

### Links of your site

The adapter has no link component. Decide the kind of link in one component of your own.

| Case | Draw | Reason |
| --- | --- | --- |
| A live page links to a page of this site | `routerLink` | Client navigation. The router asks the server for redirects. |
| A page in a preview, in the site preview, on the edit page, or in a frame | Plain `<a href>` | A draft renders only for a document request with the preview cookie. |
| Another origin, `mailto:`, `tel:` | Plain `<a href>` | The router does not navigate there. |
| A path of the site that ends with `/` | Plain `<a href>` | The router drops the slash, so the server could not redirect it. |
| Any plain anchor to a path of this site | Add the base path with `Location.prepareExternalUrl()`, and the preview prefix with `injectVitrantAddress()` | The browser does not add either. |

```ts file=src/app/blocks/lib/site-link.ts
import { Location, NgTemplateOutlet } from '@angular/common'
import { Component, computed, type InputSignal, inject, input, type Signal, ViewEncapsulation } from '@angular/core'
import { Router, RouterLink } from '@angular/router'
import { VITRANT_BLOCK_CONTEXT, VITRANT_PAGE_STATE } from '@vitrant/angular'
import { injectVitrantAddress, injectVitrantConfig } from '@vitrant/angular/router'

export interface AddressParts {
  readonly path: string
  readonly query: Readonly<Record<string, string>>
  readonly fragment: string | undefined
}

export const LINK_VARIANTS = ['plain', 'button', 'tile'] as const
export type LinkVariant = (typeof LINK_VARIANTS)[number]

const PARSE_BASE = 'http://site.invalid'
const TOOL_PREFIX = '/_vitrant/'

/**
 * Splits an address of the site into the path, the query, and the fragment, which is what the router link takes.
 */
export function addressParts(address: string): AddressParts {
  const parsed = new URL(address, PARSE_BASE)
  return {
    path: parsed.pathname,
    query: Object.fromEntries(parsed.searchParams),
    fragment: parsed.hash.length > 1 ? parsed.hash.slice(1) : undefined,
  }
}

/**
 * Decides how a link opens. A live page of this site links with the router. A preview, the edit page, a page of the site preview,
 * an address of another origin, and an address that is no path of this site link with a plain anchor.
 */
export function opensWithRouter(input: { readonly href: string; readonly external: boolean; readonly live: boolean }): boolean {
  return input.live && !input.external && input.href.startsWith('/') && !input.href.startsWith('//') && !endsWithSlash(input.href)
}

/**
 * Cuts the base path off an address that carries it. An address that does not carry it stays as it is.
 */
export function withoutBase(href: string, base: string): string {
  const prefix = base.replace(/\/+$/, '')
  if (
    prefix === '' ||
    !(href === prefix || href.startsWith(`${prefix}/`) || href.startsWith(`${prefix}?`) || href.startsWith(`${prefix}#`))
  ) {
    return href
  }
  const rest = href.slice(prefix.length)
  return rest.startsWith('/') ? rest : `/${rest}`
}

/**
 * Returns true for an address of a page below the root that ends with a slash. The router writes such an address without the slash, so
 * the link stays a plain anchor and the server decides what the slash means.
 */
function endsWithSlash(href: string): boolean {
  const path = href.split(/[?#]/)[0] ?? ''
  return path.length > 1 && path.endsWith('/')
}

/**
 * Returns the function that writes an address of the site as the page links it: below the prefix on a page of the site preview.
 */
export function injectSiteAddress(): (address: string) => string {
  return injectVitrantAddress()
}

@Component({
  selector: 'app-site-link',
  imports: [RouterLink, NgTemplateOutlet],
  encapsulation: ViewEncapsulation.None,
  template: `
    <ng-template #label><ng-content /></ng-template>
    @if (viaRouter()) {
      <a
        [class]="classes()"
        [routerLink]="parts().path"
        [queryParams]="parts().query"
        [fragment]="parts().fragment"
        [attr.aria-current]="current() ? 'page' : null"
      >
        <ng-container [ngTemplateOutlet]="label" />
      </a>
    } @else {
      <a [class]="classes()" [href]="written()" [attr.rel]="relText()" [attr.aria-current]="current() ? 'page' : null">
        <ng-container [ngTemplateOutlet]="label" />
      </a>
    }
  `,
  ...
})
export class SiteLink {
  readonly href: InputSignal<string> = input.required<string>()
  readonly external: InputSignal<boolean> = input<boolean>(false)
  readonly rel: InputSignal<readonly string[] | undefined> = input<readonly string[] | undefined>(undefined)
  readonly current: InputSignal<boolean> = input<boolean>(false)
  readonly variant: InputSignal<LinkVariant> = input<LinkVariant>('plain')
  readonly includesBase: InputSignal<boolean> = input<boolean>(false)

  private readonly address = injectSiteAddress()
  private readonly page = inject(VITRANT_PAGE_STATE)
  private readonly context = inject(VITRANT_BLOCK_CONTEXT, { optional: true })
  private readonly router = inject(Router)
  private readonly urls = inject(Location)

  protected readonly classes: Signal<string> = computed(() => `site-link site-link--${this.variant()}`)
  protected readonly site: Signal<string> = computed(() =>
    this.includesBase() ? withoutBase(this.href(), this.urls.prepareExternalUrl('')) : this.href(),
  )
  protected readonly parts: Signal<AddressParts> = computed(() => addressParts(this.site()))
  protected readonly written: Signal<string> = computed(() => {
    const href = this.site()
    return this.external() || !href.startsWith('/') || href.startsWith('//') ? href : this.urls.prepareExternalUrl(this.address(href))
  })
  protected readonly relText: Signal<string | null> = computed(() => {
    const rel = this.rel()
    return rel === undefined || rel.length === 0 ? null : rel.join(' ')
  })
  protected readonly viaRouter: Signal<boolean> = computed(() =>
    opensWithRouter({
      href: this.site(),
      external: this.external(),
      live:
        (this.context?.renderMode ?? this.page()?.renderMode) === 'production' &&
        this.page()?.sitePreview !== true &&
        this.page()?.framed !== true &&
        !this.router.url.startsWith(TOOL_PREFIX),
    }),
  )
}

/**
 * Reads the country of the site in an injection context. An application without `provideVitrant()`, as in a block test, has none.
 */
export function injectSiteCountry(): string | undefined {
  try {
    return injectVitrantConfig().siteCountry
  } catch {
    return undefined
  }
}
```

Pass `[includesBase]="true"` for an address that already carries the base path: `hrefOf()` of the search, and the addresses of language and country versions.

When you use `routerLink`, the browser asks `GET /_vitrant/resolve` for the decision of the target. A redirect is followed, a missing page shows the 404 entry, and a published file or another origin loads as a document.

### The not-found page

The `notFound` component draws two cases: a missing page of a site without a 404 entry, and a content source that does not answer (status 503). A site with a 404 entry draws it with your page component, with `status: 'not-found'`.

| Input | Type | Meaning |
| --- | --- | --- |
| `place` | `'answer'`, `'site-preview'`, `'entry-preview'`, or `'twin'` | Where the page is missing |
| `language` | string | The language of the address |
| `address` | string | The address that was asked for |

The adapter sets these inputs for a missing page only. For an unavailable content source and for an ended preview it sets none, so give each input a default. To tell a missing page from an unavailable source, read the route data `vitrant`, a `VitrantRouteResult`, and check `kind === 'unavailable'`.

Always give a way on from a missing page: a link to the home page, and to the search results page when the site has search, see [core/editing.md](./core/editing.md#look-and-layout). A published 404 entry holds the words of the editor, so keep both ways in your header too.

File `src/app/vitrant/not-found.ts`:

```ts
import { Location } from '@angular/common'
import { Component, computed, effect, type InputSignal, inject, input, type Signal } from '@angular/core'
import { toSignal } from '@angular/core/rxjs-interop'
import { ActivatedRoute } from '@angular/router'
import { VitrantHeadService } from '@vitrant/angular'
import { type VitrantRouteResult, injectVitrantConfig, injectVitrantSettings, type NotFoundPlace } from '@vitrant/angular/router'
import { sitePathUrl } from '@vitrant/angular'
import { sitePreviewAddress } from '@vitrant/angular'
import { map } from 'rxjs'
import { SiteLink } from '../blocks/lib/site-link.ts'
import { injectCurrentRoute } from '../components/current-route.ts'
import { errorHeadOf } from '../components/error-head.ts'
import { homeAddressOf } from '../components/home-address.ts'
import { injectPageLocale } from '../components/page-locale.ts'
import { SiteLayout } from '../components/site-layout.ts'
import { siteNameOf } from '../components/site-name.ts'
import { siteCopy } from '../copy/site-copy.ts'

/**
 * The page of a site without a 404 entry, and the page of a content source that does not answer. The route tells which of the two it is.
 */
@Component({
  selector: 'app-not-found',
  imports: [SiteLayout, SiteLink],
  template: `
    <app-site-layout [language]="locale()" [place]="place()" [current]="asked()">
      <section class="site-message">
        @if (unavailable()) {
          <h1>{{ copy().unavailableTitle }}</h1>
          <p>{{ copy().unavailableText }}</p>
          <a class="site-action" [href]="here()">{{ copy().tryAgain }}</a>
        } @else {
          <h1>{{ copy().notFoundTitle }}</h1>
          <p class="address">{{ copy().notFoundText(address()) }}</p>
          <p>{{ copy().notFoundHint }}</p>
          <app-site-link variant="button" [href]="home()">{{ copy().homeLink }}</app-site-link>
          @if (search(); as results) {
            <app-site-link [href]="results">{{ copy().searchLink }}</app-site-link>
          }
        }
      </section>
    </app-site-layout>
  `,
})
export class NotFound {
  readonly place: InputSignal<NotFoundPlace> = input<NotFoundPlace>('answer')
  readonly language: InputSignal<string> = input('')
  readonly address: InputSignal<string> = input('')

  private readonly config = injectVitrantConfig()
  private readonly location = inject(Location)
  private readonly route = injectCurrentRoute()
  protected readonly locale: Signal<string> = injectPageLocale(this.language)
  protected readonly copy = computed(() => siteCopy(this.locale()))
  private readonly settings = injectVitrantSettings(this.locale)
  protected readonly unavailable: Signal<boolean> = toSignal(
    inject(ActivatedRoute).data.pipe(map((data) => (data['vitrant'] as VitrantRouteResult | undefined)?.kind === 'unavailable')),
    { initialValue: false },
  )
  protected readonly asked: Signal<string> = computed(() =>
    this.place() === 'site-preview' && this.address() !== '' ? sitePreviewAddress(this.address()) : this.address(),
  )
  protected readonly here: Signal<string> = computed(() => this.location.prepareExternalUrl(this.route()))
  protected readonly home: Signal<string> = computed(() =>
    homeAddressOf({ config: this.config, language: this.locale(), sitePreview: this.place() === 'site-preview' }),
  )
  protected readonly search: Signal<string | undefined> = computed(() => {
    const { mode, resultsPath } = this.config.search
    if (mode === 'off' || resultsPath === undefined) {
      return undefined
    }
    const address = sitePathUrl(this.config, this.locale(), resultsPath)
    return this.place() === 'site-preview' ? sitePreviewAddress(address) : address
  })

  constructor() {
    const head = inject(VitrantHeadService)
    effect(() => {
      const copy = this.copy()
      head.apply(
        errorHeadOf({
          title: this.unavailable() ? copy.unavailableTitle : copy.notFoundTitle,
          siteName: siteNameOf(this.settings()),
          locale: this.locale(),
        }),
      )
    })
  }
}
```

File `src/app/components/error-head.ts`:

```ts
import type { VitrantHead } from '@vitrant/angular'

/**
 * Builds the head of an error page: a title with the name of the site, the language of the page, and a robots entry that keeps the
 * page out of a search index. An empty name leaves the title alone.
 */
export function errorHeadOf(input: { readonly title: string; readonly siteName: string; readonly locale: string }): VitrantHead {
  return {
    title: input.siteName === '' ? input.title : `${input.title} | ${input.siteName}`,
    htmlAttrs: { lang: input.locale },
    meta: [{ name: 'robots', content: 'noindex' }],
    link: [],
    script: [],
  }
}
```

To verify: open an address that does not exist. The status is 404. Then stop the Vitrant API, wait for `VITRANT_TABLE_TTL_MS`, and open a server-rendered page. The status is 503 and your unavailable text shows.

### The edit frame

The admin edits a page in a frame on `/_vitrant/edit`. The page renders in the browser only. Your edit frame draws the edited entry inside your layout, so that the editor sees the real design.

```ts file=src/app/vitrant/edit-frame.ts
import { Component, computed, effect, type Signal, signal, type WritableSignal } from '@angular/core'
import { VitrantEditView } from '@vitrant/angular'
import { injectVitrantEditing } from '@vitrant/angular/router'
import { regionOf } from '../components/regions.ts'
import { SiteLayout } from '../components/site-layout.ts'

/**
 * The frame of the edit page: the layout of the site around the entry the editor opened. A header menu or a footer menu fills its own
 * region, so an editor edits a menu as the header or the footer. Every other entry fills the main region.
 */
@Component({
  selector: 'app-edit-frame',
  imports: [VitrantEditView, SiteLayout],
  template: `
    @if (edit.status(); as status) {
      <p class="site-edit-status" role="status">{{ status }}</p>
    }
    <ng-template #entry>
      @if (edit.session(); as session) {
        @if (edit.site(); as site) {
          <ng-container *vitrantEditView="session; site: site" />
        }
      }
    </ng-template>
    <app-site-layout [language]="locale()" [edited]="region()" [editTemplate]="entry" />
  `,
})
export class EditFrame {
  protected readonly edit = injectVitrantEditing()
  private readonly properties: WritableSignal<Readonly<Record<string, unknown>>> = signal({})
  protected readonly locale: Signal<string> = computed(() => this.edit.site()?.locale ?? '')
  protected readonly region = computed(() => regionOf(this.properties()))

  constructor() {
    effect((onCleanup) => {
      const session = this.edit.session()
      if (session === undefined) {
        return
      }
      this.properties.set(session.store.state.properties)
      onCleanup(session.store.subscribe((state) => this.properties.set(state.properties)))
    })
  }
}
```

- `injectVitrantEditing()` returns `session`, `site`, and `status` as signals. The session exists only inside a frame, after the first render.
- Draw `status()` while it is not empty. Outside a frame it says `This page is the editing surface. Open it from the admin.`
- `*vitrantEditView="session; site: site"` draws the tree of the session and follows every change of the editor.
- A header menu or a footer menu is edited as an entry of its own. Draw it in its region, so the editor sees it as the header.

```ts file=src/app/components/regions.ts
export const REGIONS = ['header', 'main', 'footer'] as const
export type Region = (typeof REGIONS)[number]

const MENU_KEYS: Readonly<Record<string, Region>> = { primary: 'header', footer: 'footer' }

/**
 * Decides where the edit frame draws an entry: a menu the site reads as its header menu or its footer menu fills that region, and
 * every other entry fills the main region.
 */
export function regionOf(properties: Readonly<Record<string, unknown>>): Region {
  const key = properties['key']
  return typeof key === 'string' && Object.hasOwn(MENU_KEYS, key) ? (MENU_KEYS[key] ?? 'main') : 'main'
}
```

The edit page adds the styles of the editor placeholders itself. You do not import any CSS.

Rules for the edit frame:

- Never send an `X-Frame-Options` header from your server or proxy, and never a `frame-ancestors` policy without the admin origin. The admin frames the edit page and your pages.
- Never redirect from the edit page, and never put a login wall, a consent wall, or an age gate on it.
- Never draw content of the live site twice around the edited entry. The editor measures your elements.
- Never put a fixed overlay over the edited area. It blocks clicks of the editor.
- Always draw the layout of your site around the entry. The canvas then shows the real width.
- Always give the main region a minimum height of at least 240 px on the edit page. For an entry without blocks, the admin draws a box 180 px high, 24 px below your `header` element, and it covers your footer if the region is lower.

How the admin and the page talk is in [How edit mode works](./core/editing.md#how-edit-mode-works).

### The harness page

`/_vitrant/harness?block=<type>` draws one block alone with sample content from its schema. Add `&capture` to draw the block without edit marks, for screenshots. The harness needs the option `manifest` of `vitrantRoutes()`. A production build serves the route too. Without the option `manifest` the page shows the message that it needs the manifest.

The harness gives a `richtext` field its example as a plain string, not as a document. `*vitrantRichText` and `hasRichText()` take both. A block that tests the value with `isRichTextDocument()` draws nothing here.

To verify the edit page: open a page in the admin editor. Your layout shows, you can click a block, and you can type into an inline field.

## Write a block

Read this when you add or change a block.

A block is two files side by side in the block folder: `<name>.schema.ts` (or `.schema.json`) and `<name>.ts`. The schema names the block type. The component file exports a class with `@Component`. The build takes the first exported class after `@Component` and writes the registry from all pairs. You never register a block by hand.

| Rule | Reason |
| --- | --- |
| Always export the schema as the default export, typed `BlockSchema`. | The build loads it with Node. |
| Never import Angular or a component from a schema file. | Node cannot load a decorator. |
| Always import a Vitrant value in a schema file from `@vitrant/angular/server`, and a type with `import type`. | Node cannot load the main entry, which holds components. |
| Always give a block exactly one component file with the same base name. | Zero or two stop the build. |
| Always keep the block type stable after content uses it. | Stored content names the type. See [Schema changes](./core/content-model.md#schema-changes). |
| Never name a helper file `*.schema.ts`. | The build reads it as a schema. |

Put helpers of blocks in a subfolder such as `blocks/lib/`.

### The first block

The schema:

```ts file=src/app/blocks/heading.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'heading',
  label: 'Heading',
  schemaVersion: 1,
  category: 'text',
  description: 'A heading that splits the text of a page. It gets an anchor that other pages can link to.',
  useWhen: 'Use it to start a new part of a page. For the first line of a page use the hero.',
  synonyms: ['title', 'subheading', 'section title'],
  fields: {
    text: {
      type: 'text',
      label: 'Heading text',
      description: 'The words of the heading.',
      example: 'How we glaze a mug',
      inline: true,
      required: true,
      max: 120,
      semantics: { role: 'heading', level: 2, levelField: 'level' },
    },
    level: {
      type: 'enum',
      label: 'Size',
      description: 'A larger size for a main part, a smaller size for a part inside it.',
      options: ['2', '3', '4'],
      labels: { '2': 'Large', '3': 'Medium', '4': 'Small' },
      default: '2',
    },
  },
  translations: { de: { label: 'Überschrift', fields: { text: { label: 'Text der Überschrift' }, level: { label: 'Größe' } } } },
}

export default schema
```

The component:

File `src/app/blocks/heading.ts`:

```ts
import { Component, computed, type InputSignal, input, type Signal } from '@angular/core'
import { type BlockContext, type BlockInputs, VitrantField, type ProjectedNode } from '@vitrant/angular'
import { isEditing, optionProp, textProp } from './lib/props.ts'

const LEVELS = ['2', '3', '4'] as const

@Component({
  selector: 'app-heading',
  imports: [VitrantField],
  template: `
    @if (text() || editing()) {
      @switch (level()) {
        @case ('3') {
          <h3 [id]="anchor()" [vitrantField]="'text'">{{ text() }}</h3>
        }
        @case ('4') {
          <h4 [id]="anchor()" [vitrantField]="'text'">{{ text() }}</h4>
        }
        @default {
          <h2 [id]="anchor()" [vitrantField]="'text'">{{ text() }}</h2>
        }
      }
    }
  `,
  styles: `
    :host {
      display: block;
    }
    h2,
    h3,
    h4 {
      /* your styles here */
    }
  `,
})
export class Heading implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly text: Signal<string> = computed(() => textProp(this.node(), 'text'))
  protected readonly level: Signal<(typeof LEVELS)[number]> = computed(() => optionProp(this.node(), 'level', LEVELS, '2'))
  protected readonly anchor: Signal<string | null> = computed(
    () => this.context().headings.find((heading) => heading.occurrenceId === this.context().occurrenceId)?.anchor ?? null,
  )
}
```

Block props are `unknown`. Read each one with a check. These helpers of your project do that.

```ts file=src/app/blocks/lib/props.ts
import type { BlockContext, ProjectedNode } from '@vitrant/angular'

/**
 * Reads a prop as text. A value that is no text reads as an empty text.
 */
export function textProp(node: ProjectedNode, key: string): string {
  const value = node.props[key]
  return typeof value === 'string' ? value : ''
}

/**
 * Reads a prop that names one of the options. Any other value reads as the fallback.
 */
export function optionProp<Option extends string>(node: ProjectedNode, key: string, options: readonly Option[], fallback: Option): Option {
  const value = node.props[key]
  return options.find((option) => option === value) ?? fallback
}

/**
 * Reads a prop as a flag. Only the value true is set.
 */
export function flagProp(node: ProjectedNode, key: string): boolean {
  return node.props[key] === true
}

/**
 * Returns true when the block is drawn for the editor. An inline field draws its element then, also when the field is empty.
 */
export function isEditing(context: BlockContext): boolean {
  return context.renderMode === 'edit'
}

/**
 * Returns true when the block is drawn for the editor or for a preview, where a draft shows.
 */
export function showsDraft(context: BlockContext): boolean {
  return context.renderMode !== 'production'
}

/**
 * Returns true when a rich text value shows something to a visitor: a text with content, or a document with a run of text that has some.
 * An editor clears a field by writing an empty text or an empty document, and a block must treat both like a missing value.
 */
export function hasRichText(value: unknown): boolean {
  if (typeof value === 'string') {
    return value.trim().length > 0
  }
  if (typeof value !== 'object' || value === null) {
    return false
  }
  const { text, content } = value as { readonly text?: unknown; readonly content?: unknown }
  return (typeof text === 'string' && text.trim().length > 0) || (Array.isArray(content) && content.some(hasRichText))
}

/**
 * Reads the title of the page from the properties of its entry: the published value on a page, and the draft value in the editor.
 */
export function pageTitle(context: BlockContext): string {
  const title = context.entry.properties['title']
  return typeof title === 'string' ? title : ''
}
```

The sample blocks write their own words with `blockCopy(locale)`. It works like `siteCopy()`: one object for each language of the site, and the default language of the site for a language without one.

File `src/app/blocks/lib/copy.ts`. The gap holds the same words in the second language:

```ts
import type { SubmissionIssue } from '@vitrant/angular'
import { copyOf } from '../../copy/default-language.ts'

export type IssueWords = Readonly<Record<SubmissionIssue['code'], (issue: SubmissionIssue) => string>>

export interface BlockCopy {
  readonly issue: IssueWords
  readonly contents: string
  readonly contentsEmpty: string
  readonly more: string
  readonly showEmbed: (label: string) => string
  readonly embedConsent: (provider: string) => string
  readonly embedUnknown: string
  readonly send: string
  readonly sending: string
  readonly sent: string
  readonly formFailed: string
  readonly search: string
  readonly searching: string
  readonly searchFailed: string
  readonly searchUnavailable: string
  readonly noResults: (text: string) => string
  readonly draft: string
  readonly currentLanguage: string
  readonly currentCountry: string
  readonly unavailableHere: string
  readonly legacy: string
}

const ENGLISH: BlockCopy = {
  issue: {
    required: () => 'Fill in this field.',
    'too-long': (issue) => `Use ${issue.max} characters or fewer.`,
    'invalid-email': () => 'Enter an email address.',
    'invalid-phone': () => 'Enter a phone number.',
    'invalid-option': () => 'Choose one of the options.',
  },
  contents: 'On this page',
  contentsEmpty: 'Add headings to the page and the list of contents appears here.',
  more: 'Read more',
  showEmbed: (label) => `Show ${label}`,
  embedConsent: (provider) => `This content comes from ${provider}. It loads after you agree.`,
  embedUnknown: 'This address cannot be shown here.',
  send: 'Send',
  sending: 'Sending',
  sent: 'Thank you. We got your message.',
  formFailed: 'The message could not be sent. Try again.',
  search: 'Search',
  searching: 'Searching',
  searchFailed: 'The search failed. Try again.',
  searchUnavailable: 'The search is not available now.',
  noResults: (text) => `Nothing found for "${text}".`,
  draft: 'Draft',
  currentLanguage: 'Current language',
  currentCountry: 'Country',
  unavailableHere: 'Not available here',
  legacy: 'Old content that needs a new block',
}

...
const COPY: Readonly<Record<string, BlockCopy>> = { en: ENGLISH, de: GERMAN }

/**
 * Returns the words the blocks write themselves for a locale, by its language. A language without words reads the default language.
 */
export function blockCopy(locale: string): BlockCopy {
  return copyOf(COPY, locale, ENGLISH)
}
```

The `translations` key of a block or template schema is another thing. It translates the labels that editors read, and the language of the editor's browser picks it. German (`de`) in the samples of this file is an example.

Every sample block in this file uses these two modules. Property by property, the full schema shape is in [Block schemas](./core/content-model.md#block-schemas).

### The inputs of a block

A block declares the inputs `node` and `context`. `BlockInputs` is the type of that pair. The adapter binds only the inputs that a component declares, so a block can declare one or none.

```ts
readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
readonly context: InputSignal<BlockContext> = input.required<BlockContext>()
```

`ProjectedNode`:

| Field | Meaning |
| --- | --- |
| `type`, `schemaVersion` | The block type and its version |
| `props` | The values of the fields, by field name. A field without a value is absent. |
| `slots` | The child nodes by slot name |
| `occurrenceId` | Unique id of this placement on the page. Use it for element ids. |
| `sourceNodeId`, `sourceEntryId` | The stored node and entry that it comes from |
| `editable` | False for content that belongs to another entry |
| `hiddenBy`, `conditionalOn` | Rules that hide the node. Outside edit mode a hidden node is not drawn. |
| `reference`, `unresolved` | Set on a reference node |
| `provisional` | True while a block is dragged in the editor |

`BlockContext`:

| Field | Type | Meaning |
| --- | --- | --- |
| `siteId` | string | The site |
| `locale` | string | The language of the page. Choose your own words with it. |
| `route` | string | The address of the page |
| `renderMode` | `'production'`, `'preview'`, `'edit'` | Where the block draws |
| `nodeId`, `occurrenceId` | string | Ids of this block |
| `headings` | list of `{ occurrenceId, anchor, level, text }` | The headings of the page, for anchors and a table of contents |
| `entry.properties` | record | The fields of the entry, such as its title. Published values on a page, draft values in the editor. |
| `experiments` | record | The part of each experiment on this page |
| `assetUrl(ref, options?)` | function | The address of an asset. `options`: `{ width?, format? }` |
| `resolveLink(ref)` | function | `{ href, external, rel? }`, or `undefined` for a link whose target does not exist |

The context is a stable object for the life of the block. Its values change in place. Read them inside `computed()` or the template.

A child component of a block that does not take inputs can inject the same values: `injectBlockContext()`, `injectBlockNode()` (a signal), and `injectRenderEnvironment()`. Each throws outside a block.

```ts file=src/app/blocks/lib/field-error.ts
import { Component, computed, inject, type Signal } from '@angular/core'
import { injectBlockContext, injectBlockNode } from '@vitrant/angular'
import { fieldIssueText } from './form-issues.ts'
import { FormIssuesState } from './form-issues-state.ts'
import { textProp } from './props.ts'

@Component({
  selector: 'app-field-error',
  template: `
    @if (text(); as message) {
      <p class="error" role="alert" [id]="id">{{ message }}</p>
    }
  `,
  ...
})
export class FieldError {
  private readonly state = inject(FormIssuesState, { optional: true })
  private readonly node = injectBlockNode()
  protected readonly id: string = fieldErrorId(injectBlockContext().occurrenceId)
  protected readonly text: Signal<string | undefined> = computed(() =>
    fieldIssueText(this.state?.byField() ?? {}, textProp(this.node(), 'name')),
  )
}

/**
 * Returns the id of the message under a field. The input names it in `aria-describedby`.
 */
export function fieldErrorId(occurrenceId: string): string {
  return `field-${occurrenceId}-error`
}
```

### The host element

The host element of your component is the element of the block. The adapter adds no wrapper. Choose the element with the selector:

| Selector | Markup | Use it when |
| --- | --- | --- |
| `app-heading` | `<app-heading>` | The block needs no special element. Set `:host { display: block }`. |
| `section[appHero]` | `<section apphero="">` | The block must be a semantic element, or it sits in a list or a table. |

In edit mode the adapter writes `data-vitrant-occurrence`, `data-vitrant-node`, and when it applies `data-vitrant-editable`, `data-vitrant-hidden`, and `data-vitrant-provisional` on the host element. Never write these attributes yourself, and never style with them.

A block may import `@angular/core`, `@angular/common`, and `@vitrant/angular`. A block must not use the Angular router, `@angular/ssr`, or `HttpClient`, and must not read a browser global in a constructor or a field. Use `afterNextRender()` or `afterRenderEffect()` for browser work.

### Inline fields

A field with `inline: true` in the schema (`text` or `richtext`) is typed in the page. Mark the element whose whole text is the field with `[vitrantField]="'fieldName'"`, and import `VitrantField`.

| Rule | Reason |
| --- | --- |
| Always write the property binding `[vitrantField]="'text'"`. | The static `vitrantField="text"` leaves the attribute `vitrantfield` in production markup. |
| Always draw the element in edit mode, also when the field is empty. | An empty field needs a place to click: `@if (text() \|\| editing())`. |
| Never put other content inside the marked element. | The editor replaces the whole text of the element. |
| Never trim, upper-case, or join the value in the template of a marked element. | The editor shows and saves what the element holds. Use CSS for the look. |
| Never put a marked element inside a `<button>` or a `<summary>` in edit mode. | A typed space presses it and ends the typing, see [The element of an inline field](./core/editing.md#the-element-of-an-inline-field). |
| Always add the CSS of [Empty fields](./core/editing.md#empty-fields) to `src/styles.css`. | The editor sets `display: inline-block` on an empty field, also on a heading or a table cell. |

The editor shows the field label as the placeholder of an empty field. See [Inline fields](./core/content-model.md#inline-fields) and [Inline editing](./core/editing.md#inline-editing).

### A component for each field type

This table maps each primitive field type to the value in `node.props` and to the Angular code that draws it. The field options are in [Field types](./core/content-model.md#field-types).

| Field type | Value in `props` | Draw it with |
| --- | --- | --- |
| `text` | string | `{{ value }}`, plus `[vitrantField]` when inline. For `multiline`, set `white-space: pre-line`. |
| `richtext` | rich text document, or an empty string. In the block harness, the example as a plain string | `*vitrantRichText`, see [Rich text](#rich-text) |
| `number` | number | Check `typeof value === 'number'`, then format with `Intl.NumberFormat` and `context.locale` |
| `boolean` | boolean | `flagProp()`: only `true` is on |
| `enum` | one of `options` | `optionProp()` with a fallback, then `@switch` |
| `asset` | asset reference | `injectVitrantImage()` or `img[vitrantImage]`, plus `[vitrantField]` on the `img`, see [Images](#images). For a file link: `context.assetUrl(ref)`. |
| `link` | link reference | `context.resolveLink(ref)`, then your link component. Draw no link for `undefined`. |
| `date` | ISO 8601 string | Format with `Intl.DateTimeFormat` and `context.locale`. For the `timeZone`, see below |
| `reference` | listing item or `null` on a published page, `{ entryId }` in some edit states | `isListingItem(value)`, see [References](#references) |
| `query` | `{ query, items }` after publish | See [Collections and listings](#collections-and-listings) |
| `table` | table value | `*vitrantTable`, see [Tables](#tables) |
| `repeater` | list of objects, one per item | `@for` over the list. Read each key of an item with a check. |
| `form-destination` | The destination that the editor chose | Draw nothing. The API reads it when a form is sent. |
| Design field types (`color`, `scheme`, `background`, and others) | see core | [Field types](./core/content-model.md#field-types) |

The languages and countries of the site decide every format. Never write a fixed locale, currency, or time zone into your code. [Dates, numbers, and zones](./core/delivery.md#dates-numbers-and-zones) has the rules.

- Give `Intl` the whole `context.locale`. A tag such as `de-ch` then formats for that country.
- Format a date on the server and in the browser with the same time zone, or hydration finds two texts.
- A day without a time takes `timeZone: 'UTC'`. A time takes `timeZone: localeTimeZone(site, locale)`.
- Money takes `currencyOfLocale(injectVitrantConfig(), locale)` of `@vitrant/angular`. It returns nothing on a Global page. Then take the currency from a field of the block, or write the number alone.
- `injectVitrantConfig()` has the countries with their zones, but not the time zone of the site. A time on a Global page reads `UTC`, unless your server gives the page the `timeZone` of `describeSite()`.

File `src/app/blocks/lib/published-date.ts`:

```ts
import { formatTagOf } from '@vitrant/angular'

export interface PublishedDate {
  readonly iso: string
  readonly text: string
}

/**
 * Reads a date property of an entry. The text writes the day for the language and country of the page, in UTC, so the server and
 * the browser write the same text. A value that is no date reads as nothing.
 */
export function publishedDateOf(value: unknown, locale: string): PublishedDate | undefined {
  if (typeof value !== 'string' || value.length === 0) {
    return undefined
  }
  const moment = new Date(value)
  if (Number.isNaN(moment.getTime())) {
    return undefined
  }
  return {
    iso: moment.toISOString().slice(0, 10),
    text: new Intl.DateTimeFormat(locale, { dateStyle: 'long', timeZone: 'UTC' }).format(moment),
  }
}

/**
 * Names the language and country a date of the page is written in: the language of the page and the country of the site.
 */
export function dateTagOf(country: string | undefined, locale: string): string {
  return formatTagOf({ country }, locale)
}
```

Read a link like this:

```ts file=src/app/blocks/menu-item.ts
import { Component, computed, type InputSignal, inject, input, type Signal } from '@angular/core'
import type { ResolvedLink } from '@vitrant/angular'
import { type BlockContext, type BlockInputs, type ProjectedNode, VitrantField } from '@vitrant/angular'
import { AppSlot } from './lib/app-slot.ts'
import { isCurrentLink } from './lib/current-link.ts'
import { MENU_LEVEL } from './lib/menu-bar.ts'
import { isEditing, textProp } from './lib/props.ts'
import { SiteLink } from './lib/site-link.ts'

@Component({
  selector: 'div[appMenuItem]',
  imports: [AppSlot, VitrantField, SiteLink],
  providers: [{ provide: MENU_LEVEL, useFactory: () => inject(MENU_LEVEL, { skipSelf: true }) + 1 }],
  host: { '[attr.role]': "inList ? 'listitem' : null" },
  template: `
    @if (link(); as target) {
      <app-site-link [href]="target.href" [external]="target.external" [rel]="target.rel" [current]="current()">
        <span [vitrantField]="'label'">{{ label() }}</span>
      </app-site-link>
    } @else if (label() || editing()) {
      <span class="title" [vitrantField]="'label'">{{ label() }}</span>
    }
    @if (hasChildren() || editing()) {
      <div role="list" class="children">
        <ng-container *appSlot="'items'" />
      </div>
    }
  `,
  ...
})
export class MenuItem implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  protected readonly inList: boolean = inject(MENU_LEVEL, { skipSelf: true }) > 0
  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly label: Signal<string> = computed(() => textProp(this.node(), 'label'))
  protected readonly hasChildren: Signal<boolean> = computed(() => (this.node().slots?.['items']?.length ?? 0) > 0)
  protected readonly link: Signal<ResolvedLink | undefined> = computed(() => {
    const ref = this.node().props['link']
    return typeof ref === 'object' && ref !== null
      ? this.context().resolveLink(ref as Parameters<BlockContext['resolveLink']>[0])
      : undefined
  })
  protected readonly current: Signal<boolean> = computed(() => {
    const target = this.link()
    return target !== undefined && isCurrentLink(this.context().route, target.href, target.external)
  })
}
```

The sample menu item uses `isCurrentLink()` and a `MENU_LEVEL` token of your project for the current page and the nesting.

```ts file=src/app/blocks/lib/current-link.ts
const ADDRESS_END = /[?#].*$/
const TRAILING_SLASHES = /\/+$/

/**
 * Cuts the query and the fragment off an address and the slashes off its end. The root stays "/".
 */
function pathOf(address: string): string {
  const path = address.replace(ADDRESS_END, '').replace(TRAILING_SLASHES, '')
  return path.length === 0 ? '/' : path
}

/**
 * Returns true when a link opens the page the visitor is on. The query and the fragment do not count, and a link to another
 * origin never does.
 */
export function isCurrentLink(route: string, href: string, external = false): boolean {
  return !external && route.length > 0 && href.startsWith('/') && pathOf(route) === pathOf(href)
}
```

```ts file=src/app/blocks/lib/menu-bar.ts
import { Injectable, InjectionToken, type Signal, signal, type WritableSignal } from '@angular/core'

export const MENU_LEVEL: InjectionToken<number> = new InjectionToken<number>('menu-level', { providedIn: 'root', factory: () => 0 })

@Injectable({ providedIn: 'root' })
export class MenuBar {
  private readonly current: WritableSignal<string | null> = signal<string | null>(null)
  readonly open: Signal<string | null> = this.current.asReadonly()

  /**
   * Opens a panel and closes the one that was open. A panel that is open closes.
   */
  toggle(id: string): void {
    this.current.update((open) => (open === id ? null : id))
  }

  /**
   * Closes a panel. A panel that is not open stays as it is.
   */
  close(id: string): void {
    this.current.update((open) => (open === id ? null : open))
  }
}
```

A value can be missing, wrong, or empty in a draft, also for a `required` field. Never assume a value. An editor clears a rich text with an empty string or an empty document: treat both as empty (`hasRichText()`).

A short block between other blocks, such as a table row or a menu link, gets the toolbar of the editor inside it, over its text. In edit mode, give it at least 48 px of space above the text with a class of your own. See [core/editing.md](./core/editing.md#the-toolbar-of-a-short-block).

### Slots and children

A slot holds child blocks. Declare it in the schema under `slots`, then draw it with `*vitrantSlot`. See [Slots](./core/content-model.md#slots) for the slot options.

| Form | Markup in production | Markup in edit mode |
| --- | --- | --- |
| `<ng-container *vitrantSlot="'items'" />` | The child blocks only | The child blocks inside `<vitrant-edit-box style="display: block">`, which carries the slot |
| `<ul [vitrantSlotContainer]="'items'"><ng-container *vitrantSlot="'items'; annotated: true" /></ul>` | `<ul>` with the child blocks | The same `<ul>` carries the slot. No extra element. |

Use the second form when an extra element breaks your layout or your HTML: inside `ul`, `ol`, `table`, a CSS grid, or a flex row. `annotated: true` means "my own container is marked, add no box". Always pair `annotated: true` with `[vitrantSlotContainer]` of the same slot name on the parent element. Without the pair the editor cannot drop blocks into the slot.

Put `*vitrantSlot` inside the container element, on an `<ng-container>`. An element with the directive creates the children after itself, not inside it.

The editor gives an empty slot element `display: block` and a minimum height of 40 px, and no width. Where the width of your container comes from its content, such as in a flex row, use the second form and set the width on your own class, such as `.language-list:empty { min-inline-size: 8rem; }`. A slot of width zero takes no click and no drop. Draw an empty container on the edit page only.

The structural directive needs the selector of the adapter, `vitrantSlot`. A project that wants its own selector uses `hostDirectives`. Do not use a subclass with an input alias: the alias overwrites the signal input.

```ts file=src/app/blocks/lib/app-slot.ts
import { Directive } from '@angular/core'
import { VitrantSlot } from '@vitrant/angular'

@Directive({
  selector: '[appSlot]',
  hostDirectives: [{ directive: VitrantSlot, inputs: ['vitrantSlot: appSlot', 'vitrantSlotAnnotated: appSlotAnnotated'] }],
})
export class AppSlot {}
```

A block with its own container:

```ts file=src/app/blocks/menu-column.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'menu-column',
  label: 'Menu column',
  schemaVersion: 1,
  category: 'navigation',
  description: 'A column of links with a title. It sits in a menu panel.',
  useWhen: 'Use it inside a menu panel to group links.',
  synonyms: ['link group'],
  placeholder: 'Add links to this column.',
  fields: {
    label: {
      type: 'text',
      label: 'Column title',
      description: 'The words above the links.',
      example: 'Tableware',
      inline: true,
      required: true,
      max: 40,
    },
  },
  slots: {
    items: { label: 'Links', itemType: 'menu-item', min: 1, max: 12, addLabel: 'Add link' },
  },
  titleField: 'label',
}

export default schema
```

```ts file=src/app/blocks/menu-column.ts
import { Component, computed, type InputSignal, inject, input, type Signal } from '@angular/core'
import { type BlockContext, type BlockInputs, type ProjectedNode, VitrantField, VitrantSlotContainer } from '@vitrant/angular'
import { AppSlot } from './lib/app-slot.ts'
import { MENU_LEVEL } from './lib/menu-bar.ts'
import { isEditing, textProp } from './lib/props.ts'

@Component({
  selector: 'div[appMenuColumn]',
  imports: [AppSlot, VitrantField, VitrantSlotContainer],
  providers: [{ provide: MENU_LEVEL, useFactory: () => inject(MENU_LEVEL, { skipSelf: true }) + 1 }],
  template: `
    @if (label() || editing()) {
      <p class="title" [vitrantField]="'label'">{{ label() }}</p>
    }
    <div role="list" [vitrantSlotContainer]="'items'">
      <ng-container *appSlot="'items'; annotated: true" />
    </div>
  `,
  ...
})
export class MenuColumn implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly label: Signal<string> = computed(() => textProp(this.node(), 'label'))
}
```

Edge cases of a slot:

| Case | What happens |
| --- | --- |
| Empty slot | Nothing in production. In edit mode the editor shows an add control in the box or in your container. |
| A slot that the schema does not declare | The slot draws nothing. |
| Child blocks that are hidden by rules | Not drawn in production, marked in edit mode. |
| A block that hides its children, such as a closed menu panel | Show it in edit mode (`renderMode === 'edit'`), or the editor cannot reach the children. |

To draw a list of nodes yourself, use `*vitrantNodeList="nodes"`. It works inside a block only. Most projects use slots.

### The block registry

The build writes `src/generated/vitrant-registry.ts` from the block pairs. You use it as it is. `createBlockRegistry()` and `mergeBlockRegistries()` exist for tests, and for a project that adds components that it does not write in the block folder:

```ts
import { createBlockRegistry, mergeBlockRegistries, provideVitrantBlocks } from '@vitrant/angular'
import { vitrantRegistry } from '../generated/vitrant-registry'
import { LegacyPromo } from './legacy-promo'

export const blockProviders = provideVitrantBlocks(mergeBlockRegistries(vitrantRegistry, createBlockRegistry({ 'legacy-promo': LegacyPromo })))
```

A lookup uses own keys only, so a type named `constructor` is unknown. A later registry wins.

### An unknown block and a failed block

| Case | Production | Edit mode |
| --- | --- | --- |
| A node type that the registry does not have | Nothing | `<vitrant-placeholder>` with `Unknown block type "<type>"` |
| A reference that does not resolve | Nothing | `<vitrant-placeholder>` with `Reference could not be resolved (<reason>).` |
| A block that throws in its constructor, template, or a lifecycle hook | The host element is removed. The error goes to `ErrorHandler` once. The other blocks draw. | `<vitrant-placeholder>` with `Block "<type>" failed to render.` |
| The quarantine block | Nothing | Your quarantine component, when you write one |

A new version of a node clears its failure. The server passes the ids of failed blocks to the browser, so hydration keeps the siblings.

Vitrant moves content of a removed block type into the quarantine block. Write a component for it, so that editors see what was there.

```ts file=src/app/blocks/quarantine.schema.ts
import { type BlockSchema, QUARANTINE_BLOCK_SCHEMA } from '@vitrant/angular/server'

const schema: BlockSchema = QUARANTINE_BLOCK_SCHEMA

export default schema
```

```ts file=src/app/blocks/quarantine.ts
import { Component, computed, type InputSignal, input, type Signal } from '@angular/core'
import type { BlockContext, BlockInputs, ProjectedNode } from '@vitrant/angular'
import { blockCopy } from './lib/copy.ts'
import { isEditing, textProp } from './lib/props.ts'

@Component({
  selector: 'div[appQuarantine]',
  template: `
    @if (editing()) {
      <p class="title">{{ copy().legacy }}</p>
      @if (reason()) {
        <p>{{ reason() }}</p>
      }
      <p class="origin">{{ origin() }} ({{ context().nodeId }})</p>
    }
  `,
  ...
})
export class Quarantine implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  protected readonly copy = computed(() => blockCopy(this.context().locale))
  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly origin: Signal<string> = computed(() => textProp(this.node(), 'origin'))
  protected readonly reason: Signal<string> = computed(() => textProp(this.node(), 'reason'))
}
```

### Example images for the block picker

The block picker shows one image per block. Put images into `public/_vitrant/examples/`, named after the block type with every `/` replaced by `__`, with the suffix `.webp` or `.png`, for example `heading.webp`. The build records the files that it finds. A schema can also name an image in `example`. See [Guidance and example images](./core/content-model.md#guidance-and-example-images).

To verify a block: run `ng serve`, open `/_vitrant/harness?block=<type>`, then add the block to a page in the editor. The block shows, its inline fields are typable, and its slots accept blocks.

## Render content

Read this when a block draws rich text, a table, an image, an embed, or a form.

### Rich text

`<ng-container *vitrantRichText="value; components: map" />` draws a rich text value. It adds no element of its own. Without `components` it uses `DEFAULT_RICH_TEXT_COMPONENTS`.

```ts file=src/app/blocks/text.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'text',
  label: 'Text',
  schemaVersion: 2,
  category: 'text',
  description: 'Running text with paragraphs, lists, quotes, and links.',
  useWhen: 'Use it for any text longer than one line.',
  synonyms: ['paragraph', 'copy', 'body text'],
  placeholder: 'Write the text of this block.',
  fields: {
    body: {
      type: 'richtext',
      label: 'Body text',
      description: 'Use bold, italic, and links where they help the reader.',
      example: 'Each cup is dried for a week before it goes into the kiln.',
      nodes: ['paragraph', 'heading', 'bulletList', 'orderedList', 'listItem', 'blockquote', 'hardBreak'],
      marks: ['bold', 'italic', 'code', 'link'],
      headingLevels: [3, 4],
      semantics: { role: 'body' },
    },
  },
  translations: {
    de: { label: 'Text', description: 'Fließtext mit Absätzen, Listen, Zitaten und Links.', fields: { body: { label: 'Text' } } },
  },
}

export default schema
```

```ts file=src/app/blocks/text.ts
import { Component, computed, type InputSignal, input, type Signal } from '@angular/core'
import type { BlockContext, BlockInputs, ProjectedNode } from '@vitrant/angular'
import { VitrantRichText } from '@vitrant/angular'
import { hasRichText, isEditing } from './lib/props.ts'
import { PROSE_COMPONENTS } from './lib/prose.ts'

@Component({
  selector: 'div[appText]',
  imports: [VitrantRichText],
  template: `
    @if (filled() || editing()) {
      <ng-container *vitrantRichText="body(); components: prose" />
    }
  `,
  ...
})
export class TextBlock implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  protected readonly prose = PROSE_COMPONENTS
  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly body: Signal<unknown> = computed(() => this.node().props['body'])
  protected readonly filled: Signal<boolean> = computed(() => hasRichText(this.body()))
}
```

In your project, make `body` inline, so an editor can type a one-line text on the page and a click on a longer one opens the panel. Add `inline: true` to the field, put `*vitrantRichText` inside a `<div [vitrantField]="'body'">`, and import `VitrantField`.

A map has `nodes` and `marks`. Each entry is a name from `VITRANT_TAGS` or a component of yours. A map is the whole map: a type that it leaves out draws only its children. Spread the default map to keep the defaults.

| Type | Default | Inputs of a component |
| --- | --- | --- |
| node `paragraph` | `p` | none |
| node `heading` | `h1` to `h6` by level | `level` |
| node `bulletList`, `orderedList`, `listItem` | `ul`, `ol`, `li` | none |
| node `blockquote`, `hardBreak` | `blockquote`, `br` | none |
| mark `bold`, `italic`, `underline`, `strike`, `code` | `strong`, `em`, `u`, `s`, `code` | none |
| mark `link` | `a` | `href` |

`VITRANT_TAGS` is: `p`, `div`, `span`, `section`, `blockquote`, `h1`, `h2`, `h3`, `h4`, `h5`, `h6`, `ul`, `ol`, `li`, `strong`, `b`, `em`, `i`, `u`, `s`, `del`, `code`, `mark`, `small`, `sub`, `sup`, `a`, `br`, `table`, `caption`, `thead`, `tbody`, `tr`, `th`, `td`. Another name throws.

A component of a map draws its children with `<ng-container *vitrantChildren />`. Never use `<ng-content />`: the server render then fails with `NG0503`. A component gets only the inputs that it declares.

A link with an unsafe address, such as `javascript:`, draws as plain text. Text always goes through Angular text binding, never through `innerHTML`.

This map sends links through the link component of the site, and draws table cells with their alignment.

```ts file=src/app/blocks/lib/prose.ts
import { Component, computed, type InputSignal, input, type Signal } from '@angular/core'
import {
  DEFAULT_RICH_TEXT_COMPONENTS,
  DEFAULT_TABLE_COMPONENTS,
  type RichTextComponents,
  type TableComponents,
  VitrantChildren,
} from '@vitrant/angular'
import { SiteLink } from './site-link.ts'

const EXTERNAL_ADDRESS = /^[a-z][a-z0-9+.-]*:/i

/**
 * Returns true when the address of a link in a text leaves the site: it has a scheme, such as https: or mailto:.
 */
export function leavesTheSite(href: string): boolean {
  return EXTERNAL_ADDRESS.test(href) || href.startsWith('//')
}

@Component({
  selector: 'app-prose-link',
  imports: [VitrantChildren, SiteLink],
  template: `<app-site-link [href]="href()" [external]="external()"><ng-container *vitrantChildren /></app-site-link>`,
})
export class ProseLink {
  readonly href: InputSignal<string> = input.required<string>()
  protected readonly external: Signal<boolean> = computed(() => leavesTheSite(this.href()))
}

@Component({
  selector: 'th[appHeaderCell]',
  imports: [VitrantChildren],
  template: '<ng-container *vitrantChildren />',
  host: { '[class.is-center]': "align() === 'center'", '[class.is-end]': "align() === 'end'", '[attr.scope]': 'scope()' },
  ...
})
export class HeaderCell {
  readonly scope: InputSignal<string | undefined> = input<string | undefined>(undefined)
  readonly align: InputSignal<string | undefined> = input<string | undefined>(undefined)
}

@Component({
  selector: 'td[appCell]',
  imports: [VitrantChildren],
  template: '<ng-container *vitrantChildren />',
  host: { '[class.is-center]': "align() === 'center'", '[class.is-end]': "align() === 'end'" },
  ...
})
export class Cell {
  readonly align: InputSignal<string | undefined> = input<string | undefined>(undefined)
}

export const PROSE_COMPONENTS: RichTextComponents = {
  nodes: { ...DEFAULT_RICH_TEXT_COMPONENTS.nodes },
  marks: { ...DEFAULT_RICH_TEXT_COMPONENTS.marks, link: ProseLink },
}

export const TABLE_COMPONENTS: TableComponents = {
  ...DEFAULT_TABLE_COMPONENTS,
  headerCell: HeaderCell,
  cell: Cell,
  richText: PROSE_COMPONENTS,
}
```

### Tables

Cells of a `table` field are never typed on the canvas. The editor fills them in the panel, or pastes them from a spreadsheet. When a task needs cells that are typed on the page, build a table block with a slot of row blocks on a `tbody` (`[vitrantSlotContainer]="'rows'"` and `*vitrantSlot` with `annotated: true`), and a row block whose host is a `tr` with one inline `text` field in each `td`. Your code then fixes the columns. The toolbar of a selected row can cover a cell, see [core/editing.md](./core/editing.md#the-toolbar-of-a-short-block).

`<ng-container *vitrantTable="value; components: map" />` draws a table value. The parts of a table map are `table`, `caption`, `head`, `body`, `row`, `headerCell`, `cell`, and `richText` (the rich text map for cell content). Without `components` it uses `DEFAULT_TABLE_COMPONENTS`.

| Part | Default | Inputs of a component |
| --- | --- | --- |
| `headerCell` | `th` with `scope` | `scope`, `align` |
| `cell` | `td` | `align` |
| Others | The matching tag | none |

| Rule | Reason |
| --- | --- |
| Always give a table component an attribute selector on the real element, such as `th[appHeaderCell]`. | The browser moves an unknown element out of a table, and hydration fails. |
| Always use components for `headerCell` and `cell` when the editor can align columns. | A tag from `VITRANT_TAGS` draws no alignment, because the adapter writes no class and no style. |

File `src/app/blocks/table.ts`:

```ts
import { Component, computed, type InputSignal, input, type Signal } from '@angular/core'
import { type BlockContext, type BlockInputs, VitrantField, VitrantTable, type ProjectedNode } from '@vitrant/angular'
import { isTableValue, type TableValue } from '@vitrant/angular'
import { isEditing, textProp } from './lib/props.ts'
import { TABLE_COMPONENTS } from './lib/prose.ts'

@Component({
  selector: 'figure[appTable]',
  imports: [VitrantField, VitrantTable],
  template: `
    @if (title() || editing()) {
      <figcaption [vitrantField]="'title'">{{ title() }}</figcaption>
    }
    @if (table(); as value) {
      @if (value.caption) {
        <p class="table-caption">{{ value.caption }}</p>
      }
      <div class="table-scroll" tabindex="0">
        <ng-container *vitrantTable="{ columns: value.columns, rows: value.rows }; components: components" />
      </div>
    }
  `,
})
export class TableBlock implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  protected readonly components = TABLE_COMPONENTS
  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly title: Signal<string> = computed(() => textProp(this.node(), 'title'))
  protected readonly table: Signal<TableValue | undefined> = computed(() => {
    const value = this.node().props['table']
    return isTableValue(value) && value.columns.length > 0 ? value : undefined
  })
}
```

The sample draws the caption outside the box that scrolls. Put the table style of [core/editing.md](./core/editing.md#wide-tables) into your global stylesheet. `*vitrantTable` draws nothing for a value that is no table.

### Images

`injectVitrantImage(reference, options?)` returns a signal of `VitrantImage`, or `undefined` for a value that is no asset. You draw the `img` and mark it with `[vitrantField]`, see [Mark the element of an image field](#mark-the-element-of-an-image-field). `sizes` describes the layout of the sample. Do not copy the value: give the real width of the image in your layout.

| Option | Type | Default | Effect |
| --- | --- | --- | --- |
| `widths` | number list | The widths of the block schema, else the default widths | Widths in `srcset` |
| `sizes` | string | `100vw` | The `sizes` attribute |
| `format` | asset format | The format of the reference | Output format |
| `alt` | string | The `alt` of the reference, then of the media library, then empty | Alternative text |
| `loading` | `lazy` or `eager` | `lazy` | Use `eager` for the image at the top of the page |

`VitrantImage` has `reference`, `attributes` (`src`, `srcset`, `sizes`, `alt`, `width`, `height`, `loading`, `decoding`), `placeholder` (`colour`, `dataUri?`), and `focal` (`x` and `y` from 0 to 1).

```ts file=src/app/blocks/hero.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'hero',
  label: 'Hero',
  schemaVersion: 2,
  category: 'layout',
  description: 'A large opening for a page: a headline, a short intro, one button, and a picture.',
  useWhen: 'Use it once at the top of a page, before the text.',
  synonyms: ['banner', 'masthead', 'opening'],
  placeholder: 'Write a headline for this hero.',
  fields: {
    headline: {
      type: 'text',
      label: 'Headline',
      description: 'The main line of the page. Without it the hero shows the title of the page.',
      example: 'Cups that last a lifetime',
      inline: true,
      max: 90,
      semantics: { role: 'heading', level: 1 },
    },
    intro: {
      type: 'text',
      label: 'Intro',
      description: 'Two or three sentences under the headline.',
      example: 'We throw every mug by hand in our studio in Moosbach.',
      inline: true,
      multiline: true,
      max: 300,
      semantics: { role: 'summary' },
    },
    cta: {
      type: 'link',
      label: 'Button link',
      description: 'Where the button goes.',
      kinds: ['internal', 'external'],
      semantics: { role: 'primaryLink' },
    },
    ctaLabel: {
      type: 'text',
      label: 'Button text',
      description: 'The words on the button. Without them the button says "Read more".',
      example: 'See the mugs',
      max: 40,
    },
    image: {
      type: 'asset',
      label: 'Picture',
      description: 'A photo of the studio or of a piece. Set the focal point in the media library.',
      accept: ['image'],
      semantics: { role: 'media' },
    },
    imageAlt: {
      type: 'text',
      label: 'Picture description',
      description: 'What the picture shows, for a visitor who cannot see it. Leave it empty to use the text of the media library.',
      example: 'A potter shapes a mug on the wheel',
      max: 160,
      semantics: { role: 'alt' },
    },
  },
  sections: [
    { key: 'words', label: 'Words', fields: ['headline', 'intro'] },
    { key: 'button', label: 'Button', fields: ['cta', 'ctaLabel'] },
    { key: 'picture', label: 'Picture', fields: ['image', 'imageAlt'] },
  ],
  breakpoints: [640, 1024, 1536, 2560],
  translations: {
    de: {
      label: 'Aufmacher',
      description: 'Der große Anfang einer Seite: Überschrift, kurzer Einleitungstext, ein Knopf und ein Bild.',
      useWhen: 'Einmal oben auf der Seite, vor dem Text.',
      synonyms: ['Banner', 'Kopfbereich'],
      fields: {
        headline: { label: 'Überschrift' },
        intro: { label: 'Einleitung' },
        cta: { label: 'Link des Knopfs' },
        ctaLabel: { label: 'Text des Knopfs' },
        image: { label: 'Bild' },
        imageAlt: { label: 'Bildbeschreibung' },
      },
    },
  },
}

export default schema
```

```ts file=src/app/blocks/hero.ts
import { Component, computed, type InputSignal, input, type Signal } from '@angular/core'
import type { ResolvedLink } from '@vitrant/angular'
import { type BlockContext, type BlockInputs, injectVitrantImage, type ProjectedNode, VitrantField } from '@vitrant/angular'
import { blockCopy } from './lib/copy.ts'
import { type ImageProperties, imagePropertiesOf } from './lib/image-style.ts'
import { isEditing, pageTitle, textProp } from './lib/props.ts'
import { SiteLink } from './lib/site-link.ts'

@Component({
  selector: 'section[appHero]',
  imports: [VitrantField, SiteLink],
  template: `
    <div class="copy">
      @if (headline() || editing()) {
        <h1 [vitrantField]="'headline'">{{ headline() }}</h1>
      }
      @if (intro() || editing()) {
        <p class="intro" [vitrantField]="'intro'">{{ intro() }}</p>
      }
      @if (cta(); as link) {
        <p class="action">
          <app-site-link [href]="link.href" [external]="link.external" [rel]="link.rel" variant="button">{{ ctaLabel() }}</app-site-link>
        </p>
      }
    </div>
    @if (image(); as drawn) {
      <img
        class="picture"
        [vitrantField]="'image'"
        [attr.src]="drawn.attributes.src"
        [attr.srcset]="drawn.attributes.srcset"
        [attr.sizes]="drawn.attributes.sizes"
        [attr.alt]="drawn.attributes.alt"
        [attr.width]="drawn.attributes.width"
        [attr.height]="drawn.attributes.height"
        [attr.loading]="drawn.attributes.loading"
        [style.--focal-x]="properties().focalX"
        [style.--focal-y]="properties().focalY"
        [style.--placeholder]="properties().placeholder"
      />
    }
  `,
  ...
})
export class Hero implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly headline: Signal<string> = computed(() => textProp(this.node(), 'headline') || pageTitle(this.context()))
  protected readonly intro: Signal<string> = computed(() => textProp(this.node(), 'intro'))
  protected readonly ctaLabel: Signal<string> = computed(() => textProp(this.node(), 'ctaLabel') || blockCopy(this.context().locale).more)
  protected readonly cta: Signal<ResolvedLink | undefined> = computed(() => {
    const ref = this.node().props['cta']
    return typeof ref === 'object' && ref !== null
      ? this.context().resolveLink(ref as Parameters<BlockContext['resolveLink']>[0])
      : undefined
  })
  protected readonly image = injectVitrantImage(
    computed(() => this.node().props['image']),
    computed(() => ({
      alt: textProp(this.node(), 'imageAlt') || undefined,
      sizes: '(min-width: 64rem) 50vw, 100vw',
      loading: 'eager' as const,
    })),
  )
  protected readonly properties: Signal<ImageProperties> = computed(() => imagePropertiesOf(this.image()))
}
```

In your project, make `ctaLabel` inline, because an editor sees it as the button text. Add `inline: true` to the field, and wrap the text of the link in `<span [vitrantField]="'ctaLabel'">`. In edit mode, show the stored value alone, without the fallback.

The directive `img[vitrantImage]` writes the attributes for you. Pass options in `[vitrantImageOptions]`. For a value that is no asset it writes nothing, but Angular writes `src=""`, so draw the `img` inside `@if`.

```ts file=src/app/blocks/promo-tile.ts
import { Component, computed, type InputSignal, input, type Signal } from '@angular/core'
import type { ResolvedLink } from '@vitrant/angular'
import {
  type BlockContext,
  type BlockInputs,
  injectVitrantImage,
  type ProjectedNode,
  VitrantField,
  VitrantImageElement,
} from '@vitrant/angular'
import { blockCopy } from './lib/copy.ts'
import { type ImageProperties, imagePropertiesOf } from './lib/image-style.ts'
import { isEditing, textProp } from './lib/props.ts'
import { SiteLink } from './lib/site-link.ts'

@Component({
  selector: 'article[appPromoTile]',
  imports: [VitrantField, VitrantImageElement, SiteLink],
  template: `
    @if (image()) {
      <img
        class="picture"
        [vitrantField]="'image'"
        [vitrantImage]="node().props['image']"
        [vitrantImageOptions]="{ sizes: '(min-width: 40rem) 20rem, 100vw' }"
        [style.--focal-x]="properties().focalX"
        [style.--focal-y]="properties().focalY"
        [style.--placeholder]="properties().placeholder"
      />
    }
    <div class="body">
      @if (eyebrow()) {
        <p class="eyebrow">{{ eyebrow() }}</p>
      }
      @if (label()) {
        <h3>{{ label() }}</h3>
      }
      @if (text() || editing()) {
        <p class="text" [vitrantField]="'text'">{{ text() }}</p>
      }
      @if (link(); as target) {
        <app-site-link [href]="target.href" [external]="target.external" [rel]="target.rel">{{ linkLabel() }}</app-site-link>
      }
    </div>
  `,
  ...
})
export class PromoTile implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  protected readonly image = injectVitrantImage(computed(() => this.node().props['image']))
  protected readonly properties: Signal<ImageProperties> = computed(() => imagePropertiesOf(this.image()))
  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly eyebrow: Signal<string> = computed(() => textProp(this.node(), 'eyebrow'))
  protected readonly label: Signal<string> = computed(() => textProp(this.node(), 'label'))
  protected readonly text: Signal<string> = computed(() => textProp(this.node(), 'text'))
  protected readonly linkLabel: Signal<string> = computed(() => textProp(this.node(), 'linkLabel') || blockCopy(this.context().locale).more)
  protected readonly link: Signal<ResolvedLink | undefined> = computed(() => {
    const ref = this.node().props['link']
    return typeof ref === 'object' && ref !== null
      ? this.context().resolveLink(ref as Parameters<BlockContext['resolveLink']>[0])
      : undefined
  })
}
```

The focal point and the placeholder colour become CSS custom properties, so a block writes no inline rule.

```ts file=src/app/blocks/lib/image-style.ts
import type { VitrantImage } from '@vitrant/angular'

export interface ImageProperties {
  readonly focalX: string | null
  readonly focalY: string | null
  readonly placeholder: string | null
}

/**
 * Turns the focal point and the placeholder colour of an image into the values of three custom properties. The style sheet of a
 * block reads them, so no block writes a rule inline.
 */
export function imagePropertiesOf(image: VitrantImage | undefined): ImageProperties {
  const percent = (fraction: number): string => `${Math.round(fraction * 1000) / 10}%`
  return {
    focalX: image?.focal === undefined ? null : percent(image.focal.x),
    focalY: image?.focal === undefined ? null : percent(image.focal.y),
    placeholder: image?.placeholder?.colour ?? null,
  }
}
```

Declare the widths of your layout in the schema (`breakpoints`), so the API serves them. Give the application the width table of the manifest. Then an image asks only for widths that the API serves. The API refuses other widths with 400.

```ts file=src/app/components/image-widths.ts
import { isPlatformServer } from '@angular/common'
import {
  type EnvironmentProviders,
  inject,
  makeEnvironmentProviders,
  makeStateKey,
  PLATFORM_ID,
  provideAppInitializer,
  TransferState,
} from '@angular/core'
import { type ImageWidthTable, imageWidthTable, type Manifest, provideVitrantImageWidths } from '@vitrant/angular'

const WIDTHS_KEY = makeStateKey<ImageWidthTable>('site-image-widths')
const NO_WIDTHS: ImageWidthTable = { allowed: [], blocks: {} }
const held: { table: ImageWidthTable } = { table: NO_WIDTHS }

const heldTable: ImageWidthTable = {
  get allowed() {
    return held.table.allowed
  },
  get blocks() {
    return held.table.blocks
  },
}

/**
 * Builds the width table of the images from the manifest the build wrote. The generated module holds the manifest as plain data, so its
 * type is wider than `Manifest`.
 */
export function widthTableOf(manifest: object): ImageWidthTable {
  return imageWidthTable(manifest as Manifest)
}

/**
 * Gives the application the width policy of the blocks, so an image asks the API only for widths it serves. The server reads the manifest
 * and passes the table on in the transfer state, so a visitor's browser never loads the manifest. A page the browser renders alone loads it.
 */
export function provideSiteImageWidths(load: () => Promise<object>): EnvironmentProviders {
  return makeEnvironmentProviders([
    provideAppInitializer(async () => {
      const transfer = inject(TransferState)
      const server = isPlatformServer(inject(PLATFORM_ID))
      const carried = transfer.get(WIDTHS_KEY, undefined)
      held.table = carried ?? widthTableOf(await load())
      if (server) {
        transfer.set(WIDTHS_KEY, held.table)
      }
    }),
    provideVitrantImageWidths(heldTable),
  ])
}
```

Use either `img[vitrantImage]` or `NgOptimizedImage` on one element, never both. For `NgOptimizedImage` features such as `priority`, pass the attributes of `injectVitrantImage()` to `ngSrc` and `ngSrcset`.

### Mark the element of an image field

Mark the element that shows an image field with `[vitrantField]="'image'"`, where `image` is the key of the field, and import `VitrantField`. The samples of [Images](#images) do it. The mark makes the picture selectable on the canvas. It also lets the **Edit photo** dialog show the picture in the frame that the page draws it in, with the `object-fit` and `object-position` of the element.

| Rule | Reason |
| --- | --- |
| Mark the `img`, the `picture`, or the `video`. | The page reports the box of the marked element, and for these three also its `object-fit` and `object-position`. |
| For a CSS background, mark the element that shows it. | The dialog then assumes `cover` and uses the focal point. |
| Always write the property binding `[vitrantField]="'image'"`. | The static `vitrantField="image"` leaves the attribute `vitrantfield` in production markup. |
| Mark only an image field of the block itself. | A picture of another entry, such as the cover of an article in a list, is not a field of this block. |
| When the block draws a placeholder for an empty image field in edit mode, mark the placeholder. | The editor can then select the field and open the dialog. |

The mark exists only in edit mode, so the production markup stays clean. Without the mark, the dialog says `The page does not mark this picture. This view cannot show where the picture sits on the page. Ask your developer to mark it.`

### Embeds

`injectVitrantEmbed(address, options?)` turns an address of a video or a map into a signal of `VitrantEmbed`. `options`: `{ title?, loading? }`.

| `state` | Meaning | Draw |
| --- | --- | --- |
| `unknown` | No provider handles the address | Nothing live. A hint in edit mode. |
| `consent` | The provider needs consent | A button that calls `embed().grant()` |
| `granted` | The frame may load | `<iframe [vitrantEmbedFrame]="embed().frame">` |

The other fields are `provider`, `label`, and `aspect` (`[width, height]`). The server render and the first browser render say `consent` for a provider that needs consent, so both match.

```ts file=src/app/blocks/embed.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'embed',
  label: 'Embedded video or map',
  schemaVersion: 1,
  category: 'media',
  description: 'A video or a map from another site. It loads only after the visitor agrees.',
  useWhen: 'Use it for a video or a map. For a picture use the hero or the promo tile.',
  synonyms: ['iframe', 'youtube', 'external frame'],
  placeholder: 'Paste the address of a video or a map.',
  fields: {
    url: {
      type: 'text',
      label: 'Address',
      description: 'The address of the video or the map, as the site shows it in the browser.',
      example: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
      validators: ['embed-url'],
      required: true,
      max: 500,
    },
    title: {
      type: 'text',
      label: 'Title',
      description: 'What the frame is about. A screen reader reads it before the frame.',
      example: 'The kiln on a firing day',
      max: 120,
      semantics: { role: 'alt' },
    },
    caption: {
      type: 'text',
      label: 'Caption',
      description: 'Shown under the frame.',
      example: 'A firing takes about twelve hours.',
      inline: true,
      max: 200,
      semantics: { role: 'caption' },
    },
  },
}

export default schema
```

```ts file=src/app/blocks/embed.ts
import { Component, computed, type InputSignal, input, type Signal } from '@angular/core'
import {
  type BlockContext,
  type BlockInputs,
  injectVitrantEmbed,
  type ProjectedNode,
  type VitrantEmbed,
  VitrantEmbedFrameElement,
  VitrantField,
} from '@vitrant/angular'
import { blockCopy } from './lib/copy.ts'
import { isEditing, textProp } from './lib/props.ts'

@Component({
  selector: 'figure[appEmbed]',
  imports: [VitrantEmbedFrameElement, VitrantField],
  template: `
    @switch (embed().state) {
      @case ('granted') {
        <div class="frame" [style.--aspect]="aspect()">
          <iframe [vitrantEmbedFrame]="embed().frame"></iframe>
        </div>
      }
      @case ('consent') {
        <div class="consent">
          <p>{{ copy().embedConsent(provider()) }}</p>
          <button type="button" (click)="embed().grant()">{{ copy().showEmbed(label()) }}</button>
        </div>
      }
      @default {
        @if (editing()) {
          <p class="consent">{{ copy().embedUnknown }}</p>
        }
      }
    }
    @if (caption() || editing()) {
      <figcaption [vitrantField]="'caption'">{{ caption() }}</figcaption>
    }
  `,
  ...
})
export class Embed implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  protected readonly copy = computed(() => blockCopy(this.context().locale))
  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly caption: Signal<string> = computed(() => textProp(this.node(), 'caption'))
  protected readonly embed: Signal<VitrantEmbed> = injectVitrantEmbed(
    computed(() => textProp(this.node(), 'url') || undefined),
    computed(() => ({ title: textProp(this.node(), 'title') || undefined })),
  )
  protected readonly provider: Signal<string> = computed(() => this.embed().provider ?? '')
  protected readonly label: Signal<string> = computed(() => this.embed().label ?? this.provider())
  protected readonly aspect: Signal<string | null> = computed(() => {
    const ratio = this.embed().aspect
    return ratio === undefined ? null : `${ratio[0]} / ${ratio[1]}`
  })
}
```

Never bind `src`, `sandbox`, or `allow` on an `iframe` yourself: Angular refuses (`NG0910`, `NG0904`). `iframe[vitrantEmbedFrame]` writes them, with the sandbox `allow-scripts allow-same-origin allow-popups`, and only for an `https://` address.

Without a consent provider, the grant lasts for the browser tab. Give your consent tool with `provideVitrantConsent()`. The hook has `granted(provider)`, `request(provider)`, and `subscribe(listener)`. To give the embeds the answer of your cookie banner, see [Consent for experiments](#consent-for-experiments).

File `src/app/components/consent.ts`:

```ts
import type { EnvironmentProviders } from '@angular/core'
import { provideVitrantConsent } from '@vitrant/angular'
import type { VitrantConsentHook } from '@vitrant/angular'

export const CONSENT_KEY = 'site-embed-consent'

type ConsentStorage = Pick<Storage, 'getItem' | 'setItem'>

function save(storage: ConsentStorage | undefined, grants: ReadonlySet<string>): void {
  try {
    storage?.setItem(CONSENT_KEY, JSON.stringify([...grants]))
  } catch {
    return
  }
}

/**
 * Builds the consent of the site: a provider the visitor agreed to stays agreed to for the tab. A storage that fails keeps the grant in memory.
 */
export function createSiteConsent(storage: () => ConsentStorage | undefined): VitrantConsentHook {
  const listeners = new Set<() => void>()
  let grants: Set<string> | undefined
  const current = (): Set<string> => {
    if (grants === undefined) {
      grants = new Set<string>()
      try {
        const stored: unknown = JSON.parse(storage()?.getItem(CONSENT_KEY) ?? '[]')
        for (const provider of Array.isArray(stored) ? stored : []) {
          if (typeof provider === 'string') {
            grants.add(provider)
          }
        }
      } catch {
        grants.clear()
      }
    }
    return grants
  }
  return {
    granted: (provider) => current().has(provider),
    request: async (provider) => {
      current().add(provider)
      save(storage(), current())
      for (const listener of [...listeners]) {
        listener()
      }
      return true
    },
    subscribe: (listener) => {
      listeners.add(listener)
      return () => listeners.delete(listener)
    },
  }
}

/**
 * Gives the application the consent of the site, kept in the session storage of the browser tab.
 */
export function provideSiteConsent(): EnvironmentProviders {
  return provideVitrantConsent(createSiteConsent(() => (typeof sessionStorage === 'undefined' ? undefined : sessionStorage)))
}
```

The built-in provider registry knows six providers. The administrator chooses the providers of the site under **Embeds**. Keep all built-in providers in the frontend. `requires.embedProviders` is a hard need: a site that does not allow one of these providers refuses your manifest. Leave it out.

File `src/app/components/embed-providers.ts`:

```ts
import type { EnvironmentProviders } from '@angular/core'
import { provideVitrantEmbedProviders } from '@vitrant/angular'
import { createEmbedProviderRegistry } from '@vitrant/angular'

/**
 * Gives the application every built-in embed provider. The administrator of the site decides which of them editors can use.
 */
export function provideSiteEmbedProviders(): EnvironmentProviders {
  return provideVitrantEmbedProviders(createEmbedProviderRegistry())
}
```

### Forms

Build a form from field blocks. A field block has one field of the type `form-input`, and it draws one input. The `form` block takes these blocks in its slot `fields`. It can also take a text block, or a row block that holds field blocks. Read the value of a field with `injectVitrantFormInput(key)`. Read the published field order with `formDefinitionOf(node)`. The old block `form-field` still works, but never use it for a new form. The rules of the value are in [core/content-model.md](./core/content-model.md#typed-form-inputs).

Each field block has the same shape. Only `type`, `label`, and `input` change. Declare one block type for each input type. The block type names are examples. Vitrant reads the field type `form-input`, not the name of the block.

| Block type | `input` |
| --- | --- |
| `form-text` | `text` |
| `form-email` | `email` |
| `form-tel` | `tel` |
| `form-textarea` | `textarea` |
| `form-select` | `select` |
| `form-checkbox` | `checkbox` |
| `form-radio` | `radio` |

```ts file=src/app/blocks/form-email.schema.ts
import type { BlockSchema } from '@vitrant/angular'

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

File `src/app/blocks/form-email.ts`:

```ts
import { Component, computed, type InputSignal, input, type Signal } from '@angular/core'
import { type BlockContext, type BlockInputs, type FormInputValue, injectVitrantFormInput, type ProjectedNode } from '@vitrant/angular'

@Component({
  selector: 'div[appFormEmail]',
  template: `
    @if (answer(); as value) {
      <label [for]="id()">{{ value.label }}</label>
      <input
        type="email"
        [id]="id()"
        [name]="value.name"
        [required]="value.required"
        [attr.autocomplete]="value.autocomplete ?? 'email'"
        [attr.placeholder]="value.placeholder ?? null"
      />
    }
  `,
})
export class FormEmail implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()
  protected readonly answer: Signal<FormInputValue | undefined> = injectVitrantFormInput('answer')
  protected readonly id: Signal<string> = computed(() => `field-${this.context().occurrenceId}`)
}
```

`injectVitrantFormInput(key)` needs an injection context, such as a field initializer of a block. It returns a signal of the value of the field `key`. The signal is `undefined` when the stored value is not complete, or when an earlier field of the form has the same name. Draw nothing for a visitor then, and a notice in edit mode. Otherwise the value has `input`, `name`, `label`, `required`, and, when set, `help`, `placeholder`, `autocomplete`, and `choices`. `formInputAttributes(value, id, invalid)` gives `id`, `name`, `required`, `type`, `autocomplete`, `aria-invalid`, and `aria-describedby` for an `input`, with no class and no style. Angular has no spread for attributes, so bind them one by one. `formInputProblems(value)` lists what is wrong with a stored value. Each problem has a `message`, and a `setting` when one setting caused it. Use it to name the setting in the notice of edit mode.

Draw each input type as follows.

| `value.input` | Draw |
| --- | --- |
| `text`, `email`, `tel` | An `input` with that `type` |
| `textarea` | A `textarea` |
| `select` | A `select` with a first empty `option` and one `option` for each of `choices`. Use `value.placeholder` as the text of the empty option |
| `checkbox` | An `input type="checkbox"` and a `label` that holds an element with `[vitrantRichText]="value.label"`. The label of a checkbox is rich text, not a string |
| `radio` | A `fieldset` with a `legend` of `value.label`, and one `input type="radio"` with `name`, `value`, and a `label` for each of `choices` |

Show `value.help` under the input in an element with the id `<id>-help`, and the issue in an element with the id `<id>-error`. Set `aria-invalid` on the input that has an issue, and `aria-describedby` on the ids of the help and the issue. A row block has slots of its own, and each slot holds field blocks. Draw the slots with `*appSlot`, as the form block does. Vitrant reads the fields of a form in the order of the page, also inside rows.

A form block holds field blocks in a slot. The component sends the values with `injectVitrantFormSubmit()`, which posts to `/_vitrant/forms` below the base path. The server relays the request to the API, sets the site itself, and refuses a body over 64 KB. It needs no `@angular/forms`. `injectVitrantFormSubmit()` and a form block do not send from a menu, because `submit()` takes no menu key. For a form in a menu, call `submitVitrantForm()` of `@vitrant/angular` and set `menu`, see [Send it](./core/delivery.md#send-it).

The result of the helper:

| Member | Type | Meaning |
| --- | --- | --- |
| `submit(input)` | `(input) => Promise<FormSubmitResult>` | `input`: `{ form, values, startedAt?, site?, locale?, path? }`. `values` is a form element or a record. Leave out `startedAt`: the helper sends the time at which your component called `injectVitrantFormSubmit()`. Leave out `path`, see below. |
| `pending` | `Signal<boolean>` | A request is open. A second `submit` returns the same promise. |
| `result` | `Signal<FormSubmitResult \| undefined>` | `{ ok: true, message? }` or `{ ok: false, code, message, issues, refusal? }` |
| `done` | `Signal<boolean>` | A request finished |
| `issues` | `Signal<Record<string, string[]>>` | Messages by field name |

Inside a block the site and the language come from the context. Pass `form: context().occurrenceId`: the API reads the destination of that block from the published page.

Inside a block, leave out `path`. The helper sends the content path of the entry, which differs from the address of the visitor on a page in a second language. Outside a block, give `site`, `locale`, and `path`, the content path.

File `src/app/blocks/form.schema.ts`:

```ts file=src/app/blocks/form.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'form',
  label: 'Form',
  schemaVersion: 1,
  category: 'interaction',
  description: 'A form that sends a message. The fields are blocks inside it.',
  useWhen: 'Use it when a visitor should write to you. For a link to an email address use the text block.',
  synonyms: ['contact form', 'enquiry', 'message'],
  placeholder: 'Add fields to this form.',
  fields: {
    name: {
      type: 'text',
      label: 'Form name',
      description: 'A short name in lowercase letters. The messages carry it.',
      example: 'studio-contact',
      required: true,
      pattern: '^[a-z][a-z0-9-]{0,63}$',
      patternMessage: 'Use lowercase letters, digits, and dashes. Start with a letter.',
    },
    destination: {
      type: 'form-destination',
      label: 'Send messages to',
      description: 'The place the messages go to. An administrator sets the places under Settings.',
      required: true,
    },
    heading: {
      type: 'text',
      label: 'Heading',
      description: 'A line above the fields.',
      example: 'Write to the studio',
      inline: true,
      max: 80,
      semantics: { role: 'heading', level: 2 },
    },
    submitLabel: {
      type: 'text',
      label: 'Button text',
      description: 'The words on the send button. Without them the button says "Send".',
      example: 'Send message',
      max: 30,
    },
    successMessage: {
      type: 'text',
      label: 'Thank-you text',
      description:
        'Shown after the message is sent. Without it a standard sentence shows. A form destination of an extension can answer with its own sentence, which shows in place of this one.',
      example: 'Thank you. We write back within two days.',
      max: 200,
    },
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
      min: 1,
      max: 20,
      addLabel: 'Add field',
      defaultItem: {
        type: 'form-textarea',
        props: { answer: { label: 'Your message', name: 'message', input: 'textarea', required: true } },
      },
    },
  },
}

export default schema
```

File `src/app/blocks/form.ts`:

```ts
import {
  afterNextRender,
  Component,
  computed,
  ElementRef,
  effect,
  Injector,
  type InputSignal,
  inject,
  input,
  type Signal,
} from '@angular/core'
import {
  type BlockContext,
  type BlockInputs,
  VITRANT_PAGE_STATE,
  VitrantField,
  VitrantSlotContainer,
  injectVitrantFormSubmit,
  type ProjectedNode,
} from '@vitrant/angular'
import { AppSlot } from './lib/app-slot.ts'
import { blockCopy } from './lib/copy.ts'
import { formFailureText, formSentText } from './lib/form-issues.ts'
import { FormIssuesState } from './lib/form-issues-state.ts'
import { issueTextsOf } from './lib/issue-texts.ts'
import { isEditing, textProp } from './lib/props.ts'

@Component({
  selector: 'form[appForm]',
  imports: [AppSlot, VitrantField, VitrantSlotContainer],
  providers: [FormIssuesState],
  host: { '(submit)': 'send($event)', novalidate: '' },
  template: `
    @if (heading() || editing()) {
      <h2 [vitrantField]="'heading'">{{ heading() }}</h2>
    }
    @if (sent() || editing()) {
      <p class="sent" role="status" [vitrantField]="'successMessage'">{{ successText() }}</p>
    }
    @if (!sent()) {
      <div class="fields" [vitrantSlotContainer]="'fields'">
        <ng-container *appSlot="'fields'; annotated: true" />
      </div>
      <div class="trap" aria-hidden="true">
        <input type="text" name="website" tabindex="-1" autocomplete="off" />
      </div>
      @if (failure(); as text) {
        <p class="failure" role="alert">{{ text }}</p>
      }
      @if (editing()) {
        <span class="button"><span [vitrantField]="'submitLabel'">{{ submitLabel() }}</span></span>
      } @else {
        <button class="button" type="submit" [disabled]="form.pending()">{{ form.pending() ? copy().sending : submitLabel() }}</button>
      }
    }
  `,
  styles: `
    .trap {
      position: absolute;
      inline-size: 1px;
      block-size: 1px;
      overflow: hidden;
      clip-path: inset(50%);
    }
  `,
})
export class FormBlock implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  protected readonly form = injectVitrantFormSubmit()
  private readonly page = inject(VITRANT_PAGE_STATE)
  private readonly state = inject(FormIssuesState)
  private readonly host = inject<ElementRef<HTMLElement>>(ElementRef)
  private readonly injector = inject(Injector)
  protected readonly copy = computed(() => blockCopy(this.context().locale))
  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly heading: Signal<string> = computed(() => textProp(this.node(), 'heading'))
  protected readonly submitLabel: Signal<string> = computed(
    () => textProp(this.node(), 'submitLabel') || (this.editing() ? '' : this.copy().send),
  )
  protected readonly successText: Signal<string> = computed(
    () => formSentText(this.form.result()) ?? (textProp(this.node(), 'successMessage') || (this.editing() ? '' : this.copy().sent)),
  )
  protected readonly sent: Signal<boolean> = computed(() => this.form.result()?.ok === true)
  protected readonly failure: Signal<string | undefined> = computed(() => {
    const result = this.form.result()
    return result !== undefined && !result.ok && result.issues.length === 0
      ? (formFailureText(result) ?? this.copy().formFailed)
      : undefined
  })

  constructor() {
    effect(() => this.state.show(issueTextsOf(this.form.result(), this.copy().issue)))
  }

  protected send(event: Event): void {
    event.preventDefault()
    if (this.editing()) {
      return
    }
    const path = this.page()?.snapshot.path
    const values = event.target as HTMLFormElement
    void this.form
      .submit({ form: this.context().occurrenceId, values, ...(path === undefined ? {} : { path }) })
      .then(() => this.focusFirstIssue())
  }

  private focusFirstIssue(): void {
    const focus = (): void => this.host.nativeElement.querySelector<HTMLElement>('[aria-invalid="true"]')?.focus()
    afterNextRender(focus, { injector: this.injector })
  }
}
```

Set `novalidate` on the `form` element, as the sample does. Then the browser shows no bubbles of its own, and the messages of the issues are the only messages. Show the line of the whole form (`failure`) only when the refusal has no `issues`. For an issue with a field, the field shows its message, and no line on top of the form repeats it.

The send button needs two markups, because a typed space presses a `<button>`, see [The element of an inline field](./core/editing.md#the-element-of-an-inline-field). Style the class `button` in `src/styles.css`, for the `<button>` and the `<span>` alike. The edit page shows the thank-you text too, because the editor cannot send the form to see it.

The sample shares the field messages through a small service of your project.

```ts file=src/app/blocks/lib/form-issues-state.ts
import { Injectable, type Signal, signal, type WritableSignal } from '@angular/core'

@Injectable()
export class FormIssuesState {
  private readonly current: WritableSignal<Readonly<Record<string, readonly string[]>>> = signal({})
  readonly byField: Signal<Readonly<Record<string, readonly string[]>>> = this.current.asReadonly()

  /**
   * Replaces the messages the form shows at its fields.
   */
  show(issues: Readonly<Record<string, readonly string[]>>): void {
    this.current.set(issues)
  }
}
```

```ts file=src/app/blocks/lib/form-issues.ts
import type { FormSubmitResult } from '@vitrant/angular'

export const FORM_FIELD_KINDS = ['text', 'email', 'tel', 'textarea', 'select', 'checkbox'] as const
export type FormFieldKind = (typeof FORM_FIELD_KINDS)[number]

/**
 * Joins the messages of one field into one sentence line. A field without a message answers nothing.
 */
export function fieldIssueText(issues: Readonly<Record<string, readonly string[]>>, name: string): string | undefined {
  const messages = Object.hasOwn(issues, name) ? (issues[name] ?? []) : []
  return messages.length === 0 ? undefined : messages.join(' ')
}

/**
 * Returns the message for the whole form: the sentence of an extension's refusal, or else the sentence of a failure that
 * names no field. A failure with issues is shown at the fields, and a sent form has no message.
 */
export function formFailureText(result: FormSubmitResult | undefined): string | undefined {
  return result === undefined || result.ok || result.issues.length > 0 ? undefined : (result.refusal ?? result.message)
}

/**
 * Returns the sentence an extension sent with a sent form, or nothing when the form is not sent or the extension said nothing.
 */
export function formSentText(result: FormSubmitResult | undefined): string | undefined {
  return result?.ok === true ? result.message : undefined
}

/**
 * Splits the options of a select field into one option per line. Empty lines go.
 */
export function optionList(text: string): readonly string[] {
  return text
    .split('\n')
    .map((line) => line.trim())
    .filter((line) => line.length > 0)
}
```

The `message` of Vitrant exists in English and German only for a field, and in English only for the whole form. So the form shows your own words per `code`, see [Send it](./core/delivery.md#send-it). File `src/app/blocks/lib/issue-texts.ts`:

```ts
import type { FormSubmitResult } from '@vitrant/angular'
import type { IssueWords } from './copy.ts'

export function issueTextsOf(result: FormSubmitResult | undefined, words: IssueWords): Readonly<Record<string, readonly string[]>> {
  const texts: Record<string, string[]> = {}
  for (const issue of result === undefined || result.ok ? [] : result.issues) {
    ;(texts[issue.field] ??= []).push(words[issue.code]?.(issue) ?? issue.message)
  }
  return texts
}
```

`formSentText()` and `formFailureText()` of `form-issues.ts` read the sentence of an extension: `message` of a sent form and `refusal` of a failure. The block shows that sentence in place of its own, and shows its own when the extension sent none. Both are plain text: bind them with `{{ }}` and never with `[innerHTML]`.

The old field block `form-field` draws one control per kind. Use it only to keep a form that exists. A new form uses the field blocks above:

File `src/app/blocks/form-field.schema.ts`:

```ts file=src/app/blocks/form-field.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'form-field',
  label: 'Old form field',
  schemaVersion: 1,
  internal: true,
  description: 'The old way to add a field. New forms use the field blocks, such as Short text or Checkbox.',
  fields: {
    label: {
      type: 'text',
      label: 'Question',
      description: 'The words above the field.',
      example: 'Your email address',
      inline: true,
      required: true,
      max: 80,
    },
    name: {
      type: 'text',
      label: 'Field name',
      description: 'A short name in lowercase letters. The message carries the answer under this name.',
      example: 'email',
      required: true,
      pattern: '^(?!website$)[a-z][a-z0-9_-]{0,63}$',
      patternMessage: 'Use lowercase letters, digits, dashes, and underscores. Start with a letter. Do not use "website".',
    },
    kind: {
      type: 'enum',
      label: 'Kind of answer',
      description: 'What the visitor can enter.',
      options: ['text', 'email', 'tel', 'textarea', 'select', 'checkbox'],
      labels: {
        text: 'One line',
        email: 'Email address',
        tel: 'Phone number',
        textarea: 'Several lines',
        select: 'Choice from a list',
        checkbox: 'Check box',
      },
      default: 'text',
      required: true,
    },
    required: {
      type: 'boolean',
      label: 'Required',
      description: 'The visitor must answer before the form is sent.',
      default: false,
    },
    options: {
      type: 'text',
      label: 'Choices',
      description: 'One choice per line. Only a choice from a list uses them.',
      example: 'Mugs\nCourses\nSomething else',
      multiline: true,
      max: 1000,
    },
    placeholder: {
      type: 'text',
      label: 'Hint',
      description: 'A grey example inside the empty field.',
      example: 'name@example.com',
      max: 80,
    },
  },
  sections: [
    { key: 'question', label: 'Question', fields: ['label', 'kind', 'required'] },
    { key: 'details', label: 'Details', fields: ['name', 'options', 'placeholder'], advanced: true },
  ],
  titleField: 'label',
}

export default schema
```

```ts file=src/app/blocks/form-field.ts
import { Component, computed, type InputSignal, inject, input, type Signal } from '@angular/core'
import { type BlockContext, type BlockInputs, type ProjectedNode, VitrantField } from '@vitrant/angular'
import { FieldError, fieldErrorId } from './lib/field-error.ts'
import { FORM_FIELD_KINDS, type FormFieldKind, fieldIssueText, optionList } from './lib/form-issues.ts'
import { FormIssuesState } from './lib/form-issues-state.ts'
import { flagProp, isEditing, optionProp, textProp } from './lib/props.ts'

@Component({
  selector: 'div[appFormField]',
  imports: [VitrantField, FieldError],
  template: `
    @if (!name()) {
      @if (editing()) {
        <p>{{ repeated() ? 'Another field of this form has this name. Give this field its own name.' : 'Visitors cannot answer this field because it has no name. Enter a Field name.' }}</p>
      }
    } @else {
    @if (kind() !== 'checkbox') {
      <label [for]="inputId()" [vitrantField]="'label'">{{ label() }}</label>
      @if (required()) {
        <span class="mark" aria-hidden="true">*</span>
      }
    }
    @switch (kind()) {
      @case ('textarea') {
        <textarea
          rows="5"
          [id]="inputId()"
          [name]="name()"
          [required]="required()"
          [attr.placeholder]="placeholder()"
          [attr.aria-invalid]="problem() ? 'true' : null"
          [attr.aria-describedby]="problem() ? errorId() : null"
        ></textarea>
      }
      @case ('select') {
        <select
          [id]="inputId()"
          [name]="name()"
          [required]="required()"
          [attr.aria-invalid]="problem() ? 'true' : null"
          [attr.aria-describedby]="problem() ? errorId() : null"
        >
          <option value="">{{ placeholder() ?? 'Choose' }}</option>
          @for (option of options(); track option) {
            <option [value]="option">{{ option }}</option>
          }
        </select>
      }
      @case ('checkbox') {
        <input
          type="checkbox"
          [id]="inputId()"
          [name]="name()"
          [required]="required()"
          [attr.aria-invalid]="problem() ? 'true' : null"
          [attr.aria-describedby]="problem() ? errorId() : null"
        />
        <label [for]="inputId()" [vitrantField]="'label'">{{ label() }}</label>
      }
      @default {
        <input
          [type]="kind() === 'tel' ? 'tel' : kind() === 'email' ? 'email' : 'text'"
          [id]="inputId()"
          [name]="name()"
          [required]="required()"
          [attr.placeholder]="placeholder()"
          [attr.autocomplete]="kind() === 'email' ? 'email' : null"
          [attr.aria-invalid]="problem() ? 'true' : null"
          [attr.aria-describedby]="problem() ? errorId() : null"
        />
      }
    }
    <app-field-error />
    }
  `,
  styles: `
    :host {
      display: block;
    }
    label {
      display: inline-block;
      margin-bottom: 0.25rem;
      font-weight: 600;
    }
    .mark {
      margin-inline-start: 0.25em;
    }
    input:not([type='checkbox']),
    textarea,
    select {
      display: block;
      box-sizing: border-box;
      width: 100%;
      padding: 0.5em 0.75em;
      border: 1px solid var(--site-line, #d9d0c3);
      border-radius: 0.375rem;
      font: inherit;
    }
    input[type='checkbox'] {
      margin-inline-end: 0.5em;
    }
    input[type='checkbox'] + label {
      font-weight: 400;
    }
  `,
})
export class FormField implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  protected readonly editing = computed(() => isEditing(this.context()))
  private readonly state = inject(FormIssuesState, { optional: true })
  protected readonly kind: Signal<FormFieldKind> = computed(() => optionProp(this.node(), 'kind', FORM_FIELD_KINDS, 'text'))
  protected readonly label: Signal<string> = computed(() => textProp(this.node(), 'label'))
  protected readonly repeated: Signal<boolean> = computed(() => {
    const repeats = this.node().props['_formRepeated']
    return Array.isArray(repeats) && repeats.length > 0
  })
  protected readonly name: Signal<string> = computed(() => (this.repeated() ? '' : textProp(this.node(), 'name')))
  protected readonly required: Signal<boolean> = computed(() => flagProp(this.node(), 'required'))
  protected readonly placeholder: Signal<string | null> = computed(() => textProp(this.node(), 'placeholder') || null)
  protected readonly options: Signal<readonly string[]> = computed(() => optionList(textProp(this.node(), 'options')))
  protected readonly inputId: Signal<string> = computed(() => `field-${this.context().occurrenceId}`)
  protected readonly errorId: Signal<string> = computed(() => fieldErrorId(this.context().occurrenceId))
  protected readonly problem: Signal<string | undefined> = computed(() => fieldIssueText(this.state?.byField() ?? {}, this.name()))
}
```

| Rule | Reason |
| --- | --- |
| Always add the hidden input named `website` and keep it out of the tab order. | It is the trap for bots. A filled value marks the submission as spam. |
| Never name a field `website`. | That name is reserved for the trap. |
| For a field without a name, draw nothing for a visitor, and a notice in edit mode. The sample above does not do this, so add it. | The API cannot take a value without a name. The id of the node is no name, because the API refuses it. |
| Never send in edit mode. | A click of the editor must not send a message. |
| Always show the `issues` next to their fields. | The API validates on the server. |

A form does not work in a static output. See [Forms](./core/delivery.md#forms) for destinations and limits.

### The head of a page

`injectVitrantPage()().head` is a `VitrantHead`: `title`, `htmlAttrs.lang`, `meta`, `link`, `script` (structured data). `VitrantHeadService.apply(head)` writes it into the document, removes the entries of the page before, and leaves your other tags alone. `clear()` removes all of them. Call `apply()` on every page, the error pages too. See [Search, files, redirects, and the head](#search-files-redirects-and-the-head) for the fields that it reads.

To verify rich content: view the page source. You find no `data-vitrant-` attribute, the `img` tags have `srcset`, and the `title` matches the entry.

## Templates, menus, settings, and collections

Read this when editors need a new kind of page, a menu, site settings, or a list of entries.

### Templates

A template says what an entry holds: its fields and the blocks at its top. A template is a `<name>.schema.json` or `<name>.schema.ts` file in the folder of the option `templates`. It needs no component.

| `kind` | Entry | Has a page address |
| --- | --- | --- |
| `page` | A page of the site | Yes |
| `data` | Content that lists use, such as an article | With `ownPage: true` |
| `menu` | A menu | No |
| `settings` | The settings of the site per language | No |
| `file` | A file with its own address (`FILE_KIND`) | Yes |

All options are in [Templates](./core/content-model.md#templates).

A template field is never typed on the page. The editor changes the title, the description, a date, and every other template field in the panel at the right side, while no block is selected. For a headline and a date on an article page, choose one way:

- The editor writes them once, in the panel: draw them from `context.entry.properties` in a block, which holds the draft values on the edit page. Give that template no block with a headline of its own.
- The editor types the headline on the page: use an inline field of a block, and require the block with `root.require`. The page title is then a second value for the browser tab, search results, and lists.

A page template:

```json file=src/app/templates/landing.schema.json
{
  "$schema": "../../../.vitrant/json-schema/template-schema.json",
  "name": "landing",
  "label": "Landing page",
  "description": "A page of the site with a hero at the top and blocks under it.",
  "schemaVersion": 1,
  "kind": "page",
  "titleField": "title",
  "fields": {
    "title": {
      "type": "text",
      "label": "Page title",
      "description": "Shown in the browser tab and as the link text in search results.",
      "example": "Mugs and bowls",
      "required": true,
      "max": 70,
      "semantics": {
        "role": "none"
      }
    },
    "description": {
      "type": "text",
      "label": "Summary",
      "description": "One or two sentences for search results and for the cards that link to this page.",
      "example": "Hand-thrown mugs and bowls from a small studio in Moosbach.",
      "multiline": true,
      "max": 160,
      "semantics": {
        "role": "summary"
      }
    },
    "ogTitle": {
      "type": "text",
      "label": "Title when shared",
      "description": "The title on a card when someone shares the page. Without it the page title applies.",
      "example": "Moosbach Pottery",
      "max": 70,
      "semantics": {
        "role": "none"
      }
    },
    "ogDescription": {
      "type": "text",
      "label": "Summary when shared",
      "description": "The text on a card when someone shares the page. Without it the summary applies.",
      "example": "Mugs, bowls, and courses.",
      "multiline": true,
      "max": 200,
      "semantics": {
        "role": "none"
      }
    },
    "ogImage": {
      "type": "asset",
      "label": "Picture when shared",
      "description": "The picture on a card when someone shares the page.",
      "accept": ["image"],
      "semantics": {
        "role": "media"
      }
    },
    "canonical": {
      "type": "text",
      "label": "Main address",
      "description": "The full address that search engines should treat as the main one. Leave it empty in most cases.",
      "example": "https://www.moosbach-pottery.example/mugs",
      "max": 300
    },
    "robots": {
      "type": "enum",
      "label": "Search engines",
      "description": "Whether search engines list the page and follow its links.",
      "options": ["index,follow", "noindex,follow", "index,nofollow", "noindex,nofollow"],
      "labels": {
        "index,follow": "List the page and follow its links",
        "noindex,follow": "Do not list the page",
        "index,nofollow": "List the page, do not follow its links",
        "noindex,nofollow": "Do not list the page, do not follow its links"
      },
      "default": "index,follow"
    },
    "structuredData": {
      "type": "text",
      "label": "Structured data",
      "description": "JSON-LD for search engines. Leave it empty unless a developer gave you a text to paste.",
      "example": "{\"@context\":\"https://schema.org\",\"@type\":\"LocalBusiness\"}",
      "multiline": true,
      "max": 4000
    }
  },
  "sections": [
    {
      "key": "page",
      "label": "Page",
      "fields": ["title", "description"]
    },
    {
      "key": "sharing",
      "label": "Sharing",
      "fields": ["ogTitle", "ogDescription", "ogImage"]
    },
    {
      "key": "search-engines",
      "label": "Search engines",
      "fields": ["canonical", "robots", "structuredData"],
      "advanced": true
    }
  ],
  "root": {
    "allow": [
      "hero",
      "table-of-contents",
      "heading",
      "text",
      "table",
      "article-list",
      "product",
      "product-row",
      "promo-tile",
      "form",
      "embed",
      "quarantine",
      "boom"
    ],
    "require": [
      {
        "type": "hero",
        "min": 1,
        "max": 1
      }
    ]
  },
  "translations": {
    "de": {
      "label": "Landingpage",
      "description": "Eine Seite mit einem Aufmacher oben und Blöcken darunter."
    }
  }
}
```

The names `title`, `description`, `ogTitle`, `ogDescription`, `ogImage`, `canonical`, `robots`, and `structuredData` are the head fields that the adapter reads. Add them to every template with a page. The `semantics.role` of a field tells the quality checks what the field means.

A data template with its own page:

```json file=src/app/templates/article.schema.json
{
  "$schema": "../../../.vitrant/json-schema/template-schema.json",
  "name": "article",
  "label": "Article",
  "description": "A note from the studio. The article list shows it with its date.",
  "schemaVersion": 1,
  "kind": "data",
  "ownPage": true,
  "titleField": "title",
  "fields": {
    "title": {
      "type": "text",
      "label": "Page title",
      "description": "Shown above the article and in lists.",
      "example": "Why we fire twice",
      "required": true,
      "max": 70,
      "semantics": {
        "role": "none"
      }
    },
    "publishedAt": {
      "type": "date",
      "label": "Date",
      "description": "The day the article is about. Lists sort by it.",
      "withTime": false,
      "required": true,
      "example": "2026-03-14"
    },
    "description": {
...
```

A file template, for downloads with their own address:

```ts file=src/app/templates/document.schema.ts
import { FILE_KIND, FILE_TEMPLATE_FIELDS, type TemplateSchema } from '@vitrant/angular/server'

const schema: TemplateSchema = {
  name: 'document',
  label: 'Document',
  description: 'A file with an address of its own, such as a price list. A visitor opens or saves it.',
  schemaVersion: 1,
  kind: FILE_KIND,
  titleField: 'title',
  fields: {
    title: {
      type: 'text',
      label: 'Document name',
      description: 'The name that editors see in the list of documents.',
      example: 'Glaze chart',
      required: true,
      max: 80,
      semantics: { role: 'none' },
    },
    ...FILE_TEMPLATE_FIELDS,
  },
  root: { allow: [] },
}

export default schema
```

Your page component draws every template with `*vitrantSnapshotView`. To draw a template differently, switch on `page().snapshot.properties` or the path in your page component, or put a block into the template for the part that differs.

### Menus

A menu is an entry of a `menu` template with a `key`. Your layout reads the menus by key. The menu template names the key values that your layout draws.

**Example only.** The key `primary`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

```json file=src/app/templates/site-header.schema.json
{
  "$schema": "../../../.vitrant/json-schema/template-schema.json",
  "name": "site-header",
  "label": "Header menu",
  "description": "The menu bar at the top of the site, with links, panels, a search field, and switches for language and country.",
  "schemaVersion": 1,
  "kind": "menu",
  "titleField": "title",
  "fields": {
    "title": {
      "type": "text",
      "label": "Menu name",
      "description": "The name that editors see in the list of menus.",
      "example": "Header",
      "required": true,
      "max": 60,
      "semantics": {
        "role": "none"
      }
    },
    "key": {
      "type": "text",
      "label": "Place",
      "description": "The place on the site that shows this menu, in lowercase letters. The site reads \"primary\".",
      "example": "primary",
      "required": true,
      "pattern": "^[a-z][a-z0-9-]*$",
      "patternMessage": "Use lowercase letters, digits, and dashes. Start with a letter."
    }
  },
  "root": {
    "allow": ["menu-panel", "search-field", "locale-switch", "country-switch"],
    "itemType": "menu-item",
    "min": 1,
    "max": 12,
    "addLabel": "Add to header"
  }
}
```

`injectVitrantMenus(locale?)` returns a signal of a record from key to menu snapshot. `locale` is a string or a signal. Without it the language of the page is used.

```ts
protected readonly menus = injectVitrantMenus(this.locale)
```

Draw a menu with the same view as a page: `<ng-container *vitrantSnapshotView="menu; route: route()" />`. The [layout sample](#the-layout) draws the keys `primary` and `footer`. `primary` and `footer` are examples. First read the menus that the site has and use their keys. Write the key into the description of the template.

| Case | Result |
| --- | --- |
| No menu with that key | `menus()['primary']` is `undefined`. Draw nothing. |
| A menu with no items | `menu.root` is empty. Hide the region. |
| The read fails | `{}` and one warning in the log. The page still draws. |
| On the site preview | The menus of the launch |
| On the edit page | The draft menu that the editor edits is drawn by the edit view, not by `injectVitrantMenus()` |

The server puts the menus into the transfer state, so the browser asks nothing on the first load. Later it reads `GET /_vitrant/menus`. See [Menus](./core/content-model.md#menus).

A menu block such as the panel of a header must show its children in edit mode:

```ts file=src/app/blocks/menu-panel.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'menu-panel',
  label: 'Menu panel',
  schemaVersion: 1,
  category: 'navigation',
  description: 'A button in the header that opens a panel with columns of links and promo tiles.',
  useWhen: 'Use it for a part of the site with many pages. For a single link use a menu item.',
  synonyms: ['mega menu', 'dropdown', 'flyout'],
  placeholder: 'Add columns to this panel.',
  fields: {
    label: {
      type: 'text',
      label: 'Button text',
      description: 'The words on the button that opens the panel.',
      example: 'Shop',
      inline: true,
      required: true,
      max: 30,
    },
  },
  slots: {
    content: { label: 'Panel content', allow: ['menu-column', 'promo-tile'], min: 1, max: 6, addLabel: 'Add to panel' },
  },
  titleField: 'label',
}

export default schema
```

File `src/app/blocks/menu-panel.ts`:

```ts
import { Component, computed, ElementRef, type InputSignal, inject, input, type Signal } from '@angular/core'
import { type BlockContext, type BlockInputs, VitrantField, VitrantSlotContainer, type ProjectedNode } from '@vitrant/angular'
import { AppSlot } from './lib/app-slot.ts'
import { MenuBar } from './lib/menu-bar.ts'
import { isEditing, textProp } from './lib/props.ts'

@Component({
  selector: 'div[appMenuPanel]',
  imports: [AppSlot, VitrantField, VitrantSlotContainer],
  host: {
    '(keydown.escape)': 'close(true)',
    '(focusout)': 'leave($event)',
    '(document:click)': 'outside($event)',
  },
  template: `
    @if (editing()) {
      <span class="opener"><span [vitrantField]="'label'">{{ label() }}</span></span>
    } @else {
      <button class="opener" type="button" [attr.aria-expanded]="shown()" [attr.aria-controls]="panelId()" (click)="bar.toggle(id())">
        {{ label() }}
      </button>
    }
    <div class="panel" [id]="panelId()" [hidden]="!shown()">
      <div class="content" [vitrantSlotContainer]="'content'">
        <ng-container *appSlot="'content'; annotated: true" />
      </div>
    </div>
  `,
})
export class MenuPanel implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  protected readonly bar = inject(MenuBar)
  private readonly host = inject<ElementRef<HTMLElement>>(ElementRef)
  protected readonly label: Signal<string> = computed(() => textProp(this.node(), 'label'))
  protected readonly id: Signal<string> = computed(() => this.context().occurrenceId)
  protected readonly panelId: Signal<string> = computed(() => `panel-${this.context().occurrenceId}`)
  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly shown: Signal<boolean> = computed(() => this.editing() || this.bar.open() === this.id())

  protected close(returnFocus: boolean): void {
    this.bar.close(this.id())
    if (returnFocus) {
      this.host.nativeElement.querySelector('button')?.focus()
    }
  }

  protected leave(event: FocusEvent): void {
    const next = event.relatedTarget
    if (next instanceof Node && !this.host.nativeElement.contains(next)) {
      this.close(false)
    }
  }

  protected outside(event: Event): void {
    if (event.target instanceof Node && !this.host.nativeElement.contains(event.target)) {
      this.close(false)
    }
  }
}
```

The opener of a panel needs two markups, because its label is inline and a typed space presses a `<button>`. Style the class `opener` for both.

### Site settings

Settings are one entry per language of the template kind `settings`. Editors change it in the site settings, section **Name, logo and contact**, and choose **Publish settings**. Everything in it is public.

File `src/app/templates/site-settings.schema.json`:

```json
{
  "$schema": "../../../.vitrant/json-schema/template-schema.json",
  "name": "site-settings",
  "label": "Site settings",
  "description": "Values of the whole website. Everything here is public.",
  "schemaVersion": 1,
  "kind": "settings",
  "fields": {
    "siteName": {
      "type": "text",
      "max": 40,
      "label": "Name on your website",
      "description": "Shown in the header and in the title of the error pages."
    },
    "logo": {
      "type": "asset",
      "accept": ["image"],
      "label": "Logo",
      "description": "Shown in the header in place of the name."
    },
    "footerNote": {
      "type": "text",
      "max": 160,
      "label": "Footer note",
      "description": "One line at the end of every page."
    },
    "contact": {
      "type": "link",
      "kinds": ["internal", "external"],
      "label": "Contact link",
      "description": "The target of the contact link in the footer."
    },
    "contactLabel": {
      "type": "text",
      "max": 40,
      "label": "Contact link label",
      "description": "The words of the contact link. Without words, the footer shows no link."
    }
  },
  "root": {
    "allow": []
  }
}
```

`injectVitrantSettings(locale?)` returns a signal of the published values by field name. Skip keys that start with `_`: they hold the resolved links and files.

```ts
private readonly settings = injectVitrantSettings(this.locale)
protected readonly footerNote = computed(() => this.settings()['footerNote'])
```

| Need | Function of `@vitrant/angular/router` |
| --- | --- |
| The address of an asset field | `vitrantSettingsAssetUrl(settings(), settings()['logo'])`, `string` or `undefined` |
| The target of a link field | `vitrantSettingsLink(settings(), settings()['contact'])`, `{ href, external }` or `undefined` |

**Site Design** exists only on the theme library. Declare no `design` option and no `site-design` field: `ng build` stops for the option, and Vitrant refuses the field with 422. Your project owns the design.

A path from `vitrantSettingsLink()` is a path inside the site. Add the base path in a plain anchor. On a failed read the signal holds `{}`, so every setting needs a default. On the edit page the signal holds the draft values of the admin.

See [Frontend settings](./core/content-model.md#frontend-settings).

### Header and footer

Read this when you build the header or the footer of the site. [Header and footer](./core/content-model.md#header-and-footer) holds the parts and the rules that do not depend on the framework.

| Part | Where it is in this file |
| --- | --- |
| The header, the main region, and the footer in one component | [The layout](#the-layout) |
| The template of the header menu | [Menus](#menus) |
| Reading a menu by key, and drawing it | `injectVitrantMenus()` in [Menus](#menus) |
| The name, the logo, the contact link, and the footer line | [Site settings](#site-settings) |
| The header and the footer on the edit page | [The edit frame](#the-edit-frame) |

The [layout sample](#the-layout) draws both menus. It reads the header menu and the footer menu with `injectVitrantMenus()` and draws each with `*vitrantSnapshotView`, in a `nav` inside the `header` element and the `footer` element. It hides a region when its menu has no items. On the edit page the edit frame passes the draft menu to the region of its key, so the editor edits the footer menu as the footer.

The footer menu uses the generic menu template. Its key is `footer`. The same template serves any key that the layout draws.

**Example only.** The key `footer`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

```json file=src/app/templates/menu.schema.json
{
  "$schema": "../../../.vitrant/json-schema/template-schema.json",
  "name": "menu",
  "label": "Menu",
  "description": "A list of links, such as the footer.",
  "schemaVersion": 1,
  "kind": "menu",
  "titleField": "title",
  "fields": {
    "title": {
      "type": "text",
      "label": "Menu name",
      "description": "The name that editors see in the list of menus.",
      "example": "Footer",
      "required": true,
      "max": 60,
      "semantics": {
        "role": "none"
      }
    },
    "key": {
      "type": "text",
      "label": "Place",
      "description": "The place on the site that shows this menu, in lowercase letters. The site reads \"footer\".",
      "example": "footer",
      "required": true,
      "pattern": "^[a-z][a-z0-9-]*$",
      "patternMessage": "Use lowercase letters, digits, and dashes. Start with a letter."
    }
  },
  "root": {
    "itemType": "menu-item",
    "min": 1,
    "max": 40,
    "addLabel": "Add link"
  }
}
```

- Always read the keys of the menus that the site has. When the site names a footer menu otherwise, change the key in the layout and in `MENU_KEYS` of [the edit frame](#the-edit-frame).
- A menu whose key is not in `MENU_KEYS` is edited in the main region.
- Never write a name, a link, or a footer line into the component. Read them from the [site settings](#site-settings).

### Collections and listings

A `query` field asks for a list of entries. Publish runs the query and stores the items in the page, so a visitor's request runs no query.

```ts file=src/app/blocks/article-list.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'article-list',
  label: 'Article list',
  schemaVersion: 1,
  category: 'listing',
  description: 'A list of the newest articles. The editor picks how many to show and can pin articles to the top.',
  useWhen: 'Use it on a page that leads to the articles, such as the home page.',
  synonyms: ['news', 'blog list', 'latest posts'],
  placeholder: 'Choose which articles this list shows.',
  fields: {
    title: {
      type: 'text',
      label: 'List title',
      description: 'A short line above the list.',
      example: 'Notes from the studio',
      inline: true,
      max: 80,
      semantics: { role: 'caption' },
    },
    emptyText: {
      type: 'text',
      label: 'Text for an empty list',
      description: 'Shown when no article matches. Without it the block shows only its title.',
      example: 'No articles yet.',
      max: 120,
    },
    query: {
      type: 'query',
      label: 'Articles',
      description: 'Which articles the list shows, in which order, and how many.',
      maxLimit: 20,
      fixed: { filters: { templates: ['article'] } },
      required: true,
    },
  },
}

export default schema
```

The value in `props` after publish is `{ query, items }`. Each item is `{ entryId, locale, kind, template, path?, version, properties, draft? }`. A query that publish did not run yet has no `items`, so read it with a check.

```ts file=src/app/blocks/lib/listing.ts
import type { ListingItem } from '@vitrant/angular'

/**
 * Reads the items of a listing field. A query that publish has not run yet, a missing value, and anything else read as no items.
 */
export function listingItemsOf(value: unknown): readonly ListingItem[] {
  if (typeof value !== 'object' || value === null || !Array.isArray((value as { items?: unknown }).items)) {
    return []
  }
  return (value as { items: readonly unknown[] }).items.filter(
    (item): item is ListingItem =>
      typeof item === 'object' &&
      item !== null &&
      typeof (item as ListingItem).entryId === 'string' &&
      typeof (item as ListingItem).properties === 'object',
  )
}

/**
 * Reads a property of a listed entry as text.
 */
export function itemText(item: ListingItem, key: string): string {
  const value = item.properties[key]
  return typeof value === 'string' ? value : ''
}
```

```ts file=src/app/blocks/article-list.ts
import { Component, computed, type InputSignal, input, type Signal } from '@angular/core'
import type { ListingItem, ResolvedLink } from '@vitrant/angular'
import { type BlockContext, type BlockInputs, type ProjectedNode, VitrantField } from '@vitrant/angular'
import { blockCopy } from './lib/copy.ts'
import { itemText, listingItemsOf } from './lib/listing.ts'
import { isEditing, showsDraft, textProp } from './lib/props.ts'
import { dateTagOf, type PublishedDate, publishedDateOf } from './lib/published-date.ts'
import { injectSiteCountry, SiteLink } from './lib/site-link.ts'

interface Card {
  readonly id: string
  readonly title: string
  readonly summary: string
  readonly date: PublishedDate | undefined
  readonly link: ResolvedLink | undefined
  readonly draft: boolean
}

/**
 * Reads the address a listing item carries. An item holds its address in `path`, so a card links to an entry that no link of the page names.
 */
function addressOf(item: ListingItem): ResolvedLink | undefined {
  return item.path === undefined ? undefined : { href: item.path, external: false }
}

@Component({
  selector: 'section[appArticleList]',
  imports: [VitrantField, SiteLink],
  template: `
    @if (title() || editing()) {
      <h2 [vitrantField]="'title'">{{ title() }}</h2>
    }
    @if (cards().length > 0) {
      <ul>
        @for (card of cards(); track card.id) {
          <li>
            <article>
              @if (card.date; as date) {
                <time [attr.datetime]="date.iso">{{ date.text }}</time>
              }
              <h3>
                @if (card.link; as link) {
                  <app-site-link [href]="link.href" [external]="link.external" variant="tile">{{ card.title }}</app-site-link>
                } @else {
                  {{ card.title }}
                }
                @if (card.draft) {
                  <span class="draft">{{ copy().draft }}</span>
                }
              </h3>
              @if (card.summary) {
                <p>{{ card.summary }}</p>
              }
            </article>
          </li>
        }
      </ul>
    } @else if (emptyText()) {
      <p class="empty">{{ emptyText() }}</p>
    }
  `,
  ...
})
export class ArticleList implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  private readonly country = injectSiteCountry()
  protected readonly copy = computed(() => blockCopy(this.context().locale))
  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly title: Signal<string> = computed(() => textProp(this.node(), 'title'))
  protected readonly emptyText: Signal<string> = computed(() => textProp(this.node(), 'emptyText'))
  protected readonly cards: Signal<readonly Card[]> = computed(() => {
    const context = this.context()
    return listingItemsOf(this.node().props['query']).map((item) => this.cardOf(item, context))
  })

  private cardOf(item: ListingItem, context: BlockContext): Card {
    return {
      id: item.entryId,
      title: itemText(item, 'title'),
      summary: itemText(item, 'description'),
      date: publishedDateOf(item.properties['publishedAt'], dateTagOf(this.country, context.locale)),
      link: context.resolveLink({ kind: 'internal', entryId: item.entryId }) ?? addressOf(item),
      draft: item.draft === true && showsDraft(context),
    }
  }
}
```

In your project, make `emptyText` inline: add `inline: true` and `[vitrantField]="'emptyText'"` on the paragraph, and in edit mode draw the paragraph also while the list has items.

| Case | Result |
| --- | --- |
| No match | `items` is empty. Show your empty text. |
| An item without a page | No `path`. Draw no link. |
| A preview with a draft item | `draft: true`. Mark it only outside production. |
| A new article is published | Vitrant refreshes the pages whose lists show it. A prerendered page shows the change after the next build. See [Collections, listings, and references](./core/content-model.md#collections-listings-and-references). |

To let editors browse and sort entries in the admin, declare `collections` in the vitrant options. Each collection names `key`, `label`, `templates`, and optionally `defaultSort` and `columns`.

### References

A reference node places a shared piece of content on a page. The adapter draws its content itself: you write no component for it. In edit mode it sits in `<vitrant-edit-box>`, and an unresolved reference shows a placeholder.

A `reference` field of your own block points to one entry. On a published page its value is a listing item (`properties`, `path`), or `null` when the target is not published or not shown for the country. In edit mode the value can still be `{ entryId }`. Always test it:

```ts
import { isListingItem, type ListingItem } from '@vitrant/angular'

export function referencedItem(value: unknown): ListingItem | undefined {
  return isListingItem(value) ? value : undefined
}
```

Link to the entry with its `path`. Draw no link without one.

To verify templates and menus: push the manifest (`ng serve` does it), create an entry of the template in the admin, publish it, and open its address.

## Languages and countries

Read this when the site has more than one language or country.

The build reads the languages, the default language, the prefix rule, and the countries from the site record, unless you name them in options or variables. The values are written into the build. The server uses them until a variable changes them. After you add a language to the site, build again or set `VITRANT_LOCALES`.

When the API is not reachable during a build, the build prints a warning and uses English alone. The build does not stop, and that build serves English alone. English alone is a built-in last resort of the package, not a default to keep.

- A production build must read the languages of the site from the API, or name them with `VITRANT_LOCALES`, `VITRANT_DEFAULT_LOCALE`, `VITRANT_LOCALE_PREFIX`, and `VITRANT_COUNTRIES`.
- Read the build log before you deploy. `The languages of site "<id>" come from the site: ...` is correct. `Until then this run serves English alone.` is not.
- A CI that has no API names these variables with the values of the site.

English (`en`) and German (`de`) in the table are examples.

| `localePrefix` | Default language | Other language |
| --- | --- | --- |
| `always` | `/en/about` | `/de/ueber` |
| `non-default` | `/about` | `/de/ueber` |
| `never` | `/about` | One language per origin |

With `localeParameter` set, the address is `/about?lang=de`. Rules: [Languages](./core/delivery.md#languages).

Your code needs the language in three places:

| Place | Source |
| --- | --- |
| A block | `context().locale` |
| The page and the layout | `page().snapshot.locale`, or your `injectPageLocale()` on error pages |
| Menus and settings | `injectVitrantMenus(locale)`, `injectVitrantSettings(locale)` |

The language of the document comes from `head.htmlAttrs.lang`, which `VitrantHeadService` writes. Keep a static `lang` in `index.html` for the first byte only, with the default language of the site.

### Language switch

`injectVitrantLanguageVersions()` returns the other versions of the current page as `{ locale, href }`. A language with no version has no entry. Then use a link that the editor chose, or hide the language.

The entries of the switch are items that an editor adds, one for each language of the site. The values in the two schemas, such as `DE`, `Deutsch`, and `de`, are examples.

```ts file=src/app/blocks/locale-switch.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'locale-switch',
  label: 'Language switch',
  schemaVersion: 1,
  category: 'navigation',
  description: 'Links to the same page in the other languages of the site.',
  useWhen: 'Use it in the header of a site with more than one language.',
  synonyms: ['languages', 'translate'],
  placeholder: 'Add the languages of the site.',
  fields: {
    label: {
      type: 'text',
      label: 'Label',
      description: 'Read by a screen reader. It is not drawn.',
      example: 'Language',
      max: 40,
    },
  },
  slots: {
    locales: { label: 'Languages', itemType: 'locale-link', min: 1, max: 12, addLabel: 'Add language' },
  },
}

export default schema
```

```ts file=src/app/blocks/locale-switch.ts
import { Component, computed, type InputSignal, input, type Signal } from '@angular/core'
import { type BlockContext, type BlockInputs, type ProjectedNode, VitrantSlotContainer } from '@vitrant/angular'
import { AppSlot } from './lib/app-slot.ts'
import { blockCopy } from './lib/copy.ts'
import { textProp } from './lib/props.ts'

@Component({
  selector: 'nav[appLocaleSwitch]',
  imports: [AppSlot, VitrantSlotContainer],
  host: { '[attr.aria-label]': 'label()' },
  template: `
    <ul [vitrantSlotContainer]="'locales'">
      <ng-container *appSlot="'locales'; annotated: true" />
    </ul>
  `,
  ...
})
export class LocaleSwitch implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  protected readonly label: Signal<string> = computed(
    () => textProp(this.node(), 'label') || blockCopy(this.context().locale).currentLanguage,
  )
}
```

```ts file=src/app/blocks/locale-link.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'locale-link',
  label: 'Language link',
  schemaVersion: 1,
  internal: true,
  description: 'One language in the language switch.',
  fields: {
    code: {
      type: 'text',
      label: 'Short name',
      description: 'The two letters shown on the link.',
      example: 'DE',
      inline: true,
      required: true,
      max: 6,
    },
    language: {
      type: 'text',
      label: 'Language',
      description: 'The name of the language, written in that language.',
      example: 'Deutsch',
      required: true,
      max: 40,
    },
    locale: {
      type: 'text',
      label: 'Language tag',
      description: 'The tag of the language, such as "de" or "en".',
      example: 'de',
      required: true,
      pattern: '^[a-z]{2,3}(-[a-z0-9]{2,8})*$',
      patternMessage: 'Use a lowercase language tag, such as "de" or "en".',
    },
    link: {
      type: 'link',
      label: 'Page to open',
      description: 'The page the link opens when the current page has no version in this language.',
      kinds: ['internal'],
    },
  },
  titleField: 'language',
}

export default schema
```

```ts file=src/app/blocks/locale-link.ts
import { Component, computed, type InputSignal, input, type Signal } from '@angular/core'
import { type BlockContext, type BlockInputs, injectVitrantLanguageVersions, type ProjectedNode, VitrantField } from '@vitrant/angular'
import { blockCopy } from './lib/copy.ts'
import { isEditing, textProp } from './lib/props.ts'
import { SiteLink } from './lib/site-link.ts'

type Place = 'current' | 'link' | 'unavailable'

@Component({
  selector: 'li[appLocaleLink]',
  imports: [VitrantField, SiteLink],
  host: { '[hidden]': "place() === 'unavailable' && !editing()" },
  template: `
    @if (place() === 'link') {
      <app-site-link [href]="href() ?? ''" [includesBase]="true">
        <span [vitrantField]="'code'" [attr.lang]="locale()" [attr.title]="language()">{{ code() }}</span>
      </app-site-link>
    } @else {
      <span
        [vitrantField]="'code'"
        [class.unavailable]="place() === 'unavailable'"
        [attr.lang]="locale()"
        [attr.title]="place() === 'current' ? language() : copy().unavailableHere"
        [attr.aria-current]="place() === 'current' ? 'true' : null"
        >{{ code() }}</span
      >
    }
  `,
  ...
})
export class LocaleLink implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  private readonly versions = injectVitrantLanguageVersions()
  protected readonly copy = computed(() => blockCopy(this.context().locale))
  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly code: Signal<string> = computed(() => textProp(this.node(), 'code'))
  protected readonly language: Signal<string> = computed(() => textProp(this.node(), 'language'))
  protected readonly locale: Signal<string> = computed(() => textProp(this.node(), 'locale'))
  protected readonly href: Signal<string | undefined> = computed(() => {
    const found = this.versions().find((version) => version.locale === this.locale())
    if (found !== undefined) {
      return found.href
    }
    const ref = this.node().props['link']
    return typeof ref === 'object' && ref !== null
      ? this.context().resolveLink(ref as Parameters<BlockContext['resolveLink']>[0])?.href
      : undefined
  })
  protected readonly place: Signal<Place> = computed(() => {
    if (this.locale() === this.context().locale) {
      return 'current'
    }
    return this.href() === undefined ? 'unavailable' : 'link'
  })
}
```

An `href` of a version already carries the base path.

### Countries

A site can serve countries below a path or on a domain of their own. `injectVitrantCountryVersions()` returns `{ country, locale, href }` for each country that has the page. `href` can be an absolute address of another domain: draw it as a plain anchor then.

```ts file=src/app/blocks/country-link.ts
import { Component, computed, type InputSignal, input, type Signal } from '@angular/core'
import { type BlockContext, type BlockInputs, injectVitrantCountryVersions, type ProjectedNode, VitrantField } from '@vitrant/angular'
import { blockCopy } from './lib/copy.ts'
import { isCurrentLink } from './lib/current-link.ts'
import { isEditing, textProp } from './lib/props.ts'
import { SiteLink } from './lib/site-link.ts'

type Place = 'current' | 'link' | 'unavailable'

@Component({
  selector: 'li[appCountryLink]',
  imports: [VitrantField, SiteLink],
  host: { '[hidden]': "place() === 'unavailable' && !editing()" },
  template: `
    @if (place() === 'link') {
      <app-site-link [href]="href() ?? ''" [includesBase]="true" [external]="external()">
        <span [vitrantField]="'code'" [attr.title]="name()">{{ code() }}</span>
      </app-site-link>
    } @else {
      <span
        [vitrantField]="'code'"
        [class.unavailable]="place() === 'unavailable'"
        [attr.title]="place() === 'current' ? name() : copy().unavailableHere"
        [attr.aria-current]="place() === 'current' ? 'true' : null"
        >{{ code() }}</span
      >
    }
  `,
  ...
})
export class CountryLink implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  private readonly versions = injectVitrantCountryVersions()
  protected readonly copy = computed(() => blockCopy(this.context().locale))
  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly code: Signal<string> = computed(() => textProp(this.node(), 'code'))
  protected readonly name: Signal<string> = computed(() => textProp(this.node(), 'name'))
  protected readonly href: Signal<string | undefined> = computed(
    () => this.versions().find((version) => version.country === textProp(this.node(), 'country'))?.href,
  )
  protected readonly external: Signal<boolean> = computed(() => !(this.href() ?? '/').startsWith('/'))
  protected readonly place: Signal<Place> = computed(() => {
    const href = this.href()
    if (href === undefined) {
      return 'unavailable'
    }
    return isCurrentLink(this.context().route, href, this.external()) ? 'current' : 'link'
  })
}
```

A deployment that serves the domain of one country sets the option `country` or `VITRANT_COUNTRY`. The build stops when the country is not listed or has no domain. A build without it serves the address of the site and the countries below paths. See [Countries](./core/delivery.md#countries).

Format dates, numbers, and currencies by the language and country of the page, with `Intl`.

To verify: open the page in each language. The address, the `lang` of the document, the menus, and the alternate links match the language.

## Previews

Read this when editors check a draft or a launch on the site, or when a preview does not work.

| Preview | Address | Shows |
| --- | --- | --- |
| Edit page | `/_vitrant/edit`, framed by the admin | The draft being edited |
| Draft in a frame | Any page address, framed, with the preview cookie | The draft of that page, rendered at `/_vitrant/live/<path>` |
| Entry preview | `/_vitrant/preview/<entry>` | The draft of one entry |
| Site preview | `/_vitrant/site-preview/**` | The whole site as it will be after a launch |

The admin creates the preview links. The link first calls `GET /_vitrant/preview?token=...&to=...`, which sets the `vitrant_preview` cookie and redirects. `GET /_vitrant/leave-preview?to=...` removes it. All preview answers are `no-store`. See [Previews and the preview notice](./core/editing.md#previews-and-the-preview-notice).

### The preview notice

You must show a notice on a preview, or a person can think that a draft is live. `injectVitrantPreviewState()` returns a signal:

| Field | Meaning |
| --- | --- |
| `isPreview` | The page shows a draft or a launch |
| `leaveUrl` | The address that ends the preview |
| `issues` | Why the draft could not render. `describeDraftIssues(issues)` makes one sentence. |
| `launch` | `{ name, changes }` of a site preview |
| `sitePreview` | The page is part of a site preview |
| `viewedAs` | The visitor that the person chose, a label |

The leave link must be a plain anchor: the server route removes the cookie, and a router link does not reach it.

Put the notice text in the same column as the page content, with the maximum width and the side padding of your page container. Only the background uses the full width. Without this, the text starts at the screen edge and the page content starts further in.

```ts file=src/app/components/preview-notice.ts
import { Component, computed, type InputSignal, inject, input, type Signal } from '@angular/core'
import { describeDraftIssues, VITRANT_PAGE_STATE } from '@vitrant/angular'
import { injectVitrantPreviewState, type NotFoundPlace } from '@vitrant/angular/router'
import { siteCopy } from '../copy/site-copy.ts'
import { injectPageLocale } from './page-locale.ts'
import { noticeSentencesOf } from './preview-notice-text.ts'

/**
 * The notice above a page that shows a draft or a launch. The leave link is a plain anchor: the leave route has to drop the cookie.
 */
@Component({
  selector: 'app-preview-notice',
  template: `
    @if (shown()) {
      <aside class="notice" [attr.aria-label]="copy().noticeLabel">
        <p class="sentences">{{ sentences().join(' ') }}</p>
        @if (problem(); as text) {
          <p class="problem">{{ text }}</p>
        }
        <a class="leave" [href]="leaveUrl()">{{ copy().leavePreview }}</a>
      </aside>
    }
  `,
  ...
})
export class PreviewNotice {
  readonly place: InputSignal<NotFoundPlace | undefined> = input<NotFoundPlace | undefined>(undefined)
  readonly language: InputSignal<string> = input('')

  private readonly page = inject(VITRANT_PAGE_STATE)
  private readonly state = injectVitrantPreviewState()

  private readonly locale = injectPageLocale(this.language)
  protected readonly copy = computed(() => siteCopy(this.locale()))
  protected readonly shown: Signal<boolean> = computed(() => {
    const state = this.state()
    return this.page() === undefined ? this.place() === 'site-preview' || this.place() === 'entry-preview' : state.isPreview
  })
  protected readonly sentences: Signal<readonly string[]> = computed(() => {
    const state = this.state()
    const page = this.page()
    return noticeSentencesOf(
      {
        sitePreview: page === undefined ? this.place() === 'site-preview' : state.sitePreview,
        launch: state.launch,
        found: page?.status === 'page',
        viewedAs: state.viewedAs,
      },
      this.copy(),
    )
  })
  protected readonly problem: Signal<string> = computed(() => {
    const issues = this.state().issues
    return issues.length === 0 ? '' : describeDraftIssues(issues)
  })
  protected readonly leaveUrl: Signal<string> = computed(() => this.state().leaveUrl)
}
```

```ts file=src/app/components/preview-notice-text.ts
import type { SiteCopy } from '../copy/site-copy.ts'

export interface NoticeFacts {
  readonly sitePreview: boolean
  readonly launch: { readonly name: string; readonly changes: boolean } | undefined
  readonly found: boolean
  readonly viewedAs?: string | undefined
}

/**
 * Chooses the sentences of the preview notice. A launch gives its name and one of four sentences from `changes` and from whether a page is
 * at the address. A preview without a launch says it shows a draft, or, in a site preview, that no launch is known. A preview for a visitor adds who that is.
 */
export function noticeSentencesOf(facts: NoticeFacts, copy: SiteCopy): readonly string[] {
  const sentences = launchSentencesOf(facts, copy)
  return facts.viewedAs === undefined ? sentences : [...sentences, copy.noticeViewedAs(facts.viewedAs)]
}

function launchSentencesOf(facts: NoticeFacts, copy: SiteCopy): readonly string[] {
  const { launch, found, sitePreview } = facts
  if (launch === undefined) {
    if (sitePreview) {
      return found ? [copy.noticeLaunch(copy.unnamedLaunch)] : [copy.noticeLaunch(copy.unnamedLaunch), copy.noticeNoPage]
    }
    return [copy.noticeDraft]
  }
  const opening = copy.noticeLaunch(launch.name)
  if (found) {
    return [opening, launch.changes ? copy.noticeChanges : copy.noticeUnchanged]
  }
  return [opening, launch.changes ? copy.noticeFreed : copy.noticeNoPage]
}
```

On an error page of a preview there is no page state. The notice then uses the `place` input of the not-found component.

### A preview that ended

A preview link can end. Your `previewEnded` component draws it. `injectVitrantPreviewEnd()` returns the reason:

| Value | Status | Meaning |
| --- | --- | --- |
| `launch-closed` | 410 | The launch went live or was cancelled |
| `preview-ended` | 403 | The link expired, was withdrawn, or the person who shared it is not active |

File `src/app/vitrant/preview-ended.ts`:

```ts
import { Component, computed, effect, inject, type Signal } from '@angular/core'
import { VitrantHeadService } from '@vitrant/angular'
import { injectVitrantConfig, injectVitrantPreviewEnd, injectVitrantSettings } from '@vitrant/angular/router'
import { leavePreviewUrl } from '@vitrant/angular'
import { errorHeadOf } from '../components/error-head.ts'
import { injectPageLocale } from '../components/page-locale.ts'
import { previewEndTextOf } from '../components/preview-end-text.ts'
import { SiteLayout } from '../components/site-layout.ts'
import { siteNameOf } from '../components/site-name.ts'
import { siteCopy } from '../copy/site-copy.ts'

/**
 * The page of a preview that ended. The code says why: the launch is over, or the link no longer works. The leave link drops the cookie and
 * opens the live site.
 */
@Component({
  selector: 'app-preview-ended',
  imports: [SiteLayout],
  template: `
    <app-site-layout [withMenus]="false">
      <section class="site-message">
        <h1>{{ title() }}</h1>
        <p>{{ text() }}</p>
        <a class="site-action" [href]="liveSite()">{{ copy().openLiveSite }}</a>
      </section>
    </app-site-layout>
  `,
})
export class PreviewEnded {
  private readonly config = injectVitrantConfig()
  private readonly end = injectVitrantPreviewEnd()
  private readonly locale: Signal<string> = injectPageLocale()
  protected readonly copy = computed(() => siteCopy(this.locale()))
  private readonly settings = injectVitrantSettings(this.locale)
  private readonly words = computed(() => previewEndTextOf(this.end(), this.copy()))
  protected readonly title: Signal<string> = computed(() => this.words().title)
  protected readonly text: Signal<string> = computed(() => this.words().text)
  protected readonly liveSite: Signal<string> = computed(() => leavePreviewUrl(this.config.basePath, '/'))

  constructor() {
    const head = inject(VitrantHeadService)
    effect(() => head.apply(errorHeadOf({ title: this.title(), siteName: siteNameOf(this.settings()), locale: this.locale() })))
  }
}
```

```ts file=src/app/components/preview-end-text.ts
import type { VitrantPreviewEnd } from '@vitrant/angular'
import type { SiteCopy } from '../copy/site-copy.ts'

/**
 * Chooses the title and the sentence of the page of a preview that ended. The launch that closed has its own words. Every other end
 * (a link that ended or was withdrawn, a rejected token, a person who is no longer active) reads as a link that does not work.
 */
export function previewEndTextOf(code: VitrantPreviewEnd | undefined, copy: SiteCopy): { readonly title: string; readonly text: string } {
  return code === 'launch-closed'
    ? { title: copy.launchClosedTitle, text: copy.launchClosedText }
    : { title: copy.previewEndedTitle, text: copy.previewEndedText }
}
```

`leavePreviewUrl(basePath, '/')` of `@vitrant/angular` builds the link that ends the preview and opens the live site.

### View as

An editor can look at a preview as a visitor of an audience or an experiment part. The page is then decided for that visitor, and `viewedAs` holds a label. Show it in your notice. Your blocks read the parts from `context().experiments` as on the live site. See [View as](./core/editing.md#view-as).

### The site preview

On a page of the site preview, every address of the site needs the prefix of the preview. `injectVitrantAddress()` returns a function that adds it, and returns the address unchanged elsewhere. Your link component calls it, see [Links of your site](#links-of-your-site). See [The site preview](./core/editing.md#the-site-preview).

To verify: in the admin, open **Preview** for a draft, check the notice and the draft, then use the leave link. The published page shows.

## Search, files, redirects, and the head

Read this when you add a search, offer file downloads, or care about redirects, the sitemap, and meta tags.

### Search

Turn the search on in the vitrant options. Add `search` only for a site with search. `mode` and `resultsPath` must equal **Mode** and **Results path** under **Site search** in the site settings, so read them there first. `/search` is an example.

```json
{ "search": { "mode": "published", "resultsPath": "/search" } }
```

| `mode` | Meaning |
| --- | --- |
| `off` | No search. Default. |
| `published` | The index of published pages |
| `server` | The search driver of Vitrant |

`resultsPath` is the path of your results page. The server answers `GET /_vitrant/search?q=&locale=&limit=`. In a block or a component, call `injectVitrantSearch(locale?)`:

| Member | Type | Meaning |
| --- | --- | --- |
| `answer` | `Signal<SiteSearchAnswer \| undefined>` | `{ available: true, mode, query, hits }` or `{ available: false, mode, reason, hits }` |
| `pending`, `failed` | `Signal<boolean>` | A request runs. The last one failed. |
| `resultsPath` | `Signal<string \| undefined>` | The results page |
| `hrefOf(hit)` | function | The address of a hit with the base path |
| `run(text, limit?)` | `Promise<void>` | Runs a search. The latest call wins. It never throws. |

A hit is `{ path, title, summary?, score }`.

Set `searchable: false` on each text of a search block, as the schema below does. Else the search page is a hit for the words of its own hint. A new manifest does not build the index again: after you change `searchable`, change one page in each language and publish it.

The results page reads `?q=` from the address and hands it to the block. The sample shares the words through a token of your project, which the page component sets ([page sample](#the-page-component)).

```ts file=src/app/blocks/lib/site-search.ts
import { InjectionToken, signal, type WritableSignal } from '@angular/core'
import { injectVitrantSearch, type VitrantSearch } from '@vitrant/angular/router'

export const SITE_SEARCH_QUERY: InjectionToken<WritableSignal<string>> = new InjectionToken<WritableSignal<string>>('site-search-query', {
  providedIn: 'root',
  factory: () => signal(''),
})

export interface SiteSearch {
  readonly search: VitrantSearch
}

/**
 * Returns the site search for a block. It stands on `injectVitrantSearch()`, so a block asks the route `/_vitrant/search` through the adapter
 * and holds no request of its own.
 */
export function injectSiteSearch(): SiteSearch {
  return { search: injectVitrantSearch() }
}
```

File `src/app/blocks/search.schema.ts`:

```ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'search',
  label: 'Search',
  schemaVersion: 1,
  category: 'navigation',
  description: 'A search box with the list of results under it. It searches the published pages of the site.',
  useWhen: 'Use it once on the search page. For a box in the header use the search field.',
  synonyms: ['find', 'results'],
  fields: {
    label: {
      type: 'text',
      label: 'Label',
      description: 'The words above the box.',
      example: 'Search the site',
      inline: true,
      searchable: false,
      max: 60,
    },
    placeholder: {
      type: 'text',
      label: 'Hint',
      description: 'A grey example inside the empty box.',
      example: 'mug, course, glaze',
      searchable: false,
      max: 60,
    },
    buttonLabel: {
      type: 'text',
      label: 'Button text',
      description: 'The words on the button. Without them the button says "Search".',
      example: 'Search',
      inline: true,
      searchable: false,
      max: 30,
    },
    emptyText: {
      type: 'text',
      label: 'Text for no result',
      description: 'Shown when nothing matches. Without it a standard sentence shows.',
      example: 'We found nothing. Try another word.',
      inline: true,
      searchable: false,
      max: 120,
    },
  },
}

export default schema
```

File `src/app/blocks/search.ts`:

```ts
import { afterRenderEffect, Component, computed, type InputSignal, inject, input, type Signal, untracked } from '@angular/core'
import { type BlockContext, type BlockInputs, VitrantField, type ProjectedNode } from '@vitrant/angular'
import { blockCopy } from './lib/copy.ts'
import { isEditing, textProp } from './lib/props.ts'
import { SiteLink } from './lib/site-link.ts'
import { injectSiteSearch, SITE_SEARCH_QUERY } from './lib/site-search.ts'

@Component({
  selector: 'div[appSearch]',
  imports: [VitrantField, SiteLink],
  template: `
    <form role="search" (submit)="ask($event, box.value)">
      <label [for]="boxId()" [vitrantField]="'label'">{{ label() }}</label>
      <div class="row">
        <input #box type="search" name="q" autocomplete="off" [id]="boxId()" [value]="query()" [attr.placeholder]="placeholder()" />
        @if (editing()) {
          <span class="button"><span [vitrantField]="'buttonLabel'">{{ buttonLabel() }}</span></span>
        } @else {
          <button class="button" type="submit">{{ buttonLabel() }}</button>
        }
      </div>
    </form>
    <div class="results" aria-live="polite">
      @if (editing()) {
        <p [vitrantField]="'emptyText'">{{ emptyText() }}</p>
      } @else if (search.pending()) {
        <p>{{ copy().searching }}</p>
      } @else if (search.failed()) {
        <p class="problem">{{ copy().searchFailed }}</p>
      } @else if (search.answer(); as answer) {
        @if (!answer.available) {
          <p class="problem">{{ copy().searchUnavailable }}</p>
        } @else if (answer.hits.length === 0) {
          <p>{{ emptyText() }}</p>
        } @else {
          <ul>
            @for (hit of answer.hits; track hit.path) {
              <li>
                <h2>
                  <app-site-link [href]="search.hrefOf(hit)" [includesBase]="true">{{ hit.title }}</app-site-link>
                </h2>
                @if (hit.summary) {
                  <p>{{ hit.summary }}</p>
                }
              </li>
            }
          </ul>
        }
      }
    </div>
  `,
})
export class SearchBlock implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  protected readonly search = injectSiteSearch().search
  protected readonly query = inject(SITE_SEARCH_QUERY)
  protected readonly copy = computed(() => blockCopy(this.context().locale))
  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly boxId: Signal<string> = computed(() => `search-${this.context().occurrenceId}`)
  protected readonly label: Signal<string> = computed(() => textProp(this.node(), 'label') || (this.editing() ? '' : this.copy().search))
  protected readonly placeholder: Signal<string | null> = computed(() => textProp(this.node(), 'placeholder') || null)
  protected readonly buttonLabel: Signal<string> = computed(
    () => textProp(this.node(), 'buttonLabel') || (this.editing() ? '' : this.copy().search),
  )
  protected readonly emptyText: Signal<string> = computed(
    () => textProp(this.node(), 'emptyText') || (this.editing() ? '' : this.copy().noResults(this.query())),
  )

  constructor() {
    afterRenderEffect(() => {
      const text = this.query().trim()
      untracked(() => {
        if (!this.editing() && text.length > 0) {
          void this.search.run(text)
        }
      })
    })
  }

  protected ask(event: Event, text: string): void {
    event.preventDefault()
    if (this.editing()) {
      return
    }
    const words = text.trim()
    if (words.length > 0 && words === this.query()) {
      void this.search.run(words)
      return
    }
    this.query.set(words)
  }
}
```

The edit page shows no results, so it draws `emptyText` for the editor to type into. In edit mode the block shows the stored values alone, without a fallback. `placeholder` stays in the panel, because it is an attribute. The button needs two markups, as the send button of [Forms](#forms) does.

A header search field is a plain `GET` form to the results page. It works before the browser code loads.

```ts file=src/app/blocks/search-field.ts
import { Location } from '@angular/common'
import { Component, computed, type InputSignal, inject, input, type Signal } from '@angular/core'
import type { BlockContext, BlockInputs, ProjectedNode } from '@vitrant/angular'
import { blockCopy } from './lib/copy.ts'
import { isEditing, textProp } from './lib/props.ts'
import { injectSiteAddress } from './lib/site-link.ts'

@Component({
  selector: 'form[appSearchField]',
  host: { role: 'search', method: 'get', '[attr.action]': 'action()', '[hidden]': '!action() && !editing()' },
  template: `
    <label class="hidden" [for]="boxId()">{{ label() }}</label>
    <input type="search" name="q" autocomplete="off" [id]="boxId()" [attr.placeholder]="placeholder()" />
    <button type="submit">{{ buttonLabel() }}</button>
  `,
  ...
})
export class SearchField implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  private readonly address = injectSiteAddress()
  private readonly urls = inject(Location)
  protected readonly copy = computed(() => blockCopy(this.context().locale))
  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly boxId: Signal<string> = computed(() => `search-field-${this.context().occurrenceId}`)
  protected readonly label: Signal<string> = computed(() => textProp(this.node(), 'label') || this.copy().search)
  protected readonly placeholder: Signal<string | null> = computed(() => textProp(this.node(), 'placeholder') || null)
  protected readonly buttonLabel: Signal<string> = computed(() => textProp(this.node(), 'buttonLabel') || this.copy().search)
  protected readonly action: Signal<string | null> = computed(() => {
    const ref = this.node().props['results']
    const link =
      typeof ref === 'object' && ref !== null ? this.context().resolveLink(ref as Parameters<BlockContext['resolveLink']>[0]) : undefined
    return link === undefined || link.external ? null : this.urls.prepareExternalUrl(this.address(link.href))
  })
}
```

```json file=src/app/templates/search.schema.json
{
  "$schema": "../../../.vitrant/json-schema/template-schema.json",
  "name": "search",
  "label": "Search page",
  "description": "The page that shows the results of the site search.",
  "schemaVersion": 1,
  "kind": "page",
  "titleField": "title",
  "fields": {
    "title": {
      "type": "text",
      "label": "Page title",
      "description": "Shown in the browser tab.",
      "example": "Search",
      "required": true,
      "max": 70,
      "semantics": {
        "role": "none"
      }
    },
...
```

See [Site search](./core/delivery.md#site-search).

### Files

A file entry has its own address, such as `/files/price-list.pdf`. The request handler answers it: it redirects to the asset, or streams it. You write nothing. A large file or a file with the delivery `proxy` streams through `/_vitrant/assets/...`. See [File routes](./core/delivery.md#file-routes). A static output serves no file routes.

An asset link field is different: `context().resolveLink()` gives the asset address, and the browser loads it from `assetBaseUrl`.

### Redirects

Redirects that Vitrant stores, redirects after a path change, case and trailing slash normalisation, and former language parameters all happen in the request handler. You write nothing. Test them against the built server, not with the client router. See [Redirects](./core/delivery.md#redirects).

### Sitemap and robots

The handler answers `GET /sitemap.xml` and `GET /robots.txt`. Both use the origin of the site settings (`siteUrl`, or the site record), never the host of the request. `robots.txt` disallows `<base>/_vitrant/` and names the sitemap when the origin is known. To serve your own files, put them in `public/`: static files are served first. See [The sitemap](./core/delivery.md#the-sitemap).

The sitemap of the handler lists pages that are hidden from search engines too. To leave them out, answer `/sitemap.xml` in `src/server.ts` before the handler. Read the entries with `sitemapOf(server.source, server.settings, siteOriginOf(server.settings), server.settings.basePath)` of `@vitrant/angular/server`, filter them, and write the file with `sitemapXmlOf()` of `@vitrant/angular/server`. Filter by `path` for pages that you know, or pass the entries through `indexableEntries()` of [The sitemap](./core/delivery.md#the-sitemap) with `server.source`. This needs `server` of `sharedVitrantServer()` in a constant of its own.

### The head

`VitrantHeadService` writes what the entry says. The fields come from the template properties:

| Property | Head output |
| --- | --- |
| `title` | `<title>` |
| `description` | meta description |
| `robots` | meta robots |
| `canonical` | canonical link. Default: the address of the page. |
| `ogTitle`, `ogDescription`, `ogImage` | Open Graph tags |
| `structuredData` | JSON-LD script |

Alternate language links and `x-default` come from the versions of the page. The alternate links, the origin of the canonical link, and the sitemap need the address of the site: **Public address** under **Site address** in the admin, or `VITRANT_SITE_URL`. Without an address the pages have no alternate links, and the sitemap is empty. The build reads **Public address**, so build again after you change it. A draft page gets `noindex, nofollow`. See [The head of a page](./core/delivery.md#the-head-of-a-page).

To verify: view the source of a published page. You find the title, the description, the canonical link, and one alternate link per language.

## Record sources

Read this when an editor must pick a record of your own system, for example a product, in a `record` field. The page shows the current values of the record on each request, and no publish is needed when they change. The example project has a worked example. [core/delivery.md](core/delivery.md#record-sources) holds the model.

Do the steps in this order.

1. Write the sources file, `src/app/vitrant/sources.ts`. Each export is a source, and the export name is its id. The option `sources` of the builder names another file.

```ts file=src/app/vitrant/sources.ts
export const products = defineSource<ProductValues>({
  label: { one: 'product', other: 'products' },
  search: (text, context) => {
    const needle = text.trim().toLowerCase()
    return readProducts(productsFileOf(process.env, process.cwd()))
      .filter((product) => product.name.toLowerCase().includes(needle))
      .slice(0, context.limit ?? DEFAULT_SEARCH_LIMIT)
      .map((product) => ({ id: product.id, title: product.name, subtitle: product.line, image: { url: product.image, alt: product.name } }))
  },
```

`search` returns `{ id, title, subtitle?, image? }` rows for the picker. `get` returns `{ items }`, an object that holds the values of each id it knows. An id it does not know is left out. Add `maxAge` (whole seconds) to the answer of `get` when a page may keep its values only for that time. Add `previews`, a map of id to `{ title, subtitle?, image? }`, so a picked record shows its picture and second line in the admin after a reload. The render of a page ignores `previews`. Import `defineSource` from `@vitrant/angular/server`. The development connection loads this file with plain Node, so import with the file extension (`./products-file.ts`) and use no alias of Angular or of the bundler.

2. Read the sources once and pass them to the server. `server.ts` and `app.config.server.ts` both call `sharedVitrantServer()`, and the first call wins. Pass the same `sources` in both, from one module.

```ts file=src/app/vitrant/project-sources.ts
import { type FormDestinations, formDestinationsOf, type RecordSources, recordSourcesOf } from '@vitrant/angular/server'
import * as exported from './sources.ts'

/**
 * The record sources of the project, read once from the exports of its sources file. `src/server.ts` and `src/app/app.config.server.ts`
 * both pass them to `sharedVitrantServer()`, so the endpoint and the render of the pages read the same sources.
 */
export const projectSources: RecordSources = recordSourcesOf(exported, (line) => console.warn(`[vitrant] ${line}`))

/**
 * The form destinations of the project, read once from the same exports. The same two files pass them with the sources.
 */
export const projectFormDestinations: FormDestinations = formDestinationsOf(exported, (line) => console.warn(`[vitrant] ${line}`))
```

```ts file=src/server.ts
const server = sharedVitrantServer(vitrantBuild, process.env, {
  exitCodeOnError: true,
  visitors: visitorOptions,
  sources: projectSources,
  formDestinations: projectFormDestinations,
})
```

`sharedVitrantServer()` and `createVitrantServer()` take four optional options for extensions: `sources`, `formDestinations`, `extensionName` (default: the `extensionName` option of the builder, else the frontend id), and `recordDeadlineMs` (a whole number from 100 to 30000, default 2000). `createVitrantSites()` takes the same four, and each site gets them.

3. In production, open Settings, under Extensions, and connect the address `<your site>/_vitrant/extension`. Vitrant makes the signing secret and shows it once.
4. Set that secret as `VITRANT_EXTENSION_SECRET` in the environment of the server, and restart the server. Without the secret, every call to `/_vitrant/extension` answers 404, and the server log has one line that names `VITRANT_EXTENSION_SECRET`. The secret is no option of `angular.json`.
5. In development, run `ng serve` with the builder `@vitrant/angular:dev-server`, and set `VITRANT_MANIFEST_TOKEN`. The builder connects the sources with no address and no secret when the API is on this machine (else set `VITRANT_SYNC_MANIFEST=true`) and the sources file exists. A save in the folder of the sources file shows in Settings, under Extensions, about one second later.
6. Add a `record` field to a block schema with `source: 'products'`. `max` makes it a list.

```ts file=src/app/blocks/product-row.schema.ts
  fields: {
    products: {
      type: 'record',
      source: 'products',
      max: 4,
      required: true,
      label: 'Products',
      description:
        'The products to show, in the order of the list. The page reads their names, prices, and pictures from the catalogue when it renders.',
    },
  },
```

On the page, each record is `{ id, label, values }`, or `null`. A record that is late (more than `recordDeadlineMs`), fails, or is gone gives `null`, and a `null` in a list keeps its place. Show your own text for `null`. The type of `values` is the type you gave `defineSource()`.

```ts file=src/app/blocks/product-row.ts
export class ProductRow implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  private readonly country = injectSiteCountry()
  protected readonly copy = computed(() => blockCopy(this.context().locale))
  protected readonly cards: Signal<readonly ProductCard[]> = computed(() =>
    productCardsOf(this.node().props['products'], formatTagOf({ country: this.country }, this.context().locale)),
  )
}
```

7. Format money and dates with the language and the country of the site (`formatTagOf()`), not with a fixed language or currency. In the editor, the prop holds the stored value `{ source, id, label }` until the values arrive, and keeps it when a source fails. Read `values` only when it is there, and show `label` until then.

How it works:

- The handler answers `GET /_vitrant/extension` and `POST /_vitrant/extension/record-source/search` and `.../get` with `extensionHandler()`. It checks the first segment `extension` before the route table. Any refused call gets the same 401.
- `VitrantServerContext.records?(snapshot, request)` runs the record step. A server with no `sources` gives `null` for every record. The router calls it in the page resolver, for the render on the server and for the entry and site previews, and in the data answer for the router in the browser. The router imports no Node code.
- A late or failed source caps the cache at 30 seconds. The smallest `maxAge` of the sources caps it too. `s-maxage` and `stale-while-revalidate` of the answer shrink to that time, and zero gives `no-store`.
- A prerendered page keeps the values of the build. Give a path with live values a mode that renders on request. See [Delivery modes and caching](#delivery-modes-and-caching).
- With the mode `by-address`, the endpoint belongs to the deployment. `step()` lets it through before the site lookup, and it answers at any host.
- The webhook of a site that lists `site.records-changed` drops the cached render of each page that shows a changed record. The revalidate handler needs no change.
- The dev server hosts the connection in a child process of `hostSourcesConnection()` of `@vitrant/devkit`. The child restarts on each save below the folder of the sources file and closes with the builder.

| Option of the builder | Default | Effect |
| --- | --- | --- |
| `vitrant.sources` | first of `sources.ts`, `sources.mts`, `sources.js`, `sources.mjs` in `src/app/vitrant` | The file that exports the record sources. A name of a missing file stops the builder |

## Form destinations

Read this when a form must send its submissions to code of your own frontend, for example to save a reservation in your own system. Your frontend is an extension already when it serves record sources, and it serves form destinations from the same sources file, at the same endpoint, with the same secret. [core/delivery.md](core/delivery.md#a-form-destination-of-the-frontend) holds the model. The example project also has a destination `testbench` and a page `/test-bench`, which testers use. It is a test bench, so do not copy it as a pattern.

Do the steps in this order.

1. Export a form destination from the sources file, `src/app/vitrant/sources.ts`, beside the sources. The export name is its id. The id uses lowercase letters, digits, `-`, and `.`.

```ts
import { defineFormDestination } from '@vitrant/angular/server'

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

2. Pass the destinations to the server with the sources. `projectFormDestinations` in `src/app/vitrant/project-sources.ts` reads them with `formDestinationsOf()`, as step 2 of [Record sources](#record-sources) shows. `src/server.ts` and `src/app/app.config.server.ts` both pass them as the option `formDestinations` of `sharedVitrantServer()`, and `createVitrantSites()` takes the same option. The first call of `sharedVitrantServer()` wins, so pass the same `formDestinations` in both.
3. Connect the frontend as for record sources, steps 3 to 5 of [Record sources](#record-sources). The endpoint, the secret, and the development connection of the builder `@vitrant/angular:dev-server` are the same, and the connection lists the form destination too.
4. In the admin, open **Settings**, **Forms**, add a destination of the kind **Extension**, and pick the frontend and the form destination. The label of the destination shows in the list. **Send test** calls `submit` with `context.test` set to `true`.

What `submit` does:

- `values` holds what the visitor typed, by field name: a text, or `true` or `false` for a checkbox. `context` is `{ siteId, locale, country?, destination, form: { id, name }, entry, path?, submittedAt, test, fields }`.
- It returns `{ message }` to show a sentence to the visitor, or nothing. Both count as sent. `message` is plain text of at most 300 characters, in the language of the page. A longer one is cut.
- It returns `{ refusal }` to refuse, with a sentence that a visitor can act on. The visitor sees it in place of the failure sentence of the form block.
- Vitrant waits 10 seconds for the answer. After that the visitor sees the failure sentence, and nothing is sent again.
- A call with `context.test` set to `true` comes from **Send test** or from `vitrant-extension check`. Store nothing, send nothing, and act on nothing for it.
- Write no value of the visitor in a log, and none in the text of an error.
- A `submit` that throws gives the visitor the failure sentence, and the text of the error never leaves the process.

An Angular build with no server has no endpoint and no form destination. A site manager then uses a webhook destination or a standalone extension.

## Delivery modes and caching

Read this when you choose how pages are rendered and cached.

Each route has a delivery mode. Set it in the `delivery` option.

```json
{
  "delivery": {
    "defaultMode": "prerendered",
    "revalidateSeconds": 60,
    "routes": [
      { "pattern": "/articles/**", "mode": "on-demand", "revalidateSeconds": 300 },
      { "pattern": "/account/*", "mode": "server-rendered" }
    ]
  }
}
```

| Field | Default | Meaning |
| --- | --- | --- |
| `defaultMode` | `prerendered` | The mode of every path without a rule |
| `routes[].pattern` | | An absolute path. `*` at the end matches one segment, `**` any depth and the path itself. |
| `routes[].mode` | | `prerendered`, `on-demand`, or `server-rendered` |
| `routes[].revalidateSeconds` | `revalidateSeconds` | Cache time of the rule |
| `revalidateSeconds` | `60` | Cache time of the other pages |

The most specific rule wins. A pattern names the path without a language prefix. The build adds each language prefix.

What Angular does in each mode:

| Mode | Angular render mode | What happens | When a publish shows |
| --- | --- | --- | --- |
| `prerendered` | `RenderMode.Prerender` | The build writes one file per published page | After the next build |
| `server-rendered` | `RenderMode.Server` | Each request renders | At once, after the table cache |
| `on-demand` | `RenderMode.Server` with cache headers | Each request renders. A cache in front of the server keeps the page. | When your cache drops the page |

What Angular does not do: it keeps no copy of a rendered page and it cannot regenerate one prerendered file. `on-demand` without a cache in front behaves like `server-rendered` with cache headers.

The build reads the published pages from the API to prerender them. A page that the API did not list is rendered by the server on request. When the API is not reachable, the build prints `No page is prerendered, because the content source did not list the published pages.` and continues.

The manifest declares this support: `prerendered` full, `server-rendered` full, `on-demand` with a cache in front. The admin shows editors what your frontend does.

### Which mode

| Need | Mode |
| --- | --- |
| Fast pages that change rarely, with a deploy after publish | `prerendered` |
| Publishes show without a deploy, and you have a CDN that you can purge | `on-demand` |
| Publishes show at once, or the page differs per visitor | `server-rendered` |
| No server at all | Static output |

With `defaultMode: "prerendered"`, a change in Vitrant shows only after a new build. Choose `server-rendered` or `on-demand` when editors expect a publish to show at once. See [Delivery modes](./core/delivery.md#delivery-modes) and [Cache headers and revalidation](./core/delivery.md#cache-headers-and-revalidation).

### The publish webhook and your cache

In the admin, under **Settings, Webhooks**, add a webhook to `https://<your site>/_vitrant/revalidate` with the events `entry.published`, `entry.unpublished`, and `site.redirects-changed`. Add `site.records-changed` when the frontend serves record sources. The admin makes the secret and shows it once. Set it as `VITRANT_WEBHOOK_SECRET` of your server and restart it. A secret with fewer than 16 characters works, and the server warns at start. The server checks the signature and the time, then drops its redirect and route tables for the languages of the call.

For a cache in front, give the handler a `purge` hook. The hook receives the URL paths that changed, with the base path. Never add the base path in the hook.

```ts
import { createVitrantRequestHandler, type VitrantServer, type PurgeHook } from '@vitrant/angular/server'

const purge: PurgeHook = async (paths) => {
  await fetch('https://cdn.example.com/purge', {
    method: 'POST',
    headers: { 'content-type': 'application/json', authorization: `Bearer ${process.env['CDN_TOKEN']}` },
    body: JSON.stringify({ paths }),
  })
}

export function createHandler(server: VitrantServer, render: (request: Request) => Promise<Response | null>) {
  return createVitrantRequestHandler({ server, render, purge })
}
```

`CDN_TOKEN` and the purge address are examples of your CDN. With several server processes, each has its own table cache and a webhook reaches one process. The others read again after `VITRANT_TABLE_TTL_MS`. Your purge hook must reach the cache that all of them share.

The responses carry cache headers and surrogate keys of the content. See [Cache headers and revalidation](./core/delivery.md#cache-headers-and-revalidation).

| Answer | Cache rule |
| --- | --- |
| A published page | The headers of its delivery mode |
| A redirect, a 404 | `max-age=0, must-revalidate`. A 404 also has `x-robots-tag: noindex`. |
| A preview, the edit page, the harness, `/_vitrant/*` | `no-store` |
| A page with rules for visitors | `private, max-age=0, must-revalidate` |

### Static output

`ng build --output-mode static`, or `"outputMode": "static"`, writes a prerendered site and no server. The build prints once what the output lacks:

- No draft preview and no site preview. The edit page is a prerendered shell.
- No forms and no search. The manifest declares no search.
- No revalidate route. Pages change with the next build.
- Stored redirects are not applied. The notice counts them: set them at your host.
- No `sitemap.xml` and no file routes. `robots.txt` is written, unless `public/` has one.
- 404 files at `_vitrant/not-found/<language>/index.html`.

Delivery rules for server modes are prerendered like the rest. The language cannot be in a query parameter. The multi-site mode is not possible.

Your host must serve the 404 file with status 404. The nginx example below has English (`en`) as the default language and German (`de`) as a second one. Write one `location` for each other language of your site:

```text
server {
  root /usr/share/nginx/html;
  index index.html;
  error_page 404 /_vitrant/not-found/en/index.html;

  location / {
    try_files $uri $uri/index.html =404;
  }

  location /de/ {
    error_page 404 /_vitrant/not-found/de/index.html;
    try_files $uri $uri/index.html =404;
  }
}
```

Set `VITRANT_ASSET_BASE_URL` at build: the static files keep that address. See [Static generation](./core/delivery.md#static-generation).

### The not-found pages

| Request | Answer |
| --- | --- |
| Unknown path, site has a published 404 entry (path `notFoundPath`) | 404 with the entry, drawn by your page component |
| Unknown path, no 404 entry | 404 with your `notFound` component |
| Content source unreachable | 503 with `retry-after`, your `notFound` component |
| A missing static file | 404 with the 404 page |

A prerendered page is still served while the content source is down.

To verify delivery: run the built server and read the headers of one page of each mode.

```bash
curl -sI http://localhost:4000/ | grep -i cache-control
curl -sI http://localhost:4000/articles/first | grep -i cache-control
```

## Rules about the visitor

Read this when editors show blocks to some visitors only, or run an experiment.

Editors set audiences and experiments in the admin. The published page then holds a table of rules. Your server decides the page for each request. Your blocks get a normal page: a hidden block is not in it. See [Rules about the visitor](./core/delivery.md#rules-about-the-visitor).

| Where | What is decided |
| --- | --- |
| A published page or 404 page on the server | Audience and experiment part for this request |
| Client navigation (`/_vitrant/resolve`) | The same, on the server |
| Menus | Audience for this request. No new part is assigned and no cookie is set. |
| Previews | The visitor of "view as", or no audience and the first part |
| A prerender or a static output | No audience and the first part of each experiment |

The undecided page never reaches the browser: not in HTML, not in the transfer state, not in a data answer.

What your project must do:

1. Set `VITRANT_ASSIGNMENT_SECRET` (16 characters or more) on the server. Without it every visitor sees the first part, and the server warns once.
2. Give the server the consent of the visitor, see [Consent for experiments](#consent-for-experiments). Without it no visitor goes into a part and no cookie is set.
3. When your proxy knows the country or the segments of a visitor, set `VITRANT_COUNTRY_HEADER` or `VITRANT_SEGMENTS_HEADER` and `VITRANT_TRUST_PROXY=true`. Your proxy must remove these headers from the request of the visitor.
4. Pass the same options in `server.ts` and `app.config.server.ts`. Keep them in one file.

`VitrantVisitorOptions`:

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `consent` | `(request: Request) => boolean` | `() => false` | Only `true` puts the visitor into a part and sets the cookie `vitrant_assignment` (up to 90 days) |
| `signalMapping` | `Partial<SignalMapping>` of `@vitrant/angular` | See below | Which header or query parameter each signal reads. `null` turns a signal off. |

| Signal | Default source |
| --- | --- |
| `visitorLanguage` | header `accept-language` |
| `deviceClass` | `sec-ch-ua-mobile` and `user-agent` |
| `referrerHost` | header `referer` |
| `campaignSource`, `campaignMedium`, `campaignName` | query `utm_source`, `utm_medium`, `utm_campaign` |
| `visitorCountry`, `segments` | Off. Set by the header variables. |

Pages with rules are never prerendered: the build leaves them out and says so. Every page of a language whose menu has rules is also not prerendered. A page that gets a rule after the build is served as built until the next build. A cache in front must not key such a page by its address alone.

Your block can read the part of an experiment from `context().experiments`, a record of experiment id to part id. `injectVitrantExperiments()` gives the same for the page, for your analytics. The adapter sends nothing to any analytics tool.

To verify: set the secret, publish a page with an experiment, and load it in a private window. The page answers `cache-control: private` and sets no `vitrant_assignment` cookie. Choose yes in the banner and load the page again: the cookie is set.

### Consent for experiments

A visitor goes into a part only with consent, and the default is no. `ng add` writes `visitorOptions` as `{}`, so no visitor goes into a part until you do these four steps. Ask the user for the look and the words of the banner, or for the consent tool that the site has. The cookie `site_consent` with the value `yes` is an example.

1. The store. Save the module of [core/delivery.md](core/delivery.md#consent) as `src/app/vitrant/consent-cookie.ts`.
2. The banner. It has no look of its own. Save as `src/app/components/cookie-banner.ts`:

```ts
import { afterNextRender, Component, type InputSignal, input, signal, type WritableSignal } from '@angular/core'
import { asksForConsent, storeConsent } from '../vitrant/consent-cookie.ts'

@Component({
  selector: 'app-cookie-banner',
  template: `
    @if (shown()) {
      <aside>
        <p>{{ question() }}</p>
        <button type="button" (click)="answer(true)">{{ yes() }}</button>
        <button type="button" (click)="answer(false)">{{ no() }}</button>
      </aside>
    }
  `,
})
export class CookieBanner {
  readonly question: InputSignal<string> = input.required<string>()
  readonly yes: InputSignal<string> = input.required<string>()
  readonly no: InputSignal<string> = input.required<string>()
  protected readonly shown: WritableSignal<boolean> = signal(false)

  constructor() {
    afterNextRender(() => this.shown.set(asksForConsent()))
  }

  /**
   * Stores the answer of the visitor and closes the banner.
   */
  protected answer(given: boolean): void {
    storeConsent(given)
    this.shown.set(false)
  }
}
```

   Add `CookieBanner` to the `imports` of `App`, and write it after `<router-outlet />`: `<app-cookie-banner question="May we set cookies for videos, maps, and page tests?" yes="Yes" no="No" />`. These words are examples. Take them from your words in the language of the page.

3. The server. File `src/app/vitrant/visitor-options.ts`:

```ts
import type { VitrantVisitorOptions } from '@vitrant/angular/server'
import { hasConsent } from './consent-cookie.ts'

export const visitorOptions: VitrantVisitorOptions = {
  consent: (request) => hasConsent(request.headers.get('cookie') ?? ''),
}
```

4. The embeds. In `src/app/components/consent.ts` of [Embeds](#embeds), let `provideSiteConsent()` return `provideVitrantConsent(createLinkedConsent())`, with `createLinkedConsent` from `../vitrant/consent-cookie.ts`. Without this, each embed still asks on its own.

A server that has `VITRANT_ASSIGNMENT_SECRET` and no `consent` function warns once at start.

## Several sites

Read this when one deployment must serve every site of a Vitrant install.

By default a deployment serves one site (`siteId`). With the mode `by-address`, one server answers every site by the address in its site record. Choose it at build:

```bash
VITRANT_SITES=by-address ng build
NG_ALLOWED_HOSTS=www.example.com,www.example.org \
  VITRANT_API_URL=https://vitrant-api.example.internal \
  VITRANT_SITES=by-address \
  node dist/my-site/server/server.mjs
```

| Rule | Reason |
| --- | --- |
| Always use the output mode `server` with base href `/`. | Each site has its own prefix from its record. A static output serves one site. |
| Always use the `server.ts` that runs the site step, and `provideVitrantSiteServer()`. | A render without its site stops with an error. |
| Always list every host of every site in `NG_ALLOWED_HOSTS`, as bare host names. | Angular refuses a page for another host with 400. See [Allowed hosts](#allowed-hosts). |
| Never list `x-forwarded-prefix` in `NG_TRUST_PROXY_HEADERS`. | The prefix comes from the site records. |

Every host that reaches the server needs an entry, also for one site on two domains: the second domain, the address with and without `www`, and a staging subdomain. The build then needs no site, no API address, and no secret: the server reads them when it starts. No page is prerendered. The manifest says that `prerendered` is served as `server-rendered`.

The [server sample](#the-server-file) shows the order in `server.ts`:

1. `webRequestOf()` builds the request.
2. `sites.step(request)` finds the site. It returns `answer` (send it), `free` (a path of the sample sets: pass it on), or `site` (store the site and set `req.url` to `step.address`).
3. Static files.
4. `siteHandler(request, site)` for a site. It renders with `angularApp.handle(request, context)`.

Use the request that the step returns, when it returns one: it read the body of a webhook.

The configuration of the server side:

```ts
server.settings.sites === undefined ? provideVitrantServer(server) : provideVitrantSiteServer(server)
```

| Setting | Source in the mode |
| --- | --- |
| Site id, prefix, origin, country | The address index of Vitrant |
| Languages, countries, 404 path, delivery rules, search | The description of each site |
| `apiUrl`, asset base, admin origins, webhook secret, proxy trust, manifest, blocks | The deployment, the same for all sites |

`VITRANT_SITE_OVERRIDES` maps a host that is not in a record, such as a staging host: `{"staging.example.com":"my-site"}` or `{"staging.example.com":{"siteId":"my-site","country":"at"}}`.

The webhook of a site can call an internal address, such as `http://site:4000/_vitrant/revalidate`. Use the root path, not the prefix of a site. The server reads one `VITRANT_WEBHOOK_SECRET`, and the admin makes a different secret for each webhook. So today only the calls of one webhook pass, and the calls of the others answer 401. This is a limit of the product. See [core/delivery.md](core/delivery.md#one-webhook-secret-for-several-sites). The server reads the site from the signed body. An unknown site answers 404 `The call names no site this deployment serves.` The `purge` hook of `createVitrantSiteHandler()` gets a second argument `{ siteId, prefix, origin? }` and can be called once for each address of the site. Its paths already start with the prefix of the site, so never add it.

Sample sets: a path below `/_vitrant/samples/` belongs to no site. The step returns `free`. A project that serves sample content mounts its own route after the step. See [Several sites](./core/delivery.md#several-sites).

To verify: request the same path with two `Host` headers and compare.

```bash
curl -s -H 'Host: www.example.com' http://localhost:4000/ | grep '<title>'
curl -s -H 'Host: www.example.org' http://localhost:4000/ | grep '<title>'
```

## Build, manifest, and CI checks

Read this when you build, push the manifest, or set up a pipeline.

### What a build does

`ng build` runs the builder `@vitrant/angular:application`. It does these steps:

1. It reads the block pairs, the templates, and the example images.
2. It reads the languages of the site, unless you name them.
3. It checks the manifest with the lint rules and writes `src/generated/` and `.vitrant/`.
4. It runs the Angular application builder with all its options.
5. When `pushManifest` is on and the build succeeded, it pushes and activates the manifest.

A schema that is not valid, a block without a component, or a lint error stops the build. A lint warning prints `path: message` and the fix.

`ng serve` runs `@vitrant/angular:dev-server`. It creates a missing block or template folder, writes the same files, watches the block and template folders, and writes them again 150 ms after a change. It also pushes the manifest after a change when the sync is on: the API is on this machine, or `VITRANT_SYNC_MANIFEST=true`. Set `VITRANT_MANIFEST_TOKEN` for that.

The dev server excludes the `@vitrant` packages, `cookie`, and `zod` from prebundling. You do not configure this.

The manifest tells the admin which blocks, templates, collections, and abilities your frontend has. Vitrant keeps one active manifest per frontend id. See [The manifest](./core/content-model.md#the-manifest).

### The command line

Use the command line to write the generated files without a build, for example before a type check.

```bash
node node_modules/@vitrant/angular/dist/build/bin.js collect
node node_modules/@vitrant/angular/dist/build/bin.js push
node node_modules/@vitrant/angular/dist/build/bin.js watch
```

| Command | Effect |
| --- | --- |
| `collect` | Writes the generated files and the manifest |
| `push` | Does `collect`, then pushes and activates the manifest |
| `watch` | Writes the files, then again on every change, with the dev sync |

| Option | Default | Effect |
| --- | --- | --- |
| `--workspace <folder>` | The current folder | The folder with `angular.json` |
| `--project <name>` | The only application | The application, when there are several |

Exit code 0 is success, 1 is an error, 2 is a wrong call.

### Push the manifest

Push from the build that you deploy, so the admin and the live site agree.

```bash
VITRANT_PUSH_MANIFEST=true \
VITRANT_MANIFEST_TOKEN="$VITRANT_MANIFEST_TOKEN" \
VITRANT_DEPLOYMENT_ID="$(git rev-parse --short HEAD)" \
VITRANT_API_URL=https://vitrant-api.example.internal \
ng build
```

The API refuses a manifest that would break stored content. Then the old manifest stays active and the build fails with the reasons. See [Schema changes](./core/content-model.md#schema-changes) and [The promotion gate](./core/content-model.md#the-promotion-gate).

### A pipeline

Run these steps on every change.

```bash
npm ci
export VITRANT_LOCALES=en VITRANT_DEFAULT_LOCALE=en
node node_modules/@vitrant/angular/dist/build/bin.js collect
npx ngc -p tsconfig.app.json --noEmit
npx ng build
```

`npm install --save-dev @vitrant/devkit` adds the check package. Then run the manifest lint and the release check from [Lint, budgets, and CI checks](./core/content-model.md#lint-budgets-and-ci-checks) with `.vitrant/vitrant-manifest.json` as the new manifest.

A pipeline without a Vitrant API works with named languages. `en` in the script is an example. Name the languages of your site in `VITRANT_LOCALES` and `VITRANT_DEFAULT_LOCALE`. The build then prerenders no Vitrant page and prints a warning. The server renders those pages on request. Never deploy such a build as a static output, and prefer a deploy build that reaches the API.

### Bundle size

The browser bundle of a Vitrant site is about 900 kB of initial script before compression, mostly schema validation. This is above the 500 kB warning budget that `ng new` writes. Set a budget that fits your site:

```json
{
  "budgets": [{ "type": "initial", "maximumWarning": "1MB", "maximumError": "1.5MB" }]
}
```

Keep each block small, and load heavy code of a block with a dynamic `import()` in `afterNextRender()`.

### Delivery from your own code

`@vitrant/angular/build` exports the build step for a custom tool. Most projects never use it.

```ts
import { vitrantBuildOptionsOf, runVitrantBuildStep, workspaceProjectOf } from '@vitrant/angular/build'

export async function collectManifest(directory: string): Promise<number> {
  const project = await workspaceProjectOf(directory)
  const options = vitrantBuildOptionsOf(project.vitrant, process.env, {
    staticOutput: project.staticOutput,
    ...(project.baseHref === undefined ? {} : { baseHref: project.baseHref }),
  })
  const result = await runVitrantBuildStep({
    projectRoot: project.root,
    options,
    env: process.env,
    mode: 'try',
    log: (level, text) => console.log(`${level}: ${text}`),
  })
  return result.manifest.blocks.length
}
```

`mode` is how the build reads the languages of the site: `'try'` reads them and warns when it cannot, `'must'` fails when it cannot, `'skip'` does not read them.

To verify the pipeline: `.vitrant/vitrant-manifest.json` lists every block and template, and the admin shows a new block after a push.

## Deploy

Read this when you put the site into production.

The output of `ng build` is one folder with `browser/` and `server/`. The server needs Node 24.24.0 or later and no `node_modules`: the Angular build bundles the server code. Run `node server/server.mjs`.

### A container image

Save this as `Dockerfile` in the project. The build stage needs the Vitrant API: it reads the published pages and pushes the manifest.

```text
# syntax=docker/dockerfile:1
FROM node:24.24.0-bookworm-slim AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
ARG VITRANT_API_URL
ARG VITRANT_ASSET_BASE_URL
ARG VITRANT_DEPLOYMENT_ID
ARG VITRANT_PUSH_MANIFEST=true
ENV VITRANT_PUSH_MANIFEST=$VITRANT_PUSH_MANIFEST
RUN --mount=type=secret,id=vitrant_manifest_token \
  VITRANT_MANIFEST_TOKEN="$(cat /run/secrets/vitrant_manifest_token)" \
  npx ng build --output-path /site

FROM node:24.24.0-bookworm-slim AS runtime
ENV NODE_ENV=production
ENV PORT=4000
RUN groupadd --system site && useradd --system --gid site --home-dir /app --shell /usr/sbin/nologin site \
  && mkdir -p /app && chown site:site /app
WORKDIR /app
COPY --from=build --chown=site:site /site ./
USER site
EXPOSE 4000
HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:'+(process.env.PORT||4000)+'/favicon.ico').then(()=>process.exit(0),()=>process.exit(1))"
ENTRYPOINT ["node", "server/server.mjs"]
```

Add a `.dockerignore`:

```text
node_modules
dist
.vitrant
src/generated
.env
```

Build and run:

```bash
docker build \
  --build-arg VITRANT_API_URL=https://vitrant-api.example.internal \
  --build-arg VITRANT_ASSET_BASE_URL=https://assets.example.com \
  --secret id=vitrant_manifest_token,env=VITRANT_MANIFEST_TOKEN \
  -t my-site .

docker run -p 4000:4000 \
  -e VITRANT_API_URL=https://vitrant-api.example.internal \
  -e VITRANT_ASSET_BASE_URL=https://assets.example.com \
  -e VITRANT_ADMIN_ORIGINS=https://admin.example.com \
  -e VITRANT_WEBHOOK_SECRET \
  -e NG_ALLOWED_HOSTS=www.example.com \
  my-site
```

The manifest token is a build secret. It is not in the image and not on the running server. The health check succeeds when the process answers, so a stopped Vitrant install does not restart your site.

### Allowed hosts

Read this when the server answers 400 for a domain, or before you serve a second domain.

Angular compares the host name of every request with a list. A host that is not on the list gets status 400, the type `text/plain`, and the body `Header "host" with value "<host>" is not allowed.` The server log shows `ERROR: Bad Request ("<url>").` followed by the same line. The list is `NG_ALLOWED_HOSTS` and the `security.allowedHosts` of the build.

```bash
NG_ALLOWED_HOSTS=www.example.com,example.com,staging.example.com node dist/my-site/server/server.mjs
```

The three names are examples. Use the hosts of the deployment.

| Rule | Detail |
| --- | --- |
| Write bare host names. | Angular splits the value at commas, trims each entry, and compares it with the host name of the `Host` header. It drops the port of the header. A value with `https://`, a path, a trailing slash, or a port never matches. |
| Name every host of the deployment. | A second domain, the address with and without `www`, a staging or dev subdomain, and a temporary address that your hosting platform gives. |
| Know the wildcard. | `*.example.com` allows every host that ends with `.example.com`, but not `example.com`. List `example.com` too. `*` turns the check off. Never use it in production. |
| Set it at start. | Angular reads `NG_ALLOWED_HOSTS` once, when the server starts. Set it in the environment of the start, not only of the build, and restart after a change. |
| Keep the engine without options. | `new AngularNodeAppEngine({ allowedHosts: [...] })` in `server.ts` replaces `NG_ALLOWED_HOSTS`, so the variable is then ignored. The `security.allowedHosts` of the build is always added. Keep `new AngularNodeAppEngine()`, as [the server file](#the-server-file) has it. |
| List the forwarded host. | When `NG_TRUST_PROXY_HEADERS` trusts `x-forwarded-host` or `forwarded`, the host in that header must be on the list too. |

To verify: request a listed host and an unlisted host. The first answers 200, and the second answers 400 with the body above.

```bash
curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: www.example.com' http://localhost:4000/
curl -s -H 'Host: unlisted.example.net' http://localhost:4000/
```

### After the first deploy

1. In the admin, set the **Frontend URL** of the site in the site settings under **Preview** to the public address.
2. Set the **Site address** of the site, so the canonical links and the sitemap name it.
3. Add the webhook to `/_vitrant/revalidate` ([The publish webhook and your cache](#the-publish-webhook-and-your-cache)) and use **Send test**.
4. Check that the admin origin is in `VITRANT_ADMIN_ORIGINS`.
5. Check that `NG_ALLOWED_HOSTS` names every domain of the site, as [Allowed hosts](#allowed-hosts) says.

Behind a proxy with HTTPS, keep the `Host` header of the visitor, or add the forwarded headers and set `NG_TRUST_PROXY_HEADERS`. A forwarded host must be on the `NG_ALLOWED_HOSTS` list too. Set `VITRANT_TRUST_PROXY=true` only when your proxy sets the forwarded headers itself. Never let a proxy add `X-Frame-Options`.

See [Running in production](./core/delivery.md#running-in-production) for the behaviour when Vitrant is down, and for logs.

### A site below a path

The Vitrant field **Path after the domain**, on the card **Site address** in **Settings, Sites**, must equal the base href of the app. Set `baseHref` in `angular.json` or `--base-href`, such as `/shop/`, which is an example. When you set the vitrant option `basePath`, it must be equal too.

| Case | Result |
| --- | --- |
| `ng build` and the two values differ | The build stops with a message that names both |
| `ng serve` or a watch and the two values differ | A warning |
| The build cannot read the site | A warning that the base path is not checked |
| The mode `by-address` | No check. Keep the base href `/` |

Serve the static files below the same path, as the second sample of [The server file](#the-server-file) does. The form helper and the purge hook add the base path themselves.

## Upgrade the packages

Read this when you raise a version of `@vitrant` packages or of Angular.

1. Upgrade Vitrant first, then the frontend.
2. Raise all `@vitrant` packages together to the versions of one release.
3. Raise all `@angular/*` packages together and keep them pinned to one exact version. Stay within the versions of [Requirements](#requirements).
4. Run `collect`, the type check, and `ng build`.
5. Compare your `src/server.ts` with [The server file](#the-server-file). It must call `webRequestOf()` around `createWebRequestFromNodeRequest()`.
6. Check that `src/app/vitrant/visitor-options.ts` exists and both `sharedVitrantServer()` calls pass it.
7. Check that no component of a rich text or table map uses `<ng-content />`. Use `*vitrantChildren`.
8. Deploy, then run [Verify your frontend](#verify-your-frontend). To roll back, deploy the previous build.

## Verify your frontend

Read this when you think that the frontend is complete.

First do the checks of [Verify your frontend](./core/editing.md#verify-your-frontend). It has the two check scripts for the manifest and for served pages. For Angular, the manifest file is `.vitrant/vitrant-manifest.json`, and served pages come from the built server, not from `ng serve`.

```bash
ng build
NG_ALLOWED_HOSTS=localhost node dist/my-site/server/server.mjs
```

`adapterMarkupProblems()` accepts inline styles that set only CSS custom properties, such as `[style.--focal-x]`. Angular's own attributes (`ng-version`, `ngh`, `_ngcontent-*`) are not a problem of the check.

Then check the layout as [Look and layout](./core/editing.md#look-and-layout) says: each slot with each count up to its maximum, each table at 390 px, and the 404 page.

Then check these points. Each one is a common failure of an Angular project.

| Check | How | Expected |
| --- | --- | --- |
| Server render | View the page source of a page | The text of the blocks is in the HTML |
| Hydration | Open the page and read the browser console | No hydration error |
| Redirect | Rename a page path in the admin, publish, open the old address | One redirect to the new address |
| Missing page | Open `/does-not-exist` | Status 404 and your 404 page |
| Every block alone | `/_vitrant/harness?block=<type>` | The block draws with sample content |
| Edit mode | Open each template in the editor | Blocks select, inline fields type, slots accept blocks, empty fields are reachable |
| Preview | Share a preview link of a draft | The draft with your notice, and the leave link works |
| Empty content | Publish a page with only required fields | No empty headings, no broken images |
| Every language and country of the site | Open the built site in each one that the site settings list | Menus, texts, dates, numbers, currencies, and `lang` change. A language without words of your own shows the words of the default language |
| No secrets in the browser | Search the page source and the bundle for the token and the webhook secret | Not found |
| Header | View the headers of a page | No `X-Frame-Options` |
| Whole words | Read each heading, button, label, and menu link at 360, 390, 768, 1024, 1280, 1440, and 1920 px, and search your CSS for `break-all` and `anywhere` | No word breaks inside them at any width from 360 px to 1920 px. They have no `word-break: break-all` and no `overflow-wrap: anywhere`. Set `hyphens: auto` only on body text in a language that needs it, with a `:lang()` selector such as `:lang(de)`. Never set it on a heading, button, label, or link. |

## Troubleshooting

Read this when something does not work.

### Symptoms

| Symptom | Cause | Fix |
| --- | --- | --- |
| Angular answers 400 for your domain | The host is not on the list. The body is `Header "host" with value "<host>" is not allowed.`, and the log shows `ERROR: Bad Request ("<url>").` | Add the bare host name to `NG_ALLOWED_HOSTS` in the environment of the server start, and restart. Name every domain, with and without `www`, and every staging address. Write no `https://`, no port, and no path. `*.example.com` does not cover `example.com`. Remove `allowedHosts` from `new AngularNodeAppEngine()` in `server.ts`. Behind a proxy, add the host of `x-forwarded-host` too. See [Allowed hosts](#allowed-hosts). |
| The editor canvas stays empty | The edit page did not answer, or the browser refused the frame | Set **Frontend URL**, add the admin origin to `VITRANT_ADMIN_ORIGINS`, remove `X-Frame-Options`. The server reads the variable at start, so restart it. No build is necessary. See [How edit mode works](./core/editing.md#how-edit-mode-works). |
| A publish does not show | The route is prerendered, or a cache holds the page | Choose a server mode, or build again. Add the webhook and the purge hook. |
| A route of your own answers 404 or redirects | The Vitrant handler runs before it | Mount your route before the Vitrant handler in `server.ts`, and add it to your Angular routes before the Vitrant routes |
| `NG0503` in the server log | A rich text or table component uses `<ng-content />` | Use `<ng-container *vitrantChildren />` |
| `NG0910` or `NG0904` | A binding of `sandbox`, `allow`, or `src` on an `iframe` | Use `iframe[vitrantEmbedFrame]` |
| A hydration mismatch | A table component with an element selector, a date without a named time zone, or a browser value in the template | Use attribute selectors on table elements, the same `timeZone` on server and browser, and `afterNextRender()` for browser values |
| The **Edit photo** dialog says `The page does not mark this picture. This view cannot show where the picture sits on the page. Ask your developer to mark it.` | The element that shows the image field has no field mark, so the page reports no frame for it | Add `[vitrantField]="'image'"` to the `img`, with the key of the field, and import `VitrantField`. See [Mark the element of an image field](#mark-the-element-of-an-image-field). |
| Images answer 400 | A width that the API does not serve | Declare the widths in the block `breakpoints` and give the width table to the application |
| Images do not load in production | `assetBaseUrl` names an internal address | Set `VITRANT_ASSET_BASE_URL` at build and at start |
| The site shows English only, and the site has other languages | The build could not read the site record, so it used its last resort | Build with the API up, or name `VITRANT_LOCALES` and the other language settings with the values of the site |
| A block does not draw and the console shows `Unknown block type` | No component for the type in this build | Add the pair, or build again |
| The admin offers no template for a new page, and the build step prints `No template was found` | The option `templates` is not set, or its folder holds no template | Set `vitrant.templates` to `src/app/templates`, add a page template there, and restart `ng serve` |
| The initial bundle warning of `ng build` | See [Bundle size](#bundle-size) | Raise the budget |
| `ng serve` shows unresolved imports of `../generated/...` | No build ran yet | Run the `collect` command once |

### Messages of ng add

| Message | Cause | Fix |
| --- | --- | --- |
| `The project "<name>" is not in angular.json. Pass the name of an application with --project.` | Wrong `--project` | Name an application of `angular.json` |
| `Name the application to set up with --project.` | Several applications | Pass `--project` |
| `The build writes src/generated. A project that was not built yet shows errors in the editor until then. ...` | Information | Run the `collect` command |
| `Put the schemas of the blocks into <folder> and the page templates into <folder>. Editors cannot create a page until a template exists.` | Information | Write the schemas and the templates there |
| `<path> does not exist, so it was not changed. The guide shows the lines to write.` | A missing file | Write it from [Set up the project](#set-up-the-project) |
| `<path> was not changed. <reason> Write these lines by hand:` | The file is not the generator output. Reasons: `The file is not the server of the Angular generator.`, `The file has no providers list.`, `The file has routes of its own.`, `The file has server routes of its own.` | Copy the printed lines into the file |

### Messages of the build

| Message | Cause | Fix |
| --- | --- | --- |
| `The folder of the blocks, <folder>, does not exist. Create it, or name the folder in the option "blocks" of the vitrant options of the project in angular.json.` | No block folder | Create it |
| `The folder of the templates, <folder>, does not exist. Create it, or name the folder in the option "templates" of the vitrant options of the project in angular.json.` | The option `templates` names a folder that does not exist. `ng build` and `collect` stop. | Create the folder, or correct the option |
| `No template was found. Editors cannot create a page. Set "templates" in the vitrant options of angular.json to the folder of the templates, such as "src/app/templates". Then restart ng serve.` | Warning. The option `templates` is not set, so the manifest has no template. | Set the option and restart `ng serve` |
| `No template was found in <folder>. Editors cannot create a page. Add a page template to this folder.` | Warning. The folder has no template. | Add a page template |
| `Block "<type>" has the schema <file> but no component <file>.` | Missing component file | Add the component with the same base name |
| `Block "<type>" has the schema <file> and more than one component: ... Keep one of them.` | Two component files | Keep one |
| `Block "<type>" has the component file <file>, but the file exports no class with @Component. Write "@Component({ ... }) export class X { ... }" in it.` | No exported component class | Export the class |
| `Schema files could not be loaded:` | A schema module throws or imports something Node cannot load | Remove Angular imports from schema files, and import Vitrant values from `@vitrant/angular/server` |
| `Schema files are not valid:` | A schema breaks the schema rules | Fix the named fields |
| `A schema module must export the schema as its default export or as a named export called "schema".` | Wrong export | Use `export default schema` |
| `The manifest has lint errors:` | See the lines below it | Fix them |
| `The manifest was not pushed, because VITRANT_MANIFEST_TOKEN is not set. Set it to the manifest token of the API, or turn off pushManifest.` | No token | Set the token |
| `The API refused the manifest with status <status>. ...` | The API did not accept it | Read the reasons in the message |
| `The manifest could not be pushed.`, `The Vitrant build step stopped the build.` | See the lines before | Fix the first error |
| `The mode "by-address" serves several sites from a server, and a static output serves one site. ...` | Multi-site with static output | Use output mode `server` |
| `The mode "by-address" gives each site the address it has in its record, so the base href of the app must be "/". ...` | A base href in multi-site mode | Remove `baseHref` |
| `A static output cannot choose the language by the parameter "<name>", ...` | Language parameter with static output | Remove the parameter or use `server` |
| `The languages of site "<id>" could not be read from the content API at <url>: <reason>. ... Until then this run serves English alone.` | API down or site missing. English is the last resort of the package, not a default | Start the API, or name the languages of the site |
| `The languages of site "<id>" come from the site: ...` | Information | None |
| `The site URL of this build is <url>, and the address of site "<id>" is <url>. The pages of this build name <url>. ...` | `siteUrl` differs from the record | Remove `siteUrl` and `VITRANT_SITE_URL`, or correct the record |
| `The option "country" names a country the site does not list. ...` | Wrong country | Add the country to the site, or remove the option |
| `The option "country" names a country without a domain. ...` | Country has no domain | Give it a domain, or remove the option |
| `The option "countries" is not valid: ...` | Wrong country list | Fix the list |
| `A prerendered page is one file per path, so a parameter cannot choose its language. ...` | Language parameter with a prerendered mode | Use a server mode, or the path |
| `The former language parameter is the name the addresses carried before. It cannot be the name of the language parameter in use.` | Both names equal | Change one |
| `The delivery configuration is not valid: <path>: <reason>; ...` | Wrong `delivery`. A route pattern is an absolute path whose last segment may be `*` or `**`. | Fix the rule |
| `The section styles ... not valid.`, `The delivery support ... not valid.`, `The request rules ... not valid.` | A declaration of the vitrant options | Fix the named part |
| `Site Design is for the theme library only. Remove the "design" option from the "vitrant" options in angular.json.` | A `design` option | Remove it |
| `The Vitrant field "Path after the domain" of site "<id>" is "<value>", and the base href of the app (...) is "<value>". The two values must be equal. ...` | The two differ. The dev server warns with the same text | See [A site below a path](#a-site-below-a-path) |
| `VITRANT_SCHEMA_LOAD_TIMEOUT_MS must be a whole number of milliseconds above 0, and it is "<value>".` | Wrong value | Set a number |
| `The schema loader did not finish within <n> ms while it loaded ...` | Slow or stuck schema import | Raise the limit, or find the import that hangs |
| `The schema loader stopped with exit code <n>. It wrote: ...` | A schema module crashed the loader | Read the output |
| `No page is prerendered, because the content source did not list the published pages. <reason>` | API not reachable at build | Build with the API, or accept server rendering |
| `These pages have rules for visitors, so the site renders them for each request and does not prerender them: ...` | Information | None |
| `The menu "<key>" of the language "<locale>" has rules for visitors, ...` | Information | None |
| `This is a static output. It has no server, so these parts of Vitrant are not in it: ...` | Static output | See [Static output](#static-output) |
| `Usage: node cli.js <collect\|push\|watch> [--workspace <folder>] [--project <name>]` | Wrong command | Use a listed command |
| `There is no angular.json in <folder>. Run the command in the folder of the Angular workspace.` | Wrong folder | Pass `--workspace` |
| `Name the application with --project.`, `The project "<name>" is not an application of angular.json.` | Wrong project | Pass a valid `--project` |

### Messages of the dev server

| Message | Cause | Fix |
| --- | --- | --- |
| `Created the folder <folder>, because it did not exist.` | Information. The dev server creates a missing blocks or templates folder. | None |
| `Watching <folder> and <folder> for a change of a schema or a block.` | Information | None |
| `The Vitrant manifest is not synced with the API. Set VITRANT_MANIFEST_TOKEN to the same value on the frontend and the API.` | No token | Set it and restart |
| `Vitrant manifest unchanged: the API already runs content <hash>, activated as deployment <id>. Nothing to sync.` | Information | None |
| `Vitrant manifest <id> is active in the API: <n> blocks, <m> templates, content <hash>. The admin picks it up within seconds.` | Information | None |
| `The Vitrant API at <url> did not answer, so the manifest was not synced: ... Start the API and save a schema again.` | API down | Start it |
| `The Vitrant API at <url> does not accept the manifest token, so the manifest was not synced. ...` | Wrong token | Correct it and restart |
| `The Vitrant API refused manifest <id>. The previous manifest stays active and the admin keeps using it.` | A change that breaks content | Read the blockers under the message |

### Messages at server start

The process exits with code 1 and prints one of these.

| Message | Cause | Fix |
| --- | --- | --- |
| `<name> is "<value>". Set it to "api" to read the content API or to "snapshot" to read the snapshot store.` | Wrong `VITRANT_SOURCE` | Use one of the two |
| `<name> is "<value>". Set it to one of "always", "non-default", "never".` | Wrong prefix mode | Use one of the three |
| `<name> is not JSON. Set it to a JSON list of countries, such as [{"code":"at","languages":["de"],"defaultLanguage":"de"}].` or `<name> is not a list of countries: <reason>.` | Wrong `VITRANT_COUNTRIES` | Fix the JSON |
| `<name> is "<value>". Set it to a whole number of milliseconds above zero.` | Wrong `VITRANT_TABLE_TTL_MS` | Set a number |
| `<name> has <n> characters. Set it to a secret of at least 16 characters.` | Short assignment secret | Use a longer one |
| `VITRANT_ASSIGNMENT_SECRET_PREVIOUS is set and VITRANT_ASSIGNMENT_SECRET is not. Set VITRANT_ASSIGNMENT_SECRET to the new secret.` | Missing current secret | Set it |
| `<name> is "<value>". Set it to the name of a header, such as x-country.` | Wrong header variable | Name a header |
| `VITRANT_SITE_URL: <reason>`, `VITRANT_URL: <reason>`, `VITRANT_COUNTRY: <reason>`, `VITRANT_FORMER_LOCALE_PARAMETER: <reason>` | The value does not fit the site | Follow the reason |
| `The Vitrant module needs at least one admin origin. Set "adminOrigins" or VITRANT_ADMIN_ORIGINS.` | Empty list | Name the admin origin |
| `VITRANT_SITES is set, and this deployment was built without the mode "by-address", ...` | Variable at start only | Build with it too |
| `VITRANT_SITES is "<value>". The one mode is "by-address". ...` | Wrong value | Use `by-address` or remove it |
| `The option "siteOverrides" is not an object. ...`, `VITRANT_SITE_OVERRIDES is not a JSON object. ...`, `The override "<host>" must name a site. ...` | Wrong override | Follow the example in the message |
| `The signal mapping of "<signal>" names "<name>", which is not the name of a header or a parameter.` | Wrong `signalMapping` | Fix the name |
| `This deployment was not built for the mode "by-address". Build with the option "sites" or VITRANT_SITES set.` | `createVitrantSites()` in a one-site build | Build in the mode, or use the one-site server |

### Messages in the server log

| Message | Cause | Fix |
| --- | --- | --- |
| `A page answers 503, because its content could not be read: <reason>` | The content source failed | Check the API address and the API |
| `Site "<id>" does not exist in Vitrant at <url>. Create the site in the admin, or check "siteId" and VITRANT_API_URL.` | Wrong site or API | Fix them |
| `The content API answered <status> for <url>.` | The API failed | Read the API log |
| `The content API returned a snapshot this adapter cannot read: ...` (also for a resolution and a site description) | Version mismatch | Use matching versions |
| `A page holds an experiment, and VITRANT_ASSIGNMENT_SECRET is not set, ...` | No secret | Set it |
| `VITRANT_ASSIGNMENT_SECRET is set and the visitor options have no "consent", so no visitor is put into a group of an experiment. ...` | No `consent` function | See [Consent for experiments](#consent-for-experiments) |
| `VITRANT_WEBHOOK_SECRET is shorter than 16 characters. It works, but a short secret is easier to guess. ...` | A short secret | Use the secret of the admin |
| `<name> is set and VITRANT_TRUST_PROXY is not, so the visitor header it names is not read. ...` | Header variable without trust | Set `VITRANT_TRUST_PROXY=true` behind your proxy |
| `ERROR: Bad Request ("<url>").` and `Header "host" with value "<host>" is not allowed.` | The host is not on the list, and the answer is 400 | See [Allowed hosts](#allowed-hosts) |
| `The menus could not be read. The page shows none. <reason>`, `The settings could not be read. The page shows its defaults. <reason>` | Read failed | Check the API |
| `An image of the block "<type>" asks for the widths ..., which the API refuses with 400. ...` | Undeclared widths | Declare them in `breakpoints` |
| `Unknown block type "<type>"`, `Block "<type>" failed to render.` | See [An unknown block and a failed block](#an-unknown-block-and-a-failed-block) | Fix the block |

### Errors thrown by the adapter

| Message | Cause | Fix |
| --- | --- | --- |
| `This code runs outside a block. Create it in a block that the node list of the Vitrant adapter draws.` | `injectBlockContext()` or `injectBlockNode()` outside a block | Call it in a block |
| `There is no page state. The route of the page sets it before the page component reads it.` | `injectVitrantPage()` on a page without state | Use `VITRANT_PAGE_STATE` on error pages |
| `This node list has no render environment. Draw blocks with *vitrantSnapshotView or *vitrantEditView, or inside a block.` | A node list or slot outside a view | Wrap it in a view |
| `There is no block registry. Add provideVitrantBlocks(registry) to the providers of the application.` | Missing provider | Add it |
| `The registry has no component for the block type "<type>".` | A missing component | Build again, or add the pair |
| `vitrantChildren works inside a component that the components map of a rich text or a table names. Draw the children of an element there.` | `*vitrantChildren` elsewhere | Move it |
| `The tag "<tag>" is not on the list of tags a rich text or a table can draw. Use a name from VITRANT_TAGS or a component.` | Unknown tag in a map | Use a `VITRANT_TAGS` name or a component |
| `A form submission needs the site, the language, and the path of the page. Call submit from a block, or name them in the input.` | `submit()` outside a block | Pass `site`, `locale`, `path` |
| `The page cannot read its settings. Add provideVitrant() to the providers of the application.` | Missing provider | Add it |
| `The page cannot read its settings from /_vitrant/config. Mount the request handler of @vitrant/angular/server before the Angular handler.` | No request handler | Fix `server.ts` |
| `This render has no site. The request handler of the mode "by-address" hands the server of the site on as the request context: call angularApp.handle(request, context) with the context it gives.` | Render without the site | Pass `context` |
| `The harness page needs the manifest of the build. Give vitrantRoutes() the option manifest.`, `No block was named. Name one with ?block=<type>.`, `No block "<type>" is declared. Name one with ?block=<type>.` | Harness use | Follow the text |

### Answers of the request handler

These texts are the bodies or `reason` fields of the routes that the handler answers.

| Answer | Status | Cause |
| --- | --- | --- |
| `The preview link carries no token.` | 400 | `/_vitrant/preview` without `token` |
| `The content source cannot be reached. Try again in a few seconds.` | 503 | The API is down |
| `This address does not take this method.` | 405 | Wrong method |
| `There is nothing at this address.` | 404 | Unknown `/_vitrant/` path |
| `There is no such asset.` / `The asset cannot be read.` | 404 / 502 | Asset route |
| `The file cannot be read.` | 502 | File route |
| `The locale "<locale>" is not served.` | 404 | Unknown language |
| `Send the address of a page of this site.` | 400 | `/_vitrant/resolve` with a wrong address |
| `Send the submission as JSON.` / `The submission is too large.` | 400 / 413 | `/_vitrant/forms`. Limit 64 KB. |
| `The body is too large.` | 413 | `/_vitrant/revalidate`. Limit 256 KB. |
| `This site has no webhook secret, so it accepts no revalidation. Set VITRANT_WEBHOOK_SECRET to the secret of the webhook in the environment of the server, and start the server again.` | 503 | Do what the message says |
| `The call carries no timestamp or signature.`, `The timestamp is too old or too new.`, `The signature does not match.` | 401 | Wrong secret, or clocks differ by more than 5 minutes |
| `The body is not JSON.` | 400 | Wrong call |
| `The search answered <status>.` | | The search failed in the browser |
| `No site answers at this address.` | 404 | Unknown host in multi-site mode, or an unreadable request |
| `The addresses of the sites could not be read.` / `This site is not available.` | 503 | Multi-site: the API or the site is not available |
| `The call names no site this deployment serves.` | 404 | Webhook for an unknown site |

The texts of the admin about the preview canvas are in [How edit mode works](./core/editing.md#how-edit-mode-works).

## API reference

Read this when you need the exact signature of an export.

The entries of `@vitrant/angular`:

| Import path | Use it in | Contents |
| --- | --- | --- |
| `@vitrant/angular` | Browser and server code | Blocks, rendering, page state, head, images, forms, and every name of `@vitrant/core` |
| `@vitrant/angular/router` | Application code | Routes, edit and preview, menus, settings, search, providers |
| `@vitrant/angular/server` | `server.ts`, server configuration, and schema files | Server, request handler, and every name of `@vitrant/core/server` |
| `@vitrant/angular/build` | Node tools only | Build step and command line |
| `@vitrant/angular/conformance` | Tests only | The adapter under the shared conformance tests |

Never import `/server` or `/build` from code that runs in the browser. A schema file is no browser code: only Node loads it.

### Entry @vitrant/angular

#### Directives and components

All are standalone. Add each one that your template uses to `imports`.

| Export | Selector | Inputs |
| --- | --- | --- |
| `VitrantSnapshotView` | `[vitrantSnapshotView]` (structural) | `vitrantSnapshotView: SnapshotViewData`, `renderMode` (default `production`), `route`, `assetBaseUrl`, `experiments` |
| `VitrantEditView` | `[vitrantEditView]` (structural) | `vitrantEditView: EditSession`, `site: EditViewSite` |
| `VitrantSlot` | `[vitrantSlot]` (structural) | `vitrantSlot: string`, `annotated: boolean` (default `false`) |
| `VitrantSlotContainer` | `[vitrantSlotContainer]` | `vitrantSlotContainer: string` |
| `VitrantField` | `[vitrantField]` | `vitrantField: string` |
| `VitrantNodeList` | `[vitrantNodeList]` (structural, inside a block) | `vitrantNodeList: readonly ProjectedNode[]` |
| `VitrantRichText` | `[vitrantRichText]` (structural) | `vitrantRichText: unknown`, `components?: RichTextComponents` |
| `VitrantTable` | `[vitrantTable]` (structural) | `vitrantTable: unknown`, `components?: TableComponents` |
| `VitrantChildren` | `[vitrantChildren]` (structural) | None |
| `VitrantImageElement` | `img[vitrantImage]` | `vitrantImage: unknown`, `vitrantImageOptions?: VitrantImageOptions` |
| `VitrantEmbedFrameElement` | `iframe[vitrantEmbedFrame]` | `vitrantEmbedFrame: VitrantEmbedFrame \| undefined` |
| `VitrantEditBox` | `vitrant-edit-box` | `nodes: readonly ProjectedNode[]`. Used by the adapter. |
| `VitrantPlaceholder` | `vitrant-placeholder` | `text: string`. Used by the adapter. |

#### Functions

```text
injectVitrantPage(): Signal<VitrantPageState>
injectVitrantExperiments(): Signal<VitrantExperiments>
injectVitrantLanguageVersions(): Signal<readonly VitrantLanguageVersion[]>
injectVitrantCountryVersions(): Signal<readonly VitrantCountryVersion[]>
injectBlockContext(): BlockContext
injectBlockNode(): Signal<ProjectedNode>
injectRenderEnvironment()                 the environment of the view, for vitrantImageAttributes()
provideVitrantBlocks(registry: BlockRegistry): EnvironmentProviders
createBlockRegistry(components: Readonly<Record<string, BlockComponent>>): BlockRegistry
mergeBlockRegistries(...registries: readonly BlockRegistry[]): BlockRegistry
injectVitrantImage(reference: Signal<unknown>, options?: MaybeSignal<VitrantImageOptions | undefined>): Signal<VitrantImage | undefined>
vitrantImageAttributes(environment, reference: unknown, options?: VitrantImageOptions, blockType?: string): VitrantImage | undefined
provideVitrantImageWidths(table: ImageWidthTable, warn?: (message: string) => void): EnvironmentProviders
injectVitrantEmbed(address: Signal<string | undefined>, options?: MaybeSignal<VitrantEmbedOptions>): Signal<VitrantEmbed>
provideVitrantConsent(hook: VitrantConsentHook): EnvironmentProviders
provideVitrantEmbedProviders(registry: Registry<EmbedProvider>): EnvironmentProviders
injectVitrantFormSubmit(endpoint?: string, options?: { fetch?: typeof fetch }): VitrantFormSubmit
injectVitrantFormInput(key: string): Signal<FormInputValue | undefined>   the form-input field key of the current block
vitrantHeadEntries(head: VitrantHead): VitrantHeadEntries
describeDraftIssues(issues: readonly VitrantDraftIssue[]): string
hasText(value: unknown): value is string
```

The form input helpers `formInputAttributes`, `formInputProblems`, `formDefinitionOf`, `readFormValues`, and the types `FormInputValue`, `FormInputProblem`, and `FormInputSetting` come from `@vitrant/core`. This entry exports them too.

`VitrantHeadService` is an injectable with `apply(head: VitrantHead): void` and `clear(): void`.

`vitrantHeadEntries()` returns `{ title, lang, meta, links, scripts }`, for a head that you write yourself, for example into a feed. A `links` item is `{ rel: 'canonical' | 'alternate', href, hreflang? }`. A `meta` item is `{ name?, property?, content }`. A `scripts` item is `{ type: 'application/ld+json', text }`.

`vitrantImageAttributes()` builds image data outside a signal, for example in a method of a child component of a block:

```ts
import { Component, computed, input } from '@angular/core'
import { vitrantImageAttributes, injectRenderEnvironment } from '@vitrant/angular'

@Component({
  selector: 'app-thumbnails',
  template: `
    @for (image of thumbnails(); track $index) {
      <img [src]="image.attributes.src" [alt]="image.attributes.alt" loading="lazy" />
    }
  `,
})
export class Thumbnails {
  private readonly environment = injectRenderEnvironment()
  readonly images = input.required<readonly unknown[]>()
  protected readonly thumbnails = computed(() =>
    this.images().flatMap((reference) => vitrantImageAttributes(this.environment, reference, { widths: [320] }) ?? []),
  )
}
```

#### Values and tokens

| Export | Type | Meaning |
| --- | --- | --- |
| `VITRANT_TAGS` | tuple of tag names | The tags that a rich text or table map can name |
| `DEFAULT_RICH_TEXT_COMPONENTS` | `RichTextComponents` | The default map |
| `DEFAULT_TABLE_COMPONENTS` | `TableComponents` | The default map |
| `VITRANT_FORMS_ENDPOINT` | `'/_vitrant/forms'` | The default form endpoint |
| `VITRANT_PAGE_STATE` | `InjectionToken<WritableSignal<VitrantPageState \| undefined>>` | The state of the page. Read it, never set it. |
| `VITRANT_PAGE_EXPERIMENTS` | `InjectionToken<WritableSignal<VitrantExperiments>>` | The parts of the page |
| `VITRANT_BLOCK_CONTEXT`, `VITRANT_BLOCK_NODE` | `InjectionToken` | The values of the current block |
| `VITRANT_BLOCK_REGISTRY` | `InjectionToken<BlockRegistry>` | The registry |
| `VITRANT_IMAGE_WIDTHS` | `InjectionToken` | The width policy |
| `VITRANT_CONSENT` | `InjectionToken<VitrantConsentHook>` | The consent hook |
| `VITRANT_EMBED_PROVIDERS` | `InjectionToken<Registry<EmbedProvider>>` | The provider registry |
| `VITRANT_RENDER_ENVIRONMENT` | `InjectionToken` | The environment of the view |
| `VITRANT_RENDER_REPORTER` | `InjectionToken<RenderReporter>` | Provide it to observe failed and unknown blocks |

Provide a reporter to count render failures:

```ts
import type { Provider } from '@angular/core'
import { VITRANT_RENDER_REPORTER, type RenderReporter } from '@vitrant/angular'

const reporter: RenderReporter = {
  error: (error, node) => console.error(`block ${node.type} failed`, error),
  unknown: (node) => console.warn(`block ${node.type} has no component`),
}

export const renderReporterProvider: Provider = { provide: VITRANT_RENDER_REPORTER, useValue: reporter }
```

#### Types

`BlockComponent`, `BlockInputs`, `BlockRegistry`, `BlockContext`, `ProjectedNode`, `EditViewSite` (`{ siteId, locale, route, assetBaseUrl?, headings? }`), `SnapshotViewData` (`siteId`, `locale`, `path`, `root`, `links`, `headings`, `properties`, `assets` of a snapshot), `VitrantExperiments`, `VitrantPageState`, `VitrantHead`, `VitrantDraftIssue`, `VitrantPreviewLaunch`, `VitrantLanguageVersion`, `VitrantCountryVersion`, `VitrantImage`, `VitrantImageAttributes`, `VitrantImageOptions`, `MaybeSignal<T>` (`T` or `Signal<T>`), `VitrantEmbed`, `VitrantEmbedState`, `VitrantEmbedFrame`, `VitrantEmbedOptions`, `VitrantConsentHook`, `VitrantFormSubmit`, `VitrantFormSubmitInput`, `VitrantFormSubmitOptions`, `FormSubmitPayload`, `FormSubmitResult`, `VitrantHeadEntries`, `VitrantLinkEntry`, `VitrantMetaEntry`, `VitrantScriptEntry`, `RenderReporter`, `RichTextComponents`, `TableComponents`, `VitrantRendering` (`VitrantTag` or a component type), `VitrantTag`.

### Entry @vitrant/angular/router

```text
vitrantRoutes(options: VitrantRoutesOptions): Routes
vitrantServerRouteTable(specs: readonly VitrantServerRouteSpec[]): ServerRoute[]
vitrantPrerenderParams(route: VitrantServerRouteSpec, specs: readonly VitrantServerRouteSpec[]): () => Promise<Record<string, string>[]>
provideVitrant(): EnvironmentProviders
provideVitrantServer(server: VitrantServer): EnvironmentProviders
provideVitrantSiteServer(fallback: VitrantServer): EnvironmentProviders
injectVitrantConfig(): VitrantPublicConfig
injectVitrantMenus(locale?: MaybeSignal<string>): Signal<VitrantMenus>
injectVitrantSettings(locale?: MaybeSignal<string>): Signal<SiteSettings>
injectVitrantSearch(locale?: MaybeSignal<string>): VitrantSearch
injectVitrantEditing(): VitrantEditing
injectVitrantPreviewState(): Signal<{ isPreview, leaveUrl, issues, viewedAs?, launch?, sitePreview }>
injectVitrantPreviewEnd(): Signal<'launch-closed' | 'preview-ended' | undefined>
injectVitrantAddress(): (address: string) => string
vitrantSettingsAssetUrl(settings, reference): string | undefined
vitrantSettingsLink(settings, reference): ResolvedLink | undefined
```

| Export | Kind | Meaning |
| --- | --- | --- |
| `VitrantRoutesOptions` | type | See [The routes](#the-routes) |
| `VitrantRouteHost` | component | The route component that draws your page, not-found, or ended component |
| `VitrantRouteResult` | type | `page`, `not-found` (with `NotFoundInputs`), `ended` (with `code`), `unavailable`, `redirect`. In the route data key `vitrant`. |
| `NotFoundInputs`, `NotFoundPlace` | types | The inputs of your not-found component |
| `vitrantPageResolver`, `vitrantNotFoundResolver`, `vitrantEntryPreviewResolver`, `vitrantSitePreviewResolver` | `ResolveFn<VitrantRouteResult>` | The resolvers of the Vitrant routes. `vitrantRoutes()` uses them. |
| `VitrantEditPage` | component | The default edit page |
| `VitrantEditing` | class | `session`, `site`, `status` signals |
| `VitrantHarnessPage` | component | The harness |
| `VitrantMenus`, `VitrantSearch` | types | See [Menus](#menus) and [Search](#search) |
| `VITRANT_SERVER` | `InjectionToken` | The server of a server render, `null` in the browser |
| `VitrantPublicConfig`, `VitrantRenderMode` (`prerender`, `server`, `client`), `VitrantServerRouteSpec` (`{ path, renderMode, headers }`) | types | |

`injectVitrantConfig()` gives the public settings in a component:

```ts
import { Component, computed } from '@angular/core'
import { injectVitrantConfig } from '@vitrant/angular/router'

@Component({ selector: 'app-build-id', template: `<small>{{ id() }}</small>` })
export class BuildId {
  private readonly config = injectVitrantConfig()
  protected readonly id = computed(() => this.config.deploymentId)
}
```

### Entry @vitrant/angular/server

```text
sharedVitrantServer(config: VitrantBuildConfig, env, options?: SharedServerOptions): VitrantServer
createVitrantServer(config: VitrantBuildConfig, env, dependencies?: VitrantServerDependencies): VitrantServer
createVitrantRequestHandler(options: VitrantRequestHandlerOptions): VitrantRequestHandler
createVitrantSites(config: VitrantBuildConfig, env, dependencies?: VitrantSitesDependencies): VitrantSites
createVitrantSiteHandler(options: VitrantSiteHandlerOptions): VitrantSiteHandler
webRequestOf(build: () => Request): Request | Response
vitrantServerSettingsOf(config: VitrantBuildConfig, env): VitrantServerSettings
publicConfigOf(settings: VitrantServerSettings): VitrantPublicConfig
sitemapXmlOf(entries): string
robotsTextOf(origin: string | undefined, basePath: string): string
NO_SITE_MESSAGE = 'No site answers at this address.'
```

`env` is a record of variables, normally `process.env`.

| Export | Meaning |
| --- | --- |
| `sharedVitrantServer()` | One server per deployment id in a process. Use it in `server.ts` and in the server configuration. `SharedServerOptions`: `exitCodeOnError` (default `false`: it throws), `visitors`, `sources`, `extensionName`, `recordDeadlineMs`. |
| `createVitrantServer()` | A new server each call. `VitrantServerDependencies`: `source`, `send` (fetch), `now`, `visitors`, `randomBytes`, `revalidated(event)`, `sources`, `extensionName`, `recordDeadlineMs`. For tests and special servers. |
| `createVitrantRequestHandler()` | `VitrantRequestHandlerOptions`: `server`, `render(request)`, `purge?`. The result is `(request, reach?) => Promise<Response \| null>`. `reach` is the servers of the other addresses of a site. |
| `createVitrantSites()` | `VitrantSites`: `settings`, `resolve(request)`, `step(request)`, `clear()`. `VitrantSitesDependencies`: `addresses`, `descriptions`, `send`, `now`, `visitors`, `sourceOf`, `warn`. |
| `createVitrantSiteHandler()` | `VitrantSiteHandlerOptions`: `render(request, context)`, `purge?`. The result is `(request, site) => Promise<Response \| null>`. |
| `webRequestOf()` | Returns the request, or a 404 response when the platform cannot build it |
| `vitrantServerSettingsOf()` | The settings that a server runs with |
| `sitemapXmlOf()`, `robotsTextOf()` | The texts of the two files, for a server of your own |

| Type | Meaning |
| --- | --- |
| `VitrantServer` | `settings`, `source` (the content source), `site`, `lookups`, `tables`, `files`, `publicConfig`, `send`, `now`, `revalidated?` |
| `VitrantBuildConfig` | The generated `vitrantBuild` |
| `VitrantServerSettings` | `VitrantBuildConfig` with the variables applied: also `webhookSecret`, `extensionSecret`, `trustProxy`, `tableTtlMs`, `assignmentSecrets`, `countryHeader`, `segmentsHeader`, `fileBaseUrl`, `siteKey` |
| `VitrantSite` | `{ key, resolution, server, reach? }` |
| `VitrantSiteStep` | `{ kind: 'answer', response }`, `{ kind: 'site', site, address, request? }`, or `{ kind: 'free' }` |
| `VitrantRequestContext` | The context that `angularApp.handle()` gets for a site |
| `PurgeHook`, `PurgeSite` | `(paths, site?) => void \| Promise<void>`, `{ siteId, prefix, origin? }` |
| `VitrantVisitorOptions` | See [Rules about the visitor](#rules-about-the-visitor) |
| `VitrantRequestHandler`, `VitrantRequestHandlerOptions`, `VitrantSiteHandler`, `VitrantSiteHandlerOptions`, `VitrantServerDependencies`, `VitrantSitesDependencies`, `SharedServerOptions`, `VitrantPublicConfig` | As above |

Routes that the handler answers:

| Route | Answers | Cache | Called by |
| --- | --- | --- | --- |
| `GET /sitemap.xml`, `GET /robots.txt` | Sitemap and robots | `max-age=0, must-revalidate` | Crawlers |
| `GET /_vitrant/preview?token=&to=` | Sets the preview cookie, redirects with 303 | `no-store` | Admin, shared links |
| `GET /_vitrant/leave-preview?to=` | Removes the cookie, redirects | `no-store` | Preview notice |
| `POST /_vitrant/revalidate` | `{ ok, event, paths, locales }` | `no-store` | Vitrant webhook |
| `GET /_vitrant/extension`, `POST /_vitrant/extension/record-source/search`, `POST /_vitrant/extension/record-source/get`, `POST /_vitrant/extension/form-destination/submit` | The description of the record sources and form destinations, or their answers. 401 for every refused call | `no-store` | The Vitrant API |
| `GET /_vitrant/menus?locale=` | The menus | `no-store`, or the visitor headers | Browser |
| `GET /_vitrant/settings?locale=` | `{ settings }` | `no-store` | Browser |
| `GET /_vitrant/files` | The file table | `no-store` | Adapter |
| `GET /_vitrant/search?q=&locale=&limit=` | Search hits | `no-store` | Browser |
| `POST /_vitrant/forms` | Relays a submission to the API | `no-store` | Form blocks |
| `GET /_vitrant/assets/**` | A proxied asset, with range requests | The `cache-control` of the API | Browser |
| `GET /_vitrant/config` | The public settings | `no-store` | Browser |
| `GET /_vitrant/resolve?address=` | The decision of a page for a client navigation | The mode of the page | Router |

`OPTIONS` answers 204.

### Entry @vitrant/angular/build

```text
runVitrantBuildStep(run: VitrantBuildRun): Promise<VitrantBuildResult>
pushBuildManifest(result: VitrantBuildResult, options: VitrantBuildOptions): Promise<void>
startVitrantWatch(run): Promise<VitrantWatch>          run: { projectRoot, options, env, log, onSynced? }
syncsManifest(env, apiUrl: string): boolean
vitrantBuildOptionsOf(given: VitrantProjectOptions, env, application: { staticOutput: boolean; baseHref?: string }): VitrantBuildOptions
workspaceProjectOf(directory: string, requested?: string): Promise<WorkspaceProject>
vitrantServerRoutes(delivery, site: ServerRouteSite, options?: { staticOutput?: boolean; sites?: boolean }): readonly VitrantServerRouteSpec[]
vitrantDeliverySupport(options?: { staticOutput?: boolean; sites?: boolean })
registrySourceOf(registryFile: string, entries: readonly BlockComponentEntry[]): string
componentClassOf(source: string): string | undefined
runCli(args: readonly string[], env?): Promise<number>
COMMANDS: readonly string[]
```

Types: `BuildLog` (`(level, text) => void`), `VitrantBuildRun` (`projectRoot`, `options`, `env`, `mode`, `log`, `deploymentId?`, `fetch?`), `VitrantBuildResult` (`manifest`, `config`, `routes`, `written`), `VitrantBuildOptions`, `VitrantProjectOptions` (the `vitrant` options of `angular.json`), `BlockComponentEntry`, `ServerRouteSite`, `VitrantServerRouteSpec`, `VitrantWatch` (`close()`, `settled()`), `WorkspaceProject` (`name`, `root`, `vitrant`, `staticOutput`, `baseHref`).

### Entry @vitrant/angular/conformance

For a project that tests the Angular binding with `@vitrant/devkit/conformance`. A site project does not need it.

| Export | Meaning |
| --- | --- |
| `createAngularAdapter(options)` | The binding as an adapter under test. `options`: `registry`, `entryId`, `zone?`, `incrementalHydration?`. It adds `errors()` and `clearErrors()`. |
| `applyPatch(roots, patch, entryId)` | Applies a tree patch to projected nodes |
| `conformanceBlockRegistry` | The fixture blocks of the conformance cases |
| `FRAMEWORK_ATTRIBUTES` | Attributes that Angular itself writes |
| `ANGULAR_ADAPTER_NAME` | `'adapter-angular'` |
| `AngularAdapter`, `AngularAdapterOptions` | Types |

### Builders

| Builder | Options |
| --- | --- |
| `@vitrant/angular:application` | Every option of `@angular/build:application`, plus `vitrant` |
| `@vitrant/angular:dev-server` | The options below, plus `vitrant` |

| Dev server option | Default | Effect |
| --- | --- | --- |
| `buildTarget` | Required | The build target |
| `port` | `4200` | Port |
| `host` | `localhost` | Host |
| `proxyConfig`, `ssl`, `sslKey`, `sslCert`, `define`, `headers`, `open`, `verbose`, `servePath`, `hmr`, `poll`, `inspect` | As Angular | As Angular |
| `allowedHosts` | `[]` | As Angular |
| `liveReload`, `watch` | `true` | As Angular |
| `prebundle` | `true` | `true` or `{ exclude }`. The `@vitrant` packages, `cookie`, and `zod` are always excluded. |

The `vitrant` options of the two builders are the [table above](#the-vitrant-options). The dev server takes the `vitrant` options of the build target. A key in the `vitrant` options of the dev server replaces the same key.
