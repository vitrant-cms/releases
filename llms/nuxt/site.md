# Nuxt: languages, previews, search, delivery, and visitors

This file is one of the topic files of the Nuxt docs. Read [setup.md](setup.md) first. [llms.txt](../llms.txt) says when to read each file.

## Contents

- [Languages and countries](#languages-and-countries)
- [Previews](#previews)
- [Search, files, redirects, and the head](#search-files-redirects-and-the-head)
- [Record sources](#record-sources)
- [Form destinations](#form-destinations)
- [Delivery modes and caching](#delivery-modes-and-caching)
- [Rules about the visitor](#rules-about-the-visitor)
- [Several sites](#several-sites)

## Languages and countries

Read this when the site has more than one language or country.

Vitrant owns the languages. The build reads them from the site record. After an administrator changes **Languages** or **Country versions**, build and deploy the frontend again. A restart is not enough. See [core/delivery/languages-countries.md](../core/delivery/languages-countries.md#languages) and [core/delivery/languages-countries.md](../core/delivery/languages-countries.md#countries).

### Addresses

The languages and the countries are those of the site settings. English (`en`) and German (`de`) here are examples.

| Setting of the site | Default language, here English | Second language, here German |
| --- | --- | --- |
| `localePrefix: 'non-default'` | `/about` | `/de/about` |
| `localePrefix: 'always'` | `/en/about` | `/de/about` |
| `localePrefix: 'never'` | `/about` | only one language shows |
| `localeParameter: 'lang'` | `/about` | `/about?lang=de` |

The module resolves all forms. Your code must do these things:

- Use `context.locale` in a block and `snapshot.locale` in the page. Never read the language from the address.
- Pass that locale to `useVitrantMenus()`, `useVitrantSettings()`, and `useVitrantSearch()`.
- Build your own addresses with `sitePathUrl(site, locale, path)` and the whole public configuration as `site`. An object with only `defaultLocale` and `localePrefix` loses a language parameter.
- Wrap them with `useVitrantAddress()`.
- Where there is no page, such as `error.vue`, read the locale with `routeSplitOf(site, route)`. It returns `{ locale, path, prefixed }`. For a plain path use `splitLocale(site, path, localeSearchOf(site, query))`.
- Keep your own words in every language of the site, with the default language as the fallback, as `app/copy/site-copy.ts` does.
- Format dates, numbers, and money as [Dates, numbers, and money](#dates-numbers-and-money) tells.
- For a form with `method="get"`, add each query parameter of its action as a hidden input. The fields replace the query, so the language is lost otherwise.

A language parameter needs a delivery mode that renders on request. A cache or CDN in front of the site must include the parameter in its key.

### When the build cannot read the languages

| Run | Without the languages of the site |
| --- | --- |
| `nuxt build`, `nuxt generate` | Stops |
| `nuxt dev` | Warns and serves English alone |
| `nuxt prepare` | Reads nothing |

English alone is a built-in last resort of the package. It is not a default to keep. A production build must reach the API. When it cannot, name the languages of the site in the `vitrant` options of `nuxt.config.ts`: `locales`, `defaultLocale`, `localePrefix`, and `countries` when the site has them. Keep them equal to the site. The build log shows `The languages of site "<id>" come from the site: ...` when it read them.

### Dates, numbers, and money

The languages and countries of the site decide every format. Never write a fixed locale, currency, or time zone into your code. [core/delivery/languages-countries.md](../core/delivery/languages-countries.md#dates-numbers-and-zones) has the rules.

- `context.locale` and `snapshot.locale` are the locale for `Intl`.
- `useRuntimeConfig().public['vitrant']` has `countries` and `timeZone`. Give the whole object to `localeTimeZone(site, locale)` for a time, and to `currencyOfLocale(site, locale)` for money.
- Write a day without a time with `timeZone: 'UTC'`.

The language names in the schema of the next section, such as `English` and `Deutsch`, are examples of what an editor types. Each item of the switch comes from the editor, and each address from the published versions of the page.

### The language switch

`useVitrantLanguageVersions()` returns the published versions of the current page, `{ locale, href }`, with the page itself. It is empty on the 404 page, on the edit page, and for a draft that is not live. So a switch needs a fallback link that the editor sets.

Make the switch a block with a slot of language items, and let the editor place it in the header menu. [Slots](blocks.md#slots) shows the list block. This is the item block.

File `app/blocks/LocaleLink.schema.ts`:

```ts file=app/blocks/LocaleLink.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'locale-link',
  label: 'Language',
  description:
    'One language of a language switch. It opens the current page in that language, or the page you choose here when there is none.',
  schemaVersion: 1,
  internal: true,
  fields: {
    code: {
      type: 'text',
      required: true,
      inline: true,
      max: 8,
      label: 'Short name',
      description: 'The few letters the header shows, such as EN.',
      example: 'EN',
    },
    language: {
      type: 'text',
      required: true,
      max: 40,
      label: 'Language name',
      description: 'The name of the language in that language, read out by screen readers, such as Deutsch.',
      example: 'English',
      searchable: false,
    },
    locale: {
      type: 'text',
      required: true,
      max: 20,
      pattern: '^[a-z]{2,3}(?:-[a-z0-9]{2,8})*$',
      patternMessage: 'Use the lowercase language tag of the site, such as en or de-at.',
      label: 'Locale',
      description: 'The locale of the site this language is, such as en or de. The current one is marked.',
      example: 'en',
      searchable: false,
    },
    link: {
      type: 'link',
      kinds: ['internal'],
      required: true,
      description: 'The page the language opens when the current page has no version in it, usually the start page of that language.',
    },
  },
}

export default schema
```

File `app/blocks/LocaleLink.vue`:

```vue file=app/blocks/LocaleLink.vue
<template>
  <li class="locale-link" v-bind="annotate()">
    <component
      :is="href === undefined ? 'span' : 'a'"
      class="locale-link__link"
      :href="href"
      :hreflang="locale"
      :lang="locale"
      :aria-current="current ? 'true' : undefined"
    >
      <span aria-hidden="true" v-bind="annotate('code')">{{ node.props.code }}</span>
      <span class="visually-hidden">{{ node.props.language }}</span>
    </component>
  </li>
</template>

<script setup lang="ts">
import {
  type BlockProps,
  hasText,
  isLinkRef,
  sitePathUrl,
  useAnnotate,
  useVitrantLanguageVersions,
  VITRANT_PAGE_KEY,
  type VitrantPublicConfig,
} from '@vitrant/vue'
import { computed, inject } from 'vue'
import { linkedLocaleOf } from './country-links.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const versions = useVitrantLanguageVersions()
const site = useRuntimeConfig().public['vitrant'] as VitrantPublicConfig
const link = computed(() => (isLinkRef(props.node.props.link) ? props.context.resolveLink(props.node.props.link) : undefined))
const named = computed(() => (hasText(props.node.props.locale) ? props.node.props.locale : undefined))
const locale = computed(() => (named.value === undefined ? undefined : linkedLocaleOf(site, named.value, props.context.locale)))
const current = computed(() => locale.value === props.context.locale)
const page = inject(VITRANT_PAGE_KEY, undefined)
const live = page?.status === 'page' && page.renderMode === 'production'
const address = useVitrantAddress()
const own = computed(() => (current.value && live ? address(sitePathUrl(site, props.context.locale, props.context.route)) : undefined))
const href = computed(() => versions.find((version) => version.locale === locale.value)?.href ?? own.value ?? link.value?.href)
</script>

<!-- ... the style block of the language link -->
```

File `app/blocks/country-links.ts`:

```ts file=app/blocks/country-links.ts
import {
  type AddressSite,
  addressOriginOf,
  countryDefaultLocale,
  countryOfLocale,
  findCountry,
  GLOBAL_COUNTRY,
  languageOf,
  localeOf,
  type Site,
  sameAddressSpace,
  sitePathUrl,
} from '@vitrant/vue'

export type CountryLinkSite = AddressSite & Pick<Site, 'locales'>

export interface CountryStart {
  readonly locale: string
  readonly href: string
}

/**
 * Returns the language a locale tag of the site stands for: a tag of a country without that country, and any other
 * tag as it is, because "en-gb" is a plain language on a site that does not list that country.
 */
function languageOfTag(site: Pick<Site, 'countries'>, locale: string): string {
  return countryOfLocale(site, locale) === undefined ? locale : languageOf(locale)
}

/**
 * Names the country of the page a block renders on: the code of the country of its locale tag, or "global".
 */
export function pageCountryOf(site: Pick<Site, 'countries'>, locale: string): string {
  return countryOfLocale(site, locale) ?? GLOBAL_COUNTRY
}

/**
 * Names the locale tag a link of the language switch opens from a page: the tag the editor chose, and on a page of a
 * country that offers the language, that language in the country, so one Global menu serves every country.
 */
export function linkedLocaleOf(site: Pick<Site, 'countries'>, linked: string, page: string): string {
  const country = findCountry(site, countryOfLocale(site, page))
  const language = languageOfTag(site, linked)
  return country?.languages.includes(language) === true ? localeOf(language, country.code) : linked
}

/**
 * Names the locale tag the start page of a country has for a visitor of a page: the language of the page where the
 * country offers it, else the default language of the country, and for Global the default locale of the site.
 */
function startLocaleOf(site: CountryLinkSite, page: string, country: string): string | undefined {
  const language = languageOfTag(site, page)
  if (country === GLOBAL_COUNTRY) {
    return [language, site.defaultLocale].find((tag) => site.locales.includes(tag) && countryOfLocale(site, tag) === undefined)
  }
  const listed = findCountry(site, country)
  if (listed === undefined) {
    return undefined
  }
  return listed.languages.includes(language) ? localeOf(language, country) : countryDefaultLocale(listed)
}

/**
 * Finds the start page a link of the country switch opens when the page has no version in a country. The address is
 * whole where another origin serves the country, and there is none while that origin is not known.
 */
export function countryStartOf(site: CountryLinkSite, page: string, country: string): CountryStart | undefined {
  const locale = startLocaleOf(site, page, country)
  if (locale === undefined) {
    return undefined
  }
  const path = sitePathUrl(site, locale, '/')
  if (sameAddressSpace(site, page, locale)) {
    return { locale, href: path }
  }
  const origin = addressOriginOf(site, locale) ?? ''
  return origin.length === 0 ? undefined : { locale, href: `${origin}${path}` }
}
```

### Countries

A site with countries has one more tag per country and language, such as `de-at`. Pages without a country are **Global** pages. A country shows the Global page unless it has its **Own version** or the page is **Not available** there. Your blocks and pages need no change.

`useVitrantCountryVersions()` returns `{ country, locale, href }`. `country` is a country code or `global`. It lists the same page in the same language in Global and in the other countries. For a country on its own domain, `href` is a whole address. A country switch works like the language switch: find the version of the chosen country, else link to `countryStartOf()` of the file above.

Never redirect a visitor to another country by IP address or browser language. Offer a switch or a link.

A country with its own domain needs its own deployment of the same build with `VITRANT_COUNTRY=<code>`. Set `VITRANT_ADMIN_ORIGINS` on it too. Let only one deployment push the manifest.

### Old addresses

When the site moves the language from the path to a parameter, the old addresses redirect with 301 after a new build. When it moves from a parameter into the path, or renames the parameter, also set `formerLocaleParameter` to the old name.

Verify: open a page in each language and each country of the site. Check `<html lang>`, the canonical link, the `hreflang` links, the header menu, the switch, and the formats. A language without words of your own shows the words of the default language.

## Previews

Read this when you handle drafts, preview links, launches, or **View as**.

A visitor never sees a draft. A draft renders only in these places:

| Place | Address | Notice |
| --- | --- | --- |
| The editor canvas | `/_vitrant/edit` | The admin shows its own |
| The preview in the admin | the real page address, framed | The admin shows its own |
| A shared preview link of an entry | `/_vitrant/preview/<entry id>` | Yours |
| The preview of a launch | `/_vitrant/site-preview/<address>` | Yours |

The link first opens `/_vitrant/preview?token=<token>&to=<path>`. The module sets the cookie `vitrant_preview` (HTTP only, 15 minutes) and redirects. `/_vitrant/leave-preview?to=<path>` removes it. A plain visit ignores the cookie.

### What your frontend does

1. Render `PreviewNotice` when `useVitrantPreviewState().isPreview` is true.
2. Link to `leaveUrl`.
3. Show `issues` when a draft cannot render.
4. Name the launch with `launch.name` and `launch.changes`, with the page `status`.
5. Show `viewedAs` when an editor previews as a certain visitor.
6. Wrap every address that you build with `useVitrantAddress()`.
7. Show your words for the two preview ends in `error.vue`.

`useVitrantPreviewState()` returns:

| Key | Type | Value |
| --- | --- | --- |
| `isPreview` | `boolean` | A draft outside the frame of the admin |
| `leaveUrl` | `string` | The leave address |
| `issues` | `{ code?, message? }[]` | Why a draft did not render |
| `launch` | `{ name, changes }` or missing | Set on pages of a launch preview |
| `viewedAs` | `string` or missing | Words that describe the visitor |
| `sitePreview` | `boolean` | The page is below `/_vitrant/site-preview` |

### The site preview

The site preview shows the whole site as a launch will leave it. The module renders your pages below the prefix, rewrites the links of content, menus, lists, switches, and search results into the prefix, sends `no-store` and `noindex`, and leaves out canonical links. Links that an editor typed into rich text, and links that you build without `useVitrantAddress()`, leave the preview.

`useVitrantAddress()` returns a function `(address) => string`. Below the prefix it adds the prefix. It also adds the base path of the app. `useVitrantAddress({ live: true })` never adds the preview prefix. Use it for the link to the live site.

### View as

An editor can view a draft as a certain visitor. The module decides the visibility rules for that visitor. You write no code, only show `viewedAs`.

See [core/editing.md](../core/editing.md#previews-and-the-preview-notice).

Verify: open a shared preview link of an entry. The page shows the draft and your notice. The leave link returns to the published page.

## Search, files, redirects, and the head

Read this when you add search, downloadable files, a sitemap, or need to know what the head holds.

### Site search

Set the module option `search: { mode: 'published', resultsPath: '/search' }`. Also turn on **Site search** in the settings of the site, with the same mode. Add `search` only for a site with search. `mode` and `resultsPath` must equal **Mode** and **Results path** under **Site search** in the site settings, so read them there first. `/search` is an example.

| Mode | Source |
| --- | --- |
| `off` | No search |
| `published` | An index file that each publish writes. Needs no other service |
| `server` | The search driver of the API |

The index holds pages only. A page with `noindex` in its `robots` property stays out.

`useVitrantSearch(locale?)` returns:

| Key | Type | Value |
| --- | --- | --- |
| `answer` | `Ref<SiteSearchAnswer \| undefined>` | `{ available: true, mode, query, hits }`, or `{ available: false, mode, reason, hits: [] }` |
| `pending` | `Ref<boolean>` | A request runs |
| `failed` | `Ref<boolean>` | The request failed |
| `resultsPath` | `ComputedRef<string \| undefined>` | The content path of the results page |
| `resultsAddress` | `ComputedRef<SiteAddress \| undefined>` | Its address as `{ path, query }` in the current language |
| `hrefOf(hit)` | function | The address of a hit |
| `run(text, limit?)` | `Promise<void>` | Searches. Blank text clears. It never throws |

A hit has `path`, `title`, and `summary`. `reason` is `search-off`, `not-indexed`, or `index-unavailable`. Show a sentence for each state: pending, failed, not available, no hits, and results.

File `app/blocks/SearchBlock.schema.ts`:

```ts file=app/blocks/SearchBlock.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'search',
  label: 'Search',
  description: 'A search field for the whole site. The pages that match are listed under it, each with a link.',
  useWhen: 'Use it once, on the search results page. For links to the sections of one page, use Table of contents.',
  synonyms: ['site search', 'find', 'results', 'query', 'lookup', 'search box'],
  schemaVersion: 1,
  category: 'navigation',
  placeholder: 'Results appear here on the published page, once a visitor has typed something.',
  fields: {
    label: {
      type: 'text',
      searchable: false,
      max: 60,
      default: 'Search this site',
      label: 'Field label',
      description: 'Shown above the field. Say what a visitor can search for.',
      example: 'Search this site',
    },
    placeholder: {
      type: 'text',
      max: 80,
      label: 'Placeholder',
      description: 'Shown inside the field until a visitor types. Leave it empty for a plain field.',
      example: 'A word from the page',
      searchable: false,
    },
    buttonLabel: {
      type: 'text',
      max: 30,
      default: 'Search',
      label: 'Button label',
      description: 'The word on the button next to the field.',
      searchable: false,
    },
    emptyText: {
      type: 'text',
      multiline: true,
      max: 200,
      default: 'No page matches that. Try another word, or a shorter one.',
      label: 'Message for no results',
      description: 'Shown when no page matches what the visitor typed. One or two sentences.',
      searchable: false,
    },
  },
}

export default schema
```

File `app/blocks/SearchBlock.vue`:

```vue file=app/blocks/SearchBlock.vue
<template>
  <section class="search" v-bind="annotate()">
    <form class="search__form" role="search" @submit.prevent="submit">
      <label :for="inputId" class="search__label" v-bind="annotate('label')">
        {{ textOf('label') }}
      </label>
      <div class="search__row">
        <input
          :id="inputId"
          v-model="text"
          type="search"
          name="q"
          class="search__input"
          :placeholder="textOf('placeholder')"
          enterkeyhint="search"
        >
<!-- ... the search button of the form -->
      </div>
    </form>
    <p v-if="editing" class="search__note">{{ schema.placeholder }}</p>
    <p v-else class="search__status" role="status">
      {{ state.kind === 'idle' ? '' : state.text }}
    </p>
    <ol v-if="state.kind === 'results'" class="search__results">
      <li v-for="hit in state.hits" :key="hit.path" class="search__hit">
        <a class="search__link" :href="search.hrefOf(hit)">{{ hit.title }}</a>
        <p v-if="hasText(hit.summary)" class="search__summary">{{ hit.summary }}</p>
      </li>
    </ol>
  </section>
</template>

<script setup lang="ts">
import { type BlockProps, hasText, isEditMode, useAnnotate } from '@vitrant/vue'
import { computed, onMounted, ref, watch } from 'vue'
import schema from './SearchBlock.schema.ts'
import { searchQueryOf, searchStateOf } from './search-state.ts'

type TextField = 'label' | 'placeholder' | 'buttonLabel' | 'emptyText'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const route = useRoute()
const router = useRouter()
const search = useVitrantSearch(() => props.context.locale)
const editing = computed(() => isEditMode(props.context))
const inputId = computed(() => `search-${props.node.occurrenceId}`)
const urlQuery = computed(() => searchQueryOf(route.query['q']))
const text = ref(urlQuery.value)
const state = computed(() =>
  searchStateOf({
    answer: search.answer.value,
    pending: search.pending.value,
    failed: search.failed.value,
    emptyText: textOf('emptyText'),
  }),
)

/**
 * Reads a text field of the block, falling back to the default the schema declares.
 */
function textOf(field: TextField): string {
  const value = props.node.props[field]
  if (hasText(value)) {
    return value
  }
  const fallback = schema.fields[field]?.default
  return hasText(fallback) ? fallback : ''
}

/**
 * Writes the query into the URL, which runs the search and keeps the results page linkable. A query that is
 * already in the URL runs again, so a second press retries a request that failed.
 */
function submit(): void {
  if (editing.value) {
    return
  }
  const trimmed = text.value.trim()
  if (trimmed === urlQuery.value) {
    void search.run(trimmed)
    return
  }
  const others = Object.fromEntries(Object.entries(route.query).filter(([key]) => key !== 'q'))
  void router.push({ query: trimmed.length === 0 ? others : { ...others, q: trimmed } })
}

watch(urlQuery, (query) => {
  if (editing.value) {
    return
  }
  text.value = query
  void search.run(query)
})

onMounted(() => {
  if (!editing.value) {
    void search.run(urlQuery.value)
  }
})
</script>

<!-- ... the style block of the search -->
```

The first gap in the component is the button. Put this there, after the `input`:

```vue
<span v-if="editing" class="search__button"><span v-bind="annotate('buttonLabel')">{{ node.props['buttonLabel'] }}</span></span>
<button v-else type="submit" class="search__button">{{ textOf('buttonLabel') }}</button>
```

The button needs two markups, as the send button of [Forms](render.md#forms) does. `placeholder` stays in the panel, because it is an attribute. The edit page shows no results, so render `emptyText` there for the editor to type into. In edit mode, show the stored values alone, without a fallback.

Each text of the schema above has `searchable: false`. Else the search page is a hit for the words of its own hint. A new manifest with another `searchable` builds the index again when it becomes active.

File `app/blocks/search-state.ts`:

```ts file=app/blocks/search-state.ts
import type { SiteSearchAnswer } from '@vitrant/vue'

export type SearchHit = SiteSearchAnswer['hits'][number]

export type SearchState =
  | { readonly kind: 'idle' }
  | { readonly kind: 'pending'; readonly text: string }
  | { readonly kind: 'notice'; readonly text: string }
  | { readonly kind: 'results'; readonly text: string; readonly hits: readonly SearchHit[] }

export interface SearchStateInput {
  readonly answer: SiteSearchAnswer | undefined
  readonly pending: boolean
  readonly failed: boolean
  readonly emptyText: string
}

const PENDING_TEXT = 'Searching.'
const FAILED_TEXT = 'The search could not be sent. Check your connection and try again.'
const UNAVAILABLE_TEXT = 'Search is not available right now.'
const UNAVAILABLE_TEXTS: Readonly<Record<string, string>> = {
  'search-off': 'Search is switched off on this site.',
  'not-indexed': 'This site has not been indexed yet, so there is nothing to search. Try again later.',
  'index-unavailable': 'Search is not available right now. Try again in a moment.',
}

/**
 * Reads the query out of the `q` parameter of a route, which the router hands over as a string or a list of them.
 */
export function searchQueryOf(value: unknown): string {
  const first = Array.isArray(value) ? value[0] : value
  return typeof first === 'string' ? first.trim() : ''
}

/**
 * Turns the answer of the search into the one state the block shows: the sentence of the status region,
 * and the hits when there are some. A pending request wins over the answer it replaces.
 */
export function searchStateOf(input: SearchStateInput): SearchState {
  if (input.pending) {
    return { kind: 'pending', text: PENDING_TEXT }
  }
  if (input.failed) {
    return { kind: 'notice', text: FAILED_TEXT }
  }
  const answer = input.answer
  if (answer === undefined) {
    return { kind: 'idle' }
  }
  if (!answer.available) {
    return { kind: 'notice', text: UNAVAILABLE_TEXTS[answer.reason] ?? UNAVAILABLE_TEXT }
  }
  if (answer.hits.length === 0) {
    return { kind: 'notice', text: input.emptyText }
  }
  return { kind: 'results', text: resultsSentence(answer.hits.length, answer.query), hits: answer.hits }
}

/**
 * Says how many pages matched, with the query the count belongs to.
 */
export function resultsSentence(count: number, query: string): string {
  return `${count} ${count === 1 ? 'result' : 'results'} for "${query}".`
}
```

This block reads the route and the router, which is the one exception to the block rule: the query of a results page belongs in the address.

File `app/templates/search.schema.json`:

```json file=app/templates/search.schema.json
{
  "$schema": "../../.nuxt/vitrant-json-schema/template-schema.json",
  "name": "search",
  "label": "Search results",
  "description": "The page visitors search the site from. The Search block on it lists the pages that match.",
  "schemaVersion": 1,
  "kind": "page",
  "fields": {
    "title": {
      "type": "text",
      "required": true,
      "max": 70,
      "description": "Shown in the browser tab and as the link text in search results.",
      "example": "Search",
      "semantics": {
        "role": "heading",
        "level": 1
      }
    },
    "description": {
      "type": "text",
      "max": 160,
      "description": "Shown under the title in search results. About 150 characters.",
      "example": "Find a page by a word from it.",
      "semantics": {
        "role": "summary"
      }
    },
    "canonical": {
      "type": "text",
      "max": 2000,
      "label": "Canonical URL",
      "description": "The address search engines treat as the original. Leave empty to use this page's own address.",
      "searchable": false
    },
    "robots": {
      "type": "enum",
      "options": ["index,follow", "noindex,follow", "index,nofollow", "noindex,nofollow"],
      "label": "Robots",
      "searchable": false
    },
    "ogTitle": {
      "type": "text",
      "max": 95,
      "label": "Share title",
      "description": "Shown when the page is shared. Falls back to the title.",
      "searchable": false
    },
    "ogDescription": {
      "type": "text",
      "max": 200,
      "multiline": true,
      "label": "Share description",
      "description": "Falls back to the description.",
      "searchable": false
    },
    "ogImage": {
      "type": "asset",
      "accept": ["image"],
      "label": "Share image",
      "semantics": {
        "role": "media"
      }
    },
    "structuredData": {
      "type": "text",
      "multiline": true,
      "max": 20000,
      "label": "Structured data",
      "description": "JSON-LD as search engines read it. Invalid JSON is not shipped.",
      "searchable": false
    }
  },
  "titleField": "title",
  "sections": [
    {
      "key": "page",
      "label": "Page",
      "fields": ["title", "description"]
    },
    {
      "key": "seo",
      "label": "SEO",
      "fields": ["canonical", "robots", "ogTitle", "ogDescription", "ogImage", "structuredData"],
      "advanced": true
    }
  ],
  "root": {
    // ... the allow list of the block types of the search page
    "require": [
      {
        "type": "search",
        "min": 1,
        "max": 1
      }
    ]
  }
}
```

Let the editor create a page of this template at the `resultsPath` in each language.

**Pages your frontend answers itself.** Until an editor creates that page, the address would answer 404. `provideVitrantOwnPages({ owns, page })` in `app.vue` names addresses your app answers: `owns({ locale, path })` returns true, and `page` renders with the props `locale` and `path` and the status 200. A Vitrant page, redirect, or file at the address wins. `app.vue` above does it with this component.

File `app/vitrant/OwnPage.vue`:

```vue file=app/vitrant/OwnPage.vue
<template>
  <SiteShell :locale="locale" :route="path">
    <main id="content" class="page page--search">
      <h1>{{ schema.label }}</h1>
      <form role="search" method="get">
        <label for="own-search">{{ schema.fields['label']?.default }}</label>
        <input
          id="own-search"
          type="search"
          name="q"
          :value="query"
        >
        <button type="submit">{{ schema.fields['buttonLabel']?.default }}</button>
      </form>
      <p class="search__status" role="status">{{ state.kind === 'idle' ? '' : state.text }}</p>
      <ol v-if="state.kind === 'results'" class="search__results">
        <li v-for="hit in state.hits" :key="hit.path">
          <a :href="search.hrefOf(hit)">{{ hit.title }}</a>
        </li>
      </ol>
    </main>
  </SiteShell>
</template>

<script setup lang="ts">
import { computed, onMounted } from 'vue'
import schema from '../blocks/SearchBlock.schema.ts'
import { searchQueryOf, searchStateOf } from '../blocks/search-state.ts'

const props = defineProps<{ locale: string; path: string }>()
const route = useRoute()
const search = useVitrantSearch(() => props.locale)
const query = computed(() => searchQueryOf(route.query['q']))
const empty = schema.fields['emptyText']?.default
const state = computed(() =>
  searchStateOf({
    answer: search.answer.value,
    pending: search.pending.value,
    failed: search.failed.value,
    emptyText: typeof empty === 'string' ? empty : '',
  }),
)
useHead({ title: schema.label, htmlAttrs: { lang: props.locale }, meta: [{ name: 'robots', content: 'noindex' }] })

onMounted(() => {
  void search.run(query.value)
})
</script>
```

`useVitrantOwnPages()` reads the declaration, and `ownPageOf(pages, address, found)` returns the component for an address that Vitrant does not hold.

### File routes

A file route is an entry that serves a file at a stable address, such as `/downloads/prices.pdf`. Declare a template of kind `file`.

File `app/templates/document.schema.ts`:

```ts file=app/templates/document.schema.ts
import { FILE_KIND, FILE_TEMPLATE_FIELDS, type TemplateSchema } from '@vitrant/vue'

const schema: TemplateSchema = {
  name: 'document',
  label: 'Document',
  description: 'A file at an address of the site, such as a price list. Replace the file in the media library and the address stays.',
  schemaVersion: 1,
  kind: FILE_KIND,
  fields: {
    title: {
      type: 'text',
      required: true,
      max: 120,
      description: 'What editors call this document. Lists and the link picker show it.',
      example: 'Price list 2026',
    },
    ...FILE_TEMPLATE_FIELDS,
  },
  titleField: 'title',
  root: { allow: [] },
}

export default schema
```

`FILE_TEMPLATE_FIELDS` adds `file`, `downloadName`, `disposition` (`inline` or `attachment`), `delivery` (`redirect` or `proxy`), `sitemap`, and `noLocalePrefix`. You write no component.

- A `redirect` file answers 302 to the file at `/_vitrant/assets/<asset>/file`, or below `VITRANT_ASSET_BASE_URL` when you set it.
- A `proxy` file streams the bytes from your server, with range requests. It renders on request, so use it only when a client cannot follow a redirect.
- Link to a file with a link field of kind `internal` that points to the entry.

### Redirects

An editor sets redirects in the admin, and a renamed page creates one. The module answers them. You write no code. Do not add Nuxt `redirect` route rules for content addresses. A redirect leaves with `max-age=0, must-revalidate`, so a browser asks again.

Paths with a trailing slash or upper case letters redirect to the canonical form.

### The head

`page.head` holds the head of a page, and `useHead(page.head)` writes it. It builds:

- `title` from `title`
- `meta description` from `description`
- `meta robots` from `robots`
- `og:title` and `og:description` from `ogTitle` and `ogDescription`, else from title and description
- `og:image` from `ogImage` at width 1200
- the canonical link from `canonical`, else from the page address with the **Site address**
- `og:url` when the canonical is absolute
- one `hreflang` link per language version
- `ld+json` from `structuredData` when it is valid JSON
- `<html lang>` from the language of the entry

The module writes `<html lang>` on every page, also when no component calls `useHead(page.head)`: the language of the text, else the language of the address. It replaces the `lang` of `nuxt.config.ts`. A page of your own that sets another `lang` with `useHead({ htmlAttrs: { lang } })` keeps it. Write no fixed `lang` in `app.vue` or in a layout, because it stays on every page of your own.

Set `titleTemplate` in `app.head` of Nuxt to add the site name. Do not add your own canonical or robots tags to pages.

`seoHead(snapshot, input)` builds the same data from a snapshot, and `vitrantHeadOf(snapshot, input)` adds the language. `input` is `SeoHeadInput`: `pageUrl`, `assetBaseUrl`, `alternates`, `noindex`, `temporaryAddress`, `withoutCanonical`. `structuredDataScript(value)` returns safe JSON text or undefined. `SEO_PROPERTIES` names the property keys, `ROBOTS_OPTIONS` the values for the `robots` enum, and `PREVIEW_ROBOTS` the value of previews.

Canonical links, alternate language links, and the sitemap need an origin. Set **Site address** on the **Overview** of the site, then build again.

### Sitemap and robots.txt

The module writes no sitemap. It gives the data to your server routes.

File `server/routes/sitemap.xml.ts`:

```ts file=server/routes/sitemap.xml.ts
import { sitemapXml } from '../../app/sitemap/sitemap-files.ts'

/**
 * Serves the sitemap of this deployment: every published page of the locale tags it serves, on its own origin.
 */
export default defineEventHandler(async (event) => {
  const pages = await vitrantSitemapEntries(event)
  setResponseHeader(event, 'content-type', 'application/xml; charset=utf-8')
  return sitemapXml(pages)
})
```

File `server/routes/robots.txt.ts`:

```ts file=server/routes/robots.txt.ts
import { robotsText } from '../../app/sitemap/sitemap-files.ts'

/**
 * Serves the robots.txt of this deployment, which names the sitemap of its own origin.
 */
export default defineEventHandler((event) => {
  const origin = vitrantSiteOrigin(event)
  const base = useRuntimeConfig(event).app.baseURL.replace(/\/+$/, '')
  setResponseHeader(event, 'content-type', 'text/plain; charset=utf-8')
  return robotsText(origin === undefined ? undefined : `${origin}${base}/sitemap.xml`)
})
```

File `app/sitemap/sitemap-files.ts`:

```ts file=app/sitemap/sitemap-files.ts
export interface SitemapPage {
  readonly loc: string
  readonly lastModified?: string
  readonly alternates: readonly { readonly hreflang: string; readonly href: string }[]
}

const XML_CHARACTERS: Readonly<Record<string, string>> = { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&apos;' }

/**
 * Writes a text for an XML document, with the five characters XML reserves as entities.
 */
function xmlText(value: string): string {
  return value.replace(/[&<>"']/g, (character) => XML_CHARACTERS[character] ?? character)
}

/**
 * Writes the sitemap of a deployment: one `url` per page with its address, its last change, and one `xhtml:link` per
 * version of the page, which is how a sitemap names the languages and the countries of a page.
 */
export function sitemapXml(pages: readonly SitemapPage[]): string {
  const urls = pages.map((page) => {
    const lines = [
      `    <loc>${xmlText(page.loc)}</loc>`,
      ...(page.lastModified === undefined ? [] : [`    <lastmod>${xmlText(page.lastModified)}</lastmod>`]),
      ...page.alternates.map(
        ({ hreflang, href }) => `    <xhtml:link rel="alternate" hreflang="${xmlText(hreflang)}" href="${xmlText(href)}"/>`,
      ),
    ]
    return `  <url>\n${lines.join('\n')}\n  </url>`
  })
  return [
    '<?xml version="1.0" encoding="UTF-8"?>',
    '<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9" xmlns:xhtml="http://www.w3.org/1999/xhtml">',
    ...urls,
    '</urlset>',
    '',
  ].join('\n')
}

/**
 * Writes the robots.txt of a deployment: every crawler may read every page, and the sitemap of this origin is named
 * when the origin is known.
 */
export function robotsText(sitemapUrl: string | undefined): string {
  return ['User-agent: *', 'Disallow:', ...(sitemapUrl === undefined ? [] : [`Sitemap: ${sitemapUrl}`]), ''].join('\n')
}
```

`vitrantSitemapEntries(event)` returns `{ loc, locale, path, lastModified?, alternates }` for every published page of this deployment, and file routes with `sitemap: true`. It is empty while the origin is not known.

It lists pages that are hidden from search engines too, and an entry holds no robots value. Leave such pages out in your route. For pages that you know, filter by `path`:

```ts
const { search } = useRuntimeConfig(event).public['vitrant'] as VitrantPublicConfig
const pages = (await vitrantSitemapEntries(event)).filter((page) => page.path !== search.resultsPath)
```

`VitrantPublicConfig` is a type of `@vitrant/vue`.

To follow the **Robots** field that an editor sets, make a source with `createApiContentSource({ baseUrl, siteId })` of `@vitrant/vue`, and pass the entries through `indexableEntries()` of [core/delivery/pages.md](../core/delivery/pages.md#the-sitemap). For a static generation, add both routes to the prerender routes:

```ts file=nuxt.config.ts step
hooks: {
  'nitro:init': (nitro) => {
    nitro.hooks.hook('prerender:routes', (routes) => {
      if (nitro.options.static) {
        routes.add('/sitemap.xml')
        routes.add('/robots.txt')
      }
    })
  },
},
```

Verify: `curl http://127.0.0.1:3000/sitemap.xml` lists every published page with absolute addresses.

### Routes of the module

| Route | Answers | Cache | Called by |
| --- | --- | --- | --- |
| `GET /_vitrant/resolve` | The content of an address | by delivery mode, `no-store` for drafts, `private` for visitor rules | The catch-all and preview pages |
| `GET /_vitrant/menus?locale=` | `{ menus }` | `no-store` | `useVitrantMenus()` |
| `GET /_vitrant/settings?locale=` | `{ settings }`, 404 for an unknown language, 503 when unreadable | `no-store` | `useVitrantSettings()` |
| `GET /_vitrant/files?locale=` | `{ files }`, the file routes | `no-store` | Your code, if you need it |
| `GET /_vitrant/search?q=&locale=&limit=` | `SiteSearchAnswer` | `no-store` | `useVitrantSearch()` |
| `POST /_vitrant/forms` | The answer of Vitrant, JSON up to 64 KB | `no-store` | `useVitrantFormSubmit()` |
| `POST /_vitrant/revalidate` | `{ ok, event, paths, locales, purged, purgedByLanguage }` | `no-store` | The publish webhook |
| `GET /_vitrant/extension`, `POST /_vitrant/extension/record-source/search`, `POST /_vitrant/extension/record-source/get`, `POST /_vitrant/extension/form-destination/submit` | The description of the record sources and form destinations, or their answers. 401 for every refused call | `no-store` | The Vitrant API |
| `GET /_vitrant/assets/<asset>/file` | The original file | from the API | File redirects |
| `GET /_vitrant/preview?token=&to=` | 303 with the preview cookie | `no-store` | Preview links |
| `GET /_vitrant/leave-preview?to=` | 303, cookie removed | `no-store` | Your notice |
| `GET /_vitrant/preview/<entry>` | The draft page | `no-store`, `noindex` | Shared links |
| `GET /_vitrant/site-preview/<address>` | The launch page, not frameable | `no-store`, `noindex` | The admin |
| `GET /_vitrant/edit` | The edit page, framed by admin origins only | `no-store` | The admin |
| `GET /_vitrant/board` | The style board | `no-store` | The admin |
| `GET /_vitrant/harness` | The block harness, when enabled | `no-store` | You |

See [core/integration.md](../core/integration.md#the-routes-of-an-integration).

## Record sources

Read this when an editor must pick a record of your own system, for example a product, in a `record` field. The page shows the current values of the record on each request, and no publish is needed when they change. 

Do the steps in this order.

1. Write the sources file, `app/vitrant/sources.ts`. Each export is a source, and the export name is its id.

```ts
import { defineSource } from '@vitrant/vue/server'

export const products = defineSource<{ name: string; price: { amount: number; currency: string } }>({
  label: { one: 'product', other: 'products' },
  search: (text, context) => findProducts(text, context.limit),
  get: (ids) => ({ items: loadProducts(ids) }),
})
```

`search` returns `{ id, title, subtitle?, image? }` rows for the picker. `get` returns `{ items }`, an object that holds the values of each id it knows. An id it does not know is left out. Add `maxAge` (whole seconds) to the answer of `get` when a page may keep its values only for that time. Add `previews`, a map of id to `{ title, subtitle?, image? }`, so a picked record shows its picture and second line in the admin after a reload. The render of a page ignores `previews`. Import with the file extension (`./products-file.ts`), because Node loads this file in development without the Nuxt build.

2. In production, open Settings, under Extensions, and connect the address `<your site>/_vitrant/extension`. Vitrant makes the signing secret and shows it once.
3. Set that secret as `VITRANT_EXTENSION_SECRET` in the environment of the frontend server, and restart the server. Without the secret, every call to `/_vitrant/extension` answers 404, and the server log has one line that names `VITRANT_EXTENSION_SECRET`.
4. In development, start `nuxt dev` with `VITRANT_MANIFEST_TOKEN` set. The module connects the sources with no address and no secret. A save of the sources file shows in Settings, under Extensions, about one second later.
5. Add a `record` field to a block schema with `source: 'products'`. The value of the prop is `RecordValue<T> | null`. Show your own text for `null`: a record that is late (more than `recordDeadlineMs`, 2000 by default), fails, or is gone gives `null`.
6. Format money and dates with the language and the country of the site (`formatTagOf()`), not with a fixed language or currency. The test block reads the currency from the record.
7. In the editor, the prop holds the stored value `{ source, id, label }` until the values arrive, and keeps it when a source fails. Read `values` only when it is there, and show `label` until then.

The module reads the sources file through the alias `#vitrant/sources`. The dev connection runs in a child process of `nuxt dev`, because Node loads the sources file without the Nuxt build. The child restarts on each save below the folder of the sources file. The shared parts are in `@vitrant/core/server` and `@vitrant/devkit`. [core/delivery/records.md](../core/delivery/records.md#record-sources) holds the model.

A page with a record field must render on request or follow a cache window. A prerendered page keeps the values of the build time. A route cache (`swr`) keeps the render for its window, even when a source has a shorter `maxAge`.

## Form destinations

Read this when a form must send its submissions to code of your own frontend, for example to save a reservation in your own system. Your frontend is an extension already when it serves record sources, and it serves form destinations from the same sources file, at the same endpoint, with the same secret. [core/delivery/records.md](../core/delivery/records.md#a-form-destination-of-the-frontend) holds the model.

Do the steps in this order.

1. Export a form destination from the sources file, `app/vitrant/sources.ts`, beside the sources. The export name is its id. The id uses lowercase letters, digits, `-`, and `.`.

```ts
import { defineFormDestination } from '@vitrant/vue/server'

export const reservation = defineFormDestination({
  label: 'Reservation',
  submit: async (values, context) => {
    if (context.test) {
      return { message: 'Test received.' }
    }
    return saveReservation(values, context)
  },
})
```

2. Connect the frontend as for record sources, steps 2 to 4 of [Record sources](#record-sources). The module reads the exports of the sources file through `#vitrant/sources`, so the endpoint, the description, and the development connection list the form destination with no new wiring. A save of the sources file shows it in Settings, under Extensions, about one second later.
3. In the admin, open **Settings**, **Forms**, add a destination of the kind **Extension**, and pick the frontend and the form destination. The label of the destination shows in the list. **Send test** calls `submit` with `context.test` set to `true`.

What `submit` does:

- `values` holds what the visitor typed, by field name: a text, or `true` or `false` for a checkbox. `context` is `{ siteId, locale, country?, destination, form: { id, name }, entry, path?, submittedAt, test, fields }`.
- It returns `{ message }` to show a sentence to the visitor, or nothing. Both count as sent. `message` is plain text of at most 300 characters, in the language of the page. A longer one is cut.
- It returns `{ refusal }` to refuse, with a sentence that a visitor can act on. The visitor sees it in place of the failure sentence of the form block.
- Vitrant waits 10 seconds for the answer. After that the visitor sees the failure sentence, and nothing is sent again.
- A call with `context.test` set to `true` comes from **Send test** or from `vitrant-extension check`. Store nothing, send nothing, and act on nothing for it.
- Write no value of the visitor in a log, and none in the text of an error.
- A `submit` that throws gives the visitor the failure sentence, and the text of the error never leaves the process.

A static site from `nuxt generate` has no server, so it has no endpoint and no form destination. A site manager then uses a webhook destination or a standalone extension.

## Delivery modes and caching

Read this when you choose how pages render, or when published changes do not show.

### Modes

| Mode | Nuxt route rule | Behaviour on a Node server | Behaviour on a static host |
| --- | --- | --- | --- |
| `server-rendered` | `swr: <seconds>` | Renders and caches for `revalidateSeconds`. The webhook removes pages at once | Written once at generation |
| `on-demand` | `isr: <seconds>` | Nitro ignores `isr` on Node: every request renders and nothing is cached. It caches on hosts with an `isr` preset, such as Vercel or Netlify | Written once at generation |
| `prerendered` | `prerender: true` | A server build writes no page. It renders per request without a cache, unless you list the page in `nitro.prerender.routes` | Written once at generation |

Choose:

| Situation | Use |
| --- | --- |
| A Node server, normal site | `defaultMode: 'server-rendered'` and the publish webhook |
| A static host | `nuxt generate` and `defaultMode: 'prerendered'` |
| A host with an `isr` preset | `on-demand` |
| A route that a Node server must render on every request | `on-demand` |

```ts
delivery: {
  defaultMode: 'server-rendered',
  revalidateSeconds: 60,
  routes: [{ pattern: '/articles/**', mode: 'on-demand' }],
},
```

A `pattern` is an absolute path whose last segment can be `*` (one segment) or `**` (any depth). The most exact pattern wins. The module repeats each pattern for each language prefix. A page with a rule that needs the request, and a proxy file route, always renders on request.

Never add your own `routeRules` for content addresses. The module owns them. It keeps `/_vitrant/**` out of every cache, and renders a page with a preview cookie past the cache.

### The publish webhook

For `server-rendered` and `on-demand`, connect the webhook so a publish shows at once. Without it, or when a call fails, a visitor gets the old page until `revalidateSeconds` is over, and the first request after that still gets it.

The module sets `experimental.payloadExtraction: 'client'` when a mode is `server-rendered` or `on-demand`, so each cached page holds its own data. With the value `true`, Nuxt caches the HTML and the data apart, and a page can mix two publishes. Do not set the option to `true` in `nuxt.config.ts`: the module keeps your value.

1. In the admin, open **Sites**, the site, then **Webhooks**.
2. Add a webhook with the address `https://<your-site>/_vitrant/revalidate`. For a site below a path, the address holds the path, such as `https://<your-site>/shop/_vitrant/revalidate`.
3. Subscribe to `entry.published`, `entry.unpublished`, `site.languages-changed`, `site.redirects-changed`, and `site.republished`. Add `site.records-changed` when the frontend serves record sources.
4. Copy the secret that the admin shows. The admin makes it and shows it once.
5. Set it as `VITRANT_WEBHOOK_SECRET` in the environment of the frontend server, and restart the server. The build does not keep it, and a build with the variable set warns.

Without the secret the route refuses every call with 503. A secret of fewer than 16 characters works, and the server warns at start. Use 16 or more random characters. The route purges the addresses below the base path by itself. A wrong signature answers 401. The API sends webhooks only to public addresses, unless it runs with `VITRANT_WEBHOOK_ALLOW_PRIVATE=allow`.

A render that began before a publish can end after the purge and store the old page again. So the route removes the same pages once more, after four read deadlines and one record deadline, 12 seconds by default. The webhook gets its answer before that. A serverless host that stops the function after its answer, and offers no `waitUntil`, never runs the second purge. There such a page stays old until `revalidateSeconds` is over, as above.

The render cache lives in the memory of one server process. With more than one process, set a shared cache storage, or only the process that gets the webhook renews its pages at once:

```ts
nitro: {
  storage: {
    cache: { driver: 'redis', url: process.env['REDIS_URL'] },
  },
},
```

### When Vitrant is down

The deadline, the pause, and the recovery are the same for every frontend: see [core/delivery/production.md](../core/delivery/production.md#behaviour-when-vitrant-is-down). On Nuxt:

- `/_vitrant/resolve` and `/_vitrant/menus` answer 503 with `Retry-After: 5` and `Cache-Control: no-store`. The catch-all page then shows `app/error.vue` with status 503. The module gives every 503 page without a `Retry-After` the same two headers.
- Each request reads in its own scope, with the internal requests of its render and its error page. A read without an answer fails the other reads of that request at once, and the requests of other visitors go on.
- `readDeadlineMs` sets the deadline, and `NUXT_VITRANT_READ_DEADLINE_MS` changes it at start. `nuxt generate` and a prerendered route wait 30 seconds.
- The last good copy of a page is a page the build prerendered, or a render of a `server-rendered` route in the Nitro cache storage. While the API does not answer, Nitro serves the stored render and renders again in the background. A render that fails is never stored.
- The default cache storage is in memory and is empty after a restart. A driver on disk or a shared driver keeps the renders through a restart, for example `nitro: { storage: { cache: { driver: 'fs', base: './.cache/routes' } } }`.
- A page with rules about the visitor answers `private` and is never in the cache. An `on-demand` route on Node is never in the cache.
- `VITRANT_PUSH_MANIFEST_AT_START=true` pushes in the background. Each try ends after 15 seconds, and the next try follows after 1 to 30 seconds. The log says once that the API does not answer.

Verify: stop Vitrant, start the frontend, and run `curl -sI -H 'accept: text/html' http://127.0.0.1:3000/`. The answer is 503 with `retry-after: 5` within 3 seconds. Start Vitrant again, and the next request answers 200.

### Cache headers

The resolve answer carries `public, max-age=0, must-revalidate` with `s-maxage` and `stale-while-revalidate` by mode, and `surrogate-key` and `cache-tag` headers for a CDN. See [core/delivery/modes-and-caching.md](../core/delivery/modes-and-caching.md#cache-headers-and-revalidation). A CDN in front of the site must pass these headers and must not keep redirects longer than they say.

### Static generation

```bash
VITRANT_API_URL=https://vitrant.example.com VITRANT_ASSET_BASE_URL=https://vitrant.example.com/assets npx nuxt generate
```

The site is `.output/public`. The API must run, or use `source: 'snapshot'` with `VITRANT_SNAPSHOT_DIR`. The generation writes every published page, `404.html` per language, and `200.html`. Generate again after each publish, for example with a webhook to the build hook of your host.

A static site has no server. So there are no redirects of Vitrant, no file routes, no search, no forms, no previews, no visitor rules, and no revalidation. The editor canvas still works, without menus. A language parameter is refused.

Verify caching: publish a change, then load the page. With the webhook the change shows at the next request.

## Rules about the visitor

Read this when editors show blocks to some visitors only, or run experiments.

The module decides the rules on the server for each visitor. Blocks that a visitor does not see are not in the HTML or the data. You write no code in blocks.

Set at server start:

1. `VITRANT_ASSIGNMENT_SECRET`: a random text of at least 16 characters, not the webhook secret. Without it every visitor sees the first part of each experiment.
2. For the country and segments of a visitor, name the headers that your proxy sets with `VITRANT_COUNTRY_HEADER` and `VITRANT_SEGMENTS_HEADER`. Set `VITRANT_TRUST_SIGNAL_HEADERS=true` only when the proxy removes these headers from the visitor request. `VITRANT_TRUST_PROXY=true` trusts the two headers too.

The module reads the language, the device, the referrer, and `utm_source`, `utm_medium`, and `utm_campaign` from the request. A visitor in an experiment gets the signed cookie `vitrant_assignment` for 90 days.

### Consent for experiments

A visitor goes into a part of an experiment only with consent, and the default is no. Without it the visitor sees the first part and gets no `vitrant_assignment` cookie. Build all four steps. Set `VITRANT_ASSIGNMENT_CONSENT_COOKIE` when the site asks visitors for consent before it puts them into a part of an experiment. The cookie banner shows only then. Ask the user for the look and the words of the banner, or for the consent tool that the site has. The cookie `site_consent` with the value `yes` is an example.

1. The store. Save the module of [core/delivery/visitor-rules.md](../core/delivery/visitor-rules.md#consent) as `app/vitrant/consent.ts`, and import `createSessionConsent` and `VitrantConsentHook` from `@vitrant/vue` in it.
2. The banner. Render it once in `SiteShell.vue`, after the footer slot: `<CookieBanner :locale="locale" />`. It reads its words from `app/copy/site-copy.ts` in the language of the page. It shows only in the browser, only until the visitor answers, and never on a page below `/_vitrant/`. It also shows only when `VITRANT_ASSIGNMENT_CONSENT_COOKIE` is set where the page renders: at the build for a prerendered page, and at the start of the server for every other page. The module does not read this variable. It is the switch of your project, so a site without experiments shows no banner. The sample has no look, and its style block is not shown. Two rules of the banner are not look: give it `position: sticky` and `inset-block-end: 0`, as the last child of the shell, so it stays at the bottom of the window and leaves room at the end of the page, and give both answers the same weight. A sticky banner can cover the control that has the focus, so the sample keeps the height of the banner in `--cookie-banner-height` on `html` while it shows. Give `html` the rule `scroll-padding-block-end: calc(var(--cookie-banner-height, -0.5rem) + 0.5rem)`. The 0.5rem keeps the focus ring of the control clear of the banner, and without a banner the sum is 0. The padding applies to the two answers of the banner too, so give them `scroll-margin-block-end: calc(-0.5rem - var(--cookie-banner-height, 0px))`. Without this rule, a focus on an answer scrolls the page. The question names everything that a yes allows: the other version of an offer and the embeds. After an answer the focus moves to `main`, so a keyboard user does not start again at the top. The banner sets `tabindex="-1"` on `main`, so give `main[tabindex='-1']:focus` the rule `outline: none`, or the focus ring stays around the whole page. Keep the outline of every control.

File `app/components/CookieBanner.vue`:

```vue file=app/components/CookieBanner.vue
<template>
  <aside
    v-if="shown"
    ref="banner"
    class="cookie-banner"
    :aria-label="copy.consentLabel"
  >
    <div class="cookie-banner__inner">
      <p class="cookie-banner__question">{{ copy.consentQuestion }}</p>
      <button type="button" class="cookie-banner__yes" @click="answer(true)">{{ copy.consentYes }}</button>
      <button type="button" class="cookie-banner__no" @click="answer(false)">{{ copy.consentNo }}</button>
    </div>
  </aside>
</template>

<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { siteCopy } from '../copy/site-copy.ts'
import { asksForConsent, storeConsent } from '../vitrant/consent.ts'

const props = defineProps<{ locale: string }>()
const copy = computed(() => siteCopy(props.locale))
const asked = useState('consent-banner', () => import.meta.server && process.env['VITRANT_ASSIGNMENT_CONSENT_COOKIE'] !== undefined)
const shown = ref(false)
const banner = ref<HTMLElement | null>(null)
let observer: ResizeObserver | undefined
onMounted(() => {
  shown.value = asked.value && asksForConsent()
})
watch(banner, (element) => (element ? reserveRoom(element) : releaseRoom()), { flush: 'post' })
onBeforeUnmount(releaseRoom)

/**
 * Keeps the height of the banner in `--cookie-banner-height` of the page, so the page scrolls a focused control above the banner.
 */
function reserveRoom(element: HTMLElement): void {
  releaseRoom()
  const root = document.documentElement
  const measure = (): void => root.style.setProperty('--cookie-banner-height', `${element.getBoundingClientRect().height}px`)
  measure()
  observer = new ResizeObserver(measure)
  observer.observe(element)
}

/**
 * Stops the measure and removes `--cookie-banner-height` from the page.
 */
function releaseRoom(): void {
  observer?.disconnect()
  observer = undefined
  document.documentElement.style.removeProperty('--cookie-banner-height')
}

/**
 * Stores the answer of the visitor, closes the banner, and moves the focus to the content without a scroll.
 */
function answer(given: boolean): void {
  storeConsent(given)
  shown.value = false
  const content = document.getElementById('content')
  content?.setAttribute('tabindex', '-1')
  content?.focus({ preventScroll: true })
}
</script>
```

3. The server. The hook `vitrant:visitor-consent` starts with `allowed: false`. File `server/plugins/visitor-consent.ts`:

```ts file=server/plugins/visitor-consent.ts
/**
 * Says yes only for a visitor whose consent cookie holds yes. A hook that throws counts as no.
 */
export default defineNitroPlugin((nitroApp) => {
  nitroApp.hooks.hook('vitrant:visitor-consent', (consent) => {
    consent.allowed = getCookie(consent.event, 'site_consent') === 'yes'
  })
})
```

Register the hook before any `await` in the plugin. The server looks for it at start, so it does not see a hook that an `await` delays, and it warns although the hook works.

4. The embeds. In the setup of `app/app.vue`, call `provideVitrantConsent(createLinkedConsent())`. Import `provideVitrantConsent` from `@vitrant/vue` and `createLinkedConsent` from `./vitrant/consent.ts`, because Nuxt imports neither on its own. Without this call each embed still asks on its own.

A server that has `VITRANT_ASSIGNMENT_SECRET` and no such hook warns once at start: `[vitrant] VITRANT_ASSIGNMENT_SECRET is set and no hook "vitrant:visitor-consent" is registered, so no visitor is put into a group of an experiment. ...`

`context.experiments` maps each experiment id to the part this visitor sees. Use it for your analytics. Vitrant measures nothing.

A page with rules is never cached: it costs one render per request. A menu with a rule makes every page of its language render per request. A static generation shows every visitor the view with no audience and the first part.

Verify: open the page in a private window. The first part shows and no `vitrant_assignment` cookie is set. Choose yes in the banner and load the page again: the cookie is set. Check that the HTML holds only one part.

## Several sites

Read this when one deployment must serve more than one site.

The simple choice is one deployment per site. It needs no option. Use the mode for several sites only when the sites share blocks, build, and server.

```ts
vitrant: { sites: 'by-address' }
```

Or build with `VITRANT_SITES=by-address`. Then:

- Each site record holds **Address** and **Path after the domain** under **Site address**. The frontend reads them at request time.
- The build reads no site and needs no API.
- A host that no site has answers 404 `No site answers at this address.`. With no site at all it answers 404 `No site exists yet.`, which the module exports as `VITRANT_NO_SITE_YET_MESSAGE`.
- Each site sets its **Frontend URL** to its address with its path, such as `https://www.example.com/b2b`.
- Keep `app.baseURL` at `/`. The base of each request is the path of its site, and the build compares no site.
- Read the site per request with `useRuntimeConfig().public['vitrant'] as VitrantPublicConfig`, never from a constant.
- Use `useVitrantAddress()` for every address you build.
- Behind a proxy that sets `X-Forwarded-Host`, set `VITRANT_TRUST_PROXY=true`.
- Map a test host with `VITRANT_SITE_OVERRIDES='{"staging.example.com":"shop"}'`.
- `prerendered` routes render on request. Static generation takes one site.
- All sites share the blocks and the manifest. The webhook names its site in the signed body.
- The server reads one `VITRANT_WEBHOOK_SECRET`, and the admin makes a different secret for each webhook. So today only the calls of one webhook pass, and the calls of the others answer 401. This is a limit of the product. See [core/delivery/several-sites.md](../core/delivery/several-sites.md#one-webhook-secret-for-several-sites).
- A site at an IP address or `localhost` gets `noindex`.
- `/_vitrant/extension` and the paths below it belong to no site. They answer at any host, before the step that finds the site. See [Record sources](#record-sources).
- In a server route read the site from `useRuntimeConfig(event).vitrant.siteId`, never from the host.

Verify: open each site address and check its content, menus, and canonical links.
