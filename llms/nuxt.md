# Build a Nuxt frontend

This file is the instruction and the reference for a Nuxt frontend of Vitrant. It uses the package `@vitrant/vue` and its Nuxt module `@vitrant/vue/nuxt`. Read [core/overview.md](core/overview.md) first. It explains the parts of Vitrant and the words this file uses. Read [core/content-model.md](core/content-model.md) for schemas and [core/editing.md](core/editing.md) for the controls of the editor.

For a remote development API, set `VITRANT_SYNC_MANIFEST=true` or set `syncManifest: true` in the Nuxt module. On save, the API activates a compatible schema immediately. The visible admin follows it at its next five-second check.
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
- [Verify your frontend](#verify-your-frontend)
- [Troubleshooting](#troubleshooting)
- [API reference](#api-reference)

## What you build

Read this when you start a project or plan the work.

You build one Nuxt app. Editors change its content in the admin of Vitrant. Visitors read the published content from your app. The admin shows your app in a frame, so an editor edits your real page.

| You write | The module gives you |
| --- | --- |
| Blocks: a schema file and a Vue component for each | The manifest, built from the schemas, and its push to Vitrant |
| Templates: the page types, menus, settings, and file routes | The catch-all page that resolves every address |
| `app/vitrant/EntryPage.vue`: the layout around a page | The edit page, the preview pages, and the site preview |
| `app/vitrant/EditFrame.vue`: the same layout around the edited tree | Server routes below `/_vitrant` |
| `app/error.vue`, header, footer, styles | Redirects, file routes, route rules, the head data |
| Server routes for `sitemap.xml` and `robots.txt` | The data for these two files |

### Build in this order

1. Set up the project and connect it to Vitrant. See [Set up the project](#set-up-the-project).
2. Write `EntryPage.vue`, `EditFrame.vue`, and `error.vue`. See [The page and the edit frame](#the-page-and-the-edit-frame).
3. Write one block and one page template. Publish a page. See [Write a block](#write-a-block).
4. Add menus and settings, so the header and the footer come from Vitrant.
5. Add the other blocks.
6. Add the features the site needs: languages, search, files, forms, embeds.
7. Run the checks in [Verify your frontend](#verify-your-frontend).

### Rules that always apply

- Always make every visible text, image, and link a field of a block, a template, the settings, or a menu. An editor cannot change a value that your code holds. Fixed interface words, such as **Leave preview**, can stay in your code in each language of the site.
- Always spread `annotate()` on the outer element of a block. The editor cannot select a block without it.
- Always render an annotated element for a block in edit mode, even when the block has no content.
- Always check the type of a value in `node.props` before you use it. A draft can hold an empty or a wrong value.
- Always resolve a link with `context.resolveLink()` and an image with `useVitrantImage()` or `vitrantImageOf()`. A URL that you build yourself has no signature and breaks after a rename.
- Always call `useHead(page.head)` in `EntryPage.vue`.
- Always show the preview notice with its leave link.
- Never add `app/pages/index.vue`. It takes the root address away from Vitrant.
- Never fetch content, read the router, or read a store inside a block, except where this file shows it. The same block renders on the edit page, where the route is `/_vitrant/edit`.
- Never use a CSS class that starts with `vitrant-` or an attribute that starts with `data-vitrant-`. The prefixes belong to the adapter.
- Never put a secret into a field of the settings, into `runtimeConfig.public`, or into a block.
- Never write a route below `/_vitrant`, `/admin`, `/api`, `/_preview`, or `/.well-known`. These addresses are reserved.

## Requirements

Read this when you install the tools.

| Item | Version | Note |
| --- | --- | --- |
| Node.js | 24.24.0 or later | Older releases have security defects |
| pnpm | 11 or later | `corepack enable` gives it |
| `nuxt` | 4.7.0 or later, below 5 | Nuxt 4.6.2 to 4.6.4 fail the production build with `EXTERNAL_MODULES_CANNOT_BE_TRANSFORMED_TO_MODULES` for `unctx`, when a Nuxt module comes from `node_modules`. Nuxt fixed it in 4.7.0 |
| `vue` | 3.5 or later | |
| `vue-router` | 5 | The version that Nuxt 4.7 uses |
| `typescript` | `~6.0.3` | The Vue compiler does not work with TypeScript 7 |
| `@vitrant/vue` | 0.36 | This file describes this version. Blocks import their types and helpers from it |
| `@vitrant/devkit` | 0.36 | Optional. The command line for lint and push, and checks of served pages for your tests |
| Vitrant API and admin | 0.36 | The install that this adapter version comes with |

Take these facts from the Vitrant install and its operator before you start. Do not guess them.

| Fact | Where it comes from |
| --- | --- |
| API address | The address of the API. A standalone install on your machine answers at `http://127.0.0.1:4400` |
| Admin address | The API address with `/admin/` |
| An admin account | The operator, or the first visit of the admin on a new install |
| Manifest token | Set `VITRANT_MANIFEST_TOKEN` on the container and the frontend. See the Docker setup in the core overview. |

See [core/overview.md](core/overview.md#versions-and-compatibility) for the compatibility rules.

## Set up the project

Read this when you create the project, or when Vitrant does not see it.

### Create the project and install the packages

1. Create a Nuxt project. Use a folder name in lower case.

```bash
pnpm create nuxt my-site
cd my-site
```

2. Write `pnpm-workspace.yaml` in the project folder. pnpm 11 stops a clean install with `ERR_PNPM_IGNORED_BUILDS` until you allow or refuse every dependency that has a build script. In this project that is `esbuild`, and it needs its script.

```text
allowBuilds:
  esbuild: true
```

If the install names another package, add it below `allowBuilds` with `true` to run its script or `false` to skip it.

3. Install the packages.

```bash
pnpm add @vitrant/vue
pnpm add -D typescript@~6.0.3 @types/node vue-tsc
```

4. Replace the starter content of `app/app.vue` (see below) and remove any `app/pages/index.vue`.
5. Keep the `tsconfig.json` in the project folder. `pnpm create nuxt` writes it. If your project has none, write this one. Without it, `nuxt typecheck` prints the help text of TypeScript and exits with 1.

```json
{
  "files": [],
  "references": [
    { "path": "./.nuxt/tsconfig.app.json" },
    { "path": "./.nuxt/tsconfig.server.json" },
    { "path": "./.nuxt/tsconfig.shared.json" },
    { "path": "./.nuxt/tsconfig.node.json" }
  ]
}
```

The finished `package.json` looks like this:

```json
{
  "name": "my-site",
  "private": true,
  "type": "module",
  "engines": { "node": ">=24.24.0" },
  "scripts": {
    "build": "nuxt build",
    "dev": "nuxt dev",
    "generate": "nuxt generate",
    "preview": "nuxt preview",
    "postinstall": "nuxt prepare",
    "typecheck": "nuxt typecheck"
  },
  "dependencies": {
    "@vitrant/vue": "^0.36.0",
    "nuxt": "^4.7.0",
    "vue": "^3.5.42",
    "vue-router": "^5.3.0"
  },
  "devDependencies": {
    "@types/node": "^24.0.0",
    "typescript": "~6.0.3",
    "vue-tsc": "^3.0.0"
  }
}
```

Keep the `postinstall` script. `nuxt prepare` writes the generated types and the JSON Schemas of your frontend.

### The configuration

File `nuxt.config.ts`:

```ts
import { TABLE_FIELD_TYPE, tableValueJsonSchema } from '@vitrant/vue'
import { SECTION_STYLES } from './app/blocks/section-styles.ts'

export default defineNuxtConfig({
  compatibilityDate: '2025-07-15',
  modules: ['@vitrant/vue/nuxt'],
  css: ['~/assets/site.css'],
  vitrant: {
    siteId: 'my-site',
    frontendId: 'my-site-web',
    templatesDir: 'templates',
    canvasWidth: 1280,
    sectionStyles: SECTION_STYLES,
    pushManifest: process.env['VITRANT_PUSH_MANIFEST'] === 'true',
    delivery: { defaultMode: 'server-rendered', revalidateSeconds: 60 },
    search: { mode: 'published', resultsPath: '/search' },
    customFieldValues: { [TABLE_FIELD_TYPE]: () => tableValueJsonSchema() },
    collections: [
      {
        key: 'articles',
        label: 'Articles',
        templates: ['article'],
        defaultSort: { field: 'publishedAt', direction: 'desc' },
        columns: ['title', 'publishedAt'],
      },
      {
        key: 'documents',
        label: 'Documents',
        templates: ['document'],
        defaultSort: { field: 'title', direction: 'asc' },
        columns: ['title', 'path', 'delivery'],
      },
    ],
  },
})
```

`siteId` is the id of the site in the admin. `frontendId` is the name under which Vitrant stores your manifest. The two must match the site record. See [Connect the site](#connect-the-site). Add `search` only for a site with search. `mode` and `resultsPath` must equal **Mode** and **Results path** under **Site search** in the site settings, so read them there first. `/search` is an example.

### Module options

All options go into the `vitrant` key of `nuxt.config.ts`. All are optional. An option wins over the variable of the same value, except where [Environment variables](#environment-variables) says that a start value wins.

Identity and source:

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `siteId` | `string` | `'site'` | The site this frontend serves |
| `frontendId` | `string` | `'web'` | The key of the manifest. It equals the **Frontend id** of the site |
| `deploymentId` | `string` | `VITRANT_DEPLOYMENT_ID`, else `local-<time>` | The id of this build in the manifest. Set the commit id in CI |
| `source` | `'api'` or `'snapshot'` | `'api'` | Where the server reads published content |
| `apiUrl` | `string` | `VITRANT_API_URL`, else `http://127.0.0.1:4400` | The Vitrant API |
| `snapshotDirectory` | `string` | `VITRANT_SNAPSHOT_DIR`, else `<project>/data/snapshots` | The snapshot folder for `source: 'snapshot'` |
| `assetBaseUrl` | `string` | `VITRANT_ASSET_BASE_URL`, else `<apiUrl>/assets` | The address from which the browser loads images |
| `siteUrl` | `string` | `VITRANT_SITE_URL`, else the **Site address** of the site | An origin for canonical links. Set it only to override the site record |
| `notFoundPath` | `string` | `'/404'` | The path of the entry that shows for a missing page. A deployment of one site does not read this from the admin. Set the value of **Path of the not-found page** of the site, and build again after a change. In the mode `by-address`, the server reads it for each site. |

Folders and files:

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `blocksDir` | `string` | `'blocks'` | The block folder, relative to `app/` |
| `templatesDir` | `string` | none | The template folder, relative to `app/`. Without it the module reads no template. Set `'templates'` |
| `vitrantDir` | `string` | `'vitrant'` | The folder of `EntryPage.vue` and `EditFrame.vue`, relative to `app/` |
| `examplesDir` | `string` | `'_vitrant/examples'` | The folder of the block images, relative to `public/` |

Manifest and editor:

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `pushManifest` | `boolean` | `false` | A build sends the manifest to the API and activates it. Needs the manifest token |
| `manifestToken` | `string` | `VITRANT_MANIFEST_TOKEN` | The token for the push and for the development sync. Prefer the variable |
| `syncManifest` | `boolean` | `true` when `apiUrl` is on this machine, else `false` | `nuxt dev` sends the manifest after every schema change |
| `environment` | `string` | the default environment of the API | The API environment that receives the manifest |
| `adminOrigins` | `string[]` | `VITRANT_ADMIN_ORIGINS`, else the local admin addresses and the origin of the API | The origins that may frame the edit page |
| `harness` | `boolean` | `true` in `nuxt dev`, else `false` | Serves `/_vitrant/harness`, which shows one block with sample content. A production build serves it only with `true` |
| `canvasWidth` | `number`, 320 to 3840 | `1280` | The width of the Desktop canvas of the editor. Set it to the width where your desktop layout starts. The linter warns below 1024 |
| `requires` | object with `fieldTypes`, `conditionTypes`, `querySources`, `embedProviders` | `{}` | Keys that the API must have. The schemas give the field types. `requires.embedProviders` is a hard need: a site that does not allow one of these providers refuses your manifest. Leave it out. |
| `collections` | `CollectionDeclaration[]` | `[]` | The **Collections** of the admin. See [Collections](#collections) |
| `customFieldValues` | object | `{}` | The JSON Schema of the value of a field type, for completion in JSON files |
| `sectionStyles` | `SectionStyleDeclaration[]` | none | The section styles your blocks draw. See [Section styles](#section-styles) |
| `design` | `DesignDeclaration` | none | For the theme library only. Never set it: the manifest push refuses it. See [Site Design](#site-design) |
| `samples` | `SampleSetDeclaration[]` | none | Sample pages that an empty site can import. Optional |

Delivery, search, and proxy:

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `delivery` | object | `{ defaultMode: 'prerendered', routes: [], revalidateSeconds: 60 }` | See [Delivery modes and caching](#delivery-modes-and-caching). Set `defaultMode` for a server build |
| `search` | `{ mode: 'off' \| 'published' \| 'server', resultsPath?: string }` | `{ mode: 'off' }` | See [Site search](#site-search) |
| `sources` | `string` | `<srcDir>/<vitrantDir>/sources.ts` when it exists | The file that exports the record sources. See [Record sources](#record-sources) |
| `recordDeadlineMs` | `number` | `2000` | The time a page waits for all record sources, from 100 to 30000 |
| `extensionName` | `string` | the frontend id | The name in the description of the extensions endpoint |
| `extensionSecret` | `string` | none | Not supported: a value stops the build. Set `VITRANT_EXTENSION_SECRET` at server start |
| `webhookSecret` | `string` | none | Not supported: a value stops the build, because the output would hold the secret. Set `VITRANT_WEBHOOK_SECRET` at server start |
| `trustProxy` | `boolean` | `false`, or `VITRANT_TRUST_PROXY` | Trusts `X-Forwarded-Host` and `X-Forwarded-Proto`, and passes the visitor address to the forms |

Languages and countries. Without any of these, the build reads them from the site record:

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `locales` | `string[]` | the site record | The languages of the site |
| `defaultLocale` | `string` | the site record, or `'en'` when other language options are set | The default language |
| `localePrefix` | `'always'`, `'non-default'`, or `'never'` | the site record, or `'non-default'` | Which languages carry their code in the address |
| `localeParameter` | `string` | the site record | A query parameter that carries the language, such as `lang` |
| `formerLocaleParameter` | `string` | none | The parameter the addresses had before, for redirects |
| `countries` | `SiteCountry[]` | the site record | `{ code, languages, defaultLanguage, domain? }` for each country |
| `country` | `string` | `VITRANT_COUNTRY`, else none | The country whose own domain this deployment serves |
| `timeZone` | `string` | the site record, or `VITRANT_TIME_ZONE` | An IANA time zone, such as `Europe/Vienna` |
| `followsSite` | `boolean` | set by the module | Marks that the languages come from the site record. Do not set it |

If you set one of `locales`, `defaultLocale`, `localePrefix`, `localeParameter`, or `countries`, the build reads nothing from the site record. Then you must keep all of them correct yourself.

Several sites and visitor rules:

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `sites` | `'by-address'` | `VITRANT_SITES`, else none | One deployment serves several sites. See [Several sites](#several-sites) |
| `siteOverrides` | object | `VITRANT_SITE_OVERRIDES`, else none | Extra host names for sites |
| `countryHeader` | `string` | `VITRANT_COUNTRY_HEADER` | The request header with the visitor country |
| `segmentsHeader` | `string` | `VITRANT_SEGMENTS_HEADER` | The request header with the visitor segments |
| `trustSignalHeaders` | `boolean` | `false`, or `VITRANT_TRUST_SIGNAL_HEADERS` | Reads the two headers above. `trustProxy` reads them too |
| `signalMapping` | object | none | Changes where a visitor signal comes from |

The build refuses an `adminOrigins` entry that is not an origin, a `siteUrl` with a path, and a `delivery` object that is not valid.

### The project folders

A finished project has these files. Files marked "you" are yours. Folders in `.nuxt` are generated.

```text
my-site/
  nuxt.config.ts                 you
  package.json                   you
  pnpm-workspace.yaml            you
  tsconfig.json                  you: references to the types in .nuxt
  app/
    app.vue                      you
    error.vue                    you
    assets/site.css              you
    blocks/
      HeroBlock.schema.ts        you: one schema per block
      HeroBlock.vue              you: one component per block
      anchors.ts                 you: helpers that blocks share
      ...                        you: every other block and helper of this guide
    vitrant/
      EntryPage.vue              you: the page layout
      EditFrame.vue              you: the layout of the edit page
      OwnPage.vue                you, optional: a page the frontend answers itself
      regions.ts                 you
      words.ts                   you: interface words per language
    components/
      SiteShell.vue              you
      SiteHeader.vue             you
      SiteFooter.vue             you
      PreviewNotice.vue          you
    sitemap/sitemap-files.ts     you
    templates/
      landing.schema.json        you: page templates
      article.schema.json
      search.schema.json
      site-header.schema.json    you: menu templates
      menu.schema.json
      site-settings.schema.json  you: the settings
      document.schema.ts         you: file routes
  server/
    routes/sitemap.xml.ts        you
    routes/robots.txt.ts         you
    plugins/visitor-consent.ts   you, optional: for rules about the visitor
  scripts/
    check-pages.mjs              you: the page checks of your CI
    block-images.mjs             you: makes the block images
  public/
    _vitrant/examples/               you: one image per block
  .nuxt/                         generated, do not commit
    vitrant-manifest.json
    vitrant-json-schema/
```

Tell Git to ignore the build folders and the secrets:

```text
.output
.nuxt
.nitro
.cache
.data
node_modules
.env
.env.*
!.env.example
```

Rules for files:

- A block is `<Name>.schema.ts` (or `.mts`, `.js`, `.mjs`, `.json`) and `<Name>.vue` with the same name in the same folder. Subfolders are allowed.
- A template is one schema file. It needs no component.
- The build loads a schema module with plain Node. So a schema module can import only packages and files by a relative path with the extension, such as `./section-styles.ts`. The aliases `~/` and `#vitrant/` do not work there. Never import Vue or Nuxt in a schema.
- A schema module exports the schema as the default export, or as a named export `schema`.
- A `.vue` file without a schema is not a block. Shared components belong in `app/components`.

### Generated modules and auto-imports

The module creates these import names. Your project usually needs none of them.

| Import name | Content |
| --- | --- |
| `#vitrant/blocks` | `blockComponents`, the lazy component of each block type, and `imageWidths` |
| `#vitrant/manifest` | `manifest`, the manifest of this build |
| `#vitrant/page` | Your `EntryPage.vue`, or the plain page of the module |
| `#vitrant/edit-frame` | Your `EditFrame.vue`, or a frame that adds nothing |
| `#vitrant/board` | Your `Board.vue`, or a component that reports no board |
| `#vitrant/generation` | `generated`, true in a static generation |
| `#vitrant/multi-site` | The server part of the mode for several sites |
| `#vitrant/nuxt-renderer`, `#vitrant/server-routes` | Internal. Do not import them |

These functions need no `import` in app files:

`useVitrantPage`, `useVitrantPreviewState`, `useVitrantLanguageVersions`, `useVitrantCountryVersions`, `useVitrantAddress`, `vitrantPreviewEndOf`, `useVitrantMenus`, `useVitrantSettings`, `useVitrantSearch`, `useVitrantFormSubmit`.

These need no `import` in server files: `vitrantSitemapEntries`, `vitrantSiteOrigin`.

Everything else, such as `useAnnotate`, `VitrantSnapshotView`, or `hasText`, you import from `@vitrant/vue`. Nuxt also auto-imports your `app/components`.

### Connect the site

Do these steps in this order.

1. Open the admin and create the site with **New site**. Use the value of `siteId` as the id. Choose the languages. Set **Frontend id** to the value of `frontendId`. A site without a **Frontend id** of its own uses its site id. For a site that exists, read its **Frontend id** first, under **Frontend and delivery**: set `frontendId` to this value, or change the site with **Change frontend**.
2. In the settings of the site, open **Sites**, the site, then **Preview**. Set **Frontend URL** to the address of your frontend, such as `http://127.0.0.1:3000`.
3. Set **Public address** under **Site address**, on the **Overview** of the site, to the address that visitors use, before you build. Without it the pages have no alternate language links, and the sitemap is empty. On a development machine this can be the local address.
4. Start the frontend with the manifest token:

```bash
VITRANT_MANIFEST_TOKEN=<manifest-token> pnpm dev --host 127.0.0.1
```

The terminal must show a line that starts with `Vitrant manifest` and contains `is active in the API`. For any other line, see [Troubleshooting](#troubleshooting). Every save of a schema sends the manifest again.

When your frontend declares delivery or site search values, apply them after the first push: in the site settings, **Frontend and delivery**, **Use the frontend's values**, **Save delivery**, and in **Site search**, **Use the website's values**, **Save search settings**.

5. In the admin, create a page from one of your templates and publish it. Create also a page at **Path of the not-found page** of the site (`/404` unless an administrator changed it) in the default language, and publish it. Set `notFoundPath` to the same path.
6. Open `http://127.0.0.1:3000/`. You must see the published page. Open the page in the editor. The canvas must show it inside your layout.

For local work, open the admin and the frontend on the same host name, `127.0.0.1` for both. The preview cookie needs that over plain HTTP. If the API runs on another machine, set `VITRANT_API_URL` and `syncManifest: true`.

Verify: the **Overview** of the site lists no open setup item about the frontend.

## Environment variables

Read this when you build, deploy, or start the frontend.

A build-time value is part of the build. A start value is read when the server starts. A `NUXT_` variable of the same value wins over the `VITRANT_` variable at start. None of these values may reach the browser, except the ones the table marks "public".

| Name | Required | Default | Effect | Example |
| --- | --- | --- | --- | --- |
| `VITRANT_MANIFEST_TOKEN` | For push and sync | none | Secret. Build, dev, and push at start | a long random text |
| `VITRANT_API_URL` | In production | `http://127.0.0.1:4400` | The API. Build and start. `NUXT_VITRANT_API_URL` wins at start | `https://vitrant.example.com` |
| `VITRANT_SITE_ID` | No | `siteId` | Start only. `NUXT_VITRANT_SITE_ID` wins | `my-site` |
| `VITRANT_ADMIN_ORIGINS` | In production | local addresses and the API origin | Public. Comma list of origins that may frame the editor. Build and start. `NUXT_PUBLIC_VITRANT_ADMIN_ORIGINS` wins at start | `https://vitrant.example.com` |
| `VITRANT_ASSET_BASE_URL` | When the browser cannot reach the API | `<API>/assets` | Public. Build. `NUXT_PUBLIC_VITRANT_ASSET_BASE_URL` names it at start | `https://media.example.com/assets` |
| `VITRANT_DEPLOYMENT_ID` | No | `local-<time>` | Public. Build | a commit id |
| `VITRANT_SITE_URL` | No | the **Site address** | Public. Build. `NUXT_PUBLIC_VITRANT_SITE_URL` at start | `https://staging.example.com` |
| `VITRANT_EXTENSION_SECRET` | For record sources or form destinations | none | Secret. Start only: the build does not keep it. `NUXT_VITRANT_EXTENSION_SECRET` wins | a long random text |
| `VITRANT_WEBHOOK_SECRET` | For cached delivery | none | Secret. Start only: the build does not keep it. `NUXT_VITRANT_WEBHOOK_SECRET` wins | the secret of the webhook |
| `NUXT_APP_BASE_URL` | For a site below a path | `app.baseURL` | Public. Build and start. Equal to **Path after the domain**, see [A site below a path](#a-site-below-a-path) | `/shop/` |
| `VITRANT_SNAPSHOT_DIR` | No | `<project>/data/snapshots` | Build. `NUXT_VITRANT_SNAPSHOT_DIRECTORY` at start | `/srv/vitrant/snapshots` |
| `NUXT_VITRANT_SOURCE` | No | `source` | Start. `api` or `snapshot` | `snapshot` |
| `VITRANT_TRUST_PROXY` | Behind a proxy | off | Build and start, `true` or `1`. `NUXT_VITRANT_TRUST_PROXY` | `true` |
| `VITRANT_PUSH_MANIFEST_AT_START` | No | off | Start. `true` sends and activates the manifest of the build | `true` |
| `VITRANT_START_FILE` | No | none | Start. A file of `KEY=value` lines | `/run/vitrant/start.env` |
| `VITRANT_TIME_ZONE` | No | the site record | Build. `NUXT_VITRANT_TIME_ZONE` and `NUXT_PUBLIC_VITRANT_TIME_ZONE` at start | `Europe/Vienna` |
| `VITRANT_COUNTRY` | For a country domain | none | Public. Build. `NUXT_VITRANT_COUNTRY` and `NUXT_PUBLIC_VITRANT_COUNTRY` at start | `ch` |
| `NUXT_VITRANT_COUNTRIES`, `NUXT_PUBLIC_VITRANT_COUNTRIES` | No | the build | Start. The countries as a JSON list. Set both | `[{"code":"at","languages":["de"],"defaultLanguage":"de"}]` |
| `NUXT_PUBLIC_VITRANT_URL` | No | the build | Public. Start. The address of the site | `https://www.example.com` |
| `NUXT_VITRANT_FORMER_LOCALE_PARAMETER`, `NUXT_PUBLIC_VITRANT_FORMER_LOCALE_PARAMETER` | No | `formerLocaleParameter` | Start. Set both | `lang` |
| `VITRANT_SITES` | No | none | Build. `by-address` | `by-address` |
| `VITRANT_SITE_OVERRIDES` | No | none | Build and start. `NUXT_VITRANT_SITE_OVERRIDES` at start | `{"staging.example.com":"my-site"}` |
| `VITRANT_ASSIGNMENT_SECRET` | For experiments | none | Secret. Start. At least 16 characters. `NUXT_VITRANT_ASSIGNMENT_SECRET` | a long random text |
| `VITRANT_ASSIGNMENT_SECRET_PREVIOUS` | No | none | Secret. Start. The secret before a change | |
| `VITRANT_COUNTRY_HEADER`, `VITRANT_SEGMENTS_HEADER` | No | none | Build. `NUXT_VITRANT_COUNTRY_HEADER` and `NUXT_VITRANT_SEGMENTS_HEADER` at start | `cf-ipcountry` |
| `VITRANT_TRUST_SIGNAL_HEADERS` | No | off | Build and start. `NUXT_VITRANT_TRUST_SIGNAL_HEADERS` | `true` |
| `VITRANT_SCHEMA_LOAD_TIMEOUT_MS` | No | `180000` | Build and dev. The time limit to load the schema modules | `300000` |
| `HOST`, `PORT` | No | all interfaces, `3000` | Start. The listen address of the Node server | `PORT=8080` |

Variables such as `VITRANT_PUSH_MANIFEST` work only when your `nuxt.config.ts` reads them, as the sample above does. The module does not read them itself.

The start file holds only `VITRANT_API_URL`, `VITRANT_SITE_ID`, `VITRANT_WEBHOOK_SECRET`, `VITRANT_EXTENSION_SECRET`, `VITRANT_ADMIN_ORIGINS`, and `VITRANT_MANIFEST_TOKEN`. A real variable wins over the file. Lines that start with `#` are comments. The server waits 120 seconds for the file.

The app reads the public values with `useRuntimeConfig().public['vitrant'] as VitrantPublicConfig`.


## The page and the edit frame

Read this when you build the layout, the preview notice, or the error page.

The module registers the pages. You give it two components and an error page.

| Address | Module page | Renders |
| --- | --- | --- |
| Every address of the site | catch-all page | `EntryPage.vue` with the published entry |
| `/_vitrant/preview/<entry id>` | entry preview | `EntryPage.vue` with the draft |
| `/_vitrant/site-preview/<address>` | site preview | `EntryPage.vue` with the draft of a launch |
| `/_vitrant/edit` | edit page | `EditFrame.vue` around the tree that the admin sends |
| `/_vitrant/board` | style board | For the theme library only. Add no `Board.vue` |
| `/_vitrant/harness?block=<type>` | block harness | One block with sample content, in development, or with `harness: true` |

See [core/integration.md](core/integration.md#the-routes-of-an-integration) for the rules behind these routes.

### The app file

File `app/app.vue`. The call of `provideVitrantOwnPages()` is only for [pages that your frontend answers itself](#site-search). Leave it out if you have none.

```vue file=app/app.vue
<template>
  <NuxtRouteAnnouncer />
  <NuxtPage />
</template>

<script setup lang="ts">
import { provideVitrantOwnPages, type VitrantPublicConfig } from '@vitrant/vue'
import OwnPage from './vitrant/OwnPage.vue'

const site = useRuntimeConfig().public['vitrant'] as VitrantPublicConfig
provideVitrantOwnPages({
  owns: ({ path }) => site.search.mode !== 'off' && site.search.resultsPath !== undefined && path === site.search.resultsPath,
  page: OwnPage,
})
</script>
```

`app/app.vue` must render `NuxtPage`. The module turns the pages feature of Nuxt on, so you need no `pages` folder.

### The entry page

`EntryPage.vue` renders every page, every article, and every preview. It gets no props. It reads the page with `useVitrantPage()`.

File `app/vitrant/EntryPage.vue`:

```vue
<template>
  <SiteShell :locale="snapshot.locale" :route="route">
    <template v-if="region === 'header'" #header>
      <SiteHeader :menu="snapshot" :locale="snapshot.locale" :route="route" />
    </template>
    <template v-if="region === 'footer'" #footer>
      <SiteFooter :menu="snapshot" :locale="snapshot.locale" :route="route" />
    </template>
    <main id="content" class="page">
      <p v-if="preview.issues.length > 0" role="alert">{{ words.draftIssues }} {{ reasons }}</p>
      <VitrantSnapshotView
        v-if="region === 'page'"
        :snapshot="snapshot"
        :render-mode="page.renderMode"
        :asset-base-url="page.assetBaseUrl"
      />
    </main>
    <PreviewNotice
      v-if="preview.isPreview"
      :leave-url="preview.leaveUrl"
      :locale="snapshot.locale"
      :status="page.status"
      :launch="preview.launch"
      :viewed-as="preview.viewedAs"
    />
  </SiteShell>
</template>

<script setup lang="ts">
import { VitrantSnapshotView } from '@vitrant/vue'
import { computed } from 'vue'
import { regionOf } from './regions.ts'
import { wordsOf } from './words.ts'

const page = useVitrantPage()
const preview = useVitrantPreviewState()
useHead(page.head)
const snapshot = page.snapshot
const route = snapshot.path ?? '/'
const region = regionOf(snapshot.kind, snapshot.template)
const words = computed(() => wordsOf(snapshot.locale))
const reasons = computed(() => preview.issues.flatMap((issue) => (issue.message === undefined ? [] : [issue.message])).join(' '))
</script>
```

What the file does:

- `useHead(page.head)` writes the title, the description, the robots tag, the canonical link, the language links, and the structured data.
- `snapshot` is the content. `snapshot.kind` and `snapshot.template` name its type.
- `VitrantSnapshotView` renders the blocks of the snapshot. It adds no element.
- A menu has no page of its own, but an editor can preview it. Then the tree belongs in the header or the footer. `regionOf()` decides that.
- `preview.issues` is filled when a draft cannot render and the published page shows instead.
- `PreviewNotice` shows only in a preview outside the admin.

The catch-all page renders `EntryPage.vue` again when the address or the language changes. So you can read `page.snapshot` once in `setup`.

File `app/vitrant/regions.ts`:

```ts file=app/vitrant/regions.ts
import { MENU_KIND } from '@vitrant/vue'

export const HEADER_TEMPLATE = 'site-header'
export const HEADER_MENU_KEY = 'primary'
export const FOOTER_MENU_KEY = 'footer'

export type SiteRegion = 'page' | 'header' | 'footer'

/**
 * Names the region of the site an entry renders in: a menu of the header template in the header, any other menu in
 * the footer, and every other entry in the page.
 */
export function regionOf(kind: string | undefined, template: string | undefined): SiteRegion {
  if (kind !== MENU_KIND) {
    return 'page'
  }
  return template === HEADER_TEMPLATE ? 'header' : 'footer'
}
```

### The edit frame

The admin frames `/_vitrant/edit` and sends the draft tree to it. `EditFrame.vue` puts your layout around the tree, so the editor sees the real page. The tree is the default slot.

| Prop | Type | Value |
| --- | --- | --- |
| `kind` | `string` or undefined | `page`, `data`, `menu`, or another kind of the template |
| `template` | `string` or undefined | The template name |
| `locale` | `string` | The language of the edited entry |
| `route` | `string` | The path of the edited entry |
| `properties` | object | The draft properties. They change while the editor types |

Declare all five props. Vue otherwise puts an undeclared prop on your root element as an attribute.

File `app/vitrant/EditFrame.vue`:

```vue
<template>
  <SiteShell :locale="locale" :route="route">
    <template v-if="region === 'header'" #header>
      <SiteHeader :locale="locale" :route="route">
        <slot />
      </SiteHeader>
    </template>
    <template v-if="region === 'footer'" #footer>
      <SiteFooter :locale="locale" :route="route">
        <slot />
      </SiteFooter>
    </template>
    <main id="content" class="page">
      <slot v-if="region === 'page'" />
    </main>
  </SiteShell>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { regionOf } from './regions.ts'

const props = defineProps<{
  kind?: string | undefined
  template?: string | undefined
  locale: string
  route: string
  properties?: Readonly<Record<string, unknown>>
}>()
const region = computed(() => regionOf(props.kind, props.template))
</script>
```

Rules for the frame:

- Always use the same shell, header, footer, and styles as `EntryPage.vue`. An editor judges the page by what the canvas shows.
- Always put a page tree into `main`, and a menu tree into the header or the footer.
- Always draw the site header in a `header` element and the site footer in a `footer` element, outside `main`, `article`, `section`, `aside`, and `nav`. A right click on one of them then offers to edit its menu.
- Always make fixed and sticky bars static in the frame, for example with a class on the shell. A fixed bar covers blocks that the editor then cannot select.
- Always give `main` a minimum height of at least 240 px in the frame. For an entry without blocks, the admin draws a box 180 px high, 24 px below your `header` element, and it covers your footer if `main` is lower.
- Never add `annotate()` calls to the shell. Only the tree is editable here. The edit page stops clicks on links, so the header does not navigate away.

Add the minimum height to the sample: put a class on `main`, such as `<main id="content" class="page page--editing">`, and this style into `EditFrame.vue`. Only the `main` of the frame has the class, so a published page does not get the height.

```vue
<style>
.page--editing {
  min-block-size: 240px;
}
</style>
```

If the properties of an entry change the look, such as a theme field, read it from `properties` in the frame and from `snapshot.properties` in the entry page.

### The shell

The shell holds the header and the footer, and reads the menus. Both files above use it.

**Example only.** The keys `primary` and `footer`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

File `app/components/SiteShell.vue`:

```vue
<template>
  <div>
    <a class="visually-hidden" href="#content">{{ words.skipToContent }}</a>
    <slot name="header">
      <SiteHeader :menu="menus[HEADER_MENU_KEY]" :locale="locale" :route="route" />
    </slot>
    <slot />
    <slot name="footer">
      <SiteFooter :menu="menus[FOOTER_MENU_KEY]" :locale="locale" :route="route" />
    </slot>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { FOOTER_MENU_KEY, HEADER_MENU_KEY } from '../vitrant/regions.ts'
import { wordsOf } from '../vitrant/words.ts'

const props = defineProps<{ locale: string; route: string }>()
const words = computed(() => wordsOf(props.locale))
const menus = await useVitrantMenus(() => props.locale)
</script>
```

`SiteHeader.vue` and `SiteFooter.vue` are in [Menus](#menus).

### The preview notice

A preview shows content that visitors do not see. Show a notice with a link to `preview.leaveUrl`. The link must be a plain `a` element.

Put the notice text in the same column as the page content. Give an inner element the maximum width and the side padding of your page container, here the values of `.page`. Only the background uses the full width. Without this, the text starts at the screen edge and the page content starts further in.

File `app/components/PreviewNotice.vue`:

```vue
<template>
  <div class="preview-notice" role="status">
    <div class="preview-notice__column">
      <span>{{ text }}</span>
      <span v-if="viewedAs">{{ words.viewedAs(viewedAs) }}</span>
      <a :href="leaveUrl">{{ words.leavePreview }}</a>
    </div>
  </div>
</template>

<script setup lang="ts">
import type { VitrantPageState, VitrantPreviewLaunch } from '@vitrant/vue'
import { computed } from 'vue'
import { wordsOf } from '../vitrant/words.ts'

const props = defineProps<{
  leaveUrl: string
  locale: string
  status: VitrantPageState['status']
  launch?: VitrantPreviewLaunch | undefined
  viewedAs?: string | undefined
}>()
const words = computed(() => wordsOf(props.locale))
const text = computed(() =>
  props.launch === undefined ? words.value.previewNotice : words.value.launchNotice(props.launch.name, props.launch.changes, props.status),
)
</script>

<style>
.preview-notice {
  position: sticky;
  bottom: 0;
  /* your styles here: a look that stands out from the page */
}

.preview-notice__column {
  display: flex;
  flex-wrap: wrap;
  gap: var(--your-gap);
  max-inline-size: var(--your-page-width);
  margin-inline: auto;
  padding-inline: var(--your-page-padding);
}
</style>
```

The four launch sentences and the other words come from one small file. These words are the only place where your project lists languages. English (`en`) and German (`de`) below are examples: write one entry for each language of the site, as the site settings list them. A language without an entry reads the words of the default language of the site.

File `app/vitrant/words.ts`:

```ts
import { languageOf, type SubmissionIssue, type VitrantPageState, type VitrantPublicConfig } from '@vitrant/vue'
import { useRuntimeConfig } from '#imports'

const ENGLISH = {
  skipToContent: 'Skip to content',
  mainNavigation: 'Main',
  footerNavigation: 'Footer',
  previewNotice: 'Preview. This page shows changes that are not published.',
  leavePreview: 'Leave preview',
  viewedAs: (visitor: string) => `Viewed as: ${visitor}`,
  launchNotice: (name: string, changes: boolean, status: VitrantPageState['status']) => {
    if (status === 'not-found') {
      return changes ? `Preview of ${name}. The launch changes what this address shows.` : `Preview of ${name}. No page is at this address.`
    }
    return changes ? `Preview of ${name}. This page changes with the launch.` : `Preview of ${name}. The launch does not change this page.`
  },
  draftIssues: 'The draft cannot render, so the published page is shown.',
  readMore: 'Read more',
  embedConsent: (provider: string) => `Content from ${provider} loads after you allow it.`,
  embedAllow: (provider: string) => `Load content from ${provider}`,
  embedUnknown: 'This address is not one the site can embed.',
  embedEmpty: 'Paste the address of a video or a map.',
  formSending: 'Sending',
  formCheckFields: 'Some fields need attention.',
  formFailed: 'The message could not be sent. Check the connection and try again.',
  formIssue: (code: SubmissionIssue['code'], max?: number): string =>
    ({
      required: 'Fill in this field.',
      'too-long': `Use ${max} characters or fewer.`,
      'invalid-email': 'Enter an email address.',
      'invalid-phone': 'Enter a phone number.',
      'invalid-option': 'Choose one of the options.',
    })[code],
  notFoundTitle: 'Page not found',
  errorTitle: 'Something went wrong',
  previewEndedTitle: 'The preview has ended. Open the link again, or ask for a new one.',
  launchClosedTitle: 'The launch is over',
  backHome: 'Back to the start',
  searchSite: 'Search the site',
  backToLiveSite: 'Open the live site',
}

export type Words = typeof ENGLISH

const GERMAN: Words = {
  skipToContent: 'Zum Inhalt',
  mainNavigation: 'Hauptmenü',
  footerNavigation: 'Fußzeile',
  previewNotice: 'Vorschau. Diese Seite zeigt Änderungen, die nicht veröffentlicht sind.',
  leavePreview: 'Vorschau verlassen',
  viewedAs: (visitor) => `Ansicht als: ${visitor}`,
  launchNotice: (name, changes, status) => {
    if (status === 'not-found') {
      return changes ? `Vorschau von ${name}. Der Launch ändert diese Adresse.` : `Vorschau von ${name}. Hier ist keine Seite.`
    }
    return changes ? `Vorschau von ${name}. Diese Seite ändert sich.` : `Vorschau von ${name}. Diese Seite bleibt gleich.`
  },
  draftIssues: 'Der Entwurf kann nicht angezeigt werden. Sie sehen die veröffentlichte Seite.',
  readMore: 'Weiterlesen',
  embedConsent: (provider) => `Inhalte von ${provider} werden erst nach Ihrer Zustimmung geladen.`,
  embedAllow: (provider) => `Inhalte von ${provider} laden`,
  embedUnknown: 'Diese Adresse kann nicht eingebettet werden.',
  embedEmpty: 'Fügen Sie die Adresse eines Videos oder einer Karte ein.',
  formSending: 'Wird gesendet',
  formCheckFields: 'Bitte prüfen Sie die markierten Felder.',
  formFailed: 'Die Nachricht konnte nicht gesendet werden. Bitte versuchen Sie es erneut.',
  formIssue: (code, max) =>
    ({
      required: 'Bitte füllen Sie dieses Feld aus.',
      'too-long': `Höchstens ${max} Zeichen.`,
      'invalid-email': 'Bitte geben Sie eine E-Mail-Adresse ein.',
      'invalid-phone': 'Bitte geben Sie eine Telefonnummer ein.',
      'invalid-option': 'Bitte wählen Sie eine der Optionen.',
    })[code],
  notFoundTitle: 'Seite nicht gefunden',
  errorTitle: 'Etwas ist schiefgelaufen',
  previewEndedTitle: 'Die Vorschau ist beendet. Öffnen Sie den Link erneut.',
  launchClosedTitle: 'Der Launch ist vorbei',
  backHome: 'Zur Startseite',
  searchSite: 'Website durchsuchen',
  backToLiveSite: 'Zur Website',
}

const WORDS: Readonly<Record<string, Words>> = { en: ENGLISH, de: GERMAN }

function entryOf(locale: string): Words | undefined {
  return Object.hasOwn(WORDS, languageOf(locale)) ? WORDS[languageOf(locale)] : undefined
}

export function wordsOf(locale: string): Words {
  const site = useRuntimeConfig().public['vitrant'] as VitrantPublicConfig
  return entryOf(locale) ?? entryOf(site.defaultLocale) ?? ENGLISH
}
```

- Add one object per language of the site. `languageOf()` turns a country tag such as `de-at` into `de`.
- `site.defaultLocale` is the default language of the site, from the build. The last `ENGLISH` only keeps the types complete. Write words for the default language, so visitors never get it.
- Call `wordsOf()` in `setup`, in a `computed`, or in a template, because `useRuntimeConfig()` needs the Nuxt app.

### Styles

The adapter ships no style sheet. The edit page loads your styles, so the canvas looks like the site. The samples of this file ship no look. Their CSS holds what a function needs, and each `--your-` name stands for a value of your design. When the user gave no design, ask the user before you write styles, see [core/editing.md](core/editing.md#who-decides-the-look).

File `app/assets/site.css`:

```text
*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  /* your styles here */
}

img,
iframe {
  max-width: 100%;
}

.visually-hidden {
  position: absolute;
  inline-size: 1px;
  block-size: 1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
}

.page {
  max-inline-size: var(--your-page-width);
  margin-inline: auto;
  padding-inline: var(--your-page-padding);
}
```

### The error page

`app/error.vue` shows for an error. It also shows when a preview ends. `vitrantPreviewEndOf(error)` returns `'launch-closed'`, `'preview-ended'`, or undefined.

| Status | Value of `vitrantPreviewEndOf` | Meaning | Show |
| --- | --- | --- | --- |
| 410 | `launch-closed` | The launch is over | A sentence and a link to the live site |
| 403 | `preview-ended` | The preview link expired or was revoked, or the browser has no preview cookie | A sentence that asks to open the link again |
| 404 | undefined | The address has no page and the site has no published 404 entry | A not found text |
| 503 | undefined | The content source or the site is not available | A try again text |

File `app/error.vue`:

```vue
<template>
  <main id="content" class="page">
    <h1>{{ title }}</h1>
    <a :href="home">{{ end === undefined ? words.backHome : words.backToLiveSite }}</a>
    <a v-if="search !== undefined" :href="search">{{ words.searchSite }}</a>
  </main>
</template>

<script setup lang="ts">
import { routeSplitOf, sitePathUrl, vitrantPreviewEndOf, type VitrantPublicConfig } from '@vitrant/vue'
import type { NuxtError } from 'nuxt/app'
import { computed } from 'vue'
import { wordsOf } from './vitrant/words.ts'

const props = defineProps<{ error: NuxtError }>()
const site = useRuntimeConfig().public['vitrant'] as VitrantPublicConfig
const locale = routeSplitOf(site, useRoute()).locale
const words = wordsOf(locale)
const address = useVitrantAddress()
const liveAddress = useVitrantAddress({ live: true })
const end = computed(() => vitrantPreviewEndOf(props.error))
const start = sitePathUrl(site, locale, '/')
const home = computed(() => (end.value === undefined ? address(start) : liveAddress(start)))
const search = computed(() => {
  const { mode, resultsPath } = site.search
  if (props.error.statusCode !== 404 || end.value !== undefined || mode === 'off' || resultsPath === undefined) {
    return undefined
  }
  return address(sitePathUrl(site, locale, resultsPath))
})
const title = computed(() => {
  if (end.value !== undefined) {
    return end.value === 'launch-closed' ? words.launchClosedTitle : words.previewEndedTitle
  }
  return props.error.statusCode === 404 ? words.notFoundTitle : words.errorTitle
})
useHead({ title, htmlAttrs: { lang: locale } })
</script>
```

Always give a way on from a missing page: a link to the home page, and to the search results page when the site has search, see [core/editing.md](core/editing.md#look-and-layout).

A missing page does not use `error.vue` when the site has a published entry at `notFoundPath`. Then `EntryPage.vue` renders that entry with the status 404. A language without its own 404 entry shows the entry of the default language. So use `snapshot.locale` for the language of the shell, never the address.

### The page state

`useVitrantPage()` returns the state of the current page. Call it only in `EntryPage.vue` or in a component below it. It throws elsewhere.

| Key | Type | Value |
| --- | --- | --- |
| `status` | `'page'` or `'not-found'` | `not-found` for the 404 entry |
| `snapshot` | `Snapshot` | `locale`, `path`, `kind`, `template`, `properties`, and the block tree |
| `renderMode` | `'production'`, `'preview'`, or `'edit'` | |
| `framed` | `boolean` | The admin frames this page |
| `sitePreview` | `boolean` | The page is below `/_vitrant/site-preview` |
| `launch` | `{ name, changes }` or missing | Set when a launch rendered the page |
| `viewedAs` | `string` or missing | The visitor that an editor views the page as |
| `leaveAddress` | `string` or missing | Where the leave link goes, when it is not this address |
| `draftIssues` | `{ code?, message? }[]` | Why the draft could not render |
| `head` | `VitrantHead` | For `useHead()` |
| `assetBaseUrl` | `string` | For `VitrantSnapshotView` |
| `languageVersions` | `{ locale, href }[]` | The same page in other languages |
| `countryVersions` | `{ country, locale, href }[]` | The same page in other countries |

A block that must work outside a page reads the state with `inject(VITRANT_PAGE_KEY, undefined)`.

Verify: open a published page. The source must hold your `main` element and a `title`. It must hold no `data-vitrant-` attribute.

## Write a block

Read this when you add or change a block.

A block is a schema and a component. The schema says what an editor can change. The component draws it. See [core/content-model.md](core/content-model.md#block-schemas) for every schema key and [core/content-model.md](core/content-model.md#field-types) for every field type and option.

### The schema

File `app/blocks/QuoteBlock.schema.ts`:

```ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'quote',
  label: 'Quote',
  description: 'A quoted sentence with the person who said it.',
  useWhen: 'Use it to let a customer or an expert speak in their own words.',
  synonyms: ['testimonial', 'citation', 'review'],
  schemaVersion: 1,
  category: 'text',
  placeholder: 'A quote with no words yet. Type the quote here.',
  fields: {
    text: {
      type: 'text',
      required: true,
      inline: true,
      multiline: true,
      max: 300,
      description: 'The words of the person, without quotation marks.',
      example: 'The plans made our balcony a garden.',
    },
    author: { type: 'text', inline: true, max: 80, description: 'The name of the person.', example: 'Mira Holt' },
    source: { type: 'link', kinds: ['external'], label: 'Source link', description: 'Where the quote comes from.' },
    tone: {
      type: 'enum',
      options: ['plain', 'accent'],
      labels: { plain: 'Plain', accent: 'Accent colour' },
      default: 'plain',
      label: 'Tone',
    },
    large: { type: 'boolean', default: false, label: 'Large type' },
  },
}

export default schema
```

Rules that make a block good for editors:

- Always give a block a `label`, a `description`, a `useWhen` sentence, `synonyms`, and a `category`. The palette and its search use them.
- Always give every field a `label` or a clear key, and a `description` when the key does not say everything. Give text fields an `example`.
- Always give an `enum` the `labels` of its options, and a `default`.
- Always set `inline: true` on a `text` field that the page shows as the text of an element, such as a heading, a button text, or a link text, and spread `annotate('<field>')` on that element. Without both, a click only selects the block.
- In edit mode, never put an annotated element inside a `<button>` or a `<summary>`, because a typed space presses it, see [core/editing.md](core/editing.md#the-element-of-an-inline-field).
- Add the CSS of [Empty fields](core/editing.md#empty-fields) to your global stylesheet, because the editor sets `display: inline-block` on an empty field, also on a heading or a table cell.
- Keep a field in the panel when the page does not show it as text: a value in an attribute (alt text, input placeholder, frame title), a text that only a screen reader reads, a value that code reads (an address, a form field name, a language tag), and every field of a template.
- Always set `max` to the length your layout can hold.
- Always declare `semantics` on a heading field, such as `{ role: 'heading', level: 2 }`, or `{ role: 'none' }` for a kicker. Anchors, the outline, and the checks read it.
- Never use one field for a list. A repeatable part is a slot with an item block.
- Never change the type or the key of a field, or tighten a limit, on a block that has stored content. Add a new field or a new block type. See [core/content-model.md](core/content-model.md#schema-changes).

### The component

File `app/blocks/QuoteBlock.vue`:

```vue
<template>
  <figure
    class="quote"
    :data-tone="tone"
    :data-large="node.props.large === true ? '' : undefined"
    v-bind="annotate()"
  >
    <blockquote v-bind="annotate('text')">{{ node.props.text }}</blockquote>
    <figcaption v-if="hasText(node.props.author) || editing">
      <a
        v-if="link !== undefined && !editing"
        :href="link.href"
        :rel="link.rel?.join(' ')"
      >{{ node.props.author }}</a>
      <span v-else v-bind="annotate('author')">{{ node.props.author }}</span>
    </figcaption>
  </figure>
</template>

<script setup lang="ts">
import { type BlockProps, hasText, isEditMode, isLinkRef, useAnnotate } from '@vitrant/vue'
import { computed } from 'vue'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const editing = computed(() => isEditMode(props.context))
const tone = computed(() => (props.node.props.tone === 'accent' ? 'accent' : 'plain'))
const link = computed(() => (isLinkRef(props.node.props.source) ? props.context.resolveLink(props.node.props.source) : undefined))
</script>

<style>
.quote {
  &[data-tone='accent'] {
    color: var(--your-accent-colour);
  }

  &[data-large] {
    font-size: var(--your-large-size);
  }
}
</style>
```

Define each `--your-` property in your style sheet from the design of the user.

A block component gets exactly two props, `node` and `context`. Declare them with `defineProps<BlockProps>()`.

| `node` key | Value |
| --- | --- |
| `type` | The block type |
| `props` | The field values, as `Record<string, unknown>` |
| `slots` | The child blocks of each slot |
| `occurrenceId` | Unique on the page. Use it for element ids |
| `sourceNodeId` | The id of the node in the entry. It repeats when a reference places the node twice |
| `hiddenBy` | Set when a rule hides the node. The adapter handles it |

| `context` key | Value |
| --- | --- |
| `siteId`, `locale`, `route` | The site, the language, and the path of the entry |
| `renderMode` | `production`, `preview`, or `edit`. Test for edit with `isEditMode(context)` |
| `nodeId`, `occurrenceId` | The ids of this block |
| `headings` | The headings of the page with their anchors |
| `entry.properties` | The properties of the entry, read only. The draft values on the edit page |
| `experiments` | The experiment parts this visitor sees |
| `resolveLink(ref)` | `{ href, external, rel? }`, or undefined when the target is not published |
| `assetUrl(ref, options?)` | A signed file URL. Prefer `useVitrantImage()` for images |

`useBlockContext()` returns the same context in a child component of a block.

Rules for components:

- Spread `annotate()` on the outer element. Spread `annotate('<field>')` on the element that shows an inline field. Outside edit mode both return `{}`.
- Check each value: `hasText()` for text, `typeof value === 'number'`, `value === true`, `isLinkRef()`, `isAssetRef()`, `isTableValue()`, `isResolvedListing()`, `isListingItem()`. Test a rich text with `textFromDocument(value).trim()` of `@vitrant/vue`. A cleared text field holds `''`.
- Render nothing visible for a missing value in production. In edit mode keep the annotated element, so the editor can type into it.
- Do not follow links in edit mode. Show a plain element, so a click selects the text.
- A short block between other blocks, such as a table row or a menu link, gets the toolbar of the editor inside it, over its text. In edit mode, give it at least 48 px of space above the text with a class of your own. See [core/editing.md](core/editing.md#the-toolbar-of-a-short-block).
- The component renders on the server. Use `window` and `document` only in `onMounted` or in event handlers.
- Style with your own classes. Do not use inline `style` attributes except custom properties such as `--image-focus`.

### Field types in a component

| Field type | Value in `node.props` | Read it with |
| --- | --- | --- |
| `text` | `string` | `hasText()` |
| `richtext` | a rich text document. In the block harness, a plain string | `VitrantRichText`, which draws both |
| `number` | `number` | `typeof value === 'number'` |
| `boolean` | `boolean` | `value === true` |
| `enum` | one of `options` | compare with the options, with a fallback |
| `date` | ISO 8601 text | `hasText()`, then `Intl.DateTimeFormat` with `context.locale`. For the time zone, see [Dates, numbers, and money](#dates-numbers-and-money) |
| `asset` | an asset reference | `useVitrantImage()` or `context.assetUrl()` |
| `link` | a link reference | `isLinkRef()`, then `context.resolveLink()` |
| `reference` | a `ListingItem`, `null`, or `{ entryId }` on the canvas | `isListingItem()` |
| `query` | a `ResolvedListing` | `isResolvedListing()` |
| `table` | a table value | `isTableValue()`, then `VitrantTable` |
| `section-style` | the id of a style | [Section styles](#section-styles) |
| `form-destination` | a destination of the site | do not read it |

A block with a number, a date, and a reference field looks like this.

File `app/blocks/FeaturedEntry.schema.ts`:

```ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'featured-entry',
  label: 'Featured article',
  description: 'One article as a card, with an offer date and a price.',
  useWhen: 'Use it to point at one article. For the newest articles, use Article list.',
  synonyms: ['teaser', 'highlight', 'card'],
  schemaVersion: 1,
  category: 'listing',
  placeholder: 'A card with no article yet. Choose one in the Article field.',
  fields: {
    entry: { type: 'reference', templates: ['article'], required: true, label: 'Article' },
    price: { type: 'number', min: 0, label: 'Price', example: 26.9 },
    currency: {
      type: 'text',
      pattern: '^[A-Z]{3}$',
      patternMessage: 'Write the three capital letters of the currency, such as CHF.',
      label: 'Currency',
      description: 'Leave it empty for the currency of the country of the page.',
      example: 'CHF',
    },
    until: { type: 'date', label: 'Offer ends', description: 'Leave it empty for an offer without an end.' },
  },
  breakpoints: [320, 640, 1024],
}

export default schema
```

File `app/blocks/FeaturedEntry.vue`:

```vue
<template>
  <article class="featured" v-bind="annotate()">
    <template v-if="entry !== undefined">
      <img v-if="image !== undefined" v-bind="image.attributes">
      <h3>
        <a v-if="entry.path !== undefined" :href="address(entry.path)">{{ title }}</a>
        <span v-else>{{ title }}</span>
      </h3>
      <p v-if="price !== undefined">{{ price }}</p>
      <p v-if="until !== undefined">
        <time :datetime="until.value">{{ until.text }}</time>
      </p>
    </template>
    <p v-else-if="editing">{{ schema.placeholder }}</p>
  </article>
</template>

<script setup lang="ts">
import {
  type BlockProps,
  currencyOfLocale,
  hasText,
  isEditMode,
  isListingItem,
  useAnnotate,
  useRenderEnvironment,
  vitrantImageOf,
  type VitrantPublicConfig,
} from '@vitrant/vue'
import { computed } from 'vue'
import schema from './FeaturedEntry.schema.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const address = useVitrantAddress()
const environment = useRenderEnvironment()
const site = useRuntimeConfig().public['vitrant'] as VitrantPublicConfig
const editing = computed(() => isEditMode(props.context))
const entry = computed(() => (isListingItem(props.node.props.entry) ? props.node.props.entry : undefined))
const title = computed(() => (hasText(entry.value?.properties['title']) ? entry.value.properties['title'] : ''))
const image = computed(() =>
  vitrantImageOf(environment, entry.value?.properties['ogImage'], { widths: schema.breakpoints, sizes: '20rem' }),
)
const price = computed(() => {
  const value = props.node.props.price
  if (typeof value !== 'number') {
    return undefined
  }
  const typed = props.node.props.currency
  const currency = hasText(typed) && /^[A-Z]{3}$/.test(typed) ? typed : currencyOfLocale(site, props.context.locale)
  const money = currency === undefined ? {} : { style: 'currency' as const, currency }
  return new Intl.NumberFormat(props.context.locale, money).format(value)
})
const until = computed(() => {
  const value = props.node.props.until
  if (!hasText(value)) {
    return undefined
  }
  const day = value.slice(0, 10)
  const text = new Intl.DateTimeFormat(props.context.locale, { dateStyle: 'long', timeZone: 'UTC' }).format(new Date(day))
  return { value: day, text }
})
</script>
```

### Slots

A slot is a list of child blocks. Declare it in `slots`:

- `{ label, allow: ['text', 'quote'] }` takes several block types.
- `{ label, itemType: 'card', addLabel }` is a list of one type. The item block usually has `internal: true`.
- `min`, `max`, and `require` set limits. A slot key must not equal a field key.

Render a slot with `VitrantSlot`:

| Prop | Type | Default | Effect |
| --- | --- | --- | --- |
| `name` | `string` | required | The slot key |
| `annotated` | `boolean` | `false` | Your own element already carries `annotateSlot(name)` |
| `tag` | `string` | `'div'` | The element that `VitrantSlot` adds in edit mode when `annotated` is false |

Outside edit mode `VitrantSlot` adds no element. In edit mode, without `annotated`, it adds a wrapper element. A wrapper breaks a list, a grid, or a flex row. So the normal form is: spread `annotateSlot('<name>')` on your container, and pass `annotated`.

File `app/blocks/LocaleSwitch.schema.ts`:

```ts file=app/blocks/LocaleSwitch.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'locale-switch',
  label: 'Language switch',
  description: 'Short links to the other languages of the site, with the current language marked.',
  useWhen: 'Use it once in the site header of every language, with a link to each language of the site.',
  synonyms: ['translation', 'country', 'region', 'i18n'],
  schemaVersion: 1,
  category: 'navigation',
  fields: {
    label: {
      type: 'text',
      max: 40,
      default: 'Language',
      label: 'List label',
      description: 'Read out by screen readers before the languages.',
      searchable: false,
    },
  },
  slots: {
    locales: {
      label: 'Languages',
      itemType: 'locale-link',
      addLabel: 'Add language',
      min: 1,
      max: 12,
    },
  },
}

export default schema
```

File `app/blocks/LocaleSwitch.vue`:

```vue file=app/blocks/LocaleSwitch.vue
<template>
  <li class="locale-switch" v-bind="annotate()">
    <span :id="labelId" class="visually-hidden">{{ label }}</span>
    <ul class="locale-switch__list" :aria-labelledby="labelId" v-bind="annotateSlot('locales')">
      <VitrantSlot name="locales" annotated />
    </ul>
  </li>
</template>

<script setup lang="ts">
import { type BlockProps, hasText, useAnnotate, useAnnotateSlot, VitrantSlot } from '@vitrant/vue'
import { computed } from 'vue'
import schema from './LocaleSwitch.schema.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const annotateSlot = useAnnotateSlot()
const labelId = computed(() => `locale-switch-${props.node.occurrenceId.replace(/[^A-Za-z0-9_-]/g, '-')}`)
const label = computed(() => {
  const value = props.node.props.label
  const fallback = schema.fields['label']?.default
  return hasText(value) ? value : hasText(fallback) ? fallback : ''
})
</script>

...
```

Rules for slots:

- Always render the container in edit mode, also when the slot is empty. The editor draws **Add** into it. A `v-if` on the number of items must also be true in edit mode, as in the [menu item](#menus).
- Always give the empty container a width where its width comes from its content, such as a flex row. The editor gives an empty slot element `display: block` and a minimum height of 40 px, and no width. A slot of width zero gets no **Add** area and takes no click and no drop. For the list of the language switch above, add `.locale-switch__list:empty { min-inline-size: 8rem; }`.
- Always check a layout with each count of items from zero to the maximum. No item stands alone on a row beside empty space, see [core/editing.md](core/editing.md#look-and-layout). [Section styles](#section-styles) shows a grid that does this.
- Never wrap `VitrantSlot` in an extra element per item. If your layout needs a box around each item, loop over the nodes yourself with `slotList(node.slots, '<name>')` and render each with `VitrantNodeList`, as in [Section styles](#section-styles).

`VitrantNodeList` takes the prop `nodes`. It renders them with the boundary of each block, so a failed block and an unknown type are handled.

### Inline fields

An inline field is a field an editor changes by typing on the page. Set `inline: true` in the schema, and put `v-bind="annotate('<field>')"` on the one element whose text is the field value.

- The element must hold only the value. Do not add icons, quotes marks, or other text inside it.
- Draw marks such as quotation marks or a required star with CSS or with a sibling element.
- Keep the element in edit mode while the value is empty.
- For rich text, annotate the element around `VitrantRichText`.
- For an image field, put `annotate('image')`, with the key of the field, on the element that shows it: the `img`, a `picture`, or a `video`. It makes the picture selectable on the canvas, and it lets the **Edit photo** dialog show the picture in the frame that the page draws it in, with the `object-fit` and `object-position` of the element.
- For an image that is a CSS background, mark the element that paints it. The dialog then assumes `cover` and uses the focal point.
- The mark exists only in edit mode, so production markup stays clean. Mark only an image field of the block itself, and not the picture of another entry. When the block draws a placeholder for an empty image field in edit mode, mark the placeholder.

See [core/editing.md](core/editing.md#inline-editing).

### Entry properties in a block

A block reads facts of its entry from `context.entry.properties`. For example, an article hero shows the date of the article:

```ts
const date = computed(() => props.context.entry.properties['publishedAt'])
```

Use this instead of a second block field that repeats the property.

### Headings and anchors

`context.headings` holds the anchor of every heading field of the page. Give your heading element that id, so links and a table of contents work.

File `app/blocks/anchors.ts`. `tableOfContentsTree()` is only for a table of contents block that reads `context.headings`.

```ts file=app/blocks/anchors.ts
import type { BlockContext, SnapshotHeading } from '@vitrant/vue'

export interface TableOfContentsItem {
  readonly anchor: string
  readonly text: string
  readonly level: number
  readonly children: readonly TableOfContentsItem[]
}

export const TABLE_OF_CONTENTS_TOP_LEVEL = 2

/**
 * Reads the anchor publish resolved for the heading of this block, so the heading renders the id a link points at.
 */
export function anchorOf(context: Pick<BlockContext, 'headings' | 'nodeId' | 'occurrenceId'>): string | undefined {
  const own = context.headings.find((heading) => heading.occurrenceId === context.occurrenceId)
  return (own ?? context.headings.find((heading) => heading.nodeId === context.nodeId))?.anchor
}

/**
 * Nests the headings of a page from level 2 down to the lowest level asked for. The page title, level 1, is left
 * out, and a heading that skips a level nests under the nearest one above it.
 */
export function tableOfContentsTree(headings: readonly SnapshotHeading[], lowestLevel: number): readonly TableOfContentsItem[] {
  const roots: TableOfContentsItem[] = []
  const trail: { readonly level: number; readonly children: TableOfContentsItem[] }[] = []
  for (const heading of headings) {
    if (heading.level < TABLE_OF_CONTENTS_TOP_LEVEL || heading.level > lowestLevel || heading.text.trim().length === 0) {
      continue
    }
    while (trail.length > 0 && (trail.at(-1)?.level ?? 0) >= heading.level) {
      trail.pop()
    }
    const children: TableOfContentsItem[] = []
    const item: TableOfContentsItem = { anchor: heading.anchor, text: heading.text, level: heading.level, children }
    ;(trail.at(-1)?.children ?? roots).push(item)
    trail.push({ level: heading.level, children })
  }
  return roots
}
```

File `app/blocks/HeadingBlock.schema.ts`:

```ts file=app/blocks/HeadingBlock.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'heading',
  label: 'Heading',
  description: 'One heading that starts a section of the page and gets an anchor.',
  useWhen: 'Use it to start a section of running text. The Hero carries the page title, so start at level 2.',
  synonyms: ['section', 'subheading', 'chapter', 'anchor', 'h2'],
  schemaVersion: 1,
  category: 'text',
  fields: {
    text: {
      type: 'text',
      required: true,
      inline: true,
      max: 120,
      label: 'Heading text',
      description: 'The words of the heading. Keep them short: the table of contents lists them.',
      example: 'How delivery works',
      semantics: { role: 'heading', levelField: 'level' },
      searchable: { weight: 4 },
    },
    level: {
      type: 'enum',
      options: ['2', '3', '4'],
      labels: { '2': 'Level 2, a section', '3': 'Level 3, a part of a section', '4': 'Level 4, a part of that' },
      default: '2',
      label: 'Level',
      description: 'How the heading nests under the ones above it. Do not skip a level.',
    },
  },
}

export default schema
```

File `app/blocks/HeadingBlock.vue`:

```vue file=app/blocks/HeadingBlock.vue
<template>
  <div class="heading" v-bind="annotate()">
    <component
      :is="tag"
      :id="anchor"
      class="heading__text"
      v-bind="annotate('text')"
    >
      {{ node.props.text }}
    </component>
  </div>
</template>

<script setup lang="ts">
import { type BlockProps, DEFAULT_HEADING_LEVEL, headingLevelIn, useAnnotate } from '@vitrant/vue'
import { computed } from 'vue'
import { anchorOf } from './anchors.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const tag = computed(() => `h${headingLevelIn({ field: 'text', level: DEFAULT_HEADING_LEVEL, levelField: 'level' }, props.node.props)}`)
const anchor = computed(() => anchorOf(props.context))
</script>

...
```

### The block registry

The module builds the registry from your block folder. You write no registry code. It loads each component only when a page uses it.

You need the registry functions only for a render outside the module, such as your own unit test:

```ts
import { createBlockRegistry, mergeBlockRegistries, provideBlockRegistry } from '@vitrant/vue'
import { defineComponent, h } from 'vue'

const Plain = defineComponent({ props: ['node', 'context'], setup: () => () => h('div') })

export function useTestRegistry(): void {
  provideBlockRegistry(mergeBlockRegistries(createBlockRegistry({ quote: Plain }), createBlockRegistry({ text: Plain })))
}
```

Call such a function in the `setup` of a component.

### A failed block

If a block throws while it renders, the page still renders. Visitors see nothing in the place of the block. The editor sees `Block "<type>" failed to render.` and the admin gets a report. A type that has no component shows `Unknown block type "<type>"` in the editor and nothing on the site. A reference that cannot be resolved shows `Reference could not be resolved (<reason>).` in the editor.

Do not use a throw for a normal empty state. Check the value and render the empty state.

### Look at one block alone

Open `http://127.0.0.1:3000/_vitrant/harness?block=quote` while `nuxt dev` runs. It shows the block with the `example` of each field, with the editing outlines, and without Vitrant. Change the properties on the page to test long text, empty values, and many items.

The harness gives a `richtext` field its example as a plain string, not as a document. `VitrantRichText` and `textFromDocument()` take both. A block that tests the value with `isRichTextDocument()` draws nothing here, and its example image is blank.

Verify for every new block:

1. The harness shows it, and each inline field accepts text.
2. `pnpm dev` prints no lint error for its schema.
3. The palette of the editor offers it with its label and description.
4. A page with the block, published with all fields empty that may be empty, still looks right.


## Render content

Read this when a block shows text, images, links, tables, embeds, or a form.

### Rich text

`VitrantRichText` renders a rich text value in place. It adds no element of its own.

File `app/blocks/TextBlock.schema.ts`:

```ts file=app/blocks/TextBlock.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'text',
  label: 'Text',
  description: 'Running text with paragraphs, lists, and links.',
  useWhen: 'Use it for the running text of a page. For the opening headline, use Hero.',
  synonyms: ['paragraph', 'copy', 'body text', 'rich text', 'article'],
  schemaVersion: 2,
  category: 'text',
  fields: {
    body: {
      type: 'richtext',
      required: true,
      inline: true,
      nodes: ['paragraph', 'hardBreak', 'bulletList', 'orderedList', 'listItem'],
      marks: ['bold', 'italic', 'link'],
      example: 'We deliver seeds and soil for small gardens. Every box comes with a planting plan for the season.',
      semantics: { role: 'body' },
    },
  },
}

export default schema
```

File `app/blocks/TextBlock.vue`:

```vue
<template>
  <div v-bind="annotate()">
    <div v-bind="annotate('body')">
      <VitrantRichText :value="node.props.body" />
    </div>
  </div>
</template>

<script setup lang="ts">
import { type BlockProps, useAnnotate, VitrantRichText } from '@vitrant/vue'

defineProps<BlockProps>()
const annotate = useAnnotate()
</script>
```

| Prop | Type | Default | Effect |
| --- | --- | --- | --- |
| `value` | `unknown` | required | A rich text document, or a plain string, which becomes paragraphs |
| `components` | `RichTextComponents` | `DEFAULT_RICH_TEXT_COMPONENTS` | The element or component for each node and mark |

- Node keys: `paragraph`, `heading`, `bulletList`, `orderedList`, `listItem`, `blockquote`, `hardBreak`.
- Mark keys: `bold`, `italic`, `underline`, `strike`, `code`, `link`.
- A value in the map is a tag name or a Vue component. A component gets the children in its default slot. A heading component gets `level`. A link component gets `href`.
- A heading without an entry renders as `h1` to `h6` by its level. Another node without an entry renders its children only.
- A link with an unsafe address renders as text.
- Limit the editor to what your layout can draw with `nodes`, `marks`, and `headingLevels` in the schema.

`renderRichText(value, components)` returns the same children for a render function. Never use `v-html` for rich text.

Style lists, links, and paragraphs inside your text element. Check a link, a long word, and two paragraphs.

### Images

Use `useVitrantImage()` in `setup`. It returns a computed `VitrantImage`, or undefined when the value is not an image reference.

The image, its focal point, and its alt text are panel fields. The editor never types them on the page. `sizes` describes the layout of the sample. Do not copy the value: give the real width of the image in your layout.

| Option | Type | Default | Effect |
| --- | --- | --- | --- |
| `widths` | `number[]` | the `breakpoints` of the block, else 320, 480, 640, 768, 1024, 1280, 1536, 1920, 2560 | The widths in `srcset` |
| `sizes` | `string` | `'100vw'` | The `sizes` attribute. Always set it to the real width of the image |
| `format` | `AssetFormat` | chosen by the API | A file format |
| `alt` | `string` | the alt text of the field, else of the media library, else `''` | The alt text |
| `loading` | `'lazy'` or `'eager'` | `'lazy'` | Use `'eager'` for the first image of a page |

`VitrantImage` holds:

- `attributes`: `src`, `srcset`, `sizes`, `alt`, `width`, `height`, `loading`, `decoding`. Spread them on an `img`.
- `placeholder`: `{ colour, dataUri? }`, when known.
- `focal`: `{ x, y }` from 0 to 1, when an editor set a focal point.

File `app/blocks/image-style.ts` gives the placeholder and the focal point to your CSS:

```ts file=app/blocks/image-style.ts
import type { VitrantImage } from '@vitrant/vue'

/**
 * Hands the placeholder colour and the focal point of an image to the stylesheet as custom properties, so the site's
 * CSS decides how a loading image looks and where a cropped image centres.
 */
export function imageStyle(image: VitrantImage): Readonly<Record<string, string>> {
  return {
    ...(image.placeholder === undefined ? {} : { '--image-placeholder': image.placeholder.colour }),
    ...(image.focal === undefined ? {} : { '--image-focus': `${Math.round(image.focal.x * 100)}% ${Math.round(image.focal.y * 100)}%` }),
  }
}
```

The hero is the first block of a page, so its image loads at once. File `app/blocks/HeroBlock.schema.ts`:

```ts file=app/blocks/HeroBlock.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'hero',
  label: 'Hero',
  description: 'The opening of a page: a headline, an intro, and one call to action.',
  useWhen: 'Use it once at the top of a landing page. For running text further down, use Text.',
  synonyms: ['banner', 'header', 'masthead', 'intro', 'teaser'],
  schemaVersion: 1,
  category: 'layout',
  fields: {
    headline: {
      type: 'text',
      required: true,
      inline: true,
      max: 120,
      description: 'The first line a visitor reads. Keep it short.',
      example: 'Grow vegetables on a balcony',
      semantics: { role: 'heading', level: 1 },
      searchable: { weight: 5 },
    },
    intro: {
      type: 'text',
      inline: true,
      multiline: true,
      max: 400,
      description: 'One or two sentences under the headline.',
      example: 'Plans, seeds, and tools for small spaces, delivered each season.',
      semantics: { role: 'summary' },
      searchable: { weight: 2 },
    },
    cta: {
      type: 'link',
      kinds: ['internal', 'external'],
      label: 'Button link',
      description: 'The page the button opens.',
      semantics: { role: 'primaryLink' },
    },
    ctaLabel: {
      type: 'text',
      max: 40,
      label: 'Button label',
      description: 'The words on the button. Say what happens when a visitor clicks it.',
      example: 'See the plans',
    },
    image: {
      type: 'asset',
      accept: ['image'],
      description: 'Shown across the top of the block, above the headline.',
      semantics: { role: 'media' },
    },
  },
  breakpoints: [640, 1024, 1536, 2560],
}

export default schema
```

File `app/blocks/HeroBlock.vue`:

```vue
<template>
  <section class="hero" v-bind="annotate()">
    <img
      v-if="image !== undefined"
      :style="imageStyle(image)"
      v-bind="{ ...image.attributes, ...annotate('image') }"
    >
    <h1 :id="anchor" v-bind="annotate('headline')">{{ node.props.headline }}</h1>
    <p v-if="hasText(node.props.intro) || editing" v-bind="annotate('intro')">{{ node.props.intro }}</p>
    <a
      v-if="link !== undefined"
      :href="link.href"
      :rel="link.rel?.join(' ')"
    >{{ hasText(node.props.ctaLabel) ? node.props.ctaLabel : words.readMore }}</a>
  </section>
</template>

<script setup lang="ts">
import { type BlockProps, hasText, isEditMode, isLinkRef, useAnnotate, useVitrantImage } from '@vitrant/vue'
import { computed } from 'vue'
import { wordsOf } from '../vitrant/words.ts'
import { anchorOf } from './anchors.ts'
import { imageStyle } from './image-style.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const editing = computed(() => isEditMode(props.context))
const words = computed(() => wordsOf(props.context.locale))
const anchor = computed(() => anchorOf(props.context))
const link = computed(() => (isLinkRef(props.node.props.cta) ? props.context.resolveLink(props.node.props.cta) : undefined))
const image = useVitrantImage(() => props.node.props.image, { sizes: '100vw', loading: 'eager' })
</script>

<style>
.hero {
  & img {
    display: block;
    max-inline-size: 100%;
    block-size: auto;
    background: var(--image-placeholder, transparent);
    object-position: var(--image-focus, center);
  }
}
</style>
```

In your project, make `ctaLabel` inline, because an editor sees it as the button text. Add `inline: true` to the field and spread `annotate('ctaLabel')` on the link. In edit mode, show the stored value alone, without the fallback `words.readMore`, because the page compares the text of the element with the stored value.

A card shows an image in a grid. File `app/blocks/Card.schema.ts`:

```ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'card',
  label: 'Card',
  description: 'One card: an image, a title, a short text, and a link.',
  schemaVersion: 1,
  internal: true,
  fields: {
    title: { type: 'text', required: true, inline: true, max: 80, example: 'Planting plans', semantics: { role: 'heading', level: 3 } },
    text: { type: 'text', inline: true, multiline: true, max: 240, example: 'A plan for each season.' },
    image: { type: 'asset', accept: ['image'] },
    link: { type: 'link', kinds: ['internal', 'external', 'asset'], label: 'Card link' },
  },
  breakpoints: [320, 480, 640, 1024],
}

export default schema
```

File `app/blocks/Card.vue`:

```vue
<template>
  <div class="card" v-bind="annotate()">
    <img v-if="image !== undefined" v-bind="{ ...image.attributes, ...annotate('image') }">
    <h3 v-bind="annotate('title')">
      <a
        v-if="link !== undefined && !editing"
        :href="link.href"
        :rel="link.rel?.join(' ')"
      >{{ node.props.title }}</a>
      <template v-else>{{ node.props.title }}</template>
    </h3>
    <p v-if="hasText(node.props.text) || editing" v-bind="annotate('text')">{{ node.props.text }}</p>
  </div>
</template>

<script setup lang="ts">
import { type BlockProps, hasText, isEditMode, isLinkRef, useAnnotate, useVitrantImage } from '@vitrant/vue'
import { computed } from 'vue'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const editing = computed(() => isEditMode(props.context))
const link = computed(() => (isLinkRef(props.node.props.link) ? props.context.resolveLink(props.node.props.link) : undefined))
const image = useVitrantImage(() => props.node.props.image, { sizes: '(min-width: 48rem) 22rem, 100vw' })
</script>

<style>
.card {
  & img {
    max-inline-size: 100%;
    block-size: auto;
  }
}
</style>
```

Rules for images:

- Always keep `width` and `height` on the `img`, which the attributes give, and let CSS scale it with `block-size: auto`. Then the page does not move while images load.
- Always declare the widths in `breakpoints` of the block. The API serves only widths of the default list and of the `breakpoints` in the active manifest, plus 64 and 160. Another width answers 400.
- Take the widths from the default list: 320, 480, 640, 768, 1024, 1280, 1536, 1920, 2560. The manifest lint prints the suggestion `breakpoints-off-ladder` for another width, such as 960.
- Never build an image URL from an asset id. It has no signature and answers 401.
- Always render the block well without an image.

`vitrantImageOf(environment, reference, options, blockType)` is the same computation outside a component, for example in a loop over list items. Get `environment` with `useRenderEnvironment()`.

For a video or a download, use `context.assetUrl(reference)` after `isAssetRef(value)`.

### Links

A link field holds a reference to a page, a file, or an external address. The editor chooses the target in the panel. Only the link text can be an inline field of its own. Resolve the reference:

```ts
const link = computed(() => (isLinkRef(props.node.props.link) ? props.context.resolveLink(props.node.props.link) : undefined))
```

```html
<a v-if="link !== undefined" :href="link.href" :rel="link.rel?.join(' ')">Label</a>
```

- An internal link resolves to the address that the publish wrote. It follows a rename after the next publish. An anchor is added when the editor chose one.
- An external link comes back with its `rel` values.
- A file link resolves to the signed file address.
- A target that is not published resolves to undefined. Then render no `a` element.
- Never join a locale and a path yourself. Use `sitePathUrl(site, locale, path)` from `@vitrant/vue` with the public configuration as `site`, and wrap it in `useVitrantAddress()`.

A normal `a` element loads a new document. `NuxtLink` gives a faster change of page inside the app. Both work with `link.href`. If the app runs below `app.baseURL` other than `/`, resolved links already carry that base, and `NuxtLink` adds it again. Use `a` for resolved links in that case.

### Tables

Cells of a `table` field are never typed on the canvas. The editor fills them in the panel at the right side, or pastes them from a spreadsheet.

When a task needs cells that are typed on the page, do not use the `table` field. Build two blocks:

- A table block with a slot `rows` and `itemType` set to the row block. Its container is `<tbody v-bind="annotateSlot('rows')">` with `<VitrantSlot name="rows" annotated />` inside.
- A row block with `internal: true`, with `<tr v-bind="annotate()">` as its root, one `text` field with `inline: true` for each column, and `<td v-bind="annotate('price')">{{ node.props.price }}</td>` for each field.

Your code then fixes the columns. The toolbar of a selected row can cover a cell, see [core/editing.md](core/editing.md#the-toolbar-of-a-short-block).

Else use the `table` field: add `customFieldValues` and the `table` field type as in the sample configuration.

File `app/blocks/TableBlock.schema.ts`:

```ts file=app/blocks/TableBlock.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'table',
  label: 'Table',
  description: 'Rows and columns of data with a header row and a caption.',
  useWhen:
    'Use it for data a reader compares, such as prices or opening hours. Cells never span, so for boxes side by side use another block.',
  synonyms: ['data', 'grid', 'pricing', 'comparison', 'spreadsheet', 'matrix'],
  schemaVersion: 1,
  category: 'text',
  placeholder: 'A table with no cells yet. Add columns and rows in the Table field, or paste them from a spreadsheet.',
  fields: {
    title: {
      type: 'text',
      inline: true,
      max: 120,
      label: 'Heading',
      description: 'Shown above the table. Leave it empty for a table without a heading.',
      example: 'What each plan costs',
      semantics: { role: 'heading', level: 2 },
      searchable: { weight: 3 },
    },
    table: {
      type: 'table',
      required: true,
      label: 'Table',
      description: 'The columns, the rows, and the caption. Cells hold text and links, and the first row is the header.',
      searchable: true,
    },
  },
}

export default schema
```

File `app/blocks/TableBlock.vue`:

```vue
<template>
  <section class="table-block" v-bind="annotate()">
    <h2
      v-if="hasText(node.props.title)"
      :id="anchor"
      v-bind="annotate('title')"
    >{{ node.props.title }}</h2>
    <figure v-if="table !== undefined" class="table-figure">
      <figcaption v-if="hasText(table.caption)">{{ table.caption }}</figcaption>
      <div class="table-scroll" tabindex="0">
        <VitrantTable :value="{ columns: table.columns, rows: table.rows }" />
      </div>
    </figure>
    <p v-else-if="editing">{{ schema.placeholder }}</p>
  </section>
</template>

<script setup lang="ts">
import { type BlockProps, hasText, isEditMode, isTableValue, useAnnotate, VitrantTable } from '@vitrant/vue'
import { computed } from 'vue'
import { anchorOf } from './anchors.ts'
import schema from './TableBlock.schema.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const table = computed(() =>
  isTableValue(props.node.props.table) && props.node.props.table.columns.length > 0 ? props.node.props.table : undefined,
)
const editing = computed(() => isEditMode(props.context))
const anchor = computed(() => anchorOf(props.context))
</script>
```

| Prop of `VitrantTable` | Type | Default | Effect |
| --- | --- | --- | --- |
| `value` | `unknown` | required | A table value. Another value renders nothing |
| `components` | `TableComponents` | `DEFAULT_TABLE_COMPONENTS` | Parts: `table`, `caption`, `head`, `body`, `row`, `headerCell`, `cell`, `richText` |

The sample draws the caption outside the box that scrolls. Put the style of [core/editing.md](core/editing.md#wide-tables) into your global stylesheet.

A component for `cell` or `headerCell` gets `column` and `align` (`'start'`, `'center'`, or `'end'`). A header cell also gets `scope="col"`. A tag name gets no `align`, so give a component when alignment must show. Always let a wide table wrap its columns first, and scroll inside its own box.

### Embeds and consent

An embed field is a `text` field with `validators: ['embed-url']`. The administrator chooses the providers of the site under **Embeds**. Keep all built-in providers in the frontend. `requires.embedProviders` is a hard need: a site that does not allow one of these providers refuses your manifest. Leave it out.

File `app/blocks/EmbedBlock.schema.ts`:

```ts file=app/blocks/EmbedBlock.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'embed',
  label: 'Embed',
  description: 'A video, a map, a pen, or a playlist from an allowed provider. Paste the address of the page.',
  useWhen: 'Use it to show content that lives on another site, such as a video or a map, inside the page.',
  synonyms: ['video', 'youtube', 'map', 'iframe', 'playlist', 'media'],
  schemaVersion: 1,
  category: 'media',
  fields: {
    url: {
      type: 'text',
      required: true,
      max: 2000,
      validators: ['embed-url'],
      label: 'Address',
      description: 'A link from YouTube, Vimeo, Google Maps, OpenStreetMap, CodePen, or Spotify.',
      example: 'https://www.openstreetmap.org/export/embed.html?bbox=16.3650,48.2050,16.3800,48.2120&layer=mapnik',
    },
    title: {
      type: 'text',
      max: 120,
      description: 'Read by screen readers as the name of the frame.',
      example: 'Map of the way to our shop',
      semantics: { role: 'caption' },
    },
    caption: {
      type: 'text',
      inline: true,
      max: 200,
      description: 'Shown under the frame for every visitor.',
      example: 'The shop is a five minute walk from the station.',
    },
  },
}

export default schema
```

File `app/blocks/EmbedBlock.vue`:

```vue
<template>
  <figure class="embed" v-bind="annotate()">
    <p v-if="!hasText(node.props.url)" v-bind="annotate('url')">{{ editing ? words.embedEmpty : '' }}</p>
    <div
      v-else
      class="embed__box"
      :style="aspect"
      v-bind="annotate('url')"
    >
      <iframe v-if="embed.state === 'granted'" v-bind="embed.frame" />
      <template v-else-if="embed.state === 'consent'">
        <p>{{ words.embedConsent(embed.label ?? '') }}</p>
        <button type="button" @click="embed.grant">{{ words.embedAllow(embed.label ?? '') }}</button>
      </template>
      <p v-else>{{ words.embedUnknown }}</p>
    </div>
    <figcaption v-if="hasText(node.props.caption)" v-bind="annotate('caption')">{{ node.props.caption }}</figcaption>
  </figure>
</template>

<script setup lang="ts">
import { type BlockProps, hasText, isEditMode, useAnnotate, useVitrantEmbed } from '@vitrant/vue'
import { computed } from 'vue'
import { wordsOf } from '../vitrant/words.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const words = computed(() => wordsOf(props.context.locale))
const editing = computed(() => isEditMode(props.context))
const embed = useVitrantEmbed(
  () => props.node.props.url,
  () => ({ title: hasText(props.node.props.title) ? props.node.props.title : undefined }),
)
const aspect = computed(() =>
  embed.value.aspect === undefined ? {} : { '--embed-aspect': `${embed.value.aspect[0]} / ${embed.value.aspect[1]}` },
)
</script>

<style>
.embed {
  & .embed__box {
    aspect-ratio: var(--embed-aspect, 16 / 9);
  }

  & iframe {
    inline-size: 100%;
    block-size: 100%;
    border: 0;
  }
}
</style>
```

`useVitrantEmbed(address, options)` returns a computed object:

| Key | Value |
| --- | --- |
| `state` | `'unknown'` (no allowed provider), `'consent'` (ask first), or `'granted'` |
| `provider`, `label`, `aspect` | The provider, its name, and its `[width, height]` ratio |
| `frame` | In `granted`: the `iframe` attributes `src`, `title`, `loading`, `allow`, `allowfullscreen`, `referrerpolicy`, `sandbox` |
| `grant()` | Asks the consent hook and grants |

The options are `title` and `loading`. The server render is never `granted` for a provider that needs consent. `EMBED_SANDBOX` and `EMBED_REFERRER_POLICY` hold the values of the frame.

The built-in consent remembers a grant until the browser tab closes (`createSessionConsent()`). This consent covers embeds only, and experiments do not read it. To give the embeds the answer of your cookie banner, or of a consent tool, call `provideVitrantConsent(hook)` in `app.vue`, as [Rules about the visitor](#rules-about-the-visitor) shows. A `VitrantConsentHook` has `granted(provider)`, `request(provider)`, which returns a promise of `boolean`, and `subscribe(listener)`, which returns a function that removes the listener. To allow fewer providers on a page, call `provideEmbedProviders(registry)` with a registry of `EmbedProvider` values from `@vitrant/vue`.

### Forms

Build a form from field blocks. A field block has one field of the type `form-input`, and it draws one input. The `form` block takes these blocks in its slot `fields`. It can also take a text block, or a row block that holds field blocks. Read the value of a field with `useVitrantFormInput(key)`. Read the published field order with `formDefinitionOf(node)`. The old block `form-field` still works, but never use it for a new form. The rules of the value are in [core/content-model.md](core/content-model.md#typed-form-inputs).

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

```ts file=app/blocks/FormEmail.schema.ts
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

File `app/blocks/FormEmail.vue`:

```vue
<template>
  <div v-if="answer" v-bind="annotate()">
    <label :for="id">{{ answer.label }}</label>
    <input v-bind="attributes" :placeholder="answer.placeholder">
    <p v-if="issue" :id="`${id}-error`" role="alert">{{ issue.message }}</p>
  </div>
  <p v-else-if="isEditMode(context)" v-bind="annotate()">Visitors do not see this field. Its settings are not complete.</p>
</template>

<script setup lang="ts">
import { type BlockProps, formInputAttributes, isEditMode, useAnnotate, useVitrantFormInput } from '@vitrant/vue'
import { computed, inject } from 'vue'
import { FORM_ISSUES_KEY } from './form-issues.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const answer = useVitrantFormInput('answer')
const issues = inject(FORM_ISSUES_KEY, undefined)
const issue = computed(() => issues?.value.find((item) => item.field === answer.value?.name))
const id = computed(() => `field-${props.node.occurrenceId}`)
const attributes = computed(() => answer.value && formInputAttributes(answer.value, id.value, issue.value !== undefined))
</script>
```

`useVitrantFormInput(key)` takes the key of the field and returns a computed value. The value is `undefined` when the stored value is not complete, or when an earlier field of the form has the same name. Draw nothing for a visitor then, and a notice in edit mode. Otherwise the value has `input`, `name`, `label`, `required`, and, when set, `help`, `placeholder`, `autocomplete`, and `choices`. `formInputAttributes(answer, id, invalid)` gives `id`, `name`, `required`, `type`, `autocomplete`, `aria-invalid`, and `aria-describedby` for an `input`, with no class and no style. `formInputProblems(value)` lists what is wrong with a stored value. Each problem has a `message`, and a `setting` when one setting caused it. Use it to name the setting in the notice of edit mode. Import these names from `@vitrant/vue`. The module does not auto-import them.

Draw each input type as follows.

| `answer.input` | Draw |
| --- | --- |
| `text`, `email`, `tel` | An `input`. `formInputAttributes` sets its `type` |
| `textarea` | A `textarea`. Give it the `name`, `id`, and `required` of the attributes, and no `type` |
| `select` | A `select` with a first empty `option` and one `option` for each of `choices`. Use `answer.placeholder` as the text of the empty option |
| `checkbox` | An `input type="checkbox"` and a `label` that holds `<VitrantRichText :value="answer.label" />`. The label of a checkbox is rich text, not a string |
| `radio` | A `fieldset` with a `legend` of `answer.label`, and one `input type="radio"` with `name`, `value`, and a `label` for each of `choices` |

Show `answer.help` under the input in an element with the id `<id>-help`, and the issue in an element with the id `<id>-error`. `formInputAttributes` points `aria-describedby` at these ids. For a radio group, set `name`, `value`, and `required` on each radio input yourself, because `formInputAttributes` gives no `value`. A row block has slots of its own, and each slot holds field blocks. Draw the slots with `VitrantSlot`. Vitrant reads the fields of a form in the order of the page, also inside rows.

A form is a block with a slot of field blocks. The module posts to `/_vitrant/forms` on your origin and passes the message to Vitrant. A site manager sets the destination (email or webhook) in the admin. Without a destination the form cannot be published. The destination, the field names, and the other settings of a form are panel fields. Only its visible texts can be inline.

File `app/blocks/FormBlock.schema.ts`:

```ts file=app/blocks/FormBlock.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'form',
  label: 'Form',
  description: 'A form visitors fill in. The message goes to the destination a site manager set up.',
  useWhen: 'Use it when visitors send you something, such as a question, a booking, or a request for a quote.',
  synonyms: ['contact', 'email', 'enquiry', 'signup', 'newsletter', 'feedback'],
  schemaVersion: 1,
  category: 'interaction',
  fields: {
    name: {
      type: 'text',
      required: true,
      searchable: false,
      max: 64,
      pattern: '^[a-z][a-z0-9-]*$',
      patternMessage: 'Use lowercase letters, digits, and dashes, starting with a letter.',
      label: 'Form name',
      description: 'Names the form in every message. Lowercase letters, digits, and dashes.',
    },
    destination: { type: 'form-destination', required: true, label: 'Send to' },
    heading: {
      type: 'text',
      inline: true,
      max: 120,
      description: 'Shown above the fields.',
      example: 'Ask us anything',
      semantics: { role: 'heading', level: 2 },
    },
    submitLabel: { type: 'text', max: 40, default: 'Send', label: 'Button label' },
    successMessage: {
      type: 'text',
      multiline: true,
      max: 300,
      default: 'Thank you. Your message was sent.',
      label: 'Message after sending',
      description: 'A form destination of an extension can answer with its own sentence, which shows in place of this one.',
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
      addLabel: 'Add field',
      defaultItem: { type: 'form-text', props: { answer: { label: 'Your name', name: 'name', input: 'text', required: true } } },
      min: 1,
      max: 20,
    },
  },
}

export default schema
```

File `app/blocks/FormBlock.vue`:

```vue
<template>
  <section class="form" v-bind="annotate()">
    <h2
      v-if="hasText(node.props.heading)"
      :id="anchor"
      v-bind="annotate('heading')"
    >{{ node.props.heading }}</h2>
    <p
      v-if="state === 'sent' || editing"
      class="form__sent"
      role="status"
      v-bind="annotate('successMessage')"
    >{{ sentMessage ?? textOf('successMessage') }}</p>
    <form
      v-if="state !== 'sent'"
      ref="form"
      novalidate
      @submit.prevent="send"
    >
      <div v-bind="annotateSlot('fields')">
        <VitrantSlot name="fields" annotated />
      </div>
      <div class="visually-hidden" aria-hidden="true">
        <input
          type="text"
          :name="HONEYPOT_FIELD"
          tabindex="-1"
          autocomplete="off"
        >
      </div>
      <p v-if="failure !== undefined" role="alert">{{ failure }}</p>
      <span v-if="editing" class="button"><span v-bind="annotate('submitLabel')">{{ textOf('submitLabel') }}</span></span>
      <button
        v-else
        type="submit"
        class="button"
        :disabled="state === 'sending'"
      >{{ state === 'sending' ? words.formSending : textOf('submitLabel') }}</button>
    </form>
  </section>
</template>

<script setup lang="ts">
import {
  type BlockProps,
  hasText,
  HONEYPOT_FIELD,
  isEditMode,
  readFormValues,
  type SubmissionIssue,
  useAnnotate,
  useAnnotateSlot,
  VitrantSlot,
} from '@vitrant/vue'
import { computed, nextTick, onMounted, provide, ref, useTemplateRef } from 'vue'
import { wordsOf } from '../vitrant/words.ts'
import { anchorOf } from './anchors.ts'
import schema from './FormBlock.schema.ts'
import { FORM_ISSUES_KEY } from './form-issues.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const annotateSlot = useAnnotateSlot()
const submitter = useVitrantFormSubmit()
const form = useTemplateRef<HTMLFormElement>('form')
const state = ref<'idle' | 'sending' | 'sent'>('idle')
const failure = ref<string | undefined>(undefined)
const sentMessage = ref<string | undefined>(undefined)
const issues = ref<readonly SubmissionIssue[]>([])
const startedAt = ref(0)
const editing = computed(() => isEditMode(props.context))
const words = computed(() => wordsOf(props.context.locale))
const anchor = computed(() => anchorOf(props.context))
provide(FORM_ISSUES_KEY, issues)

function textOf(field: 'submitLabel' | 'successMessage'): string {
  const value = props.node.props[field]
  const fallback = editing.value ? undefined : schema.fields[field]?.default
  return hasText(value) ? value : hasText(fallback) ? fallback : ''
}

async function send(): Promise<void> {
  if (form.value === null || editing.value) {
    return
  }
  state.value = 'sending'
  failure.value = undefined
  sentMessage.value = undefined
  issues.value = []
  const result = await submitter.submit({
    locale: props.context.locale,
    path: props.context.route,
    form: props.node.occurrenceId,
    values: readFormValues(form.value),
    startedAt: startedAt.value,
  })
  if (result.ok) {
    sentMessage.value = result.message
    state.value = 'sent'
    return
  }
  state.value = 'idle'
  issues.value = result.issues
  failure.value = result.issues.length > 0 ? undefined : (result.refusal ?? words.value.formFailed)
  const first = result.issues[0]
  if (first !== undefined) {
    await nextTick()
    ;(form.value?.elements.namedItem(first.field) as HTMLElement | null)?.focus()
  }
}

onMounted(() => {
  startedAt.value = Date.now()
})
</script>
```

The send button needs two markups, because a typed space presses a `<button>`, also when the annotated element is inside the button, see [core/editing.md](core/editing.md#the-element-of-an-inline-field). Style the class `button` for the `<button>` and the `<span>` alike. The edit page shows the success message too, because the editor cannot send the form to see it. In edit mode the block shows the stored values alone, without a fallback. `send()` also moves the focus to the first field with an issue.

The block sends `context.route` as `path`. In this frontend, `context.route` is the content path of the page, which the API needs: the page component gives the blocks `snapshot.path`.

The old field block `form-field` stays for forms that exist. A new form uses the field blocks above. File `app/blocks/FormField.schema.ts`:

```ts file=app/blocks/FormField.schema.ts
import { type BlockSchema, FORM_FIELD_NAME_SCHEMA_PATTERN, HONEYPOT_FIELD } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'form-field',
  label: 'Old form field',
  description: 'The old way to add a field. New forms use the field blocks, such as Short text or Checkbox.',
  schemaVersion: 1,
  internal: true,
  fields: {
    label: { type: 'text', required: true, inline: true, max: 80, example: 'Your email address' },
    name: {
      type: 'text',
      required: true,
      max: 64,
      pattern: FORM_FIELD_NAME_SCHEMA_PATTERN,
      patternMessage: `Use lowercase letters, digits, dashes, and underscores, starting with a letter. "${HONEYPOT_FIELD}" is reserved.`,
      label: 'Field name',
      description: `Names the value in the message. Lowercase letters, digits, dashes, and underscores. "${HONEYPOT_FIELD}" is reserved.`,
    },
    kind: {
      type: 'enum',
      required: true,
      default: 'text',
      options: ['text', 'email', 'tel', 'textarea', 'select', 'checkbox'],
      labels: {
        text: 'Short text',
        email: 'Email address',
        tel: 'Phone number',
        textarea: 'Long text',
        select: 'Choice',
        checkbox: 'Checkbox',
      },
    },
    required: { type: 'boolean', default: false },
    options: { type: 'text', multiline: true, max: 1000, label: 'Choices', description: 'One choice per line, for the choice kind.' },
    placeholder: {
      type: 'text',
      max: 80,
      description: 'Shown inside the empty input. Put instructions in the label, because this text goes away when a visitor types.',
      example: 'jane@example.com',
    },
  },
}

export default schema
```

File `app/blocks/FormField.vue`:

```vue file=app/blocks/FormField.vue
<template>
  <div
    v-if="name !== undefined || editing"
    class="form-field"
    :class="`form-field--${kind}`"
    v-bind="annotate()"
  >
    <label v-if="kind === 'checkbox'" class="form-field__check">
      <input
        :id="inputId"
        type="checkbox"
        :name="name"
        :required="required"
        :aria-describedby="errorId"
      >
      <span v-bind="annotate('label')">{{ node.props.label }}</span>
    </label>
    <template v-else>
      <label :for="inputId" class="form-field__label" v-bind="annotate('label')">
        {{ node.props.label }}<span v-if="required" aria-hidden="true"> *</span>
      </label>
      <textarea
        v-if="kind === 'textarea'"
        :id="inputId"
        :name="name"
        :required="required"
        :placeholder="placeholder"
        :aria-describedby="errorId"
        rows="5"
      />
      <select
        v-else-if="kind === 'select'"
        :id="inputId"
        :name="name"
        :required="required"
        :aria-describedby="errorId"
      >
        <option value="">Choose</option>
        <option v-for="option in options" :key="option" :value="option">{{ option }}</option>
      </select>
      <input
        v-else
        :id="inputId"
        :type="kind === 'tel' ? 'tel' : kind === 'email' ? 'email' : 'text'"
        :name="name"
        :required="required"
        :placeholder="placeholder"
        :aria-describedby="errorId"
        :autocomplete="kind === 'email' ? 'email' : undefined"
      >
    </template>
    <p
      v-if="issue !== undefined"
      :id="errorId"
      class="form-field__error"
      role="alert"
    >
      {{ issue }}
    </p>
    <p v-if="repeated" class="form-field__note">Another field of this form has this name. Give this field its own name.</p>
    <p v-else-if="name === undefined" class="form-field__note">
      This field has no
      <strong>Field name</strong>, so visitors do not see it.
    </p>
  </div>
</template>

<script setup lang="ts">
import { type BlockProps, hasText, isEditMode, optionsOf, useAnnotate } from '@vitrant/vue'
import { computed, inject } from 'vue'
import { FORM_ISSUES_KEY } from './form-issues.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const issues = inject(FORM_ISSUES_KEY, undefined)
const repeated = computed(() => Array.isArray(props.node.props._formRepeated) && props.node.props._formRepeated.length > 0)
const name = computed(() => (!repeated.value && hasText(props.node.props.name) ? props.node.props.name : undefined))
const editing = computed(() => isEditMode(props.context))
const kind = computed(() => (typeof props.node.props.kind === 'string' ? props.node.props.kind : 'text'))
const required = computed(() => props.node.props.required === true)
const placeholder = computed(() => (hasText(props.node.props.placeholder) ? props.node.props.placeholder : undefined))
const options = computed(() => optionsOf(props.node.props.options))
const inputId = computed(() => `field-${props.node.occurrenceId}`)
const issue = computed(() => issues?.value.find((item) => item.field === name.value)?.message)
const errorId = computed(() => (issue.value === undefined ? undefined : `${inputId.value}-error`))
</script>
```

File `app/blocks/form-issues.ts`:

```ts file=app/blocks/form-issues.ts
import type { SubmissionIssue } from '@vitrant/vue'
import type { InjectionKey, Ref } from 'vue'

export const FORM_ISSUES_KEY: InjectionKey<Ref<readonly SubmissionIssue[]>> = Symbol('form-issues')
```

`FormField.vue` above shows the `message` of Vitrant. That text exists in English and German only, as [core/delivery.md](core/delivery.md#send-it) tells. Show your own words in each language of the site instead. Replace the line `const issue = computed(...)` with these lines, and import `wordsOf` from `../vitrant/words.ts`:

```ts
const words = computed(() => wordsOf(props.context.locale))
const issue = computed(() => {
  const found = issues?.value.find((item) => item.field === name.value)
  return found === undefined ? undefined : (words.value.formIssue(found.code, found.max) ?? found.message)
})
```

The contract of a form:

- Set `novalidate` on the `form` element, as the sample does. Then the browser shows no bubbles of its own, and the messages of the issues are the only messages.
- Show the line of the whole form (`failure`) only when the refusal has no `issues`, as the sample does. For an issue with a field, show only the message at the field.
- `readFormValues(form)` reads the values by input `name`. A checkbox becomes a boolean. A radio input that is not selected gives no value, so a radio group gives the value of the selected input, and nothing when none is selected. It adds the hidden trap field `HONEYPOT_FIELD`.
- `useVitrantFormSubmit().submit()` takes `{ locale, path, form, values, startedAt, menu? }`. `form` is `node.occurrenceId`. `startedAt` is the time the form showed, in milliseconds. Set `menu` to the menu key when the form is inside a menu.
- The result is `{ ok: true, message? }` or `{ ok: false, code, message, issues, refusal? }`. A destination of the kind Extension can send a `message` with a sent form and a `refusal` for a submission it refuses. Show `message` in place of your own success text, and `refusal` in place of your own failure line, as the sample does. Both are plain text: write them with `{{ }}` and never with `v-html`. Without them, show your own sentence. Each issue has `field`, `code` (`required`, `too-long`, `invalid-email`, `invalid-phone`, `invalid-option`), `message`, and `max` for `too-long`. The `message` of an issue exists in English and German only, and the `message` of the whole form in English only. Show your own words per `code`, and use `message` only for a code that your words do not have.
- A form sent too fast answers the code `too-fast`.
- The input `name` of each field must equal the value of its name field, so an issue finds its input.
- A field without a name draws nothing for a visitor, and a notice in edit mode, because the API drops its answer. Never use the node id as a name. Write the notice of the sample in the words of your project.
- `submitVitrantForm(endpoint, payload, fetch?)` is the plain function behind the composable. Use it only for your own endpoint.

Show a label for every input, an error next to its input, and a success text. Do not send in edit mode.

Behind a reverse proxy set `VITRANT_TRUST_PROXY=true`. Else all visitors share one rate limit. `useVitrantFormSubmit()` posts to `/_vitrant/forms` below the base path of the app, or below the path of the site with several sites.

Verify: publish a page with each of these blocks. Every image loads with status 200, every link opens its page, a form answers with its success message, and an embed loads only after consent. In the editor, each block with empty fields still shows something to click.

## Templates, menus, settings, and collections

Read this when you define page types, the header and footer, site settings, lists of entries, or arrangements.

### Templates

A template is a schema file in `app/templates`. It declares the properties of an entry and the blocks of its root. See [core/content-model.md](core/content-model.md#templates) for every key.

A template field is never typed on the page, also not with `inline: true`. The editor changes the title, the description, a date, and every other template field in the panel at the right side, while no block is selected.

#### A headline and a date for an article

Choose where the editor writes them:

| The editor | Build |
| --- | --- |
| Writes the headline once, in the panel | Draw the `title` and the date from the properties of the entry, as below. The canvas follows each change |
| Types the headline on the page | An inline field of a block, such as the headline of a hero, required by `root.require`. The page title is then a second value for the browser tab, search results, and lists |

For the first row, add this component and leave every block with a headline of its own out of the article template. File `app/components/ArticleHead.vue`:

```vue
<template>
  <header class="article-head">
    <h1>{{ properties?.['title'] }}</h1>
    <time v-if="date !== undefined" :datetime="date.day">{{ date.text }}</time>
  </header>
</template>

<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{ properties?: Readonly<Record<string, unknown>> | undefined; locale: string }>()
const date = computed(() => {
  const value = props.properties?.['publishedAt']
  const day = typeof value === 'string' ? value.slice(0, 10) : ''
  const at = new Date(`${day}T00:00:00Z`)
  if (!/^\d{4}-\d{2}-\d{2}$/.test(day) || Number.isNaN(at.getTime())) {
    return undefined
  }
  return { day, text: new Intl.DateTimeFormat(props.locale, { dateStyle: 'long', timeZone: 'UTC' }).format(at) }
})
</script>
```

Draw it above the blocks, inside `main`, in both files, so the canvas matches the page:

```html
<ArticleHead v-if="snapshot.template === 'article'" :properties="snapshot.properties" :locale="snapshot.locale" />
```

```html
<ArticleHead v-if="template === 'article'" :properties="properties" :locale="locale" />
```

The first line goes into `EntryPage.vue`, the second into `EditFrame.vue`. A block reads the same values from `context.entry.properties`, see [Entry properties in a block](#entry-properties-in-a-block).

File `app/templates/landing.schema.json`:

```json
{
  "$schema": "../../.nuxt/vitrant-json-schema/template-schema.json",
  "name": "landing",
  "label": "Page",
  "description": "A page built from sections.",
  "schemaVersion": 1,
  "kind": "page",
  "fields": {
    "title": {
      "type": "text",
      "required": true,
      "max": 70,
      "description": "Shown in the browser tab and in search results.",
      "semantics": {
        "role": "heading",
        "level": 1
      }
    },
    "description": {
      "type": "text",
      "max": 160,
      "description": "Shown under the title in search results.",
      "semantics": {
        "role": "summary"
      }
    },
    "canonical": {
      "type": "text",
      "max": 2000,
      "label": "Canonical URL",
      "description": "Leave it empty to use the address of this page.",
      "searchable": false
    },
    "robots": {
      "type": "enum",
      "options": [
        "index,follow",
        "noindex,follow",
        "index,nofollow",
        "noindex,nofollow"
      ],
      "labels": {
        "index,follow": "Index and follow",
        "noindex,follow": "Hide from search engines",
        "index,nofollow": "Index, do not follow links",
        "noindex,nofollow": "Hide and do not follow"
      },
      "label": "Robots",
      "searchable": false
    },
    "ogTitle": {
      "type": "text",
      "max": 95,
      "label": "Share title",
      "searchable": false
    },
    "ogDescription": {
      "type": "text",
      "max": 200,
      "multiline": true,
      "label": "Share description",
      "searchable": false
    },
    "ogImage": {
      "type": "asset",
      "accept": [
        "image"
      ],
      "label": "Share image"
    },
    "structuredData": {
      "type": "text",
      "multiline": true,
      "max": 20000,
      "label": "Structured data",
      "searchable": false
    }
  },
  "titleField": "title",
  "sections": [
    {
      "key": "page",
      "label": "Page",
      "fields": [
        "title",
        "description"
      ]
    },
    {
      "key": "seo",
      "label": "SEO",
      "fields": [
        "canonical",
        "robots",
        "ogTitle",
        "ogDescription",
        "ogImage",
        "structuredData"
      ],
      "advanced": true
    }
  ],
  "root": {
    "allow": [
      "hero",
      "heading",
      "text",
      "quote",
      "card-grid",
      "featured-entry",
      "article-list",
      "table",
      "embed",
      "form"
    ],
    "require": [
      {
        "type": "hero",
        "min": 1,
        "max": 1
      }
    ]
  }
}
```

File `app/templates/article.schema.json`:

```json
{
  "$schema": "../../.nuxt/vitrant-json-schema/template-schema.json",
  "name": "article",
  "label": "Article",
  "description": "An article. Article lists show it, and it has its own page.",
  "schemaVersion": 1,
  "kind": "data",
  "ownPage": true,
  "fields": {
    "title": {
      "type": "text",
      "required": true,
      "max": 70,
      "description": "Shown in the browser tab and in search results.",
      "semantics": {
        "role": "heading",
        "level": 1
      }
    },
    "description": {
      "type": "text",
      "max": 160,
      "description": "Shown under the title in search results.",
      "semantics": {
        "role": "summary"
      }
    },
    "publishedAt": {
      "type": "date",
      "required": true,
      "label": "Published on"
    },
    "canonical": {
      "type": "text",
      "max": 2000,
      "label": "Canonical URL",
      "description": "Leave it empty to use the address of this page.",
      "searchable": false
    },
    "robots": {
      "type": "enum",
      "options": [
        "index,follow",
        "noindex,follow",
        "index,nofollow",
        "noindex,nofollow"
      ],
      "labels": {
        "index,follow": "Index and follow",
        "noindex,follow": "Hide from search engines",
        "index,nofollow": "Index, do not follow links",
        "noindex,nofollow": "Hide and do not follow"
      },
      "label": "Robots",
      "searchable": false
    },
    "ogTitle": {
      "type": "text",
      "max": 95,
      "label": "Share title",
      "searchable": false
    },
    "ogDescription": {
      "type": "text",
      "max": 200,
      "multiline": true,
      "label": "Share description",
      "searchable": false
    },
    "ogImage": {
      "type": "asset",
      "accept": [
        "image"
      ],
      "label": "Share image"
    },
    "structuredData": {
      "type": "text",
      "multiline": true,
      "max": 20000,
      "label": "Structured data",
      "searchable": false
    }
  },
  "titleField": "title",
  "sections": [
    {
      "key": "page",
      "label": "Page",
      "fields": [
        "title",
        "description",
        "publishedAt"
      ]
    },
    {
      "key": "seo",
      "label": "SEO",
      "fields": [
        "canonical",
        "robots",
        "ogTitle",
        "ogDescription",
        "ogImage",
        "structuredData"
      ],
      "advanced": true
    }
  ],
  "root": {
    "allow": [
      "hero",
      "heading",
      "text",
      "quote",
      "table",
      "embed"
    ]
  }
}
```

| `kind` | Use | Has a page |
| --- | --- | --- |
| `page` | Pages of the site | Yes |
| `data` | Records such as articles or products | With `ownPage: true` it has a page |
| `menu` | A menu of the header or footer | No |
| `settings` | One entry of site settings | No |
| `file` | A file at a stable address | The address serves the file |

Rules:

- Always name every block type an editor can place in `root.allow`. A type that is missing never shows in the palette.
- Always declare the head properties `title`, `description`, `canonical`, `robots`, `ogTitle`, `ogDescription`, `ogImage`, and `structuredData` on templates that have a page. `page.head` reads exactly these keys.
- Always give `title` a value in `titleField`, so lists name the entry.
- Every site needs one template of kind `page` and a published entry at `notFoundPath`.
- Add `"$schema": "../../.nuxt/vitrant-json-schema/template-schema.json"` for completion in your editor. The path is relative to the file.

### Menus

A menu is an entry of kind `menu` with a property `key`. An editor changes it on the canvas like a page. You render it with the same blocks.

`useVitrantMenus(locale?)` returns a ref to an object of menu snapshots by key. It is an async function: use `await` in `setup`. The object is empty when the site has no menu or the read fails, so the header must look right without links. A language without its own menu of a key gets the menu of the default language.

**Example only.** The key `primary`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

File `app/templates/site-header.schema.json`:

```json
{
  "$schema": "../../.nuxt/vitrant-json-schema/template-schema.json",
  "name": "site-header",
  "label": "Site header",
  "description": "The links of the header. Its key is primary.",
  "schemaVersion": 1,
  "kind": "menu",
  "fields": {
    "title": {
      "type": "text",
      "required": true,
      "max": 60
    },
    "key": {
      "type": "text",
      "required": true,
      "max": 40,
      "pattern": "^[a-z][a-z0-9]*(?:-[a-z0-9]+)*$",
      "patternMessage": "Use lowercase letters, digits, and single dashes.",
      "description": "The name the site renders the menu by."
    }
  },
  "root": {
    "itemType": "menu-item",
    "allow": [
      "menu-item",
      "locale-switch"
    ],
    "addLabel": "Add link",
    "min": 1,
    "max": 12
  }
}
```

The footer menu uses the generic menu template, which is in [Header and footer](#header-and-footer).

**Example only.** The keys `primary` and `footer`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

File `app/components/SiteHeader.vue`:

```vue
<template>
  <header>
    <a :href="home">
      <img v-if="logo !== undefined" :src="logo" :alt="name">
      <span v-else>{{ name }}</span>
    </a>
    <nav :aria-label="words.mainNavigation">
      <ul>
        <slot>
          <VitrantSnapshotView
            v-if="menu !== undefined"
            :snapshot="menu"
            :route="route"
            :asset-base-url="site.assetBaseUrl"
          />
        </slot>
      </ul>
    </nav>
  </header>
</template>

<script setup lang="ts">
import {
  type EntrySnapshot,
  hasText,
  sitePathUrl,
  type VitrantPublicConfig,
  vitrantSettingsAssetUrl,
  VitrantSnapshotView,
} from '@vitrant/vue'
import { computed } from 'vue'
import { wordsOf } from '../vitrant/words.ts'

const props = defineProps<{ menu?: EntrySnapshot | undefined; locale: string; route: string }>()
const site = useRuntimeConfig().public['vitrant'] as VitrantPublicConfig
const words = computed(() => wordsOf(props.locale))
const address = useVitrantAddress()
const home = computed(() => address(sitePathUrl(site, props.locale, '/')))
const settings = await useVitrantSettings(() => props.locale)
const name = computed(() => (hasText(settings.value['siteName']) ? settings.value['siteName'] : words.value.backHome))
const logo = computed(() => vitrantSettingsAssetUrl(settings.value, settings.value['logo']))
</script>
```

**Example only.** The key `footer`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

File `app/components/SiteFooter.vue`:

```vue
<template>
  <footer>
    <nav :aria-label="words.footerNavigation">
      <ul>
        <slot>
          <VitrantSnapshotView
            v-if="menu !== undefined"
            :snapshot="menu"
            :route="route"
            :asset-base-url="site.assetBaseUrl"
          />
        </slot>
      </ul>
    </nav>
  </footer>
</template>

<script setup lang="ts">
import { type EntrySnapshot, type VitrantPublicConfig, VitrantSnapshotView } from '@vitrant/vue'
import { computed } from 'vue'
import { wordsOf } from '../vitrant/words.ts'

const props = defineProps<{ menu?: EntrySnapshot | undefined; locale: string; route: string }>()
const site = useRuntimeConfig().public['vitrant'] as VitrantPublicConfig
const words = computed(() => wordsOf(props.locale))
</script>
```

`VitrantSnapshotView` renders a menu snapshot. Always pass `route`, so a menu item can mark the current page. Always pass `asset-base-url`, so images in the menu load. On the edit page the default slot holds the draft tree, and the published menu is not rendered.

File `app/blocks/MenuItem.schema.ts`:

```ts file=app/blocks/MenuItem.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'menu-item',
  label: 'Menu item',
  description: 'One entry of a menu: a label with a link, or a label alone as a group heading.',
  schemaVersion: 1,
  internal: true,
  fields: {
    label: { type: 'text', required: true, inline: true, max: 60, example: 'Contact' },
    link: { type: 'link', kinds: ['internal', 'external'], description: 'The page the entry opens. Leave it empty for a group heading.' },
  },
  slots: { items: { label: 'Nested items', itemType: 'menu-item', addLabel: 'Add nested item', max: 20 } },
}

export default schema
```

File `app/blocks/MenuItem.vue`:

```vue file=app/blocks/MenuItem.vue
<template>
  <li class="menu-item" v-bind="annotate()">
    <a
      v-if="link !== undefined"
      class="menu-item__link"
      :href="link.href"
      :rel="link.rel?.join(' ')"
      :aria-current="current ? 'page' : undefined"
      v-bind="annotate('label')"
    >
      {{ node.props.label }}
    </a>
    <span v-else class="menu-item__label" v-bind="annotate('label')">{{ node.props.label }}</span>
    <ul v-if="nested || editing" class="menu-item__children" v-bind="annotateSlot('items')">
      <VitrantSlot name="items" annotated />
    </ul>
  </li>
</template>

<script setup lang="ts">
import {
  type BlockProps,
  isEditMode,
  isLinkRef,
  slotList,
  useAnnotate,
  useAnnotateSlot,
  type VitrantPublicConfig,
  VitrantSlot,
} from '@vitrant/vue'
import { computed } from 'vue'
import { isCurrentLink } from './current-link.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const annotateSlot = useAnnotateSlot()
const site = useRuntimeConfig().public['vitrant'] as VitrantPublicConfig
const link = computed(() => (isLinkRef(props.node.props.link) ? props.context.resolveLink(props.node.props.link) : undefined))
const current = computed(() => link.value !== undefined && !link.value.external && isCurrentLink(link.value.href, props.context, site))
const nested = computed(() => slotList(props.node.slots, 'items').length > 0)
const editing = computed(() => isEditMode(props.context))
</script>

...
```

File `app/blocks/current-link.ts`:

```ts file=app/blocks/current-link.ts
import { type BlockContext, type LocaleSite, type LocaleSplit, routeSplitOf, siteAddress, splitLocale } from '@vitrant/vue'

/**
 * Returns true when a resolved link opens the page being rendered: the same content path in the same language,
 * whether the site carries the language in a prefix, in a parameter, or not at all. Any other parameter and an
 * anchor are left out, so a menu marks the entry of the current page with `aria-current`.
 */
export function isCurrentLink(href: string, context: Pick<BlockContext, 'route' | 'locale'>, site: LocaleSite): boolean {
  const [path = '', search = ''] = href.replace(/#.*$/s, '').split('?', 2)
  if (!path.startsWith('/')) {
    return false
  }
  const own = siteAddress(site, context.locale, context.route)
  return sameTarget(routeSplitOf(site, { path, query: queryOf(search) }), splitLocale(site, own.path, own.query))
}

/**
 * Reads the parameters of a query text into the record a route holds, with the first value of a repeated name.
 */
function queryOf(search: string): Record<string, string> {
  const query: Record<string, string> = {}
  for (const [name, value] of new URLSearchParams(search)) {
    if (!Object.hasOwn(query, name)) {
      query[name] = value
    }
  }
  return query
}

/**
 * Returns true when two addresses open the same content path in the same language.
 */
function sameTarget(one: LocaleSplit, other: LocaleSplit): boolean {
  return one.locale === other.locale && one.path === other.path
}
```

In the admin, the key of the header menu is `primary` and of the footer menu `footer`, as `regions.ts` names them. Tell the editors these keys in the description of the template. Create both menus and publish them. `primary` and `footer` are examples. First read the menus that the site has and use their keys. Write the key into the description of the template.

A menu with panels, such as a mega menu, must show all its content in edit mode. A panel that is closed there cannot be edited. Use `isEditMode(context)` to keep it open.

### Settings

Settings are values for the whole site, such as the name and the logo. Declare one template of kind `settings` with `root.allow: []`. Vitrant creates its single entry. An editor changes it in the site settings, section **Name, logo and contact**, and chooses **Publish settings**.

File `app/templates/site-settings.schema.json`:

```json
{
  "$schema": "../../.nuxt/vitrant-json-schema/template-schema.json",
  "name": "site-settings",
  "label": "Site settings",
  "description": "The facts of the whole site. Everything here is public.",
  "schemaVersion": 1,
  "kind": "settings",
  "fields": {
    "siteName": {
      "type": "text",
      "max": 40,
      "label": "Name on your website",
      "example": "Hearth Bakery"
    },
    "logo": {
      "type": "asset",
      "accept": [
        "image"
      ],
      "label": "Logo"
    }
  },
  "root": {
    "allow": []
  }
}
```

Never give a settings field a `default` with a name, an address, or a text of one business. Vitrant stores the default as the value of the site. The `example` above is an example for the editor and never reaches the website.

`useVitrantSettings(locale?)` returns a ref to the published values, as `SiteHeader.vue` shows. The object is empty when nothing is published, so always use a fallback. On the edit page and in the settings preview it holds the draft values.

- Read an asset field with `vitrantSettingsAssetUrl(settings, settings['logo'])`.
- Read a link field with `vitrantSettingsLink(settings, value)`, which returns `{ href, external, rel? }`.
- Both return undefined for a missing value.
- Keys that start with `_` belong to Vitrant. Never loop over all keys or spread the object onto an element.
- A `repeater` field holds a list of items with the same fields, such as social links.
- Settings are the same in every language. Put text that needs translation into a menu or an entry.
- Settings are public. Never store a secret there.

### Header and footer

Read this when you build the header or the footer of the site. [Header and footer](./core/content-model.md#header-and-footer) holds the parts and the rules that do not depend on the framework.

| Part | Where it is in this file |
| --- | --- |
| The shell with the skip link, the header, and the footer | [The shell](#the-shell) |
| The header and the footer components | `SiteHeader.vue` and `SiteFooter.vue` in [Menus](#menus) |
| The template of the header menu | [Menus](#menus) |
| Reading a menu by key | `useVitrantMenus()` in [Menus](#menus) |
| The name, the logo, and other site values | [Settings](#settings) |
| The header and the footer on the edit page | [The edit frame](#the-edit-frame) |

`SiteShell.vue` reads the menus with `useVitrantMenus()` and passes the menu of each key to `SiteHeader.vue` and `SiteFooter.vue`, which draw it with `VitrantSnapshotView` in a `header` and a `footer` element. On the edit page the frame passes the draft tree into the slot of the region that `regionOf()` names. A menu of the header template fills the header, and any other menu fills the footer.

The footer menu uses the generic menu template. Its key is `footer`. Add a text field to the settings template for a footer line, and read it with `useVitrantSettings()` as `SiteHeader.vue` reads the name.

**Example only.** The key `footer`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

File `app/templates/menu.schema.json`:

```json file=app/templates/menu.schema.json
{
  "$schema": "../../.nuxt/vitrant-json-schema/template-schema.json",
  "name": "menu",
  "label": "Menu",
  "description": "A list of links, such as the footer menu. The site header has a template of its own.",
  "schemaVersion": 1,
  "kind": "menu",
  "fields": {
    "title": { "type": "text", "required": true, "max": 60, "description": "What editors call this menu." },
    "key": {
      "type": "text",
      "required": true,
      "max": 40,
      "pattern": "^[a-z][a-z0-9]*(?:-[a-z0-9]+)*$",
      "patternMessage": "Use lowercase letters and digits, starting with a letter, with single dashes between them.",
      "description": "The name the site renders it by, such as footer. Lowercase letters, digits, and dashes."
    }
  },
  "root": { "itemType": "menu-item", "addLabel": "Add menu item", "min": 1, "max": 40 }
}
```

- Always read the keys of the menus that the site has. When the site names its footer menu otherwise, change `FOOTER_MENU_KEY` in `app/vitrant/regions.ts`.
- Never write a name, a link, or a footer line into a component. Read them from the menus and the settings.

### Collections

A collection groups entries of some templates in the admin, and names the lists of your blocks. Declare it in the module options, as the sample configuration does:

| Key | Type | Effect |
| --- | --- | --- |
| `key` | `string` | The id of the collection |
| `label` | `string` | The name in the admin |
| `templates` | `string[]` | The templates it holds |
| `defaultSort` | `{ field, direction: 'asc' \| 'desc' }` | The order of a new list |
| `columns` | `string[]` | The columns of the admin list |

Declare a collection for every template that a block lists.

The columns of a collection are template fields, so the editor changes them in the panel of an entry. For the headline and the date on an article page, see [A headline and a date for an article](#a-headline-and-a-date-for-an-article).

### Lists

A `query` field lists entries. The editor chooses what, the order, and how many. `fixed` sets parts the editor cannot change.

File `app/blocks/ArticleList.schema.ts`:

```ts file=app/blocks/ArticleList.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'article-list',
  label: 'Article list',
  description: 'A list of articles that fills itself as articles are published.',
  useWhen: 'Use it to show the newest articles on a page. The list changes on its own when an article is published.',
  synonyms: ['blog', 'news', 'feed', 'latest posts', 'overview'],
  schemaVersion: 1,
  category: 'listing',
  fields: {
    title: {
      type: 'text',
      inline: true,
      label: 'Heading',
      description: 'Shown above the list. Leave it empty for a list without a heading.',
      example: 'Latest articles',
      semantics: { role: 'heading', level: 2 },
    },
    query: {
      type: 'query',
      required: true,
      maxLimit: 20,
      fixed: { filters: { templates: ['article'] } },
      label: 'Articles to list',
    },
  },
}

export default schema
```

File `app/blocks/ArticleList.vue`:

```vue file=app/blocks/ArticleList.vue
<template>
  <section class="article-list" v-bind="annotate()">
    <h2 v-if="hasText(node.props.title)" :id="anchor" v-bind="annotate('title')">
      {{ node.props.title }}
    </h2>
    <p v-if="!resolved && editing" class="article-list__note">The articles appear here in a moment.</p>
    <ul v-if="resolved">
      <li v-for="item in items" :key="item.entryId">
        <a
          v-if="typeof item.path === 'string' && item.path.startsWith('/')"
          :href="address(item.path)"
        >
          {{ titleOf(item) }}
        </a>
        <span v-else>{{ titleOf(item) }}</span>
        <span v-if="item.draft" class="article-list__draft">Draft</span>
      </li>
    </ul>
  </section>
</template>

<script setup lang="ts">
import { type BlockProps, hasText, isEditMode, isResolvedListing, useAnnotate } from '@vitrant/vue'
import { computed } from 'vue'
import { anchorOf } from './anchors.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const address = useVitrantAddress()
const resolved = computed(() => isResolvedListing(props.node.props.query))
const editing = computed(() => isEditMode(props.context))
const items = computed(() => (isResolvedListing(props.node.props.query) ? props.node.props.query.items : []))
const anchor = computed(() => anchorOf(props.context))

/**
 * Reads the title of a listed item, falling back to its id when the properties carry no string title.
 */
function titleOf(item: { readonly entryId: string; readonly properties: unknown }): string {
  const title = (item.properties as { title?: unknown } | null)?.title
  return typeof title === 'string' && title.length > 0 ? title : item.entryId
}
</script>

...
```

The value is a `ResolvedListing`. Each item of `items` has `entryId`, `locale`, `kind`, `template`, `path` (missing for a record without a page), `version`, `properties`, and `draft` (true for an unpublished item in a preview).

- Wrap `item.path` in `useVitrantAddress()`. On a site with a language prefix, the path already carries it.
- Render an item without `path` without a link.
- Handle zero items, one item, and `maxLimit` items.
- The canvas fills a new list a moment later. Show a short note in edit mode until then.
- Get the image of an item with `vitrantImageOf(useRenderEnvironment(), item.properties['ogImage'], options)`.

### References

A `reference` field names one entry. On a published page and in a preview its value is the `ListingItem` of that entry, or `null` when the entry is not published. On the canvas it is `{ entryId }` for a moment after an editor picks. Always check with `isListingItem()` and render the placeholder in edit mode, as in `FeaturedEntry.vue` above. A reference inside a referenced entry is not expanded.

### Section styles

A section style arranges the items of a slot, such as a large first item and small tiles. Declare the styles, give them to the module option `sectionStyles`, and add a field of type `section-style` with `styles` to a block with exactly one slot.

File `app/blocks/section-styles.ts`:

```ts
import type { SectionStyleDeclaration } from '@vitrant/vue'

export const SECTION_STYLES: readonly SectionStyleDeclaration[] = [
  {
    id: 'bento',
    label: 'Feature and tiles',
    roles: [
      { id: 'lead', min: 1, max: 1 },
      { id: 'tiles', min: 2, max: 5 },
    ],
    min: 3,
    max: 6,
    phoneMap: 'lead-then-pairs',
    fallback: 'grid',
  },
  {
    id: 'grid',
    label: 'Grid',
    roles: [{ id: 'items', min: 1, max: 24 }],
    min: 1,
    max: 24,
    phoneMap: 'stack',
    fallback: null,
  },
]
```

File `app/blocks/CardGrid.schema.ts`:

```ts
import type { BlockSchema } from '@vitrant/vue'
import { SECTION_STYLES } from './section-styles.ts'

const schema: BlockSchema = {
  type: 'card-grid',
  label: 'Cards',
  description: 'Cards side by side, such as services or products.',
  useWhen: 'Use it for two or more things of one kind that a visitor compares.',
  synonyms: ['features', 'tiles', 'columns', 'bento'],
  schemaVersion: 1,
  category: 'layout',
  fields: {
    title: { type: 'text', inline: true, max: 80, example: 'What we do', semantics: { role: 'heading', level: 2 } },
    style: {
      type: 'section-style',
      label: 'Section style',
      description: 'How the cards are arranged.',
      styles: SECTION_STYLES.map((style) => style.id),
      default: 'grid',
    },
  },
  slots: { cards: { label: 'Cards', itemType: 'card', addLabel: 'Add card', min: 1, max: 24 } },
}

export default schema
```

File `app/blocks/CardGrid.vue`:

```vue
<template>
  <section class="card-grid" v-bind="annotate()">
    <h2
      v-if="hasText(node.props.title)"
      :id="anchor"
      v-bind="annotate('title')"
    >{{ node.props.title }}</h2>
    <div class="card-grid__items" :data-style="plan.style" :data-rest="rest" v-bind="annotateSlot('cards')">
      <div
        v-for="placed in plan.placed"
        :key="placed.item.occurrenceId"
        :data-role="placed.role"
      >
        <VitrantNodeList :nodes="[placed.item]" />
      </div>
      <template v-if="editing">
        <div v-for="item in plan.notPlaced" :key="item.occurrenceId">
          <VitrantNodeList :nodes="[item]" />
        </div>
      </template>
    </div>
    <p v-if="editing && plan.fallback !== undefined">{{ plan.fallback.reason }}</p>
  </section>
</template>

<script setup lang="ts">
import {
  type BlockProps,
  hasText,
  isEditMode,
  sectionStylePlan,
  slotList,
  useAnnotate,
  useAnnotateSlot,
  VitrantNodeList,
} from '@vitrant/vue'
import { computed } from 'vue'
import { anchorOf } from './anchors.ts'
import { SECTION_STYLES } from './section-styles.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const annotateSlot = useAnnotateSlot()
const editing = computed(() => isEditMode(props.context))
const anchor = computed(() => anchorOf(props.context))
const plan = computed(() => {
  const cards = slotList(props.node.slots, 'cards')
  const items = editing.value ? cards : cards.filter((card) => card.hiddenBy === undefined)
  const style = hasText(props.node.props.style) ? props.node.props.style : 'grid'
  const planned = sectionStylePlan({ style, styles: SECTION_STYLES, items })
  const result = planned.ok ? planned : sectionStylePlan({ style: 'grid', styles: SECTION_STYLES, items })
  if (!result.ok) {
    throw new Error(result.error)
  }
  return result.value
})
const rest = computed(() => {
  const drawn = plan.value.placed.filter((placed) => placed.role !== 'lead').length
  return (drawn + (editing.value ? plan.value.notPlaced.length : 0)) % 3
})
</script>

<style>
.card-grid__items {
  display: grid;
  gap: var(--your-gap);

  /* your breakpoint, and your number of cards on a row */
  @media (min-width: 48rem) {
    grid-template-columns: repeat(6, minmax(0, 1fr));

    & > * {
      grid-column: span 2;
    }

    &[data-rest='1'] > :nth-last-child(-n + 4),
    &[data-rest='2'] > :nth-last-child(-n + 2) {
      grid-column: span 3;
    }

    &[data-rest] > :only-child,
    & > [data-role='lead'] {
      grid-column: 1 / -1;
    }
  }
}
</style>
```

The grid has three cards on a row. When one card or two cards remain, the last rows hold two cards each, so no card stands alone. `data-rest` carries that remainder. The breakpoint and the three cards are examples: take them from the design of the user.

`sectionStylePlan({ style, styles, items, drawn? })` from `@vitrant/vue` returns a result. `value.style` is the style to draw. It is the `fallback` when there are fewer items than `min`. `value.placed` gives each item its `role`. `value.notPlaced` holds items above `max`. `value.fallback.reason` explains a fallback. Show the not placed items and the reason in edit mode only.

### Site Design

**Site Design** exists only on the theme library. Your project owns the design, and the adapter has no design reader for it. Declare no `design` option and no `site-design` field: the manifest push refuses both with 422 `site-design-library-only`.

Verify: change a menu entry and a setting, publish, and load a page. Both changes show. Add a page to a list, publish it, and check that the list holds it.


## Languages and countries

Read this when the site has more than one language or country.

Vitrant owns the languages. The build reads them from the site record. After an administrator changes **Languages** or **Countries**, build and deploy the frontend again. A restart is not enough. See [core/delivery.md](core/delivery.md#languages) and [core/delivery.md](core/delivery.md#countries).

### Addresses

The languages and the countries are those of the site settings. English (`en`) and German (`de`) here are examples.

| Setting of the site | Default language, here English | Second language, here German |
| --- | --- | --- |
| `localePrefix: 'non-default'` | `/about` | `/de/about` |
| `localePrefix: 'always'` | `/en/about` | `/de/about` |
| `localePrefix: 'never'` | `/about` | only one language shows |
| `localeParameter: 'lang'` | `/about` | `/about?lang=de` |

The module resolves all forms. Your code must do these things:

- Use `context.locale` in a block and `snapshot.locale` in the page. Never read the language from the address.
- Pass that locale to `useVitrantMenus()`, `useVitrantSettings()`, and `useVitrantSearch()`.
- Build your own addresses with `sitePathUrl(site, locale, path)` and the whole public configuration as `site`. An object with only `defaultLocale` and `localePrefix` loses a language parameter.
- Wrap them with `useVitrantAddress()`.
- Where there is no page, such as `error.vue`, read the locale with `routeSplitOf(site, route)`. It returns `{ locale, path, prefixed }`. For a plain path use `splitLocale(site, path, localeSearchOf(site, query))`.
- Keep your own words in every language of the site, with the default language as the fallback, as `app/vitrant/words.ts` does.
- Format dates, numbers, and money as [Dates, numbers, and money](#dates-numbers-and-money) tells.
- For a form with `method="get"`, add each query parameter of its action as a hidden input. The fields replace the query, so the language is lost otherwise.

A language parameter needs a delivery mode that renders on request. A cache or CDN in front of the site must include the parameter in its key.

### When the build cannot read the languages

| Run | Without the languages of the site |
| --- | --- |
| `nuxt build`, `nuxt generate` | Stops |
| `nuxt dev` | Warns and serves English alone |
| `nuxt prepare` | Reads nothing |

English alone is a built-in last resort of the package. It is not a default to keep. A production build must reach the API. When it cannot, name the languages of the site in the `vitrant` options of `nuxt.config.ts`: `locales`, `defaultLocale`, `localePrefix`, and `countries` when the site has them. Keep them equal to the site. The build log shows `The languages of site "<id>" come from the site: ...` when it read them.

### Dates, numbers, and money

The languages and countries of the site decide every format. Never write a fixed locale, currency, or time zone into your code. [core/delivery.md](core/delivery.md#dates-numbers-and-zones) has the rules.

- `context.locale` and `snapshot.locale` are the locale for `Intl`.
- `useRuntimeConfig().public['vitrant']` has `countries` and `timeZone`. Give the whole object to `localeTimeZone(site, locale)` for a time, and to `currencyOfLocale(site, locale)` for money.
- Write a day without a time with `timeZone: 'UTC'`.

The language names in the schema of the next section, such as `English` and `Deutsch`, are examples of what an editor types. Each item of the switch comes from the editor, and each address from the published versions of the page.

### The language switch

`useVitrantLanguageVersions()` returns the published versions of the current page, `{ locale, href }`, with the page itself. It is empty on the 404 page, on the edit page, and for a draft that is not live. So a switch needs a fallback link that the editor sets.

Make the switch a block with a slot of language items, and let the editor place it in the header menu. [Slots](#slots) shows the list block. This is the item block.

File `app/blocks/LocaleLink.schema.ts`:

```ts file=app/blocks/LocaleLink.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'locale-link',
  label: 'Language',
  description:
    'One language of a language switch. It opens the current page in that language, or the page you choose here when there is none.',
  schemaVersion: 1,
  internal: true,
  fields: {
    code: {
      type: 'text',
      required: true,
      inline: true,
      max: 8,
      label: 'Short name',
      description: 'The few letters the header shows, such as EN.',
      example: 'EN',
    },
    language: {
      type: 'text',
      required: true,
      max: 40,
      label: 'Language name',
      description: 'The name of the language in that language, read out by screen readers, such as Deutsch.',
      example: 'English',
      searchable: false,
    },
    locale: {
      type: 'text',
      required: true,
      max: 20,
      pattern: '^[a-z]{2,3}(?:-[a-z0-9]{2,8})*$',
      patternMessage: 'Use the lowercase language tag of the site, such as en or de-at.',
      label: 'Locale',
      description: 'The locale of the site this language is, such as en or de. The current one is marked.',
      example: 'en',
      searchable: false,
    },
    link: {
      type: 'link',
      kinds: ['internal'],
      required: true,
      description: 'The page the language opens when the current page has no version in it, usually the start page of that language.',
    },
  },
}

export default schema
```

File `app/blocks/LocaleLink.vue`:

```vue file=app/blocks/LocaleLink.vue
<template>
  <li class="locale-link" v-bind="annotate()">
    <component
      :is="href === undefined ? 'span' : 'a'"
      class="locale-link__link"
      :href="href"
      :hreflang="locale"
      :lang="locale"
      :aria-current="current ? 'true' : undefined"
    >
      <span aria-hidden="true" v-bind="annotate('code')">{{ node.props.code }}</span>
      <span class="visually-hidden">{{ node.props.language }}</span>
    </component>
  </li>
</template>

<script setup lang="ts">
import {
  type BlockProps,
  hasText,
  isLinkRef,
  sitePathUrl,
  useAnnotate,
  useVitrantLanguageVersions,
  VITRANT_PAGE_KEY,
  type VitrantPublicConfig,
} from '@vitrant/vue'
import { computed, inject } from 'vue'
import { linkedLocaleOf } from './country-links.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const versions = useVitrantLanguageVersions()
const site = useRuntimeConfig().public['vitrant'] as VitrantPublicConfig
const link = computed(() => (isLinkRef(props.node.props.link) ? props.context.resolveLink(props.node.props.link) : undefined))
const named = computed(() => (hasText(props.node.props.locale) ? props.node.props.locale : undefined))
const locale = computed(() => (named.value === undefined ? undefined : linkedLocaleOf(site, named.value, props.context.locale)))
const current = computed(() => locale.value === props.context.locale)
const page = inject(VITRANT_PAGE_KEY, undefined)
const live = page?.status === 'page' && page.renderMode === 'production'
const address = useVitrantAddress()
const own = computed(() => (current.value && live ? address(sitePathUrl(site, props.context.locale, props.context.route)) : undefined))
const href = computed(() => versions.find((version) => version.locale === locale.value)?.href ?? own.value ?? link.value?.href)
</script>

...
```

File `app/blocks/country-links.ts`:

```ts file=app/blocks/country-links.ts
import {
  type AddressSite,
  addressOriginOf,
  countryDefaultLocale,
  countryOfLocale,
  findCountry,
  GLOBAL_COUNTRY,
  languageOf,
  localeOf,
  type Site,
  sameAddressSpace,
  sitePathUrl,
} from '@vitrant/vue'

export type CountryLinkSite = AddressSite & Pick<Site, 'locales'>

export interface CountryStart {
  readonly locale: string
  readonly href: string
}

/**
 * Returns the language a locale tag of the site stands for: a tag of a country without that country, and any other
 * tag as it is, because "en-gb" is a plain language on a site that does not list that country.
 */
function languageOfTag(site: Pick<Site, 'countries'>, locale: string): string {
  return countryOfLocale(site, locale) === undefined ? locale : languageOf(locale)
}

/**
 * Names the country of the page a block renders on: the code of the country of its locale tag, or "global".
 */
export function pageCountryOf(site: Pick<Site, 'countries'>, locale: string): string {
  return countryOfLocale(site, locale) ?? GLOBAL_COUNTRY
}

/**
 * Names the locale tag a link of the language switch opens from a page: the tag the editor chose, and on a page of a
 * country that offers the language, that language in the country, so one Global menu serves every country.
 */
export function linkedLocaleOf(site: Pick<Site, 'countries'>, linked: string, page: string): string {
  const country = findCountry(site, countryOfLocale(site, page))
  const language = languageOfTag(site, linked)
  return country?.languages.includes(language) === true ? localeOf(language, country.code) : linked
}

/**
 * Names the locale tag the start page of a country has for a visitor of a page: the language of the page where the
 * country offers it, else the default language of the country, and for Global the default locale of the site.
 */
function startLocaleOf(site: CountryLinkSite, page: string, country: string): string | undefined {
  const language = languageOfTag(site, page)
  if (country === GLOBAL_COUNTRY) {
    return [language, site.defaultLocale].find((tag) => site.locales.includes(tag) && countryOfLocale(site, tag) === undefined)
  }
  const listed = findCountry(site, country)
  if (listed === undefined) {
    return undefined
  }
  return listed.languages.includes(language) ? localeOf(language, country) : countryDefaultLocale(listed)
}

/**
 * Finds the start page a link of the country switch opens when the page has no version in a country. The address is
 * whole where another origin serves the country, and there is none while that origin is not known.
 */
export function countryStartOf(site: CountryLinkSite, page: string, country: string): CountryStart | undefined {
  const locale = startLocaleOf(site, page, country)
  if (locale === undefined) {
    return undefined
  }
  const path = sitePathUrl(site, locale, '/')
  if (sameAddressSpace(site, page, locale)) {
    return { locale, href: path }
  }
  const origin = addressOriginOf(site, locale) ?? ''
  return origin.length === 0 ? undefined : { locale, href: `${origin}${path}` }
}
```

### Countries

A site with countries has one more tag per country and language, such as `de-at`. Pages without a country are **Global** pages. A country shows the Global page unless it has its **Own version** or the page is **Not available** there. Your blocks and pages need no change.

`useVitrantCountryVersions()` returns `{ country, locale, href }`. `country` is a country code or `global`. It lists the same page in the same language in Global and in the other countries. For a country on its own domain, `href` is a whole address. A country switch works like the language switch: find the version of the chosen country, else link to `countryStartOf()` of the file above.

Never redirect a visitor to another country by IP address or browser language. Offer a switch or a link.

A country with its own domain needs its own deployment of the same build with `VITRANT_COUNTRY=<code>`. Set `VITRANT_ADMIN_ORIGINS` on it too. Let only one deployment push the manifest.

### Old addresses

When the site moves the language from the path to a parameter, the old addresses redirect with 301 after a new build. When it moves from a parameter into the path, or renames the parameter, also set `formerLocaleParameter` to the old name.

Verify: open a page in each language and each country of the site. Check `<html lang>`, the canonical link, the `hreflang` links, the header menu, the switch, and the formats. A language without words of your own shows the words of the default language.

## Previews

Read this when you handle drafts, preview links, launches, or **View as**.

A visitor never sees a draft. A draft renders only in these places:

| Place | Address | Notice |
| --- | --- | --- |
| The editor canvas | `/_vitrant/edit` | The admin shows its own |
| The preview in the admin | the real page address, framed | The admin shows its own |
| A shared preview link of an entry | `/_vitrant/preview/<entry id>` | Yours |
| The preview of a launch | `/_vitrant/site-preview/<address>` | Yours |

The link first opens `/_vitrant/preview?token=<token>&to=<path>`. The module sets the cookie `vitrant_preview` (HTTP only, 15 minutes) and redirects. `/_vitrant/leave-preview?to=<path>` removes it. A plain visit ignores the cookie.

### What your frontend does

1. Render `PreviewNotice` when `useVitrantPreviewState().isPreview` is true.
2. Link to `leaveUrl`.
3. Show `issues` when a draft cannot render.
4. Name the launch with `launch.name` and `launch.changes`, with the page `status`.
5. Show `viewedAs` when an editor previews as a certain visitor.
6. Wrap every address that you build with `useVitrantAddress()`.
7. Show your words for the two preview ends in `error.vue`.

`useVitrantPreviewState()` returns:

| Key | Type | Value |
| --- | --- | --- |
| `isPreview` | `boolean` | A draft outside the frame of the admin |
| `leaveUrl` | `string` | The leave address |
| `issues` | `{ code?, message? }[]` | Why a draft did not render |
| `launch` | `{ name, changes }` or missing | Set on pages of a launch preview |
| `viewedAs` | `string` or missing | Words that describe the visitor |
| `sitePreview` | `boolean` | The page is below `/_vitrant/site-preview` |

### The site preview

The site preview shows the whole site as a launch will leave it. The module renders your pages below the prefix, rewrites the links of content, menus, lists, switches, and search results into the prefix, sends `no-store` and `noindex`, and leaves out canonical links. Links that an editor typed into rich text, and links that you build without `useVitrantAddress()`, leave the preview.

`useVitrantAddress()` returns a function `(address) => string`. Below the prefix it adds the prefix. It also adds the base path of the app. `useVitrantAddress({ live: true })` never adds the preview prefix. Use it for the link to the live site.

### View as

An editor can view a draft as a certain visitor. The module decides the visibility rules for that visitor. You write no code, only show `viewedAs`.

See [core/editing.md](core/editing.md#previews-and-the-preview-notice).

Verify: open a shared preview link of an entry. The page shows the draft and your notice. The leave link returns to the published page.

## Search, files, redirects, and the head

Read this when you add search, downloadable files, a sitemap, or need to know what the head holds.

### Site search

Set the module option `search: { mode: 'published', resultsPath: '/search' }`. Also turn on **Site search** in the settings of the site, with the same mode. Add `search` only for a site with search. `mode` and `resultsPath` must equal **Mode** and **Results path** under **Site search** in the site settings, so read them there first. `/search` is an example.

| Mode | Source |
| --- | --- |
| `off` | No search |
| `published` | An index file that each publish writes. Needs no other service |
| `server` | The search driver of the API |

The index holds pages only. A page with `noindex` in its `robots` property stays out.

`useVitrantSearch(locale?)` returns:

| Key | Type | Value |
| --- | --- | --- |
| `answer` | `Ref<SiteSearchAnswer \| undefined>` | `{ available: true, mode, query, hits }`, or `{ available: false, mode, reason, hits: [] }` |
| `pending` | `Ref<boolean>` | A request runs |
| `failed` | `Ref<boolean>` | The request failed |
| `resultsPath` | `ComputedRef<string \| undefined>` | The content path of the results page |
| `resultsAddress` | `ComputedRef<SiteAddress \| undefined>` | Its address as `{ path, query }` in the current language |
| `hrefOf(hit)` | function | The address of a hit |
| `run(text, limit?)` | `Promise<void>` | Searches. Blank text clears. It never throws |

A hit has `path`, `title`, and `summary`. `reason` is `search-off`, `not-indexed`, or `index-unavailable`. Show a sentence for each state: pending, failed, not available, no hits, and results.

File `app/blocks/SearchBlock.schema.ts`:

```ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'search',
  label: 'Search',
  description: 'A search field for the whole site. The pages that match are listed under it, each with a link.',
  useWhen: 'Use it once, on the search results page. For links to the sections of one page, use Table of contents.',
  synonyms: ['site search', 'find', 'results', 'query', 'lookup', 'search box'],
  schemaVersion: 1,
  category: 'navigation',
  placeholder: 'Results appear here on the published page, once a visitor has typed something.',
  fields: {
    label: {
      type: 'text',
      inline: true,
      searchable: false,
      max: 60,
      default: 'Search this site',
      label: 'Field label',
      description: 'Shown above the field. Say what a visitor can search for.',
      example: 'Search this site',
    },
    placeholder: {
      type: 'text',
      max: 80,
      label: 'Placeholder',
      description: 'Shown inside the field until a visitor types. Leave it empty for a plain field.',
      example: 'A word from the page',
      searchable: false,
    },
    buttonLabel: {
      type: 'text',
      inline: true,
      max: 30,
      default: 'Search',
      label: 'Button label',
      description: 'The word on the button next to the field.',
      searchable: false,
    },
    emptyText: {
      type: 'text',
      inline: true,
      multiline: true,
      max: 200,
      default: 'No page matches that. Try another word, or a shorter one.',
      label: 'Message for no results',
      description: 'Shown when no page matches what the visitor typed. One or two sentences.',
      searchable: false,
    },
  },
}

export default schema
```

File `app/blocks/SearchBlock.vue`:

```vue file=app/blocks/SearchBlock.vue
<template>
  <section class="search" v-bind="annotate()">
    <form class="search__form" role="search" @submit.prevent="submit">
      <label :for="inputId" class="search__label" v-bind="annotate('label')">
        {{ textOf('label') }}
      </label>
      <div class="search__row">
        <input
          :id="inputId"
          v-model="text"
          type="search"
          name="q"
          class="search__input"
          :placeholder="textOf('placeholder')"
          enterkeyhint="search"
        >
...
      </div>
    </form>
    <p v-if="editing" class="search__note">{{ schema.placeholder }}</p>
    <p v-else class="search__status" role="status">
      {{ state.kind === 'idle' ? '' : state.text }}
    </p>
    <ol v-if="state.kind === 'results'" class="search__results">
      <li v-for="hit in state.hits" :key="hit.path" class="search__hit">
        <a class="search__link" :href="search.hrefOf(hit)">{{ hit.title }}</a>
        <p v-if="hasText(hit.summary)" class="search__summary">{{ hit.summary }}</p>
      </li>
    </ol>
  </section>
</template>

<script setup lang="ts">
import { type BlockProps, hasText, isEditMode, useAnnotate } from '@vitrant/vue'
import { computed, onMounted, ref, watch } from 'vue'
import schema from './SearchBlock.schema.ts'
import { searchQueryOf, searchStateOf } from './search-state.ts'

type TextField = 'label' | 'placeholder' | 'buttonLabel' | 'emptyText'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const route = useRoute()
const router = useRouter()
const search = useVitrantSearch(() => props.context.locale)
const editing = computed(() => isEditMode(props.context))
const inputId = computed(() => `search-${props.node.occurrenceId}`)
const urlQuery = computed(() => searchQueryOf(route.query['q']))
const text = ref(urlQuery.value)
const state = computed(() =>
  searchStateOf({
    answer: search.answer.value,
    pending: search.pending.value,
    failed: search.failed.value,
    emptyText: textOf('emptyText'),
  }),
)

/**
 * Reads a text field of the block, falling back to the default the schema declares.
 */
function textOf(field: TextField): string {
  const value = props.node.props[field]
  if (hasText(value)) {
    return value
  }
  const fallback = schema.fields[field]?.default
  return hasText(fallback) ? fallback : ''
}

/**
 * Writes the query into the URL, which runs the search and keeps the results page linkable. A query that is
 * already in the URL runs again, so a second press retries a request that failed.
 */
function submit(): void {
  if (editing.value) {
    return
  }
  const trimmed = text.value.trim()
  if (trimmed === urlQuery.value) {
    void search.run(trimmed)
    return
  }
  const others = Object.fromEntries(Object.entries(route.query).filter(([key]) => key !== 'q'))
  void router.push({ query: trimmed.length === 0 ? others : { ...others, q: trimmed } })
}

watch(urlQuery, (query) => {
  if (editing.value) {
    return
  }
  text.value = query
  void search.run(query)
})

onMounted(() => {
  if (!editing.value) {
    void search.run(urlQuery.value)
  }
})
</script>

...
```

The first gap in the component is the button. Put this there, after the `input`:

```vue
<span v-if="editing" class="search__button"><span v-bind="annotate('buttonLabel')">{{ node.props['buttonLabel'] }}</span></span>
<button v-else type="submit" class="search__button">{{ textOf('buttonLabel') }}</button>
```

The button needs two markups, as the send button of [Forms](#forms) does. `placeholder` stays in the panel, because it is an attribute. The edit page shows no results, so render `emptyText` there for the editor to type into. In edit mode, show the stored values alone, without a fallback.

Each text of the schema above has `searchable: false`. Else the search page is a hit for the words of its own hint. A new manifest does not build the index again: after you change `searchable`, change one page in each language and publish it.

File `app/blocks/search-state.ts`:

```ts file=app/blocks/search-state.ts
import type { SiteSearchAnswer } from '@vitrant/vue'

export type SearchHit = SiteSearchAnswer['hits'][number]

export type SearchState =
  | { readonly kind: 'idle' }
  | { readonly kind: 'pending'; readonly text: string }
  | { readonly kind: 'notice'; readonly text: string }
  | { readonly kind: 'results'; readonly text: string; readonly hits: readonly SearchHit[] }

export interface SearchStateInput {
  readonly answer: SiteSearchAnswer | undefined
  readonly pending: boolean
  readonly failed: boolean
  readonly emptyText: string
}

const PENDING_TEXT = 'Searching.'
const FAILED_TEXT = 'The search could not be sent. Check your connection and try again.'
const UNAVAILABLE_TEXT = 'Search is not available right now.'
const UNAVAILABLE_TEXTS: Readonly<Record<string, string>> = {
  'search-off': 'Search is switched off on this site.',
  'not-indexed': 'This site has not been indexed yet, so there is nothing to search. Try again later.',
  'index-unavailable': 'Search is not available right now. Try again in a moment.',
}

/**
 * Reads the query out of the `q` parameter of a route, which the router hands over as a string or a list of them.
 */
export function searchQueryOf(value: unknown): string {
  const first = Array.isArray(value) ? value[0] : value
  return typeof first === 'string' ? first.trim() : ''
}

/**
 * Turns the answer of the search into the one state the block shows: the sentence of the status region,
 * and the hits when there are some. A pending request wins over the answer it replaces.
 */
export function searchStateOf(input: SearchStateInput): SearchState {
  if (input.pending) {
    return { kind: 'pending', text: PENDING_TEXT }
  }
  if (input.failed) {
    return { kind: 'notice', text: FAILED_TEXT }
  }
  const answer = input.answer
  if (answer === undefined) {
    return { kind: 'idle' }
  }
  if (!answer.available) {
    return { kind: 'notice', text: UNAVAILABLE_TEXTS[answer.reason] ?? UNAVAILABLE_TEXT }
  }
  if (answer.hits.length === 0) {
    return { kind: 'notice', text: input.emptyText }
  }
  return { kind: 'results', text: resultsSentence(answer.hits.length, answer.query), hits: answer.hits }
}

/**
 * Says how many pages matched, with the query the count belongs to.
 */
export function resultsSentence(count: number, query: string): string {
  return `${count} ${count === 1 ? 'result' : 'results'} for "${query}".`
}
```

This block reads the route and the router, which is the one exception to the block rule: the query of a results page belongs in the address.

File `app/templates/search.schema.json`:

```json
{
  "$schema": "../../.nuxt/vitrant-json-schema/template-schema.json",
  "name": "search",
  "label": "Search results",
  "description": "The page visitors search the site from.",
  "schemaVersion": 1,
  "kind": "page",
  "fields": {
    "title": {
      "type": "text",
      "required": true,
      "max": 70,
      "description": "Shown in the browser tab and in search results.",
      "semantics": {
        "role": "heading",
        "level": 1
      }
    },
    "description": {
      "type": "text",
      "max": 160,
      "description": "Shown under the title in search results.",
      "semantics": {
        "role": "summary"
      }
    },
    "canonical": {
      "type": "text",
      "max": 2000,
      "label": "Canonical URL",
      "description": "Leave it empty to use the address of this page.",
      "searchable": false
    },
    "robots": {
      "type": "enum",
      "options": [
        "index,follow",
        "noindex,follow",
        "index,nofollow",
        "noindex,nofollow"
      ],
      "labels": {
        "index,follow": "Index and follow",
        "noindex,follow": "Hide from search engines",
        "index,nofollow": "Index, do not follow links",
        "noindex,nofollow": "Hide and do not follow"
      },
      "label": "Robots",
      "searchable": false
    },
    "ogTitle": {
      "type": "text",
      "max": 95,
      "label": "Share title",
      "searchable": false
    },
    "ogDescription": {
      "type": "text",
      "max": 200,
      "multiline": true,
      "label": "Share description",
      "searchable": false
    },
    "ogImage": {
      "type": "asset",
      "accept": [
        "image"
      ],
      "label": "Share image"
    },
    "structuredData": {
      "type": "text",
      "multiline": true,
      "max": 20000,
      "label": "Structured data",
      "searchable": false
    }
  },
  "titleField": "title",
  "sections": [
    {
      "key": "page",
      "label": "Page",
      "fields": [
        "title",
        "description"
      ]
    },
    {
      "key": "seo",
      "label": "SEO",
      "fields": [
        "canonical",
        "robots",
        "ogTitle",
        "ogDescription",
        "ogImage",
        "structuredData"
      ],
      "advanced": true
    }
  ],
  "root": {
    "allow": [
      "heading",
      "text",
      "search"
    ],
    "require": [
      {
        "type": "search",
        "min": 1,
        "max": 1
      }
    ]
  }
}
```

Let the editor create a page of this template at the `resultsPath` in each language.

**Pages your frontend answers itself.** Until an editor creates that page, the address would answer 404. `provideVitrantOwnPages({ owns, page })` in `app.vue` names addresses your app answers: `owns({ locale, path })` returns true, and `page` renders with the props `locale` and `path` and the status 200. A Vitrant page, redirect, or file at the address wins. `app.vue` above does it with this component.

File `app/vitrant/OwnPage.vue`:

```vue file=app/vitrant/OwnPage.vue
<template>
  <SiteShell :locale="locale" :route="path">
    <main id="content" class="page page--search">
      <h1>{{ schema.label }}</h1>
      <form role="search" method="get">
        <label for="own-search">{{ schema.fields['label']?.default }}</label>
        <input
          id="own-search"
          type="search"
          name="q"
          :value="query"
        >
        <button type="submit">{{ schema.fields['buttonLabel']?.default }}</button>
      </form>
      <p class="search__status" role="status">{{ state.kind === 'idle' ? '' : state.text }}</p>
      <ol v-if="state.kind === 'results'" class="search__results">
        <li v-for="hit in state.hits" :key="hit.path">
          <a :href="search.hrefOf(hit)">{{ hit.title }}</a>
        </li>
      </ol>
    </main>
  </SiteShell>
</template>

<script setup lang="ts">
import { computed, onMounted } from 'vue'
import schema from '../blocks/SearchBlock.schema.ts'
import { searchQueryOf, searchStateOf } from '../blocks/search-state.ts'

const props = defineProps<{ locale: string; path: string }>()
const route = useRoute()
const search = useVitrantSearch(() => props.locale)
const query = computed(() => searchQueryOf(route.query['q']))
const empty = schema.fields['emptyText']?.default
const state = computed(() =>
  searchStateOf({
    answer: search.answer.value,
    pending: search.pending.value,
    failed: search.failed.value,
    emptyText: typeof empty === 'string' ? empty : '',
  }),
)
useHead({ title: schema.label, htmlAttrs: { lang: props.locale }, meta: [{ name: 'robots', content: 'noindex' }] })

onMounted(() => {
  void search.run(query.value)
})
</script>
```

`useVitrantOwnPages()` reads the declaration, and `ownPageOf(pages, address, found)` returns the component for an address that Vitrant does not hold.

### File routes

A file route is an entry that serves a file at a stable address, such as `/downloads/prices.pdf`. Declare a template of kind `file`.

File `app/templates/document.schema.ts`:

```ts file=app/templates/document.schema.ts
import { FILE_KIND, FILE_TEMPLATE_FIELDS, type TemplateSchema } from '@vitrant/vue'

const schema: TemplateSchema = {
  name: 'document',
  label: 'Document',
  description: 'A file at an address of the site, such as a price list. Replace the file in the media library and the address stays.',
  schemaVersion: 1,
  kind: FILE_KIND,
  fields: {
    title: {
      type: 'text',
      required: true,
      max: 120,
      description: 'What editors call this document. Lists and the link picker show it.',
      example: 'Price list 2026',
    },
    ...FILE_TEMPLATE_FIELDS,
  },
  titleField: 'title',
  root: { allow: [] },
}

export default schema
```

`FILE_TEMPLATE_FIELDS` adds `file`, `downloadName`, `disposition` (`inline` or `attachment`), `delivery` (`redirect` or `proxy`), `sitemap`, and `noLocalePrefix`. You write no component.

- A `redirect` file answers 302 to the file at `/_vitrant/assets/<asset>/file`, or below `VITRANT_ASSET_BASE_URL` when you set it.
- A `proxy` file streams the bytes from your server, with range requests. It renders on request, so use it only when a client cannot follow a redirect.
- Link to a file with a link field of kind `internal` that points to the entry.

### Redirects

An editor sets redirects in the admin, and a renamed page creates one. The module answers them. You write no code. Do not add Nuxt `redirect` route rules for content addresses. A redirect leaves with `max-age=0, must-revalidate`, so a browser asks again.

Paths with a trailing slash or upper case letters redirect to the canonical form.

### The head

`page.head` holds the head of a page, and `useHead(page.head)` writes it. It builds:

- `title` from `title`
- `meta description` from `description`
- `meta robots` from `robots`
- `og:title` and `og:description` from `ogTitle` and `ogDescription`, else from title and description
- `og:image` from `ogImage` at width 1200
- the canonical link from `canonical`, else from the page address with the **Site address**
- `og:url` when the canonical is absolute
- one `hreflang` link per language version
- `ld+json` from `structuredData` when it is valid JSON
- `<html lang>` from the language of the entry

Set `titleTemplate` in `app.head` of Nuxt to add the site name. Do not add your own canonical or robots tags to pages.

`seoHead(snapshot, input)` builds the same data from a snapshot, and `vitrantHeadOf(snapshot, input)` adds the language. `input` is `SeoHeadInput`: `pageUrl`, `assetBaseUrl`, `alternates`, `noindex`, `temporaryAddress`, `withoutCanonical`. `structuredDataScript(value)` returns safe JSON text or undefined. `SEO_PROPERTIES` names the property keys, `ROBOTS_OPTIONS` the values for the `robots` enum, and `PREVIEW_ROBOTS` the value of previews.

Canonical links, alternate language links, and the sitemap need an origin. Set **Site address** on the **Overview** of the site, then build again.

### Sitemap and robots.txt

The module writes no sitemap. It gives the data to your server routes.

File `server/routes/sitemap.xml.ts`:

```ts file=server/routes/sitemap.xml.ts
import { sitemapXml } from '../../app/sitemap/sitemap-files.ts'

/**
 * Serves the sitemap of this deployment: every published page of the locale tags it serves, on its own origin.
 */
export default defineEventHandler(async (event) => {
  const pages = await vitrantSitemapEntries(event)
  setResponseHeader(event, 'content-type', 'application/xml; charset=utf-8')
  return sitemapXml(pages)
})
```

File `server/routes/robots.txt.ts`:

```ts file=server/routes/robots.txt.ts
import { robotsText } from '../../app/sitemap/sitemap-files.ts'

/**
 * Serves the robots.txt of this deployment, which names the sitemap of its own origin.
 */
export default defineEventHandler((event) => {
  const origin = vitrantSiteOrigin(event)
  const base = useRuntimeConfig(event).app.baseURL.replace(/\/+$/, '')
  setResponseHeader(event, 'content-type', 'text/plain; charset=utf-8')
  return robotsText(origin === undefined ? undefined : `${origin}${base}/sitemap.xml`)
})
```

File `app/sitemap/sitemap-files.ts`:

```ts file=app/sitemap/sitemap-files.ts
export interface SitemapPage {
  readonly loc: string
  readonly lastModified?: string
  readonly alternates: readonly { readonly hreflang: string; readonly href: string }[]
}

const XML_CHARACTERS: Readonly<Record<string, string>> = { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&apos;' }

/**
 * Writes a text for an XML document, with the five characters XML reserves as entities.
 */
function xmlText(value: string): string {
  return value.replace(/[&<>"']/g, (character) => XML_CHARACTERS[character] ?? character)
}

/**
 * Writes the sitemap of a deployment: one `url` per page with its address, its last change, and one `xhtml:link` per
 * version of the page, which is how a sitemap names the languages and the countries of a page.
 */
export function sitemapXml(pages: readonly SitemapPage[]): string {
  const urls = pages.map((page) => {
    const lines = [
      `    <loc>${xmlText(page.loc)}</loc>`,
      ...(page.lastModified === undefined ? [] : [`    <lastmod>${xmlText(page.lastModified)}</lastmod>`]),
      ...page.alternates.map(
        ({ hreflang, href }) => `    <xhtml:link rel="alternate" hreflang="${xmlText(hreflang)}" href="${xmlText(href)}"/>`,
      ),
    ]
    return `  <url>\n${lines.join('\n')}\n  </url>`
  })
  return [
    '<?xml version="1.0" encoding="UTF-8"?>',
    '<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9" xmlns:xhtml="http://www.w3.org/1999/xhtml">',
    ...urls,
    '</urlset>',
    '',
  ].join('\n')
}

/**
 * Writes the robots.txt of a deployment: every crawler may read every page, and the sitemap of this origin is named
 * when the origin is known.
 */
export function robotsText(sitemapUrl: string | undefined): string {
  return ['User-agent: *', 'Disallow:', ...(sitemapUrl === undefined ? [] : [`Sitemap: ${sitemapUrl}`]), ''].join('\n')
}
```

`vitrantSitemapEntries(event)` returns `{ loc, locale, path, lastModified?, alternates }` for every published page of this deployment, and file routes with `sitemap: true`. It is empty while the origin is not known.

It lists pages that are hidden from search engines too, and an entry holds no robots value. Leave such pages out in your route. For pages that you know, filter by `path`:

```ts
const { search } = useRuntimeConfig(event).public['vitrant'] as VitrantPublicConfig
const pages = (await vitrantSitemapEntries(event)).filter((page) => page.path !== search.resultsPath)
```

`VitrantPublicConfig` is a type of `@vitrant/vue`.

To follow the **Robots** field that an editor sets, make a source with `createApiContentSource({ baseUrl, siteId })` of `@vitrant/vue`, and pass the entries through `indexableEntries()` of [core/delivery.md](core/delivery.md#the-sitemap). For a static generation, add both routes to the prerender routes:

```ts
hooks: {
  'nitro:init': (nitro) => {
    nitro.hooks.hook('prerender:routes', (routes) => {
      if (nitro.options.static) {
        routes.add('/sitemap.xml')
        routes.add('/robots.txt')
      }
    })
  },
},
```

Verify: `curl http://127.0.0.1:3000/sitemap.xml` lists every published page with absolute addresses.

### Routes of the module

| Route | Answers | Cache | Called by |
| --- | --- | --- | --- |
| `GET /_vitrant/resolve` | The content of an address | by delivery mode, `no-store` for drafts, `private` for visitor rules | The catch-all and preview pages |
| `GET /_vitrant/menus?locale=` | `{ menus }` | `no-store` | `useVitrantMenus()` |
| `GET /_vitrant/settings?locale=` | `{ settings }`, 404 for an unknown language, 503 when unreadable | `no-store` | `useVitrantSettings()` |
| `GET /_vitrant/files?locale=` | `{ files }`, the file routes | `no-store` | Your code, if you need it |
| `GET /_vitrant/search?q=&locale=&limit=` | `SiteSearchAnswer` | `no-store` | `useVitrantSearch()` |
| `POST /_vitrant/forms` | The answer of Vitrant, JSON up to 64 KB | `no-store` | `useVitrantFormSubmit()` |
| `POST /_vitrant/revalidate` | `{ ok, event, paths, locales, purged, purgedByLanguage }` | `no-store` | The publish webhook |
| `GET /_vitrant/extension`, `POST /_vitrant/extension/record-source/search`, `POST /_vitrant/extension/record-source/get`, `POST /_vitrant/extension/form-destination/submit` | The description of the record sources and form destinations, or their answers. 401 for every refused call | `no-store` | The Vitrant API |
| `GET /_vitrant/assets/<asset>/file` | The original file | from the API | File redirects |
| `GET /_vitrant/preview?token=&to=` | 303 with the preview cookie | `no-store` | Preview links |
| `GET /_vitrant/leave-preview?to=` | 303, cookie removed | `no-store` | Your notice |
| `GET /_vitrant/preview/<entry>` | The draft page | `no-store`, `noindex` | Shared links |
| `GET /_vitrant/site-preview/<address>` | The launch page, not frameable | `no-store`, `noindex` | The admin |
| `GET /_vitrant/edit` | The edit page, framed by admin origins only | `no-store` | The admin |
| `GET /_vitrant/board` | The style board | `no-store` | The admin |
| `GET /_vitrant/harness` | The block harness, when enabled | `no-store` | You |

See [core/integration.md](core/integration.md#the-routes-of-an-integration).

## Record sources

Read this when an editor must pick a record of your own system, for example a product, in a `record` field. The page shows the current values of the record on each request, and no publish is needed when they change. 

Do the steps in this order.

1. Write the sources file, `app/vitrant/sources.ts`. Each export is a source, and the export name is its id.

```ts
import { defineSource } from '@vitrant/vue/server'

export const products = defineSource<{ name: string; price: { amount: number; currency: string } }>({
  label: { one: 'product', other: 'products' },
  search: (text, context) => findProducts(text, context.limit),
  get: (ids) => ({ items: loadProducts(ids) }),
})
```

`search` returns `{ id, title, subtitle?, image? }` rows for the picker. `get` returns `{ items }`, an object that holds the values of each id it knows. An id it does not know is left out. Add `maxAge` (whole seconds) to the answer of `get` when a page may keep its values only for that time. Add `previews`, a map of id to `{ title, subtitle?, image? }`, so a picked record shows its picture and second line in the admin after a reload. The render of a page ignores `previews`. Import with the file extension (`./products-file.ts`), because Node loads this file in development without the Nuxt build.

2. In production, open Settings, under Extensions, and connect the address `<your site>/_vitrant/extension`. Vitrant makes the signing secret and shows it once.
3. Set that secret as `VITRANT_EXTENSION_SECRET` in the environment of the frontend server, and restart the server. Without the secret, every call to `/_vitrant/extension` answers 404, and the server log has one line that names `VITRANT_EXTENSION_SECRET`.
4. In development, start `nuxt dev` with `VITRANT_MANIFEST_TOKEN` set. The module connects the sources with no address and no secret. A save of the sources file shows in Settings, under Extensions, about one second later.
5. Add a `record` field to a block schema with `source: 'products'`. The value of the prop is `RecordValue<T> | null`. Show your own text for `null`: a record that is late (more than `recordDeadlineMs`, 2000 by default), fails, or is gone gives `null`.
6. Format money and dates with the language and the country of the site (`formatTagOf()`), not with a fixed language or currency. The test block reads the currency from the record.
7. In the editor, the prop holds the stored value `{ source, id, label }` until the values arrive, and keeps it when a source fails. Read `values` only when it is there, and show `label` until then.

The module reads the sources file through the alias `#vitrant/sources`. The dev connection runs in a child process of `nuxt dev`, because Node loads the sources file without the Nuxt build. The child restarts on each save below the folder of the sources file. The shared parts are in `@vitrant/core/server` and `@vitrant/devkit`. [core/delivery.md](core/delivery.md#record-sources) holds the model.

A page with a record field must render on request or follow a cache window. A prerendered page keeps the values of the build time. A route cache (`swr`) keeps the render for its window, even when a source has a shorter `maxAge`.

## Form destinations

Read this when a form must send its submissions to code of your own frontend, for example to save a reservation in your own system. Your frontend is an extension already when it serves record sources, and it serves form destinations from the same sources file, at the same endpoint, with the same secret. [core/delivery.md](core/delivery.md#a-form-destination-of-the-frontend) holds the model.

Do the steps in this order.

1. Export a form destination from the sources file, `app/vitrant/sources.ts`, beside the sources. The export name is its id. The id uses lowercase letters, digits, `-`, and `.`.

```ts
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

2. Connect the frontend as for record sources, steps 2 to 4 of [Record sources](#record-sources). The module reads the exports of the sources file through `#vitrant/sources`, so the endpoint, the description, and the development connection list the form destination with no new wiring. A save of the sources file shows it in Settings, under Extensions, about one second later.
3. In the admin, open **Settings**, **Forms**, add a destination of the kind **Extension**, and pick the frontend and the form destination. The label of the destination shows in the list. **Send test** calls `submit` with `context.test` set to `true`.

What `submit` does:

- `values` holds what the visitor typed, by field name: a text, or `true` or `false` for a checkbox. `context` is `{ siteId, locale, country?, destination, form: { id, name }, entry, path?, submittedAt, test, fields }`.
- It returns `{ message }` to show a sentence to the visitor, or nothing. Both count as sent. `message` is plain text of at most 300 characters, in the language of the page. A longer one is cut.
- It returns `{ refusal }` to refuse, with a sentence that a visitor can act on. The visitor sees it in place of the failure sentence of the form block.
- Vitrant waits 10 seconds for the answer. After that the visitor sees the failure sentence, and nothing is sent again.
- A call with `context.test` set to `true` comes from **Send test** or from `vitrant-extension check`. Store nothing, send nothing, and act on nothing for it.
- Write no value of the visitor in a log, and none in the text of an error.
- A `submit` that throws gives the visitor the failure sentence, and the text of the error never leaves the process.

A static site from `nuxt generate` has no server, so it has no endpoint and no form destination. A site manager then uses a webhook destination or a standalone extension.

## Delivery modes and caching

Read this when you choose how pages render, or when published changes do not show.

### Modes

| Mode | Nuxt route rule | Behaviour on a Node server | Behaviour on a static host |
| --- | --- | --- | --- |
| `server-rendered` | `swr: <seconds>` | Renders and caches for `revalidateSeconds`. The webhook removes pages at once | Written once at generation |
| `on-demand` | `isr: <seconds>` | Nitro ignores `isr` on Node: every request renders and nothing is cached. It caches on hosts with an `isr` preset, such as Vercel or Netlify | Written once at generation |
| `prerendered` | `prerender: true` | A server build writes no page. It renders per request without a cache, unless you list the page in `nitro.prerender.routes` | Written once at generation |

Choose:

| Situation | Use |
| --- | --- |
| A Node server, normal site | `defaultMode: 'server-rendered'` and the publish webhook |
| A static host | `nuxt generate` and `defaultMode: 'prerendered'` |
| A host with an `isr` preset | `on-demand` |
| A route that a Node server must render on every request | `on-demand` |

```ts
delivery: {
  defaultMode: 'server-rendered',
  revalidateSeconds: 60,
  routes: [{ pattern: '/articles/**', mode: 'on-demand' }],
},
```

A `pattern` is an absolute path whose last segment can be `*` (one segment) or `**` (any depth). The most exact pattern wins. The module repeats each pattern for each language prefix. A page with a rule that needs the request, and a proxy file route, always renders on request.

Never add your own `routeRules` for content addresses. The module owns them. It keeps `/_vitrant/**` out of every cache, and renders a page with a preview cookie past the cache.

### The publish webhook

For `server-rendered` and `on-demand`, connect the webhook so a publish shows at once.

1. In the admin, open **Sites**, the site, then **Webhooks**.
2. Add a webhook with the address `https://<your-site>/_vitrant/revalidate`. For a site below a path, the address holds the path, such as `https://<your-site>/shop/_vitrant/revalidate`.
3. Subscribe to `entry.published`, `entry.unpublished`, `site.languages-changed`, and `site.redirects-changed`. Add `site.records-changed` when the frontend serves record sources.
4. Copy the secret that the admin shows. The admin makes it and shows it once.
5. Set it as `VITRANT_WEBHOOK_SECRET` in the environment of the frontend server, and restart the server. The build does not keep it, and a build with the variable set warns.

Without the secret the route refuses every call with 503. A secret of fewer than 16 characters works, and the server warns at start. Use 16 or more random characters. The route purges the addresses below the base path by itself. A wrong signature answers 401. The API sends webhooks only to public addresses, unless it runs with `VITRANT_WEBHOOK_ALLOW_PRIVATE=allow`.

The render cache lives in the memory of one server process. With more than one process, set a shared cache storage, or only the process that gets the webhook renews its pages at once:

```ts
nitro: {
  storage: {
    cache: { driver: 'redis', url: process.env['REDIS_URL'] },
  },
},
```

### Cache headers

The resolve answer carries `public, max-age=0, must-revalidate` with `s-maxage` and `stale-while-revalidate` by mode, and `surrogate-key` and `cache-tag` headers for a CDN. See [core/delivery.md](core/delivery.md#cache-headers-and-revalidation). A CDN in front of the site must pass these headers and must not keep redirects longer than they say.

### Static generation

```bash
VITRANT_API_URL=https://vitrant.example.com VITRANT_ASSET_BASE_URL=https://vitrant.example.com/assets pnpm exec nuxt generate
```

The site is `.output/public`. The API must run, or use `source: 'snapshot'` with `VITRANT_SNAPSHOT_DIR`. The generation writes every published page, `404.html` per language, and `200.html`. Generate again after each publish, for example with a webhook to the build hook of your host.

A static site has no server. So there are no redirects of Vitrant, no file routes, no search, no forms, no previews, no visitor rules, and no revalidation. The editor canvas still works, without menus. A language parameter is refused.

Verify caching: publish a change, then load the page. With the webhook the change shows at the next request.

## Rules about the visitor

Read this when editors show blocks to some visitors only, or run experiments.

The module decides the rules on the server for each visitor. Blocks that a visitor does not see are not in the HTML or the data. You write no code in blocks.

Set at server start:

1. `VITRANT_ASSIGNMENT_SECRET`: a random text of at least 16 characters, not the webhook secret. Without it every visitor sees the first part of each experiment.
2. For the country and segments of a visitor, name the headers that your proxy sets with `VITRANT_COUNTRY_HEADER` and `VITRANT_SEGMENTS_HEADER`. Set `VITRANT_TRUST_SIGNAL_HEADERS=true` only when the proxy removes these headers from the visitor request. `VITRANT_TRUST_PROXY=true` trusts the two headers too.

The module reads the language, the device, the referrer, and `utm_source`, `utm_medium`, and `utm_campaign` from the request. A visitor in an experiment gets the signed cookie `vitrant_assignment` for 90 days.

### Consent for experiments

A visitor goes into a part of an experiment only with consent, and the default is no. Without it the visitor sees the first part and gets no `vitrant_assignment` cookie. Build all four steps. Ask the user for the look and the words of the banner, or for the consent tool that the site has. The cookie `site_consent` with the value `yes` is an example.

1. The store. Save the module of [core/delivery.md](core/delivery.md#consent) as `app/vitrant/consent.ts`, and import `createSessionConsent` and `VitrantConsentHook` from `@vitrant/vue` in it.
2. The banner. It has no look of its own. Show it once in `app.vue`, and give it words in the language of the page.

File `app/components/CookieBanner.vue`:

```vue
<script setup lang="ts">
import { onMounted, ref } from 'vue'
import { asksForConsent, storeConsent } from '../vitrant/consent.ts'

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

3. The server. The hook `vitrant:visitor-consent` starts with `allowed: false`. File `server/plugins/visitor-consent.ts`:

```ts
/**
 * Says yes only for a visitor whose consent cookie holds yes. A hook that throws counts as no.
 */
export default defineNitroPlugin((nitroApp) => {
  nitroApp.hooks.hook('vitrant:visitor-consent', (consent) => {
    consent.allowed = getCookie(consent.event, 'site_consent') === 'yes'
  })
})
```

Register the hook before any `await` in the plugin. The server looks for it at start, so it does not see a hook that an `await` delays, and it warns although the hook works.

4. The embeds. In the setup of `app/app.vue`, call `provideVitrantConsent(createLinkedConsent())`. Import `provideVitrantConsent` from `@vitrant/vue` and `createLinkedConsent` from `./vitrant/consent.ts`, because Nuxt imports neither on its own. Without this call each embed still asks on its own.

A server that has `VITRANT_ASSIGNMENT_SECRET` and no such hook warns once at start: `[vitrant] VITRANT_ASSIGNMENT_SECRET is set and no hook "vitrant:visitor-consent" is registered, so no visitor is put into a group of an experiment. ...`

`context.experiments` maps each experiment id to the part this visitor sees. Use it for your analytics. Vitrant measures nothing.

A page with rules is never cached: it costs one render per request. A menu with a rule makes every page of its language render per request. A static generation shows every visitor the view with no audience and the first part.

Verify: open the page in a private window. The first part shows and no `vitrant_assignment` cookie is set. Choose yes in the banner and load the page again: the cookie is set. Check that the HTML holds only one part.

## Several sites

Read this when one deployment must serve more than one site.

The simple choice is one deployment per site. It needs no option. Use the mode for several sites only when the sites share blocks, build, and server.

```ts
vitrant: { sites: 'by-address' }
```

Or build with `VITRANT_SITES=by-address`. Then:

- Each site record holds **Address** and **Path after the domain** under **Site address**. The frontend reads them at request time.
- The build reads no site and needs no API.
- A host that no site has answers 404 `No site answers at this address.`. With no site at all it answers 404 `No site exists yet.`, which the module exports as `VITRANT_NO_SITE_YET_MESSAGE`.
- Each site sets its **Frontend URL** to its address with its path, such as `https://www.example.com/b2b`.
- Keep `app.baseURL` at `/`. The base of each request is the path of its site, and the build compares no site.
- Read the site per request with `useRuntimeConfig().public['vitrant'] as VitrantPublicConfig`, never from a constant.
- Use `useVitrantAddress()` for every address you build.
- Behind a proxy that sets `X-Forwarded-Host`, set `VITRANT_TRUST_PROXY=true`.
- Map a test host with `VITRANT_SITE_OVERRIDES='{"staging.example.com":"shop"}'`.
- `prerendered` routes render on request. Static generation takes one site.
- All sites share the blocks and the manifest. The webhook names its site in the signed body.
- The server reads one `VITRANT_WEBHOOK_SECRET`, and the admin makes a different secret for each webhook. So today only the calls of one webhook pass, and the calls of the others answer 401. This is a limit of the product. See [core/delivery.md](core/delivery.md#one-webhook-secret-for-several-sites).
- A site at an IP address or `localhost` gets `noindex`.
- `/_vitrant/extension` and the paths below it belong to no site. They answer at any host, before the step that finds the site. See [Record sources](#record-sources).
- In a server route read the site from `useRuntimeConfig(event).vitrant.siteId`, never from the host.

Verify: open each site address and check its content, menus, and canonical links.


## Build, manifest, and CI checks

Read this when you build for production or set up your CI.

### What a build does

1. Reads the languages of the site from the API, unless your options name them or the build is for several sites.
2. Finds every block and template schema and checks that each block has its component.
3. Builds the manifest and lints it. An error stops the build. A warning prints.
4. Writes `.nuxt/vitrant-manifest.json` and the JSON Schemas.
5. Builds the app. A server build renders no content page. It needs the API for step 1, and for step 6 when you push.
6. With `pushManifest`, sends the manifest to the API and activates it. A refusal stops the build.

`nuxt prepare` reads no site, so `pnpm install` needs no API.

```bash
VITRANT_PUSH_MANIFEST=true VITRANT_MANIFEST_TOKEN=<token> VITRANT_API_URL=https://vitrant.example.com VITRANT_ADMIN_ORIGINS=https://vitrant.example.com VITRANT_DEPLOYMENT_ID=<commit-id> pnpm build
```

To build without the API, set `locales`, `defaultLocale`, and `localePrefix` in the options.

### The promotion gate

The API refuses a manifest that makes stored content invalid, and names each entry and field. See [core/content-model.md](core/content-model.md#the-promotion-gate). Changes such as a new optional field, a new label, a larger limit, a removed field, or a new block type pass. A new type for a field, a tighter limit, a new required field, or a removed block type that entries use is refused when a stored value fails. A higher `schemaVersion` needs a migration, and a migration runs in the API image. A frontend project cannot add one, so keep `schemaVersion: 1`. See [core/content-model.md](core/content-model.md#schema-changes).

Changed menus, settings, and templates follow the same rules as blocks.

### The command line

Install `@vitrant/devkit` as a development dependency. It adds the command `vitrant-schema`.

```bash
pnpm add -D @vitrant/devkit
pnpm exec vitrant-schema lint .nuxt/vitrant-manifest.json --strict
pnpm exec vitrant-schema push .nuxt/vitrant-manifest.json --api https://vitrant.example.com --frontend-id my-site-web --activate
pnpm exec vitrant-schema release-check previous-manifest.json .nuxt/vitrant-manifest.json
```

To write TypeScript types of your blocks, call `generateManifestTypes(manifest, { contentModelImport: '@vitrant/vue' })` of `@vitrant/devkit`. Without this option the written file imports `@vitrant/core`, which your project does not install by itself.

| Command | Does | Exit code is not 0 when |
| --- | --- | --- |
| `lint <manifest or schema folder> [--strict]` | Checks the manifest | There is an error, or with `--strict` a warning |
| `push <manifest> --api <url> --frontend-id <id> [--environment <name>] [--activate]` | Sends it with `VITRANT_MANIFEST_TOKEN` | The API did not store it, or did not activate it with `--activate` |
| `release-check <previous> <next>` | Fails when a stored value is gone | A block, field, option, or theme value was removed |
| `json-schema <folder> [--manifest <file>]` | Writes JSON Schemas | The manifest is not valid |

Use `push` when the build must not reach the API. Build with `pushManifest` off, then push the file in the deploy step.

### Checks for your CI

1. `pnpm install --frozen-lockfile`
2. `pnpm typecheck`
3. `pnpm build`
4. `pnpm exec vitrant-schema lint .nuxt/vitrant-manifest.json --strict`
5. Start the built server against a test content source, then check served pages.

`@vitrant/devkit/conformance` has the checks of served pages. The package `@vitrant/devkit` holds it.

| Function | Checks |
| --- | --- |
| `adapterMarkupProblems(html, { styleAllowedOn? })` | A production page has no `vitrant-` class, no `data-vitrant-` attribute, and no inline style except custom properties |
| `pageLanguageProblems(html, { locale, canonical, hreflang?, alternates? })` | `<html lang>`, the canonical link, and the language links |
| `previewNoticeProblems(html, pageUrl)` | A preview page links to the leave route |
| `sitePreviewProblems(html, pageUrl)` | A site preview page keeps its links inside the preview |

Each returns a list of problem sentences. An empty list is a pass.

File `scripts/check-pages.mjs`. Change `pages` to addresses of your site, with one entry for each language of the site. English (`en`) as the default and German (`de`) are examples:

```ts
import { adapterMarkupProblems, pageLanguageProblems } from '@vitrant/devkit/conformance'

const base = process.env.FRONTEND_URL ?? 'http://127.0.0.1:3000'
const pages = [
  { path: '/', locale: 'en' },
  { path: '/de', locale: 'de' },
]
const problems = []

for (const { path, locale } of pages) {
  const response = await fetch(`${base}${path}`)
  if (response.status !== 200) {
    problems.push(`${path} answered ${response.status}.`)
    continue
  }
  const html = await response.text()
  const canonical = `${process.env.VITRANT_SITE_URL ?? ''}${path}`
  problems.push(...[...adapterMarkupProblems(html), ...pageLanguageProblems(html, { locale, canonical })].map((text) => `${path}: ${text}`))
}

for (const problem of problems) {
  console.error(problem)
}
process.exitCode = problems.length > 0 ? 1 : 0
```

### Budgets

Keep blocks small. A good limit per block is 12000 bytes of script and 4000 bytes of style after gzip, and a server render under 4 ms. Keep a page under 500 KB transferred, and turn on compression. A block can declare a higher `budget` with a `justification` in its schema. Check the sizes in the output of `nuxt build`.

### Block images

The palette shows an image per block. Give each block that an editor can add an image:

- Put a file named by the block type into `public/_vitrant/examples/`, as `.webp` or `.png`. A `/` in the type becomes `__`.
- Or set `example` in the schema to a path or an `https` address.

The build adds the path to the manifest. This script takes a screenshot of every block from the harness. Install Playwright (`pnpm add -D playwright` and `pnpm exec playwright install chromium`), start `nuxt dev`, and run it.

File `scripts/block-images.mjs`:

```ts
import { mkdir, readFile } from 'node:fs/promises'
import { chromium } from 'playwright'

const base = process.env.FRONTEND_URL ?? 'http://127.0.0.1:3000'
const manifest = JSON.parse(await readFile('.nuxt/vitrant-manifest.json', 'utf8'))
const browser = await chromium.launch()
const page = await browser.newPage({ viewport: { width: 1280, height: 800 }, reducedMotion: 'reduce' })
await mkdir('public/_vitrant/examples', { recursive: true })

for (const block of manifest.blocks.filter((candidate) => candidate.internal !== true)) {
  await page.goto(`${base}/_vitrant/harness?block=${encodeURIComponent(block.type)}&capture=1`, { waitUntil: 'networkidle' })
  const file = `public/_vitrant/examples/${block.type.replaceAll('/', '__')}.png`
  await page.locator('.vitrant-harness-capture-frame').screenshot({ path: file })
  console.log(file)
}

await browser.close()
```

Look at each image. A block with no example content needs an `example` value on its fields. Commit the images, and make them again after a style change.

### Sample pages

Sample pages are optional. They let an empty site start with pages. Declare each set in the `samples` option with `id`, `kind`, `title` (a text per language), `pages` (each with `id` and a `title` per language), `languages`, and `hash` (SHA-256 of the file in hex). Serve the file at `public/_vitrant/samples/<id>.json` with its images in `public/_vitrant/samples/<id>/`. `kind` is one of `community-and-public`, `creators`, `events-and-culture`, `health-beauty-and-fitness`, `hospitality-and-food`, `product-and-campaign`, `professional-services`, `publishing-and-knowledge`, `stay-and-visit`, `studios-and-agencies`, `trades-makers-and-property`. `parseSampleSetFile()` of `@vitrant/vue` checks a file.

Verify: run the CI steps once on a clean checkout. The build prints the count of blocks and templates, and the lint prints `Manifest lint: no findings.`

## Deploy

Read this when you ship the frontend.

### Order of a release

1. Upgrade the Vitrant API, if the new adapter needs a newer one.
2. Build the frontend, and push the manifest. The gate protects the stored content.
3. Start the new frontend.
4. Then editors use new blocks and publish.

### Run a server

```bash
NUXT_VITRANT_API_URL=https://vitrant.example.com PORT=3000 node .output/server/index.mjs
```

The build output is self-contained: copy `.output` to the server. Never build into `.output` while a server serves from it. Build in another folder, then swap and restart.

With `NUXT_VITRANT_SOURCE=snapshot` and `NUXT_VITRANT_SNAPSHOT_DIRECTORY`, the server reads the published files of a standalone install from the same disk. The site then serves while the API is down. Images still come from `assetBaseUrl`.

### A container image

File `Dockerfile`. The build reads the languages from the API, so the build machine must reach it. Set `packageManager` in `package.json`, such as `"pnpm@11.24.0"`, so the image uses your version of pnpm.

```text
FROM node:24.24.0-bookworm-slim AS build
WORKDIR /app
RUN corepack enable
ARG VITRANT_API_URL
ARG VITRANT_DEPLOYMENT_ID
ENV VITRANT_API_URL=$VITRANT_API_URL VITRANT_DEPLOYMENT_ID=$VITRANT_DEPLOYMENT_ID
COPY . .
RUN pnpm install --frozen-lockfile
RUN pnpm build

FROM node:24.24.0-bookworm-slim
WORKDIR /app
COPY --from=build /app/.output ./.output
ENV HOST=0.0.0.0 PORT=3000
USER node
CMD ["node", ".output/server/index.mjs"]
```

Add a `.dockerignore` with `node_modules`, `.nuxt`, `.output`, and `.env`. Give `VITRANT_MANIFEST_TOKEN`, `VITRANT_WEBHOOK_SECRET`, and `VITRANT_ASSIGNMENT_SECRET` at start, never at build. With `VITRANT_PUSH_MANIFEST_AT_START=true` and `VITRANT_MANIFEST_TOKEN`, the server pushes and activates the manifest of its build in the background.

### A site below a path

The Vitrant field **Path after the domain** (card **Site address** in **Settings**, **Sites**) is the source of truth. Set `app.baseURL` to the same value with a slash at the end, such as `/shop/` for the field `/shop`. For an empty field, keep `/`.

The build needs the value: set `app.baseURL` in `nuxt.config.ts`, or set `NUXT_APP_BASE_URL` for the build and not only for the start of the server. In the container image above, add `ARG NUXT_APP_BASE_URL` and `ENV NUXT_APP_BASE_URL=$NUXT_APP_BASE_URL` to the build stage, and pass the value as a build argument. A build stops on a difference, `nuxt dev` warns, and a site that cannot be read gives a warning that the base path was not checked. See [core/delivery.md](core/delivery.md#the-base-path).

Forms and the revalidation purge use the base path by themselves.

### Production values

| Value | Set |
| --- | --- |
| `VITRANT_API_URL` | The API as the frontend server reaches it |
| `VITRANT_ASSET_BASE_URL` | A public address of the files, when `VITRANT_API_URL` is internal. Set it at build, or `NUXT_PUBLIC_VITRANT_ASSET_BASE_URL` at start |
| `VITRANT_ADMIN_ORIGINS` | The public address of the admin. Else the editor canvas stays empty |
| `VITRANT_WEBHOOK_SECRET` | The secret of the publish webhook |
| `VITRANT_TRUST_PROXY` | `true` behind your reverse proxy |

Then set **Frontend URL** and **Site address** in the admin to the public address, over HTTPS. The preview cookie crosses sites only over HTTPS. Safari and Firefox block it when the admin and the frontend are two different sites. Put both below one domain, such as `vitrant.example.com` and `www.example.com`.

Verify: the health check of your platform loads `/` and gets 200. Open the admin and edit a page of production.

## Verify your frontend

Read this when you think the frontend is done.

Run the commands, then do the admin steps. See also [core/editing.md](core/editing.md#verify-your-frontend).

### Commands

| Command | Expect |
| --- | --- |
| `pnpm typecheck` | No error |
| `pnpm build` | No lint error. Read each warning |
| `curl -s http://127.0.0.1:3000/ \| grep -c "data-vitrant-"` | `0` |
| `curl -sI http://127.0.0.1:3000/_vitrant/edit` | A `content-security-policy` with `frame-ancestors` and your admin origin |
| `curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:3000/no-such-page` | `404`, with your 404 entry |
| `curl -s http://127.0.0.1:3000/sitemap.xml` | Every published page |
| `VITRANT_SITE_URL=<Site address> node scripts/check-pages.mjs` | No output. Leave `VITRANT_SITE_URL` out when the site has no **Site address** |

### Admin steps

For every block, on a test page:

- [ ] The palette shows label, description, image, and category.
- [ ] A new block shows something to click, also with all fields empty.
- [ ] Every visible text can be clicked and typed on the canvas, or is clearly a field in the panel.
- [ ] Every image and link can be changed.
- [ ] Every slot shows **Add** when empty, and works with one item and with the maximum.
- [ ] Drag a block and a slot item to a new place. The layout stays correct.
- [ ] A very long word and a very long text do not break the layout.
- [ ] No word breaks inside a heading, button, label, or menu link at any width from 360 px to 1920 px. Use no `word-break: break-all` and no `overflow-wrap: anywhere` on them. Set `hyphens: auto` only on body text in a language that needs it, with a `:lang()` selector such as `:lang(de)`. Never set it on a heading, button, label, or link. To check, read these texts at the test widths, and search your CSS for `break-all` and `anywhere`.
- [ ] The canvas widths **Desktop**, **Tablet**, and **Mobile** show the right layout.

For the site:

- [ ] The header and footer menus can be edited on the canvas, and show after publish.
- [ ] Settings change the header after publish.
- [ ] The preview of a draft shows your notice, and **Leave preview** works.
- [ ] A rename of a page updates links after publish, and the old address redirects.
- [ ] Each language of the site has menus, a 404 entry, and a working language switch. The built site serves every one of them.
- [ ] A language without words of your own shows the words of the default language. Dates, numbers, and currencies follow the language and the country of the page.
- [ ] Search finds a published page.
- [ ] A form sends, and shows errors next to fields.
- [ ] An embed asks for consent first.
- [ ] A publish shows on the site without a restart.
- [ ] An unknown address shows your 404 page.

Test at the widths 360, 390, 768, 1024, 1280, 1440, and 1920. Then check the layout as [Look and layout](core/editing.md#look-and-layout) says: each slot with each count up to its maximum, each table at 390 px, and the 404 page.

## Troubleshooting

Read this when a build, the server, the canvas, or a page fails.

### Build and development

| Message | Cause | Fix |
| --- | --- | --- |
| `ERR_PNPM_IGNORED_BUILDS` | pnpm 11 found a dependency with a build script that you did not allow or refuse | Add it below `allowBuilds` in `pnpm-workspace.yaml` |
| `nuxt typecheck` prints the help text of TypeScript and exits with 1 | The project has no `tsconfig.json` | Write the file of [Set up the project](#create-the-project-and-install-the-packages) |
| `Block "x" has the schema <file> but no component <file>.` | The component name differs from the schema name | Rename one |
| `Block "x" has the schema <file> and more than one component: ...` | Two components with the same base name | Keep one |
| `Schema files could not be loaded:` | A schema module imports an alias, Vue, or a file without extension | Use relative imports with extensions |
| `Schema files are not valid:` | A schema breaks the format | Fix the named key |
| `A schema module must export the schema as its default export or as a named export called "schema".` | No export | Export the schema |
| `The value is neither a block schema (has "type") nor a template schema (has "name" and "root").` | A schema file holds another object | Move the file or fix it |
| `Block type "x" is also declared in <file>.`, `Template "x" is also declared in <file>.` | A duplicate | Use one name per schema |
| `The schema loader did not finish within <n> ms ...` | A slow machine | Raise `VITRANT_SCHEMA_LOAD_TIMEOUT_MS` |
| `The schema loader stopped with ...`, `The schema loader answered without its result marker. A schema module may have exited the process.` | A schema module crashed | Keep schema modules plain data |
| `The manifest has lint errors. Fix the schemas named above.` | Lint errors | Read the report above the line |
| `The Vitrant manifest is not synced with the API. Set VITRANT_MANIFEST_TOKEN ...` | No token | Set the token and restart |
| `The Vitrant manifest is not synced with <url>, which is not this machine. Set "syncManifest: true" to sync anyway.` | A remote API | Set `syncManifest: true` only for a test API |
| `The Vitrant API at <url> did not answer, so the manifest was not synced: ...` | The API is down | Start it and save a schema |
| `The Vitrant API at <url> does not accept the manifest token, so the manifest was not synced. ...` | Wrong token, often after a new data directory | Use the token of that API |
| `The Vitrant API refused manifest <id>. The previous manifest stays active ...` | The gate found content that breaks, or a missing requirement | Read the list under the line |
| `Vitrant manifest unchanged: the API already runs content <hash> ...` | Nothing changed | No action |
| `The manifest has lint errors, so it was not synced. Fix the schemas named above and save again.` | Lint errors in development | Fix them |
| `The Vitrant manifest could not be rebuilt: ...` | A schema failed to load after a change | Read the reason |
| `<path> was added. Restarting, so Vitrant renders the right page component.` (also `removed`) | A file in `vitrant` appeared or left | No action |
| `Pushing the manifest needs the manifest token (VITRANT_MANIFEST_TOKEN).` | `pushManifest` without token | Set it |
| `The API refused the manifest with status <n>. ...` | The push at build failed | Fix the reason in the message |
| `The languages of site "x" could not be read from the content API at <url>: ...` | The API is down or the site is missing | Start the API, create the site, or name `locales`, `defaultLocale`, and `localePrefix` with the values of the site |
| `... Until then this run serves English alone.` | Same, in `nuxt dev`. English is the last resort of the package, not a default | Fix and restart |
| `The option "countries" is not valid: ...` | A wrong country entry | Fix the option |
| `The option "country" names a country the site does not list. ...` or `... a country without a domain. ...` | `country` or `VITRANT_COUNTRY` is wrong | Add the domain under **Countries**, or remove the option |
| `The site URL of this build is <url>, and the address of site "x" is <url>. ...` | A warning: `siteUrl` differs from the record | Remove `siteUrl` unless you want that |
| `The site URL must be an absolute http or https URL, such as https://www.example.com.` | A wrong `siteUrl` | Fix it |
| `The site URL is the origin of the site alone, such as https://www.example.com. It takes no path, no query, and no fragment. Put a path in the Vitrant field "Path after the domain", and set the base path of your framework to the same value.` | A path in `siteUrl` | Remove the path |
| `A prerendered page is one file per path, so a parameter cannot choose its language. ...` | `localeParameter` with a prerendered mode | Use `server-rendered` |
| `A site with no language in its addresses takes no language parameter.` | `localePrefix: 'never'` with `localeParameter` | Change one |
| `The former language parameter is the name the addresses carried before. It cannot be the name of the language parameter in use.` | Same name twice | Remove `formerLocaleParameter` |
| `The delivery configuration is not valid: ...` | A wrong `delivery` object or pattern | Fix it |
| `The delivery support of this frontend is not valid. ...` and the same for sample sets, section styles, request rules | A wrong declaration | Fix the named option |
| `The Vitrant field "Path after the domain" of site "x" is "/shop", and app.baseURL is "/". The two values must be equal. ...` | The base path differs. A build stops, `nuxt dev` warns | Set `app.baseURL` or `NUXT_APP_BASE_URL`, or the field, see [A site below a path](#a-site-below-a-path) |
| `The base path was not checked, because site "x" could not be read from the content API at <url>: ...` | The API is down or the site is missing | Compare the two values by hand |
| `The option "webhookSecret" of the Vitrant module is not supported, ...` | The option is set | Remove it, and set `VITRANT_WEBHOOK_SECRET` at server start |
| `VITRANT_WEBHOOK_SECRET is set for the build. The build does not keep the secret. ...` | A warning | Also set the variable where the server starts |
| 422 `Site Design is for the theme library only. ...` on a push | A `design` option or a `site-design` field | Remove it |
| `The package "x" has no package.json above <dir>.` | A broken install | Install again |
| `Static generation: <n> published pages and <m> not-found pages from <source>.` | Information | No action |
| `<n> of these pages have a delivery mode that renders on request. ...` | A static build with server modes | Use `prerendered` |
| `The generation stopped, because <source> did not list the published pages of site ...` | The source is down | Start the API, or set `VITRANT_API_URL` or `VITRANT_SNAPSHOT_DIR` |
| `The generation stopped, because <source> lists no published page of site ...` | Nothing published | Publish, or point at the right source |
| `A generated site is one file per path, so a parameter cannot choose its language. ...` | Language parameter in a static build | Use paths, or a server |

Messages of the mode for several sites: `The option "sites" is "v". The one mode is "by-address". ...`, a base URL other than `/`, a server preset that is not Node, Bun, or Deno, `VITRANT_SITE_OVERRIDES is not a JSON object. Write it as {"staging.example.com": "my-site"}.`, and `The deployment was built without the mode "by-address", ...`. Each names the fix.

### Server start and server log

| Message | Cause | Fix |
| --- | --- | --- |
| `Site "x" does not exist in Vitrant at <url>. Create the site in the admin, or check "siteId" and VITRANT_API_URL.` | The site is missing. Pages answer 503 | Fix it and reload |
| `The start file <path> has a line that is not KEY=value (line <n>). Fix the line and start again.` | A bad start file | Fix the line |
| `The start file <path> did not appear within 120 seconds. Create it and start again.` | No file | Create it |
| `The manifest is not pushed. Set VITRANT_MANIFEST_TOKEN to push it at start.` | Push at start without token | Set the token |
| `The API refused the manifest <id> (status <n>): <reason> The site keeps serving.` | The gate refused | Fix the schemas and build again |
| `The manifest <id> is pushed and active.` | Information | No action |
| `[vitrant] The manifest was not pushed: ...` | The push at start failed with an error | Read the reason and restart. While the API does not answer, the server tries again without a message |
| `NUXT_PUBLIC_VITRANT_ADMIN_ORIGINS names no admin origin. Name at least one, or leave it unset.` | An empty list | Fix the variable |
| `NUXT_PUBLIC_VITRANT_SITE_URL: ...` and the same for `URL`, `COUNTRY`, `FORMER_LOCALE_PARAMETER` | A wrong start value | Fix the variable |
| `[vitrant] The file routes of locale "x" were not read: ...` | The source was down | Check the API |
| `[vitrant] The addresses of the sites could not be read: ...`, `[vitrant] The site "x" could not be read: ...` | Mode for several sites, API down | Check the API |
| `No assignment secret is set, so every visitor sees the first part of each experiment. ...` | No `VITRANT_ASSIGNMENT_SECRET` | Set it |
| `[vitrant] VITRANT_ASSIGNMENT_SECRET is set and no hook "vitrant:visitor-consent" is registered, ...` | Nothing gives consent | Add the plugin of [Rules about the visitor](#rules-about-the-visitor) |
| `[vitrant] The webhook secret (VITRANT_WEBHOOK_SECRET) is shorter than 16 characters. It works, ...` | A short secret | Use a longer one |
| Other warnings about the assignment secret or a signal header | A short secret, the webhook secret reused, or a header without trust | Follow the sentence |

### Answers a visitor or a developer sees

| Message | Cause | Fix |
| --- | --- | --- |
| `This site is not available.` (503) | The site is unknown to the API | Check `siteId` |
| `The content source could not be reached.` | The API is down or `VITRANT_API_URL` is wrong | Check both |
| `The content source returned nothing.` (500) | A broken answer | Check the API log |
| `Page not found` (404) | No page and no 404 entry | Publish the 404 entry |
| `The locale "x" is not served.` (404) | A request for a language the site does not have | Add the language, then build again |
| `The preview link expired. Open the preview again from the admin.` | No valid preview cookie | Open the link again |
| `The preview link carries no token.` (400) | A wrong preview address | Use the link from the admin |
| `The draft cannot render, so the published page is shown. ...` | The draft is not valid | Fix the entry |
| `... No published page exists at this path yet.`, `... No page exists at this path yet.` | A draft that cannot render and has no published page | Fix the entry |
| `The content API could not be reached.` (502) | The preview needs the API | Check it |
| `The message could not be sent. Check the connection and try again.`, `The message could not be sent.` | A form could not post | Check `/_vitrant/forms` |
| `Send a POST.` (405), `The submission is too large.` (413), `Send the submission as JSON.` (400), `The API gave no readable answer.` | A wrong form request, or the API failed | Send what the composable sends |
| `This page shows different content to different visitors, and the page cache of the server cannot decide it. Load the page again.` (503) | A page gained a rule inside the cache | Load again |
| `The call is too large.` (413), `The site of the call could not be read.` | A wrong revalidation call | Use the webhook of Vitrant |
| `This address serves original files only.` (404), `The file of this address could not be fetched.` (502) | A file route failed | Check `VITRANT_ASSET_BASE_URL` and the API |
| `No site answers at this address.`, `No site exists yet.` (404), `The addresses of the sites could not be read.` (503) | Mode for several sites | Set the **Site address** of the site |

### Errors in code and the console

| Message | Cause | Fix |
| --- | --- | --- |
| `No Vitrant page is provided. Call useVitrantPage in the page component the module renders, or in a child of it.` | `useVitrantPage()` outside `EntryPage.vue` | Move the call, or use `inject(VITRANT_PAGE_KEY, undefined)` |
| `No Vitrant render environment is provided. Render blocks through VitrantNodeList.` | A block component used by hand | Render through `VitrantSnapshotView` or `VitrantNodeList` |
| `No block context is provided. Call useBlockContext inside a block component.` | Called outside a block | Move the call |
| `No Vitrant block registry is provided. Install the adapter plugin or provide one.` | A render without the module | Provide a registry |
| `injection "Symbol(vitrant-block-registry)" not found` | `nuxt dev` after a new server file | Restart `nuxt dev` |
| `VitrantSlot must be rendered inside a block component.` | `VitrantSlot` in a layout | Use it only in blocks |
| `useAnnotate must be called inside a block component.`, `useAnnotateSlot must be called inside a block component.` | Called outside a block | Call it in the block `setup` |
| `The Vue adapter needs a document to mount into. Pass one or run in a browser-like environment.`, `The Vue adapter was unmounted.` | `createVueAdapter()` in a test | Give a `document`, and do not use it after unmount |
| `[vitrant] An image of the block "x" asks for the widths W, which the API refuses with 400. ...` | A width outside `breakpoints` | Add it to `breakpoints` |
| `Unknown block type "x"` in the editor | No component for a stored type | Add the block, or push the right manifest |
| `Block "x" failed to render.` in the editor | A throw in the component | Check the browser console |
| `This frontend has no board component.` | A request for the style board, which belongs to the theme library | Ignore it |

### Symptoms

| Symptom | Cause | Fix |
| --- | --- | --- |
| The canvas says **The page preview did not load** | The frontend is down, or the admin origin is not allowed | Check **Frontend URL** and set `VITRANT_ADMIN_ORIGINS`. Restart a server. Build a static site again |
| `EntryPage.vue` has no effect | Wrong folder | Put it in `app/vitrant` |
| The **Edit photo** dialog says `The page does not mark this picture. This view cannot show where the picture sits on the page. Ask your developer to mark it.` | The element that shows the image field has no field annotation, so the page reports no frame for it | Add `annotate('image')`, with the key of the field, to the `img` with `v-bind`. See [Inline fields](#inline-fields). |
| Images answer 400 | A width the API does not serve | Use `breakpoints` |
| Images answer 401 | A URL without signature | Use `useVitrantImage()` |
| Images load locally but not in production | The browser cannot reach `assetBaseUrl` | Set `VITRANT_ASSET_BASE_URL` |
| Publish does not show | No webhook with a cached mode | Connect the webhook |
| The canonical link has no origin | No **Site address** | Set it and build again |
| The old languages stay | Languages are part of the build | Build again |
| A draft does not show on a normal visit | By design | Use the preview |

## API reference

Read this when you need a signature. Import everything of this section from `@vitrant/vue`, except [the Nuxt entry](#the-nuxt-entry).

### Components

| Component | Props | Does |
| --- | --- | --- |
| `VitrantSnapshotView` | `snapshot: Snapshot \| EntrySnapshot` (required), `renderMode` (`'production'`), `assetBaseUrl` (`DEFAULT_ASSET_BASE_URL`, `'/assets'`), `route` (the snapshot path, else `'/'`) | Renders the blocks of a snapshot |
| `VitrantNodeList` | `nodes: ProjectedNode[]` | Renders nodes with a boundary each |
| `VitrantBlockBoundary` | `node: ProjectedNode` | Gives a block its context and catches errors. `VitrantNodeList` uses it |
| `VitrantSlot` | `name`, `annotated` (`false`), `tag` (`'div'`) | Renders a slot of the current block |
| `VitrantRichText` | `value`, `components` | Rich text |
| `VitrantTable` | `value`, `components` | Tables |
| `VitrantPageHost` | `state: VitrantPageState`, `page: Component`, `experiments` | Provides the page state. The module uses it |
| `VitrantEditView` | `session` (an edit session of `@vitrant/vue`), `site: EditViewSite` (`siteId`, `locale`, `route`, `assetBaseUrl?`, `headings?`, `manifest?`) | Renders the edited tree. The module uses it |

### Composables and functions for blocks and pages

```ts
useAnnotate(): (field?: string) => Readonly<Record<string, string>>
useAnnotateSlot(): (slot: string) => Readonly<Record<string, string>>
useBlockContext(): BlockContext
useRenderEnvironment(): RenderEnvironment
provideRenderEnvironment(environment: RenderEnvironment): void
createBlockContext(node: ProjectedNode, environment: RenderEnvironment): BlockContext
useVitrantImage(reference: MaybeRefOrGetter<unknown>, options?: MaybeRefOrGetter<VitrantImageOptions>): ComputedRef<VitrantImage | undefined>
vitrantImageOf(environment: RenderEnvironment, reference: unknown, options?: VitrantImageOptions, blockType?: string): VitrantImage | undefined
provideImageWidths(policy: ImageWidthPolicy): void
createImageWidthPolicy(table: ImageWidthTable, warn?: (message: string) => void): ImageWidthPolicy
requestedImageWidths(options: VitrantImageOptions, blockType: string | undefined, policy: ImageWidthPolicy | undefined): number[] | undefined
intrinsicSize(width: number, height: number, ref: AssetRef): { width: number; height: number }
assetUrl(baseUrl: string, ref: AssetRef, options?: AssetUrlOptions, tables?: AssetTables): string
assetResolutionOf(tables: AssetTables, ref: AssetRef): AssetResolution | undefined
resolveLink(environment, ref: LinkRef): ResolvedLink | undefined
hasText(value: unknown): value is string
renderRichText(value: unknown, components?: RichTextComponents): VNodeArrayChildren
useVitrantEmbed(address: MaybeRefOrGetter<unknown>, options?: MaybeRefOrGetter<VitrantEmbedOptions>): ComputedRef<VitrantEmbed>
embedOf(target: EmbedTarget | undefined, granted: boolean, options: VitrantEmbedOptions, grant: () => Promise<void>): VitrantEmbed
provideVitrantConsent(hook: VitrantConsentHook): void
createSessionConsent(): VitrantConsentHook
provideEmbedProviders(registry: Registry<EmbedProvider>): void
readFormValues(form: HTMLFormElement): Readonly<Record<string, string | boolean>>
submitVitrantForm(endpoint: string, payload: FormSubmitPayload, fetchImpl?: typeof fetch): Promise<FormSubmitResult>
useVitrantFormInput(key: string): ComputedRef<FormInputValue | undefined>
formInputAttributes(input: FormInputValue, id: string, invalid?: boolean): { id, name, required, type?, autocomplete?, 'aria-invalid'?, 'aria-describedby'? }
formInputProblems(value: unknown, field?: FieldDefinition): FormInputProblem[]
formDefinitionOf(node: FormTreeNode): FormDefinition | undefined
vitrantSettingsAssetUrl(settings: SiteSettings, reference: unknown): string | undefined
vitrantSettingsLink(settings: SiteSettings, reference: unknown): ResolvedLink | undefined
useVitrantPage(): VitrantPageState
useVitrantLanguageVersions(): VitrantLanguageVersion[]
useVitrantCountryVersions(): VitrantCountryVersion[]
vitrantPreviewEndOf(error: unknown): 'launch-closed' | 'preview-ended' | undefined
provideVitrantOwnPages(pages: { owns: (address: { locale, path }) => boolean; page: Component }): void
useVitrantOwnPages(): VitrantOwnPages | undefined
ownPageOf(pages: VitrantOwnPages | undefined, address: VitrantOwnAddress, found: boolean): Component | undefined
seoHead(snapshot: Pick<Snapshot, 'properties' | 'assets'>, input?: SeoHeadInput): SeoHead
vitrantHeadOf(snapshot: Pick<Snapshot, 'locale' | 'properties' | 'assets'>, input: SeoHeadInput): VitrantHead
structuredDataScript(value: unknown): string | undefined
describeDraftIssues(issues: VitrantDraftIssue[]): string
experimentsOf(resolution: object | null | undefined): Readonly<Record<string, string>> | undefined
routeSplitOf(site: LocaleSite, route: { path, query }): LocaleSplit
splitLocale(site: LocaleSite, urlPath: string, search?: string): LocaleSplit
localeSearchOf(site: { localeParameter? }, query: Record<string, unknown>): string
```

### Auto-imports

The module imports these. Their signatures:

```ts
useVitrantPreviewState(): VitrantPreviewState
useVitrantAddress(options?: { live?: boolean }): (address: string) => string
useVitrantMenus(locale?: MaybeRefOrGetter<string>): Promise<Ref<Readonly<Record<string, EntrySnapshot>>>>
useVitrantSettings(locale?: MaybeRefOrGetter<string>): Promise<Ref<SiteSettings>>
useVitrantSearch(locale?: MaybeRefOrGetter<string>): VitrantSearch
useVitrantFormSubmit(): { submit(input: Omit<FormSubmitPayload, 'site'>): Promise<FormSubmitResult> }
vitrantSitemapEntries(event: H3Event): Promise<readonly VitrantSitemapEntry[]>
vitrantSiteOrigin(event: H3Event): string | undefined
```

`useVitrantPage`, `useVitrantLanguageVersions`, `useVitrantCountryVersions`, and `vitrantPreviewEndOf` are in the list above. The server hook `vitrant:visitor-consent` gets `{ event: H3Event, allowed: boolean }`.

### Registry, annotation, and test helpers

You rarely need these.

```ts
createBlockRegistry(components: Readonly<Record<string, BlockComponent>>): BlockRegistry
mergeBlockRegistries(...registries: BlockRegistry[]): BlockRegistry
provideBlockRegistry(registry: BlockRegistry): void
useBlockRegistry(): BlockRegistry
annotationAttributes(node: ProjectedNode, renderMode: RenderMode, field?: string): AnnotationAttributes
slotAttributes(node: ProjectedNode, renderMode: RenderMode, slot: string): AnnotationAttributes
unknownBlockAttributes(node: ProjectedNode, renderMode: RenderMode): AnnotationAttributes
unresolvedAttributes(node: ProjectedNode, renderMode: RenderMode): AnnotationAttributes
blockErrorAttributes(node: ProjectedNode, renderMode: RenderMode, error: unknown): AnnotationAttributes
isHiddenNode(node: ProjectedNode): boolean
createVueAdapter(options: VueAdapterOptions): AdapterUnderTest
applyPatch(roots: ProjectedNode[], patch: TreePatch, entryId: EntryId): ProjectedNode[]
reportRects(container: Element): RectReport[]
```

`VueAdapterOptions` is `{ registry, entryId, document?, links?, assets? }`. `createVueAdapter()` is for adapter tests with `@vitrant/devkit/conformance`. `applyPatch()` throws for a patch that does not fit the tree. The entry `@vitrant/vue/conformance` exports `conformanceBlockRegistry`, the blocks of that test suite.

### Content sources

The module creates its own. Use these only in a script or a server route of yours.

```ts
createApiContentSource(options: { baseUrl: string; siteId: string; fetch?: typeof fetch }): ContentSource
createSnapshotContentSource(options: { store: SnapshotStore; site: SiteDescription }): ContentSource
resolveServed(source, site, path: string, locale: string): Promise<ContentResolution>
parseResolution(body: unknown): ContentResolution
parseSearchAnswer(body: unknown, text: string): SiteSearchAnswer
parseSiteDescription(body: unknown): SiteDescription
siteNotFoundMessage(siteId: string, apiUrl: string): string
```

A `ContentSource` has `name`, `resolve(path, locale)`, `menus(locale)`, `settings?(locale)`, `files(locale)`, `redirects(locale)`, `listRoutes(locale?)`, `describeSite()`, and `search(request)`. A `ContentResolution` has the `kind` `page`, `file`, `redirect`, `not-found`, or `site-not-found`.

### Constants and injection keys

| Name | Value or use |
| --- | --- |
| `DEFAULT_ASSET_BASE_URL` | `'/assets'` |
| `DEFAULT_IMAGE_SIZES` | `'100vw'` |
| `DEFAULT_RICH_TEXT_COMPONENTS`, `DEFAULT_TABLE_COMPONENTS` | The plain element maps |
| `EMBED_SANDBOX` | `'allow-scripts allow-same-origin allow-popups'` |
| `EMBED_REFERRER_POLICY` | `'strict-origin-when-cross-origin'` |
| `SEO_PROPERTIES`, `ROBOTS_OPTIONS`, `PREVIEW_ROBOTS` | See [The head](#the-head) |
| `VITRANT_NO_SITE_YET_MESSAGE` | `'No site exists yet.'` |
| `VUE_ADAPTER_NAME` | `'adapter-vue'` |
| `VITRANT_PAGE_KEY` | The page state |
| `EXPERIMENTS_KEY` | The experiment parts of the visitor, `Record<string, string>` |
| `RENDER_ENVIRONMENT_KEY`, `BLOCK_CONTEXT_KEY`, `BLOCK_NODE_KEY`, `BLOCK_REGISTRY_KEY` | What a block renders with |
| `RENDER_ERROR_KEY`, `UNKNOWN_BLOCK_KEY` | Provide a function to hear about failed or unknown blocks |
| `VITRANT_CONSENT_KEY`, `VITRANT_EMBED_PROVIDERS_KEY`, `IMAGE_WIDTHS_KEY`, `VITRANT_OWN_PAGES_KEY` | The keys behind the `provide` functions |

### Types

| Type | Shape |
| --- | --- |
| `BlockProps` | `{ node: ProjectedNode, context: BlockContext }` |
| `BlockComponent`, `BlockRegistry` | A component with `BlockProps`, and the map by type |
| `AnnotationAttributes` | `Record<string, string>` |
| `VitrantPageState`, `VitrantHead`, `VitrantDraftIssue` | See [The page state](#the-page-state) |
| `VitrantPreviewLaunch`, `VitrantPreviewEnd` | See [Previews](#previews) |
| `VitrantLanguageVersion`, `VitrantCountryVersion`, `AlternateLink` | `{ locale, href }`, `{ country, locale, href }`, `{ hreflang, href }` |
| `VitrantImage`, `VitrantImageAttributes`, `VitrantImageOptions`, `ImageWidthPolicy`, `AssetTables` | See [Images](#images). `AssetTables` is `{ assets?, assetToken? }` |
| `VitrantEmbed`, `VitrantEmbedFrame`, `VitrantEmbedOptions`, `VitrantEmbedState`, `VitrantConsentHook` | See [Embeds and consent](#embeds-and-consent) |
| `FormSubmitPayload`, `FormSubmitResult` | See [Forms](#forms) |
| `RichTextComponents`, `RichTextElement`, `RichTextElementType`, `TableComponents` | See [Rich text](#rich-text) and [Tables](#tables) |
| `SeoHead`, `SeoHeadInput`, `SeoLink` | See [The head](#the-head) |
| `RenderEnvironment` | `siteId`, `locale`, `route`, `renderMode`, `links`, `assetBaseUrl`, `assets?`, `assetToken?`, `headings?`, `properties?`, `experiments?`, `imageWidths?` |
| `EditViewSite`, `VueAdapterOptions` | See above |
| `ContentSource`, `ContentSourceKind`, `ContentResolution`, `PublishedRoute`, `ApiContentSourceOptions`, `SnapshotContentSourceOptions` | `PublishedRoute` is `{ path, locale, publishedAt?, translationKey? }` |
| `SiteDescription` | `id`, `locales`, `defaultLocale`, `localePrefix`, `localeParameter?`, `url?`, `pathPrefix?`, `timeZone?`, `countries?`, `notFoundPath`, `delivery`, `search` |
| `SiteSearchRequest`, `SiteSearchAnswer`, `LocaleSite`, `LocaleSplit` | Search and language values |
| `SiteSettings` | The settings object |
| `VitrantBoardParts`, `VitrantBoardPart`, `VitrantBoardSection` | The style board of the theme library. Your frontend does not use them |
| `VitrantModuleOptions`, `VitrantBuildOptions`, `VitrantPublicConfig`, `VitrantRuntimeConfig`, `PublicConfigInput` | Also exported by the Nuxt entry |

### The Nuxt entry

`@vitrant/vue/nuxt` exports the module as its default export. Put its name into `modules`. The other exports are for tools that need the same rules as the module.

Types: `VitrantModuleOptions` (the options of [Module options](#module-options)), `VitrantBuildOptions` (the options plus `defaultLocale`, `localePrefix`, `url`, `timeZone`), `VitrantRuntimeConfig` (the server configuration at `useRuntimeConfig().vitrant`), `VitrantPublicConfig` (at `useRuntimeConfig().public.vitrant`), `PublicConfigInput`, `ContentSourceKind`.

`VitrantPublicConfig` has `siteId`, `frontendId`, `deploymentId`, `defaultLocale`, `locales`, `localePrefix`, `localeParameter?`, `formerLocaleParameter?`, `countries?`, `country?`, `timeZone?`, `url?`, `adminOrigins`, `adminOriginsDefault?`, `assetBaseUrl`, `assetBaseUrlDefault?`, `fileBaseUrl?`, `siteUrl?`, `search`, `sites?`.

| Name | Value |
| --- | --- |
| `CONTENT_SOURCES` | `['api', 'snapshot']` |
| `DEFAULT_API_URL` | `'http://127.0.0.1:4400'` |
| `DEFAULT_ADMIN_ORIGINS` | `http://127.0.0.1:5173`, `http://localhost:5173`, `http://127.0.0.1:4400`, `http://localhost:4400` |
| `DEFAULT_EXAMPLES_DIR` | `'_vitrant/examples'` |
| `LANGUAGE_PARAMETER_REFUSALS` | `{ noLanguage, prerendered, formerInUse }`, the sentences of the build |
| `SERVER_IMPORTS` | `['vitrantSitemapEntries', 'vitrantSiteOrigin']` |
| `BLOCKS_ALIAS`, `MANIFEST_ALIAS`, `PAGE_ALIAS`, `EDIT_FRAME_ALIAS`, `GENERATION_ALIAS`, `BOARD_ALIAS`, `MULTI_SITE_ALIAS`, `NUXT_RENDERER_MODULE`, `SERVER_ROUTES_MODULE` | The `#vitrant/` import names |
| `RESOLVE_ROUTE`, `MENUS_ROUTE`, `SETTINGS_ROUTE`, `FILES_ROUTE`, `SEARCH_ROUTE`, `FORMS_ROUTE`, `EDIT_ROUTE`, `PREVIEW_ROUTE`, `LEAVE_PREVIEW_ROUTE`, `HARNESS_ROUTE`, `BOARD_ROUTE`, `ASSET_FILES_ROUTE` | The paths of the module routes |

```ts
runtimeConfigOf(options: VitrantBuildOptions, rootDir: string, env): VitrantRuntimeConfig
publicConfigOf(options: VitrantBuildOptions, runtime: VitrantRuntimeConfig, input: PublicConfigInput, env): VitrantPublicConfig
withSiteLanguages(options: VitrantModuleOptions, run: { dev?: boolean; _prepare?: boolean }, env, say, fetcher?): Promise<VitrantBuildOptions>
adminOriginsOf(options: { adminOrigins?: string[] }, env, apiUrl?: string): string[]
assetBaseUrlOf(options, apiUrl: string, env): string
fileRedirectBaseOf(options, env): string
siteUrlOf(options, env): string | undefined
declaredSiteUrlOf(options, env): { siteUrl?: string; followsSite: boolean }
webhookSecretOf(options, env): string | undefined
webhookSecretBuildWarning(run: { dev?: boolean; _prepare?: boolean; _generate?: boolean }, env): string | undefined
searchSettingsOf(value: unknown): SiteSearchSettings
localesOf(options: { locales?, defaultLocale }): string[]
localeParameterOf(options: { localeParameter?, localePrefix?, delivery? }): string | undefined
formerLocaleParameterOf(options: { formerLocaleParameter?, localeParameter? }): string | undefined
frontendDeclarationOf(options, env?): FrontendDeclaration
examplesLocation(options: { examplesDir? }, nuxt): { directory: string; base: string }
nonEmpty(value: string | undefined): string | undefined
```
