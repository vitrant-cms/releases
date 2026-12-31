# Next: build, deploy, verify, and troubleshoot

This file is one of the topic files of the Next docs. Read [setup.md](setup.md) first. [llms.txt](../llms.txt) says when to read each file.

## Contents

- [Build, manifest, and CI checks](#build-manifest-and-ci-checks)
- [Deploy](#deploy)
- [Verify your frontend](#verify-your-frontend)
- [Troubleshooting](#troubleshooting)

## Build, manifest, and CI checks

Read this when you set up CI or when the manifest push fails.

The manifest is the list of your blocks and templates. The admin builds its editor from it. [core/content-model.md](../core/content-model.md#the-manifest) describes it.

### What the build does

1. It finds each `*.schema.ts` and `*.schema.json` in the blocks and templates folders.
2. It loads the schema files with Node, in a child process.
3. It checks the manifest. A lint error stops the build.
4. It writes `src/vitrant/generated/`: `registry.ts`, `manifest.json`, and `json-schema/`.
5. Next compiles your app.
6. With `pushManifest`, it sends the manifest and activates it.

A schema file must be loadable by Node alone: import only types, `@vitrant/react`, and your own plain files with their `.ts` extension. No path aliases, no CSS, no components.

`next dev` sends the manifest after every schema change when `apiUrl` is a loopback address. For a remote development API, set `VITRANT_SYNC_MANIFEST=true` or set `syncManifest: true` in `withVitrant`. On save, the API activates a compatible schema immediately. The visible admin follows it within a few seconds. The dev server reloads components in the preview frame. If the API refuses a change, the terminal lists the blockers. The previous manifest stays active.

### Push the manifest

Push in the pipeline that deploys production:

```bash
VITRANT_PUSH_MANIFEST=true VITRANT_DEPLOYMENT_ID="$GIT_COMMIT" VITRANT_MANIFEST_TOKEN="$MANIFEST_TOKEN" npx next build
```

The log says `[vitrant] Vitrant manifest <id> pushed to <address>`. The API refuses a manifest that would break published content. [core/content-model.md](../core/content-model.md#schema-changes) tells how to change a schema safely, and [core/content-model.md](../core/content-model.md#the-promotion-gate) what blocks a push.

- Push only the deployment that goes live. A push from a branch changes the editor for everybody.
- Deploy the frontend that has the blocks before editors use them.
- Raise `schemaVersion` only to rename a field with `formerName`, as the schema change rules say.

### Checks in CI

Save as `scripts/lint-manifest.ts`:

```ts file=scripts/lint-manifest.ts
import { readFile } from 'node:fs/promises'
import { formatLintReport, lintManifest } from '@vitrant/devkit'

const manifest: unknown = JSON.parse(await readFile(new URL('../src/vitrant/generated/manifest.json', import.meta.url), 'utf8'))
const report = lintManifest(manifest)
console.log(formatLintReport(report))
process.exitCode = report.errors + report.warnings > 0 ? 1 : 0
```

```bash
VITRANT_LOCALES=en,de npx next build
npx tsc --noEmit
node scripts/lint-manifest.ts
```

`en,de` is an example. Name the languages of your site, or leave `VITRANT_LOCALES` out and give CI a `VITRANT_API_URL` that it can reach.

The build stops on lint errors by itself. The script also fails on warnings. A clean run prints `Manifest lint: no findings.` [core/content-model.md](../core/content-model.md#lint-budgets-and-ci-checks) describes the rules.

Run `next build` first: it writes the manifest and the types that `tsc` reads.

## Deploy

Read this when you put the site on a server.

| Target | Setting |
| --- | --- |
| A Node server | `next build`, then `next start` |
| A container | `output: 'standalone'` in the Next configuration, then `node server.js` |
| Static hosting | [Static export](site.md#static-export) |

The default delivery mode is `prerendered`: the build writes the published pages, and `next start` serves them. A page that must be new on each request needs `server-rendered`. [Delivery modes and caching](site.md#delivery-modes-and-caching) shows how to choose it.

For a container, pass the Next configuration as the first argument:

```ts
export default withVitrant({ output: 'standalone' }, { root: fileURLToPath(new URL('.', import.meta.url)), siteId: 'site', frontendId: 'web' })
```

A `Dockerfile` for a single project:

```text
# syntax=docker/dockerfile:1
FROM node:24-slim AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
ARG VITRANT_API_URL
ARG VITRANT_SITE_ID
RUN npx next build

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

The Vitrant field **Path after the domain** (card **Site address** in **Settings**, **Sites**) is the source of truth. Set `basePath` of `next.config.ts` to the same value, such as `/shop` for the field `/shop`. For an empty field, set no `basePath`. `next build` stops on a difference, `next dev` warns, and a site that cannot be read gives a warning that the base path was not checked. See [core/delivery/addresses.md](../core/delivery/addresses.md#the-base-path).

`formSubmitterOf()`, the revalidation route, and `SiteLink` use the base path. For a plain `a`, add it yourself, as `src/vitrant/addresses.ts` does.

### The server in front

On the server in front:

- Serve HTTPS and set `VITRANT_TRUST_PROXY=true`.
- Forward `Host`, `X-Forwarded-Proto`, and `X-Forwarded-For`.
- Do not add or remove trailing slashes, and do not change the case of paths. Vitrant redirects itself.
- Do not set `X-Frame-Options`. The proxy sends `frame-ancestors` for the edit page.

In the admin, set **Frontend URL** under **Preview** to the public address. [core/delivery/production.md](../core/delivery/production.md#running-in-production) holds the full checklist.

## Verify your frontend

Read this when you finish a change and before you say that it works.

Run these in order against a running API.

| Step | Do | Expect |
| --- | --- | --- |
| 1 | `npx next build` and `npx tsc --noEmit` | No error |
| 2 | `node scripts/lint-manifest.ts` | `Manifest lint: no findings.` |
| 3 | `npx next start`, open `/` and one inner page | 200, right `<html lang>`, one `h1`, no console error |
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

Then check the layout as [Look and layout](../core/editing.md#look-and-layout) says: each slot with each count up to its maximum, each table at 390 px, and the 404 page.

Check each block with: no content, only required fields, very long words, a missing image, an unpublished link target, and two copies on one page. [core/editing.md](../core/editing.md#verify-your-frontend) and [core/integration.md](../core/integration.md#markup-rules-and-how-to-check-them) hold more checks.

## Troubleshooting

Read this when a build stops, a log line appears, or a page answers something you did not expect.

### The build or the dev server stops

| Message | Cause | Fix |
| --- | --- | --- |
| `The project has no page component for Vitrant. Write src/vitrant/EntryPage.tsx, a server component that receives VitrantPageProps and draws the snapshot of the page.` | `EntryPage.tsx` is missing | Write it |
| `The project has a layout at the top of its app folder. ...` | `app/layout.tsx` exists | Delete it and write `src/vitrant/RootLayout.tsx` |
| `The project has a page at the top of its app folder: <names>. ...` | `app/page.tsx` exists | Delete it |
| `The project has a catch-all route at the top of its app folder: <names>. ...` | A file such as `app/[...slug]/page.tsx` stands next to the catch-all page of the integration, and Next refuses two | Delete it, or move the pages of the app under a fixed prefix that the CMS has no pages under, see [The route files](setup.md#the-route-files) |
| `<file> answers every address with at least <n> parts, so the pages of Vitrant at these addresses do not show. ...` | A warning. A catch-all page below a dynamic folder, such as `app/[locale]/[...slug]/page.tsx`, wins against the catch-all page of the integration. A page with one dynamic folder, such as `app/[slug]/page.tsx`, gets `<file> answers every address with one part, such as /about, so every page of Vitrant at the top level is hidden.` A page or route under a fixed prefix, such as `app/blog/[...slug]/page.tsx`, gives no warning | Remove the file, or move the pages of the app under a fixed prefix that the CMS has no pages under. Vitrant then shows no page under that prefix |
| `The project lacks N route file(s) that the Vitrant integration needs. ...` | Route files are missing | Run `npx vitrant-next init` |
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
| `The html element names the language "<tag>" on a page in "<tag>". ...` | `RootLayout` draws a fixed `lang`, and the server could not replace it | Write `<html lang={props.language}>` in `src/vitrant/RootLayout.tsx` |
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
| `Vitrant warning: Block "<label>" (<type>) no longer declares the field "<key>". ...` | A removed or renamed field that entries still hold. The manifest is active | Declare the field again. For a rename, declare `formerName` on the new field and raise `schemaVersion`, see [Rename a field](../core/content-model.md#rename-a-field) |
| `The Vitrant manifest could not be rebuilt: ...` | A schema error during dev | Fix the schema |
| `Restart "next dev" to update the page component for <file>.` | An alias file changed | Restart |
| `The published pages could not be listed (<reason>). ...` | A build without the API | Nothing, when intended |
| `The 404 entry of language "x" could not be read: ...` | The same, or no 404 page | Publish a page at `/404` |
| `The file routes of language "x" were not read: ...` | The API did not answer | Check `VITRANT_API_URL` |
| `A page runs an experiment, and VITRANT_ASSIGNMENT_SECRET is not set, ...` | No secret | Set it |
| `[vitrant] VITRANT_ASSIGNMENT_SECRET is set and VITRANT_ASSIGNMENT_CONSENT_COOKIE is not, ...` | Nothing gives consent | Set the variable, see [Rules about the visitor](site.md#rules-about-the-visitor) |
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

The form answers are in [core/delivery/forms.md](../core/delivery/forms.md#forms). The relay itself answers `The submission is too large.`, `Send the submission as JSON.`, and `The API gave no readable answer.`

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
| `The variant placed here cannot be found: restore it from the trash, or delete this placement.` or another sentence about a [placed variant](../core/editing.md#what-differs-from-the-production-render) | The variant is gone, or variants hold each other | Do what the sentence says |
| New blocks are not in the palette | The manifest is not active | Check the terminal lines above, and **Frontends and manifests** |
| A click on a block selects nothing | The root element lacks `annotate()` | Add it |
| Typing on the page loses the cursor | The inline element is replaced on each render | Keep it stable |
| The **Edit photo** dialog says `The page does not mark this picture. This view cannot show where the picture sits on the page. Ask your developer to mark it.` | The element that shows the image field has no field annotation, so the page reports no frame for it | Spread `annotate('image')`, with the key of the field, on the `img`. See [Images](render.md#images). |

### Other symptoms

| What you see | Cause | Fix |
| --- | --- | --- |
| A publish does not show | No webhook, or another server answered | See [Set up the publish webhook](site.md#set-up-the-publish-webhook) |
| A preview link shows the published page | The cookie was blocked | Use HTTPS, or one host name on HTTP |
| Endless requests for a linked page | `optimisticRouting` is on | Remove that key from your configuration |
| `tsc` cannot find `vitrant-blocks` | `src/vitrant/aliases.d.ts` is missing, or no build ran | Run `vitrant-next init` and build |
| The build cannot load a schema | A path alias or an extension is missing in an import | Write relative imports with `.ts` |
| Images answer 401 | The address was changed or built by hand | Use `blockImageOf()` |
| A WebKit browser logs `... due to access control checks` for an `_rsc` request | A prefetch that WebKit cancels | No action |
