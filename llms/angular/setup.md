# Angular frontend

These files together show how to build an Angular website for Vitrant with `@vitrant/angular`: Angular CLI, server rendering with `@angular/ssr`, standalone components, and signals. Read [core/overview.md](../core/overview.md) first for the parts of Vitrant and the words. Then start with this file and read it from the top the first time. Use [Troubleshooting](ship.md#troubleshooting) and [API reference](api-reference.md#api-reference) later.

The Angular docs are split into topic files. This file is the first. The others are [page.md](page.md), [blocks.md](blocks.md), [render.md](render.md), [templates.md](templates.md), [site.md](site.md), [ship.md](ship.md), [api-reference.md](api-reference.md). [llms.txt](../llms.txt) says when to read each one.

## Contents

- [What you build](#what-you-build)
- [Requirements](#requirements)
- [Set up the project](#set-up-the-project)
- [Environment variables](#environment-variables)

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
| npm | 11.21.3 or later. Node.js 24.24.0 comes with npm 11.21.3. Any package manager works. The commands in these files use npm. |
| RxJS | 7.4 or later in the 7 line |
| Express | 5 (the Angular generator writes it) |
| zone.js | Optional. The adapter works with zone.js and without it. |

The adapter supports standalone components only. It does not support NgModule declarations of block components.

This guide describes these package versions. Read the versions that you installed from `node_modules/@vitrant/<name>/package.json`.

| Package | Version | Add it to `dependencies` when |
| --- | --- | --- |
| `@vitrant/angular` | 0.41.0 | `dependencies`, always. `ng add` does it. |
| `@vitrant/devkit` | The version of `@vitrant/angular` | `devDependencies`, only for the checks in CI. |

Your code imports no other Vitrant package. The main entry of `@vitrant/angular` also exports every name of `@vitrant/core`, and `@vitrant/angular/server` every name of `@vitrant/core/server`.

A schema file runs in Node during the build, and Node cannot load the main entry, which holds Angular components. In a schema file, import types with `import type` from `@vitrant/angular`, and import values from `@vitrant/angular/server`.

The Vitrant API and the admin must be the same release as these packages. See [Versions and compatibility](../core/overview.md#versions-and-compatibility).

You need a running Vitrant install and these facts about it before you start:

| Fact | Where you find it | Used by |
| --- | --- | --- |
| API address, for example `http://127.0.0.1:4400` | The operator | Build and server |
| Site id | The site record in the admin | Build and server |
| Manifest token | Set `VITRANT_MANIFEST_TOKEN` on the container and the frontend. See the Docker setup in the core overview. | Build and dev server |
| Admin origin | The address of the admin in the browser | Server |
| Webhook secret | The admin makes it and shows it once, when you add the webhook | Server |

See [Tokens, secrets, and where they live](../core/overview.md#tokens-secrets-and-where-they-live).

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

npm can warn that `@parcel/watcher`, `esbuild`, `lmdb`, and `msgpackr-extract` have install scripts that `allowScripts` does not cover. The project builds with this warning. See [Troubleshooting](ship.md#troubleshooting).

3. `ng add` creates the folders `src/app/blocks` and `src/app/templates`, and sets `projects.<name>.architect.build.options.vitrant.templates` to `src/app/templates`. For a project that an earlier version of the package set up, run `mkdir -p src/app/blocks src/app/templates` and set that option yourself.

4. Write at least one block ([Write a block](blocks.md#write-a-block)) and one page template ([Templates, menus, settings, and collections](templates.md#templates-menus-settings-and-collections)).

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
| `angular.json` | Build builder becomes `@vitrant/angular:application`. Serve builder becomes `@vitrant/angular:dev-server`. Adds the `vitrant` options with `siteId`, `frontendId`, `templates` set to `src/app/templates`, and `apiUrl` when given. An existing value stays. Adds `localhost` and `127.0.0.1` to `security.allowedHosts`. Raises the `initial` budget of `ng new` from 500 kB and 1 MB to 1.2 MB and 1.5 MB, see [Bundle size](ship.md#bundle-size). Another budget stays. |
| `src/server.ts` | Adds the request handler of Vitrant before the Angular middleware. |
| `src/app/app.config.ts` | Adds `provideVitrant()` and `provideVitrantBlocks(vitrantRegistry)`. Changes `provideClientHydration()` to `provideClientHydration(withEventReplay())`. |
| `src/app/app.config.server.ts` | Adds `provideVitrantServer(sharedVitrantServer(vitrantBuild, process.env, { visitors: visitorOptions }))`. |
| `src/app/app.routes.ts` | Sets the routes to `vitrantRoutes(...)`, only when the routes are an empty list. |
| `src/app/app.routes.server.ts` | Sets the server routes to `vitrantServerRouteTable(vitrantServerRouteList)`. |
| `.gitignore` | Adds `src/generated/` and `.vitrant/`. |

It writes these files only when they do not exist.

| File | Content |
| --- | --- |
| `src/app/vitrant/entry-page.ts` | A starter page that draws the blocks. It does not write the head of the page. Replace it, see [The page component](page.md#the-page-component). |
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
        ... the files of the other blocks
      templates/
        landing.schema.json
        menu.schema.json
        ... the files of the other templates
```

### TypeScript settings

The samples in these files that name a file import local modules with the extension `.ts`, for example `from './app.config.ts'`. To copy them as they are, set these compiler options in `tsconfig.json`. Without them, remove the extension from the local imports.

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

For an application below a base path (`baseHref`), serve the static files below that path. The next sample does that, and it also serves [several sites](site.md#several-sites). It works without the multi-site mode too.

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
| `provideVitrant()` | Yes | Gives the application the public settings of Vitrant: from the server, from the transfer state, or from `/_vitrant/config`. It also writes `<html lang>` on every page. |
| `provideVitrantBlocks(vitrantRegistry)` | Yes | Maps each block type to your component. |
| `provideRouter(routes)` | Yes | The routes of `vitrantRoutes()`. |
| `provideClientHydration(withEventReplay())` | Yes | Hydration. Event replay keeps a click that came before the browser code loaded. |
| `provideSiteImageWidths(...)` | Recommended | Your wrapper around `provideVitrantImageWidths()`, see [Images](render.md#images). |
| `provideSiteConsent()` | When you embed content | Your consent store, see [Embeds](render.md#embeds). |
| `provideSiteEmbedProviders()` | No | The adapter uses all built-in providers without it. See [Embeds](render.md#embeds). |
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

`app.config.server.ts` adds server rendering, the server of Vitrant, and the switch of the cookie banner of [Consent for experiments](site.md#consent-for-experiments).

```ts file=src/app/app.config.server.ts
import { type ApplicationConfig, mergeApplicationConfig } from '@angular/core'
import { provideServerRendering, withRoutes } from '@angular/ssr'
import { provideVitrantServer, provideVitrantSiteServer } from '@vitrant/angular/router'
import { sharedVitrantServer } from '@vitrant/angular/server'
import { vitrantBuild } from '../generated/vitrant-build.ts'
import { appConfig } from './app.config.ts'
import { serverRoutes } from './app.routes.server.ts'
import { provideConsentBanner } from './vitrant/consent-banner.ts'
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
    provideConsentBanner(process.env),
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

Never add a route of your own below `_vitrant/`. A route of your own that is not a Vitrant page goes before the Vitrant routes in the list, and the request handler must also let it pass: see [Troubleshooting](ship.md#troubleshooting).

Add no route with the path `**` before the Vitrant routes, and no `**` route in a parent route with an empty path before them. The router uses the first route that matches, so such a route answers every address and no page of Vitrant shows. When the server of the application starts, `provideVitrant()` prints a warning once that names the route, for example `The route "**" of NotFoundPage comes before the routes of Vitrant and answers every address, so no page of Vitrant shows.` In a static output it prints at the build. Remove the route, or make it a child of a route with a fixed path that the CMS has no pages under, such as `blog`. The last route of Vitrant answers every other address and draws your `notFound` component. The same holds for a route with one parameter, such as `:slug`, before them or in a parent route with an empty path: it takes every address with one part, such as `/about`, and every top-level page of Vitrant is hidden. The warning names the route and the addresses. Remove the route, or move it under a fixed path that the CMS has no pages under, such as `blog/:slug`. A route under a fixed path, such as `blog/:slug`, or a `**` route in a parent route with the path `blog`, takes the addresses under that path from Vitrant and gives no warning. Vitrant then shows no page under that path.

`app.routes.server.ts` maps the generated list to the render modes of `@angular/ssr`.

```ts file=src/app/app.routes.server.ts
import type { ServerRoute } from '@angular/ssr'
import { vitrantServerRouteTable } from '@vitrant/angular/router'
import { vitrantServerRouteList } from '../generated/vitrant-routes.ts'

export const serverRoutes: ServerRoute[] = vitrantServerRouteTable(vitrantServerRouteList)
```

Do not write render modes by hand. Set them with the `delivery` option, see [Delivery modes and caching](site.md#delivery-modes-and-caching).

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
| `source` | `api` or `snapshot` | `api` | Where the server reads content. See [Content sources](../core/delivery/sources.md#content-sources). | `VITRANT_SOURCE` |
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
| `delivery` | object | `{"defaultMode":"prerendered"}` | Render modes per route, see [Delivery modes and caching](site.md#delivery-modes-and-caching) | None |
| `search` | `{ "mode": "off" \| "published" \| "server", "resultsPath"?: string }` | `{"mode":"off"}` | The site search | None |
| `environment` | string | None | The environment name that the build and the dev sync send with the manifest | None |
| `adminOrigins` | list of origins | Local defaults and the origin of the API | Who may frame the edit page | `VITRANT_ADMIN_ORIGINS` (comma list, at server start) |
| `canvasWidth` | integer 320 to 3840 | None | The desktop width of the editing canvas | None |
| `pushManifest` | boolean | `false` | Push and activate the manifest after a successful build | `VITRANT_PUSH_MANIFEST` |
| `blocks` | folder | `src/app/blocks` | The folder of the block pairs | None |
| `templates` | folder | None | The folder of the templates. Without it the manifest has no templates, editors cannot create a page, and the build step warns. `ng add` writes `src/app/templates`. | None |
| `generated` | folder | `src/generated` | Where the build writes its modules | None |
| `basePath` | string | The `baseHref` of the build, else empty | The path below which the site is served. It must equal the Vitrant field **Path after the domain**, see [A site below a path](ship.md#a-site-below-a-path) | None |
| `collections` | list of `{ key, label, templates, defaultSort?, columns? }` | None | Collections that editors browse | None |
| `requires` | `{ fieldTypes?, conditionTypes?, querySources?, embedProviders? }` | None | Registry keys that the manifest pins. `requires.embedProviders` is a hard need: a site that does not allow one of these providers refuses your manifest. Leave it out. | None |
| `sources` | file | first of `sources.ts`, `sources.mts`, `sources.js`, `sources.mjs` in `src/app/vitrant` | The file that exports the record sources, see [Record sources](site.md#record-sources) | None |
| `extensionName` | string | the `frontendId` | The name of the extension for `ng serve` and for `/_vitrant/extension` | None |
| `sectionStyles` | list | None | Section styles of your frontend, see [Layouts and section styles](../core/content-model.md#layouts-and-section-styles) | None |
| `design` | object | None | **Site Design** of the theme library. Never set it: `ng build` stops | None |
| `sites` | `by-address` | None | One deployment serves every site, see [Several sites](site.md#several-sites) | `VITRANT_SITES` |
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
| `VITRANT_READ_DEADLINE_MS` | No | `2500` | Milliseconds from 100 to 60000 that a read of the API may wait for an answer when a visitor asks. The build and the prerender wait 30000, or this value when it is longer. Build and start. | `4000` |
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
| `NG_ALLOWED_HOSTS` | In production | The `security.allowedHosts` of the build, which Angular always adds | Angular: every host name that the deployment answers to, separated by commas. Bare names only, with no scheme, port, or path. Start, and read once: restart after a change. A host that is not on the list gets 400. See [Allowed hosts](ship.md#allowed-hosts). | `www.example.com,example.com` |
| `NG_TRUST_PROXY_HEADERS` | No | Angular default | Angular: which forwarded headers to trust. Never list `x-forwarded-prefix` in the multi-site mode. | |

`VITRANT_FRONTEND_ID` and `VITRANT_DEPLOYMENT_ID` are written into the build. All other values that the build and the server both read can change at start without a new build.

The browser gets only the public settings, from the transfer state or `GET /_vitrant/config`: `siteId`, `frontendId`, `deploymentId`, `locales`, `defaultLocale`, `localePrefix`, `localeParameter`, `formerLocaleParameter`, `countries`, `country`, `url`, `siteUrl`, `notFoundPath`, `assetBaseUrl`, `basePath`, `staticOutput`, `adminOrigins`, and `search`. The API address, the webhook secret, and the snapshot folder stay on the server.

`assetBaseUrl` reaches the browser. By default it contains the API address. When the API is not open to visitors, set `VITRANT_ASSET_BASE_URL` to a public address that serves the asset route of the API.

To verify: start the server and read `/_vitrant/config`. It shows the values that the server runs with.
