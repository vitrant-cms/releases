# Build a Nuxt frontend

These files together are the instruction and the reference for a Nuxt frontend of Vitrant. They use the package `@vitrant/vue` and its Nuxt module `@vitrant/vue/nuxt`. Read [core/overview.md](../core/overview.md) first. It explains the parts of Vitrant and the words these files use. Read [core/content-model.md](../core/content-model.md) for schemas and [core/editing.md](../core/editing.md) for the controls of the editor.

The Nuxt docs are split into topic files. This file is the first. The others are [page.md](page.md), [blocks.md](blocks.md), [render.md](render.md), [templates.md](templates.md), [site.md](site.md), [ship.md](ship.md), [api-reference.md](api-reference.md). [llms.txt](../llms.txt) says when to read each one.

## Contents

- [What you build](#what-you-build)
- [Requirements](#requirements)
- [Set up the project](#set-up-the-project)
- [Environment variables](#environment-variables)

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
2. Write `EntryPage.vue`, `EditFrame.vue`, and `error.vue`. See [The page and the edit frame](page.md#the-page-and-the-edit-frame).
3. Write one block and one page template. Publish a page. See [Write a block](blocks.md#write-a-block).
4. Add menus and settings, so the header and the footer come from Vitrant.
5. Add the other blocks.
6. Add the features the site needs: languages, search, files, forms, embeds.
7. Run the checks in [Verify your frontend](ship.md#verify-your-frontend).

### Rules that always apply

- Always make every visible text, image, and link a field of a block, a template, the settings, or a menu. An editor cannot change a value that your code holds. Fixed interface words, such as **Leave preview**, can stay in your code in each language of the site.
- Always spread `annotate()` on the outer element of a block. The editor cannot select a block without it.
- Always render an annotated element for a block in edit mode, even when the block has no content.
- Always check the type of a value in `node.props` before you use it. A draft can hold an empty or a wrong value.
- Always resolve a link with `context.resolveLink()` and an image with `useVitrantImage()` or `vitrantImageOf()`. A URL that you build yourself has no signature and breaks after a rename.
- Always call `useHead(page.head)` in `EntryPage.vue`.
- Always show the preview notice with its leave link.
- Never add `app/pages/index.vue`. It takes the root address away from Vitrant.
- Never add a catch-all page of your own, such as `app/pages/[...slug].vue`, or a page with one dynamic segment at the top, such as `app/pages/[slug].vue`. It wins against the catch-all page of Vitrant, and the pages of Vitrant it covers do not show. A page under a fixed prefix, such as `app/pages/blog/[slug].vue`, takes the addresses under that prefix from Vitrant and gives no warning. Use a prefix that the CMS has no pages under.
- Never fetch content, read the router, or read a store inside a block, except where these files show it. The same block renders on the edit page, where the route is `/_vitrant/edit`.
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
| `@vitrant/vue` | 0.38 | These files describe this version. Blocks import their types and helpers from it |
| `@vitrant/devkit` | 0.38 | Optional. The command line for lint and push, and checks of served pages for your tests |
| Vitrant API and admin | 0.38 | The install that this adapter version comes with |

Take these facts from the Vitrant install and its operator before you start. Do not guess them.

| Fact | Where it comes from |
| --- | --- |
| API address | The address of the API. A standalone install on your machine answers at `http://127.0.0.1:4400` |
| Admin address | The API address with `/admin/` |
| An admin account | The operator, or the first visit of the admin on a new install |
| Manifest token | Set `VITRANT_MANIFEST_TOKEN` on the container and the frontend. See the Docker setup in the core overview. |

See [core/overview.md](../core/overview.md#versions-and-compatibility) for the compatibility rules.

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
    "@vitrant/vue": "^0.38.0",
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

```ts file=nuxt.config.ts
import { TABLE_FIELD_TYPE, tableValueJsonSchema } from '@vitrant/vue'
import { SECTION_STYLES } from './app/blocks/section-styles.ts'
// ... the other imports and the build options of the example
export default defineNuxtConfig({
  compatibilityDate: '2025-07-15',
  // ... the devtools option of Nuxt
  css: ['~/assets/site.css'],
  // ... the vite and nitro options of the server
  modules: ['@vitrant/vue/nuxt'],
  // ... the hook for the prerendered routes
  vitrant: {
    siteId: 'demo',
    frontendId: 'test-frontend',
    // ... the source, the languages, and the library options
    templatesDir: 'templates',
    canvasWidth: 1280,
    // ... the design option of the theme library
    sectionStyles: SECTION_STYLES,
    // ... the sample set and the delivery routes
    search: { mode: 'published', resultsPath: '/search' },
    pushManifest: process.env['VITRANT_PUSH_MANIFEST'] === 'true',
    // ... the requires option of the build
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
      // ... the columns of the documents collection
      },
    ],
  },
})
```

`siteId` is the id of the site in the admin. `frontendId` is the name under which Vitrant stores your manifest. The two must match the site record, and `demo` and `test-frontend` are examples. Each gap comment stands for options that [Module options](#module-options) lists, such as `source`, the languages, and `delivery`. See [Connect the site](#connect-the-site). Add `search` only for a site with search. `mode` and `resultsPath` must equal **Mode** and **Results path** under **Site search** in the site settings, so read them there first. `/search` is an example.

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
| `readDeadlineMs` | `number`, 100 to 60000 | `VITRANT_READ_DEADLINE_MS`, else `2500` | How long a visitor's request waits for the API to answer a read. A prerender waits 30000, or this value when it is longer |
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
| `collections` | `CollectionDeclaration[]` | `[]` | The **Collections** of the admin. See [Collections](templates.md#collections) |
| `customFieldValues` | object | `{}` | The JSON Schema of the value of a field type, for completion in JSON files |
| `sectionStyles` | `SectionStyleDeclaration[]` | none | The section styles your blocks draw. See [Section styles](templates.md#section-styles) |
| `design` | `DesignDeclaration` | none | For the theme library only. Never set it: the manifest push refuses it. See [Site Design](templates.md#site-design) |
| `samples` | `SampleSetDeclaration[]` | none | Sample pages that an empty site can import. Optional |

Delivery, search, and proxy:

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `delivery` | object | `{ defaultMode: 'prerendered', routes: [], revalidateSeconds: 60 }` | See [Delivery modes and caching](site.md#delivery-modes-and-caching). Set `defaultMode` for a server build |
| `search` | `{ mode: 'off' \| 'published' \| 'server', resultsPath?: string }` | `{ mode: 'off' }` | See [Site search](site.md#site-search) |
| `sources` | `string` | `<srcDir>/<vitrantDir>/sources.ts` when it exists | The file that exports the record sources. See [Record sources](site.md#record-sources) |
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
| `sites` | `'by-address'` | `VITRANT_SITES`, else none | One deployment serves several sites. See [Several sites](site.md#several-sites) |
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
      consent.ts                 you, optional: the consent of the visitor
    copy/site-copy.ts            you: the words of the site per language
    components/
      SiteShell.vue              you
      SiteHeader.vue             you
      SiteFooter.vue             you
      PreviewNotice.vue          you
      CookieBanner.vue           you, optional: asks for the consent
    sitemap/sitemap-files.ts     you
    templates/
      landing.schema.json        you: page templates
      article.schema.json
      search.schema.json
      site-header.schema.json    you: menu templates
      menu.schema.json
      site-settings.schema.ts    you: the settings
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
| `#vitrant/nuxt-renderer`, `#vitrant/server-routes`, `#vitrant/nitro` | Internal. Do not import them |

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

The terminal must show a line that starts with `Vitrant manifest` and contains `is active in the API`. For any other line, see [Troubleshooting](ship.md#troubleshooting). Every save of a schema sends the manifest again.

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
| `VITRANT_READ_DEADLINE_MS` | No | `readDeadlineMs`, else `2500` | Build and start. Milliseconds from 100 to 60000 that a read of the API may wait for an answer. `NUXT_VITRANT_READ_DEADLINE_MS` wins at start | `4000` |
| `VITRANT_ADMIN_ORIGINS` | In production | local addresses and the API origin | Public. Comma list of origins that may frame the editor. Build and start. `NUXT_PUBLIC_VITRANT_ADMIN_ORIGINS` wins at start | `https://vitrant.example.com` |
| `VITRANT_ASSET_BASE_URL` | When the browser cannot reach the API | `<API>/assets` | Public. Build. `NUXT_PUBLIC_VITRANT_ASSET_BASE_URL` names it at start | `https://media.example.com/assets` |
| `VITRANT_DEPLOYMENT_ID` | No | `local-<time>` | Public. Build | a commit id |
| `VITRANT_SITE_URL` | No | the **Site address** | Public. Build. `NUXT_PUBLIC_VITRANT_SITE_URL` at start | `https://staging.example.com` |
| `VITRANT_EXTENSION_SECRET` | For record sources or form destinations | none | Secret. Start only: the build does not keep it. `NUXT_VITRANT_EXTENSION_SECRET` wins | a long random text |
| `VITRANT_WEBHOOK_SECRET` | For cached delivery | none | Secret. Start only: the build does not keep it. `NUXT_VITRANT_WEBHOOK_SECRET` wins | the secret of the webhook |
| `NUXT_APP_BASE_URL` | For a site below a path | `app.baseURL` | Public. Build and start. Equal to **Path after the domain**, see [A site below a path](ship.md#a-site-below-a-path) | `/shop/` |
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

The start file holds only `VITRANT_API_URL`, `VITRANT_SITE_ID`, `VITRANT_WEBHOOK_SECRET`, `VITRANT_EXTENSION_SECRET`, `VITRANT_ADMIN_ORIGINS`, `VITRANT_READ_DEADLINE_MS`, and `VITRANT_MANIFEST_TOKEN`. A real variable wins over the file. Lines that start with `#` are comments. The server waits 120 seconds for the file.

The app reads the public values with `useRuntimeConfig().public['vitrant'] as VitrantPublicConfig`.
