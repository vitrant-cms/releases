# Delivery: modes, caching, and static generation

This file is one of the topic files of the delivery docs: how a frontend reads published content and serves it. It is the same for every framework. Read [overview.md](../overview.md) and [content-model.md](../content-model.md) before this file. [llms.txt](../../llms.txt) says when to read each file.

## Contents

- [Delivery modes](#delivery-modes)
- [Cache headers and revalidation](#cache-headers-and-revalidation)
- [Static generation](#static-generation)

## Delivery modes

Read this when you decide whether a page is built once, cached for a time, or rendered for each request.

### The three modes

| Mode | Label in the admin | When the page renders | After a publish |
| --- | --- | --- | --- |
| `prerendered` (default) | **Prerendered** | At build, or at the first request and then cached | Changes after the revalidation call, or with the next build for static files |
| `on-demand` | **On demand** | At a request, then cached for `revalidateSeconds` | Changes after the call, or after the cache time |
| `server-rendered` | **Server rendered** | At each request in the server | Changes at once |

### Choose a mode

| Situation | Mode |
| --- | --- |
| Few pages that change rarely, and a build can follow a change | `prerendered` |
| Many pages, or frequent publishes | `on-demand` |
| The answer depends on the request, such as rules about the visitor | `server-rendered`, which Vitrant forces for such a page |
| A static host without a server | `prerendered` for all routes, see [Static generation](#static-generation) |
| A language parameter | `on-demand` or `server-rendered` |

### The configuration

```ts
import { deliveryModeFor, parseDeliveryConfig } from '@vitrant/core'

const delivery = parseDeliveryConfig({
  defaultMode: 'prerendered',
  routes: [{ pattern: '/articles/**', mode: 'on-demand', revalidateSeconds: 300 }],
})

const mode = deliveryModeFor(delivery, '/articles/first')
```

| Key | Type | Default | Effect |
| --- | --- | --- | --- |
| `defaultMode` | `'prerendered' \| 'on-demand' \| 'server-rendered'` | `prerendered` | The mode of every path without a rule. |
| `routes` | `{ pattern, mode, revalidateSeconds? }[]` | `[]` | Rules for paths. |
| `revalidateSeconds` | `number` | `60` | The cache time of an on-demand page. |

A pattern is a content path. `*` matches one segment. `**` matches any depth, the path before it included, so `/articles/**` also matches `/articles`. The most specific rule wins. `parseDeliveryConfig()` throws `The delivery configuration is not valid: ...` for a bad value.

`deliveryModeFor(config, path)` returns `{ mode, revalidateSeconds, rule? }`. Pass a content path, not an address.

### How a page decides its mode

Use `deliveryModeOfSnapshot(config, snapshot)` after you read the page. It returns `server-rendered` for a page with `requestPhase` and for a file route with delivery `proxy`. Else it returns the result of `deliveryModeFor()`.

- Never cache a page with `requestPhase` as the setting of the site says. It holds rules for each visitor.

### Admin and frontend declare modes

The card **Delivery** in the site settings, section **Frontend and delivery**, has **Default mode**, **Route rules**, and **Revalidate after**. The frontend declares its own `delivery` in its options, and the manifest carries it. The admin shows a note when they differ, and offers **Use the frontend's values**. The server serves what the frontend was built with. A change in the admin alone changes no cache behaviour of the frontend.

The manifest can also say how an integration serves each mode (`deliverySupport`): `full`, `per-instance`, `cache-in-front`, or `unsupported` with `servedAs`. The API refuses a save that newly uses an unsupported mode. The files of your stack name the values of its integration.

`recommendDeliveryMode(inputs)` returns `{ mode, occupancy, threshold, reasons, inputs }` from `{ medianRenderSeconds, pathsPerPublish, publishesPerHour, fullRebuildSeconds?, deployWindowSeconds?, requestPhaseConditions? }`.

## Cache headers and revalidation

Read this when you set cache headers, put a CDN in front, or receive the publish webhook.

### The headers

| Function of `@vitrant/core` | `cache-control` | Use for |
| --- | --- | --- |
| `pointerCacheHeaders(tags, 'prerendered', seconds)` | `public, max-age=0, must-revalidate, s-maxage=31536000` | A page that changes with a publish and is purged by the webhook |
| `pointerCacheHeaders(tags, 'on-demand', seconds)` | `public, max-age=0, must-revalidate, s-maxage=N, stale-while-revalidate=N` | A page with a cache time. `server-rendered` gives the same form. |
| `immutableCacheHeaders()` | `public, max-age=31536000, immutable` | A versioned object that never changes |
| `noStoreHeaders()` | `no-store` | Previews and drafts |
| `redirectCacheControl(existing?)` | `max-age=0, must-revalidate`, or `max-age=0` in front of an existing rule | Every redirect |

`pointerCacheHeaders()` also sets `surrogate-key` (tags with spaces) and `cache-tag` (tags with commas).

```ts
import { type DeliveryConfig, deliveryModeOfSnapshot, pointerCacheHeaders, type Snapshot } from '@vitrant/core'

export function pageHeaders(delivery: DeliveryConfig, snapshot: Snapshot & { path: string }) {
  const { mode, revalidateSeconds } = deliveryModeOfSnapshot(delivery, snapshot)
  return pointerCacheHeaders(snapshot.tags, mode, revalidateSeconds)
}
```

- Never give a redirect a long cache life. A browser keeps a bare 301 for ever and can loop after the site changes its address form. `redirectControlOf(status, currentCacheControl)` returns the header a redirect must get, or `undefined` when nothing must change.
- Never cache a preview, a draft, or the edit page.
- A 404 answer gets `max-age=0, must-revalidate` and `x-robots-tag: noindex`.
- A page with rules about the visitor gets the headers of [The cache rule](./visitor-rules.md#the-cache-rule).

### Cache tags

| Tag | Meaning |
| --- | --- |
| `site:<siteId>` | Everything of one site |
| `entry:<entryId>` | Every page that shows the entry |
| `template:<name>` | Pages of one template |
| `asset:<assetId>` | Pages that show an asset |
| `query:<hash>` | Pages with a listing of that query |
| `locale:<siteId>:<locale>` | Every read answer of one language |

`@vitrant/core` builds them with `siteTag`, `entryTag`, `templateTag`, `assetTag`, `queryShapeTag`, and `localeTag`.

### Set up the webhook

A publish sends a signed webhook to the frontend. The route of an integration is `POST /_vitrant/revalidate` (`REVALIDATE_ROUTE`).

1. In the admin, open **Webhooks** in the settings of the site and choose **Add webhook**.
2. Enter the URL `https://www.example.com/_vitrant/revalidate`.
3. Choose the events `entry.published`, `entry.unpublished`, `site.languages-changed`, `site.redirects-changed`, and `site.republished`. Add `site.records-changed` when the frontend serves record sources.
4. Copy the secret. The admin shows it once. It is long and random.
5. Set the secret as `VITRANT_WEBHOOK_SECRET` for the frontend server and restart it.
6. Choose **Send test**. The delivery shows as delivered.
7. Publish a page and check that the new content is on the site.

A webhook belongs to one site. A frontend that serves three sites needs one webhook in each. For one deployment that serves them, read [One webhook secret for several sites](./several-sites.md#one-webhook-secret-for-several-sites) first.

The API sends only to public addresses. For a frontend on a private network or on `localhost`, the operator of Vitrant must set `VITRANT_WEBHOOK_ALLOW_TARGETS` to its exact origin, or `VITRANT_WEBHOOK_ALLOW_PRIVATE=allow`. When Vitrant cannot reach the public address of a site, an administrator sets **Origin the server calls** under **Internal address** of the card **Site address**. Vitrant then sends the webhooks under the public address to that origin.

| Message in the delivery log | Cause | Fix |
| --- | --- | --- |
| `The receiver has a private or reserved address. The server sends webhooks only to public addresses. To allow private addresses, the operator sets VITRANT_WEBHOOK_ALLOW_PRIVATE=allow, or lists the exact target in VITRANT_WEBHOOK_ALLOW_TARGETS.` | A private target. | Allow the target on Vitrant. |
| `The receiver answered 307 with a redirect. A webhook does not follow a redirect. Enter the final address as the URL.` | The URL redirects. The number is the status. | Enter the final URL. |
| Status 401 | Wrong secret, or a clock that differs by more than 5 minutes. | Set the secret of this webhook, and check the clock. |
| Status 503 | The frontend has no secret. | Set `VITRANT_WEBHOOK_SECRET`. |

A secret that someone sets through the write API can be shorter than 16 characters. It works. The answer of that call then has a `warnings` field, `secretHint` shows no characters, and the frontend server warns at start. Use 16 or more random characters.

Vitrant tries a delivery six times, with waits of 30 seconds, 2, 8, 32, and 128 minutes. Each attempt times out after 10 seconds. Answer 2xx quickly.

### What Vitrant sends

The request is a `POST` with a JSON body and these headers:

| Header | Value |
| --- | --- |
| `x-vitrant-event` | The event name |
| `x-vitrant-delivery` | The id of the delivery |
| `x-vitrant-timestamp` | The time of sending |
| `x-vitrant-signature` | `sha256=` and the hex HMAC-SHA256 of the timestamp, a dot, and the raw body, with the secret of the webhook |

Every body has `event`, `deliveryId`, `siteId`, and `occurredAt`. A body has `correlationId` when the request that started the change had an id. A publish adds `paths`, a list of `{ path, locale? }`, and so does `site.republished`. When a publish would name more than 200 pages, `paths` is empty and `locales` names the languages.

`entry.published` and `entry.unpublished` also name the page and who changed it. `site.republished` names no page and has no `entryId`. It holds `jobId`, `deploymentId`, and `pages`, the number of pages it published again.

| Key | `entry.published` | `entry.unpublished` | What it holds |
| --- | --- | --- | --- |
| `entryId` | Always | Always | The id of the page. A publish of several pages sends one event for each page. |
| `version` | Always | Never | The version of the page that is live after the publish, a text such as `1.2`. |
| `locale` | Always, except from a launch | Always, except from a launch | The language of the page. |
| `jobId` | Always | Only from a launch | The id of the job that sent the event. |
| `requestedBy` | Left out when nobody asked for the publish: a republish after a new version of a file, or after a change of countries or rules | Always | The id of the person who asked. A scheduled change has the value `scheduler`. |
| `launchId` | Only from a launch | Only from a launch | The id of the launch. |

Ignore each key that you do not know. To drop a cache, use `paths` and `locales`.

Calls can arrive in another order than the changes: a retry comes later, and the call for a new publish can go before an older call. If you keep your own list of pages, take a call only as a sign that the page changed. Read the page again with `GET /entries/:id?site=` (see [The read routes](./sources.md#the-read-routes)), and remove it from your list only when that read answers 404. Do not compare `occurredAt` for this.

A background job sends `site.republished` once for each site, when an activation that raises a schema version has published its live pages again. A webhook gets it only when it lists it, so list it with `entry.published` on the webhook of a frontend. The upgrade added it once to each older webhook that listed `entry.published`. The three adapters drop each path and each language of the call, whatever the event is.

When a person stops that job, or a go-live whose pages are live, the `site.republished` or `launch.rolled-back` event holds `stopped: true`. A stopped republish names only the pages it published. A republish that a person continues, or that runs again after it failed, sends the event again at its end, with every page it published since its start. A go-live that a person stops before its pages are live sends no launch event.

| Event | `paths` | `locales` | What to drop |
| --- | --- | --- | --- |
| `entry.published`, `entry.unpublished` | Every page that changed: the page, the old address of a move, listings, pages that link it, and other language versions when an address is new or gone | Languages, in place of paths, for more than 200 pages | The cached renders of the paths, or of the languages. Also the menus, redirects, and file table of those languages. |
| `site.redirects-changed` | Each changed redirect address per language | Languages, in place of paths, for more than 200 | The redirect table and the cached render of each address |
| `site.records-changed` | Each live page that shows a changed record | Languages, in place of paths, for more than 200 pages | The cached render of each path. See [Record sources](./records.md#record-sources) |
| `site.languages-changed` | Empty | The languages whose pages are wrong now. `tags` holds their language tags and `changed` the changed settings. | Every cached render of those languages. Prerendered files need a new build. |
| `site.republished` | Each page that a model change published again | The languages whose settings it published again. For more than 200 pages: the languages of all pages, in place of paths | The cached render of each path, or of each language. Also the menus, redirects, and file table of those languages |
| `webhook.test` | None | None | Nothing |

A subscription can also list `asset.replaced`, `review.requested`, `review.withdrawn`, `review.approved`, `review.rejected`, `entry.assigned`, `launch.activated`, and `launch.rolled-back`. A frontend needs none of them. `asset.replaced` is never sent: a new version of an asset publishes the pages again, and those send `entry.published`. Answer 2xx for an event you do not know, and purge by `paths` and `locales` alone.

A language change of the address form does not reach the build of a frontend. Build and deploy again after a change of **Languages**, **Country versions**, or **Site address**.

### Verify a call

`verifyRevalidateCall()` is in the Node entry only. Read the body as raw text. Never parse and serialize it before the check, because the signature covers the bytes.

```ts
import { revalidatedLocalesOf, revalidatedPathsOf, type RevalidateSite, verifyRevalidateCall, WEBHOOK_HEADERS } from '@vitrant/core/server'

export async function revalidate(
  request: Request,
  site: RevalidateSite,
  basePath: string,
  secret: string | undefined,
  purge: (paths: readonly string[], locales: readonly string[]) => Promise<void>,
): Promise<Response> {
  const verdict = verifyRevalidateCall(
    {
      body: await request.text(),
      timestamp: request.headers.get(WEBHOOK_HEADERS.timestamp) ?? undefined,
      signature: request.headers.get(WEBHOOK_HEADERS.signature) ?? undefined,
      secret,
    },
    new Date(),
  )
  if (!verdict.ok) {
    return new Response(verdict.reason, { status: verdict.status })
  }
  await purge(revalidatedPathsOf(site, verdict.request.paths, basePath), revalidatedLocalesOf(site, verdict.request))
  return new Response(null, { status: 204 })
}
```

The verdict is `{ ok: true, request: { paths, locales, event, siteId? } }` or `{ ok: false, status, reason }`:

| Status | Reason | Cause |
| --- | --- | --- |
| 503 | `This site has no webhook secret, so it accepts no revalidation. Set VITRANT_WEBHOOK_SECRET to the secret of the webhook in the environment of the server, and start the server again.` | No secret is set. |
| 401 | `The call carries no timestamp or signature.` | Headers are missing. |
| 401 | `The timestamp is too old or too new.` | More than 5 minutes difference. |
| 401 | `The signature does not match.` | Wrong secret, or a changed body. |
| 400 | `The body is not JSON.` | Bad body. |

`revalidatedPathsOf(site, paths, basePath?)` turns content paths into the addresses this deployment serves, without a query. With `basePath`, each address starts with it, as a cache names the page. It leaves out languages the deployment does not serve. With a language parameter, all languages of a path share one pathname. `revalidatedLocalesOf(site, request)` lists each language the call concerns once. Purge by tags with your own cache, if it supports them.

The lower functions are `signWebhookBody(timestamp, body, secret)`, `verifyWebhookSignature(timestamp, body, secret, signature)`, and `isFreshTimestamp(timestamp, now, maxSkewMs?)`. `webhookSecretOf(options, env)` returns the option `webhookSecret`, else `VITRANT_WEBHOOK_SECRET`. `webhookSecretWarning(secret, subject)` returns the warning sentence for a secret of fewer than 16 characters (`RECOMMENDED_WEBHOOK_SECRET_LENGTH`), else `undefined`. Log it at start. `subject` names the secret, such as `VITRANT_WEBHOOK_SECRET`.

- Never accept a revalidation call without the check.
- Never use the webhook secret for anything else.

## Static generation

Read this when you build the site into files for a static host.

### What a build writes

A static build lists the published pages with `listRoutes()` of the content source and renders each one. The API or the snapshot store must be reachable and must hold the published site.

- Every published page of every served language is listed, whatever its delivery mode. A page with a mode that renders on request becomes a file that changes only with the next build.
- A site with `never` mode lists the default language only.
- File routes are not in the list. See [File routes](./pages.md#file-routes).
- The not-found page of the default language is written as `/404.html`. Each language with a path prefix gets `/<prefix>/404.html`.

### What cannot be static

| Feature | In static files |
| --- | --- |
| A language parameter | Not possible. The build stops. |
| Previews, the site preview, the edit page with drafts | Need a server |
| The revalidation route, the forms relay, the search route | Need a server |
| Rules about the visitor | Decided once at build, for a visitor in no audience with the first part of each experiment |
| Several sites by address | Not possible. A static build serves one site. |
| File routes with delivery `proxy` | Need a server |
| Redirects | Only if your host can apply them |

An editor who needs the canvas needs a server deployment. Keep a server for the editor when you publish static files for visitors. [integration.md](../integration.md#static-output) says what your integration writes.

### The functions

`generationRoutesOf(input, source)` returns `{ pages, notFound, frozen }`. `input` is `{ static, siteId, site, delivery, appBaseUrl }`. `pages` are addresses below the app base. `notFound` is `{ route, fileName }[]`. `frozen` counts pages whose mode renders on request. It answers no route when `static` is `false`. `generationSourceOf(config, env, variablePrefix)` builds the source from the configuration, with the variables `<prefix>SOURCE`, `<prefix>API_URL`, and `<prefix>SNAPSHOT_DIRECTORY` applied. Both are in the Node entry.

`notFoundRoutesOf(site, appBaseUrl)` lists the not-found routes: the address of the content path `/_vitrant/not-found` in each language. The route resolves to `not-found` and renders the 404 entry. `generatedFileOf(notFound, route, status?, shellRoute?)` names the file the build writes for a route.

| Message | Cause | Fix |
| --- | --- | --- |
| `A generated site is one file per path, so a parameter cannot choose its language. Keep the language in the path, or serve the site from a server that renders on request.` | A language parameter. Your framework can word the last part differently. | Use paths, or a server. |
| `The generation stopped, because ... did not list the published pages of site "x" in "l" (reason): start it, or set VITRANT_API_URL to the source that holds the site.` | The source is not reachable. For a snapshot source the variable is `VITRANT_SNAPSHOT_DIR`. | Start the API, or set the variable. |
| `The generation stopped, because ... lists no published page of site "x" in its default language "l": publish the site, or set VITRANT_API_URL to the source that holds it.` | Nothing is published. | Publish the home page. |

To verify: count the pages the build wrote against the published pages in the admin, open `/404.html`, and open a page of each language.
