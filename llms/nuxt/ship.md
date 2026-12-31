# Nuxt: build, deploy, verify, and troubleshoot

This file is one of the topic files of the Nuxt docs. Read [setup.md](setup.md) first. [llms.txt](../llms.txt) says when to read each file.

## Contents

- [Build, manifest, and CI checks](#build-manifest-and-ci-checks)
- [Deploy](#deploy)
- [Verify your frontend](#verify-your-frontend)
- [Troubleshooting](#troubleshooting)

## Build, manifest, and CI checks

Read this when you build for production or set up your CI.

### What a build does

1. Reads the languages of the site from the API, unless your options name them or the build is for several sites.
2. Finds every block and template schema and checks that each block has its component.
3. Builds the manifest and lints it. An error stops the build. A warning prints.
4. Writes `.nuxt/vitrant-manifest.json` and the JSON Schemas.
5. Builds the app. A server build renders no content page. It needs the API for step 1, and for step 6 when you push.
6. With `pushManifest`, sends the manifest to the API and activates it. A refusal stops the build.

`nuxt prepare` reads no site, so `npm install` needs no API.

```bash
VITRANT_PUSH_MANIFEST=true VITRANT_MANIFEST_TOKEN=<token> VITRANT_API_URL=https://vitrant.example.com VITRANT_ADMIN_ORIGINS=https://vitrant.example.com VITRANT_DEPLOYMENT_ID=<commit-id> npm run build
```

To build without the API, set `locales`, `defaultLocale`, and `localePrefix` in the options.

`nuxt dev` sends the manifest after every schema change when the API is on this machine. For a remote development API, set `VITRANT_SYNC_MANIFEST=true` or set `syncManifest: true` in the Nuxt module. On save, the API activates a compatible schema immediately. The visible admin follows it within a few seconds. The dev server reloads components in the preview frame. If the API refuses a change, the terminal lists the blockers. The previous manifest stays active.

### The promotion gate

The API refuses a manifest that makes stored content invalid, and names each entry and field. See [core/content-model.md](../core/content-model.md#the-promotion-gate). Changes such as a new optional field, a new label, a larger limit, a removed field, or a new block type pass. A new type for a field, a tighter limit, a new required field, or a removed block type that entries use is refused when a stored value fails. A higher `schemaVersion` needs a migration, and a migration runs in the API image. A frontend project cannot add one, so keep the version for every change except a rename. A rename with `formerName` on the field and the next `schemaVersion` passes, and Vitrant moves the values itself. See [core/content-model.md](../core/content-model.md#schema-changes).

Changed menus, settings, and templates follow the same rules as blocks.

### The command line

Install `@vitrant/devkit` as a development dependency. It adds the command `vitrant-schema`.

```bash
npm install -D @vitrant/devkit
npx vitrant-schema lint .nuxt/vitrant-manifest.json --strict
npx vitrant-schema push .nuxt/vitrant-manifest.json --api https://vitrant.example.com --frontend-id my-site-web --activate
npx vitrant-schema release-check previous-manifest.json .nuxt/vitrant-manifest.json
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

1. `npm ci`
2. `npm run typecheck`
3. `npm run build`
4. `npx vitrant-schema lint .nuxt/vitrant-manifest.json --strict`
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

```ts file=scripts/check-pages.mjs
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

The build adds the path to the manifest. This script takes a screenshot of every block from the harness. It needs `playwright` as a dev dependency of your project: run `npm install -D playwright` and `npx playwright install chromium`. Then start `nuxt dev` and run the script.

File `scripts/block-images.mjs`:

```ts file=scripts/block-images.mjs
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

A site with no form destination cannot publish a page with a form. Such a site gets the pages without their `form` and `newsletter` blocks, and without the layout blocks that those blocks leave empty. When a page needs other blocks or words there, declare them in the optional `withoutForms` of the set file: `{ "<entry id>": { "properties": {}, "blocks": { "<block id>": [] } } }`. A property value takes the place of the value of the entry. A block list takes the place of the block, and an empty list takes the block out. An install that does not know `withoutForms` refuses the file, so upgrade the CMS before you deploy such a set.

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

The default delivery mode is `prerendered`, and a server build then renders each request without a cache. [Delivery modes and caching](site.md#delivery-modes-and-caching) shows which mode a Node server needs.

The build output is self-contained: copy `.output` to the server. Never build into `.output` while a server serves from it. Build in another folder, then swap and restart.

With `NUXT_VITRANT_SOURCE=snapshot` and `NUXT_VITRANT_SNAPSHOT_DIRECTORY`, the server reads the published files of a standalone install from the same disk. The site then serves while the API is down. Images still come from `assetBaseUrl`.

### A container image

File `Dockerfile`. The build reads the languages from the API, so the build machine must reach it. The image installs from `package-lock.json`, so commit that file.

```text file=Dockerfile
FROM node:24.24.0-trixie-slim AS build
# ... the workdir, the copies of the project, and the install
RUN --mount=type=secret,id=VITRANT_PUSH_MANIFEST,env=VITRANT_PUSH_MANIFEST \
  --mount=type=secret,id=VITRANT_MANIFEST_TOKEN,env=VITRANT_MANIFEST_TOKEN \
  --mount=type=secret,id=VITRANT_API_URL,env=VITRANT_API_URL \
  --mount=type=secret,id=VITRANT_ADMIN_ORIGINS,env=VITRANT_ADMIN_ORIGINS \
  # ... the secrets of the asset base URL and the trust proxy
  --mount=type=secret,id=VITRANT_DEPLOYMENT_ID,env=VITRANT_DEPLOYMENT_ID \
  # ... the secrets of the country, the languages, and the countries
  --mount=type=secret,id=VITRANT_SITE_URL,env=VITRANT_SITE_URL \
# ... the command that builds the site
FROM node:24.24.0-trixie-slim AS runtime
ENV NODE_ENV=production
ENV HOST=0.0.0.0
ENV PORT=3000
RUN groupadd --system site && useradd --system --gid site --home-dir /app --shell /usr/sbin/nologin site
WORKDIR /app
# ... the copy of the built output
USER site
EXPOSE 3000
CMD ["node", ".output/server/index.mjs"]
```

Each gap comment stands for lines that depend on your project. In a project with one package, they are these, in order:

```text
WORKDIR /app
COPY . .
RUN npm ci
```

```text
  npm run build
```

```text
COPY --from=build --chown=site:site /app/.output ./.output
```

The first block goes after the first `FROM` line. The second block is the last line of the `RUN --mount` command, so the command ends with `npm run build`. The third block goes before `USER site`. Add a `.dockerignore` with `node_modules`, `.nuxt`, `.output`, and `.env`.

Pass each value of the build as a BuildKit secret, with `--secret id=<NAME>,env=<NAME>` and one `--mount` line for it. A build argument stays in the history of the image. The secrets of the sample are examples: mount the ones your build reads. Give `VITRANT_WEBHOOK_SECRET` and `VITRANT_ASSIGNMENT_SECRET` at start, never at build. With `VITRANT_PUSH_MANIFEST_AT_START=true` and `VITRANT_MANIFEST_TOKEN` at start, the server pushes and activates the manifest of its build in the background.

### A site below a path

The Vitrant field **Path after the domain** (card **Site address** in **Settings**, **Sites**) is the source of truth. Set `app.baseURL` to the same value with a slash at the end, such as `/shop/` for the field `/shop`. For an empty field, keep `/`.

The build needs the value: set `app.baseURL` in `nuxt.config.ts`, or set `NUXT_APP_BASE_URL` for the build and not only for the start of the server. In the container image above, add `--mount=type=secret,id=NUXT_APP_BASE_URL,env=NUXT_APP_BASE_URL \` to the `RUN --mount` command, and pass the value as the secret `NUXT_APP_BASE_URL`. A build stops on a difference, `nuxt dev` warns, and a site that cannot be read gives a warning that the base path was not checked. See [core/delivery/addresses.md](../core/delivery/addresses.md#the-base-path).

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

Run the commands, then do the admin steps. See also [core/editing.md](../core/editing.md#verify-your-frontend).

### Commands

| Command | Expect |
| --- | --- |
| `npm run typecheck` | No error |
| `npm run build` | No lint error. Read each warning |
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

Test at the widths 360, 390, 768, 1024, 1280, 1440, and 1920. Then check the layout as [Look and layout](../core/editing.md#look-and-layout) says: each slot with each count up to its maximum, each table at 390 px, and the 404 page.

## Troubleshooting

Read this when a build, the server, the canvas, or a page fails.

### Build and development

| Message | Cause | Fix |
| --- | --- | --- |
| `npm warn install-scripts` at an install: `esbuild` not covered by `allowScripts` | npm asks you to decide about each package with an install script. npm 11 runs the script, npm 12 blocks it | The project builds in both cases. To record your decision, run `npm install-scripts approve <pkg>` or `npm install-scripts deny <pkg>` |
| `nuxt typecheck` prints the help text of TypeScript and exits with 1 | The project has no `tsconfig.json` | Write the file of [Set up the project](setup.md#create-the-project-and-install-the-packages) |
| `Block "x" has the schema <file> but no component <file>.` | The component name differs from the schema name | Rename one |
| `<file> answers every address, so no page of Vitrant shows.` | A catch-all page of the app, such as `app/pages/[...slug].vue`, wins against the catch-all page of Vitrant. A page with one dynamic segment, such as `app/pages/[slug].vue`, gets `<file> answers every address with one part, such as /about, so every page of Vitrant at the top level is hidden.` A page under a fixed prefix, such as `app/pages/blog/[...slug].vue`, gives no warning | Remove the file, or move the pages of the app under a fixed prefix that the CMS has no pages under, such as `/blog/[slug]`. Vitrant then shows no page under that prefix. See [The page and the edit frame](page.md#the-page-and-the-edit-frame) |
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
| `Vitrant warning: Block "<label>" (<type>) no longer declares the field "<key>". ...` | A removed or renamed field that entries still hold. The manifest is active | Declare the field again. For a rename, declare `formerName` on the new field and raise `schemaVersion`, see [Rename a field](../core/content-model.md#rename-a-field) |
| `Vitrant manifest unchanged: the API already runs content <hash> ...` | Nothing changed | No action |
| `The manifest has lint errors, so it was not synced. Fix the schemas named above and save again.` | Lint errors in development | Fix them |
| `The Vitrant manifest could not be rebuilt: ...` | A schema failed to load after a change | Read the reason |
| `<path> was added. Restarting, so Vitrant renders the right page component.` (also `removed`) | A file in `vitrant` appeared or left | No action |
| `Pushing the manifest needs the manifest token (VITRANT_MANIFEST_TOKEN).` | `pushManifest` without token | Set it |
| `The API refused the manifest with status <n>. ...` | The push at build failed | Fix the reason in the message |
| `The languages of site "x" could not be read from the content API at <url>: ...` | The API is down or the site is missing | Start the API, create the site, or name `locales`, `defaultLocale`, and `localePrefix` with the values of the site |
| `... Until then this run serves English alone.` | Same, in `nuxt dev`. English is the last resort of the package, not a default | Fix and restart |
| `The option "countries" is not valid: ...` | A wrong country entry | Fix the option |
| `The option "country" names a country the site does not list. ...` or `... a country without a domain. ...` | `country` or `VITRANT_COUNTRY` is wrong | Add the domain under **Country versions**, or remove the option |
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
| `[vitrant] VITRANT_ASSIGNMENT_SECRET is set and no hook "vitrant:visitor-consent" is registered, ...` | Nothing gives consent | Add the plugin of [Rules about the visitor](site.md#rules-about-the-visitor) |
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
| The **Edit photo** dialog says `The page does not mark this picture. This view cannot show where the picture sits on the page. Ask your developer to mark it.` | The element that shows the image field has no field annotation, so the page reports no frame for it | Add `annotate('image')`, with the key of the field, to the `img` with `v-bind`. See [Inline fields](blocks.md#inline-fields). |
| Images answer 400 | A width the API does not serve | Use `breakpoints` |
| Images answer 401 | A URL without signature | Use `useVitrantImage()` |
| Images load locally but not in production | The browser cannot reach `assetBaseUrl` | Set `VITRANT_ASSET_BASE_URL` |
| Publish does not show | No webhook with a cached mode | Connect the webhook |
| The canonical link has no origin | No **Site address** | Set it and build again |
| The old languages stay | Languages are part of the build | Build again |
| A draft does not show on a normal visit | By design | Use the preview |
