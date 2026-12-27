# Overview of Vitrant for a frontend developer

Read this file first. It explains the parts of the system, the words that all other files use, the secrets, and which file to read for each task. It needs no other file.

## Contents

- [What Vitrant is](#what-vitrant-is)
- [The parts and who owns what](#the-parts-and-who-owns-what)
- [The packages a frontend installs](#the-packages-a-frontend-installs)
- [Words](#words)
- [How a request becomes a page](#how-a-request-becomes-a-page)
- [How the admin edits your page](#how-the-admin-edits-your-page)
- [Tokens, secrets, and where they live](#tokens-secrets-and-where-they-live)
- [Versions and compatibility](#versions-and-compatibility)
- [Which file to read next](#which-file-to-read-next)

## What Vitrant is

Read this when you start work on a frontend for Vitrant.

Vitrant stores content and lets editors change it in a visual editor. It renders no website. Your project renders the website.

Editors work with blocks. Your project declares which blocks exist, which fields each block has, and which templates a site offers. Your project also holds one component for each block. The editor then builds its forms from your declarations, and it shows your real page while the editor changes it.

Content is published as snapshots. A snapshot is plain JSON with everything one page needs. A running website reads snapshots, so it does not depend on drafts or on the editor.

Your work has this order:

1. Connect an adapter package to your project. The files of your stack show how.
2. Declare blocks and templates. See [content-model.md](./content-model.md).
3. Write one component for each block, and the page, menu, and not-found views.
4. Create a site in the admin, then push the manifest from your build.
5. Configure delivery: caching, languages, redirects, search, and forms. See [modes-and-caching.md](./delivery/modes-and-caching.md), [languages-countries.md](./delivery/languages-countries.md), [pages.md](./delivery/pages.md), [head-and-search.md](./delivery/head-and-search.md), and [forms.md](./delivery/forms.md).
6. Make editing work, then verify it. See [editing.md](./editing.md).

## The parts and who owns what

Read this when you must decide where a change belongs.

| Part | What it is | Who owns it |
| --- | --- | --- |
| Vitrant install | One image with the API and the admin. The admin is at `/admin/`, and the API is at `/api/v1`. | The operator. You do not change its code. |
| Admin | The web application where editors and site managers work. | Part of the install. |
| Your frontend | The website project. It renders every page for visitors. | You. |
| Adapter package | The library that connects your framework to Vitrant: content reads, the Vitrant routes, edit mode, and the manifest build. | Vitrant. You configure it. |
| Site | The content of one website, with its languages and settings. | Editors and site managers, in the admin. |

The adapter renders no markup that a visitor sees. Every element, class, and sentence on the website comes from your project. The only extra output is the marking that edit mode needs, and the markers for broken or hidden blocks, which only editors see.

| You want to change | Change it in |
| --- | --- |
| A text, an image, a menu, a redirect | The admin |
| Which fields a block has, how it looks, which blocks a page allows | Your project |
| Languages, countries, form destinations, the address of the site | The site settings in the admin |
| Delivery modes and cache rules | Your project, and the site settings. See [delivery/modes-and-caching.md](./delivery/modes-and-caching.md#delivery-modes). |
| A value for the whole site, such as a logo or a phone number | A settings template in your project, then values in the admin |

The install exists in two profiles. The standalone profile is one process with a SQLite database and a data directory, and it is the default. The distributed profile runs several instances over Postgres and object storage. Your frontend code is the same for both.

One site renders with one frontend. One frontend can serve one site or several sites.

## The packages a frontend installs

Read this when you set up the dependencies of the project.

| Package | Add it when | Purpose |
| --- | --- | --- |
| The package of your framework | Vitrant has one for your framework. The files of your stack name it. | The connection to Vitrant. |
| `@vitrant/core` | your code imports from it, or you write your own adapter | The code that every frontend runs: schema types, content sources, rendering rules, the edit protocol, and the edit mode runtime. |
| `@vitrant/devkit` | your own scripts build, check, or push a manifest, or you write your own adapter | Manifest build, lint, release check, push, types, and the conformance suite. It has `custom-adapter.md`. |

`@vitrant/core` has two main entry points. `@vitrant/core` is safe in a browser bundle. `@vitrant/core/server` also holds the parts that need Node, so import it in server code only.

The framework packages depend on `@vitrant/core` and `@vitrant/devkit`. Add one to your own `package.json` when your code imports it, because a strict package manager does not let your code import an indirect dependency. Give it the exact version that your framework package lists.

The `@vitrant` packages are on public npm. They need no `.npmrc` and no token.

Use Node 24.24.0 or later. Older releases have known vulnerabilities.

The published code is minified. Read the type declarations (`.d.ts`) of a package for signatures, and these files for behavior.

## Words

Read this when a word in any file is not clear. A word in bold is the label that the admin shows.

### Content

| Word | Meaning |
| --- | --- |
| entry | Anything Vitrant stores and publishes: a page, an article, a menu, a file route, the settings. The admin names an entry by what it is. |
| kind | What an entry is: `page`, `data`, `menu`, `file`, `settings`, `variant`, `audience`, or `experiment`. |
| page | An entry with an address that visitors open. |
| template | The declaration of an entry type: its fields and the blocks it accepts. The admin says **Template**. |
| block | One part of a page, such as a hero or a text. The admin says **Block**. |
| block schema | The declaration of a block: its type, fields, and slots. |
| block type | The id of a block schema, such as `hero`. A node names it in `type`. |
| block context | The second input of a block component: the language, the render mode, and the helpers for links and assets. |
| field | One named value of a block or a template, with a field type. |
| inline field | A text field that an editor types into directly on the page. |
| slot | A named place in a block that holds other blocks. |
| node | One stored block in an entry. |
| projected node | The node in a snapshot, as your component receives it. |
| occurrence | One appearance of a node on one page. It has the `occurrenceId`. |
| variant | One block that editors save once under a name and place on several pages. The admin says **Variant**. |
| placement | A variant on one page. Its content is locked there. |
| list block | A block with a query field that fills itself with entries. The admin says **List block**. |
| listing | The result of a query field: the query and its items. |
| reference | A field that points to one entry. |
| collection | A named group of entries of the same type, with its own list in the admin. The admin says **Collection**. |
| menu | An entry of kind `menu` with navigation blocks. The admin says **Menu**. |
| frontend settings | Values for the whole site that your settings template declares. The admin shows them as **Name, logo and contact** in the site settings. |
| file route | An entry of kind `file`: a file at an address of the site. |
| asset | A file in the **Media library**. |
| path | Where a page is in its site and language, such as `/about/team`. |
| redirect | A rule that sends an old address to a new one. The admin says **Redirect**. |

### Publishing

| Word | Meaning |
| --- | --- |
| draft | The saved state of an entry that is not published. |
| publish | The action that makes the current version public. It writes a snapshot. The admin says **Publish**. |
| snapshot | The published or previewed JSON of one entry, with resolved links, assets, and lists. |
| preview | A render of a draft. |
| preview notice | The note on a preview that tells the reader that the page is a draft. Your frontend draws it. |
| preview link | A link that shows a draft to a person without an account. The admin says **Preview link**. |
| launch | A set of entries of one site that go live together. The admin says **Launch**. |
| launch version | The copy of an entry that a launch publishes. |
| site preview | The whole site as a launch will leave it. The admin says **Site preview**. |
| release mode | A site setting that puts all pages behind one pointer, so a launch becomes visible at one moment. The admin says **Release mode**. |

### Sites, languages, and delivery

| Word | Meaning |
| --- | --- |
| site | A set of content with its languages and settings. The admin says **Site**. |
| site id | The name of a site in API addresses and in your configuration, such as `demo`. The admin says **Site id**. |
| frontend | Your website project. The admin says **Frontend**. |
| frontend id | The name under which your build sends manifests. It must equal the **Frontend id** of the site. |
| frontend URL | The address where your frontend runs. The editor opens pages there. The admin says **Frontend URL**. |
| language | A language of a site, written as a lowercase tag such as `en` or `de-at`. The code calls the tag `locale`. The administrator can set any language and country, so each one in these files is an example. |
| default language | The language that addresses can omit and that lists and menus fall back to. The admin says **Default language**. |
| country | A country that a site serves, with its own languages and pages. The admin says **Country**. |
| Global | The content for each country without content of its own. The admin says **Global**. |
| environment | A stage of a frontend, such as `production` or `staging`. Each has its own active manifest. |
| delivery mode | When a page is rendered: **Prerendered** with the build, **On demand** at the first visit, or **Server rendered** by your server. |
| route rule | A path pattern with its own delivery mode. The admin says **Route rule**. |
| revalidation | The seconds that a rendered page is served before it is rendered again. Also the call that removes cached pages after a publish. |
| content source | The place your frontend reads published content from: the API, or snapshot files. |
| cache tag | A label on a snapshot and its response, which a publish uses to remove cached pages. |
| webhook | An address that Vitrant calls when something changes. The admin says **Webhook**. |

### Editing and the manifest

| Word | Meaning |
| --- | --- |
| admin | The web application of Vitrant. |
| edit mode | The render of your page inside the editor. `renderMode` is `edit`. |
| render mode | `production`, `preview`, or `edit`. |
| manifest | The JSON description of your blocks, templates, and frontend facts. The admin says **Manifest**. |
| active manifest | The manifest in use for a frontend and environment. The admin says **Active manifest**. |
| promotion gate | The check that activates a manifest only when stored content still passes. The admin says **Promotion gate**. |
| adapter | The published package that connects a framework to Vitrant. |
| integration | The part of an adapter that plugs into the build and server of a meta framework or a router. Some stacks use the adapter without one. |
| stack | The instruction files for your framework: a folder of topic files, or one file. The file `llms.txt` in the folder above this one lists them. |

### Choices of the editor

| Word | Meaning |
| --- | --- |
| visibility rule | A rule on one block that decides when it shows: dates, languages, countries, a manual switch, an audience, or an experiment. |
| audience | A group of visitors that a rule can name. The admin says **Audience**. |
| experiment | A test that splits visitors into two to four parts. The admin says **Experiment**. |
| view as | The editor control that shows a page as a visitor of an audience or an experiment part. The admin says **View as**. |
| layout | The arrangement of one block that an editor chooses. The admin says **Layout**. |
| section style | The arrangement of the items of one section. The admin says **Section style**. |
| theme library | The ready-made frontend with themes that ships with Vitrant. It is not your frontend. |
| Site Design | The design tool for sites on the theme library only. A site with your frontend never shows it. |

## How a request becomes a page

Read this when you connect routes, caching, or previews.

### A published page

1. A visitor asks your frontend for an address.
2. The adapter finds the site, the language, and the content path.
3. The adapter asks the content source for the path.
4. The source answers with one of these results.
5. The adapter reads the menus and the settings of the language.
6. Your components render the blocks of `snapshot.root`, in order.
7. The adapter sets the head and the cache headers.

| Result | Meaning | Your frontend |
| --- | --- | --- |
| `page` | A snapshot | Renders it. |
| `file` | A file route | The adapter redirects or serves the file. |
| `redirect` | The address moved | The adapter redirects. |
| `not-found` | No page | Renders the not-found page of the site, or your own view when none is published. |
| `site-not-found` | The configured site does not exist | Shows the error with the site id and the API address. |

The API source calls `GET /api/v1/read/resolve`, `/menus`, and `/settings`, without a credential. The snapshot source reads files that publish wrote, from a disk or from object storage, and it serves while the API is down. The choice is in [delivery/sources.md](./delivery/sources.md#content-sources).

When a snapshot has rules about the visitor, your server decides them for each request. See [delivery/visitor-rules.md](./delivery/visitor-rules.md#rules-about-the-visitor).

### A draft

1. An editor opens a preview in the admin, or a person opens a preview link.
2. The address leads to a route of your frontend below `/_vitrant/preview`, with a signed token.
3. The adapter puts the token into a cookie that scripts cannot read.
4. The adapter asks the API for the draft with the token.
5. Your components render it with `renderMode: 'preview'`.
6. The visitor leaves with `/_vitrant/leave-preview`.

A draft can be incomplete: required fields can be empty, a link can have no target, and a list item can be a draft. Your components must render it without an error. Never cache a draft response. See [editing.md](./editing.md#previews-and-the-preview-notice).

### Cached pages after a publish

| Delivery mode | The new content shows |
| --- | --- |
| **Prerendered** | After the next build of your frontend |
| **On demand** | After the revalidation time, or after the publish webhook |
| **Server rendered** | At once, or after the revalidation time if your server keeps pages |

See [delivery/modes-and-caching.md](./delivery/modes-and-caching.md#cache-headers-and-revalidation).

## How the admin edits your page

Read this when you make edit mode work.

The admin shows your frontend in a frame. It opens the route `/_vitrant/edit` at the **Frontend URL** of the site. That route renders in the browser. The admin then sends the content to the page as messages, and the page answers with the positions of the blocks. When the editor types, the page changes without a reload.

Your project has these duties:

| Duty | Why |
| --- | --- |
| Allow the admin origin to frame the edit and preview routes | Without it, the browser blocks the frame. |
| Mark each block, inline field, and slot with the helpers of the adapter | The editor selects, types, and drops through these marks. |
| Render the same components in edit mode as for visitors | The editor shows the real page. |
| Render every state: empty fields, empty slots, a missing image | A new block is empty. |

Three settings must agree:

| Setting | Where | Value |
| --- | --- | --- |
| **Frontend URL** | Admin: **Settings**, your site, **Preview** | The origin of your frontend |
| `VITRANT_ADMIN_ORIGINS` | Environment of your frontend | The origin of the admin |
| **Frontend id** | Admin: the site | The `frontendId` of your build |

Over plain HTTP, the admin and the frontend must have the same host name, or the preview cookie does not arrive. Over HTTPS this limit does not apply. The admin and the frontend must have different origins.

### Create the site

1. Start Vitrant and open `/admin/`. On a new install, enter the setup token from the log of the API, then create the first account.
2. Open **Settings**, **Sites**, and choose **New site**.
3. Enter **Name of your website**, **Site id**, **Languages**, and the **Frontend id** of your build. Choose **Create site**.
4. Open the site settings, **Preview**. Enter the **Frontend URL** and choose **Save frontend URL**.
5. Push your manifest. See [content-model.md](./content-model.md#the-manifest). The build of your frontend reads the languages of the site, unless its configuration names them. So create the site before the first build.
6. Do this when your frontend declares delivery or site search values. Open the site settings, **Frontend and delivery**, choose **Use the frontend's values**, and choose **Save delivery**. Open **Site search**, choose **Use the website's values**, and choose **Save search settings**. The admin takes these values by itself only when the manifest is active before you create the site.
7. Create a page, add a block, and publish.

Verify: the editor shows your page, a click selects a block, and the published page opens on your frontend.

The full mechanics are in [editing.md](./editing.md#how-edit-mode-works).

## Tokens, secrets, and where they live

Read this when you set environment variables.

| Secret | Who creates it, and where you get it | Where it lives | May reach the browser |
| --- | --- | --- | --- |
| Manifest token | Set `VITRANT_MANIFEST_TOKEN` on the container and the frontend. Start the container as in [Start Vitrant with Docker](#start-vitrant-with-docker). | `VITRANT_MANIFEST_TOKEN` of your build and your development server | Never |
| Webhook secret | The admin creates it, long and random. Open **Settings**, your site, **Webhooks**, and add a webhook. The admin shows the secret one time. | `VITRANT_WEBHOOK_SECRET` of your frontend server | Never |
| Extension secret | The admin creates it when you connect the address of a frontend that serves record sources or form destinations, or the address of a standalone extension. Open **Settings**, **Extensions**. The admin shows the secret one time. See [extensions.md](./extensions.md). | `VITRANT_EXTENSION_SECRET` of your frontend server. A standalone extension keeps it in its own environment, and `vitrant-extension dev` and `vitrant-extension check` read it from the same variable | Never |
| Extension token | An administrator makes it for an extension that changes content. Open **Settings**, **Extensions**, and choose **Make a token**. The admin shows the token one time, with the prefix `vxt_`. See [Writes](./extensions.md#writes). | The environment of the extension. No program of Vitrant reads a variable for it, so the author of the extension names the variable | Never |
| API key | An administrator makes it for a script that writes content, such as an import. Open **Settings**, **API keys**, and choose **Make an API key**. The admin shows the key one time, with the prefix `vak_`. See [import.md](./import.md#the-api-key). | The environment of the script, such as `VITRANT_API_KEY`. No program of Vitrant reads a variable for it | Never |
| Development key | The admin creates it, with the prefix `vxd_`. A service that you develop on your machine uses it for `vitrant-extension dev`. See [extensions.md](./extensions.md#develop-and-check). | `VITRANT_DEVELOPMENT_KEY` of your shell | Never |
| Assignment secret | You create it, 16 characters or more. You need it only for experiments and audience rules. | `VITRANT_ASSIGNMENT_SECRET` of your frontend server | Never |
| Preview token | Vitrant signs one for each preview and preview link. | In the preview address, then in a cookie of your frontend | Yes. It opens only drafts of its scope, and it expires. |
| Preview secret | The install creates it. | `VITRANT_PREVIEW_SECRET` of the API only | Never. Do not set it on a frontend. |
| Asset secret | The operator | `VITRANT_ASSET_SECRET` of the API only | Never. Image addresses carry signatures, which are public. |
| Form destination secrets | A site manager, under **Forms** | Inside Vitrant | Never |

Published content needs no token. Anyone who can reach the read routes of the API can read published pages.

### Start Vitrant with Docker

Use the image tag that matches the major and minor version of your packages.
Generate the token once. Run the frontend in the same shell.

```sh
export VITRANT_MANIFEST_TOKEN="$(openssl rand -hex 32)"
docker run -d --name vitrant-dev -p 127.0.0.1:4400:4400 -v vitrant-data:/data -e VITRANT_MANIFEST_TOKEN="$VITRANT_MANIFEST_TOKEN" -e VITRANT_SECURE_COOKIES=false ghcr.io/vitrant-cms/vitrant:0.38
docker logs vitrant-dev
export VITRANT_API_URL=http://localhost:4400
export VITRANT_ADMIN_ORIGINS=http://localhost:4400
```

Open `http://localhost:4400/admin/` and enter the setup token from the container log.
Create a site with your frontend's site id and frontend id. Under **Preview**, set **Frontend URL** to your dev server address.
Use `localhost` for both browser addresses. The ports must differ.
The container keeps the Vitrant data in the named volume. Use the cookie setting above for local HTTP only.

On save, the API activates a compatible schema immediately. The visible admin follows it at its next five-second check.
The dev server reloads components in the preview frame. If the API refuses a change, the terminal lists the blockers.
The previous manifest stays active.

- Never give a secret a variable name that your build tool exposes to client code.
- Never put a secret into a block field, a template field, or the frontend settings, because they are public.
- Never write a secret into a committed file. Use an `.env` file that git ignores, or the secret store of your host.

The manifest token can replace the manifest of your frontend. Give it to builds only, not to visitors or to the running browser code.

For the publish webhook, the address is `https://<your site>/_vitrant/revalidate`. The API sends webhooks to public addresses only, unless the operator allows a private target. See [delivery/modes-and-caching.md](./delivery/modes-and-caching.md#cache-headers-and-revalidation). All variables of a frontend are in [delivery/production.md](./delivery/production.md#environment-variables-and-runtime-options).

## Versions and compatibility

Read this when you install, upgrade, or see a version message.

The Vitrant install and the packages have their own version numbers. Compatibility depends on two formats:

| Format | The packages | The install |
| --- | --- | --- |
| Manifest format | `MANIFEST_FORMAT_VERSION` of `@vitrant/core`, now `1.9`, the newest format an install reads. A frontend emits `1.7`, `1.8` when a field declares `formerName`, or `1.9` when a slot declares `start` or a `defaultItem` declares `slots` | **Settings**, **Installation**, **Manifest format** |
| Editing protocol | `PROTOCOL_VERSION` of `@vitrant/core`, now `2` | **Settings**, **Installation**, **Editing protocol** |

| Rule | Reason |
| --- | --- |
| The manifest format of the install must be equal to or higher than the one of your packages. | The API refuses a newer minor format. |
| The editing protocol of your packages must be in the list of the install. | The admin accepts the current protocol and the one before it. |
| Upgrade the install first, then your packages. | A newer install reads an older frontend. |
| Upgrade all `@vitrant` packages together. | They depend on each other. |
| Build and deploy the frontend again after an upgrade of the packages. | The build holds the adapter code. |

| Message | Cause | Fix |
| --- | --- | --- |
| `Manifest format X is newer than this API reads (Y). Upgrade the API before the frontend.` | Your packages are newer than the install. | Upgrade the install, or use older packages. |
| `The page preview cannot load, because the website and this admin are of different versions. Select a block in Outline to edit its fields. Nothing is lost. Tell a developer.` | No common editing protocol. | Read the details line, which names the side. |
| `This frontend is too old for this admin. It offers protocol X and the admin supports Y. Deploy a newer frontend build.` | Old packages. | Upgrade the packages and deploy. |
| `This frontend is newer than this admin. It offers protocol X and the admin supports Y. Update the admin.` | Old install. | Upgrade the install. |

A refused manifest does not break a running site: the previous manifest stays active.

## Which file to read next

Read this when you know your task.

| Your task | Read |
| --- | --- |
| Set up the project of your framework | The files of your stack, which `llms.txt` in the folder above this one lists. Start with the first one |
| Declare blocks, fields, slots, templates, menus, and settings | [content-model.md](./content-model.md) |
| Change a schema of a site with content | [content-model.md](./content-model.md#schema-changes) |
| Routes, languages, countries, caching, sitemap, search, forms, redirects, head, images | [addresses.md](./delivery/addresses.md), [languages-countries.md](./delivery/languages-countries.md), [modes-and-caching.md](./delivery/modes-and-caching.md), [pages.md](./delivery/pages.md), [head-and-search.md](./delivery/head-and-search.md), [forms.md](./delivery/forms.md), [rendering.md](./delivery/rendering.md) |
| Edit mode, inline editing, drag and drop, previews | [editing.md](./editing.md) |
| Write or understand an integration for a router or meta framework | [integration.md](./integration.md) |
| Import content from another system with a script | [import.md](./import.md) |
| Support a framework without an adapter | The `custom-adapter.md` file of `@vitrant/devkit` |

The file `llms.txt` in the folder above lists every file that your package ships.

Read order for a new site: this file, the files of your stack in the order of `llms.txt`, [content-model.md](./content-model.md), the files of `core/delivery/` that your task needs, starting with [sources.md](./delivery/sources.md), then [editing.md](./editing.md).
