# Delivery: several sites

This file is one of the topic files of the delivery docs: how a frontend reads published content and serves it. It is the same for every framework. Read [overview.md](../overview.md) and [content-model.md](../content-model.md) before this file. [llms.txt](../../llms.txt) says when to read each file.

## Contents

- [Several sites](#several-sites)

## Several sites

Read this when one Vitrant install holds several sites, or one deployment serves more than one.

### Choose

| Choice | How | Use it when |
| --- | --- | --- |
| One deployment per site (default) | Set the site id of each deployment | Always, unless the sites share one build and one server |
| One deployment for several sites | `VITRANT_SITES=by-address` or the matching option, at build | The sites share the blocks, the build, and the server |

An administrator gives each site its address under **Site address**: **Public address**, and **Path after the domain**, the path that the site lives under. The path has up to three segments of lower case letters, digits, `-`, and `_`, needs an address, and is not `/admin` or `/api`. A site with a path cannot have country domains. With the path, two sites can share one host.

A deployment of one site must use the same value as its base path, see [The base path](./addresses.md#the-base-path).

### Rules for one deployment per site

- Set a different `siteId` and webhook secret in each.
- Add one webhook per site.
- Never share a render cache between two deployments.
- When an administrator renames a site id, the old id keeps answering. Set the new id and deploy.

### One webhook secret for several sites

This is a limit of the product today, in a deployment for several sites.

- The server reads one `VITRANT_WEBHOOK_SECRET`.
- The admin makes a new secret for each webhook, and it has no field to enter one. So the webhooks of two sites that you add in the admin have two secrets.
- Works: the calls of the one webhook whose secret is in `VITRANT_WEBHOOK_SECRET`.
- Does not work: the calls of the other webhooks. They answer 401, so a publish on those sites does not clear what your frontend holds in its cache for them.
- The write API of Vitrant accepts a `secret` of 1 to 200 characters for a webhook, and 16 or more are recommended. The admin has no screen for it, and this documentation does not describe that API.

One deployment per site does not have this limit. Tell the owner about it before you choose one deployment for several sites.

### How a deployment for several sites decides

It builds an index from the addresses of all sites and resolves each request:

```ts
import { createSiteIndexCache, requestHostOf, resolveSite, siteAddressSourceFor, siteBaseOf, siteCacheKeyOf } from '@vitrant/core/server'

const addresses = siteAddressSourceFor({ source: 'api', apiUrl: 'http://127.0.0.1:4400', snapshotDirectory: '' })
const index = createSiteIndexCache({ read: () => addresses.read(), ttlMs: 60_000 })

export async function siteOf(request: Request, appBase: string, trustProxy: boolean) {
  const url = new URL(request.url)
  const host = requestHostOf(Object.fromEntries(request.headers), { trustForwardedHost: trustProxy })
  if (host === undefined) {
    return undefined
  }
  const resolution = resolveSite(await index.indexOf(), { host, path: url.pathname })
  return resolution === undefined ? undefined : { ...resolution, basePath: siteBaseOf(appBase, resolution), cacheKey: siteCacheKeyOf(resolution) }
}
```

`resolveSite(index, { host, path, protocol? })` returns `{ siteId, origin?, country?, prefix, path }` or `undefined`.

| Rule | Reason |
| --- | --- |
| A host that no site declares gets a 404, `No site answers at this address.` | No site is the default. |
| The longest path prefix on a host wins, by whole segments. | `/b2b` is not `/b2bx`. |
| `www.example.com` and `example.com` are two hosts. | The site record names one. |
| Take origin, country, and prefix from the answer, never from the request. | The `Host` header comes from the visitor. |
| Key every cache by `siteCacheKeyOf()`. | A cache keyed by the raw host can mix sites. |
| Trust `X-Forwarded-Host` only behind your own proxy. | Any visitor can send it. |
| Use the prefix as part of the base path (`siteBaseOf()`). | Pages hold no prefix. |

`buildSiteIndex(entries, overrides?)` builds the index. `overrides` maps `host` or `host/path` to a site id, or to `{ siteId, country? }`, for a staging host. A problem of the index is listed in `problems`, such as `The address H is claimed by the sites a and b, so it resolves to no site.` or an override that names a site without an address. Log these.

The description of each site (languages, countries, delivery, search, not-found path) comes from `siteDescriptionSourceFor(settings).read(siteId)`. Keep it in `createKeyedCache({ read, ttlMs })`, which gives `get(siteId)` and `clear(siteId?)`. From a snapshot store, a missing description throws `The snapshot store has no description of site "x". The site does not exist, is offline, or has no address, or the API did not write it yet. Give the site an address, or start the API once.`

### What changes in this mode

- The build needs no site and no site id.
- Languages and search come from the site description at request time.
- The API must run, unless the snapshot store holds the descriptions.
- The app base stays `/`. The path of a site is added per request. Write your own addresses through the helper of your binding.
- Prerendered routes render on request. Static output is not possible.
- A webhook call names its site in the body. Use `freshRevalidateSiteOf(verdict.request, index)` with the index cache of the sample above. It reads the index again for an unknown site. Answer 404 with `The call names no site this deployment serves.` for `unknown`, and 503 for `unavailable`. Never decide the site of a webhook from its host, because Vitrant can call an internal address.
- Cookies of two sites on one host by path are shared by the browser. Give a site its own host where that matters.

### Temporary addresses

A site whose address is an IP address or `localhost` in this mode is temporary. Its pages get `robots: noindex` (`isTemporarySite()`).
