# Delivery: languages and countries

This file is one of the topic files of the delivery docs: how a frontend reads published content and serves it. It is the same for every framework. Read [overview.md](../overview.md) and [content-model.md](../content-model.md) before this file. [llms.txt](../../llms.txt) says when to read each file.

## Contents

- [Languages](#languages)
- [Countries](#countries)

## Languages

Read this when the site has more than one language, or will have more later.

### Where the settings live

An administrator sets the languages of each site in the admin under **Languages**, and its countries under **Country versions**. A site can have any languages and any countries. Your frontend reads them from Vitrant and works with what the administrator sets. Every language and country in these files is an example, such as English (`en`), German (`de`), and Austria (`at`). Never take one as the default or as the full list.

The card **Language in addresses** has three choices:

| Choice in the admin | `localePrefix` and `localeParameter` | Example: `/about` in German (`de`), with English (`en`) as the default |
| --- | --- | --- |
| **In the path** | `non-default` (default) | `/de/about`, and `/about` for the default |
| **In the path**, with **Name the language in addresses of the default language too** | `always` | `/de/about`, and `/en/about` for the default |
| **As a parameter**, with **Parameter name** | `non-default` or `always`, plus `localeParameter: 'lang'` | `/about?lang=de` |
| **Not in the address** | `never` | `/about` only. The other languages have no address. |

A language is a lower case BCP 47 tag, such as `de` or `de-at`. The code calls the tag `locale`.

A parameter name is a lower case letter, then lower case letters, digits, `-`, or `_`, at most 32 characters. `q`, `locale`, `path`, `entry`, `route`, `kind`, `template`, `token`, `to`, `block`, `capture`, `limit`, `constructor`, and `prototype` are reserved. A parameter cannot be used with a prerendered delivery mode.

### The languages of a build

An integration reads the languages from the site record when it builds. A change in the admin takes effect with the next build.

- When the options of your frontend name one of `locales`, `defaultLocale`, `localePrefix`, `localeParameter`, or `countries`, they are the source of all of them, and nothing is read. A missing `defaultLocale` is then `en`, and a missing `localePrefix` is `non-default`. So name `locales` and `defaultLocale` together.
- Name them only for a build that runs before the site exists or without the API. Keep them equal to the admin yourself. The admin shows a note when they differ.

`withSiteLanguages(options, run, env, say)` of `@vitrant/core` implements this for a build. `run` is `{ mode: 'skip' | 'try' | 'must', variablePrefix: string, fetch?, basePath? }`. `skip` reads nothing, `try` continues with English alone when the read fails, and `must` stops the build. `basePath` is `{ setting, value, development }`. With it, a run that is not `skip` also compares the base path with the site, see [The base path](./addresses.md#the-base-path).

English alone is a built-in last resort of the package for a run that knows no language. It is not a default to keep. A production build must read the languages of the site from the API, or name them in the configuration with `locales`, `defaultLocale`, and `localePrefix`. The files of your stack give the names of its options and variables, and say which of its runs stops. To verify a build, open one published page in each language of the site.

| Message | Cause | Fix |
| --- | --- | --- |
| `The languages of site "x" could not be read from the content API at U: R. Start the API and create the site first, or name the languages in the configuration of the frontend (locales, defaultLocale, localePrefix) for a build without them.` | The build cannot read the site record. In development it adds `Until then this run serves English alone.` | Start the API and create the site, or name the languages. |
| `The site URL of this build is A, and the address of site "x" is B. The pages of this build name A. Remove siteUrl and VITRANT_SITE_URL to use the address of the site.` | You set a site URL that differs from the admin. | Remove the override, unless this deployment is a staging host. |
| `A prerendered page is one file per path, so a parameter cannot choose its language. Set the delivery to on demand or server rendered, or keep the language in the path.` | A language parameter with a prerendered mode. | Change one of the two. |
| `A site with no language in its addresses takes no language parameter.` | `localeParameter` with `localePrefix: 'never'`. | Remove the parameter. |
| `The former language parameter is the name the addresses carried before. It cannot be the name of the language parameter in use.` | Both options have the same name. | Remove `formerLocaleParameter`. |

### Redirects between address forms

The server answers these before it shows a page:

| Case | Function | Status |
| --- | --- | --- |
| `always` mode, a page or file opened without a language | `localePrefixRedirectOf(site, split, resolution, search)` | 301 to the default language |
| The request carries the former parameter, set as `formerLocaleParameter` | `formerAddressOf()` then `formerAddressRedirectOf()` | 301 |
| The language moved from the path to a parameter, and nothing is at the old path | The same two functions | 301 |

`formerAddressOf(site, request, { kind }, appBase)` returns an attempt, or nothing. Resolve the attempt, then pass both to `formerAddressRedirectOf(attempt, resolution)`. It returns a redirect only when the new address is a page or a file. A redirect that an editor stored answers before this.

Send the header `Content-Language` with the language of the answer. `answerLanguageOf(split, resolution, moved?)` gives the value. For a not-found page in another language than requested it gives both, such as `de, en`.

### The language switch

```ts
import { languageVersionsOf, type LocaleSite, type ResolveResponse } from '@vitrant/core'

export function languageSwitch(site: LocaleSite, appBase: string, resolution: ResolveResponse) {
  return languageVersionsOf(site, appBase, resolution)
}
```

The pages of an integration already carry the result as `languageVersions` of the page state. It is `{ locale, href }[]`.

- The list is empty when fewer than two versions are published, on a 404 page, and on a file. Hide the switch then.
- Link only to the versions in the list. A language without a published version has no entry.
- In `never` mode the list is empty, because only the default language has an address.
- Mark the entry whose `locale` equals the `locale` of the snapshot as current.
- In a preview the list shows the versions of the published page.
- Vitrant gives no language names. Name a language in your code, for example with `Intl.DisplayNames`.

`languageOf(locale)` of `@vitrant/core` returns the language part of a tag: `de` for `de-at`.

To verify: publish a page in two languages, open each address, and use the switch in both directions. `<html lang>` names the language of each page. See [The language of the document](./head-and-search.md#the-language-of-the-document).

### The words your own code writes

Content, menus, and settings come from Vitrant in each language. Some words come from your code, such as the preview notice, the text of a search box, or a message next to a form field. These words are the only place where your project lists languages. The list must follow the languages of the site.

```ts
import { languageOf } from '@vitrant/core'

const ENGLISH = { search: 'Search', send: 'Send' }

export type Words = typeof ENGLISH

const GERMAN: Words = { search: 'Suchen', send: 'Senden' }

const WORDS: Readonly<Record<string, Words>> = { en: ENGLISH, de: GERMAN }

export function wordsOf(locale: string, defaultLocale: string): Words {
  const entryOf = (tag: string) => (Object.hasOwn(WORDS, languageOf(tag)) ? WORDS[languageOf(tag)] : undefined)
  return entryOf(locale) ?? entryOf(defaultLocale) ?? ENGLISH
}
```

- The two entries are examples. Write one entry for each language of the site, and remove an entry that no site of yours uses.
- A language without an entry reads the words of the default language of the site. Take `defaultLocale` from the configuration that your integration gives, or from `source.describeSite()`.
- The last `ENGLISH` only keeps the types complete. Write words for the default language of the site, so visitors never get it.
- After an administrator adds a language, add its words.

## Countries

Read this when the site serves different content or different domains for different countries.

### The model

An administrator adds countries under **Country versions** in the admin. Each country is `{ code, languages, defaultLanguage, domain?, timeZone? }`, with an ISO 3166 code in lower case.

- A page of a country has one tag of language and country, such as `de-at`.
- The Global version of a page has the language alone, such as `de`. A country shows the Global page when it has no version of its own.
- A site with countries needs the language in the path of its addresses. A language parameter and `never` mode are not possible.

| Where the country lives | Example: `/about` in German (`de`) for Austria (`at`) | What you deploy |
| --- | --- | --- |
| On the address of the site | `/de-at/about` | Nothing new. Build and deploy again after the countries change. |
| On its own domain `https://example.at` | `https://example.at/about`, or `https://example.at/en/about` for a second language | One more deployment with the country option, such as `VITRANT_COUNTRY=at`. |

### A deployment serves one origin

A deployment without a country serves the address of the site: the Global tags and every country without a domain. A deployment with a country serves the tags of that country alone, on its domain.

| Function of `@vitrant/core` | Returns |
| --- | --- |
| `servedLocales(site, country?)` | The language tags this deployment serves. |
| `servesLocale(site, locale, country?)` | Whether it serves one tag. |
| `deploymentCountryOf(site, country)` | The country record of the deployment, or `undefined`. |
| `deploymentCountryProblem(site, country)` | A sentence when the country option cannot be served, else `undefined`. |
| `deploymentOrigin(site, country?, named?)` | The origin of this deployment. `named` wins. |

A request for a tag that another deployment serves answers a 301 to the full address on that origin. Its resolution holds only `kind`, no content. The integrations do this. When you build your own server, use `resolveServed()` and pass `country`.

| Message | Cause | Fix |
| --- | --- | --- |
| `The option "country" names a country the site does not list. Add the country to the site under Country versions, or remove the option.` | Wrong code. | Correct the code or add the country. |
| `The option "country" names a country without a domain. A deployment with this option serves the domain of the country. Give the country a domain under Country versions, or remove the option, so this deployment serves the country on the address of the site.` | The country has no domain. | Give it a domain, or remove the option. |
| `A site with countries names the language in the path of an address. Put the language in the path first, under Languages.` | An editor adds a country to a site with a language parameter. | Change **Language in addresses** to **In the path**. |
| `A site with countries needs the language in its addresses. Choose "In the path" under Languages first.` | An editor adds a country to a site with `never` mode. | The same. |

### The country switch

`countryVersions` of the page state lists the versions of the current page by country: `{ country, locale, href }[]`. `country` is a country code or `global`. `countryVersionsOf(site, origin, appBase, resolution)` gives the same list.

- Show the switch only when the list has entries.
- `href` can be a full URL on another domain. Use a plain anchor for it, never a client router link.
- A Global page that a country shows has the address of the country and is its own canonical URL.

```ts
import { countryNameOf, countryOfLocale, GLOBAL_COUNTRY, localeTimeZone, type SiteCountry } from '@vitrant/core'

export function describeLocale(site: { countries?: readonly SiteCountry[]; timeZone?: string }, locale: string) {
  const code = countryOfLocale(site, locale) ?? GLOBAL_COUNTRY
  return { country: countryNameOf(code), timeZone: localeTimeZone(site, locale) }
}
```

### Dates, numbers, and zones

The languages and countries of the site decide every format. There is no separate setting for formats. Never write a fixed locale, currency, or time zone into your code.

| Value | Format it with |
| --- | --- |
| Number, date, time | `Intl` and the `locale` of the page, such as `context.locale` |
| A day without a time (`YYYY-MM-DD`) | `timeZone: 'UTC'`, so the day stays the same day everywhere |
| A time | `timeZone: localeTimeZone(site, locale)`: the zone of the country, else the zone of the site, else UTC |
| An amount of money | `currencyOfLocale(site, locale)` of `@vitrant/core`: the currency of the country in the tag |

- `site` is an object with `countries` and `timeZone`. `source.describeSite()` returns both. The public configuration of some integrations has the countries and not `timeZone`. The files of your stack say so.
- `currencyOfLocale()` returns nothing for a Global page, whose tag names no country. Then take the currency from the content, for example from a field of the block, or write the number without a currency.
- A country that shows the Global page shows the amount of that page. Give the country its own version when its amount or currency differs.
- Never use the zone of the server.

To verify: open an address of each country, check the canonical link and the switch, and open a Global page that a country shows.
