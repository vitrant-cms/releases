# Angular: build, deploy, verify, and troubleshoot

This file is one of the topic files of the Angular docs. Read [setup.md](setup.md) first. [llms.txt](../llms.txt) says when to read each file.

## Contents

- [Build, manifest, and CI checks](#build-manifest-and-ci-checks)
- [Deploy](#deploy)
- [Upgrade the packages](#upgrade-the-packages)
- [Verify your frontend](#verify-your-frontend)
- [Troubleshooting](#troubleshooting)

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

For a remote development API, set `VITRANT_SYNC_MANIFEST=true` or set `syncManifest: true` in the development builder. On save, the API activates a compatible schema immediately. The visible admin follows it within a few seconds. The dev server reloads components in the preview frame. If the API refuses a change, the terminal lists the blockers, and the previous manifest stays active.

The dev server excludes the `@vitrant` packages, `cookie`, and `zod` from prebundling. You do not configure this.

The manifest tells the admin which blocks, templates, collections, and abilities your frontend has. Vitrant keeps one active manifest per frontend id. See [The manifest](../core/content-model.md#the-manifest).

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

The API refuses a manifest that would break stored content. Then the old manifest stays active and the build fails with the reasons. See [Schema changes](../core/content-model.md#schema-changes) and [The promotion gate](../core/content-model.md#the-promotion-gate).

### A pipeline

Run these steps on every change.

```bash
npm ci
export VITRANT_LOCALES=en VITRANT_DEFAULT_LOCALE=en
node node_modules/@vitrant/angular/dist/build/bin.js collect
npx ngc -p tsconfig.app.json --noEmit
npx ng build
```

`npm install --save-dev @vitrant/devkit` adds the check package. Then run the manifest lint and the release check from [Lint, budgets, and CI checks](../core/content-model.md#lint-budgets-and-ci-checks) with `.vitrant/vitrant-manifest.json` as the new manifest.

A pipeline without a Vitrant API works with named languages. `en` in the script is an example. Name the languages of your site in `VITRANT_LOCALES` and `VITRANT_DEFAULT_LOCALE`. The build then prerenders no Vitrant page and prints a warning. The server renders those pages on request. Never deploy such a build as a static output, and prefer a deploy build that reaches the API.

### Bundle size

A site that `ng add` set up, with one block of its own, has about 530 kB of initial script before compression, about 142 kB compressed. Angular is the largest part of that number. Blocks add to it: about 30 blocks, forms among them, add about 110 kB. When your own code uses `zod` in the browser, import it with `import * as z from 'zod'`: `import { z } from 'zod'` brings the whole library, about 330 kB more. The code of the edit page is not in it: the browser loads it only on `/_vitrant/edit` and `/_vitrant/harness`. `ng new` writes a warning at 500 kB and an error at 1 MB, so the build of such a site warns with these budgets, and fails when your own code takes it above 1 MB. `ng add` raises exactly these two values. A project that an earlier version set up, or that ran `ng add` before 0.40.1, needs the change by hand in `projects.<name>.architect.build.configurations.production` of `angular.json`:

```json
{
  "budgets": [{ "type": "initial", "maximumWarning": "1.2MB", "maximumError": "1.5MB" }]
}
```

A limit that your project chose stays. Raise it when your blocks need more.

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

The default delivery mode is `prerendered`: the build writes one file per published page. A page that must be new on each request needs `server-rendered`. [Delivery modes and caching](site.md#delivery-modes-and-caching) shows how to choose it.

### A container image

Save this as `Dockerfile` in the project. The build stage needs the Vitrant API: it reads the published pages and pushes the manifest.

```text
# syntax=docker/dockerfile:1
FROM node:24.24.0-trixie-slim AS build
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

FROM node:24.24.0-trixie-slim AS runtime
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
| Keep the engine without options. | `new AngularNodeAppEngine({ allowedHosts: [...] })` in `server.ts` replaces `NG_ALLOWED_HOSTS`, so the variable is then ignored. The `security.allowedHosts` of the build is always added. Keep `new AngularNodeAppEngine()`, as [the server file](setup.md#the-server-file) has it. |
| List the forwarded host. | When `NG_TRUST_PROXY_HEADERS` trusts `x-forwarded-host` or `forwarded`, the host in that header must be on the list too. |

To verify: request a listed host and an unlisted host. The first answers 200, and the second answers 400 with the body above.

```bash
curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: www.example.com' http://localhost:4000/
curl -s -H 'Host: unlisted.example.net' http://localhost:4000/
```

### After the first deploy

1. In the admin, set the **Frontend URL** of the site in the site settings under **Preview** to the public address.
2. Set the **Site address** of the site, so the canonical links and the sitemap name it.
3. Add the webhook to `/_vitrant/revalidate` ([The publish webhook and your cache](site.md#the-publish-webhook-and-your-cache)) and use **Send test**.
4. Check that the admin origin is in `VITRANT_ADMIN_ORIGINS`.
5. Check that `NG_ALLOWED_HOSTS` names every domain of the site, as [Allowed hosts](#allowed-hosts) says.

Behind a proxy with HTTPS, keep the `Host` header of the visitor, or add the forwarded headers and set `NG_TRUST_PROXY_HEADERS`. A forwarded host must be on the `NG_ALLOWED_HOSTS` list too. Set `VITRANT_TRUST_PROXY=true` only when your proxy sets the forwarded headers itself. Never let a proxy add `X-Frame-Options`.

See [Running in production](../core/delivery/production.md#running-in-production) for the behaviour when Vitrant is down, and for logs.

### A site below a path

The Vitrant field **Path after the domain**, on the card **Site address** in **Settings, Sites**, must equal the base href of the app. Set `baseHref` in `angular.json` or `--base-href`, such as `/shop/`, which is an example. When you set the vitrant option `basePath`, it must be equal too.

| Case | Result |
| --- | --- |
| `ng build` and the two values differ | The build stops with a message that names both |
| `ng serve` or a watch and the two values differ | A warning |
| The build cannot read the site | A warning that the base path is not checked |
| The mode `by-address` | No check. Keep the base href `/` |

Serve the static files below the same path, as the second sample of [The server file](setup.md#the-server-file) does. The form helper and the purge hook add the base path themselves.

## Upgrade the packages

Read this when you raise a version of `@vitrant` packages or of Angular.

1. Upgrade Vitrant first, then the frontend.
2. Raise all `@vitrant` packages together to the versions of one release.
3. Raise all `@angular/*` packages together and keep them pinned to one exact version. Stay within the versions of [Requirements](setup.md#requirements).
4. Run `collect`, the type check, and `ng build`.
5. Compare your `src/server.ts` with [The server file](setup.md#the-server-file). It must call `webRequestOf()` around `createWebRequestFromNodeRequest()`.
6. Check that `src/app/vitrant/visitor-options.ts` exists and both `sharedVitrantServer()` calls pass it.
7. Check that no component of a rich text or table map uses `<ng-content />`. Use `*vitrantChildren`.
8. Deploy, then run [Verify your frontend](#verify-your-frontend). To roll back, deploy the previous build.

## Verify your frontend

Read this when you think that the frontend is complete.

First do the checks of [Verify your frontend](../core/editing.md#verify-your-frontend). It has the two check scripts for the manifest and for served pages. For Angular, the manifest file is `.vitrant/vitrant-manifest.json`, and served pages come from the built server, not from `ng serve`.

```bash
ng build
NG_ALLOWED_HOSTS=localhost node dist/my-site/server/server.mjs
```

`adapterMarkupProblems()` accepts inline styles that set only CSS custom properties, such as `[style.--focal-x]`. Angular's own attributes (`ng-version`, `ngh`, `_ngcontent-*`) are not a problem of the check.

Then check the layout as [Look and layout](../core/editing.md#look-and-layout) says: each slot with each count up to its maximum, each table at 390 px, and the 404 page.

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
| The editor canvas stays empty | The edit page did not answer, or the browser refused the frame | Set **Frontend URL**, add the admin origin to `VITRANT_ADMIN_ORIGINS`, remove `X-Frame-Options`. The server reads the variable at start, so restart it. No build is necessary. See [How edit mode works](../core/editing.md#how-edit-mode-works). |
| A publish does not show | The route is prerendered, or a cache holds the page | Choose a server mode, or build again. Add the webhook and the purge hook. |
| `The route "**" ... comes before the routes of Vitrant and answers every address, so no page of Vitrant shows.` | A route of your own with the path `**` is before the routes of Vitrant, and the router uses it first. A route with one parameter, such as `:slug`, gets `The route ":slug" ... answers every address with one part, such as /about, so every page of Vitrant at the top level is hidden.` | Remove the route, or move it under a fixed path that the CMS has no pages under. Vitrant then shows no page under that path. See [The routes](setup.md#the-routes) |
| A route of your own answers 404 or redirects | The Vitrant handler runs before it | Mount your route before the Vitrant handler in `server.ts`, and add it to your Angular routes before the Vitrant routes |
| `NG0503` in the server log | A rich text or table component uses `<ng-content />` | Use `<ng-container *vitrantChildren />` |
| `npm warn install-scripts` at an install: packages such as `esbuild` and `lmdb` not covered by `allowScripts` | npm asks you to decide about each package with an install script. npm 11 runs the script, npm 12 blocks it | The project builds in both cases. To record your decision, run `npm install-scripts approve <pkg>` or `npm install-scripts deny <pkg>` |
| `NG0910` or `NG0904` | A binding of `sandbox`, `allow`, or `src` on an `iframe` | Use `iframe[vitrantEmbedFrame]` |
| A hydration mismatch | A table component with an element selector, a date without a named time zone, or a browser value in the template | Use attribute selectors on table elements, the same `timeZone` on server and browser, and `afterNextRender()` for browser values |
| The **Edit photo** dialog says `The page does not mark this picture. This view cannot show where the picture sits on the page. Ask your developer to mark it.` | The element that shows the image field has no field mark, so the page reports no frame for it | Add `[vitrantField]="'image'"` to the `img`, with the key of the field, and import `VitrantField`. See [Mark the element of an image field](render.md#mark-the-element-of-an-image-field). |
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
| `<path> does not exist, so it was not changed. The guide shows the lines to write.` | A missing file | Write it from [Set up the project](setup.md#set-up-the-project) |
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
| `This is a static output. It has no server, so these parts of Vitrant are not in it: ...` | Static output | See [Static output](site.md#static-output) |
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
| `Vitrant warning: Block "<label>" (<type>) no longer declares the field "<key>". ...` | A removed or renamed field that entries still hold. The manifest is active | Declare the field again. For a rename, declare `formerName` on the new field and raise `schemaVersion`, see [Rename a field](../core/content-model.md#rename-a-field) |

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
| `VITRANT_ASSIGNMENT_SECRET is set and the visitor options have no "consent", so no visitor is put into a group of an experiment. ...` | No `consent` function | See [Consent for experiments](site.md#consent-for-experiments) |
| `VITRANT_WEBHOOK_SECRET is shorter than 16 characters. It works, but a short secret is easier to guess. ...` | A short secret | Use the secret of the admin |
| `<name> is set and VITRANT_TRUST_PROXY is not, so the visitor header it names is not read. ...` | Header variable without trust | Set `VITRANT_TRUST_PROXY=true` behind your proxy |
| `ERROR: Bad Request ("<url>").` and `Header "host" with value "<host>" is not allowed.` | The host is not on the list, and the answer is 400 | See [Allowed hosts](#allowed-hosts) |
| `The menus could not be read. The page shows none. <reason>`, `The settings could not be read. The page shows its defaults. <reason>` | Read failed | Check the API |
| `An image of the block "<type>" asks for the widths ..., which the API refuses with 400. ...` | Undeclared widths | Declare them in `breakpoints` |
| `Unknown block type "<type>"`, `Block "<type>" failed to render.` | See [An unknown block and a failed block](blocks.md#an-unknown-block-and-a-failed-block) | Fix the block |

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

The texts of the admin about the preview canvas are in [How edit mode works](../core/editing.md#how-edit-mode-works).
