# Delivery: rules about the visitor

This file is one of the topic files of the delivery docs: how a frontend reads published content and serves it. It is the same for every framework. Read [overview.md](../overview.md) and [content-model.md](../content-model.md) before this file. [llms.txt](../../llms.txt) says when to read each file.

## Contents

- [Rules about the visitor](#rules-about-the-visitor)

## Rules about the visitor

Read this when editors show a block to an audience, or run an experiment.

### What a rule is

An editor makes audiences and experiments under **Audiences and experiments**, and adds a rule to a block under **Visibility**: **Only for an audience** or **Part of an experiment**. An experiment has two to four parts with shares.

Publish writes the page once, with all blocks and a table of the rules (`snapshot.deferred`), and sets `requestPhase`. The frontend decides the table on its server for each request.

**A rule is not a permission.** The API answers the whole page, with every block, to anyone who asks. Nothing confidential belongs behind an audience. What you must guarantee: a block that a visitor is not shown never reaches the browser of that visitor.

### What an integration must do

1. Decide the delivery mode with `deliveryModeOfSnapshot()`. A page with a table is `server-rendered`.
2. If `snapshot.deferred` is absent, render the page as before. Set no cookie.
3. Else read the signals, assign the parts, and decide the page with `visitorPageOf()`.
4. Render `result.snapshot`, and pass `result.experiments` to the render environment.
5. Never put the unresolved `snapshot` into HTML, a hydration payload, or a data response.
6. Send `result.headers`.
7. Send `result.setCookie` as `Set-Cookie` when it is present, and never store it with a cached body.
8. Keep a rendered answer only when `result.renderCache.store` is `true`, under `renderCache.key`, and never after `renderCache.notAfter`.
9. In a preview, use `viewAsPreviewOf()`, set no cookie, and send `no-store`.
10. Declare in the manifest that you decide rules.

The files of your stack say what its integration does and which options it has.

```ts
import { randomBytes } from 'node:crypto'
import {
  assignmentSecretProblem,
  cookieFromHeader,
  signalMappingOf,
  siteCacheKeyOf,
  type SiteResolution,
  type Snapshot,
  visitorPageOf,
  visitorSeedFromBytes,
} from '@vitrant/core/server'

const mapping = signalMappingOf()

export function decide(request: Request, snapshot: Snapshot, site: SiteResolution, secret: string | undefined) {
  const url = new URL(request.url)
  const usable = secret !== undefined && assignmentSecretProblem(secret) === undefined
  return visitorPageOf(
    snapshot,
    {
      header: (name) => request.headers.get(name) ?? undefined,
      query: (name) => url.searchParams.get(name) ?? undefined,
      cookie: (name) => cookieFromHeader(request.headers.get('cookie'), name),
    },
    {
      mapping,
      context: { now: new Date(), ownHosts: [url.host] },
      ...(usable
        ? {
            assignment: {
              secrets: [secret],
              drawSeed: () => visitorSeedFromBytes(randomBytes(16)),
              consent: () => cookieFromHeader(request.headers.get('cookie'), 'site_consent') === 'yes',
              secure: url.protocol === 'https:',
            },
          }
        : {}),
      cache: { siteCacheKey: siteCacheKeyOf(site), address: url.pathname, tags: [...snapshot.tags], mode: 'server-rendered', revalidateSeconds: 60 },
    },
  )
}
```

For a deployment of one site, give any stable text for `siteCacheKey`, such as the site id.

`visitorPageOf(snapshot, read, options)`:

| Option | Type | Default | Effect |
| --- | --- | --- | --- |
| `mapping` | `SignalMapping` | required | Where each signal comes from, from `signalMappingOf()` |
| `context.now` | `Date` | required | The time of the request |
| `context.ownHosts` | `string[]` | none | Hosts of the site. A referrer from one of them is no referrer. |
| `context.trustedProxy` | `boolean` | `false` | Allows the country and segment headers |
| `assignment.secrets` | `string[]` | none | The secret, then the previous one |
| `assignment.drawSeed` | `() => string` | required with `assignment` | A new random visitor seed from a secure source |
| `assignment.consent` | `() => boolean` | no | The answer of the visitor. Only `true` puts the visitor into a part. See [Consent](#consent) |
| `assignment.secure` | `boolean` | `false` | The `Secure` flag of the cookie |
| `assignment.path` | `string` | `/` | The path of the cookie. Use the site prefix with several sites. |
| `cache` | `{ siteCacheKey, address, tags, mode, revalidateSeconds }` | required | What the cache rule needs |
| `deciders` | `Record<string, RuleDecider>` | none | The decide function of your own rule type. It cannot replace a built-in one. |

It returns:

| Key | Meaning |
| --- | --- |
| `snapshot` | The page with every block decided, without `deferred` and `requestPhase`. Hidden blocks, their headings, and links and assets that only they use are gone. |
| `experiments` | The part of each experiment this visitor sees |
| `headers`, `renderCache` | See [The cache rule](#the-cache-rule) |
| `setCookie?`, `cookie?` | The cookie to set |
| `varianceKey`, `versions` | The name of this page build, and how many builds the page has |
| `nextBoundary?` | The next moment a date window changes |
| `signalsRead` | The signals the rules read |
| `hadTable` | Whether the page had rules |
| `undecided` | Rules that could not be decided: `{ occurrenceId, type, reason }`. Their blocks show. Log them. |

The single steps are `signalsOf(read, mapping, context)`, `experimentsOfSnapshot(snapshot)`, `assignmentOf(experiments, options)`, `resolveForRequest(snapshot, signals, options?)`, `visitorCacheOf(resolved, input)`, and `setCookieHeaderOf(cookie)`. `resolveForBuild(snapshot, { now? })` decides for a build that writes files. `visitorPreviewOf(snapshot, signals)` and `viewAsPreviewOf(snapshot, viewAs)` decide for a preview. `versionsOfSnapshot(snapshot)` counts the page builds. All of these are in the Node entry `@vitrant/core` and not in the browser entry.

Menus can hold rules too. Decide each menu snapshot with `visitorPageOf()`, give `drawSeed: () => ''`, and never send the cookie of that call. A visitor with a cookie then sees their part, and a visitor without one sees the first part.

### The signals

| Admin label | Signal | Default source |
| --- | --- | --- |
| **Language of the visitor** | `visitorLanguage` | `Accept-Language` |
| **Device of the visitor** | `deviceClass` (`phone` or `desktop`) | `Sec-CH-UA-Mobile`, then `User-Agent` |
| **Site the visitor came from** | `referrerHost` | `Referer` |
| **Campaign source**, **Campaign medium**, **Campaign name** | `campaignSource`, `campaignMedium`, `campaignName` | `utm_source`, `utm_medium`, `utm_campaign` |
| **Country of the visitor** | `visitorCountry` | None |
| **Audiences of your own system** | `segments` | None |

The country and the segments are read only when you name a header and set `trustedProxy: true`. The segments header is a list of names with commas, at most 50.

```ts
import { signalMappingOf } from '@vitrant/core'

export const mapping = signalMappingOf({ visitorCountry: { header: 'x-country' }, segments: { header: 'x-segments' } })
```

A name that is no header or parameter name throws `The signal mapping of "x" names "y", which is not the name of a header or a parameter.`

- Always make your proxy remove these headers from the request of a visitor and write its own, or a visitor can claim any country or audience.
- A signal that is not known never matches "is one of". It matches "is none of" and "is not known".
- Vitrant never looks up an IP address.

### Consent

A visitor goes into a part of an experiment only with consent. The default is no. Without consent the visitor sees the first part, gets no `vitrant_assignment` cookie, and loses a cookie that the browser holds. Audience rules need no consent.

Build the whole path, or no experiment ever splits a visitor:

1. Your project shows its own cookie banner. Vitrant has none. Ask the user for the look, the words, and what the banner names. Offer yes and no. Do not show it on a `/_vitrant/` page.
2. The banner stores the answer where the server reads it, which is a cookie.
3. Your server answers `true` in `assignment.consent` only when that cookie says yes. The files of your stack give the name of its hook, option, or variable.
4. The embeds have their own consent store. Vitrant does not link the two. To link them, give the embeds a consent hook that reads the answer of the banner.

This module does steps 2 and 4 with no framework. The cookie name `site_consent` and the value `yes` are examples:

```ts
import { createSessionConsent, type VitrantConsentHook } from '@vitrant/core'

const COOKIE = 'site_consent'
const listeners = new Set<() => void>()

/**
 * Tells whether a Cookie header, or `document.cookie`, holds a yes.
 */
export function hasConsent(cookies: string): boolean {
  return cookies.split(';').some((part) => part.trim() === `${COOKIE}=yes`)
}

/**
 * Tells the banner whether to show: not after an answer, and never on a tool page.
 */
export function asksForConsent(): boolean {
  return !location.pathname.includes('/_vitrant/') && !document.cookie.split(';').some((part) => part.trim().startsWith(`${COOKIE}=`))
}

/**
 * Keeps the answer for 180 days, for the server and for the embeds.
 */
export function storeConsent(yes: boolean): void {
  document.cookie = `${COOKIE}=${yes ? 'yes' : 'no'}; Path=/; Max-Age=15552000; SameSite=Lax`
  for (const listener of listeners) {
    listener()
  }
}

/**
 * Gives the embeds the answer of the banner. Without a yes, the visitor can still allow one provider for the tab.
 */
export function createLinkedConsent(): VitrantConsentHook {
  const own = createSessionConsent()
  return {
    granted: (provider) => (typeof document !== 'undefined' && hasConsent(document.cookie)) || own.granted(provider),
    request: (provider) => own.request(provider),
    subscribe: (listener) => {
      listeners.add(listener)
      const stop = own.subscribe(listener)
      return () => {
        listeners.delete(listener)
        stop()
      }
    },
  }
}
```

- With the linked hook, one yes loads every embed. So the banner text must name the embeds and the experiments. For two separate answers, store two cookies.
- The server reads the answer with the next page request.
- Give the visitor a way to change the answer later, such as a link that calls `storeConsent(false)`.
- A site that has a consent tool uses the cookie of that tool in place of this one. Ask the user which tool the site has.

### The cookie of an experiment

| Property | Value |
| --- | --- |
| Name | `vitrant_assignment` (`ASSIGNMENT_COOKIE`) |
| Holds | A random number, the time of the last write, the parts, and a signature. No signal and no personal data. |
| Life | 90 days. Written again after 45 days. |
| Flags | `HttpOnly`, `SameSite=Lax`, no `Domain`, `Secure` on `https` |
| Limits | 2048 characters and 20 experiments |

The secret is `VITRANT_ASSIGNMENT_SECRET`, at least 16 characters, never the webhook secret. To change it, put the old one into `VITRANT_ASSIGNMENT_SECRET_PREVIOUS` and remove that after 90 days.

| Message | Cause | Fix |
| --- | --- | --- |
| `No assignment secret is set, so every visitor sees the first part of each experiment.` | No secret | Set `VITRANT_ASSIGNMENT_SECRET`. |
| `The assignment secret has N characters, and it needs at least 16. Until then every visitor sees the first part of each experiment.` | A short secret | Use a longer one. Some integrations stop the start with this. |

### The cache rule

A page with a table gets `cache-control: private, max-age=0, must-revalidate`, no surrogate keys, and no validator. A shared cache must not store it. A CDN or a proxy in front must keep this header, pass `Cookie` to the server, and pass `Set-Cookie` to the visitor.

A page without a table keeps its normal headers.

### What a block sees

A block sees no signal and no rule. It receives only `context.experiments`, a map from experiment id to the part id the visitor sees. Use it to record the exposure in your analytics. Vitrant measures nothing. The map is empty on a page without experiments and in the editor without **View as**.

### Declare it in the manifest

A frontend that does not decide rules shows every block to every visitor. The admin tells editors so. A frontend that decides them declares it with `withRequestRules(declaration, { resolves: true, assignsArms: true })` on the declaration of `frontendDeclarationOf()`. Set `assignsArms` to `true` only when you write the cookie. The integrations declare this themselves.

To verify: publish a page with an experiment, then run `curl -s -D - -o /dev/null -H 'cookie: site_consent=yes' URL`, with your consent cookie. The answer has `cache-control: private, max-age=0, must-revalidate` and, with a secret, `set-cookie: vitrant_assignment=`. Without the consent cookie, it has no `set-cookie`. Check that the HTML does not hold the text of the other part.
