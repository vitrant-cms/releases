# Delivery: environment variables and production

This file is one of the topic files of the delivery docs: how a frontend reads published content and serves it. It is the same for every framework. Read [overview.md](../overview.md) and [content-model.md](../content-model.md) before this file. [llms.txt](../../llms.txt) says when to read each file.

## Contents

- [Environment variables and runtime options](#environment-variables-and-runtime-options)
- [Running in production](#running-in-production)

## Environment variables and runtime options

Read this when you configure a build or a server.

Each integration reads these names, but not every integration reads every one, and some add prefixed forms. Some are read at build and baked in, some at start. The files of your stack are the authority for each. A blank variable counts as not set. An option in the configuration wins over its variable.

| Name | Required | Default | Effect | Example |
| --- | --- | --- | --- | --- |
| `VITRANT_API_URL` | In production | `http://127.0.0.1:4400` | The API origin. Server only. | `https://vitrant.example.com` |
| `VITRANT_SITE_ID` | In production | From the options | The site this deployment serves. | `my-site` |
| `VITRANT_READ_DEADLINE_MS` | No | `2500` | How long a read waits for the API to answer, in milliseconds from 100 to 60000. Another value stops the build or the start. | `4000` |
| `VITRANT_SOURCE` | No | `api` | `api` or `snapshot`. | `snapshot` |
| `VITRANT_SNAPSHOT_DIR` | With `snapshot` | In the project | The snapshot directory. Server only. | `/srv/vitrant/data/snapshots` |
| `VITRANT_ASSET_BASE_URL` | When the browser cannot reach the API URL | `<API URL>/assets` | The base of images and files. Reaches the browser. | `https://vitrant.example.com/assets` |
| `VITRANT_SITE_URL` | No | The site address of the admin | An origin that wins, for staging. Reaches the browser in links. | `https://staging.example.com` |
| `VITRANT_MANIFEST_TOKEN` | To push a manifest | none | Authorizes the push. Never in the browser. | A long random text |
| `VITRANT_PUSH_MANIFEST` | No | off | `true` pushes the manifest after a production build. Some integrations need you to connect it to their option. | `true` |
| `VITRANT_DEPLOYMENT_ID` | No | `local-<time>` | The id on the manifest. Use the build id. | `build-412` |
| `VITRANT_ADMIN_ORIGINS` | In production | Local admin ports and the API origin | The origins that may frame the edit page, with commas. An entry that is no origin stops the build or the start. | `https://vitrant.example.com` |
| `VITRANT_EXTENSION_SECRET` | For record sources or form destinations | none | Signs the calls of the API to `/_vitrant/extension`. Without it the route answers 404 to every call and names the variable once in the log. Never in the browser. | The secret that the admin shows when you connect the address |
| `VITRANT_WEBHOOK_SECRET` | For revalidation | none | Checks the webhook. Without it the route answers 503. Never in the browser. | The secret that the admin shows when you add the webhook |
| `VITRANT_TRUST_PROXY` | Behind your own proxy | `false` | Reads forwarded host, protocol, and visitor address. In most integrations it also trusts the two headers below. | `true` |
| `VITRANT_COUNTRY` | For a country deployment | none | The country whose domain this deployment serves. | `at` |
| `VITRANT_SITES` | For several sites | one site | `by-address`. Read at build. | `by-address` |
| `VITRANT_SITE_OVERRIDES` | No | none | JSON from host to site id. | `{"staging.example.com":"my-site"}` |
| `VITRANT_ASSIGNMENT_SECRET` | For experiments | none | Signs the cookie. At least 16 characters. Never in the browser. | A long random text |
| `VITRANT_ASSIGNMENT_SECRET_PREVIOUS` | During a change of secret | none | The old secret. Never in the browser. | |
| `VITRANT_COUNTRY_HEADER`, `VITRANT_SEGMENTS_HEADER` | For those signals | none | The header names of your proxy. They count only while the server trusts them. | `x-country` |
| `VITRANT_TRUST_SIGNAL_HEADERS` | No | `false` | Trusts the two headers above without trust in the forwarded headers. Only some integrations read it. The files of your stack say which variable counts. Set it only when your proxy removes these headers from the request of the visitor. | `true` |

The default admin origins are `http://127.0.0.1:5173`, `http://localhost:5173`, `http://127.0.0.1:4400`, `http://localhost:4400`, and the origin of the API URL with its `localhost` or `127.0.0.1` twin.

Vitrant itself has variables of its own that concern your frontend: `VITRANT_WEBHOOK_ALLOW_TARGETS`, `VITRANT_WEBHOOK_ALLOW_PRIVATE`, `VITRANT_SMTP_URL`, and `VITRANT_DISABLED_FEATURES`. The operator sets them on Vitrant, not on the frontend.

Never put any `VITRANT_*` secret into a variable that your framework exposes to the browser.

### Options of every integration

`FrontendOptions` of `@vitrant/core` is the base of the options of each integration. The files of your stack list the defaults.

| Option | Effect |
| --- | --- |
| `siteId`, `frontendId`, `deploymentId` | Which site, which frontend of the site, which build. `frontendId` must equal the frontend id of the site in the admin. |
| `source`, `apiUrl`, `snapshotDirectory`, `assetBaseUrl` | Where content and files come from |
| `siteUrl` | An origin that wins over the site address |
| `notFoundPath` | The content path of the 404 entry. Default `/404`. An integration of one site does not read the value of the admin, so give **Path of the not-found page** of the site. |
| `locales`, `defaultLocale`, `localePrefix`, `localeParameter`, `formerLocaleParameter`, `countries`, `country`, `timeZone` | See [Languages](./languages-countries.md#languages) and [Countries](./languages-countries.md#countries) |
| `delivery`, `search` | See [Delivery modes](./modes-and-caching.md#delivery-modes) and [Site search](./head-and-search.md#site-search) |
| `manifestToken`, `environment` | The manifest push, and the environment the manifest is activated for. The Vitrant default is `production`. |
| `adminOrigins`, `webhookSecret`, `trustProxy` | The same as the variables |
| `requires`, `collections`, `customFieldValues`, `canvasWidth`, `design`, `sectionStyles`, `samples`, `examplesDir` | Declarations for the admin. See [content-model.md](../content-model.md#the-manifest). |

Readers for a server of your own, all in `@vitrant/core`: `nonEmpty()`, `localesOf()`, `siteUrlOf()`, `assetBaseUrlOf()`, `fileRedirectBaseOf()`, `webhookSecretOf()`, and `searchSettingsOf()`. For variables, `variableListOf()`, `variableSwitchOf()` (`true`, `1`, `false`, `0`), `variableSourceOf()`, `variableLocalePrefixOf()`, and `variableCountriesOf()` (a JSON list) read variables and name the variable in their message. `runtimeOptionProblem(publicOptions, prefix)` says why an option set at start cannot be served.

| Message | Cause | Fix |
| --- | --- | --- |
| `VITRANT_SOURCE is "v". Set it to "api" to read the content API or to "snapshot" to read the snapshot store.` | A wrong value. The name can have the prefix of your integration. | Use `api` or `snapshot`. |
| `VITRANT_COUNTRIES is not JSON. ...` or `VITRANT_COUNTRIES is not a list of countries: ...` | A wrong list of countries. | Write a JSON list of countries. |
| `The Vitrant module needs at least one admin origin. Set "adminOrigins" or VITRANT_ADMIN_ORIGINS.` | An empty list. | Name the origin of the admin. |

## Running in production

Read this when you deploy a frontend.

### Checklist

1. The API URL, site id, and admin origins are set, and the admin origin is the one your editors use.
2. The browser can reach the asset base URL.
3. The webhook exists and **Send test** succeeds.
4. The **Site address** of the site is set, and the canonical link of a page shows it.
5. Secrets are server variables only.
6. A 503 and a 404 page of your own exist.
7. A CDN keeps `private` and `no-store` and passes `Cookie` and `Set-Cookie`.

### The server you run

- The frontend is your own project and image. The Vitrant image holds no frontend. Build it with your framework and run it behind your proxy with HTTPS.
- Build with the content source that holds the published site, or name the languages in the options.
- A value that is read at build needs a new build to change. A value that is read at start needs a restart.
- Never rebuild into the folder that a running server serves from.
- A health check can request a page or a static file of your server. It must not fail only because Vitrant is down.
- Keep the API URL on the private network when you can. Only the asset base must be public.
- Run one instance, or give every instance the webhook. A cache per instance is cleared only where the call arrives. Put a shared cache in front, or accept the cache time.

### Behaviour when Vitrant is down

A stopped Vitrant looks different from the frontend: nothing listens on the port, the host name does not resolve (a stopped container in Docker Compose), or the address never answers (a proxy, a dropped packet). A slow Vitrant answers late. A frontend with the API source answers within a few seconds in all four cases:

1. A read of the API source waits 2.5 seconds for the headers of the answer. The option `readDeadlineMs` of your integration changes that deadline. The body of the answer has 30 seconds, so a large answer is never cut. Time in which your server is busy drawing a page does not count, up to 30 seconds more.
2. A build and a prerender wait 30 seconds, or `readDeadlineMs` when it is longer. A slow CMS does not fail a build.
3. A refused connection, an unknown host, and an answer of 502, 503, or 504 from a proxy mean that Vitrant is down. Every read then fails at once for 1 second. The first read after that second asks the API again.
4. A read without an answer within the deadline ends only its page. The other reads of that page fail at once, so the page waits for one deadline at most. The pages of other visitors go on reading.
5. An answer of 500 is a fault of the API and stays an error.
6. A page with a last good copy serves that copy. Without one, the page answers 503 with `Retry-After: 5` and `Cache-Control: no-store`, and your error page says that the content is not available for a moment.
7. A search without an answer says "search not available". It does not make the page answer 503.
8. When Vitrant answers again, the next request gets fresh content. The server needs no restart.
9. The server log says once that the API does not answer, and once that it answers again. The log line shows the API address without user, password, and query.

`isSourceUnavailable(error)` of `@vitrant/core/server` is `true` for an error of the API source that means "Vitrant does not answer". Answer it with 503 and `Retry-After` in a server that has no integration. In such a server, run each request in `runInReadScope(() => handle(request), request)` of `@vitrant/core/server`, so a read without an answer ends only the reads of that request.

| Part | API source | Snapshot source |
| --- | --- | --- |
| Published pages | The last good copy serves. Others answer 503 with `Retry-After`. | Serve |
| Images and files | Not served unless cached | Not served unless cached |
| Search in published mode | Not served | Serves |
| Search in server mode, forms, previews | Not served | Not served |

The last good copy is what your stack keeps already: a prerendered page of the build, a render in the cache of the server, and the route and file tables read last. The integrations build no other cache. A cache in the memory of the server is empty after a restart. The files of your stack say which cache survives one.

A task at start that needs the API, such as the push of the manifest, runs in the background with a deadline. It never holds back the first answer. It logs one sentence when the API does not answer, and tries again later.

### Logs

Log these, because they show a wrong configuration:

- The messages of [Messages of the content sources](./sources.md#messages-of-the-content-sources).
- The refused image widths of [Allowed widths](./rendering.md#allowed-widths).
- `undecided` rules of a visitor page, and the problems of a site index.
- A revalidation call that failed, with its status and reason.

Never log a secret, a cookie, or the signals of a visitor.

### Upgrades

- Upgrade Vitrant first, then the frontend. A newer manifest format is refused by an older Vitrant version with a message that says so, and the previous manifest stays active.
- Give each `@vitrant` package in your project the version range that your adapter lists.
- A rollback of the frontend is a deploy of the previous build.

[overview.md](../overview.md#versions-and-compatibility) says which versions work together.

To verify a deployment: open the home page, a second language, a redirect, a missing address, and a form. Publish a change and see it within the cache time. Open the page in the admin and edit a block.
