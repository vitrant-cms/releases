# Build a Next frontend

This file tells you how to build a Next (App Router) frontend for Vitrant with `@vitrant/react` and `@vitrant/react/next`. Read [core/overview.md](core/overview.md) first, because this file uses its words. The files in [core/](core/overview.md) hold the rules that are the same for every frontend. This file holds every step and every name that is specific to Next.

For a remote development API, set `VITRANT_SYNC_MANIFEST=true` or set `syncManifest: true` in `withVitrant`. On save, the API activates a compatible schema immediately. The visible admin follows it at its next five-second check.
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

Read this when you start, to know which files are yours and what the integration does.

You build a Next app. A visitor gets your pages. An editor edits the same pages in the admin, on top of your real components. Vitrant stores the content. Your code owns every element that a visitor sees.

| You write | Where |
| --- | --- |
| Blocks: one schema file and one component for each | `src/blocks/` |
| Templates: what an editor can create (page, article, menu, settings) | `src/templates/` |
| The page component: layout, header, footer, preview notice | `src/vitrant/EntryPage.tsx` |
| Optional frame components: document, edit frame, 404 page, preview end, preview loading | `src/vitrant/` |
| `sitemap.xml` and `robots.txt` routes | `src/app/` |
| The options of the integration | `next.config.ts` |

| The integration provides | How you get it |
| --- | --- |
| The catch-all page, the edit page, the preview pages, the 404 answer | One-line route files that `vitrant-next init` writes |
| The handler routes below `/_vitrant/` (preview, revalidate, menus, settings, search, forms, files) | One route file |
| Statuses and redirects before a page renders | `src/proxy.ts` |
| The manifest, the block registry, JSON Schemas | A build step that `withVitrant()` runs |
| Caching by delivery mode and the publish webhook | The catch-all page and `/_vitrant/revalidate` |

[core/overview.md](core/overview.md#how-a-request-becomes-a-page) tells how a request becomes a page. [core/editing.md](core/editing.md#how-edit-mode-works) tells how the admin edits your page.

### Rules that hold everywhere

- Always draw nothing for a visitor when the content of a block is empty, and draw the element in edit mode, because an editor must be able to click it and type.
- Always put the annotation attributes on your own elements, because the adapter adds no element in production.
- Always resolve a link with `context.resolveLink()`, because a link field holds an entry id and not an address.
- Never read `cookies()` or `headers()` in `EntryPage` or `RootLayout`, because every published page then renders for each request.
- Never import `node:` modules, `next/headers`, `next/cache`, or `server-only` in a block, because the edit page runs every block in the browser.
- Never put a secret into a `NEXT_PUBLIC_` variable or a client component, because the browser downloads it.
- Never add a root `layout.tsx` or `page.tsx` below `app/`, because the integration owns the root layouts and the address `/`.
- Never edit a file below `src/vitrant/generated/`, because each build writes it again.

## Requirements

Read this when you choose versions or prepare Vitrant before you create the project.

### Versions

| Part | Version | Note |
| --- | --- | --- |
| Node | 24.24.0 or later | Older releases have known vulnerabilities |
| pnpm | 11 or later | Any package manager works. The commands in this file use pnpm |
| `next` | `~16.4.5` | See the reason below |
| `react`, `react-dom` | `^19.2.0` | The version that `create-next-app` writes fits |
| `@vitrant/react` | 0.36.0 | The version these docs describe. It ships this file |
| `@vitrant/devkit` | The version of `@vitrant/react` | Only for the lint script in CI |
| The Vitrant install | The release that ships these packages | [core/overview.md](core/overview.md#versions-and-compatibility) |

Why the Next version is pinned to the 16.4 line:

- `withVitrant()` sets `experimental.optimisticRouting` to `false`. Next 16.4 repeats requests without end for a link to an address that Vitrant redirects when that prediction is on. The key is experimental, so a new minor version of Next can change it.
- The integration uses Cache Components (`'use cache'`), `proxy.ts`, and root parameters of this line.
- Versions before 16.4.5 are outside the peer range of the package.

When you move to a newer Next, run the checks in [Verify your frontend](#verify-your-frontend), and load a page that links to a redirected address. The requests must stop after the page is idle.

### What you need from Vitrant

| Item | Where you get it | Used for |
| --- | --- | --- |
| The address of the API | From the person who runs the install. The default is `http://127.0.0.1:4400` | `VITRANT_API_URL` |
| An account in the admin | From an administrator | Create the site, set the preview address |
| A site | **Sites**, **New site** | `siteId`. Its languages and address are read at build |
| The manifest token | Set `VITRANT_MANIFEST_TOKEN` on the container and the frontend. See the Docker setup in the core overview. | Send the manifest (your blocks and templates) to the API |
| A webhook secret | The admin shows it once when you add a webhook | Renew pages after a publish |

[core/overview.md](core/overview.md#tokens-secrets-and-where-they-live) says where each secret lives.

## Set up the project

Read this when you create the app or add Vitrant to an app. Do the steps in order. Step 7 checks the whole setup.

A code block whose info string starts with `file=guide/` is a starter file. Save it at the path that the sentence above it names. Do not create a folder `guide`. A code block with `source=init` shows a file that `vitrant-next init` writes.

### 1. Create the app

```bash
pnpm dlx create-next-app@16.4.5 my-site --ts --app --src-dir --import-alias "@/*" --use-pnpm --skip-install --disable-git --no-tailwind --no-eslint --yes
cd my-site
```

The generator writes `next` 16.4.5. Keep the `src` folder. Every path in this file is below it. A project with `app/` at the root works too, then drop the `src/` part of the app paths.

### 2. Add the packages

The `@vitrant` packages are on public npm. They need no `.npmrc` and no token.

The generator writes `pnpm-workspace.yaml` with an `allowBuilds` key. Keep the key. pnpm 11 stops a clean install with `ERR_PNPM_IGNORED_BUILDS` when a dependency with a build script is not below `allowBuilds`. If the install names a package, add it there with `true` to run its script or `false` to skip it.

Then install:

```bash
pnpm install
pnpm add @vitrant/react
pnpm add -D @vitrant/devkit
```

Check: `pnpm exec vitrant-next --help` prints the usage of `init` and `after-build`.

### 3. Write the integration files

```bash
pnpm exec vitrant-next init
```

The command writes the route files, `src/proxy.ts`, `src/instrumentation.ts`, and `src/vitrant/aliases.d.ts`. It never overwrites a file and never deletes one. In a new app it ends with exit code 1, because two files of the generator are in the way and `next.config.ts` has other content. It prints:

- `Delete src/app/layout.tsx, because the integration draws the html and body elements through src/vitrant/RootLayout.tsx.`
- `Delete src/app/page.tsx, because the catch-all page of the integration answers the address "/".`
- `Did not write next.config.ts, because it has other content. Merge these lines by hand:` and the lines.
- `Add the line /src/vitrant/generated/ to .gitignore, because every build writes that folder.`
- Four lines that name the files you can write in `src/vitrant/`. The command prints them also when the files exist.

### 4. Remove the starter files and configure the project

```bash
rm src/app/layout.tsx src/app/page.tsx src/app/page.module.css
printf '\n/src/vitrant/generated/\n' >> .gitignore
```

Replace `next.config.ts` with these lines:

```ts file=next.config.ts source=init
import { fileURLToPath } from 'node:url'
import { withVitrant } from '@vitrant/react/next'

export default withVitrant({}, { root: fileURLToPath(new URL('.', import.meta.url)), siteId: 'site', frontendId: 'web' })
```

Remove `cacheComponents` and `partialPrefetching` of the generator. `withVitrant()` sets both.

Set two keys:

1. In `package.json`, add `"type": "module"`. The build loads your schema files with Node, and Node then reads them as ES modules.
2. In `tsconfig.json`, add `"allowImportingTsExtensions": true` to `compilerOptions`. A schema file that imports another file of your project must write the `.ts` extension, because Node resolves it.

`create-next-app` ignores `.env*` in git. Keep that rule.

### 5. Write the first block, template, and page

Save this as `src/blocks/Note.schema.ts`:

```ts file=guide/Note.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'note',
  label: 'Note',
  description: 'A short note with a title and a line of text.',
  useWhen: 'Use it for a callout on a page, such as the opening hours.',
  schemaVersion: 1,
  category: 'layout',
  placeholder: 'Write a title for this note.',
  titleField: 'title',
  fields: {
    title: {
      type: 'text',
      required: true,
      inline: true,
      max: 80,
      label: 'Title',
      description: 'The first line of the note.',
      example: 'Opening hours',
      semantics: { role: 'heading', level: 2 },
    },
    text: {
      type: 'text',
      inline: true,
      multiline: true,
      max: 300,
      label: 'Note text',
      description: 'One or two sentences under the title.',
      example: 'We are open from nine to five.',
      semantics: { role: 'summary' },
    },
  },
}

export default schema
```

Save this as `src/blocks/Note.tsx`:

```tsx file=guide/Note.tsx
import { annotatorOf, type BlockProps, isEditMode } from '@vitrant/react'
import type { ReactNode } from 'react'

/**
 * Draws a note. A visitor gets nothing while both fields are empty, and the editor always gets the section, so a person
 * can click it and type.
 */
export default function Note(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const title = typeof node.props['title'] === 'string' ? node.props['title'] : undefined
  const text = typeof node.props['text'] === 'string' ? node.props['text'] : undefined
  if (!isEditMode(context) && title === undefined && text === undefined) {
    return null
  }
  return (
    <section {...annotate()}>
      <h2 {...annotate('title')}>{title}</h2>
      <p {...annotate('text')}>{text}</p>
    </section>
  )
}
```

Save this as `src/templates/Page.schema.ts`:

```ts file=guide/Page.schema.ts
import type { TemplateSchema } from '@vitrant/react'

const schema: TemplateSchema = {
  name: 'page',
  label: 'Page',
  description: 'A page that holds notes.',
  schemaVersion: 1,
  kind: 'page',
  titleField: 'title',
  fields: {
    title: {
      type: 'text',
      required: true,
      max: 120,
      label: 'Page title',
      description: 'Shown in the browser tab and in search results.',
      example: 'Welcome',
    },
  },
  root: {
    label: 'Page content',
    allow: ['note'],
    min: 0,
    max: 20,
  },
}

export default schema
```

Save this as `src/vitrant/EntryPage.tsx`. It is the smallest page that works. [The page and the edit frame](#the-page-and-the-edit-frame) holds the full version.

```tsx file=guide/EntryPage.tsx
import { type VitrantPageProps, VitrantSnapshotView, vitrantAddressOf, vitrantPageFactsOf } from '@vitrant/react'
import type { ReactNode } from 'react'
import { imageWidths, registry } from 'vitrant-blocks'

/**
 * The first page of a project: the published snapshot inside one `main` element. The guide starts from this file.
 */
export default function EntryPage({ state, address, experiments }: VitrantPageProps): ReactNode {
  const facts = vitrantPageFactsOf(state, experiments)
  return (
    <main>
      <VitrantSnapshotView
        snapshot={state.snapshot}
        registry={registry}
        imageWidths={imageWidths}
        renderMode={state.renderMode}
        assetBaseUrl={state.assetBaseUrl}
        route={vitrantAddressOf(facts)(address)}
        page={facts}
      />
    </main>
  )
}
```

### 6. Prepare Vitrant

Do these in the admin:

1. Create the site before the first start, because the build reads its languages: open **Sites**, press **New site**, and finish with **Create site**. Its id must equal `siteId` in `next.config.ts`.
2. Set **Frontend id** in the same dialog to the value of `frontendId` (`web`). A site without a **Frontend id** of its own uses its site id. For a site that exists, read its **Frontend id** first, under **Frontend and delivery**: set `frontendId` to this value, or change the site with **Change frontend**.
3. Open **Preview**. Set **Frontend URL** to the origin of your dev server, such as `http://localhost:3000`. Use the same host name for the admin and the frontend on plain HTTP (`localhost` and `localhost`), because the preview cookie is `SameSite=Lax` there.
4. Open **Languages** and check the languages of the site.
5. Set **Public address** under **Site address**, on the **Overview** of the site, to the address that visitors use, before you build. Without it the pages have no alternate language links, and the sitemap is empty. On a development machine this can be the local address.

### 7. Start and check

Set the token, then start:

```bash
VITRANT_API_URL=http://127.0.0.1:4400 VITRANT_MANIFEST_TOKEN=<the manifest token> pnpm exec next dev
```

On a local API (a loopback address), the dev server sends the manifest to the API at start and after each schema change. The terminal says one of:

| Terminal line | Meaning |
| --- | --- |
| `[vitrant] Vitrant manifest for "web" (...): 1 blocks, 1 templates.` | The build step ran |
| `[vitrant] The languages of site "site" come from the site: ...` | The languages were read |
| `[vitrant] Vitrant manifest ... is active in the API: ... blocks, ... templates, content ...` | The admin can use your blocks |
| `[vitrant] Vitrant manifest unchanged: ...` | The API already has this content |

Check in the admin: create a page from the template **Page**, add the block **Note**, type into it on the page, and press **Publish**. Then open `http://localhost:3000` plus the path of the page. You see your note.

When your frontend declares delivery or site search values, apply them after the first push: in the site settings, **Frontend and delivery**, **Use the frontend's values**, **Save delivery**, and in **Site search**, **Use the website's values**, **Save search settings**.

If the editor shows `The page preview did not load`, see [Troubleshooting](#troubleshooting).

You can build without an API. Name the languages and the build passes:

```bash
VITRANT_LOCALES=en pnpm exec next build
```

`en` is an example. Name every language of your site, and add `VITRANT_DEFAULT_LOCALE` when the default is not `en`.

It prints `[vitrant] The published pages could not be listed (fetch failed). The build prerenders no page, and each page renders at its first request.` That is not an error.

### withVitrant

```ts
function withVitrant(nextConfig: NextConfig, options: VitrantNextOptions): (phase: string) => Promise<NextConfig>
```

Import it from `@vitrant/react/next` in `next.config.ts`. The first argument is your Next configuration. The second argument holds the options of Vitrant. An option wins over its environment variable.

A configuration with delivery rules, search, tables, and a collection. The later samples in this file use these options:

```ts
import { fileURLToPath } from 'node:url'
import { withVitrant } from '@vitrant/react/next'
import { TABLE_FIELD_TYPE, tableValueJsonSchema } from '@vitrant/react'

export default withVitrant(
  {},
  {
    root: fileURLToPath(new URL('.', import.meta.url)),
    siteId: 'site',
    frontendId: 'web',
    delivery: {
      defaultMode: 'prerendered',
      routes: [{ pattern: '/articles/**', mode: 'on-demand' }],
      revalidateSeconds: 300,
    },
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
    ],
  },
)
```

Add `search` only for a site with search. `mode` and `resultsPath` must equal **Mode** and **Results path** under **Site search** in the site settings, so read them there first. `/search` is an example.

Options of the Next integration:

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `root` | `string` | The working directory | The project folder. Always set it from `import.meta.url`, so a command from another folder works |
| `blocksDir` | `string` | `'src/blocks'` | Where `*.schema.*` files and their components are. Relative to `root` or absolute |
| `templatesDir` | `string` | `'src/templates'` | Where template schemas are |
| `vitrantDir` | `string` | `'src/vitrant'` | Where `EntryPage.tsx`, the optional frame files, and `generated/` are |
| `pushManifest` | `boolean` | `false` (`VITRANT_PUSH_MANIFEST`) | Send and activate the manifest after `next build` |
| `harness` | `boolean` | `true` in `next dev`, else `false` | The build requires the route file of `/_vitrant/harness`. The option does not remove the page: see below |
| `syncManifest` | `boolean` | `true` when `apiUrl` is a loopback address | Send the manifest to the API while `next dev` runs |
| `sites` | `'by-address'` | Not set (`VITRANT_SITES`) | One deployment serves every site. See [Several sites](#several-sites) |
| `siteOverrides` | `Record<string, string \| { siteId; country? }>` | Not set (`VITRANT_SITE_OVERRIDES`) | Extra hosts for the mode `by-address` |

Options that every Vitrant frontend has:

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `siteId` | `string` | `'site'` (`VITRANT_SITE_ID`) | The site this deployment shows |
| `frontendId` | `string` | `'web'` | The name of your frontend. It must equal **Frontend id** of the site |
| `source` | `'api' \| 'snapshot'` | `'api'` (`VITRANT_SOURCE`) | Where pages are read from. [core/delivery.md](core/delivery.md#content-sources) |
| `apiUrl` | `string` | `http://127.0.0.1:4400` (`VITRANT_API_URL`) | The API. A trailing slash is removed |
| `snapshotDirectory` | `string` | `<root>/data/snapshots` (`VITRANT_SNAPSHOT_DIR`) | The snapshot store for `source: 'snapshot'` |
| `notFoundPath` | `string` | `'/404'` | The path of the page that answers an unknown address. A deployment of one site does not read this from the admin. Set the value of **Path of the not-found page** of the site, and build again after a change. In the mode `by-address`, the server reads it for each site. |
| `deploymentId` | `string` | `local-<time>` (`VITRANT_DEPLOYMENT_ID`) | Names this build in the manifest. Use the commit id in CI |
| `manifestToken` | `string` | `VITRANT_MANIFEST_TOKEN` | The token for the push. Prefer the variable. It is never written into the build |
| `assetBaseUrl` | `string` | `<apiUrl>/assets` (`VITRANT_ASSET_BASE_URL`) | The base of image and file addresses. A value you name is fixed at build |
| `siteUrl` | `string` | The address of the site record (`VITRANT_SITE_URL`) | The origin in canonical links and the sitemap. A value wins over the admin, so leave it out. Set it for a staging host only |
| `locales` | `string[]` | From the site (`VITRANT_LOCALES`) | Names the languages. The site record is then not read |
| `defaultLocale` | `string` | From the site (`VITRANT_DEFAULT_LOCALE`) | The default language |
| `localePrefix` | `'always' \| 'never' \| 'non-default'` | From the site (`VITRANT_LOCALE_PREFIX`) | When an address carries the language |
| `localeParameter` | `string` | From the site (`VITRANT_LOCALE_PARAMETER`) | The query parameter that carries the language |
| `formerLocaleParameter` | `string` | `VITRANT_FORMER_LOCALE_PARAMETER` | An old parameter name that redirects |
| `countries` | `SiteCountry[]` | From the site (`VITRANT_COUNTRIES`) | The countries of the site |
| `country` | `string` | `VITRANT_COUNTRY` | This deployment serves the domain of one country |
| `timeZone` | `string` | From the site | The time zone of the site |
| `delivery` | `{ defaultMode?, routes?, revalidateSeconds? }` | All `prerendered`, 60 seconds | See [Delivery modes and caching](#delivery-modes-and-caching) |
| `search` | `{ mode: 'off' \| 'published' \| 'server', resultsPath?: string }` | `{ mode: 'off' }` | The site search. See [Search, files, redirects, and the head](#search-files-redirects-and-the-head) |
| `recordDeadlineMs` | `number` | `2000` | The time a page waits for all record sources, from 100 to 30000. See [Record sources](#record-sources) |
| `extensionName` | `string` | `frontendId` | The name in the description of the extensions endpoint |
| `adminOrigins` | `string[]` | Local admin ports and the origin of `apiUrl` (`VITRANT_ADMIN_ORIGINS`) | Which origins can frame the edit page. Form: `https://host[:port]` |
| `requires` | `{ embedProviders?: string[], ... }` | None | What your frontend needs from the install. `requires.embedProviders` is a hard need: a site that does not allow one of these providers refuses your manifest. Leave it out. |
| `collections` | `{ key, label, templates, defaultSort?, columns? }[]` | None | List views in the admin. [core/content-model.md](core/content-model.md#collections-listings-and-references) |
| `customFieldValues` | `Record<string, () => JsonSchema>` | None | The value shape of a field type, for the generated JSON Schemas. Add the `table` entry when a block has a table |
| `canvasWidth` | `number` | None | The width of the Desktop canvas in the editor |
| `sectionStyles` | `SectionStyleDeclaration[]` | None | [core/content-model.md](core/content-model.md#layouts-and-section-styles) |
| `samples` | `SampleSetDeclaration[]` | None | Sample content sets. [core/content-model.md](core/content-model.md#the-manifest) |
| `environment` | `string` | None | The environment the manifest push targets |

`withVitrant()` has no option `design`, `webhookSecret`, `extensionSecret`, or `trustProxy`, and stops the build for each. **Site Design** is for the theme library only. For the others, set `VITRANT_WEBHOOK_SECRET`, `VITRANT_EXTENSION_SECRET`, and `VITRANT_TRUST_PROXY=true` in the environment of the server when it starts.

When you name one of `locales`, `defaultLocale`, `localePrefix`, `localeParameter`, or `countries`, the build reads no language, country, or address from the site. Name every value that you need, and set `siteUrl`.

In the build phase and the dev phase, `withVitrant()` does these things:

1. It checks the project files and stops with a sentence for each problem.
2. It reads the languages and the address of the site from the API, unless you name a language option. A build stops when it cannot. `next dev` warns and continues with English alone. That is a built-in last resort of the package, not a default to keep, see [Where the languages come from](#where-the-languages-come-from).
3. It runs the build step: it finds the blocks and templates, checks the manifest, and writes `src/vitrant/generated/`.
4. It writes `NEXT_PUBLIC_VITRANT_CONFIG` (public) and `VITRANT_BUILD_CONFIG` (server only) into the build.
5. It sets `cacheComponents: true`, `skipTrailingSlashRedirect: true`, `partialPrefetching` (default `true`), and `experimental.optimisticRouting: false` unless your configuration names that key. A static export gets none of the first three.
6. It sets the eight aliases for Turbopack and webpack.
7. It sets `adapterPath` when the manifest is pushed or the output is an export. Do not set `adapterPath` yourself.

In dev, a watcher rebuilds the manifest after each change in the blocks and templates folders.

### The route files

`vitrant-next init` writes these files. You normally do not open them. When one is missing, `next dev` and `next build` stop and print the lines to write.

```tsx file=src/app/[[...path]]/layout.tsx source=init
export { generateStaticParams } from '@vitrant/react/next/page'
export { default } from '@vitrant/react/next/site-layout'
```

```tsx file=src/app/[[...path]]/page.tsx source=init
export { default, generateMetadata, generateStaticParams } from '@vitrant/react/next/page'
```

```tsx file=src/app/(tools)/layout.tsx source=init
export { default } from '@vitrant/react/next/tools-layout'
```

```tsx file=src/app/(tools)/%5Fvitrant/edit/page.tsx source=init
export { default, metadata } from '@vitrant/react/next/edit-page'
```

```tsx file=src/app/(tools)/%5Fvitrant/harness/page.tsx source=init
export { default, metadata } from '@vitrant/react/next/harness-page'
```

```tsx file=src/app/(tools)/%5Fvitrant/live/[[...path]]/page.tsx source=init
export { default, generateMetadata } from '@vitrant/react/next/live-page'
```

```tsx file=src/app/(tools)/%5Fvitrant/preview/[entry]/page.tsx source=init
export { default, generateMetadata } from '@vitrant/react/next/entry-preview-page'
```

```tsx file=src/app/(tools)/%5Fvitrant/site-preview/[[...address]]/page.tsx source=init
export { default, generateMetadata } from '@vitrant/react/next/site-preview-page'
```

```tsx file=src/app/admin/vitrant-not-found/[lang]/layout.tsx source=init
export { default, generateStaticParams } from '@vitrant/react/next/not-found-layout'
```

```tsx file=src/app/admin/vitrant-not-found/[lang]/page.tsx source=init
export { default, generateMetadata } from '@vitrant/react/next/not-found-page'

export const instant = false
```

```ts file=src/app/%5Fvitrant/[...vitrant]/route.ts source=init
export { GET, HEAD, OPTIONS, POST } from '@vitrant/react/next/handlers'
```

```ts file=src/proxy.ts source=init
export { proxy } from '@vitrant/react/next/proxy'

export const config = {
  matcher: ['/', '/((?!_next/|_vitrant/(?!edit|harness|site-preview|preview/)|favicon.ico|sitemap.xml|robots.txt).*)'],
}
```

```ts file=src/instrumentation.ts source=init
export { register } from '@vitrant/react/next/instrumentation'
```

```ts file=src/vitrant/aliases.d.ts source=init
/// <reference types="@vitrant/react/next/aliases" />
```

- The folder name `%5Fvitrant` gives the address `/_vitrant`. Next treats a folder that starts with `_` as private, so never rename it to `_vitrant`.
- `config` in `proxy.ts` and `instant` in the 404 page cannot be re-exported. Keep them in your file.
- Never change the `matcher`. It keeps `_next`, the handler addresses, the favicon, the sitemap, and robots away from the proxy.
- The proxy serves the files of `public` before it asks the CMS. Do not add a file extension to the `matcher` for them. A file in `public` wins over a page or a published file at the same address.

### The eight aliases

The integration imports your files through these module names. `src/vitrant/aliases.d.ts` gives them types. Your code can import `vitrant-blocks` and `vitrant-manifest`.

| Alias | Your file | Without your file | Props of the default export |
| --- | --- | --- | --- |
| `vitrant-blocks` | `src/vitrant/generated/registry.ts` (written by the build) | Always written | Exports `registry: BlockRegistry` and `imageWidths: ImageWidthPolicy` |
| `vitrant-manifest` | `src/vitrant/generated/manifest.json` (written by the build) | Always written | The `Manifest` |
| `vitrant-entry-page` | `src/vitrant/EntryPage.tsx` | The build stops | `VitrantPageProps` |
| `vitrant-edit-frame` | `src/vitrant/EditFrame.tsx` | The edit page shows the blocks alone | `{ kind: string \| undefined; template: string \| undefined; locale; route; properties; children? }` |
| `vitrant-root-layout` | `src/vitrant/RootLayout.tsx` | `<html lang><body>` | `{ language: string; children? }` |
| `vitrant-not-found` | `src/vitrant/NotFound.tsx` | Draws nothing | `{ language; address; place; sitePreview; framed; site? }` |
| `vitrant-preview-end` | `src/vitrant/PreviewEnd.tsx` | Draws nothing | `{ code: 'launch-closed' \| 'preview-ended'; address; site? }` |
| `vitrant-preview-pending` | `src/vitrant/PreviewPending.tsx` | An empty frame | None |

`vitrant-sources` is a ninth alias, for the sources file. It is optional, and `vitrant-next init` writes no file for it. See [Record sources](#record-sources).

When you add or remove one of the six files in `src/vitrant/` while `next dev` runs, restart it. The manifest still syncs. The terminal says `Restart "next dev" to update the page component for <file>.`

### The file tree of a finished project

This is the tree of the samples in this file.

```text
my-site/
  next.config.ts
  package.json
  tsconfig.json
  .gitignore
  pnpm-workspace.yaml
  Dockerfile
  public/_vitrant/examples/            palette images, <block type>.webp
  scripts/lint-manifest.ts
  src/
    proxy.ts
    instrumentation.ts
    app/
      [[...path]]/layout.tsx
      [[...path]]/page.tsx
      (tools)/layout.tsx
      (tools)/%5Fvitrant/edit/page.tsx
      (tools)/%5Fvitrant/harness/page.tsx
      (tools)/%5Fvitrant/live/[[...path]]/page.tsx
      (tools)/%5Fvitrant/preview/[entry]/page.tsx
      (tools)/%5Fvitrant/site-preview/[[...address]]/page.tsx
      admin/vitrant-not-found/[lang]/layout.tsx
      admin/vitrant-not-found/[lang]/page.tsx
      %5Fvitrant/[...vitrant]/route.ts
      sitemap.xml/route.ts
      robots.txt/route.ts
      error.tsx
      global-error.tsx
      globals.css
      favicon.ico
    sitemap/sitemap-files.ts
    vitrant/
      aliases.d.ts
      EntryPage.tsx
      EditFrame.tsx
      RootLayout.tsx
      NotFound.tsx
      PreviewEnd.tsx
      PreviewPending.tsx
      addresses.ts
      regions.ts
      site-values.ts
      words.ts
      generated/                   written by each build, not in git
    components/
      SiteFrame.tsx
      PreviewNotice.tsx
      SiteLink.tsx
      site-link.ts
      StructuredData.tsx
      SiteProviders.tsx
    blocks/
      <Name>.schema.ts + <Name>.tsx for each block
      values.ts anchors.ts base-path.ts switch-links.ts
    templates/
      Page.schema.ts Article.schema.ts seo-fields.ts
      SiteHeader.schema.ts Menu.schema.json SiteSettings.schema.ts
```

### What not to add

- Do not add `src/app/layout.tsx` or a `page.tsx` at the top of `app/`. The build stops.
- Do not add `middleware.ts`. `proxy.ts` is the only request hook.
- Do not add a route below `app/_vitrant` or `app/%5Fvitrant`. The integration owns every address below `/_vitrant/`.
- Do not use these paths for your own pages: `/_vitrant`, `/admin`, `/api`, `/.well-known`, `/_next`.
- Do not add a `paths` entry to `tsconfig.json` for the `vitrant-` aliases.
- Do not add `revalidate`, `dynamic`, or `fetchCache` segment options. Cache Components refuses them, and the integration chooses the cache life.
- Do not add a file `public/sitemap.xml` or `public/robots.txt` beside the route files.

## Environment variables

Read this when you configure CI, a server, or a local run.

Next fixes many values at build. The server reads some of them again at start. A value set at start wins where the column **Read at** says "build and start". The browser gets only `NEXT_PUBLIC_VITRANT_CONFIG`, which `withVitrant()` writes. It holds public values of some variables, such as the site id, the languages, the admin origins, the asset base, and the site address. It holds no secret.

| Name | Required | Default | Read at | Effect | Example |
| --- | --- | --- | --- | --- | --- |
| `VITRANT_API_URL` | In production | `http://127.0.0.1:4400` | build and start | The API address | `https://vitrant.example.com` |
| `VITRANT_SITE_ID` | No | `site` | build and start | The site. No effect in the mode `by-address` | `demo` |
| `VITRANT_SOURCE` | No | `api` | build and start | `api` or `snapshot` | `snapshot` |
| `VITRANT_SNAPSHOT_DIR` | No | `<root>/data/snapshots` | build and start | The snapshot store | `/data/snapshots` |
| `VITRANT_MANIFEST_TOKEN` | For the push and the dev sync | None | build | Secret. Sends the manifest. Never written into the build, never logged | `<token>` |
| `VITRANT_PUSH_MANIFEST` | No | `false` | build | `true` or `1` pushes after the build | `true` |
| `VITRANT_DEPLOYMENT_ID` | No | `local-<time>` | build | The id of this deployment | `3f2a9c1` |
| `VITRANT_ADMIN_ORIGINS` | When the admin has another origin than the API | Local admin ports and the API origin | build and start | Comma list of origins that can frame the edit page | `https://vitrant.example.com` |
| `VITRANT_ASSET_BASE_URL` | No | `<API address>/assets` | build | The base of image addresses. A value set here is fixed | `https://vitrant.example.com/assets` |
| `VITRANT_SITE_URL` | No | The site record | build and start | Wins over the admin in canonical links. Leave it out. Set it for a staging host, or for a build that cannot read the site | `https://staging.example.com` |
| `VITRANT_WEBHOOK_SECRET` | For the webhook | None | start | Secret that the admin shows when you add the webhook. Without it `/_vitrant/revalidate` answers 503. Fewer than 16 characters work, with a warning at start | `<secret>` |
| `VITRANT_EXTENSION_SECRET` | For record sources or form destinations | None | start | Secret that the admin shows when you connect the address `<your site>/_vitrant/extension`. Without it `/_vitrant/extension` answers 404 to every call, and the log names the variable once | `<secret>` |
| `VITRANT_TRUST_PROXY` | Behind a reverse proxy | `false` | start | `true` reads the forwarded visitor address, host, and protocol | `true` |
| `VITRANT_LOCALES` | For a build without the API | The site record | build | Comma list of languages. The build then reads nothing from the site record, so set `VITRANT_SITE_URL` too | `en,de` |
| `VITRANT_DEFAULT_LOCALE` | No | `en` with `VITRANT_LOCALES` | build | The default language | `en` |
| `VITRANT_LOCALE_PREFIX` | No | `non-default` with `VITRANT_LOCALES` | build | `always`, `never`, or `non-default` | `always` |
| `VITRANT_LOCALE_PARAMETER` | No | The site record | build | The language query parameter | `lang` |
| `VITRANT_FORMER_LOCALE_PARAMETER` | No | None | build and start | An old parameter that redirects | `language` |
| `VITRANT_COUNTRIES` | No | The site record | build | JSON list of countries | `[{"code":"at","languages":["de"],"defaultLanguage":"de"}]` |
| `VITRANT_COUNTRY` | For a country domain | None | build and start | The country of this deployment | `at` |
| `VITRANT_SITES` | No | Not set | build | `by-address` | `by-address` |
| `VITRANT_SITE_OVERRIDES` | No | None | build and start | JSON object of host to site, for `by-address` | `{"staging.example.com":"demo"}` |
| `VITRANT_INTERNAL_ORIGIN` | When an unknown address answers 503 | The listen address of Next, else `http://127.0.0.1:$PORT` | start | Where the server reaches itself for the 404 page | `http://127.0.0.1:3000` |
| `VITRANT_INTERNAL_SECRET` | No | A random value per process | start | Secret of that self-request. Set one for several processes behind one origin | `<secret>` |
| `VITRANT_TABLE_TTL_MS` | No | `30000` | start | How long the proxy keeps routes and redirects | `10000` |
| `VITRANT_ASSIGNMENT_SECRET` | For experiments | None | start | Secret, at least 16 characters. Signs the assignment cookie | `<secret>` |
| `VITRANT_ASSIGNMENT_SECRET_PREVIOUS` | No | None | start | The old secret during a rotation | `<secret>` |
| `VITRANT_ASSIGNMENT_CONSENT_COOKIE` | For experiments | None | start | The consent cookie. A visitor goes into a part only when it holds `yes`, `true`, `granted`, `accepted`, or `1`, in any case | `site_consent` |
| `VITRANT_COUNTRY_HEADER` | No | None | start | Header with the visitor country. Counts only with `VITRANT_TRUST_PROXY` | `x-visitor-country` |
| `VITRANT_SEGMENTS_HEADER` | No | None | start | Header with the visitor segments. Counts only with `VITRANT_TRUST_PROXY` | `x-visitor-segments` |
| `VITRANT_SIGNAL_MAPPING` | No | The standard sources | start | JSON that renames signal sources | `{"campaignSource":{"query":"src"}}` |
| `VITRANT_SCHEMA_LOAD_TIMEOUT_MS` | No | `180000` | build | How long the build waits for your schema files | `300000` |
| `NEXT_PUBLIC_VITRANT_CONFIG` | Written by `withVitrant()` | None | build | Public JSON of `VitrantPublicConfig`. Never set it | none |
| `VITRANT_BUILD_CONFIG` | Written by `withVitrant()` | None | build | Server rules of the build. Holds no secret. Never set it | none |

A local `.env.local` for development:

```dotenv
VITRANT_API_URL=http://127.0.0.1:4400
VITRANT_MANIFEST_TOKEN=
VITRANT_WEBHOOK_SECRET=
```

Next loads `.env.local` before it reads `next.config.ts`, so the build step sees these values.

A bad value stops the server at start with `[vitrant] <sentence>`. The sentence names the variable.

For your own browser variables, write `process.env['NEXT_PUBLIC_NAME']` with the name as a literal. Next replaces only a literal name in a client bundle.

## The page and the edit frame

Read this when you build the layout around the content, the preview notice, or the frame that the editor shows.

### Server and client components

| Import | In a server component | In a client component |
| --- | --- | --- |
| `@vitrant/react`: `VitrantSnapshotView`, `VitrantNodeList`, `VitrantSlot`, `VitrantRichText`, `VitrantTable`, and every plain function | Yes | Yes |
| `@vitrant/react`: `useVitrantEmbed`, `useVitrantSearch`, `useVitrantPublicConfig`, `useVitrantSiteConfig`, `VitrantConsentContext`, `VitrantEmbedProvidersContext` | No | Yes |
| `@vitrant/react/edit` | No | Yes |
| `@vitrant/react/next` | Yes | No. It runs Node code |

`EntryPage`, `RootLayout`, `NotFound`, and `PreviewEnd` are server components. `EditFrame` is a client component. A server component cannot pass a function to a client component. The adapter handles this for blocks. For your own components, pass data and not functions.

### EntryPage

`src/vitrant/EntryPage.tsx` has a default export that receives `VitrantPageProps`. It can be `async`.

| Prop | Type | Content |
| --- | --- | --- |
| `state` | `VitrantPageState` | The page to draw. See the next table |
| `address` | `string` | The path the visitor asked for, with the language prefix and the query where the page knows it |
| `experiments` | `Record<string, string>` or not set | The experiment parts of this visitor. Pass it to `vitrantPageFactsOf()` |
| `site` | `VitrantPublicConfig` or not set | Set only in the mode `by-address`. Use `site ?? vitrantPublicConfig()` |

| Field of `state` | Content |
| --- | --- |
| `status` | `'page'` or `'not-found'`. With `'not-found'`, `snapshot` is your 404 page |
| `snapshot` | The entry to draw: `kind`, `template`, `locale`, `path`, `properties`, `root` (the blocks), `links`, `assets` |
| `renderMode` | `'production'` for a visitor, `'preview'` for a draft. The edit page does not use `EntryPage` |
| `framed` | The request comes from a frame, such as the admin canvas |
| `sitePreview` | The page is part of a launch preview below `/_vitrant/site-preview` |
| `launch` | `{ name, changes }` inside a launch preview |
| `viewedAs` | A sentence that names the visitor the editor chose under **View as** |
| `draftIssues` | Why a draft cannot render. The page then shows the published content |
| `leaveAddress` | Where the leave link goes, when it differs from `address` |
| `head` | `{ title?, htmlAttrs, meta, link, script }`. The integration writes the metadata. You write `script` |
| `assetBaseUrl` | Pass it to `VitrantSnapshotView` |
| `languageVersions`, `countryVersions` | Published versions of this page: `{ locale, href }` and `{ country, locale, href }` |

Your page must do five things:

1. Draw the blocks with `VitrantSnapshotView` and the `registry` and `imageWidths` of `vitrant-blocks`.
2. Pass `renderMode`, `assetBaseUrl`, `route`, and `page` to it. `route` is `vitrantAddressOf(facts)(address)`.
3. Draw the preview notice when `vitrantPreviewStateOf()` says `isPreview`.
4. Write `state.head.script` (structured data).
5. Place a menu that is being previewed in its region. A menu is an entry too.

The full page, with a header menu, a footer menu, site settings, and the preview notice:

```tsx
import { type VitrantPageProps, VitrantSnapshotView, vitrantAddressOf, vitrantPageFactsOf, vitrantPreviewStateOf, vitrantPublicConfig, type EntrySnapshot } from '@vitrant/react'
import { vitrantMenusOf, vitrantSettingsOf } from '@vitrant/react/next'
import { imageWidths, registry } from 'vitrant-blocks'
import type { ReactNode } from 'react'
import PreviewNotice from '../components/PreviewNotice.tsx'
import SiteFrame from '../components/SiteFrame.tsx'
import StructuredData from '../components/StructuredData.tsx'
import { homeOf } from './addresses.ts'
import { FOOTER_MENU_KEY, HEADER_MENU_KEY, menuOf, placementOf, regionOf } from './regions.ts'
import { siteValuesOf } from './site-values.ts'
import { wordsOf } from './words.ts'

export default async function EntryPage({ state, address, experiments, site }: VitrantPageProps): Promise<ReactNode> {
  const config = site ?? vitrantPublicConfig()
  const { snapshot } = state
  const words = wordsOf(snapshot.locale)
  const facts = vitrantPageFactsOf(state, experiments, site)
  const route = vitrantAddressOf(facts)(address)
  const menus = await vitrantMenusOf(snapshot.locale, { sitePreview: state.sitePreview })
  const settings = await vitrantSettingsOf(snapshot.locale)
  const view = (entry: EntrySnapshot): ReactNode => (
    <VitrantSnapshotView
      snapshot={entry}
      registry={registry}
      imageWidths={imageWidths}
      renderMode={state.renderMode}
      assetBaseUrl={state.assetBaseUrl}
      route={route}
      page={facts}
    />
  )
  const menuView = (entry: EntrySnapshot | undefined): ReactNode => (entry === undefined || entry.root.length === 0 ? undefined : view(entry))
  const region = regionOf(snapshot)
  const placement = placementOf<ReactNode>(region, region === 'page' ? undefined : menuView(snapshot), {
    header: menuView(menuOf(menus, HEADER_MENU_KEY)),
    footer: menuView(menuOf(menus, FOOTER_MENU_KEY)),
  })
  const preview = vitrantPreviewStateOf(state, { path: address, ...(config.basePath === undefined ? {} : { basePath: config.basePath }) })
  return (
    <SiteFrame
      words={words}
      mode={state.renderMode}
      homeHref={`${site?.basePath ?? ''}${homeOf(config, facts, snapshot.locale).address}`}
      header={placement.header}
      footer={placement.footer}
      values={siteValuesOf(settings)}
      notice={<PreviewNotice preview={preview} status={state.status} words={words} />}
    >
      <StructuredData scripts={state.head.script} />
      {placement.body === 'content' ? view(snapshot) : null}
      {placement.body === 'note' ? <p>{words.menuPreview}</p> : null}
      {placement.body === 'menu' ? (
        <nav>
          <ul>{menuView(snapshot)}</ul>
        </nav>
      ) : null}
    </SiteFrame>
  )
}
```

The layout component that the page and the edit frame share. The header and the footer are `ul` lists, because menu blocks draw `li` elements.

**Example only.** The keys `primary` and `footer`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

Save as `src/components/SiteFrame.tsx`:

```tsx
import type { RenderMode } from '@vitrant/react'
import type { ReactNode } from 'react'
import type { SiteValues } from '../vitrant/site-values.ts'
import type { Words } from '../vitrant/words.ts'
import SiteLink from './SiteLink.tsx'

export interface SiteFrameProps {
  readonly words: Words
  readonly mode: RenderMode
  readonly homeHref: string
  readonly values?: SiteValues
  readonly header?: ReactNode
  readonly footer?: ReactNode
  readonly notice?: ReactNode
  readonly children?: ReactNode
}

export default function SiteFrame(props: SiteFrameProps): ReactNode {
  return (
    <>
      <a className="skip-link" href="#content">
        {props.words.skipLink}
      </a>
      {props.notice}
      <header>
        <SiteLink mode={props.mode} href={props.homeHref}>
          {props.values?.logoUrl === undefined ? null : <img src={props.values.logoUrl} alt="" className="logo" />}
          {props.words.home}
        </SiteLink>
        {props.header === undefined ? null : (
          <nav>
            <ul>{props.header}</ul>
          </nav>
        )}
      </header>
      <main id="content" className={props.mode === 'edit' ? 'editing' : undefined}>
        {props.children}
      </main>
      <footer>
        {props.footer === undefined ? null : <ul>{props.footer}</ul>}
        {props.values?.contact === undefined ? null : (
          <SiteLink mode={props.mode} href={props.values.contact.href}>
            {props.values.contact.label}
          </SiteLink>
        )}
        {props.values?.footerNote === undefined ? null : <p>{props.values.footerNote}</p>}
      </footer>
    </>
  )
}
```

Which region an entry fills. Save as `src/vitrant/regions.ts`:

```ts file=src/vitrant/regions.ts
import type { EntrySnapshot } from '@vitrant/react'

export const HEADER_MENU_KEY = 'primary'
export const FOOTER_MENU_KEY = 'footer'
export const HEADER_TEMPLATE = 'site-header'

export type Region = 'page' | 'header' | 'footer' | 'menu'
export type MenuSet = Readonly<Record<string, EntrySnapshot>>

export interface RegionSubject {
  readonly kind?: string | undefined
  readonly template?: string | undefined
  readonly properties: Readonly<Record<string, unknown>>
}

export type Body = 'content' | 'note' | 'menu'

export interface Placement<Part> {
  readonly header: Part | undefined
  readonly footer: Part | undefined
  readonly body: Body
}

/**
 * Tells which part of the site an entry fills. A page fills the content. A menu fills the header when its key is
 * `primary` or its template is the header template, and the footer when its key is `footer`. Any other menu stands alone.
 */
export function regionOf(subject: RegionSubject): Region {
  if (subject.kind !== 'menu') {
    return 'page'
  }
  const key = subject.properties['key']
  if (key === FOOTER_MENU_KEY) {
    return 'footer'
  }
  return key === HEADER_MENU_KEY || subject.template === HEADER_TEMPLATE ? 'header' : 'menu'
}

/**
 * Finds a menu by its key. A key that is named like a member of an object, such as `constructor`, finds nothing.
 */
export function menuOf(menus: MenuSet, key: string): EntrySnapshot | undefined {
  return Object.hasOwn(menus, key) ? menus[key] : undefined
}

/**
 * Decides what the header, the footer, and the content show. A menu that is opened alone fills its own region.
 */
export function placementOf<Part>(
  region: Region,
  own: Part,
  published: { readonly header: Part | undefined; readonly footer: Part | undefined },
): Placement<Part> {
  switch (region) {
    case 'header':
      return { header: own, footer: published.footer, body: 'note' }
    case 'footer':
      return { header: published.header, footer: own, body: 'note' }
    case 'menu':
      return { ...published, body: 'menu' }
    default:
      return { ...published, body: 'content' }
  }
}
```

Address helpers that respect the base path, the language, and a site preview:

```ts file=src/vitrant/addresses.ts
import { fromSitePreviewAddress, sitePathUrl, splitSiteAddress, type VitrantPublicConfig, vitrantAddressOf } from '@vitrant/react'

type AddressConfig = Pick<VitrantPublicConfig, 'defaultLocale' | 'localePrefix' | 'localeParameter' | 'countries' | 'country' | 'basePath'>
type Facts = Parameters<typeof vitrantAddressOf>[0]

/**
 * Returns the base path the site runs below, without a closing slash. A site at the root has an empty one.
 */
export function basePathOf(config: Pick<VitrantPublicConfig, 'basePath'>): string {
  return (config.basePath ?? '').replace(/\/+$/, '')
}

/**
 * Writes an address of the site as a link of this site: below the site preview inside a site preview, and below the
 * base path of the app. An address that is no path of the site, such as a whole URL or a fragment, stays as it is.
 */
export function siteHrefOf(config: Pick<VitrantPublicConfig, 'basePath'>, page: Facts, address: string): string {
  const written = vitrantAddressOf(page)(address)
  return written.startsWith('/') && !written.startsWith('//') ? `${basePathOf(config)}${written}` : written
}

export interface Home {
  readonly address: string
  readonly href: string
}

/**
 * Writes the address of the home page of a language. `address` is the address of the site, and `href` is the link of this
 * site: below the site preview inside one, and below the base path.
 */
export function homeOf(config: AddressConfig, page: Facts, locale: string): Home {
  const address = vitrantAddressOf(page)(sitePathUrl(config, locale, '/'))
  return { address, href: siteHrefOf(config, page, sitePathUrl(config, locale, '/')) }
}

/**
 * Writes an address of the live site. It never points into a site preview, because a reader whose preview ended has no
 * preview to stay in.
 */
export function liveHrefOf(config: Pick<VitrantPublicConfig, 'basePath'>, address: string): string {
  return siteHrefOf(config, undefined, address)
}

/**
 * Reads the language of an address of the site: the first segment, or the language parameter, as the site names it. An
 * address that names none belongs to the default language.
 */
export function localeOfAddress(config: AddressConfig & Pick<VitrantPublicConfig, 'locales'>, address: string): string {
  const [path = '', ...rest] = address.split('#', 1)[0]?.split('?') ?? []
  return splitSiteAddress(config, path, rest.join('?'), config.country).locale
}

export interface Place {
  readonly locale: string
  readonly page: { readonly sitePreview: boolean }
}

/**
 * Tells where a visitor is from the path of the browser: the language of the page, and whether the path lies below the site
 * preview. An error page uses it to write links that stay where the visitor is.
 */
export function placeOf(config: AddressConfig & Pick<VitrantPublicConfig, 'locales'>, pathname: string): Place {
  const inside = fromSitePreviewAddress(pathname)
  return { locale: localeOfAddress(config, inside ?? pathname), page: { sitePreview: inside !== undefined } }
}
```

The settings values that the frame shows:

Save as `src/vitrant/site-values.ts`:

```ts
import { vitrantSettingsAssetUrl, vitrantSettingsLink, hasText } from '@vitrant/react'

export interface SiteValues {
  readonly logoUrl?: string
  readonly contact?: { readonly href: string; readonly label: string }
  readonly footerNote?: string
}

export function siteValuesOf(settings: Parameters<typeof vitrantSettingsLink>[0]): SiteValues {
  const logoUrl = vitrantSettingsAssetUrl(settings, settings['logo'])
  const link = vitrantSettingsLink(settings, settings['contact'])
  const label = settings['contactLabel']
  const note = settings['footerNote']
  return {
    ...(logoUrl === undefined ? {} : { logoUrl }),
    ...(link === undefined || !hasText(label) ? {} : { contact: { href: link.href, label } }),
    ...(hasText(note) ? { footerNote: note } : {}),
  }
}
```

The words of your interface in each language. Content comes from Vitrant. Words that no editor changes live in code. They are the only place where your project lists languages. English (`en`) and German (`de`) below are examples: write one entry for each language of the site, as the site settings list them. A language without an entry reads the words of the default language of the site.

Save as `src/vitrant/words.ts`:

```ts
import { vitrantPublicConfig, languageOf, type SubmissionIssue } from '@vitrant/react'

const en = {
  preview: 'Preview',
  previewDraft: 'You see a draft. Visitors do not see it.',
  previewOf: (name: string) => `Preview of ${name}`,
  launchChangesPage: 'This launch changes this page.',
  launchKeepsPage: 'This launch does not change this page.',
  launchChangesAddress: 'This launch removes the page at this address.',
  launchNoPage: 'This address has no page.',
  viewedAs: (visitor: string) => `Shown as: ${visitor}`,
  leavePreview: 'Leave the preview',
  menuPreview: 'You edit a menu. The page content is not part of it.',
  skipLink: 'Skip to content',
  home: 'Home',
  notFoundTitle: 'Page not found',
  notFoundText: 'Nothing is at this address.',
  previewEndedTitle: 'This preview ended',
  previewEndedText: 'The preview link is no longer valid.',
  launchClosedText: 'The launch of this preview is over.',
  openLivePage: 'Open the live page',
  errorTitle: 'Something went wrong',
  retry: 'Try again',
  consentText: (provider: string) => `This content comes from ${provider}. It loads after you agree.`,
  consentButton: 'Load content',
  embedUnknown: 'This address cannot be shown.',
  form: 'Form',
  formPreview: 'A preview does not send the form.',
  send: 'Send',
  sending: 'Sending',
  thanks: 'Thank you.',
  formCheckFields: 'Some fields need attention.',
  formFailed: 'The message could not be sent. Try again in a moment.',
  formIssue: (code: SubmissionIssue['code'], max?: number): string =>
    ({
      required: 'Fill in this field.',
      'too-long': `Use ${max} characters or fewer.`,
      'invalid-email': 'Enter an email address.',
      'invalid-phone': 'Enter a phone number.',
      'invalid-option': 'Choose one of the options.',
    })[code],
  choose: 'Choose one',
  search: 'Search',
  searching: 'Searching',
  searchFailed: 'The search failed. Try again.',
  searchUnavailable: 'The search is not available.',
  listPending: 'The list fills when the page is published.',
  draft: 'Draft',
  soldOut: 'Sold out',
  download: 'Download',
  fieldWithoutName: 'This field has no Field name, so visitors do not see it.',
  cookieQuestion: 'May this site use cookies to test page variants and to load external content?',
  cookieYes: 'Yes',
  cookieNo: 'No',
}

const de: typeof en = {
  preview: 'Vorschau',
  previewDraft: 'Du siehst einen Entwurf. Besucher sehen ihn nicht.',
  previewOf: (name) => `Vorschau von ${name}`,
  launchChangesPage: 'Dieser Launch ändert diese Seite.',
  launchKeepsPage: 'Dieser Launch ändert diese Seite nicht.',
  launchChangesAddress: 'Dieser Launch entfernt die Seite an dieser Adresse.',
  launchNoPage: 'Diese Adresse hat keine Seite.',
  viewedAs: (visitor) => `Ansicht als: ${visitor}`,
  leavePreview: 'Vorschau verlassen',
  menuPreview: 'Du bearbeitest ein Menü. Der Seiteninhalt gehört nicht dazu.',
  skipLink: 'Zum Inhalt springen',
  home: 'Startseite',
  notFoundTitle: 'Seite nicht gefunden',
  notFoundText: 'An dieser Adresse ist nichts.',
  previewEndedTitle: 'Diese Vorschau ist beendet',
  previewEndedText: 'Der Vorschaulink ist nicht mehr gültig.',
  launchClosedText: 'Der Launch dieser Vorschau ist vorbei.',
  openLivePage: 'Live-Seite öffnen',
  errorTitle: 'Etwas ist schiefgelaufen',
  retry: 'Erneut versuchen',
  consentText: (provider) => `Dieser Inhalt kommt von ${provider}. Er lädt, wenn du zustimmst.`,
  consentButton: 'Inhalt laden',
  embedUnknown: 'Diese Adresse kann nicht angezeigt werden.',
  form: 'Formular',
  formPreview: 'Eine Vorschau sendet das Formular nicht.',
  send: 'Senden',
  sending: 'Wird gesendet',
  thanks: 'Danke.',
  formCheckFields: 'Bitte prüfe die markierten Felder.',
  formFailed: 'Die Nachricht konnte nicht gesendet werden. Versuche es gleich noch einmal.',
  formIssue: (code, max) =>
    ({
      required: 'Bitte fülle dieses Feld aus.',
      'too-long': `Höchstens ${max} Zeichen.`,
      'invalid-email': 'Bitte gib eine E-Mail-Adresse ein.',
      'invalid-phone': 'Bitte gib eine Telefonnummer ein.',
      'invalid-option': 'Bitte wähle eine der Optionen.',
    })[code],
  choose: 'Bitte wählen',
  search: 'Suchen',
  searching: 'Suche läuft',
  searchFailed: 'Die Suche ist fehlgeschlagen. Versuche es erneut.',
  searchUnavailable: 'Die Suche ist nicht verfügbar.',
  listPending: 'Die Liste füllt sich beim Veröffentlichen.',
  draft: 'Entwurf',
  soldOut: 'Ausverkauft',
  download: 'Herunterladen',
  fieldWithoutName: 'Dieses Feld hat keinen Feldnamen. Besucher sehen es nicht.',
  cookieQuestion: 'Darf diese Website Cookies setzen, um Seitenvarianten zu testen und externe Inhalte zu laden?',
  cookieYes: 'Ja',
  cookieNo: 'Nein',
}

const WORDS: Readonly<Record<string, typeof en>> = { en, de }

export type Words = typeof en

function entryOf(locale: string): Words | undefined {
  return Object.hasOwn(WORDS, languageOf(locale)) ? WORDS[languageOf(locale)] : undefined
}

export function wordsOf(locale: string, defaultLocale: string = vitrantPublicConfig().defaultLocale): Words {
  return entryOf(locale) ?? entryOf(defaultLocale) ?? en
}
```

- `vitrantPublicConfig().defaultLocale` is the default language of the site, from the build.
- The last `en` only keeps the types complete. Write words for the default language, so visitors never get it.
- In the mode `by-address`, the build knows no languages. Pass the default language of the site as the second argument where you have it, such as `site.defaultLocale` in `EntryPage`, and write words for every language of every site.

Structured data:

```tsx file=src/components/StructuredData.tsx
import type { ReactNode } from 'react'

export interface StructuredDataScript {
  readonly type: string
  readonly innerHTML: string
}

/**
 * Draws the JSON-LD scripts of a page. The text goes in raw, because React escapes it, and `structuredDataScript()` has
 * already written every less-than sign as an escape, so the text cannot end the element.
 */
export default function StructuredData(props: { readonly scripts: readonly StructuredDataScript[] }): ReactNode {
  return props.scripts.map((script, index) => (
    <script
      // biome-ignore lint/security/noDangerouslySetInnerHtml: JSON-LD needs raw text, and structuredDataScript() escapes every "<".
      dangerouslySetInnerHTML={{ __html: script.innerHTML }}
      // biome-ignore lint/suspicious/noArrayIndexKey: the list is fixed for one render and two scripts can carry the same text.
      key={index}
      type={script.type}
    />
  ))
}
```

### Links

Next can navigate in the browser. A preview must not, because the admin frame shows a draft only for a document request. Use one link component for every internal link.

```tsx file=src/components/SiteLink.tsx
'use client'

import type { RenderMode } from '@vitrant/react'
import Link from 'next/link'
import type { AnchorHTMLAttributes, ReactNode } from 'react'
import { siteHref } from '../blocks/base-path.ts'
import { leaveFrameNavigation, linkKindOf } from './site-link.ts'

export type SiteLinkProps = Omit<AnchorHTMLAttributes<HTMLAnchorElement>, 'href'> & {
  readonly href: string | undefined
  readonly mode: RenderMode
}

/**
 * Draws a link of the site: `next/link` for a published page, a plain anchor for every other mode and address, so a draft
 * stays in its frame.
 */
export default function SiteLink(props: SiteLinkProps): ReactNode {
  const { mode, href, children, ...anchor } = props
  if (href === undefined) {
    return <a {...anchor}>{children}</a>
  }
  return linkKindOf(mode, href) === 'client' ? (
    <Link href={href} onNavigate={(event) => leaveFrameNavigation(window, siteHref(href))(event)} {...anchor}>
      {children}
    </Link>
  ) : (
    <a href={siteHref(href)} {...anchor}>
      {children}
    </a>
  )
}
```

```ts file=src/components/site-link.ts
import { DEFAULT_ASSET_BASE_URL, isNeverContentPath, type RenderMode } from '@vitrant/react'

export type LinkKind = 'client' | 'plain'

const FRAMEWORK_PREFIXES: readonly string[] = ['/_next', '/__next', DEFAULT_ASSET_BASE_URL]

/**
 * Says whether an address is a page of this site that the app can render: a path, not a whole URL, and not below a prefix
 * of Vitrant, of Next, or of the asset route.
 */
export function isSiteAddress(href: string): boolean {
  return href.startsWith('/') && !href.startsWith('//') && !isNeverContentPath(href.split(/[?#]/, 1)[0] ?? '', FRAMEWORK_PREFIXES)
}

/**
 * Decides how a link is drawn. Only a published page links to a page of this site through the framework, so the visitor
 * navigates in the browser. A preview, the edit page, and an address of anything else stay plain anchors.
 */
export function linkKindOf(mode: RenderMode, href: string): LinkKind {
  return mode === 'production' && isSiteAddress(href) ? 'client' : 'plain'
}

export interface FrameWindow {
  readonly self: unknown
  readonly top: unknown
  readonly location: { assign(address: string): void }
}

/**
 * Says whether a window sits inside a frame, as the preview of the admin does.
 */
export function isFramed(win: Pick<FrameWindow, 'self' | 'top'>): boolean {
  return win.self !== win.top
}

/**
 * Gives the handler of a navigation by the framework link. Inside a frame it cancels the navigation in the browser and
 * loads the address as a document, because the frame shows a draft only for a document request.
 */
export function leaveFrameNavigation(win: FrameWindow, address: string): (event: { preventDefault(): void }) => void {
  return (event) => {
    if (isFramed(win)) {
      event.preventDefault()
      win.location.assign(address)
    }
  }
}
```

```ts file=src/blocks/base-path.ts
import { vitrantPublicConfig } from '@vitrant/react'

/**
 * Puts the base path in front of an address of the site. A whole URL, a fragment, and an address that has the base path
 * already stay as they are.
 */
export function withBasePath(href: string, basePath: string): string {
  const base = basePath.replace(/\/+$/, '')
  const isPath = href.startsWith('/') && !href.startsWith('//')
  const carriesBase = href === base || [`${base}/`, `${base}?`, `${base}#`].some((start) => href.startsWith(start))
  return base.length === 0 || !isPath || carriesBase ? href : `${base}${href}`
}

/**
 * Takes the base path off an address that carries it, so the framework link can write it once. Any other address stays.
 */
export function withoutBasePath(href: string, basePath: string): string {
  const base = basePath.replace(/\/+$/, '')
  const carriesBase = href === base || [`${base}/`, `${base}?`, `${base}#`].some((start) => href.startsWith(start))
  if (base.length === 0 || !carriesBase) {
    return href
  }
  const rest = href.slice(base.length)
  return rest.length === 0 || !rest.startsWith('/') ? `/${rest}` : rest
}

/**
 * Reads the base path the site runs below. A block that renders outside a build has no public configuration and no
 * base path.
 */
export function basePathOfSite(): string {
  try {
    return vitrantPublicConfig().basePath ?? ''
  } catch {
    return ''
  }
}

/**
 * Writes an address of the site as a link below the base path of the app.
 */
export function siteHref(href: string): string {
  return withBasePath(href, basePathOfSite())
}
```

- Always pass `mode={context.renderMode}`, or `state.renderMode` in the page.
- Never use `next/link` directly in a block, because a link in a preview then leaves the draft.

### The preview notice

A person who opens a preview link must see that the page is a draft and how to leave. `vitrantPreviewStateOf()` answers `isPreview` only for a draft outside the admin frame, so the canvas stays clean.

Save as `src/components/PreviewNotice.tsx`:

```tsx
import { type VitrantPreviewState, describeDraftIssues } from '@vitrant/react'
import type { ReactNode } from 'react'
import type { Words } from '../vitrant/words.ts'

export interface PreviewNoticeProps {
  readonly preview: VitrantPreviewState
  readonly status: 'page' | 'not-found'
  readonly words: Words
}

function launchSentence(preview: VitrantPreviewState, status: 'page' | 'not-found', words: Words): string | undefined {
  if (preview.launch === undefined) {
    return undefined
  }
  if (status === 'page') {
    return preview.launch.changes ? words.launchChangesPage : words.launchKeepsPage
  }
  return preview.launch.changes ? words.launchChangesAddress : words.launchNoPage
}

export default function PreviewNotice({ preview, status, words }: PreviewNoticeProps): ReactNode {
  if (!preview.isPreview) {
    return null
  }
  const sentence = launchSentence(preview, status, words)
  return (
    <aside className="preview-notice" aria-label={words.preview}>
      <p>{preview.launch === undefined ? words.previewDraft : words.previewOf(preview.launch.name)}</p>
      {sentence === undefined ? null : <p>{sentence}</p>}
      {preview.viewedAs === undefined ? null : <p>{words.viewedAs(preview.viewedAs)}</p>}
      {preview.issues.length === 0 ? null : <p>{describeDraftIssues(preview.issues)}</p>}
      <a href={preview.leaveUrl}>{words.leavePreview}</a>
    </aside>
  )
}
```

- `leaveUrl` is `/_vitrant/leave-preview` with the path to return to. It removes the preview cookie. Use a plain `a`, not `next/link`.
- Never hide the notice in CSS for small screens, because a draft then looks live.
- Always put the notice text in the same column as the page content, with the maximum width and the side padding of your page container, else the text starts at the screen edge. Only the background uses the full width.

### RootLayout

The integration has three root layouts: for the pages, for the 404 page, and for the tools. Each calls your `src/vitrant/RootLayout.tsx`. Import your global style sheet here. `language` is the language of the address on pages and the 404 answer, and the default language on tool pages.

```tsx
import type { ReactNode } from 'react'
import CookieBanner from '../components/CookieBanner.tsx'
import SiteProviders from '../components/SiteProviders.tsx'
import { wordsOf } from './words.ts'
import '../app/globals.css'

export interface RootLayoutProps {
  readonly language: string
  readonly children?: ReactNode
}

export default function RootLayout(props: RootLayoutProps): ReactNode {
  const words = wordsOf(props.language)
  return (
    <html lang={props.language}>
      <body>
        <SiteProviders>{props.children}</SiteProviders>
        <CookieBanner question={words.cookieQuestion} yes={words.cookieYes} no={words.cookieNo} />
      </body>
    </html>
  )
}
```

The consent store and `CookieBanner` are in [Rules about the visitor](#rules-about-the-visitor). Write them too, or leave their lines out of a site without experiments, and use `createSessionConsent()` of `@vitrant/react` in the providers.

The providers must be a client component. Save as `src/components/SiteProviders.tsx`:

```tsx
'use client'

import { VitrantConsentContext, VitrantEmbedProvidersContext, createEmbedProviderRegistry } from '@vitrant/react'
import { type ReactNode, useState } from 'react'
import { createLinkedConsent } from './consent.ts'

/**
 * Gives the embeds of the site their consent and their providers. The consent is the answer of the cookie banner, see
 * Rules about the visitor. The administrator chooses under Embeds which providers the site allows.
 */
export default function SiteProviders(props: { readonly children?: ReactNode }): ReactNode {
  const [consent] = useState(() => createLinkedConsent())
  const [providers] = useState(() => createEmbedProviderRegistry())
  return (
    <VitrantConsentContext.Provider value={consent}>
      <VitrantEmbedProvidersContext.Provider value={providers}>{props.children}</VitrantEmbedProvidersContext.Provider>
    </VitrantConsentContext.Provider>
  )
}
```

The samples need these rules in `src/app/globals.css`. They hold what a function needs and no look. When the user gave no design, ask the user before you write more styles, see [core/editing.md](core/editing.md#who-decides-the-look).

```text
.skip-link { position: absolute; left: -999rem; }
.skip-link:focus { position: static; }
.form-trap { position: absolute; left: -999rem; }
.preview-pending { min-height: 100vh; }
.embed iframe { width: 100%; height: 100%; border: 0; }
.hero-image { max-width: 100%; height: auto; }
.table-scroll { overflow-x: auto; }
```

### EditFrame

The edit page at `/_vitrant/edit` draws the blocks of the draft in the browser. `EditFrame` wraps them in the same header and footer as the page, so an editor sees the real layout. `children` is the live content that the editor changes.

| Prop | Content |
| --- | --- |
| `kind` | The entry kind: `page`, `data`, `menu`, `settings`, or not set |
| `template` | The template name, or not set |
| `locale` | The language of the draft |
| `route` | The address of the draft |
| `properties` | The draft properties of the entry, live |
| `children` | The edited blocks |

Save as `src/vitrant/EditFrame.tsx`:

```tsx
'use client'

import { VitrantSnapshotView, useVitrantPublicConfig, type EntrySnapshot } from '@vitrant/react'
import { useVitrantMenus, useVitrantSettings } from '@vitrant/react/edit'
import { imageWidths, registry } from 'vitrant-blocks'
import type { ReactNode } from 'react'
import SiteFrame from '../components/SiteFrame.tsx'
import { homeOf } from './addresses.ts'
import { FOOTER_MENU_KEY, HEADER_MENU_KEY, menuOf, placementOf, regionOf } from './regions.ts'
import { siteValuesOf } from './site-values.ts'
import { wordsOf } from './words.ts'

export interface EditFrameProps {
  readonly kind: string | undefined
  readonly template: string | undefined
  readonly locale: string
  readonly route: string
  readonly properties: Readonly<Record<string, unknown>>
  readonly children?: ReactNode
}

export default function EditFrame(props: EditFrameProps): ReactNode {
  const config = useVitrantPublicConfig()
  const menus = useVitrantMenus(props.locale) ?? {}
  const settings = useVitrantSettings(props.locale) ?? {}
  const words = wordsOf(props.locale)
  const menuView = (entry: EntrySnapshot | undefined): ReactNode =>
    entry === undefined || entry.root.length === 0 ? undefined : (
      <VitrantSnapshotView
        snapshot={entry}
        registry={registry}
        imageWidths={imageWidths}
        assetBaseUrl={config.assetBaseUrl}
        route={props.route}
      />
    )
  const placement = placementOf<ReactNode>(regionOf(props), props.children, {
    header: menuView(menuOf(menus, HEADER_MENU_KEY)),
    footer: menuView(menuOf(menus, FOOTER_MENU_KEY)),
  })
  return (
    <SiteFrame
      words={words}
      mode="edit"
      homeHref={homeOf(config, undefined, props.locale).address}
      header={placement.header}
      footer={placement.footer}
      values={siteValuesOf(settings)}
    >
      {placement.body === 'content' ? props.children : null}
      {placement.body === 'note' ? <p>{words.menuPreview}</p> : null}
      {placement.body === 'menu' ? (
        <nav>
          <ul>{props.children}</ul>
        </nav>
      ) : null}
    </SiteFrame>
  )
}
```

- `useVitrantMenus(locale)` gives the published menus. It answers `undefined` until they arrive.
- `useVitrantSettings(locale)` gives the draft values of the settings while an editor edits them, else the published values. It answers `undefined` until they arrive and `{}` on failure.
- Always keep `children` mounted in one place, because moving it ends an inline edit.
- Always make the frame and the page use the same elements and classes, because the editor must show what visitors get.
- The edit page sets `document.documentElement.lang` to the language of the draft.
- Always give `main` a minimum height of at least 240 px on the edit page only, for example `#content.editing { min-block-size: 240px; }`, because a live page with that height has an empty band above the footer. For an entry without blocks, the admin draws a box 180 px high, 24 px below your `header` element, and it covers your footer if `main` is lower.

### Pages that are not content

`NotFound` draws when no 404 entry exists for the address. The integration names the `place`:

| `place` | When | Status |
| --- | --- | --- |
| `answer` | A visitor asked for an unknown address | 404 |
| `site-preview` | An unknown address inside a launch preview | 404 |
| `entry-preview` | A preview of an entry that has no draft | 404 |
| `twin` | An unknown address in a framed request of the admin | 200 |

The component draws its own `<title>`. `address` is empty on the 404 answer. Never read headers to guess the place. Always give a way on: a link to the home page, and to the search results page when the site has search, see [core/editing.md](core/editing.md#look-and-layout).

Save as `src/vitrant/NotFound.tsx`:

```tsx
import { type VitrantPageFacts, type VitrantPublicConfig, vitrantAddressOf, vitrantPublicConfig, sitePathUrl, previewStateOf } from '@vitrant/react'
import type { ReactNode } from 'react'
import SiteFrame from '../components/SiteFrame.tsx'
import { homeOf } from './addresses.ts'
import { wordsOf } from './words.ts'

export interface NotFoundProps {
  readonly language: string
  readonly address: string
  readonly place: 'answer' | 'site-preview' | 'entry-preview' | 'twin'
  readonly sitePreview: boolean
  readonly framed: boolean
  readonly site?: VitrantPublicConfig
}

export default function NotFound(props: NotFoundProps): ReactNode {
  const config = props.site ?? vitrantPublicConfig()
  const words = wordsOf(props.language)
  const facts: VitrantPageFacts = {
    status: 'not-found',
    framed: props.framed,
    sitePreview: props.sitePreview,
    languageVersions: [],
    countryVersions: [],
  }
  const mode = props.place === 'answer' ? 'production' : 'preview'
  const home = `${props.site?.basePath ?? ''}${homeOf(config, facts, props.language).address}`
  const { mode: searchMode, resultsPath } = config.search
  const search =
    searchMode === 'off' || resultsPath === undefined
      ? undefined
      : `${props.site?.basePath ?? ''}${vitrantAddressOf(facts)(sitePathUrl(config, props.language, resultsPath))}`
  const preview = previewStateOf(
    { renderMode: mode, framed: props.framed, sitePreview: props.sitePreview, draftIssues: [] },
    { baseUrl: config.basePath ?? '/', path: props.address, insideFrame: false },
  )
  return (
    <SiteFrame words={words} mode={mode} homeHref={home}>
      <title>{words.notFoundTitle}</title>
      {preview.isPreview ? <a href={preview.leaveUrl}>{words.leavePreview}</a> : null}
      <h1>{words.notFoundTitle}</h1>
      <p>{words.notFoundText}</p>
      <a href={home}>{words.home}</a>
      {search === undefined ? null : <a href={search}>{words.search}</a>}
    </SiteFrame>
  )
}
```

`PreviewEnd` draws when a preview link no longer works. The proxy sets the status: 403 with `preview-ended`, 410 with `launch-closed`.

Save as `src/vitrant/PreviewEnd.tsx`:

```tsx
import { type VitrantPublicConfig, vitrantPublicConfig } from '@vitrant/react'
import type { ReactNode } from 'react'
import { liveHrefOf, localeOfAddress } from './addresses.ts'
import { wordsOf } from './words.ts'

export interface PreviewEndProps {
  readonly code: 'launch-closed' | 'preview-ended'
  readonly address: string
  readonly site?: VitrantPublicConfig
}

export default function PreviewEnd(props: PreviewEndProps): ReactNode {
  const config = props.site ?? vitrantPublicConfig()
  const words = wordsOf(localeOfAddress(config, props.address))
  return (
    <main>
      <title>{words.previewEndedTitle}</title>
      <h1>{words.previewEndedTitle}</h1>
      <p>{props.code === 'launch-closed' ? words.launchClosedText : words.previewEndedText}</p>
      <a href={liveHrefOf(config, props.address)}>{words.openLivePage}</a>
    </main>
  )
}
```

`PreviewPending` shows while a preview reads its draft. A preview page streams, and React shows the content about 300 ms after the first paint. Draw an empty frame of the page height, so the page does not jump.

Save as `src/vitrant/PreviewPending.tsx`:

```tsx
import type { ReactNode } from 'react'

export default function PreviewPending(): ReactNode {
  return <div className="preview-pending" aria-busy="true" />
}
```

Error boundaries of Next. They are client components:

Save as `src/app/error.tsx`:

```tsx
'use client'

import { vitrantPublicConfig } from '@vitrant/react'
import { usePathname } from 'next/navigation'
import { localeOfAddress } from '../vitrant/addresses.ts'
import { wordsOf } from '../vitrant/words.ts'

export default function ErrorBoundary(props: { readonly error: unknown; readonly reset: () => void }) {
  const words = wordsOf(localeOfAddress(vitrantPublicConfig(), usePathname()))
  return (
    <main>
      <h1>{words.errorTitle}</h1>
      <button type="button" onClick={props.reset}>
        {words.retry}
      </button>
    </main>
  )
}
```

Save as `src/app/global-error.tsx`:

```tsx
'use client'

import { vitrantPublicConfig } from '@vitrant/react'
import RootLayout from '../vitrant/RootLayout.tsx'
import { wordsOf } from '../vitrant/words.ts'

export default function GlobalError(props: { readonly error: unknown; readonly reset: () => void }) {
  const language = vitrantPublicConfig().defaultLocale
  const words = wordsOf(language)
  return (
    <RootLayout language={language}>
      <h1>{words.errorTitle}</h1>
      <button type="button" onClick={props.reset}>
        {words.retry}
      </button>
    </RootLayout>
  )
}
```

Check: open a page, then open the same page in the editor. The header, the footer, and the content look the same.

## Write a block

Read this when you add a block that editors can place.

A block is two files with the same base name in `src/blocks/`: `Name.schema.ts` and `Name.tsx`. The schema says which fields an editor fills. The component draws them. A schema without a component stops the build, and so does a schema with two. A template schema has no component.

[core/content-model.md](core/content-model.md#block-schemas) describes every key of a schema. This section shows how React draws each kind of value.

### The component

```ts
interface BlockProps {
  readonly node: ProjectedNode
  readonly context: BlockContext
}
```

The component is the default export. It receives nothing else.

- `node.props` holds the field values by field name. Each value is `unknown`. Check it before you use it.
- `node.slots` holds the child blocks by slot name.
- `node.type` is the block type.

| Member of `context` | Type | Content |
| --- | --- | --- |
| `siteId` | `string` | The site |
| `locale` | `string` | The language tag, such as `de` or `de-at` |
| `route` | `string` | The address of the page |
| `renderMode` | `'production' \| 'preview' \| 'edit'` | Where the block renders |
| `nodeId` | `string` | The id of the block in its entry |
| `occurrenceId` | `string` | The id of this placement. Use it for element ids and form names |
| `headings` | `{ nodeId, occurrenceId, anchor, level, text }[]` | The headings of the page, for anchors and a table of contents |
| `entry.properties` | `Record<string, unknown>` | The fields of the page: its title and more. In edit mode, the draft values |
| `experiments` | `Record<string, string>` | The experiment parts of this visitor |
| `assetUrl(ref, options?)` | `string` | The address of a file. `options.width` for an image width |
| `resolveLink(ref)` | `{ href, external, rel? }` or `undefined` | The address of a link field. `undefined` when the target is not published |

Value readers that the samples share. Save as `src/blocks/values.ts`:

```ts file=src/blocks/values.ts
import {
  type BlockContext,
  hasText,
  isLinkRef,
  isListingItem,
  isResolvedListing,
  type LinkRef,
  type ListingItem,
  type ResolvedLink,
  type ResolvedListing,
  type RichTextPlan,
  richTextPlanOf,
} from '@vitrant/react'

/**
 * Reads a field as text with content. An editor clears a field by writing an empty string, so that reads as missing.
 */
export function textOf(value: unknown): string | undefined {
  return hasText(value) ? value : undefined
}

/**
 * Says if a rich text has a run of text anywhere in it. A document with an empty paragraph has none, and an editor
 * who clears a field leaves exactly that behind.
 */
export function richTextHasText(value: unknown): boolean {
  const found = (items: RichTextPlan): boolean =>
    items.some((item) => (item.kind === 'text' ? item.text.trim().length > 0 : found(item.children)))
  return found(richTextPlanOf(value))
}

/**
 * Reads a field as a link reference, or as nothing when the value is no link.
 */
export function linkOf(value: unknown): LinkRef | undefined {
  return isLinkRef(value) ? value : undefined
}

/**
 * Reads a field as a listing that publish ran, or as nothing while the listing is not resolved.
 */
export function listingOf(value: unknown): ResolvedListing | undefined {
  return isResolvedListing(value) ? value : undefined
}

/**
 * Reads a reference field as the entry it was expanded into. A target that is not published and an unexpanded
 * reference both read as nothing.
 */
export function itemOf(value: unknown): ListingItem | undefined {
  return isListingItem(value) ? value : undefined
}

/**
 * Reads the title of a listed entry. An entry without a title reads as its id, so a card never shows an empty line.
 */
export function itemTitleOf(item: ListingItem): string {
  return textOf(item.properties['title']) ?? item.entryId
}

/**
 * Gives the attributes an anchor needs for a resolved link: an outside address opens with a safe `rel`.
 */
export function linkAttributesOf(link: ResolvedLink): { readonly href: string; readonly rel?: string } {
  if (!link.external) {
    return { href: link.href }
  }
  const rel = new Set(['noopener', ...(link.rel ?? [])])
  return { href: link.href, rel: [...rel].join(' ') }
}

/**
 * Turns an occurrence id into a text that is safe as the id of an element.
 */
export function domIdOf(occurrenceId: string, part?: string): string {
  const id = occurrenceId.replace(/[^A-Za-z0-9_-]/g, '-')
  return part === undefined ? id : `${id}-${part}`
}

/**
 * Reads the title of the page from the entry properties in the context. A page shows its published title, and the
 * editor shows the title of the draft, because the context gives each mode its own properties.
 */
export function pageTitleOf(context: Pick<BlockContext, 'entry'>): string | undefined {
  return textOf(context.entry.properties['title'])
}
```

```ts file=src/blocks/anchors.ts
import type { BlockContext } from '@vitrant/react'

/**
 * Finds the address of the heading this block draws: the anchor publish pinned for its placement. A block with
 * no heading in the list of the page has no address.
 */
export function anchorOf(context: Pick<BlockContext, 'headings' | 'occurrenceId'>): string | undefined {
  return context.headings.find((heading) => heading.occurrenceId === context.occurrenceId)?.anchor
}
```

### Field types and their values

| Field type | Value in `node.props` | Empty value | Draw it with |
| --- | --- | --- | --- |
| `text` | `string` | Missing or `''` | `textOf()` |
| `richtext` | A document object. In the block harness, a plain string | Missing, or a document with no text | `VitrantRichText`, which draws both |
| `number` | `number` | Missing | `Intl.NumberFormat` with `context.locale`. For money, see [Words, dates, and numbers](#words-dates-and-numbers) |
| `boolean` | `boolean` | Missing reads as `false` | A condition |
| `enum` | One of `options` | Missing | Map to a class or tag. Always handle an unknown value |
| `date` | ISO 8601 string. With `withTime: false`, `YYYY-MM-DD` | Missing | `Intl.DateTimeFormat` with `context.locale`. Use `timeZone: 'UTC'` for a day without a time, else see [Words, dates, and numbers](#words-dates-and-numbers) |
| `link` | `LinkRef` (internal, external, or asset) | Missing | `context.resolveLink()` |
| `asset` | `AssetRef` | Missing | `blockImageOf()` or `context.assetUrl()` |
| `repeater` | A list of records with the item fields | Missing or `[]` | Filter and map |
| `table` | A table value with columns and rows | Missing or no columns | `VitrantTable` |
| `reference` | The referenced entry (`ListingItem`) after publish | Missing when not published | `isListingItem()` |
| `query` | A resolved listing `{ query, items }` | Not resolved before the first publish | `isResolvedListing()` |
| `form-destination` | An id of a form destination | Missing | Never draw it |

[core/content-model.md](core/content-model.md#field-types) lists every option of each type. The event card below takes the currency of its price from a field, else from the country of the page. Never write a fixed currency into a block.

### A block with text, a link, and an image

```ts file=src/blocks/Hero.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'hero',
  label: 'Hero',
  description: 'The top of a page: a headline, a short intro, one button, and an image.',
  useWhen: 'Use it once at the top of a landing page. For running text further down, use Text.',
  synonyms: ['banner', 'masthead', 'teaser', 'opener'],
  schemaVersion: 2,
  category: 'layout',
  placeholder: 'Add a headline to show this hero.',
  titleField: 'headline',
  fields: {
    headline: {
      type: 'text',
      required: true,
      inline: true,
      max: 120,
      label: 'Headline',
      description: 'The first line a visitor reads. Keep it short.',
      example: 'Fix it once. Ride it for years.',
      semantics: { role: 'heading', level: 1 },
      searchable: { weight: 5 },
    },
    intro: {
      type: 'text',
      inline: true,
      multiline: true,
      max: 400,
      label: 'Intro',
      description: 'One or two sentences under the headline.',
      example: 'Repairs, service plans, and parts for every kind of bike.',
      semantics: { role: 'summary' },
      searchable: { weight: 2 },
    },
    action: {
      type: 'link',
      kinds: ['internal', 'external'],
      label: 'Button link',
      description: 'The page the button opens. Pick a section of the page to jump to it.',
      semantics: { role: 'primaryLink' },
    },
    actionLabel: {
      type: 'text',
      max: 40,
      label: 'Button label',
      description: 'The words on the button. Say what happens when a visitor clicks it.',
      example: 'Book a service',
    },
    image: {
      type: 'asset',
      accept: ['image'],
      label: 'Image',
      description: 'Shown next to the headline on wide screens. Set a focal point so the crop keeps the subject.',
      semantics: { role: 'media' },
    },
    imageAlt: {
      type: 'text',
      max: 200,
      label: 'Image description',
      description: 'Say what the image shows, for people who cannot see it. Leave it empty when the image is only decoration.',
      example: 'A mechanic adjusts the brakes of a green road bike.',
      semantics: { role: 'alt' },
    },
  },
  sections: [
    { key: 'words', label: 'Words', fields: ['headline', 'intro'] },
    { key: 'button', label: 'Button', fields: ['action', 'actionLabel'] },
    { key: 'picture', label: 'Picture', fields: ['image', 'imageAlt'] },
  ],
  breakpoints: [640, 1024, 1536, 2560],
}

export default schema
```

Save as `src/blocks/Hero.tsx`:

```tsx
import { annotatorOf, type BlockProps, blockImageOf, isEditMode } from '@vitrant/react'
import type { ReactNode } from 'react'
import SiteLink from '../components/SiteLink.tsx'
import { anchorOf } from './anchors.ts'
import { linkAttributesOf, linkOf, textOf } from './values.ts'

export default function Hero(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const editing = isEditMode(context)
  const headline = textOf(node.props['headline'])
  const intro = textOf(node.props['intro'])
  const actionLabel = textOf(node.props['actionLabel'])
  const action = linkOf(node.props['action'])
  const link = action === undefined ? undefined : context.resolveLink(action)
  const image = blockImageOf(props, node.props['image'], {
    alt: textOf(node.props['imageAlt']),
    sizes: '(min-width: 64rem) 40vw, 100vw',
    loading: 'eager',
  })
  if (!editing && headline === undefined && intro === undefined && link === undefined && image === undefined) {
    return null
  }
  return (
    <section className="hero" {...annotate()}>
      {headline === undefined && !editing ? null : (
        <h1 id={anchorOf(context)} {...annotate('headline')}>
          {headline}
        </h1>
      )}
      {intro === undefined && !editing ? null : <p {...annotate('intro')}>{intro}</p>}
      {link === undefined || actionLabel === undefined ? null : (
        <SiteLink mode={context.renderMode} className="hero-action" {...linkAttributesOf(link)}>
          {actionLabel}
        </SiteLink>
      )}
      {image === undefined ? null : (
        <img
          {...image.attributes}
          alt={image.attributes.alt}
          className="hero-image"
          style={image.focal === undefined ? undefined : { objectPosition: `${image.focal.x * 100}% ${image.focal.y * 100}%` }}
          {...annotate('image')}
        />
      )}
    </section>
  )
}
```

In your project, make `actionLabel` inline, because an editor sees it as the button text. Add `inline: true` to the field, and wrap the text of the link in a `span` with `{...annotate('actionLabel')}`. In edit mode, draw the link also while the text is empty.

### A block with a choice field

The heading level comes from an `enum`. The anchor comes from the page, so links to sections work.

```ts file=src/blocks/Heading.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'heading',
  label: 'Heading',
  description: 'A heading that starts a section of the page and gets an address you can link to.',
  useWhen: 'Use it to split a long page into sections. For the first line of a page, use Hero.',
  synonyms: ['subheading', 'section title', 'chapter'],
  schemaVersion: 2,
  category: 'text',
  placeholder: 'Write the heading.',
  titleField: 'text',
  fields: {
    text: {
      type: 'text',
      required: true,
      inline: true,
      max: 160,
      label: 'Heading text',
      description: 'The words of the heading.',
      example: 'What a service includes',
      semantics: { role: 'heading', levelField: 'level' },
      searchable: { weight: 3 },
    },
    level: {
      type: 'enum',
      options: ['2', '3', '4'],
      labels: { '2': 'Section', '3': 'Subsection', '4': 'Small heading' },
      default: '2',
      label: 'Size',
      description: 'Pick the size that fits where the heading sits. A subsection sits below a section.',
    },
  },
}

export default schema
```

Save as `src/blocks/Heading.tsx`:

```tsx
import { annotatorOf, type BlockProps, isEditMode } from '@vitrant/react'
import type { ReactNode } from 'react'
import { anchorOf } from './anchors.ts'
import { textOf } from './values.ts'

const TAGS = { '2': 'h2', '3': 'h3', '4': 'h4' } as const

export default function Heading(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const text = textOf(node.props['text'])
  const level = node.props['level']
  const Tag = level === '3' || level === '4' ? TAGS[level] : 'h2'
  if (text === undefined && !isEditMode(context)) {
    return null
  }
  return (
    <div {...annotate()}>
      <Tag id={anchorOf(context)} {...annotate('text')}>
        {text}
      </Tag>
    </div>
  )
}
```

### Numbers, dates, switches, lists, and file links

Save as `src/blocks/EventCard.schema.ts`:

```ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'event-card',
  label: 'Event',
  description: 'One event with its day, price, and facts.',
  useWhen: 'Use it to announce one event on a page.',
  schemaVersion: 1,
  category: 'text',
  placeholder: 'Write the name of the event.',
  titleField: 'name',
  fields: {
    name: {
      type: 'text',
      required: true,
      inline: true,
      max: 80,
      label: 'Name',
      description: 'The name of the event.',
      example: 'Open workshop day',
      semantics: { role: 'heading', level: 3 },
    },
    day: { type: 'date', withTime: false, label: 'Day', description: 'The day of the event.' },
    price: { type: 'number', min: 0, label: 'Price', description: 'Leave it empty for no price.', example: 12 },
    currency: {
      type: 'text',
      max: 3,
      pattern: '^[A-Z]{3}$',
      patternMessage: 'Write the three capital letters of the currency, such as CHF.',
      label: 'Currency',
      description: 'Leave it empty for the currency of the country of the page.',
      example: 'CHF',
    },
    soldOut: { type: 'boolean', default: false, label: 'Sold out', description: 'Shows the words "Sold out" on the card.' },
    look: {
      type: 'enum',
      options: ['plain', 'accent'],
      labels: { plain: 'Plain', accent: 'Accent colour' },
      default: 'plain',
      label: 'Look',
      description: 'Pick how the card stands out.',
    },
    facts: {
      type: 'repeater',
      itemLabel: 'term',
      addLabel: 'Add fact',
      max: 8,
      label: 'Facts',
      description: 'Short pairs, such as the place and the length.',
      fields: {
        term: { type: 'text', required: true, max: 40, label: 'Term', description: 'The name of the fact.', example: 'Place' },
        detail: { type: 'text', max: 120, label: 'Detail', description: 'The value of the fact.', example: 'Hall 2' },
      },
    },
    flyer: { type: 'link', kinds: ['asset'], label: 'Flyer', description: 'A file that visitors can download.' },
  },
}

export default schema
```

Save as `src/blocks/EventCard.tsx`:

```tsx
import { annotatorOf, type BlockProps, vitrantPublicConfig, currencyOfLocale, isEditMode, type RepeaterItem } from '@vitrant/react'
import type { ReactNode } from 'react'
import { wordsOf } from '../vitrant/words.ts'
import { linkAttributesOf, linkOf, textOf } from './values.ts'

function itemsOf(value: unknown): readonly RepeaterItem[] {
  return Array.isArray(value) ? value.filter((item): item is RepeaterItem => typeof item === 'object' && item !== null) : []
}

function dayOf(value: unknown, locale: string): { readonly iso: string; readonly text: string } | undefined {
  const iso = textOf(value)
  if (iso === undefined || Number.isNaN(Date.parse(iso))) {
    return undefined
  }
  return { iso, text: new Intl.DateTimeFormat(locale, { dateStyle: 'long', timeZone: 'UTC' }).format(new Date(iso)) }
}

function priceOf(value: number, typed: string | undefined, locale: string): string {
  const named = typed !== undefined && /^[A-Z]{3}$/.test(typed) ? typed : undefined
  const currency = named ?? currencyOfLocale(vitrantPublicConfig(), locale)
  const money = currency === undefined ? {} : { style: 'currency' as const, currency }
  return new Intl.NumberFormat(locale, money).format(value)
}

export default function EventCard(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const words = wordsOf(context.locale)
  const name = textOf(node.props['name'])
  if (name === undefined && !isEditMode(context)) {
    return null
  }
  const day = dayOf(node.props['day'], context.locale)
  const price = typeof node.props['price'] === 'number' ? node.props['price'] : undefined
  const facts = itemsOf(node.props['facts']).filter((item) => textOf(item['term']) !== undefined)
  const flyer = linkOf(node.props['flyer'])
  const file = flyer === undefined ? undefined : context.resolveLink(flyer)
  return (
    <article className={node.props['look'] === 'accent' ? 'event event-accent' : 'event'} {...annotate()}>
      <h3 {...annotate('name')}>{name}</h3>
      {day === undefined ? null : <time dateTime={day.iso}>{day.text}</time>}
      {price === undefined ? null : <p>{priceOf(price, textOf(node.props['currency']), context.locale)}</p>}
      {node.props['soldOut'] === true ? <p>{words.soldOut}</p> : null}
      {facts.length === 0 ? null : (
        <dl>
          {facts.map((item, index) => (
            <div key={index}>
              <dt>{textOf(item['term'])}</dt>
              <dd>{textOf(item['detail'])}</dd>
            </div>
          ))}
        </dl>
      )}
      {file === undefined ? null : <a {...linkAttributesOf(file)}>{words.download}</a>}
    </article>
  )
}
```

A repeater holds at most 50 items of at most 12 fields. An item field cannot be `repeater`, `richtext`, `query`, `reference`, `table`, or `form-destination`. `itemLabel` is the key of a text item field.

Rich text, tables, embeds, and forms are in [Render content](#render-content). Listings and references are in [Templates, menus, settings, and collections](#templates-menus-settings-and-collections).

### Inline fields and annotations

An inline field is a field that an editor types into on the page. Set `inline: true` on each `text` or `richtext` field that the page shows as the text of an element. Keep a value of an attribute, a value that code reads, and a field of a template in the panel. Then mark two elements:

| Helper | Signature | Put it on |
| --- | --- | --- |
| `annotatorOf(props)` | `(field?: string) => AnnotationAttributes` | `annotate()` on the root element of the block. `annotate('field')` on the element that holds the text of that field, and `annotate('image')` on the element that shows an image field, see [Images](#images) |
| `slotAnnotatorOf(props)` | `(slot: string) => AnnotationAttributes` | Your own element that contains a slot |

Outside edit mode both give `{}`, so a visitor gets no `data-vitrant-` attribute.

- Always give the whole text content of the element to one field, because the editor reads the text of that element back. Put labels and icons in other elements.
- Always keep the element of an inline field stable. A changed `key` or a conditional wrapper ends the inline edit.
- In edit mode, never put an inline field inside a `<button>` or a `<summary>`, because a typed space presses it, see [core/editing.md](core/editing.md#the-element-of-an-inline-field).
- Add the CSS of [Empty fields](core/editing.md#empty-fields) to your global stylesheet, because the editor sets `display: inline-block` on an empty field, also on a heading or a table cell.
- Always draw the element in edit mode also when the field is empty, because the editor clicks into it.
- Never format, truncate, or change the case of an inline value in JavaScript, because the editor would save the changed text. Use CSS.
- Never draw one field twice with `annotate('field')`.
- A single-line field takes no line break. A `multiline` field does. Use `white-space: pre-line` in CSS to show the breaks.

[core/editing.md](core/editing.md#inline-editing) has the full rules.

### Slots

A slot is a place in a block that holds child blocks. The schema declares it under `slots`. [core/content-model.md](core/content-model.md#slots) lists its keys.

```ts
type VitrantSlotProps = BlockProps & { readonly name: string; readonly annotated?: boolean }
```

| Case | Write |
| --- | --- |
| The adapter can add the container | `<VitrantSlot {...props} name="items" />`. In edit mode it adds a `div` with the slot annotation. In production it adds nothing |
| Your element is the container (`ul`, a grid) | `<ul {...slotAnnotatorOf(props)('items')}><VitrantSlot {...props} name="items" annotated /></ul>` |

Use the second form for lists and grids. A `div` between a grid and its items breaks the layout in the editor only.

A repeatable slot holds many items of one type: set `itemType`, `defaultItem`, `addLabel`, `min`, and `max`. The item block sets `internal: true`, so the palette does not offer it alone. A slot that must take several block types uses `allow` in place of `itemType`. The form block below is an example: its slot `fields` allows the field blocks.

- When `node.slots?.['items']` is empty, draw no list for a visitor. Draw the container in edit mode, so an editor can add the first item.
- Always give the empty container a width where its width comes from its content, such as in a flex row. The editor gives an empty slot element `display: block` and a minimum height of 40 px, and no width. A slot of width zero takes no click and no drop. Set it on your own class, such as `.language-list:empty { min-inline-size: 8rem; }`.
- Never reorder, filter, or slice the children of a slot, because the editor then shows an order that the content does not have.

### Server blocks and client blocks

A block is a server component unless the first statement of its own file is `'use client'`.

| The block needs | Make it |
| --- | --- |
| Only its props | A server block. It ships no JavaScript |
| State, an effect, an event handler, or a hook | A client block |

- Always put `'use client'` in the block file. A file that only re-exports a client component stops the build.
- Never make a block `async`, because the edit page runs every block as a client component.
- A server block calls `annotatorOf()`, `vitrantPageOf()`, and the other plain functions. It cannot call a hook.
- A client block can hold server blocks in a slot. A server block can hold client blocks.
- A client block gets the link table of the page in its payload. Keep blocks that need no state as server blocks.

### Entry properties

`context.entry.properties` holds the fields of the page template. Use it when a block repeats a value of the page, such as the title as an accessible name or a date under a heading. Read it, never store it. In edit mode the values follow the draft.

### Render mode

Use `isEditMode(context)` of `@vitrant/react` to draw empty elements and placeholders for the editor.

| `renderMode` | Audience | What a block does |
| --- | --- | --- |
| `production` | Visitors | Full behaviour |
| `preview` | A person who looks at a draft | Looks like production. Sends no form, counts no view |
| `edit` | The editor on the canvas | Draws empty fields, opens closed panels, does not navigate, does not send |

- Always open menus, tabs, accordions, and disclosure panels in edit mode, or give the editor a way to open them, because a hidden block cannot be clicked.
- Never autoplay or animate away content in edit mode.

### Unknown, hidden, and failed blocks

| Case | A visitor gets | The editor gets |
| --- | --- | --- |
| A block that an editor hid | Nothing | The block, marked hidden |
| A type your build does not have | Nothing | `Unknown block type "<type>"` |
| A block that throws | Nothing. Its neighbours render | `Block "<type>" failed to render.` |
| A reference that cannot resolve | Nothing | `Reference could not be resolved (<reason>).` |

A block that throws on a prerendered page stops `next build`. Next names the page. Fix the block: check each value before you use it, because old content and drafts can miss fields.

### Rules for a good block

- Always set `label`, `description`, `useWhen`, and `placeholder` in the schema, and a `label` and `description` on each field, because editors read them in the admin.
- Always handle the missing value of each field, also of a required one, because a draft can be incomplete.
- Always make ids from `context.occurrenceId`, because one block can appear twice on a page.
- Never fetch content in a block. Content comes in `node.props`.
- Never use `window` or `document` during render, because the server renders first.
- Never use `Math.random()` or the current time in markup, because the server and the browser must agree.
- A short block between other blocks, such as a table row or a menu link, gets the toolbar of the editor inside it, over its text. In edit mode, give it at least 48 px of space above the text with a class of your own. See [core/editing.md](core/editing.md#the-toolbar-of-a-short-block).

### Try a block alone

Open `http://localhost:3000/_vitrant/harness?block=hero` in dev. It shows the block with sample values and an edit session. Add `&capture` to show the block alone. Internal blocks are not in the list.

The harness gives a `richtext` field its example as a plain string, not as a document. `VitrantRichText` and `richTextHasText()` take both. A block that tests the value with `isRichTextDocument()` draws nothing here.

A production build serves `/_vitrant/harness` too, as long as the file `src/app/(tools)/%5Fvitrant/harness/page.tsx` exists. `vitrant-next init` writes that file. The page shows your block schemas with sample values and reads no content. When a production site must not have the page, delete the file and set `harness: false`, else `next dev` asks for the file.

The palette of the editor shows an image of each block. Put `public/_vitrant/examples/<type>.webp` or `<type>.png` for each block type, then build. In a type with `/`, write `__`. A schema can name its own image with `example`. [core/content-model.md](core/content-model.md#guidance-and-example-images) gives the guidance.

## Render content

Read this when a block draws rich text, a table, an image, an embed, a form, or a link.

[core/delivery.md](core/delivery.md#rendering-helpers) gives the value shapes. This section gives the React names.

### Rich text

```ts
function VitrantRichText(props: { value: unknown; components?: RichTextComponents }): ReactNode
```

It draws the document with no element around it, in a server or client component. A plain string draws as paragraphs. Any other value that is no document draws nothing.

```ts file=src/blocks/TextBlock.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'text',
  label: 'Text',
  description: 'Running text with paragraphs, lists, quotes, and links.',
  useWhen: 'Use it for any text longer than a line. For a short intro at the top of a page, use Hero.',
  synonyms: ['paragraph', 'copy', 'body', 'article text'],
  schemaVersion: 1,
  category: 'text',
  placeholder: 'Write some text.',
  fields: {
    body: {
      type: 'richtext',
      required: true,
      inline: true,
      nodes: ['paragraph', 'hardBreak', 'bulletList', 'orderedList', 'listItem', 'blockquote'],
      marks: ['bold', 'italic', 'code', 'link'],
      label: 'Body text',
      description: 'Press Enter for a new paragraph. Select words to add a link or a style.',
      example: 'Every bike gets a free safety check before it leaves the workshop.',
      semantics: { role: 'body' },
    },
  },
}

export default schema
```

Save as `src/blocks/TextBlock.tsx`:

```tsx
import { annotatorOf, type BlockProps, VitrantRichText, DEFAULT_RICH_TEXT_COMPONENTS, type RichTextComponents, type RichTextElementProps, type BlockContext, isEditMode } from '@vitrant/react'
import type { ReactNode } from 'react'
import SiteLink from '../components/SiteLink.tsx'
import { richTextHasText } from './values.ts'

function componentsOf(mode: BlockContext['renderMode']): RichTextComponents {
  return {
    ...DEFAULT_RICH_TEXT_COMPONENTS,
    marks: {
      ...DEFAULT_RICH_TEXT_COMPONENTS.marks,
      link: ({ href, children }: RichTextElementProps) => (
        <SiteLink mode={mode} href={href}>
          {children}
        </SiteLink>
      ),
    },
  }
}

export default function TextBlock(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const body = node.props['body']
  if (!richTextHasText(body) && !isEditMode(context)) {
    return null
  }
  return (
    <div className="prose" {...annotate()}>
      <div {...annotate('body')}>
        <VitrantRichText value={body} components={componentsOf(context.renderMode)} />
      </div>
    </div>
  )
}
```

| `components` key | Names | Default element |
| --- | --- | --- |
| `nodes` | `paragraph`, `bulletList`, `orderedList`, `listItem`, `blockquote`, `hardBreak`, `heading` | `p`, `ul`, `ol`, `li`, `blockquote`, `br`, and `h1` to `h6` by level |
| `marks` | `bold`, `italic`, `underline`, `strike`, `code`, `link` | `strong`, `em`, `u`, `s`, `code`, `a` |

An entry is a tag name or a component that receives `{ children?, level?, href? }`. A tag gets `href` only for a link.

- Always spread `DEFAULT_RICH_TEXT_COMPONENTS` when you change one entry, because your map replaces the whole default. A type that your map lacks draws its text without an element.
- Never use `dangerouslySetInnerHTML` for Vitrant values. `VitrantRichText` escapes text and drops unsafe link addresses.
- Put a wrapper element with `annotate('body')` around it for inline editing.
- Name in the schema (`nodes`, `marks`) only what your styles cover.

### Tables

Cells of a `table` field are never typed on the canvas. The editor fills them in the panel, or pastes them from a spreadsheet. When a task needs cells that are typed on the page, build a table block with a slot of row blocks on a `tbody` (`{...slotAnnotatorOf(props)('rows')}` and `VitrantSlot` with `annotated`), and a row block with a `tr` root and one inline `text` field in each `td`. Your code then fixes the columns. The toolbar of a selected row can cover a cell, see [core/editing.md](core/editing.md#the-toolbar-of-a-short-block).

A field of type `table` holds a caption, columns, and rows.

```ts
function VitrantTable(props: { value: unknown; components?: TableComponents }): ReactNode
```

```ts file=src/blocks/TableBlock.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'table',
  label: 'Table',
  description: 'Rows and columns of short facts, such as prices or opening hours.',
  useWhen: 'Use it when a visitor compares values side by side. For a plain list, use Text.',
  synonyms: ['grid', 'price list', 'spreadsheet', 'schedule'],
  schemaVersion: 1,
  category: 'text',
  placeholder: 'Add columns and rows to show this table.',
  titleField: 'title',
  fields: {
    title: {
      type: 'text',
      inline: true,
      max: 120,
      label: 'Title',
      description: 'Shown above the table. Leave it empty for a table without a title.',
      example: 'Service prices',
      semantics: { role: 'heading', level: 3 },
    },
    table: {
      type: 'table',
      required: true,
      label: 'Table',
      description: 'Add the columns first, then the rows. A cell takes text and links.',
    },
  },
}

export default schema
```

Save as `src/blocks/TableBlock.tsx`:

```tsx
import { annotatorOf, type BlockProps, VitrantTable, isEditMode, isTableValue } from '@vitrant/react'
import type { ReactNode } from 'react'
import { textOf } from './values.ts'

export default function TableBlock(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const editing = isEditMode(context)
  const title = textOf(node.props['title'])
  const table = node.props['table']
  const filled = isTableValue(table) && table.columns.length > 0
  if (!filled && !editing) {
    return null
  }
  return (
    <section {...annotate()}>
      {title === undefined && !editing ? null : <h3 {...annotate('title')}>{title}</h3>}
      {isTableValue(table) ? (
        <figure className="table-figure">
          {textOf(table.caption) === undefined ? null : <figcaption>{table.caption}</figcaption>}
          <div className="table-scroll" tabIndex={0}>
            <VitrantTable value={{ columns: table.columns, rows: table.rows }} />
          </div>
        </figure>
      ) : null}
    </section>
  )
}
```

| `components` key | Draws | Props of a component |
| --- | --- | --- |
| `table`, `caption`, `head`, `body`, `row` | The table parts | `{ children? }` |
| `headerCell` | A column header | `{ children?, column, align, scope: 'col' }` |
| `cell` | A body cell | `{ children?, column, align }` |
| `richText` | The text in cells | A `RichTextComponents` map |

A value that is no table draws nothing. Add `customFieldValues: { [TABLE_FIELD_TYPE]: () => tableValueJsonSchema() }` to the options of `withVitrant()` when a block has a table. The sample draws the caption outside the box that scrolls, as [core/editing.md](core/editing.md#wide-tables) says.

### Images

```ts
function blockImageOf(props: BlockProps, reference: unknown, options?: VitrantImageOptions): VitrantImage | undefined
```

It gives `{ reference, attributes, placeholder?, focal? }`. `attributes` is `src`, `srcSet`, `sizes`, `alt`, `width?`, `height?`, `loading`, and `decoding`, ready to spread on `img`. The Hero block in [Write a block](#write-a-block) uses it. `sizes` describes the layout of the sample. Do not copy the value: give the real width of the image in your layout.

| Option | Type | Default | Effect |
| --- | --- | --- | --- |
| `widths` | `number[]` | The `breakpoints` of the block, else the default widths | The candidates of `srcSet` |
| `sizes` | `string` | `100vw` | The `sizes` attribute |
| `format` | `'auto' \| 'jpeg' \| 'webp' \| 'avif' \| 'png'` | The server negotiates | Forces a format |
| `alt` | `string` | The reference, then the media library, then empty | The alt text |
| `loading` | `'lazy' \| 'eager'` | `'lazy'` | The `loading` attribute |

- Always spread `annotate('image')`, with the key of the field, on the element that shows the field: the `img`, a `picture`, or a `video`. It makes the picture selectable on the canvas, and it lets the **Edit photo** dialog show the picture in the frame that the page draws it in, with the `object-fit` and `object-position` of the element. For a CSS background, put it on the element that paints it, and the dialog assumes `cover` and uses the focal point. It exists only in edit mode, so production markup stays clean.
- Mark only an image field of the block itself. Never mark the picture of another entry, such as the cover of an article in a list.
- When the block draws a placeholder for an empty image field in edit mode, put `annotate('image')` on the placeholder.
- Always use a plain `img`. Do not use `next/image`: the asset address carries a signature, and a changed query answers 401.
- Always keep `alt={image.attributes.alt}`, also when it is empty, because empty means decorative.
- Pass `width` and `height` through, so the page does not move when the image loads.
- Use `loading: 'eager'` only for the first large image.
- Use `focal` as `object-position` when your layout crops.
- The API serves only allowed widths. [core/delivery.md](core/delivery.md#rendering-helpers) lists them. Declare other widths in `breakpoints` of the block schema.
- For a reference outside a block, use `vitrantImageOf(environment, reference, options?, blockType?)` with `snapshotEnvironmentOf()`.

For a file that is not an image, use a `link` field with `kinds: ['asset']` and `context.resolveLink()`, or `context.assetUrl(reference)` for an asset field.

### Links

A `link` field holds a reference, not an address. `context.resolveLink(reference)` gives `{ href, external, rel? }`, or `undefined` when the target is not published or the address is not safe.

- Draw no link when it gives `undefined`. The menu block draws the words alone.
- For an external link, add `rel="noopener"` and the `rel` values of the answer. `linkAttributesOf()` in `values.ts` does this.
- The `href` of an internal link already carries the language prefix, and the preview prefix inside a launch preview. Do not add them.
- With a Next `basePath`, a plain `a` must carry it and `next/link` must not. `SiteLink` handles both. For a plain `a` of a search hit, use `anchorHrefOf()`.

### Embeds and consent

An embed is a frame of another site. It loads after the visitor agrees.

```ts
function useVitrantEmbed(address: unknown, options?: { title?: string; loading?: 'lazy' | 'eager' }): VitrantEmbed
```

| Member of the answer | Content |
| --- | --- |
| `state` | `'unknown'` (no provider matches), `'consent'`, or `'granted'` |
| `provider`, `label` | The provider key and its name |
| `aspect` | `[width, height]` |
| `frame` | Only when granted: `src`, `title`, `loading`, `allow?`, `allowFullScreen`, `referrerPolicy`, `sandbox`. Spread it on `iframe` |
| `grant()` | Asks for consent |

```ts file=src/blocks/EmbedBlock.schema.ts
import { type BlockSchema, EMBED_URL_VALIDATOR } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'embed',
  label: 'Embed',
  description: 'A video or a map from another site. It loads after the visitor agrees.',
  useWhen: 'Use it for a video or a map. For a picture, upload it to the media library.',
  synonyms: ['video', 'map', 'iframe', 'youtube'],
  schemaVersion: 1,
  category: 'media',
  placeholder: 'Paste the address of a video or a map.',
  titleField: 'title',
  fields: {
    url: {
      type: 'text',
      required: true,
      max: 500,
      validators: [EMBED_URL_VALIDATOR],
      label: 'Address',
      description: 'The page address of a video or a map. Copy it from the address bar of your browser.',
      example: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
    },
    title: {
      type: 'text',
      max: 120,
      label: 'Frame title',
      description: 'Names the frame for people who use a screen reader.',
      example: 'How to true a wheel',
      semantics: { role: 'none' },
    },
    caption: {
      type: 'text',
      inline: true,
      max: 200,
      label: 'Caption',
      description: 'Shown under the frame. Leave it empty for no caption.',
      example: 'A wheel in the truing stand.',
      semantics: { role: 'caption' },
    },
  },
}

export default schema
```

Save as `src/blocks/EmbedBlock.tsx`:

```tsx
'use client'

import { annotatorOf, type BlockProps, useVitrantEmbed, isEditMode } from '@vitrant/react'
import type { ReactNode } from 'react'
import { wordsOf } from '../vitrant/words.ts'
import { textOf } from './values.ts'

export default function EmbedBlock(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const words = wordsOf(context.locale)
  const embed = useVitrantEmbed(node.props['url'], { title: textOf(node.props['title']) })
  const caption = textOf(node.props['caption'])
  const editing = isEditMode(context)
  if (embed.state === 'unknown' && !editing) {
    return null
  }
  const [width, height] = embed.aspect ?? [16, 9]
  return (
    <figure {...annotate()}>
      <div className="embed" style={{ aspectRatio: `${width} / ${height}` }}>
        {embed.frame !== undefined ? (
          <iframe {...embed.frame} />
        ) : embed.state === 'consent' ? (
          <div>
            <p>{words.consentText(embed.label ?? '')}</p>
            <button type="button" onClick={() => void embed.grant()}>
              {words.consentButton}
            </button>
          </div>
        ) : (
          <p>{words.embedUnknown}</p>
        )}
      </div>
      {caption === undefined && !editing ? null : <figcaption {...annotate('caption')}>{caption}</figcaption>}
    </figure>
  )
}
```

Consent and providers come from two React contexts. Without them, consent lasts for the browser session and the built-in providers apply: `youtube`, `vimeo`, `google-maps`, `openstreetmap`, `codepen`, `spotify`. All of them need consent.

This consent covers embeds only, and experiments do not read it. To connect your cookie banner or consent tool, pass your own `VitrantConsentHook` to `VitrantConsentContext`, as `SiteProviders` does:

```ts
interface VitrantConsentHook {
  granted(provider: string): boolean
  request(provider: string): Promise<boolean>
  subscribe(listener: () => void): () => void
}
```

- The administrator chooses the providers of the site under **Embeds**. Keep all built-in providers in the frontend.
- `requires.embedProviders` is a hard need: a site that does not allow one of these providers refuses your manifest. Leave it out.
- Never write your own `iframe` from a Vitrant text value. Only `frame` is checked.
- Reserve the space with `aspect`, so the page does not move.
- A server render never shows a frame that needs consent.

### Forms

Build a form from field blocks. A field block has one field of the type `form-input`, and it draws one input. The `form` block takes these blocks in its slot `fields`. It can also take a text block, or a row block that holds field blocks. Read the value of a field with `useVitrantFormInput(node, key)`. Read the published field order with `formDefinitionOf(node)`. The old block `form-field` still works, but never use it for a new form. The rules of the value are in [core/content-model.md](core/content-model.md#typed-form-inputs).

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

```ts file=src/blocks/FormEmail.schema.ts
import type { BlockSchema } from '@vitrant/react'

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

Save as `src/blocks/FormEmail.tsx`:

```tsx
import { annotatorOf, type BlockProps, formInputAttributes, isEditMode, useVitrantFormInput } from '@vitrant/react'
import type { ReactNode } from 'react'
import { domIdOf } from './values.ts'

export default function FormEmail(props: BlockProps): ReactNode {
  const answer = useVitrantFormInput(props.node, 'answer')
  const annotate = annotatorOf(props)
  if (answer === undefined) {
    return isEditMode(props.context) ? <p {...annotate()}>Visitors do not see this field. Its settings are not complete.</p> : null
  }
  const id = domIdOf(props.context.occurrenceId, 'control')
  const { autocomplete, ...attributes } = formInputAttributes(answer, id)
  return (
    <div {...annotate()}>
      <label htmlFor={id}>{answer.label}</label>
      <input {...attributes} autoComplete={autocomplete} placeholder={answer.placeholder} />
    </div>
  )
}
```

`useVitrantFormInput(node, key)` is a plain function, not a React hook. It calls no hook, so a server block can call it, and you can call it inside a condition. It returns `undefined` when the stored value is not complete, or when an earlier field of the form has the same name. Draw nothing for a visitor then, and a notice in edit mode. Otherwise the value has `input`, `name`, `label`, `required`, and, when set, `help`, `placeholder`, `autocomplete`, and `choices`. `formInputAttributes(answer, id, invalid)` gives `id`, `name`, `required`, `type`, `autocomplete`, `aria-invalid`, and `aria-describedby` for an `input`. It adds no class and no style. In JSX, pass `autocomplete` as `autoComplete`. `formInputProblems(value)` lists what is wrong with a stored value. Each problem has a `message`, and a `setting` when one setting caused it. Use it to name the setting in the notice of edit mode.

Draw each input type as follows.

| `answer.input` | Draw |
| --- | --- |
| `text`, `email`, `tel` | An `input`. `formInputAttributes` sets its `type` |
| `textarea` | A `textarea`. Give it the `name`, `id`, and `required` of the attributes, and no `type` |
| `select` | A `select` with a first empty `option` and one `option` for each of `choices`. Use `answer.placeholder` as the text of the empty option |
| `checkbox` | An `input type="checkbox"` and a `label` that holds `<VitrantRichText value={answer.label} />`. The label of a checkbox is rich text, not a string |
| `radio` | A `fieldset` with a `legend` of `answer.label`, and one `input type="radio"` with `name`, `value`, and a `label` for each of `choices` |

Show `answer.help` under the input in an element with the id `<id>-help`, and the issue in an element with the id `<id>-error`. `formInputAttributes` points `aria-describedby` at these ids. For a radio group, set `name`, `value`, and `required` on each radio input yourself, because `formInputAttributes` gives no `value`. A row block has slots of its own, and each slot holds field blocks. Draw the slots with `VitrantSlot`. Vitrant reads the fields of a form in the order of the page, also inside rows.

The API reads a form from the published page. It needs these names: the block type `form` with `name`, `destination`, and the slot `fields`, and child blocks with declared `form-input` fields. Legacy `form-field` blocks also work. [core/delivery.md](core/delivery.md#forms) gives the rules and the answers.

Save as `src/blocks/FormBlock.schema.ts`:

```ts
import { type BlockSchema, FORM_DESTINATION_FIELD_TYPE, FORM_NAME_PATTERN } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'form',
  label: 'Form',
  description: 'A form that sends what a visitor types to the address you pick.',
  useWhen: 'Use it for a contact request or a sign-up. For a search box, use Search.',
  synonyms: ['contact', 'enquiry', 'sign up', 'survey'],
  schemaVersion: 1,
  category: 'interaction',
  placeholder: 'Add at least one field to this form.',
  titleField: 'heading',
  fields: {
    name: {
      type: 'text',
      required: true,
      max: 64,
      pattern: FORM_NAME_PATTERN.source,
      patternMessage: 'Use lowercase letters, digits, and dashes. Start with a letter.',
      searchable: false,
      label: 'Form name',
      description: 'Names the form in the list of messages. Pick a name that stays the same.',
      example: 'contact',
    },
    destination: {
      type: FORM_DESTINATION_FIELD_TYPE,
      required: true,
      label: 'Send messages to',
      description: 'Where the messages go. You add destinations under Settings, Forms.',
    },
    heading: {
      type: 'text',
      inline: true,
      max: 120,
      label: 'Heading',
      description: 'Shown above the fields. Leave it empty for a form without a heading.',
      example: 'Ask about a repair',
      semantics: { role: 'heading', level: 2 },
    },
    submitLabel: {
      type: 'text',
      inline: true,
      searchable: false,
      max: 40,
      label: 'Send button label',
      description: 'The words on the button that sends the form.',
      example: 'Send message',
    },
    successMessage: {
      type: 'text',
      inline: true,
      searchable: false,
      multiline: true,
      max: 300,
      label: 'Thank-you message',
      description:
        'Shown in place of the form after it was sent. A form destination of an extension can answer with its own sentence, which shows in place of this one.',
      example: 'Thank you. We answer within two working days.',
    },
  },
  slots: {
    fields: {
      label: 'Fields',
      allow: ['form-text', 'form-email', 'form-tel', 'form-textarea', 'form-select', 'form-checkbox', 'form-radio', 'form-field', 'text', 'form-row'],
      min: 1,
      max: 20,
      addLabel: 'Add field',
      defaultItem: { type: 'form-text', props: { answer: { label: 'Your name', name: 'name', input: 'text', required: true } } },
    },
  },
  sections: [
    { key: 'words', label: 'Words', fields: ['heading', 'submitLabel', 'successMessage'] },
    { key: 'delivery', label: 'Delivery', fields: ['name', 'destination'] },
  ],
}

export default schema
```

The old field block `form-field` stays for forms that exist. A new form uses the field blocks above. Save as `src/blocks/FormField.schema.ts`:

```ts
import { type BlockSchema, FORM_FIELD_KINDS, FORM_FIELD_NAME_SCHEMA_PATTERN } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'form-field',
  label: 'Old form field',
  description: 'The old way to add a field. New forms use the field blocks, such as Short text or Checkbox.',
  schemaVersion: 1,
  internal: true,
  placeholder: 'Write the question of this field.',
  titleField: 'label',
  fields: {
    label: {
      type: 'text',
      required: true,
      inline: true,
      max: 80,
      label: 'Question',
      description: 'The words above the field.',
      example: 'Your email address',
      semantics: { role: 'none' },
    },
    name: {
      type: 'text',
      searchable: false,
      required: true,
      max: 64,
      pattern: FORM_FIELD_NAME_SCHEMA_PATTERN,
      patternMessage: 'Use lowercase letters, digits, dashes, and underscores. Start with a letter. The name "website" is taken.',
      label: 'Field name',
      description: 'Names the answer in the message you receive. Pick a name that stays the same.',
      example: 'email',
    },
    kind: {
      type: 'enum',
      options: [...FORM_FIELD_KINDS],
      labels: { text: 'One line', email: 'Email address', tel: 'Phone number', textarea: 'Paragraph', select: 'Choice list', checkbox: 'Check box' },
      default: 'text',
      label: 'Answer type',
      description: 'Pick what a visitor can enter.',
    },
    required: {
      type: 'boolean',
      default: false,
      label: 'Visitor must answer',
      description: 'The form does not send while a required field is empty.',
    },
    options: {
      type: 'text',
      searchable: false,
      multiline: true,
      max: 1000,
      label: 'Choices',
      description: 'Only for a choice list. Write one choice on each line.',
      example: 'Repair\nService plan\nParts',
    },
    placeholder: {
      type: 'text',
      searchable: false,
      max: 100,
      label: 'Hint inside the field',
      description: 'Shown in the empty field. Do not repeat the question.',
      example: 'name@example.com',
    },
  },
}

export default schema
```

Save as `src/blocks/FormBlock.tsx`:

```tsx
'use client'

import { annotatorOf, type BlockProps, VitrantSlot, type FormSubmitResult, formSubmitterOf, readFormValues, slotAnnotatorOf, HONEYPOT_FIELD, isEditMode } from '@vitrant/react'
import { type FormEvent, type ReactNode, useEffect, useRef, useState } from 'react'
import { wordsOf } from '../vitrant/words.ts'
import { textOf } from './values.ts'

type Failure = Extract<FormSubmitResult, { readonly ok: false }>

export default function FormBlock(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const annotateSlot = slotAnnotatorOf(props)
  const editing = isEditMode(context)
  const words = wordsOf(context.locale)
  const [status, setStatus] = useState<'idle' | 'pending' | 'done'>('idle')
  const [failure, setFailure] = useState<Failure | undefined>(undefined)
  const [sent, setSent] = useState<string | undefined>(undefined)
  const pending = useRef(false)
  const startedAt = useRef(0)
  useEffect(() => {
    startedAt.current = Date.now()
  }, [])
  const heading = textOf(node.props['heading'])

  async function send(event: FormEvent<HTMLFormElement>): Promise<void> {
    event.preventDefault()
    if (context.renderMode !== 'production' || pending.current) {
      return
    }
    pending.current = true
    const form = event.currentTarget
    setStatus('pending')
    setFailure(undefined)
    const result = await formSubmitterOf(context)({
      form: context.occurrenceId,
      values: readFormValues(form),
      startedAt: startedAt.current,
    })
    pending.current = false
    if (result.ok) {
      setSent(result.message)
      setStatus('done')
      return
    }
    setStatus('idle')
    setFailure(result)
    const first = result.issues[0]
    const field = first === undefined ? null : form.elements.namedItem(first.field)
    if (field instanceof HTMLElement) {
      field.focus()
    }
  }

  if (status === 'done') {
    return (
      <section {...annotate()}>
        <p role="status">{sent ?? textOf(node.props['successMessage']) ?? words.thanks}</p>
      </section>
    )
  }
  return (
    <section {...annotate()}>
      {heading === undefined && !editing ? null : <h2 {...annotate('heading')}>{heading}</h2>}
      {context.renderMode === 'preview' ? <p>{words.formPreview}</p> : null}
      {editing ? <p {...annotate('successMessage')}>{textOf(node.props['successMessage'])}</p> : null}
      <form aria-label={heading ?? words.form} aria-busy={status === 'pending'} noValidate onSubmit={(event) => void send(event)}>
        <div {...annotateSlot('fields')}>
          <VitrantSlot {...props} name="fields" annotated />
        </div>
        <div className="form-trap" aria-hidden="true">
          <input type="text" name={HONEYPOT_FIELD} tabIndex={-1} autoComplete="off" />
        </div>
        {failure === undefined ? null : (
          <div role="alert">
            {failure.issues.length === 0 ? <p>{failure.refusal ?? words.formFailed}</p> : null}
            <ul>
              {failure.issues.map((issue) => (
                <li key={`${issue.field}:${issue.code}`}>
                  {issue.field}: {words.formIssue(issue.code, issue.max) ?? issue.message}
                </li>
              ))}
            </ul>
          </div>
        )}
        {editing ? (
          <span className="button">
            <span {...annotate('submitLabel')}>{textOf(node.props['submitLabel'])}</span>
          </span>
        ) : (
          <button className="button" type="submit" disabled={status === 'pending'}>
            {status === 'pending' ? words.sending : (textOf(node.props['submitLabel']) ?? words.send)}
          </button>
        )}
      </form>
    </section>
  )
}
```

Set `noValidate` on the `form` element, as the sample does. Then the browser shows no bubbles of its own, and the messages of the issues are the only messages. Show the summary line of the whole form only when the refusal has no `issues`, as the sample does. A real block shows the message of an issue at its field, so a summary line on top is not needed. The list of the sample keeps the sample short.

The block shows your own words per `code`. The `message` of Vitrant exists in English and German only for a field, and in English only for the whole form, so it is the last resort. See [core/delivery.md](core/delivery.md#send-it).

The send button needs two markups, because a typed space presses a `<button>`, also when the annotated element is inside the button, see [core/editing.md](core/editing.md#the-element-of-an-inline-field). Style the class `button` for the `<button>` and the `<span>` alike. The edit page shows the thank-you message too, because the editor cannot send the form to see it. In edit mode the block shows the stored values alone, without `words.send` and `words.thanks`. After a refusal, the focus goes to the first field with an issue.

Save as `src/blocks/FormField.tsx`:

```tsx
import { annotatorOf, type BlockProps, FORM_FIELD_KINDS, isEditMode, optionsOf } from '@vitrant/react'
import type { ReactNode } from 'react'
import { wordsOf } from '../vitrant/words.ts'
import { domIdOf, textOf } from './values.ts'

export default function FormField(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const label = textOf(node.props['label'])
  const name = textOf(node.props['name'])
  if (name === undefined && !isEditMode(context)) {
    return null
  }
  const kind = FORM_FIELD_KINDS.find((candidate) => candidate === node.props['kind']) ?? 'text'
  const id = domIdOf(context.occurrenceId, 'control')
  const control = { id, name, required: node.props['required'] === true }
  const placeholder = textOf(node.props['placeholder'])
  return (
    <div {...annotate()}>
      <label htmlFor={id} {...annotate('label')}>
        {label}
      </label>
      {kind === 'textarea' ? (
        <textarea rows={5} placeholder={placeholder} {...control} />
      ) : kind === 'select' ? (
        <select defaultValue="" {...control}>
          <option value="">{wordsOf(context.locale).choose}</option>
          {optionsOf(node.props['options']).map((option) => (
            <option key={option} value={option}>
              {option}
            </option>
          ))}
        </select>
      ) : kind === 'checkbox' ? (
        <input type="checkbox" {...control} />
      ) : (
        <input type={kind} placeholder={placeholder} {...control} />
      )}
      {name === undefined ? <p>{wordsOf(context.locale).fieldWithoutName}</p> : null}
    </div>
  )
}
```

```ts
function formSubmitterOf(context: BlockContext, endpoint?: string):
  (input: { form: string; values: Record<string, string | boolean>; startedAt: number }) => Promise<FormSubmitResult>
type FormSubmitResult =
  | { ok: true; message?: string }
  | { ok: false; code: string; message: string; issues: { field: string; code: string; message: string; max?: number }[]; refusal?: string }
```

The function posts to `/_vitrant/forms` of your own site. It never throws. A network failure gives the code `network`.

- A destination of the kind Extension can send a `message` with a sent form and a `refusal` for a submission it refuses. Show `message` in place of your own thank-you text, and `refusal` in place of your own failure line, as the sample does. Draw both as text children, never with `dangerouslySetInnerHTML`. Without them, show your own sentence.
- Always give `formSubmitterOf()` the context of the form block, as the sample does. It sends the content path of the entry, without the language prefix, and posts below the base path.
- A field without a name draws nothing for a visitor, and a notice in edit mode, because the API drops its answer.
- Always use `context.occurrenceId` as `form`.
- Always draw the hidden input named `HONEYPOT_FIELD` and set `startedAt` when the form appears. A form sent within 3 seconds is refused by default.
- Send only when `context.renderMode` is `'production'`, so a preview creates no message.
- Block a second submit while one runs.
- `readFormValues()` reads a checkbox as a boolean. It skips a radio input that is not selected, so a radio group gives the value of the selected input, and nothing when none is selected.

To verify: add a destination under **Forms** in the site settings, publish a page with the form, and send it.

### Styles

The editor shows your components with your styles, because the edit page loads the same CSS. Import global CSS in `RootLayout`. CSS modules work in blocks and components.

- Style by your own classes. Never style `data-vitrant-` attributes.
- Do not use a selector that depends on a child position of a slot, such as `> :first-child`, when edit mode can add elements there.
- For variants that an editor picks, use an `enum` field and map it to a class. Never take a class name or a CSS value from a text field.

## Templates, menus, settings, and collections

Read this when you define what an editor can create, or when a block lists other entries.

A template is a schema in `src/templates/` without a component. Its `kind` decides what it is:

| `kind` | What an editor creates | Has an address | You draw it with |
| --- | --- | --- | --- |
| `page` | A page of blocks | Yes | `EntryPage` |
| `data` | A record, such as an article. With `ownPage: true` it also has a page | Only with `ownPage` | Listings, references, and `EntryPage` |
| `menu` | A menu | No | `vitrantMenusOf()` and `VitrantSnapshotView` |
| `settings` | One set of values for the site | No | `vitrantSettingsOf()` |

[core/content-model.md](core/content-model.md#templates) describes every key.

A template field is never typed on the page. The editor changes the title, the description, a date, and every other template field in the panel at the right side, while no block is selected. For a headline and a date on an article page, choose one way:

- The editor writes them once, in the panel: draw them from `snapshot.properties` in `EntryPage` and from `properties` in `EditFrame`, or from `context.entry.properties` in a block. Give that template no block with a headline of its own.
- The editor types the headline on the page: use an inline field of a block, and require the block with `root.require`. The page title is then a second value for the browser tab, search results, and lists.

### Page templates

`root.allow` names the blocks that an editor can place. `titleField` names the field that is the title. The head fields of a page come from the template, so add them to every page template. Save as `src/templates/seo-fields.ts`:

```ts file=src/templates/seo-fields.ts
import { type FieldDefinition, ROBOTS_OPTIONS } from '@vitrant/react'

export const ROBOTS_FIELD: FieldDefinition = {
  type: 'enum',
  options: [...ROBOTS_OPTIONS],
  labels: {
    'index,follow': 'Show in search results',
    'noindex,follow': 'Hide the page, follow its links',
    'index,nofollow': 'Show the page, do not follow its links',
    'noindex,nofollow': 'Hide the page, do not follow its links',
  },
  default: 'index,follow',
  label: 'Search engines',
  description: 'Tells search engines what to do with the page.',
}

export const SEO_FIELDS: Readonly<Record<string, FieldDefinition>> = {
  description: {
    type: 'text',
    multiline: true,
    max: 300,
    label: 'Summary',
    description: 'One or two sentences. Search engines show it under the title.',
    example: 'Repairs, service plans, and parts for every kind of bike.',
    semantics: { role: 'summary' },
  },
  ogTitle: {
    type: 'text',
    max: 120,
    label: 'Title on shared links',
    description: 'Shown when someone shares the page. Without it, the page title applies.',
    semantics: { role: 'none' },
  },
  ogDescription: {
    type: 'text',
    multiline: true,
    max: 300,
    label: 'Summary on shared links',
    description: 'Shown when someone shares the page. Without it, the summary applies.',
  },
  ogImage: {
    type: 'asset',
    accept: ['image'],
    label: 'Picture on shared links',
    description: 'Shown when someone shares the page.',
    semantics: { role: 'media' },
  },
  robots: ROBOTS_FIELD,
  canonical: {
    type: 'text',
    max: 500,
    pattern: '^https?://\\S+$',
    patternMessage: 'Write the full address, starting with https://.',
    label: 'Main address',
    description: 'Only for a page that also exists at another address. Without it, the address of the page applies.',
    example: 'https://www.example.com/guide',
  },
  structuredData: {
    type: 'text',
    multiline: true,
    max: 5000,
    label: 'Structured data',
    description: 'JSON-LD for search engines. A text that is not valid JSON is ignored.',
  },
}
```

The full `page` template that goes with the blocks in this file. Add each block type that you define to `allow`, and remove the types you do not have:

Save as `src/templates/Page.schema.ts`:

```ts
import type { TemplateSchema } from '@vitrant/react'
import { SEO_FIELDS } from './seo-fields.ts'

const schema: TemplateSchema = {
  name: 'page',
  label: 'Page',
  description: 'A page built from blocks.',
  schemaVersion: 1,
  kind: 'page',
  titleField: 'title',
  fields: {
    title: {
      type: 'text',
      required: true,
      max: 120,
      label: 'Page title',
      description: 'Shown in the browser tab and in search results.',
      example: 'Welcome',
      semantics: { role: 'none' },
      searchable: { weight: 4 },
    },
    ...SEO_FIELDS,
  },
  sections: [
    { key: 'page', label: 'Page', fields: ['title', 'description'] },
    { key: 'share', label: 'Shared links', fields: ['ogTitle', 'ogDescription', 'ogImage'] },
    { key: 'search-engines', label: 'Search engines', fields: ['robots', 'canonical', 'structuredData'], advanced: true },
  ],
  root: {
    label: 'Page content',
    allow: ['hero', 'heading', 'text', 'table', 'event-card', 'article-list', 'embed', 'form', 'search', 'note'],
    min: 0,
    max: 40,
  },
}

export default schema
```

A data template with its own page:

Save as `src/templates/Article.schema.ts`:

```ts
import type { TemplateSchema } from '@vitrant/react'
import { SEO_FIELDS } from './seo-fields.ts'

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
      description: 'The name of the article. The article list and the search show it.',
      example: 'Choose a chain that lasts',
      semantics: { role: 'none' },
      searchable: { weight: 4 },
    },
    publishedAt: {
      type: 'date',
      withTime: false,
      required: true,
      label: 'Published on',
      description: 'The day the article counts as published. The article list sorts by it.',
    },
    ...SEO_FIELDS,
  },
  root: {
    label: 'Article content',
    allow: ['heading', 'text', 'table', 'embed'],
    min: 1,
    max: 40,
  },
}

export default schema
```

### Listings and references

A `query` field is a list that fills itself. A `reference` field points to one entry that the editor picks. Publish puts the results into the page, so your block fetches nothing.

```ts file=src/blocks/ArticleList.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'article-list',
  label: 'Article list',
  description: 'A list of articles that fills itself when an article is published.',
  useWhen: 'Use it to show the newest articles on a page. The list changes by itself when an article goes live.',
  synonyms: ['blog', 'news', 'feed', 'latest posts'],
  schemaVersion: 1,
  category: 'listing',
  placeholder: 'The articles appear here once you pick how many to show.',
  fields: {
    title: {
      type: 'text',
      inline: true,
      max: 120,
      label: 'Heading',
      description: 'Shown above the list. Leave it empty for a list without a heading.',
      example: 'Latest articles',
      semantics: { role: 'heading', level: 2 },
    },
    featured: {
      type: 'reference',
      kinds: ['data'],
      templates: ['article'],
      label: 'Featured article',
      description: 'Shown first and larger, with its summary. Leave it empty for a plain list.',
    },
    articles: {
      type: 'query',
      required: true,
      maxLimit: 20,
      fixed: { filters: { templates: ['article'] }, sort: { field: 'publishedAt', direction: 'desc' } },
      label: 'Articles to show',
      description: 'Pick how many articles the list shows. Pin an article to show it first.',
    },
  },
  sections: [
    { key: 'list', label: 'List', fields: ['title', 'articles'] },
    { key: 'highlight', label: 'Highlight', fields: ['featured'] },
  ],
}

export default schema
```

Save as `src/blocks/ArticleList.tsx`:

```tsx
import { annotatorOf, type BlockProps, blockImageOf, vitrantPageOf, isEditMode, type ListingItem } from '@vitrant/react'
import type { ReactNode } from 'react'
import SiteLink from '../components/SiteLink.tsx'
import { wordsOf } from '../vitrant/words.ts'
import { itemOf, itemTitleOf, listingOf, textOf } from './values.ts'

export default function ArticleList(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const editing = isEditMode(context)
  const words = wordsOf(context.locale)
  const page = vitrantPageOf(context)
  const title = textOf(node.props['title'])
  const featured = itemOf(node.props['featured'])
  const listing = listingOf(node.props['articles'])
  const items = (listing?.items ?? []).filter((item) => item.entryId !== featured?.entryId)
  const cover = blockImageOf(props, featured?.properties['ogImage'], { alt: '', sizes: '100vw' })
  if (!editing && featured === undefined && items.length === 0) {
    return null
  }
  const titleOf = (item: ListingItem): ReactNode =>
    item.path === undefined ? (
      <span>{itemTitleOf(item)}</span>
    ) : (
      <SiteLink mode={context.renderMode} href={`${page?.basePath ?? ''}${item.path}`}>
        {itemTitleOf(item)}
      </SiteLink>
    )
  return (
    <section {...annotate()}>
      {title === undefined && !editing ? null : <h2 {...annotate('title')}>{title}</h2>}
      {featured === undefined ? null : (
        <article>
          {cover === undefined ? null : <img {...cover.attributes} alt={cover.attributes.alt} />}
          <h3>{titleOf(featured)}</h3>
          <p>{textOf(featured.properties['description'])}</p>
        </article>
      )}
      {listing === undefined && editing ? <p>{words.listPending}</p> : null}
      {items.length === 0 ? null : (
        <ul>
          {items.map((item) => (
            <li key={item.entryId}>
              {titleOf(item)}
              {item.draft === true ? <span> {words.draft}</span> : null}
            </li>
          ))}
        </ul>
      )}
    </section>
  )
}
```

| Value | Shape |
| --- | --- |
| A resolved query | `{ query, items: ListingItem[] }` |
| A reference | `ListingItem` |
| `ListingItem` | `entryId`, `locale`, `kind`, `template`, `path?`, `version`, `properties`, `draft?` |

- Check with `isResolvedListing()` and `isListingItem()` of `@vitrant/react`.
- `item.path` is not set for a data entry without a page. Draw its title without a link.
- Handle zero items, one item, and many.
- In the editor a new listing shows no items until it is resolved. Draw a sentence in edit mode.
- In the mode of several sites, put `vitrantPageOf(context)?.basePath` before `item.path`, as the sample does.

[core/content-model.md](core/content-model.md#collections-listings-and-references) lists the query options. The option `collections` of `withVitrant()` adds a list view for editors.

### Menus

A menu is an entry of a `menu` template. Its field `key` says where your site shows it. The samples use `primary` for the header and `footer` for the footer. `primary` and `footer` are examples. First read the menus that the site has and use their keys. Write the key into the description of the template.

**Example only.** The key `primary`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

Save as `src/templates/SiteHeader.schema.ts`:

```ts
import { type TemplateSchema, MENU_KEY_PATTERN } from '@vitrant/react'

const schema: TemplateSchema = {
  name: 'site-header',
  label: 'Header menu',
  description: 'The links in the header, with the switches for language and country.',
  schemaVersion: 1,
  kind: 'menu',
  titleField: 'title',
  fields: {
    title: {
      type: 'text',
      required: true,
      max: 80,
      label: 'Name',
      description: 'The name of the menu in the list of menus. Visitors do not see it.',
      example: 'Header',
      semantics: { role: 'none' },
    },
    key: {
      type: 'text',
      required: true,
      max: 40,
      pattern: MENU_KEY_PATTERN.source,
      patternMessage: 'Use lowercase letters, digits, and dashes. Start with a letter.',
      label: 'Place',
      description: 'Says where the site shows the menu. Use primary for the header.',
      example: 'primary',
    },
  },
  root: {
    label: 'Menu content',
    itemType: 'menu-item',
    allow: ['locale-switch', 'country-switch'],
    min: 1,
    max: 12,
  },
}

export default schema
```

**Example only.** The key `footer`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

A template can be a JSON file. `$schema` gives completion and checks in an editor. The path points to a file that the build writes. Save as `src/templates/Menu.schema.json`:

```json file=src/templates/Menu.schema.json
{
  "$schema": "../vitrant/generated/json-schema/template-schema.json",
  "name": "menu",
  "label": "Footer menu",
  "description": "A menu of columns and links for the footer.",
  "schemaVersion": 1,
  "kind": "menu",
  "titleField": "title",
  "fields": {
    "title": {
      "type": "text",
      "required": true,
      "max": 80,
      "label": "Name",
      "description": "The name of the menu in the list of menus. Visitors do not see it.",
      "example": "Footer",
      "semantics": { "role": "none" }
    },
    "key": {
      "type": "text",
      "required": true,
      "max": 40,
      "pattern": "^[a-z][a-z0-9-]*$",
      "patternMessage": "Use lowercase letters, digits, and dashes. Start with a letter.",
      "label": "Place",
      "description": "Says where the site shows the menu. Use footer for the footer.",
      "example": "footer"
    }
  },
  "root": {
    "label": "Menu content",
    "itemType": "menu-item",
    "allow": ["menu-column", "locale-switch", "country-switch"],
    "min": 1,
    "max": 12
  }
}
```

The same folder `src/vitrant/generated/json-schema/` holds `block-schema.json` for `*.schema.json` block files and `portable-content.json` for content files. Build once before your editor can find them.

```ts file=src/blocks/MenuItem.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'menu-item',
  label: 'Menu link',
  description: 'One link of a menu. It can hold links of its own.',
  schemaVersion: 1,
  internal: true,
  placeholder: 'Write the words of the link.',
  titleField: 'label',
  fields: {
    label: {
      type: 'text',
      required: true,
      inline: true,
      max: 60,
      label: 'Link text',
      description: 'The words a visitor clicks.',
      example: 'Opening hours',
      semantics: { role: 'none' },
    },
    link: {
      type: 'link',
      kinds: ['internal', 'external'],
      label: 'Link',
      description: 'The page the link opens. Pick a section of the page to jump to it. Leave it empty for a title without a link.',
      semantics: { role: 'primaryLink' },
    },
  },
  slots: {
    items: {
      label: 'Links below',
      itemType: 'menu-item',
      max: 20,
      addLabel: 'Add link below',
      defaultItem: { type: 'menu-item', props: { label: 'New link' } },
    },
  },
}

export default schema
```

Save as `src/blocks/MenuItem.tsx`:

```tsx
import { annotatorOf, type BlockProps, VitrantSlot, slotAnnotatorOf, isEditMode } from '@vitrant/react'
import type { ReactNode } from 'react'
import SiteLink from '../components/SiteLink.tsx'
import { linkAttributesOf, linkOf, textOf } from './values.ts'

export default function MenuItem(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const annotateSlot = slotAnnotatorOf(props)
  const editing = isEditMode(context)
  const label = textOf(node.props['label'])
  const target = linkOf(node.props['link'])
  const link = target === undefined ? undefined : context.resolveLink(target)
  const children = node.slots?.['items'] ?? []
  if (label === undefined && !editing) {
    return null
  }
  const text = <span {...annotate('label')}>{label}</span>
  return (
    <li {...annotate()}>
      {link === undefined ? (
        <span>{text}</span>
      ) : (
        <SiteLink mode={context.renderMode} {...linkAttributesOf(link)} aria-current={link.href === context.route ? 'page' : undefined}>
          {text}
        </SiteLink>
      )}
      {children.length === 0 && !editing ? null : (
        <ul {...annotateSlot('items')}>
          <VitrantSlot {...props} name="items" annotated />
        </ul>
      )}
    </li>
  )
}
```

```ts file=src/blocks/MenuColumn.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'menu-column',
  label: 'Menu column',
  description: 'A column of links with a title. It also holds a language switch or a country switch.',
  useWhen: 'Use it inside a menu panel or in the footer to group links under one title.',
  synonyms: ['link group', 'link list', 'footer column'],
  schemaVersion: 1,
  category: 'navigation',
  placeholder: 'Write the title of the column.',
  titleField: 'label',
  fields: {
    label: {
      type: 'text',
      required: true,
      inline: true,
      max: 60,
      label: 'Column title',
      description: 'Shown above the links.',
      example: 'Repairs',
      semantics: { role: 'none' },
    },
  },
  slots: {
    items: {
      label: 'Links',
      itemType: 'menu-item',
      allow: ['locale-switch', 'country-switch'],
      min: 1,
      max: 12,
      addLabel: 'Add link',
      defaultItem: { type: 'menu-item', props: { label: 'New link' } },
    },
  },
}

export default schema
```

Save as `src/blocks/MenuColumn.tsx`:

```tsx
import { annotatorOf, type BlockProps, VitrantSlot, slotAnnotatorOf, isEditMode } from '@vitrant/react'
import type { ReactNode } from 'react'
import { textOf } from './values.ts'

export default function MenuColumn(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const label = textOf(node.props['label'])
  const items = node.slots?.['items'] ?? []
  if (label === undefined && items.length === 0 && !isEditMode(context)) {
    return null
  }
  return (
    <li {...annotate()}>
      <span {...annotate('label')}>{label}</span>
      <ul {...slotAnnotatorOf(props)('items')}>
        <VitrantSlot {...props} name="items" annotated />
      </ul>
    </li>
  )
}
```

```ts
function vitrantMenusOf(locale: string, options?: { sitePreview?: boolean }): Promise<Record<string, EntrySnapshot>>
```

It gives the published menus by key, from the server cache. With `sitePreview: true` it gives the menus of the launch. A read that fails does not throw. A site without a menu gives no entry for that key, so draw no empty `nav`.

- Always pass `state.sitePreview`, so a launch preview shows its menus.
- Always render a menu with `VitrantSnapshotView`, not by reading its nodes, so the editor can edit it.
- When an editor opens a menu entry, the page and the edit frame receive it as the snapshot. `regions.ts` puts it in its place.
- Test a menu without items, with one item, with a nested item, and with a long label in each language.

### Settings

Save as `src/templates/SiteSettings.schema.ts`:

```ts
import type { TemplateSchema } from '@vitrant/react'

const schema: TemplateSchema = {
  name: 'site-settings',
  label: 'Site settings',
  description: 'Values of the whole site. Everything here is public on the website.',
  schemaVersion: 1,
  kind: 'settings',
  fields: {
    logo: { type: 'asset', accept: ['image'], label: 'Logo', description: 'Shown in the header in front of the home link.' },
    contact: { type: 'link', kinds: ['internal', 'external'], label: 'Contact link', description: 'The target of the contact link.' },
    contactLabel: { type: 'text', max: 40, label: 'Contact link label', description: 'The words of the contact link.', example: 'Contact' },
    footerNote: {
      type: 'text',
      max: 160,
      label: 'Footer note',
      description: 'One line at the end of every page.',
      example: 'Open Monday to Friday.',
    },
  },
  root: { allow: [] },
}

export default schema
```

```ts
function vitrantSettingsOf(locale: string): Promise<SiteSettings>
function vitrantSettingsAssetUrl(settings: SiteSettings, reference: unknown): string | undefined
function vitrantSettingsLink(settings: SiteSettings, reference: unknown): ResolvedLink | undefined
```

`settings` is a record of the published values by field name. Resolve asset and link values with the two helpers, because settings are not a block and have no block context. Before the first publish of the settings the record is empty, so draw the site without them.

- Never put a secret into a settings field. Every value is public.
- The admin shows the fields of this template in the site settings, in the section **Name, logo and contact**. Settings reach the website after **Publish settings**. [core/content-model.md](core/content-model.md#frontend-settings) holds the rules.

### Header and footer

Read this when you build the header or the footer of the site. [Header and footer](./core/content-model.md#header-and-footer) holds the parts and the rules that do not depend on the framework.

| Part | Where it is in this file |
| --- | --- |
| The header, the main region, and the footer in one component | `SiteFrame.tsx` in [The page and the edit frame](#the-page-and-the-edit-frame) |
| The template of the header menu | `SiteHeader.schema.ts` in [Menus](#menus) |
| The template of the footer menu | `Menu.schema.json` in [Menus](#menus) |
| The name, the logo, the contact link, and the footer line | [Settings](#settings) |
| The header and the footer on the edit page | [EditFrame](#editframe) |

`SiteFrame` draws the header menu and the footer menu in `ul` lists inside the `header` element and the `footer` element. The page and `EditFrame` pass each menu as a `ReactNode`, which they draw with `VitrantSnapshotView`. `EditFrame` reads the menus with `useVitrantMenus(locale)` and finds each by its key. On the edit page a menu with the key `footer` fills the footer, and the editor edits it as the footer.

The footer menu template is the `Menu.schema.json` sample in [Menus](#menus). Its key is `footer`. The same template serves any key that the layout draws.

- Always read the keys of the menus that the site has. When the site names a footer menu otherwise, change `FOOTER_MENU_KEY` in `src/vitrant/regions.ts`.
- Never write a name, a link, or a footer line into `SiteFrame`. Read them from the [settings](#settings).

## Languages and countries

Read this when the site has more than one language or country.

[core/delivery.md](core/delivery.md#languages) and [core/delivery.md](core/delivery.md#countries) give the model.

### Where the languages come from

The build reads the languages, the default language, and the address form from the site in the admin. It logs `[vitrant] The languages of site "<id>" come from the site: ...`. They are fixed in the build.

- Always build and deploy again after a change of **Languages**, **Countries**, or **Site address**.
- To build without the API, name `VITRANT_LOCALES`, and when needed `VITRANT_DEFAULT_LOCALE`, `VITRANT_LOCALE_PREFIX`, and `VITRANT_COUNTRIES`. Keep them equal to the site, and set `VITRANT_SITE_URL` to the **Site address** of the site.

`next build` stops when it cannot read the languages and you name none. `next dev` warns and serves English alone. English alone is a built-in last resort of the package, not a default to keep. A production build must read the languages of the site from the API, or name them in these variables.

The English (`en`) and German (`de`) addresses below are examples. The site settings decide the languages.

| `localePrefix` | Default language | Other language |
| --- | --- | --- |
| `non-default` | `/about` | `/de/about` |
| `always` | `/en/about`. `/about` answers 301 | `/de/about` |
| `never` | One language per deployment | |

You do not write a `[locale]` folder. The catch-all route reads the language from the address.

### Words, dates, and numbers

- Format with `Intl` and `context.locale` or `snapshot.locale`. The languages and countries of the site decide every format. Never write a fixed locale, currency, or time zone.
- For money, use `currencyOfLocale(vitrantPublicConfig(), locale)` of `@vitrant/react`. It returns nothing on a Global page. Then take the currency from the content, or write the number alone.
- For a time, use `localeTimeZone(site, locale)`. `vitrantPublicConfig()` has the countries with their zones, but not the time zone of the site. Read `timeZone` on the server with `describeSite()` of the content source, or the zone of a Global page is `UTC`.
- A language tag can carry a country, such as `de-at`. Use `languageOf()` of `@vitrant/react` to pick your words.
- `<html lang>` comes from `RootLayout`.

### The language and country switch

`state.languageVersions` lists the published versions of this page. A block reads them with `vitrantLanguageVersionsOf(context)`, and the countries with `vitrantCountryVersionsOf(context)`. The addresses are ready, with the base path and the preview prefix.

```ts file=src/blocks/switch-links.ts
import {
  type BlockContext,
  countryCodeOf,
  GLOBAL_COUNTRY,
  type LinkRef,
  languageOf,
  type ResolvedLink,
  vitrantCountryVersionsOf,
  vitrantLanguageVersionsOf,
} from '@vitrant/react'
import { basePathOfSite, withoutBasePath } from './base-path.ts'
import { linkOf, textOf } from './values.ts'

export interface PageVersion {
  readonly href: string
}

export interface LanguageVersion extends PageVersion {
  readonly locale: string
}

export interface CountryVersion extends PageVersion {
  readonly country: string
}

/**
 * Says if the page is shown in a language. A page of a country counts as a page of the language the country uses.
 */
export function isCurrentLanguage(pageLocale: string, language: string): boolean {
  return languageOf(pageLocale) === language
}

/**
 * Names the country of the page: the country in its locale, or Global for a page that belongs to no country.
 */
export function currentCountryOf(pageLocale: string): string {
  return countryCodeOf(pageLocale) ?? GLOBAL_COUNTRY
}

/**
 * Finds the address of the page in a language. The version of the page wins, then the address the editor gave for a
 * page without a translation. A language with neither has no link.
 */
export function languageHrefOf(versions: readonly LanguageVersion[], language: string, fallback: string | undefined): string | undefined {
  return versions.find((version) => version.locale === language)?.href ?? fallback
}

/**
 * Finds the address of the page in a country, or nothing when the page does not show there.
 */
export function countryHrefOf(versions: readonly CountryVersion[], country: string): string | undefined {
  return versions.find((version) => version.country === country)?.href
}

/**
 * Finds the address a language link opens from its fields, the language versions, and the way the page resolves a link.
 * The switch and its links use this one rule, so the switch draws nothing when none of its links has an address.
 */
export function languageHrefAmong(
  versions: readonly LanguageVersion[],
  resolve: (link: LinkRef) => ResolvedLink | undefined,
  props: Readonly<Record<string, unknown>>,
): string | undefined {
  const fallback = linkOf(props['link'])
  return languageHrefOf(versions, textOf(props['locale']) ?? '', fallback === undefined ? undefined : resolve(fallback)?.href)
}

/**
 * Finds the address a language link opens from the context of its block.
 */
export function languageHrefFor(context: BlockContext, props: Readonly<Record<string, unknown>>): string | undefined {
  return languageHrefAmong(unbased(vitrantLanguageVersionsOf(context)), context.resolveLink, props)
}

/**
 * Finds the address a country link opens from its fields and the country versions.
 */
export function countryHrefAmong(versions: readonly CountryVersion[], props: Readonly<Record<string, unknown>>): string | undefined {
  return countryHrefOf(versions, textOf(props['country']) ?? '')
}

/**
 * Finds the address a country link opens from the context of its block.
 */
export function countryHrefFor(context: BlockContext, props: Readonly<Record<string, unknown>>): string | undefined {
  return countryHrefAmong(unbased(vitrantCountryVersionsOf(context)), props)
}

/**
 * Reads the addresses of the page versions as addresses of the site. The page writes them below the base path already.
 */
function unbased<Version extends PageVersion>(versions: readonly Version[]): readonly Version[] {
  const base = basePathOfSite()
  return versions.map((version) => ({ ...version, href: withoutBasePath(version.href, base) }))
}
```

```ts file=src/blocks/LocaleSwitch.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'locale-switch',
  label: 'Language switch',
  description: 'Links to the same page in the other languages of the site.',
  useWhen: 'Use it in the header or the footer. A country switch picks the country, this one picks the language.',
  synonyms: ['translate', 'languages', 'flags'],
  schemaVersion: 1,
  category: 'navigation',
  placeholder: 'Add a language to this switch.',
  fields: {
    label: {
      type: 'text',
      max: 60,
      label: 'Accessible name',
      description: 'Names the list for people who use a screen reader. It is not shown.',
      example: 'Language',
    },
  },
  slots: {
    locales: {
      label: 'Languages',
      itemType: 'locale-link',
      min: 1,
      max: 12,
      addLabel: 'Add language',
      defaultItem: { type: 'locale-link', props: { code: 'EN', language: 'English', locale: 'en' } },
    },
  },
}

export default schema
```

`defaultItem` holds example values, English and `en`. Write a language of your site there, because the editor gets these values in each new item.

Save as `src/blocks/LocaleSwitch.tsx`:

```tsx
import { annotatorOf, type BlockProps, VitrantSlot, slotAnnotatorOf, isEditMode } from '@vitrant/react'
import type { ReactNode } from 'react'
import { languageHrefFor } from './switch-links.ts'
import { textOf } from './values.ts'

export default function LocaleSwitch(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const links = node.slots?.['locales'] ?? []
  if (!isEditMode(context) && !links.some((link) => languageHrefFor(context, link.props) !== undefined)) {
    return null
  }
  return (
    <li {...annotate()}>
      <ul aria-label={textOf(node.props['label'])} {...slotAnnotatorOf(props)('locales')}>
        <VitrantSlot {...props} name="locales" annotated />
      </ul>
    </li>
  )
}
```

```ts file=src/blocks/LocaleLink.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'locale-link',
  label: 'Language link',
  description: 'One language of the language switch.',
  schemaVersion: 1,
  internal: true,
  placeholder: 'Write the short name of the language.',
  titleField: 'language',
  fields: {
    code: {
      type: 'text',
      required: true,
      inline: true,
      max: 8,
      label: 'Short name',
      description: 'Shown in the switch, for example EN.',
      example: 'EN',
      semantics: { role: 'none' },
    },
    language: {
      type: 'text',
      required: true,
      max: 40,
      label: 'Language name',
      description: 'The name of the language, written in that language. Screen readers read it.',
      example: 'English',
      semantics: { role: 'none' },
    },
    locale: {
      type: 'text',
      required: true,
      max: 12,
      pattern: '^[a-z]{2,3}(?:-[a-z0-9]{2,8})*$',
      patternMessage: 'Use lowercase letters, for example en or de.',
      label: 'Language code',
      description: 'The code of the language, for example en or de.',
      example: 'en',
    },
    link: {
      type: 'link',
      kinds: ['internal'],
      label: 'Page without a translation',
      description: 'Opens when the current page has no version in this language. Pick the home page of that language.',
    },
  },
}

export default schema
```

Save as `src/blocks/LocaleLink.tsx`:

```tsx
import { annotatorOf, type BlockProps, isEditMode } from '@vitrant/react'
import type { ReactNode } from 'react'
import SiteLink from '../components/SiteLink.tsx'
import { isCurrentLanguage, languageHrefFor } from './switch-links.ts'
import { textOf } from './values.ts'

export default function LocaleLink(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const language = textOf(node.props['locale']) ?? ''
  const href = languageHrefFor(context, node.props)
  if (href === undefined && !isEditMode(context)) {
    return null
  }
  const current = isCurrentLanguage(context.locale, language) ? 'true' : undefined
  return (
    <li {...annotate()}>
      <SiteLink mode={context.renderMode} href={href} lang={language} hrefLang={language} aria-current={current}>
        <span {...annotate('code')}>{textOf(node.props['code'])}</span>
      </SiteLink>
    </li>
  )
}
```

```ts file=src/blocks/CountrySwitch.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'country-switch',
  label: 'Country switch',
  description: 'A list of countries. A visitor picks one and lands on the same page there.',
  useWhen: 'Use it in the footer of a site with countries. To change the language only, use Language switch.',
  synonyms: ['region', 'market', 'location'],
  schemaVersion: 1,
  category: 'navigation',
  placeholder: 'Add a country to this switch.',
  fields: {
    label: {
      type: 'text',
      required: true,
      inline: true,
      max: 60,
      label: 'Button label',
      description: 'The words on the button that opens the list.',
      example: 'Country',
      semantics: { role: 'none' },
    },
  },
  slots: {
    countries: {
      label: 'Countries',
      itemType: 'country-link',
      min: 1,
      max: 24,
      addLabel: 'Add country',
      defaultItem: { type: 'country-link', props: { code: 'AT', name: 'Austria', country: 'at' } },
    },
  },
}

export default schema
```

`defaultItem` holds example values, Austria and `at`. Write a country of your site there, because the editor gets these values in each new item.

Save as `src/blocks/CountrySwitch.tsx`:

```tsx
import { annotatorOf, type BlockProps, VitrantSlot, slotAnnotatorOf, isEditMode } from '@vitrant/react'
import type { ReactNode } from 'react'
import { countryHrefFor } from './switch-links.ts'
import { textOf } from './values.ts'

export default function CountrySwitch(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const editing = isEditMode(context)
  const links = node.slots?.['countries'] ?? []
  if (!editing && !links.some((link) => countryHrefFor(context, link.props) !== undefined)) {
    return null
  }
  const list = (
    <ul {...slotAnnotatorOf(props)('countries')}>
      <VitrantSlot {...props} name="countries" annotated />
    </ul>
  )
  return (
    <li {...annotate()}>
      {editing ? (
        <>
          <span {...annotate('label')}>{textOf(node.props['label'])}</span>
          {list}
        </>
      ) : (
        <details>
          <summary>{textOf(node.props['label'])}</summary>
          {list}
        </details>
      )}
    </li>
  )
}
```

```ts file=src/blocks/CountryLink.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'country-link',
  label: 'Country link',
  description: 'One country of the country switch.',
  schemaVersion: 1,
  internal: true,
  placeholder: 'Write the name of the country.',
  titleField: 'name',
  fields: {
    code: {
      type: 'text',
      required: true,
      inline: true,
      max: 8,
      label: 'Short name',
      description: 'Shown next to the name, for example AT.',
      example: 'AT',
      semantics: { role: 'none' },
    },
    name: {
      type: 'text',
      required: true,
      max: 60,
      label: 'Country name',
      description: 'The name of the country, as a visitor reads it.',
      example: 'Austria',
      semantics: { role: 'none' },
    },
    country: {
      type: 'text',
      required: true,
      max: 6,
      pattern: '^(?:global|[a-z]{2})$',
      patternMessage: 'Use two lowercase letters, for example at, or the word global.',
      label: 'Country code',
      description: 'Two letters, for example at. Use global for the pages that belong to no country.',
      example: 'at',
    },
  },
}

export default schema
```

Save as `src/blocks/CountryLink.tsx`:

```tsx
import { annotatorOf, type BlockProps, isEditMode } from '@vitrant/react'
import type { ReactNode } from 'react'
import SiteLink from '../components/SiteLink.tsx'
import { countryHrefFor, currentCountryOf } from './switch-links.ts'
import { textOf } from './values.ts'

export default function CountryLink(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const country = textOf(node.props['country']) ?? ''
  const href = countryHrefFor(context, node.props)
  if (href === undefined && !isEditMode(context)) {
    return null
  }
  return (
    <li {...annotate()}>
      <SiteLink mode={context.renderMode} href={href} aria-current={currentCountryOf(context.locale) === country ? 'true' : undefined}>
        <span {...annotate('code')}>{textOf(node.props['code'])}</span> {textOf(node.props['name'])}
      </SiteLink>
    </li>
  )
}
```

- A page without a version in a language has no entry for it. Link to the address the editor chose, or draw no link.
- A menu rendered with `VitrantSnapshotView` needs the `page` prop, else its switch has no versions.
- Never build the address of another language by replacing the prefix, because a translated page can have another path.

### Countries

A country address looks like `/de-at/about`, for German in Austria as an example. When one country has its own domain, build a second deployment with `VITRANT_COUNTRY=<code>`, such as `at` (or the option `country`). Only one of the deployments pushes the manifest.

### The language in a query parameter

A site can carry the language as `/about?lang=de`, with `de` as an example. Set it under **Languages** with **Language in addresses**. The build reads it (`VITRANT_LOCALE_PARAMETER`).

- The proxy serves `/about?lang=de` from an internal route, and `/de/about` answers 301 to the parameter form.
- It needs a server. A static export refuses it.
- Write links with `context.resolveLink()` and `sitePathUrl()`, so the form is right.
- After a rename of the parameter, set `VITRANT_FORMER_LOCALE_PARAMETER` to the old name, so old addresses redirect.

Check: open a translated page in each language and each country of the site, use the switch, and read `<html lang>` in the source. A language without words of your own shows the words of the default language.

## Previews

Read this when you test drafts, preview links, or launches.

The integration provides all preview routes. Your part is the preview notice, `PreviewEnd`, `PreviewPending`, and links that stay in the preview. [core/editing.md](core/editing.md#previews-and-the-preview-notice) describes what editors see.

| Preview | Starts with | Your frontend shows |
| --- | --- | --- |
| The canvas | The editor opens an entry | `/_vitrant/edit` with `EditFrame` |
| A draft page | **Share a preview link** in the editor | `EntryPage` with `renderMode: 'preview'` |
| A launch | **Share the preview** of a launch | The whole site below `/_vitrant/site-preview`, with `sitePreview: true` and `launch` |
| **View as** | The editor chooses a visitor | The page decided for that visitor, with `viewedAs` |

How a preview link works:

1. The link opens `/_vitrant/preview?token=<token>&to=<address>`.
2. The handler stores the token in the HttpOnly cookie `vitrant_preview` and redirects with 303.
3. The proxy sees the cookie and shows drafts.
4. The leave link calls `/_vitrant/leave-preview?to=<address>`, which removes the cookie.

The cookie is `Secure` and `SameSite=None` over HTTPS, and `SameSite=Lax` over HTTP.

- Always serve production over HTTPS, because the admin frames your site from another origin.
- On plain HTTP in development, use the same host name for the admin and the frontend.
- Never cache a request with the `vitrant_preview` cookie in a proxy or CDN in front of the server.
- Never read the token in your code, and never write it into a link.

| Case | Status | What draws |
| --- | --- | --- |
| A preview entry address without a cookie | 404 | The 404 page |
| A token that the API rejects | 403 | `PreviewEnd` with `preview-ended`. The cookie is removed |
| A launch that was published or closed | 410 | `PreviewEnd` with `launch-closed` |
| A draft that cannot render | 200 | The published page, and the notice names the issues |

Preview answers carry `Cache-Control: no-store` and `X-Robots-Tag: noindex, nofollow`.

The site address of the preview comes from **Frontend URL** under **Preview** in the site settings. It must be an http or https address without a query or fragment.

Check: share a preview link of a changed page, open it in a private window, see the notice, and use the leave link. The published page shows.

## Search, files, redirects, and the head

Read this when you add site search, a sitemap, robots, or head tags.

### Site search

Turn it on with `search: { mode, resultsPath }` in `withVitrant()`. Add `search` only for a site with search. `mode` and `resultsPath` must equal **Mode** and **Results path** under **Site search** in the site settings, so read them there first. `/search` is an example.

| `mode` | Searches | Needs |
| --- | --- | --- |
| `off` | Nothing. The route answers `available: false` | |
| `published` | An index of the published pages | The API at request time |
| `server` | The search of the API | The API at request time |

[core/delivery.md](core/delivery.md#site-search) compares them. `resultsPath` is the content path of your search page, such as `/search`. Create that page in the admin and place the search block on it.

```ts
function useVitrantSearch(locale?: string, write?: (address: string) => string): VitrantSearch
```

| Member | Content |
| --- | --- |
| `answer` | `{ available, mode, query or reason, hits: { path, title, summary? }[] }`, or not set |
| `pending`, `failed` | The state of the last request |
| `resultsPath`, `resultsAddress` | The results page, as a path and as an address for `next/link` and `SiteLink` |
| `anchorResultsAddress` | The address for a plain `a` |
| `hrefOf(hit)` | The link of a hit for `next/link` and `SiteLink`. It adds only the base that Next does not write |
| `anchorHrefOf(hit)` | The link of a hit for a plain `a`. It adds the whole base path |
| `run(text, limit?)` | Starts a search. The latest request wins. An empty text clears the answer |

Pass `vitrantAddressOf(vitrantPageOf(context))` as `write`, so links stay inside a launch preview.

Save as `src/blocks/SearchBlock.schema.ts`:

```ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'search',
  label: 'Search',
  description: 'A search box with the list of matching pages under it.',
  useWhen: 'Use it once on the page that shows search results. For a small box in the header, use Search box.',
  synonyms: ['find', 'results', 'lookup'],
  schemaVersion: 1,
  category: 'navigation',
  placeholder: 'Add the words for the search box.',
  fields: {
    label: {
      type: 'text',
      inline: true,
      max: 80,
      label: 'Question',
      description: 'The words above the search box.',
      example: 'What are you looking for?',
      searchable: false,
      semantics: { role: 'none' },
    },
    placeholder: {
      type: 'text',
      max: 80,
      label: 'Hint inside the box',
      description: 'Shown in the empty box.',
      example: 'Search the site',
      searchable: false,
    },
    buttonLabel: {
      type: 'text',
      inline: true,
      searchable: false,
      max: 30,
      label: 'Button label',
      description: 'The words on the search button.',
      example: 'Search',
    },
    emptyText: {
      type: 'text',
      inline: true,
      searchable: false,
      max: 200,
      label: 'No-results message',
      description: 'Shown when nothing matches. Say what a visitor can try next.',
      example: 'Nothing matches. Try a shorter word.',
    },
  },
}

export default schema
```

Save as `src/blocks/SearchBlock.tsx`:

```tsx
'use client'

import { annotatorOf, type BlockProps, vitrantAddressOf, vitrantPageOf, useVitrantPublicConfig, useVitrantSearch, isEditMode } from '@vitrant/react'
import { type FormEvent, type ReactNode, useEffect, useRef, useState } from 'react'
import SiteLink from '../components/SiteLink.tsx'
import { wordsOf } from '../vitrant/words.ts'
import { domIdOf, textOf } from './values.ts'

export default function SearchBlock(props: BlockProps): ReactNode {
  const { node, context } = props
  const config = useVitrantPublicConfig()
  const annotate = annotatorOf(props)
  const editing = isEditMode(context)
  const words = wordsOf(context.locale)
  const search = useVitrantSearch(context.locale, vitrantAddressOf(vitrantPageOf(context)))
  const [text, setText] = useState('')
  const started = useRef(false)
  useEffect(() => {
    if (started.current) {
      return
    }
    started.current = true
    const query = new URLSearchParams(window.location.search).get('q') ?? ''
    if (query.length > 0) {
      setText(query)
      void search.run(query)
    }
  }, [search])
  if (config.search.mode === 'off' && !editing) {
    return null
  }
  const inputId = domIdOf(context.occurrenceId, 'words')
  const answer = search.answer

  function submit(event: FormEvent<HTMLFormElement>): void {
    event.preventDefault()
    if (!editing) {
      void search.run(text)
    }
  }

  return (
    <section {...annotate()}>
      <form onSubmit={submit}>
        <label htmlFor={inputId} {...annotate('label')}>
          {textOf(node.props['label'])}
        </label>
        <input
          id={inputId}
          type="search"
          name="q"
          value={text}
          placeholder={textOf(node.props['placeholder'])}
          onChange={(event) => setText(event.target.value)}
        />
        {editing ? (
          <span className="button">
            <span {...annotate('buttonLabel')}>{textOf(node.props['buttonLabel'])}</span>
          </span>
        ) : (
          <button className="button" type="submit">
            {textOf(node.props['buttonLabel']) ?? words.search}
          </button>
        )}
      </form>
      {editing ? <p {...annotate('emptyText')}>{textOf(node.props['emptyText'])}</p> : null}
      <div aria-live="polite">
        {search.pending ? <p>{words.searching}</p> : null}
        {search.failed ? <p>{words.searchFailed}</p> : null}
        {!search.pending && answer?.available === false ? <p>{words.searchUnavailable}</p> : null}
        {!search.pending && answer?.available === true && answer.hits.length === 0 ? <p>{textOf(node.props['emptyText'])}</p> : null}
        <ul>
          {(answer?.hits ?? []).map((hit) => (
            <li key={hit.path}>
              <SiteLink mode={context.renderMode} href={search.hrefOf(hit)}>
                {hit.title}
              </SiteLink>
              {hit.summary === undefined ? null : <p>{hit.summary}</p>}
            </li>
          ))}
        </ul>
      </div>
    </section>
  )
}
```

The search button needs two markups, as the send button of [Forms](#forms) does. The edit page shows no results, so the block draws `emptyText` there for the editor to type into. In edit mode, it shows the stored values alone, without a fallback.

Each text of the schema has `searchable: false`. Else the search page is a hit for the words of its own hint. A new manifest does not build the index again: after you change `searchable`, change one page in each language and publish it.

Text and rich text fields are in the index with weight 1. `searchable` in a template or block schema changes the weight or leaves a field out.

### File addresses

An editor can give a file of the media library a fixed address, under **Files**. Your frontend needs no code. The proxy redirects or streams the file. [core/delivery.md](core/delivery.md#file-routes) gives the rules.

### Redirects

The proxy answers the redirects of **Redirects** and the redirects that Vitrant creates when a page moves. Your frontend needs no code. Do not add the same redirects to `next.config.ts`. A static export cannot answer them.

### The head

The integration writes the title, the description, the robots rule, the canonical link, the language alternates, and the Open Graph tags from the entry. You write only `state.head.script` (structured data) with `StructuredData`.

- To change what appears, change the template fields. [core/delivery.md](core/delivery.md#the-head-of-a-page) names them.
- Canonical links, alternate language links, and the sitemap need the site address. Set **Site address** in the admin. Use `VITRANT_SITE_URL` only for a staging or local host.
- Do not write a second `title` or canonical link in a block.
- Keep `src/app/favicon.ico` for the icon.

### Sitemap and robots

These two routes are yours. The proxy does not touch them.

```ts file=src/app/sitemap.xml/route.ts
import { vitrantSitemapEntries } from '@vitrant/react/next'
import { sitemapXml } from '../../sitemap/sitemap-files.ts'

/**
 * Answers the sitemap of this deployment: the published pages of the languages it serves, with their language versions.
 */
export async function GET(request: Request): Promise<Response> {
  return new Response(sitemapXml(await vitrantSitemapEntries(request)), {
    headers: { 'content-type': 'application/xml; charset=utf-8', 'cache-control': 'public, max-age=300' },
  })
}
```

```ts file=src/app/robots.txt/route.ts
import { vitrantSiteOriginOf } from '@vitrant/react/next'
import { robotsText } from '../../sitemap/sitemap-files.ts'

/**
 * Answers robots.txt: it keeps the tools out of search results and names the sitemap of this deployment.
 */
export async function GET(request: Request): Promise<Response> {
  return new Response(robotsText(await vitrantSiteOriginOf(request)), {
    headers: { 'content-type': 'text/plain; charset=utf-8', 'cache-control': 'public, max-age=300' },
  })
}
```

```ts file=src/sitemap/sitemap-files.ts
import type { VitrantSitemapEntry } from '@vitrant/react'

const XML_ESCAPES: Readonly<Record<string, string>> = { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&apos;' }

/**
 * Escapes the five characters that XML reserves, so an address with a query cannot break the element around it.
 */
export function escapeXml(text: string): string {
  return text.replace(/[&<>"']/g, (character) => XML_ESCAPES[character] ?? character)
}

/**
 * Writes the sitemap of a deployment: one `url` for each page, with the date it was published and one `xhtml:link` for
 * each language version. A site with no page gets a valid file with no `url`.
 */
export function sitemapXml(entries: readonly VitrantSitemapEntry[]): string {
  const urls = entries.map((entry) =>
    [
      '  <url>',
      `    <loc>${escapeXml(entry.loc)}</loc>`,
      ...(entry.lastModified === undefined ? [] : [`    <lastmod>${escapeXml(entry.lastModified)}</lastmod>`]),
      ...entry.alternates.map(
        (alternate) => `    <xhtml:link rel="alternate" hreflang="${escapeXml(alternate.hreflang)}" href="${escapeXml(alternate.href)}" />`,
      ),
      '  </url>',
    ].join('\n'),
  )
  return [
    '<?xml version="1.0" encoding="UTF-8"?>',
    '<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9" xmlns:xhtml="http://www.w3.org/1999/xhtml">',
    ...urls,
    '</urlset>',
    '',
  ].join('\n')
}

/**
 * Writes `robots.txt`. It keeps the tools of Vitrant out of search results and names the sitemap when the deployment
 * knows its origin.
 */
export function robotsText(origin: string | undefined): string {
  return [
    'User-agent: *',
    'Disallow: /_vitrant/',
    'Disallow: /admin/vitrant-not-found/',
    'Allow: /',
    ...(origin === undefined ? [] : [`Sitemap: ${origin.replace(/\/+$/, '')}/sitemap.xml`]),
    '',
  ].join('\n')
}
```

```ts
function vitrantSitemapEntries(request?: Request): Promise<{ loc: string; lastModified?: string; alternates: { hreflang: string; href: string }[] }[]>
function vitrantSiteOrigin(request: Request): string | undefined
function vitrantSiteOriginOf(request: Request): Promise<string | undefined>
```

Always use `vitrantSiteOriginOf()`. It works with one site and several sites.

`vitrantSitemapEntries()` lists pages that are hidden from search engines too, and an entry holds no robots value. Leave such pages out in your route. For pages that you know, filter by `path`. For the results page of the search, take the path from the configuration: `(await vitrantSitemapEntries(request)).filter((entry) => entry.path !== vitrantPublicConfig().search.resultsPath)`. To follow the **Robots** field that an editor sets, make a source with `createApiContentSource({ baseUrl, siteId })` of `@vitrant/react`, and pass the entries through `indexableEntries()` of [core/delivery.md](core/delivery.md#the-sitemap).

Check: open `/sitemap.xml` and `/robots.txt`.

## Record sources

Read this when an editor must pick a record of your own system, for example a product, in a `record` field. The page shows the current values of the record on each request, and no publish is needed when they change. The example project has a worked example: `src/vitrant/sources.ts`, `src/blocks/ProductBlock.*` for one record, and `src/blocks/ProductRow.*` for a list with `max`. [core/delivery.md](core/delivery.md#record-sources) holds the model.

Do the steps in this order.

1. Write the sources file, `src/vitrant/sources.ts`. Each export is a source, and the export name is its id.

```ts file=src/vitrant/sources.ts
import { defineSource } from '@vitrant/react/server'
import { type ProductValues, productsFileOf, readProducts } from './products-file.ts'
...
export const products = defineSource<ProductValues>({
  label: { one: 'product', other: 'products' },
...
  get: (ids) => {
    const found = readProducts(productsFileOf(process.env, process.cwd())).filter((product) => ids.includes(product.id))
...
})
```

`search` returns `{ id, title, subtitle?, image? }` rows for the picker. `get` returns `{ items }`, an object that holds the values of each id it knows. An id it does not know is left out. Add `maxAge` (whole seconds) to the answer of `get` when a page may keep its values only for that time. Add `previews`, a map of id to `{ title, subtitle?, image? }`, so a picked record shows its picture and second line in the admin after a reload. The render of a page ignores `previews`. Import with the file extension (`./products-file.ts`), because Node loads this file in development without the build of Next. For the same reason the file cannot use the alias `@/`.

2. In production, open Settings, under Extensions, and connect the address `<your site>/_vitrant/extension`. Vitrant makes the signing secret and shows it once.
3. Set that secret as `VITRANT_EXTENSION_SECRET` in the environment of the server, and restart the server. Without the secret, every call to `/_vitrant/extension` answers 404, and the server log has one line that names `VITRANT_EXTENSION_SECRET`. Never write the secret in `next.config.ts`: `withVitrant()` stops the build for the option `extensionSecret`.
4. In development, start `next dev` with `VITRANT_MANIFEST_TOKEN` set. The integration connects the sources with no address and no secret. A save of the sources file shows in Settings, under Extensions, about one second later. Add the file while `next dev` runs, and restart `next dev` once. The pictures of the records get their thumbnails from the port of `next dev`: the value of `-p`, else the variable `PORT`, else 3000.
5. Add a `record` field to a block schema with `source: 'products'`. The value of the prop is `RecordValue<T> | null`. Show your own text for `null`: a record that is late (more than `recordDeadlineMs`, 2000 by default), fails, or is gone gives `null`.

```ts file=src/blocks/ProductBlock.schema.ts
    product: {
      type: 'record',
      source: 'products',
      required: true,
...
    },
```

6. Format money and dates with the language and the country of the site (`formatTagOf()`), not with a fixed language or currency. The example block reads the currency from the record.
7. In the editor, the prop holds the stored value `{ source, id, label }` until the values arrive, and keeps it when a source fails. Read `values` only when it is there, and show `label` until then. The example block does this in `src/blocks/product-card.ts`.

How it works:

- The ninth alias, `vitrant-sources`, points at the first of `sources.ts`, `sources.mts`, `sources.js`, and `sources.mjs` in `src/vitrant/`. Without such a file, the integration uses a module with no source. `vitrant-next init` writes nothing for it. See [The eight aliases](#the-eight-aliases).
- Each export of the file that has a `search` and a `get` function is a source. The export name is the source id.
- The route file `%5Fvitrant/[...vitrant]/route.ts` already serves `/_vitrant/extension`. Add no route file.
- The catch-all page runs the record step after the rules about the visitor. A page with no `record` place skips it and stays static. Every other page renders for each request.
- With `sites: 'by-address'`, the endpoint belongs to no site. It answers at any host, before the step that finds the site.
- The child process of the development connection loads the sources file with plain Node. So each import needs its extension (`./products-file.ts`), and the file cannot use the alias `@/`, a path alias of `tsconfig.json`, or a syntax that Node cannot remove, such as an enum.
- The record step runs in the same process as the sources. A page makes no HTTP call to read its own records.
- A webhook that lists `site.records-changed` drops the cached render of each page that shows a changed record. See [Set up the publish webhook](#set-up-the-publish-webhook).

A page with a record field renders for each request, so the values are never older than the request. Under Cache Components, `maxAge` caps nothing, because Next sets the `cache-control` of a dynamic page. A cache in front of the server keeps the page for its own window, also when a source gives a shorter `maxAge`. Set that window to the oldest age that a value may have. A static export reads the sources once, at build. A source that fails or is missing then leaves `null` until the next build, with one warning for the page in the build log.

| Option of `withVitrant()` | Default | Effect |
| --- | --- | --- |
| `recordDeadlineMs` | `2000` | The time a page waits for all record sources, from 100 to 30000. A wrong value stops the build |
| `extensionName` | `frontendId` | The name in the description of the endpoint |

## Form destinations

Read this when a form must send its submissions to code of your own frontend, for example to save a reservation in your own system. Your frontend is an extension already when it serves record sources, and it serves form destinations from the same sources file, at the same endpoint, with the same secret. [core/delivery.md](core/delivery.md#a-form-destination-of-the-frontend) holds the model. The example project also has a destination `testbench` and a page `/test-bench`, which testers use. It is a test bench, so do not copy it as a pattern.

Do the steps in this order.

1. Export a form destination from the sources file, `src/vitrant/sources.ts`, beside the sources. The export name is its id. The id uses lowercase letters, digits, `-`, and `.`.

```ts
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

2. Connect the frontend as for record sources, steps 2 to 4 of [Record sources](#record-sources). The alias `vitrant-sources` points at the same file, so the route `/_vitrant/extension`, the description, and the development connection list the form destination with no new wiring. A save of the sources file shows it in Settings, under Extensions, about one second later.
3. In the admin, open **Settings**, **Forms**, add a destination of the kind **Extension**, and pick the frontend and the form destination. The label of the destination shows in the list. **Send test** calls `submit` with `context.test` set to `true`.

What `submit` does:

- `values` holds what the visitor typed, by field name: a text, or `true` or `false` for a checkbox. `context` is `{ siteId, locale, country?, destination, form: { id, name }, entry, path?, submittedAt, test, fields }`.
- It returns `{ message }` to show a sentence to the visitor, or nothing. Both count as sent. `message` is plain text of at most 300 characters, in the language of the page. A longer one is cut.
- It returns `{ refusal }` to refuse, with a sentence that a visitor can act on. The visitor sees it in place of the failure sentence of the form block.
- Vitrant waits 10 seconds for the answer. After that the visitor sees the failure sentence, and nothing is sent again.
- A call with `context.test` set to `true` comes from **Send test** or from `vitrant-extension check`. Store nothing, send nothing, and act on nothing for it.
- Write no value of the visitor in a log, and none in the text of an error.
- A `submit` that throws gives the visitor the failure sentence, and the text of the error never leaves the process.

A static export (`output: 'export'`) has no server, so it has no endpoint and no form destination. A site manager then uses a webhook destination or a standalone extension.

## Delivery modes and caching

Read this when you choose how pages are cached, set up the webhook, or run several servers.

[core/delivery.md](core/delivery.md#delivery-modes) explains the three modes.

| Content | Mode |
| --- | --- |
| Pages that change when an editor publishes | `prerendered` with the webhook |
| Many pages, or pages with listings that change often | `on-demand` |
| Pages that must be new on each request | `server-rendered` |

```ts
delivery: {
  defaultMode: 'prerendered',
  routes: [{ pattern: '/articles/**', mode: 'on-demand' }],
  revalidateSeconds: 300,
}
```

| Key | Type | Default | Effect |
| --- | --- | --- | --- |
| `defaultMode` | `'prerendered' \| 'on-demand' \| 'server-rendered'` | `'prerendered'` | The mode of every path without a rule |
| `routes` | `{ pattern, mode, revalidateSeconds? }[]` | `[]` | Rules by path. `pattern` is an absolute path whose last segment can be `*` or `**`. The most specific rule wins |
| `revalidateSeconds` | `number` | `60` | The age for `on-demand` |

**A deployment for one site takes these rules only from `withVitrant()`.** The card **Delivery** under **Frontend and delivery** holds **Default mode**, **Route rules**, and **Revalidate after**. A change there alone changes nothing on your server. The admin shows a note when the two differ, and offers **Use the frontend's values**. The mode `by-address` takes the rules from the admin.

### What the integration does per mode

| Mode | At build | Cache of the page | Without a webhook |
| --- | --- | --- | --- |
| `prerendered` | The published pages are rendered | Kept until the webhook drops it | A changed page stays old |
| `on-demand` | Nothing | Fresh for `revalidateSeconds`, then renewed in the background. Expires after ten times that, at least 300 seconds | New content after the age |
| `server-rendered` | Nothing | None. The answer is `private, no-cache, no-store, max-age=0, must-revalidate` | Always new |

The integration uses `'use cache'` with the tags `path:<locale>:<path>`, `language:<locale>`, and `menus:<locale>`. You do not write these. A publish drops every cached page of its language.

A page published after the build renders at its first request. The server keeps its list of addresses for `VITRANT_TABLE_TTL_MS` (30 seconds), so a new page can take that long without a webhook.

A page with rules about the visitor is decided on each request, whatever its mode.

### Set up the publish webhook

1. Open the site settings, then **Webhooks**.
2. In the card **Add a webhook**, enter `https://www.example.com/_vitrant/revalidate` as **URL** and press **Add webhook**. With a `basePath`, the URL holds it, such as `https://www.example.com/shop/_vitrant/revalidate`.
3. Keep the default events: **A page goes live**, **A page goes off the site**, **Languages change**, **Redirects change**. A frontend with record sources also needs `site.records-changed` in the events of the subscription.
4. Copy the secret. The admin shows it once.
5. Set it as `VITRANT_WEBHOOK_SECRET` in the environment of the server and restart it. A secret of fewer than 16 characters works, and the server warns. Use 16 or more random characters.
6. Press **Send test**, then **Show deliveries**. The delivery succeeds.
7. Publish a change and reload the page. The change shows.

The API calls only public addresses. For a local or private frontend, the operator of Vitrant must allow it. [core/delivery.md](core/delivery.md#cache-headers-and-revalidation) tells how.

### Several servers

The cache of `'use cache'` belongs to one process. The process that gets the webhook renews at once, and another one keeps its old copy.

| Setup | Do |
| --- | --- |
| One server | Nothing |
| Several servers, `server-rendered` pages | Nothing |
| Several servers, other modes | Send the webhook to each server, or configure a shared cache handler of Next |

A CDN in front must respect `Cache-Control`, and must pass requests with the cookies `vitrant_preview` and `vitrant_assignment` through.

### Static export

A static export is a folder of files. Choose it only when you accept these limits:

| An export has no | Because |
| --- | --- |
| Stored redirects, and redirects for case or trailing slash | There is no proxy |
| Search, forms, and `/_vitrant/menus` | There is no handler |
| Draft previews and launch previews | There is no server |
| `sitemap.xml` and `robots.txt` of the samples | The routes read a request |
| Language in a query parameter | One file per path |
| New content after a publish | You must build again. Point the webhook to the build hook of your host |
| Decisions about the visitor | Every visitor gets the page for no visitor |

An export is its own project folder. Run `vitrant-next init --static` in it. It writes `[[...path]]/layout.tsx`, `[[...path]]/page.tsx`, `(tools)/layout.tsx`, the edit page, the harness page, `src/vitrant/aliases.d.ts`, and `next.config.ts`. The two files that differ from a server project:

```ts
export { generateStaticParams } from '@vitrant/react/next/export-page'
export { default } from '@vitrant/react/next/site-layout'
```

That is `src/app/[[...path]]/layout.tsx`. This is `src/app/[[...path]]/page.tsx`:

```ts
export { default, generateMetadata, generateStaticParams } from '@vitrant/react/next/export-page'
```

`next.config.ts`:

```ts
import { fileURLToPath } from 'node:url'
import { withVitrant } from '@vitrant/react/next'

export default withVitrant({ output: 'export' }, { root: fileURLToPath(new URL('.', import.meta.url)), siteId: 'site', frontendId: 'web' })
```

To share code with a server project, set `blocksDir: '../src/blocks'` and `templatesDir: '../src/templates'`, and re-export your files of `src/vitrant/`.

Build with the API running, because the export lists every published page:

```bash
VITRANT_API_URL=http://127.0.0.1:4400 pnpm exec next build
```

The folder `out/` is the site. With the default `trailingSlash`, Next writes `contact.html`, and your host must serve `/contact` from it. Each language has its own `404.html`. Configure your host to answer it for unknown paths. The edit page is part of the export, so editing on the page works. Send `Content-Security-Policy: frame-ancestors <admin origin>` for `/_vitrant/edit` from your host.

## Rules about the visitor

Read this when editors show blocks to an audience or run experiments.

[core/delivery.md](core/delivery.md#rules-about-the-visitor) describes the rules and the signals. In Next you write no code for them. The integration decides in the proxy and the page.

| Step | Who does it |
| --- | --- |
| Draw the cookie `vitrant_assignment` (90 days, HttpOnly, `SameSite=Lax`) for an experiment, only with consent | `proxy.ts` |
| Send `Cache-Control: private, max-age=0, must-revalidate` | `proxy.ts` |
| Read the signals of the request and decide the page | The catch-all page |
| Decide the menus | `vitrantMenusOf()` |

Pages without rules stay static.

Do these:

1. Set `VITRANT_ASSIGNMENT_SECRET` to a random text of at least 16 characters. Without it every visitor sees the first part of each experiment, and the server warns.
2. For the signals country and segments, set `VITRANT_TRUST_PROXY=true` and `VITRANT_COUNTRY_HEADER` or `VITRANT_SEGMENTS_HEADER`. Your proxy must remove these headers from visitor requests, else a visitor sets them.
3. Give the integration the consent of the visitor, as below. Without it no visitor goes into a part of an experiment.
4. Pass `experiments` of `VitrantPageProps` to `vitrantPageFactsOf()`, as the sample page does.

### Consent for experiments

A visitor goes into a part only with consent, and the default is no. Without it the visitor sees the first part and gets no `vitrant_assignment` cookie. Ask the user for the look and the words of the banner, or for the consent tool that the site has. The cookie `site_consent` is an example.

1. The store. Save the module of [core/delivery.md](core/delivery.md#consent) as `src/components/consent.ts`, with `'use client'` as its first line. Import `createSessionConsent` and `VitrantConsentHook` from `@vitrant/react` in it.
2. The banner. It has no look of its own. `RootLayout` of [Set up the project](#set-up-the-project) draws it. Save as `src/components/CookieBanner.tsx`:

```tsx
'use client'

import { type ReactNode, useEffect, useState } from 'react'
import { asksForConsent, storeConsent } from './consent.ts'

export default function CookieBanner(props: { readonly question: string; readonly yes: string; readonly no: string }): ReactNode {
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

3. The server. Set `VITRANT_ASSIGNMENT_CONSENT_COOKIE=site_consent` in the environment of the server. The cookie counts as yes with the value `yes`, `true`, `granted`, `accepted`, or `1`, in any case. Every other value is no.
4. The embeds. `SiteProviders` gives `createLinkedConsent()` to `VitrantConsentContext`. Without this, each embed still asks on its own.

A server that has `VITRANT_ASSIGNMENT_SECRET` and no `VITRANT_ASSIGNMENT_CONSENT_COOKIE` warns once at start.

A block reads the parts with `context.experiments`, for example to report them to your analytics from a client component in production mode.

- Never cache pages with rules in a shared cache.
- Never rebuild a rule in your own code.

Check: show a block to one audience, publish, and request the page with and without the signal. For an experiment, load the page in a private window: no `vitrant_assignment` cookie. Choose yes in the banner and load it again: the cookie is set.

## Several sites

Read this when one organization runs more than one site on your code.

[core/delivery.md](core/delivery.md#several-sites) compares the two ways.

| Way | Choose it when |
| --- | --- |
| One deployment for each site, with its own `VITRANT_SITE_ID` | The sites deploy on their own or differ in code |
| One deployment for all sites, `sites: 'by-address'` | The sites share the code and new sites must work without a deploy |

In the mode `by-address`:

- Set `sites: 'by-address'` in `withVitrant()` or `VITRANT_SITES` at build. `siteId` then has no effect, because the address of the request picks the site.
- Each site names its address under **Site address**. A site can have a path after the domain.
- Remove `basePath`. A static export cannot use this mode.
- Behind a proxy, set `VITRANT_TRUST_PROXY=true` and forward the host.
- Add one webhook in each site, all to the same server.
- The server reads one `VITRANT_WEBHOOK_SECRET`, and the admin makes a different secret for each webhook. So today only the calls of one webhook pass, and the calls of the others answer 401. This is a limit of the product. See [core/delivery.md](core/delivery.md#one-webhook-secret-for-several-sites).

Your code must follow these rules:

| Place | Write |
| --- | --- |
| `EntryPage`, `NotFound`, `PreviewEnd` | `site ?? vitrantPublicConfig()` |
| `vitrantPageFactsOf()` | `vitrantPageFactsOf(state, experiments, site)` |
| A client component | `useVitrantPublicConfig()` |
| A path from a listing | `vitrantPageOf(context)?.basePath` before it |
| `robots.txt` | `await vitrantSiteOriginOf(request)` |
| `sitemap.xml` | `vitrantSitemapEntries(request)` |

| A request | Answer |
| --- | --- |
| A host that no site has | 404 `No site answers at this address.` |
| A site that is not available | 503 `This site is not available.` |

Add a test host with `VITRANT_SITE_OVERRIDES='{"localhost:3000":"my-site"}'`. Two sites on one host share cookies.

## Build, manifest, and CI checks

Read this when you set up CI or when the manifest push fails.

The manifest is the list of your blocks and templates. The admin builds its editor from it. [core/content-model.md](core/content-model.md#the-manifest) describes it.

### What the build does

1. It finds each `*.schema.ts` and `*.schema.json` in the blocks and templates folders.
2. It loads the schema files with Node, in a child process.
3. It checks the manifest. A lint error stops the build.
4. It writes `src/vitrant/generated/`: `registry.ts`, `manifest.json`, and `json-schema/`.
5. Next compiles your app.
6. With `pushManifest`, it sends the manifest and activates it.

A schema file must be loadable by Node alone: import only types, `@vitrant/react`, and your own plain files with their `.ts` extension. No path aliases, no CSS, no components.

### Push the manifest

Push in the pipeline that deploys production:

```bash
VITRANT_PUSH_MANIFEST=true VITRANT_DEPLOYMENT_ID="$GIT_COMMIT" VITRANT_MANIFEST_TOKEN="$MANIFEST_TOKEN" pnpm exec next build
```

The log says `[vitrant] Vitrant manifest <id> pushed to <address>`. The API refuses a manifest that would break published content. [core/content-model.md](core/content-model.md#schema-changes) tells how to change a schema safely, and [core/content-model.md](core/content-model.md#the-promotion-gate) what blocks a push.

- Push only the deployment that goes live. A push from a branch changes the editor for everybody.
- Deploy the frontend that has the blocks before editors use them.
- Raise `schemaVersion` as the schema change rules say.

### Checks in CI

Save as `scripts/lint-manifest.ts`:

```ts
import { readFile } from 'node:fs/promises'
import { formatLintReport, lintManifest } from '@vitrant/devkit'

const manifest: unknown = JSON.parse(await readFile(new URL('../src/vitrant/generated/manifest.json', import.meta.url), 'utf8'))
const report = lintManifest(manifest)
console.log(formatLintReport(report))
process.exitCode = report.errors + report.warnings > 0 ? 1 : 0
```

```bash
VITRANT_LOCALES=en,de pnpm exec next build
pnpm exec tsc --noEmit
node scripts/lint-manifest.ts
```

`en,de` is an example. Name the languages of your site, or leave `VITRANT_LOCALES` out and give CI a `VITRANT_API_URL` that it can reach.

The build stops on lint errors by itself. The script also fails on warnings. A clean run prints `Manifest lint: no findings.` [core/content-model.md](core/content-model.md#lint-budgets-and-ci-checks) describes the rules.

Run `next build` first: it writes the manifest and the types that `tsc` reads.

## Deploy

Read this when you put the site on a server.

| Target | Setting |
| --- | --- |
| A Node server | `next build`, then `next start` |
| A container | `output: 'standalone'` in the Next configuration, then `node server.js` |
| Static hosting | [Static export](#static-export) |

For a container, pass the Next configuration as the first argument:

```ts
export default withVitrant({ output: 'standalone' }, { root: fileURLToPath(new URL('.', import.meta.url)), siteId: 'site', frontendId: 'web' })
```

A `Dockerfile` for a single project:

```text
# syntax=docker/dockerfile:1
FROM node:24-slim AS build
WORKDIR /app
RUN corepack enable
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
RUN pnpm install --frozen-lockfile
COPY . .
ARG VITRANT_API_URL
ARG VITRANT_SITE_ID
RUN pnpm exec next build

FROM node:24-slim
WORKDIR /app
ENV NODE_ENV=production HOSTNAME=0.0.0.0 PORT=3000
COPY --from=build --chown=node:node /app/.next/standalone ./
COPY --from=build --chown=node:node /app/.next/static ./.next/static
COPY --from=build --chown=node:node /app/public ./public
USER node
EXPOSE 3000
CMD ["node", "server.js"]
```

Check that the Node version of the image is 24.24.0 or later. Add `.env*`, `node_modules`, and `.next` to `.dockerignore`. Give the build `--build-arg VITRANT_API_URL=<address>` and `--build-arg VITRANT_SITE_ID=<id>`, so it reads the languages and countries of the site. For a build that cannot reach the API, add `ENV` lines for `VITRANT_LOCALES`, `VITRANT_DEFAULT_LOCALE`, `VITRANT_LOCALE_PREFIX`, and `VITRANT_COUNTRIES` with the values of the site, and give the server `VITRANT_SITE_URL` with the **Site address** of the site.

```bash
docker run -p 3000:3000 -e VITRANT_API_URL=https://vitrant.example.com -e VITRANT_SITE_ID=site -e VITRANT_ADMIN_ORIGINS=https://vitrant.example.com -e VITRANT_WEBHOOK_SECRET=<secret> my-site
```

- Never pass the manifest token as a build argument or `ENV`, because the image keeps it. Push the manifest in a CI step.
- An image built without the API prerenders no page. Each page renders at its first request.
- The server reads `VITRANT_API_URL`, `VITRANT_SITE_ID`, `VITRANT_ADMIN_ORIGINS`, and the secrets again at start, so one image can run in several environments. Languages and delivery rules stay as built.

### A site below a path

The Vitrant field **Path after the domain** (card **Site address** in **Settings**, **Sites**) is the source of truth. Set `basePath` of `next.config.ts` to the same value, such as `/shop` for the field `/shop`. For an empty field, set no `basePath`. `next build` stops on a difference, `next dev` warns, and a site that cannot be read gives a warning that the base path was not checked. See [core/delivery.md](core/delivery.md#the-base-path).

`formSubmitterOf()`, the revalidation route, and `SiteLink` use the base path. For a plain `a`, add it yourself, as `src/vitrant/addresses.ts` does.

### The server in front

On the server in front:

- Serve HTTPS and set `VITRANT_TRUST_PROXY=true`.
- Forward `Host`, `X-Forwarded-Proto`, and `X-Forwarded-For`.
- Do not add or remove trailing slashes, and do not change the case of paths. Vitrant redirects itself.
- Do not set `X-Frame-Options`. The proxy sends `frame-ancestors` for the edit page.

In the admin, set **Frontend URL** under **Preview** to the public address. [core/delivery.md](core/delivery.md#running-in-production) holds the full checklist.

## Verify your frontend

Read this when you finish a change and before you say that it works.

Run these in order against a running API.

| Step | Do | Expect |
| --- | --- | --- |
| 1 | `pnpm exec next build` and `pnpm exec tsc --noEmit` | No error |
| 2 | `node scripts/lint-manifest.ts` | `Manifest lint: no findings.` |
| 3 | `pnpm exec next start`, open `/` and one inner page | 200, right `<html lang>`, one `h1`, no console error |
| 4 | `curl -s <page> \| grep -c data-vitrant` | `0` for a published page |
| 5 | Open `/does-not-exist` | Status 404 with your 404 page |
| 6 | Open `/sitemap.xml` and `/robots.txt` | Both answer |
| 7 | Open the page in the editor | The canvas looks like the page |
| 8 | Click each block, type into each inline field, add an item to each slot | The content changes at once |
| 9 | Publish | The public page shows the change |
| 10 | Share a preview link of a draft | The notice shows, and the leave link works |
| 11 | Open the built site in every language and country of the site, and use the switch | Each version opens, no broken link. A language without words of your own shows the words of the default language. Dates, numbers, and currencies follow the page. |
| 12 | Send each form | It arrives at the destination |
| 13 | Search a word of a published page | The page is a hit |
| 14 | Read each heading, button, label, and menu link at 360, 390, 768, 1024, 1280, 1440, and 1920 px, and search your CSS for `break-all` and `anywhere` | No word breaks inside them at any width from 360 px to 1920 px. They have no `word-break: break-all` and no `overflow-wrap: anywhere`. Set `hyphens: auto` only on body text in a language that needs it, with a `:lang()` selector such as `:lang(de)`. Never set it on a heading, button, label, or link. |

Then check the layout as [Look and layout](core/editing.md#look-and-layout) says: each slot with each count up to its maximum, each table at 390 px, and the 404 page.

Check each block with: no content, only required fields, very long words, a missing image, an unpublished link target, and two copies on one page. [core/editing.md](core/editing.md#verify-your-frontend) and [core/integration.md](core/integration.md#markup-rules-and-how-to-check-them) hold more checks.

## Troubleshooting

Read this when a build stops, a log line appears, or a page answers something you did not expect.

### The build or the dev server stops

| Message | Cause | Fix |
| --- | --- | --- |
| `The project has no page component for Vitrant. Write src/vitrant/EntryPage.tsx, a server component that receives VitrantPageProps and draws the snapshot of the page.` | `EntryPage.tsx` is missing | Write it |
| `The project has a layout at the top of its app folder. ...` | `app/layout.tsx` exists | Delete it and write `src/vitrant/RootLayout.tsx` |
| `The project has a page at the top of its app folder: <names>. ...` | `app/page.tsx` exists | Delete it |
| `The project lacks N route file(s) that the Vitrant integration needs. ...` | Route files are missing | Run `pnpm exec vitrant-next init` |
| `The project has route files of an earlier version of the integration. ...` | Old route files remain | Delete the named files |
| `The languages of site "<id>" could not be read from the content API at <url>: <reason>. ...` | The API or the site is not there. `next dev` adds `Until then this run serves English alone.` | Start the API and create the site, or set `VITRANT_LOCALES` to the languages of the site |
| `Site "<id>" does not exist in Vitrant at <url>. Create the site in the admin, or check "siteId" and VITRANT_API_URL.` | Wrong site id | Correct `siteId` |
| `Block "x" has the schema <path> but no component <path>.` | A component is missing | Add it, or remove the schema |
| `Block "<type>": <file> only re-exports the client component <target>. ...` | A re-export of a client component | Put `'use client'` and the component in the block file |
| `The manifest has lint errors. Fix the schemas named above.` | Schema rules are broken | Read the lines above |
| `The manifest is not valid:` then `<path>: <message>` | A schema has a wrong key or value | Correct that path |
| `The option "countries" is not valid: ...` | Wrong countries | Correct the option |
| `The Vitrant field "Path after the domain" of site "x" is "/shop", and basePath is "/". The two values must be equal. ...` | The base path differs. A build stops, `next dev` warns | Set `basePath`, or the field, see [A site below a path](#a-site-below-a-path) |
| `The base path was not checked, because site "x" could not be read from the content API at <url>: ...` | The API is down or the site is missing | Compare the two values by hand |
| `Site Design is for the theme library only. Remove the "design" option from the options of withVitrant().` | A `design` option | Remove it |
| `The option "webhookSecret" of withVitrant() is not supported, ...` or the same for `trustProxy` | The option is set | Remove it, and set the variable at server start |
| `The delivery configuration is not valid: ...` | A wrong rule | A route pattern is an absolute path whose last segment may be `*` or `**` |
| `"x" is not a usable origin allowlist entry. Use the form "https://host[:port]".` | A wrong admin origin | Write an origin without a path |
| `The Vitrant module needs at least one admin origin. ...` | An empty list | Set `VITRANT_ADMIN_ORIGINS` |
| `<VAR> is "x". Set it to "api" to read the content API or to "snapshot" to read the snapshot store.` | Wrong `VITRANT_SOURCE` | Use `api` or `snapshot` |
| `<VAR> is "x". Set it to one of "always", "never", "non-default".` | Wrong `VITRANT_LOCALE_PREFIX` | Use one of these |
| `VITRANT_COUNTRIES is not JSON. ...` or `... is not a list of countries: ...` | Wrong JSON | Write a list of countries |
| `The option "sites" is "x". ...` or `The variable VITRANT_SITES is "x". ...` | A wrong mode | Use `by-address` or remove it |
| `The mode "by-address" gives each site the address it has in its record, so the base path of Next must be empty. ...` | `basePath` is set | Remove it |
| `A static export holds one site, ...` | Export with `by-address` | Remove one of the two |
| `VITRANT_SITE_OVERRIDES is not a JSON object. ...`, `<name> is not an object. ...`, or `<name>: the entry "<key>" must name a site ...` | Wrong overrides | Write `{"host": "site-id"}` |
| `A prerendered page is one file per path, so a parameter cannot choose its language. ...` | A query parameter with an export | Keep the language in the path, or use a server |
| `The generation stopped, because <source> did not list the published pages of site "x" ...` | An export without the source | Start the API |
| `The generation stopped, because <source> lists no published page of site "x" ...` | Nothing is published | Publish the site |
| `Error occurred prerendering page "<path>"` (Next) | A block or your page throws | Run `next dev`, open the page, fix the error |
| `The project sets adapterPath itself, so the manifest is not pushed after the build. ...` | Your configuration sets `adapterPath` | Remove it, or push with `pushManifest()` of `@vitrant/devkit` |
| `Pushing the manifest needs the manifest token. ...` | No token | Set `VITRANT_MANIFEST_TOKEN` |
| `The API refused the manifest with status <status>. <blockers>` | The promotion gate or the token | Fix the named schemas |
| `The Vitrant command that follows the build failed. The sentence above names the reason.` | The push or export step failed | Read the line above |
| `The export folder <folder> holds no index.html yet. ...` | The export step ran too early | Run `vitrant-next after-build --project <folder>` |
| `Next wrote no page for the 404 file <file>. ...` | A page of the export is missing | Check that route files are as `init --static` writes them |

### Code throws

| Message | Cause | Fix |
| --- | --- | --- |
| `The public configuration of Vitrant is missing. ...` or `... is broken. ...` | `vitrantPublicConfig()` runs without `withVitrant()`, such as in a unit test | Wrap `next.config.ts`. In tests, set `NEXT_PUBLIC_VITRANT_CONFIG` |
| `The build configuration of Vitrant is missing. ...` or `... is broken. ...` | The server runs a build without `withVitrant()` | Build again |
| `The block context was not built by the Vitrant adapter. Render the block through VitrantNodeList or VitrantSlot.` | A block was called with a context you made | Render through the adapter |
| `vitrantMenusOf() was called outside a page of a site. ...` | The mode `by-address`, outside a page | Call it in a page component |
| `vitrantSettingsOf() was called outside a page of a site. ...` | The same for settings | Call it in a page component |
| `In the mode of several sites a sitemap belongs to the site of a request. ...` | `vitrantSitemapEntries()` without a request | Pass the request |
| `In the mode of several sites the origin belongs to the site of a request. ...` | `vitrantSiteOrigin()` | Use `vitrantSiteOriginOf()` |
| `Minified React error #441` in the browser | A server block threw at request time | Read the server log |

### The server stops at start

Each line starts with `[vitrant] `, and the process exits with code 1.

| Message | Cause | Fix |
| --- | --- | --- |
| `VITRANT_SITE_URL: ...`, `VITRANT_URL: ...`, `VITRANT_COUNTRY: ...` | A wrong address or country | Correct the value |
| `VITRANT_FORMER_LOCALE_PARAMETER: ...` | It equals the current parameter | Remove it |
| `VITRANT_ASSIGNMENT_CONSENT_COOKIE names "x", which is not the name of a cookie.` | A wrong name | Use the cookie name alone |
| `<NAME> is too short. ...` | A short secret | Use 16 characters or more |
| `VITRANT_SIGNAL_MAPPING is not JSON. ...` or `... is not an object ...` | Wrong JSON | Write an object such as `{"campaignSource": {"query": "src"}}` |
| `VITRANT_SIGNAL_MAPPING: "x" is not a signal. ...` | Unknown signal | Use a listed signal |
| `"<signal>" needs ... as text, or null to turn it off.` | A wrong source | Give the source the message names |
| `VITRANT_SIGNAL_MAPPING, VITRANT_COUNTRY_HEADER, or VITRANT_SEGMENTS_HEADER holds a name that is not valid. ...` | A wrong header or query name | Correct the name |

### Log lines

| Message | Cause | Fix |
| --- | --- | --- |
| `The Vitrant manifest is not synced with the API. Set VITRANT_MANIFEST_TOKEN ...` | Dev without a token | Set it, restart |
| `The Vitrant API at <url> did not answer, so the manifest was not synced: <error>. ...` | The API is down | Start it and save a schema |
| `The Vitrant API at <url> does not accept the manifest token, ...` | A wrong or old token | Set the token of this install |
| `The Vitrant API refused manifest <id>. The previous manifest stays active ...` | The change would break content | Read the blockers in the lines around it |
| `The Vitrant manifest could not be rebuilt: ...` | A schema error during dev | Fix the schema |
| `Restart "next dev" to update the page component for <file>.` | An alias file changed | Restart |
| `The published pages could not be listed (<reason>). ...` | A build without the API | Nothing, when intended |
| `The 404 entry of language "x" could not be read: ...` | The same, or no 404 page | Publish a page at `/404` |
| `The file routes of language "x" were not read: ...` | The API did not answer | Check `VITRANT_API_URL` |
| `A page runs an experiment, and VITRANT_ASSIGNMENT_SECRET is not set, ...` | No secret | Set it |
| `[vitrant] VITRANT_ASSIGNMENT_SECRET is set and VITRANT_ASSIGNMENT_CONSENT_COOKIE is not, ...` | Nothing gives consent | Set the variable, see [Rules about the visitor](#rules-about-the-visitor) |
| `[vitrant] VITRANT_WEBHOOK_SECRET is shorter than 16 characters. It works, ...` | A short secret | Use a longer one |
| `The assignment secret has N characters, and it needs at least 16. ...` | A short secret | Make it longer |
| `An image of the block "x" asks for the widths ..., which the API refuses with 400. ...` | A width that is not allowed | Add it to `breakpoints` |

Information lines such as `Vitrant manifest for "web" (...): N blocks, M templates.`, `Vitrant manifest rebuilt: ...`, `Vitrant manifest unchanged: ...`, `Vitrant manifest <id> is active in the API: ...`, `Vitrant manifest <id> pushed to <url>`, and `The 404 page of each language is copied to its 404.html in <folder>.` need no action.

### A request answers an error

| Answer | Cause | Fix |
| --- | --- | --- |
| 503 `The content service does not answer. Try again in a moment.` | The proxy cannot read the source | Check `VITRANT_API_URL` from the server |
| 503 `The content source cannot be reached. Try again in a few seconds.` | A handler cannot read the source | The same |
| 503 `The server does not know its own address. Set VITRANT_INTERNAL_ORIGIN to the origin this server listens on.` | The 404 page cannot be fetched | Set `VITRANT_INTERNAL_ORIGIN` |
| 404 `The locale "x" is not served.` | A handler got a language of no build | Build again after a language change |
| 404 `Not found.` below `/_vitrant/` | No such handler | Check the address |
| 400 `The preview link carries no token.` | An incomplete preview link | Copy the whole link |
| 413 `The call is too large.` | A webhook body over 256 KB | Check the sender |
| 503 `This site has no webhook secret, so it accepts no revalidation. ...` | `VITRANT_WEBHOOK_SECRET` is not set at start | Set it and restart |
| 401 `The call carries no timestamp or signature.` | Not a Vitrant call | Use the webhook of the admin |
| 401 `The timestamp is too old or too new.` | Clocks differ by more than 5 minutes | Fix the clock |
| 401 `The signature does not match.` | Another secret | Set the secret of this webhook |
| 400 `The body is not JSON.` | A changed body | Pass the body unchanged |
| 404 `The call names no site this deployment serves.` | A webhook of another site, mode `by-address` | Check the site |
| 503 `The addresses of the sites could not be read.` or `The site could not be read.` | The API is down | Check it |
| 404 `This address serves original files only.` | A transformed file at a file address | Use the asset address |
| 502 `The file of this address could not be fetched.` | The file cannot be read | Check the API |

The form answers are in [core/delivery.md](core/delivery.md#forms). The relay itself answers `The submission is too large.`, `Send the submission as JSON.`, and `The API gave no readable answer.`

### The editor

| What you see | Cause | Fix |
| --- | --- | --- |
| `The page preview did not load, so you cannot edit on the page. ...` | The admin cannot frame your site | Open **Details for a developer**. Check **Frontend URL**, `VITRANT_ADMIN_ORIGINS`, and `X-Frame-Options` of your server. After a change of `VITRANT_ADMIN_ORIGINS`, restart a server. Build a static export again |
| `This page is the editing surface. Open it from the admin.` | You opened `/_vitrant/edit` alone | Open the entry in the admin |
| `Waiting for the admin. Open this page from the editor.` or `No admin answered. ...` | No message from the admin | Check the origins |
| `The admin refused this frontend: <reason>.` | The admin rejects this build | Read the reason |
| `Connected. Waiting for the page.` | The draft is not there yet | Wait, then reload |
| `Block "<type>" failed to render.` | The component throws | Open the browser console |
| `Unknown block type "<type>"` | The build does not have the block | Build and deploy the frontend that has it |
| `Reference could not be resolved (<reason>).` | The target is gone or not published | Publish or change the reference |
| New blocks are not in the palette | The manifest is not active | Check the terminal lines above, and **Frontends and manifests** |
| A click on a block selects nothing | The root element lacks `annotate()` | Add it |
| Typing on the page loses the cursor | The inline element is replaced on each render | Keep it stable |
| The **Edit photo** dialog says `The page does not mark this picture. This view cannot show where the picture sits on the page. Ask your developer to mark it.` | The element that shows the image field has no field annotation, so the page reports no frame for it | Spread `annotate('image')`, with the key of the field, on the `img`. See [Images](#images). |

### Other symptoms

| What you see | Cause | Fix |
| --- | --- | --- |
| A publish does not show | No webhook, or another server answered | See [Set up the publish webhook](#set-up-the-publish-webhook) |
| A preview link shows the published page | The cookie was blocked | Use HTTPS, or one host name on HTTP |
| Endless requests for a linked page | `optimisticRouting` is on | Remove that key from your configuration |
| `tsc` cannot find `vitrant-blocks` | `src/vitrant/aliases.d.ts` is missing, or no build ran | Run `vitrant-next init` and build |
| The build cannot load a schema | A path alias or an extension is missing in an import | Write relative imports with `.ts` |
| Images answer 401 | The address was changed or built by hand | Use `blockImageOf()` |
| A WebKit browser logs `... due to access control checks` for an `_rsc` request | A prefetch that WebKit cancels | No action |

## API reference

Read this when you need the exact name or signature of an export.

### The command vitrant-next

```bash
vitrant-next init [--static] [--dir <project folder>]
vitrant-next after-build --project <folder> [--out <folder>]
```

| Command or flag | Effect |
| --- | --- |
| `init` | Writes the integration files. It never overwrites or deletes |
| `--static` | Writes the files of a static export |
| `--dir` | The project folder. Default: the working directory |
| `after-build` | Runs the step after a build: the export clean-up and the manifest push. `next build` runs it itself |
| `--project` | Required. The project folder |
| `--out` | The export folder. Default `out` |
| `--help`, or no command | Prints the usage, exit code 0 |

| Exit code | Meaning |
| --- | --- |
| 0 | Done |
| 1 | A file has other content, is old, or is in the way. The output says what to do. For `after-build`: the step failed |
| 2 | Wrong usage |

### @vitrant/react

The tables list the names of the React binding. The entry also exports every name of `@vitrant/core`, such as the schema types, the value guards, and `DEFAULT_ASSET_BASE_URL`. `@vitrant/react/server` exports every name of `@vitrant/core/server`. Import it in server code only. The files of [core/](core/overview.md) describe those names.

Components:

| Name | Props or signature | Note |
| --- | --- | --- |
| `VitrantSnapshotView` | `{ snapshot, registry, renderMode? = 'production', assetBaseUrl? = '/assets', route? = snapshot.path ?? '/', imageWidths?, page?, experiments? }` | Draws an entry with no element around it |
| `VitrantNodeList` | `{ nodes, environment }` | Draws projected nodes |
| `VitrantSlot` | `BlockProps & { name: string; annotated?: boolean }` | Draws a slot |
| `VitrantRichText` | `{ value, components? }` | Rich text |
| `VitrantTable` | `{ value, components? }` | A table |
| `VitrantSiteConfigProvider` | A React provider of `VitrantPublicConfig` | Client. The integration sets it. It also gives the base path to `formSubmitterOf()`. Use it in tests |
| `VitrantConsentContext` | `Context<VitrantConsentHook \| undefined>` | Client |
| `VitrantEmbedProvidersContext` | `Context<Registry<EmbedProvider> \| undefined>` | Client |

Hooks (client components only):

| Name | Signature |
| --- | --- |
| `useVitrantEmbed` | `(address: unknown, options?: VitrantEmbedOptions) => VitrantEmbed` |
| `useVitrantSearch` | `(locale?: string, write?: (address: string) => string) => VitrantSearch` |
| `useVitrantPublicConfig` | `() => VitrantPublicConfig`. The config of the site of the page |
| `useVitrantSiteConfig` | `() => VitrantPublicConfig \| undefined`. Only the provided value |

Page and context:

| Name | Signature |
| --- | --- |
| `vitrantPublicConfig` | `() => VitrantPublicConfig`. Throws without a build configuration |
| `vitrantPageOf` | `(context: BlockContext) => VitrantPageFacts \| undefined` |
| `vitrantPageFactsOf` | `(state: VitrantPageState, experiments?, site?: Pick<VitrantPublicConfig, 'basePath'>) => VitrantPageFacts` |
| `vitrantPreviewStateOf` | `(state: VitrantPageState, place: { path: string; basePath?: string }) => VitrantPreviewState` |
| `vitrantAddressOf` | `(page: Pick<VitrantPageFacts, 'sitePreview'> \| undefined) => (address: string) => string` |
| `vitrantLanguageVersionsOf` | `(context: BlockContext) => readonly { locale, href }[]` |
| `vitrantCountryVersionsOf` | `(context: BlockContext) => readonly { country, locale, href }[]` |
| `snapshotEnvironmentOf` | `(snapshot: EntrySnapshot, options) => VitrantEnvironment` |
| `describeDraftIssues` | `(issues: readonly VitrantDraftIssue[]) => string` |

`vitrantAddressOf()` is for addresses that you build by hand. Links of `resolveLink()` and paths in listings are already right inside a launch preview.

`VitrantPreviewState` is `{ isPreview, leaveUrl, issues, viewedAs?, launch?, sitePreview }`. `isPreview` is true for a draft outside the admin frame.

`VitrantPublicConfig` is `{ siteId, frontendId, deploymentId, defaultLocale, locales, localePrefix, localeParameter?, formerLocaleParameter?, countries?, country?, url?, adminOrigins, assetBaseUrl, fileBaseUrl?, siteUrl?, basePath?, search }`. It reaches the browser and holds no secret.

Blocks, annotations, and registry:

| Name | Signature or content |
| --- | --- |
| `annotatorOf` | `(props: BlockProps) => (field?: string) => AnnotationAttributes` |
| `slotAnnotatorOf` | `(props: BlockProps) => (slot: string) => AnnotationAttributes` |
| `annotationAttributes`, `slotAttributes` | The attribute builders below the two functions above. Use the functions above in blocks |
| `blockErrorAttributes`, `unknownBlockAttributes`, `unresolvedAttributes` | The attributes of the editor placeholders. The adapter uses them |
| `isHiddenNode` | Says if an editor hid a node. `VitrantNodeList` already skips it |
| `createBlockRegistry` | `(registrations: Record<string, { component, client? }>) => BlockRegistry` |
| `mergeBlockRegistries` | `(...registries: BlockRegistry[]) => BlockRegistry` |
| `createImageWidthPolicy` | `(table, warn?) => ImageWidthPolicy`. `vitrant-blocks` already exports one |

You need `createBlockRegistry()` only for a test or a tool of your own. The build writes the registry of your app.

```tsx
import { type BlockProps, createBlockRegistry } from '@vitrant/react'

function Plain({ node }: BlockProps) {
  return <p>{String(node.props['text'] ?? '')}</p>
}

export const testRegistry = createBlockRegistry({ note: { component: Plain } })
```

Values and helpers:

| Name | Signature |
| --- | --- |
| `blockImageOf` | `(props, reference, options?) => VitrantImage \| undefined` |
| `vitrantImageOf` | `(environment, reference, options?, blockType?) => VitrantImage \| undefined` |
| `embedOf` | `(target, granted: boolean, options, grant) => VitrantEmbed`. The pure part of `useVitrantEmbed` |
| `createSessionConsent` | `() => VitrantConsentHook`. Consent for the browser session |
| `formSubmitterOf` | `(context, endpoint?) => (input) => Promise<FormSubmitResult>`. Sends the content path of the entry. The default endpoint is `FORMS_ENDPOINT` below the base path |
| `FORMS_ENDPOINT` | `'/_vitrant/forms'`, below the base path |
| `readFormValues` | `(form) => Record<string, string \| boolean>` |
| `hasText` | `(value: unknown) => value is string` |
| `vitrantSettingsAssetUrl` | `(settings, reference) => string \| undefined` |
| `vitrantSettingsLink` | `(settings, reference) => ResolvedLink \| undefined` |
| `DEFAULT_RICH_TEXT_COMPONENTS`, `DEFAULT_TABLE_COMPONENTS` | The default maps |

Types: `AlternateLink`, `AnnotationAttributes`, `BlockComponent`, `BlockProps`, `BlockRegistration`, `BlockRegistry`, `VitrantConsentHook`, `VitrantCountryVersion`, `VitrantDraftIssue`, `VitrantEmbed`, `VitrantEmbedFrame`, `VitrantEmbedOptions`, `VitrantEmbedState`, `VitrantEnvironment`, `VitrantHead`, `VitrantImage`, `VitrantImageAttributes`, `VitrantImageOptions`, `VitrantLanguageVersion`, `VitrantNodeListProps`, `VitrantPageFacts`, `VitrantPageProps`, `VitrantPageState`, `VitrantPreviewLaunch`, `VitrantPreviewPlace`, `VitrantPreviewState`, `VitrantPublicConfig`, `VitrantRichTextProps`, `VitrantSearch`, `VitrantSlotProps`, `VitrantSnapshotViewProps`, `VitrantTableProps`, `FormElements`, `FormSubmitInput`, `FormSubmitPayload`, `FormSubmitResult`, `ImageWidthPolicy`, `RenderEnvironment`, `RichTextComponents`, `RichTextElement`, `RichTextElementProps`, `SeoHead`, `SeoHeadInput`, `SeoLink`, `SnapshotEnvironmentOptions`, `TableCellProps`, `TableComponents`, `TableHeaderCellProps`, `TablePartProps`.

The binding is the same for a React app without Next. [react.md](react.md) describes it.

### @vitrant/react/edit

Client only. The integration uses it on the edit page. In a Next project you need only `useVitrantMenus` and `useVitrantSettings`.

| Name | Signature or content |
| --- | --- |
| `useVitrantMenus` | `(locale: string) => VitrantMenus \| undefined` |
| `useVitrantSettings` | `(locale: string) => SiteSettings \| undefined` |
| `VitrantEditView` | `{ session: EditSession, site: EditViewSite, registry }`. Draws the tree of an edit session |
| `sessionViewStoreOf` | `(session) => SessionViewStore` |
| `VitrantMenus` | `Record<string, EntrySnapshot>` |
| `EditViewProps` | The props of `VitrantEditView` |
| `EditViewSite` | `{ siteId, locale, route, assetBaseUrl?, headings?, manifest?, imageWidths? }` |
| `SessionView` | `{ roots, properties, experiments, links, assets, assetToken }` |
| `SessionViewStore` | `{ subscribe, getSnapshot }` |

### @vitrant/react/next

For `next.config.ts` and server code.

| Name | Signature |
| --- | --- |
| `withVitrant` | `(nextConfig, options: VitrantNextOptions) => (phase: string) => Promise<NextConfig>` |
| `vitrantMenusOf` | `(locale, options?: { sitePreview?: boolean }) => Promise<VitrantMenus>` |
| `vitrantSettingsOf` | `(locale) => Promise<SiteSettings>` |
| `vitrantSitemapEntries` | `(request?) => Promise<VitrantSitemapEntry[]>` |
| `vitrantSiteOrigin` | `(request) => string \| undefined`. One site only |
| `vitrantSiteOriginOf` | `(request) => Promise<string \| undefined>` |
| `vitrantMetadataOf` | `(head: VitrantHead) => VitrantMetadata`. The Next metadata of a page head, for a page that you build yourself |
| `runVitrantBuild` | `(input: VitrantBuildInput) => Promise<VitrantBuildOutput>`. The build step, for your own tools |
| `VitrantNextOptions` | See [withVitrant](#withvitrant) |
| `VitrantMetadata` | `{ title?, description?, robots?, alternates?: { canonical?, languages? }, openGraph?, other? }` |
| `VitrantOpenGraph` | `{ title?, description?, url?, images?: { url }[] }` |
| `VitrantBuildInput` | `{ settings, deploymentId, env, basePath, log: { info, warn }, deliverySupport?, exported? }` |
| `VitrantBuildOutput` | `{ manifest, discovered, blocks, generatedDirectory, registryPath, manifestPath, written }` |

### @vitrant/react/next/*

You use these only in the one-line route files. Never call them from your code.

| Entry | Exports | Used in |
| --- | --- | --- |
| `next/page` | `default`, `generateMetadata`, `generateStaticParams` | `[[...path]]/page.tsx`, `layout.tsx` |
| `next/site-layout` | `default` | `[[...path]]/layout.tsx` |
| `next/export-page` | `default`, `generateMetadata`, `generateStaticParams` | The export route files |
| `next/tools-layout` | `default` | `(tools)/layout.tsx` |
| `next/edit-page` | `default`, `metadata` | `/_vitrant/edit` |
| `next/harness-page` | `default`, `metadata` | `/_vitrant/harness` |
| `next/live-page` | `default`, `generateMetadata` | `/_vitrant/live` |
| `next/entry-preview-page` | `default`, `generateMetadata` | `/_vitrant/preview/<entry>` |
| `next/site-preview-page` | `default`, `generateMetadata` | `/_vitrant/site-preview` |
| `next/not-found-layout` | `default`, `generateStaticParams` | The 404 layout |
| `next/not-found-page` | `default`, `generateMetadata`, `generateStaticParams` | The 404 page |
| `next/handlers` | `GET`, `HEAD`, `OPTIONS`, `POST` | `%5Fvitrant/[...vitrant]/route.ts` |
| `next/proxy` | `proxy(request: NextRequest): Promise<NextResponse>` | `src/proxy.ts` |
| `next/instrumentation` | `register(): Promise<void>` | `src/instrumentation.ts` |
| `next/aliases` | Types of the eight aliases | `src/vitrant/aliases.d.ts` |
| `next/build-complete` | `default`, a Next adapter | Set by `withVitrant()` |
| `next/default-root-layout`, `next/default-edit-frame`, `next/default-not-found`, `next/default-preview-end`, `next/default-preview-pending` | `default` | Used when your file is missing |

The entry `@vitrant/react/conformance` is for tests of an adapter. A site does not need it.

### The routes

| Route | Answers | Cache | Called by |
| --- | --- | --- | --- |
| `GET /<path>` | A published page, a redirect, a file, or 404 | By delivery mode | Visitors |
| `GET /_vitrant/edit` | The edit page. Query `route`, `locale`, `kind`, `template` | `no-store` | The admin frame |
| `GET /_vitrant/harness?block=<type>[&capture]` | One block. Wherever the route file exists, also in production | `no-store` | You |
| `GET /_vitrant/preview?token=&to=` | 303 with the preview cookie | `no-store` | Preview links |
| `GET /_vitrant/preview/<entry>` | The draft of one entry | `no-store` | The admin and preview links |
| `GET /_vitrant/leave-preview?to=` | 303, removes the cookie | `no-store` | The leave link |
| `GET /_vitrant/site-preview/<address>` | A page of a launch | `no-store` | Launch preview links |
| `GET /_vitrant/live/<path>` | The live page in the admin frame during a preview session | `private, no-store` | The proxy |
| `GET /_vitrant/menus?locale=&edit=1` | `{ menus }` | `no-store` | The edit page |
| `GET /_vitrant/settings?locale=&edit=1` | `{ settings }` | `no-store` | The edit page |
| `GET /_vitrant/search?q=&locale=&limit=` | `{ available, mode, ... hits }` | `no-store` | `useVitrantSearch` |
| `GET /_vitrant/files?locale=` | The file addresses of a language | `no-store` | The integration |
| `GET /_vitrant/assets/<id>/file` | An original file. `HEAD` too | As the API sends it. `no-store` on a 404 or 502 | File addresses |
| `POST /_vitrant/forms` | The answer of the form API. At most 64 KB | `no-store` | `formSubmitterOf` |
| `POST /_vitrant/revalidate` | `{ ok, event, paths, tags }`. At most 256 KB | `no-store` | The webhook of Vitrant |
| `GET /_vitrant/extension`, `POST /_vitrant/extension/record-source/search`, `POST /_vitrant/extension/record-source/get`, `POST /_vitrant/extension/form-destination/submit` | The description of the record sources and form destinations, or their answers. 401 for every refused call | `no-store` | The Vitrant API |
| `GET /admin/vitrant-not-found/<language>` | The source of the 404 answer | Internal | The proxy |

A wrong method answers 405, and `OPTIONS` answers 204 with `Allow`.
