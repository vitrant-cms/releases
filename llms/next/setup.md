# Build a Next frontend

These files together tell you how to build a Next (App Router) frontend for Vitrant with `@vitrant/react` and `@vitrant/react/next`. Read [core/overview.md](../core/overview.md) first, because these files use its words. The files in [core/](../core/overview.md) hold the rules that are the same for every frontend. The Next files together hold every step and every name that is specific to Next.

The Next docs are split into topic files. This file is the first. The others are [page.md](page.md), [blocks.md](blocks.md), [render.md](render.md), [templates.md](templates.md), [site.md](site.md), [ship.md](ship.md), [api-reference.md](api-reference.md). [llms.txt](../llms.txt) says when to read each one.

## Contents

- [What you build](#what-you-build)
- [Requirements](#requirements)
- [Set up the project](#set-up-the-project)
- [Environment variables](#environment-variables)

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

[core/overview.md](../core/overview.md#how-a-request-becomes-a-page) tells how a request becomes a page. [core/editing.md](../core/editing.md#how-edit-mode-works) tells how the admin edits your page.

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
| pnpm | 11 or later | Any package manager works. The commands in these files use pnpm |
| `next` | `~16.4.5` | See the reason below |
| `react`, `react-dom` | `^19.2.0` | The version that `create-next-app` writes fits |
| `@vitrant/react` | 0.38.0 | The version these docs describe. It ships these files |
| `@vitrant/devkit` | The version of `@vitrant/react` | Only for the lint script in CI |
| The Vitrant install | The release that ships these packages | [core/overview.md](../core/overview.md#versions-and-compatibility) |

Why the Next version is pinned to the 16.4 line:

- `withVitrant()` sets `experimental.optimisticRouting` to `false`. Next 16.4 repeats requests without end for a link to an address that Vitrant redirects when that prediction is on. The key is experimental, so a new minor version of Next can change it.
- The integration uses Cache Components (`'use cache'`), `proxy.ts`, and root parameters of this line.
- Versions before 16.4.5 are outside the peer range of the package.

When you move to a newer Next, run the checks in [Verify your frontend](ship.md#verify-your-frontend), and load a page that links to a redirected address. The requests must stop after the page is idle.

### What you need from Vitrant

| Item | Where you get it | Used for |
| --- | --- | --- |
| The address of the API | From the person who runs the install. The default is `http://127.0.0.1:4400` | `VITRANT_API_URL` |
| An account in the admin | From an administrator | Create the site, set the preview address |
| A site | **Sites**, **New site** | `siteId`. Its languages and address are read at build |
| The manifest token | Set `VITRANT_MANIFEST_TOKEN` on the container and the frontend. See the Docker setup in the core overview. | Send the manifest (your blocks and templates) to the API |
| A webhook secret | The admin shows it once when you add a webhook | Renew pages after a publish |

[core/overview.md](../core/overview.md#tokens-secrets-and-where-they-live) says where each secret lives.

## Set up the project

Read this when you create the app or add Vitrant to an app. Do the steps in order. Step 7 checks the whole setup.

A code block whose info string starts with `file=guide/` is a starter file. Save it at the path that the sentence above it names. Do not create a folder `guide`. A code block with `source=init` shows a file that `vitrant-next init` writes.

### 1. Create the app

```bash
pnpm dlx create-next-app@16.4.5 my-site --ts --app --src-dir --import-alias "@/*" --use-pnpm --skip-install --disable-git --no-tailwind --no-eslint --yes
cd my-site
```

The generator writes `next` 16.4.5. Keep the `src` folder. Every path in these files is below it. A project with `app/` at the root works too, then drop the `src/` part of the app paths.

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

Save this as `src/vitrant/EntryPage.tsx`. It is the smallest page that works. [The page and the edit frame](page.md#the-page-and-the-edit-frame) holds the full version.

```tsx file=guide/EntryPage.tsx
import { type VitrantPageProps, VitrantSnapshotView, vitrantAddressOf, vitrantPageFactsOf } from '@vitrant/react'
import type { ReactNode } from 'react'
import { imageWidths, registry } from 'vitrant-blocks'

/**
 * The first page of a project: the published snapshot inside one `main` element. The guide starts from this page.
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

If the editor shows `The page preview did not load`, see [Troubleshooting](ship.md#troubleshooting).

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

A configuration with delivery rules, search, tables, and a collection. The later samples in these files use these options:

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
| `sites` | `'by-address'` | Not set (`VITRANT_SITES`) | One deployment serves every site. See [Several sites](site.md#several-sites) |
| `siteOverrides` | `Record<string, string \| { siteId; country? }>` | Not set (`VITRANT_SITE_OVERRIDES`) | Extra hosts for the mode `by-address` |

Options that every Vitrant frontend has:

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `siteId` | `string` | `'site'` (`VITRANT_SITE_ID`) | The site this deployment shows |
| `frontendId` | `string` | `'web'` | The name of your frontend. It must equal **Frontend id** of the site |
| `source` | `'api' \| 'snapshot'` | `'api'` (`VITRANT_SOURCE`) | Where pages are read from. [core/delivery/sources.md](../core/delivery/sources.md#content-sources) |
| `apiUrl` | `string` | `http://127.0.0.1:4400` (`VITRANT_API_URL`) | The API. A trailing slash is removed |
| `readDeadlineMs` | `number` | `2500` (`VITRANT_READ_DEADLINE_MS`) | How long a visitor's request waits for the API to answer a read, from 100 to 60000. `next build` waits 30000, or this value when it is longer |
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
| `delivery` | `{ defaultMode?, routes?, revalidateSeconds? }` | All `prerendered`, 60 seconds | See [Delivery modes and caching](site.md#delivery-modes-and-caching) |
| `search` | `{ mode: 'off' \| 'published' \| 'server', resultsPath?: string }` | `{ mode: 'off' }` | The site search. See [Search, files, redirects, and the head](site.md#search-files-redirects-and-the-head) |
| `recordDeadlineMs` | `number` | `2000` | The time a page waits for all record sources, from 100 to 30000. See [Record sources](site.md#record-sources) |
| `extensionName` | `string` | `frontendId` | The name in the description of the extensions endpoint |
| `adminOrigins` | `string[]` | Local admin ports and the origin of `apiUrl` (`VITRANT_ADMIN_ORIGINS`) | Which origins can frame the edit page. Form: `https://host[:port]` |
| `requires` | `{ embedProviders?: string[], ... }` | None | What your frontend needs from the install. `requires.embedProviders` is a hard need: a site that does not allow one of these providers refuses your manifest. Leave it out. |
| `collections` | `{ key, label, templates, defaultSort?, columns? }[]` | None | List views in the admin. [core/content-model.md](../core/content-model.md#collections-listings-and-references) |
| `customFieldValues` | `Record<string, () => JsonSchema>` | None | The value shape of a field type, for the generated JSON Schemas. Add the `table` entry when a block has a table |
| `canvasWidth` | `number` | None | The width of the Desktop canvas in the editor |
| `sectionStyles` | `SectionStyleDeclaration[]` | None | [core/content-model.md](../core/content-model.md#layouts-and-section-styles) |
| `samples` | `SampleSetDeclaration[]` | None | Sample content sets. [core/content-model.md](../core/content-model.md#the-manifest) |
| `environment` | `string` | None | The environment the manifest push targets |

`withVitrant()` has no option `design`, `webhookSecret`, `extensionSecret`, or `trustProxy`, and stops the build for each. **Site Design** is for the theme library only. For the others, set `VITRANT_WEBHOOK_SECRET`, `VITRANT_EXTENSION_SECRET`, and `VITRANT_TRUST_PROXY=true` in the environment of the server when it starts.

When you name one of `locales`, `defaultLocale`, `localePrefix`, `localeParameter`, or `countries`, the build reads no language, country, or address from the site. Name every value that you need, and set `siteUrl`.

In the build phase and the dev phase, `withVitrant()` does these things:

1. It checks the project files and stops with a sentence for each problem.
2. It reads the languages and the address of the site from the API, unless you name a language option. A build stops when it cannot. `next dev` warns and continues with English alone. That is a built-in last resort of the package, not a default to keep, see [Where the languages come from](site.md#where-the-languages-come-from).
3. It runs the build step: it finds the blocks and templates, checks the manifest, and writes `src/vitrant/generated/`.
4. It writes `NEXT_PUBLIC_VITRANT_CONFIG` (public) and `VITRANT_BUILD_CONFIG` (server only) into the build.
5. It sets `cacheComponents: true`, `skipTrailingSlashRedirect: true`, `partialPrefetching` (default `true`), and `experimental.optimisticRouting: false` unless your configuration names that key. A static export gets none of the first three.
6. It sets the eight aliases for Turbopack and webpack.
7. It sets `adapterPath` when the manifest is pushed or the output is an export. Do not set `adapterPath` yourself.

In dev, a watcher rebuilds the manifest after each change in the blocks and templates folders.

### The route files

`vitrant-next init` writes these files. You normally do not open them. When one is missing, `next dev` and `next build` stop and print the lines to write.

The catch-all page `[[...path]]` answers every address that the CMS has, so add no catch-all route of your own. A file such as `src/app/[...slug]/page.tsx` or `src/app/(shop)/[[...slug]]/page.tsx` stands at the same level, Next refuses a second catch-all there, and `next dev` and `next build` stop and name the file. A catch-all below a dynamic folder, such as `src/app/[locale]/[...slug]/page.tsx`, builds and wins for its addresses, so the pages of Vitrant there do not show. The build prints a warning that names the file and the addresses. A page with one dynamic folder, such as `src/app/[slug]/page.tsx` or `src/app/(shop)/[slug]/page.tsx`, takes every address with one part, such as `/about`. Next sorts it before `[[...path]]`, so every top-level page of Vitrant is hidden, and the build prints a warning that names the file. Remove the file, or move the pages of the app under a fixed prefix that the CMS has no pages under, such as `src/app/blog/[slug]/page.tsx`. A page or route under a fixed prefix, such as `src/app/blog/[...slug]/page.tsx`, takes the addresses under that prefix from Vitrant and gives no warning. Vitrant then shows no page under that prefix.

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

`vitrant-sources` is a ninth alias, for the sources file. It is optional, and `vitrant-next init` writes no file for it. See [Record sources](site.md#record-sources).

When you add or remove one of the six files in `src/vitrant/` while `next dev` runs, restart it. The manifest still syncs. The terminal says `Restart "next dev" to update the page component for <file>.`

### The file tree of a finished project

This is the tree of the samples in these files.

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
      favicon.ico
    styles/site.css
    sitemap/sitemap-files.ts
    copy/
      site-copy.ts block-copy.ts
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
      menu-content.ts
      page-heading.ts
      preview-notice.ts
      not-found.ts
      preview-end.ts
      site-settings.ts
      generated/                   written by each build, not in git
    components/
      SiteShell.tsx SiteHeader.tsx HeaderMenu.tsx SiteFooter.tsx Brand.tsx
      SkipLink.tsx PageTitle.tsx MessagePage.tsx ErrorPage.tsx
      PreviewNotice.tsx
      SiteLink.tsx
      site-link.ts
      StructuredData.tsx
      SiteProviders.tsx
      <Name>.module.css            the look of a component
    blocks/
      <Name>.schema.ts + <Name>.tsx for each block
      values.ts anchors.ts base-path.ts switch-links.ts current-link.ts published-date.ts
    templates/
      Landing.schema.ts Article.schema.ts seo-fields.ts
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
| `VITRANT_READ_DEADLINE_MS` | No | `readDeadlineMs`, else `2500` | build and start | Milliseconds from 100 to 60000 that a read of the API may wait for an answer. Wins over the option | `4000` |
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
