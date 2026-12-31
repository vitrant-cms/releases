# Next: languages, previews, search, delivery, and visitors

This file is one of the topic files of the Next docs. Read [setup.md](setup.md) first. [llms.txt](../llms.txt) says when to read each file.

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

[core/delivery/languages-countries.md](../core/delivery/languages-countries.md#languages) and [core/delivery/languages-countries.md](../core/delivery/languages-countries.md#countries) give the model.

### Where the languages come from

The build reads the languages, the default language, and the address form from the site in the admin. It logs `[vitrant] The languages of site "<id>" come from the site: ...`. They are fixed in the build.

- Always build and deploy again after a change of **Languages**, **Country versions**, or **Site address**.
- To build without the API, name `VITRANT_LOCALES`, and when needed `VITRANT_DEFAULT_LOCALE`, `VITRANT_LOCALE_PREFIX`, and `VITRANT_COUNTRIES`. Keep them equal to the site, and set `VITRANT_SITE_URL` to the **Site address** of the site.

`next build` stops when it cannot read the languages and you name none. `next dev` warns and serves English alone. English alone is a built-in last resort of the package, not a default to keep. A production build must read the languages of the site from the API, or name them in these variables.

The English (`en`) and German (`de`) addresses below are examples. The site settings decide the languages.

| `localePrefix` | Default language | Other language |
| --- | --- | --- |
| `non-default` | `/about` | `/de/about` |
| `always` | `/en/about`. `/about` answers 301 | `/de/about` |
| `never` | One language per deployment | |

You do not write a `[locale]` folder. The catch-all route reads the language from the address.

### Words, dates, and numbers

- Format with `Intl` and `context.locale` or `snapshot.locale`. The languages and countries of the site decide every format. Never write a fixed locale, currency, or time zone.
- For money, use `currencyOfLocale(vitrantPublicConfig(), locale)` of `@vitrant/react`. It returns nothing on a Global page. Then take the currency from the content, or write the number alone.
- For a time, use `localeTimeZone(site, locale)`. `vitrantPublicConfig()` has the countries with their zones, but not the time zone of the site. Read `timeZone` on the server with `describeSite()` of the content source, or the zone of a Global page is `UTC`.
- A language tag can carry a country, such as `de-at`. Use `languageOf()` of `@vitrant/react` to pick your words.
- `<html lang>` comes from `RootLayout`: write `<html lang={props.language}>`. The integration replaces a fixed `lang`, and adds a missing one. A tag of the same language stays, such as `en-GB` on a page in `en`.
- A route of your own has a root layout of its own, so that layout writes its `lang`. The integration does not change it.

### The language and country switch

`state.languageVersions` lists the published versions of this page. A block reads them with `vitrantLanguageVersionsOf(context)`, and the countries with `vitrantCountryVersionsOf(context)`. The addresses are ready, with the base path and the preview prefix.

```ts file=src/blocks/switch-links.ts
import {
  type BlockContext,
  countryCodeOf,
  GLOBAL_COUNTRY,
  type LinkRef,
  languageOf,
  type ResolvedLink,
  vitrantCountryVersionsOf,
  vitrantLanguageVersionsOf,
} from '@vitrant/react'
import { basePathOfSite, withoutBasePath } from './base-path.ts'
import { linkOf, textOf } from './values.ts'

export interface PageVersion {
  readonly href: string
}

export interface LanguageVersion extends PageVersion {
  readonly locale: string
}

export interface CountryVersion extends PageVersion {
  readonly country: string
}

/**
 * Says if the page is shown in a language. A page of a country counts as a page of the language the country uses.
 */
export function isCurrentLanguage(pageLocale: string, language: string): boolean {
  return languageOf(pageLocale) === language
}

/**
 * Names the country of the page: the country in its locale, or Global for a page that belongs to no country.
 */
export function currentCountryOf(pageLocale: string): string {
  return countryCodeOf(pageLocale) ?? GLOBAL_COUNTRY
}

/**
 * Finds the address of the page in a language. The version of the page wins, then the address the editor gave for a
 * page without a translation. A language with neither has no link.
 */
export function languageHrefOf(versions: readonly LanguageVersion[], language: string, fallback: string | undefined): string | undefined {
  return versions.find((version) => version.locale === language)?.href ?? fallback
}

/**
 * Finds the address of the page in a country, or nothing when the page does not show there.
 */
export function countryHrefOf(versions: readonly CountryVersion[], country: string): string | undefined {
  return versions.find((version) => version.country === country)?.href
}

/**
 * Finds the address a language link opens from its fields, the language versions, and the way the page resolves a link.
 * The switch and its links use this one rule, so the switch draws nothing when none of its links has an address.
 */
export function languageHrefAmong(
  versions: readonly LanguageVersion[],
  resolve: (link: LinkRef) => ResolvedLink | undefined,
  props: Readonly<Record<string, unknown>>,
): string | undefined {
  const fallback = linkOf(props['link'])
  return languageHrefOf(versions, textOf(props['locale']) ?? '', fallback === undefined ? undefined : resolve(fallback)?.href)
}

/**
 * Finds the address a language link opens from the context of its block.
 */
export function languageHrefFor(context: BlockContext, props: Readonly<Record<string, unknown>>): string | undefined {
  return languageHrefAmong(unbased(vitrantLanguageVersionsOf(context)), context.resolveLink, props)
}

/**
 * Finds the address a country link opens from its fields and the country versions.
 */
export function countryHrefAmong(versions: readonly CountryVersion[], props: Readonly<Record<string, unknown>>): string | undefined {
  return countryHrefOf(versions, textOf(props['country']) ?? '')
}

/**
 * Finds the address a country link opens from the context of its block.
 */
export function countryHrefFor(context: BlockContext, props: Readonly<Record<string, unknown>>): string | undefined {
  return countryHrefAmong(unbased(vitrantCountryVersionsOf(context)), props)
}

/**
 * Reads the addresses of the page versions as addresses of the site. The page writes them below the base path already.
 */
function unbased<Version extends PageVersion>(versions: readonly Version[]): readonly Version[] {
  const base = basePathOfSite()
  return versions.map((version) => ({ ...version, href: withoutBasePath(version.href, base) }))
}
```

```ts file=src/blocks/LocaleSwitch.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'locale-switch',
  label: 'Language switch',
  description: 'Links to the same page in the other languages of the site.',
  useWhen: 'Use it in the header or the footer. A country switch picks the country, this one picks the language.',
  synonyms: ['translate', 'languages', 'flags'],
  schemaVersion: 1,
  category: 'navigation',
  placeholder: 'Add a language to this switch.',
  fields: {
    label: {
      type: 'text',
      max: 60,
      label: 'Accessible name',
      description: 'Names the list for people who use a screen reader. It is not shown.',
      example: 'Language',
    },
  },
  slots: {
    locales: {
      label: 'Languages',
      itemType: 'locale-link',
      min: 1,
      max: 12,
      addLabel: 'Add language',
      defaultItem: { type: 'locale-link', props: { code: 'EN', language: 'English', locale: 'en' } },
    },
  },
}

export default schema
```

`defaultItem` holds example values, English and `en`. Write a language of your site there, because the editor gets these values in each new item.

Save as `src/blocks/LocaleSwitch.tsx`:

```tsx file=src/blocks/LocaleSwitch.tsx
import { annotatorOf, type BlockProps, isEditMode, slotAnnotatorOf, VitrantSlot } from '@vitrant/react'
import type { ReactNode } from 'react'
import { blockCopy } from '../copy/block-copy.ts'
import styles from './LocaleSwitch.module.css'
import { languageHrefFor } from './switch-links.ts'
import { textOf } from './values.ts'
// ... the import of the shared token styles

/**
 * Draws the list of languages. Each language is a block of its own that finds the address of the page in that language.
 */
export default function LocaleSwitch(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const annotateSlot = slotAnnotatorOf(props)
  const hasLinks = (node.slots?.['locales'] ?? []).some((link) => languageHrefFor(context, link.props) !== undefined)
  if (!hasLinks && !isEditMode(context)) {
    return null
  }
  return (
    <li className={styles['switch']} {...annotate()}>
      <nav aria-label={textOf(node.props['label']) ?? blockCopy(context.locale).language}>
        <ul {...annotateSlot('locales')}>
          <VitrantSlot {...props} name="locales" annotated />
        </ul>
      </nav>
    </li>
  )
}
```

```ts file=src/blocks/LocaleLink.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'locale-link',
  label: 'Language link',
  description: 'One language of the language switch.',
  schemaVersion: 1,
  internal: true,
  placeholder: 'Write the short name of the language.',
  titleField: 'language',
  fields: {
    code: {
      type: 'text',
      required: true,
      inline: true,
      max: 8,
      label: 'Short name',
      description: 'Shown in the switch, for example EN.',
      example: 'EN',
      semantics: { role: 'none' },
    },
    language: {
      type: 'text',
      required: true,
      max: 40,
      label: 'Language name',
      description: 'The name of the language, written in that language. Screen readers read it.',
      example: 'English',
      semantics: { role: 'none' },
    },
    locale: {
      type: 'text',
      required: true,
      max: 12,
      pattern: '^[a-z]{2,3}(?:-[a-z0-9]{2,8})*$',
      patternMessage: 'Use lowercase letters, for example en or de.',
      label: 'Language code',
      description: 'The code of the language, for example en or de.',
      example: 'en',
    },
    link: {
      type: 'link',
      kinds: ['internal'],
      label: 'Page without a translation',
      description: 'Opens when the current page has no version in this language. Pick the home page of that language.',
    },
  },
}

export default schema
```

Save as `src/blocks/LocaleLink.tsx`:

```tsx file=src/blocks/LocaleLink.tsx
import { annotatorOf, type BlockProps, isEditMode } from '@vitrant/react'
import type { ReactNode } from 'react'
import SiteLink from '../components/SiteLink.tsx'
import styles from './LocaleLink.module.css'
import { isCurrentLanguage, languageHrefFor } from './switch-links.ts'
import { textOf } from './values.ts'
// ... the import of the shared token styles

/**
 * Draws one language of the switch. The address is the page in that language when it exists and the page the editor
 * chose otherwise. A language with neither draws nothing for a visitor.
 */
export default function LocaleLink(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const language = textOf(node.props['locale']) ?? ''
  const href = languageHrefFor(context, node.props)
  if (href === undefined && !isEditMode(context)) {
    return null
  }
  const current = isCurrentLanguage(context.locale, language)
  return (
    <li className={styles['link']} {...annotate()}>
      <SiteLink mode={context.renderMode} href={href} lang={language} hrefLang={language} aria-current={current ? 'true' : undefined}>
        <span {...annotate('code')}>{textOf(node.props['code'])}</span>
        <span className={styles['name']}> {textOf(node.props['language'])}</span>
      </SiteLink>
    </li>
  )
}
```

```ts file=src/blocks/CountrySwitch.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'country-switch',
  label: 'Country switch',
  description: 'A list of countries. A visitor picks one and lands on the same page there.',
  useWhen: 'Use it in the footer of a site with countries. To change the language only, use Language switch.',
  synonyms: ['region', 'market', 'location'],
  schemaVersion: 1,
  category: 'navigation',
  placeholder: 'Add a country to this switch.',
  fields: {
    label: {
      type: 'text',
      required: true,
      inline: true,
      max: 60,
      label: 'Button label',
      description: 'The words on the button that opens the list.',
      example: 'Country',
      semantics: { role: 'none' },
    },
  },
  slots: {
    countries: {
      label: 'Countries',
      itemType: 'country-link',
      min: 1,
      max: 24,
      addLabel: 'Add country',
      defaultItem: { type: 'country-link', props: { code: 'AT', name: 'Austria', country: 'at' } },
    },
  },
}

export default schema
```

`defaultItem` holds example values, Austria and `at`. Write a country of your site there, because the editor gets these values in each new item.

The list of countries opens from a button. The hook `useDisclosure` holds the state of that panel. Save as `src/blocks/disclosure.ts`:

```ts file=src/blocks/disclosure.ts
import { type FocusEvent, type KeyboardEvent, type RefObject, useEffect, useId, useRef, useState } from 'react'

export interface Disclosure {
  readonly open: boolean
  readonly panelId: string
  readonly rootRef: RefObject<HTMLLIElement | null>
  readonly triggerRef: RefObject<HTMLButtonElement | null>
  toggle(): void
  close(): void
  onKeyDown(event: KeyboardEvent): void
  onBlur(event: FocusEvent): void
}

/**
 * Says if a node lies outside a root. A press or a focus on nothing counts as inside, because a press on plain text
 * moves the focus to no element and must not close the panel by itself.
 */
export function isOutside(root: Node | null, target: EventTarget | null): boolean {
  return root !== null && target instanceof Node && !root.contains(target)
}

/**
 * Gives a block the state of a panel that opens from a button. It closes on Escape and returns the focus to the button,
 * and it closes on a press or a focus outside. Only a client block calls it.
 */
export function useDisclosure(): Disclosure {
  const [open, setOpen] = useState(false)
  const panelId = useId()
  const rootRef = useRef<HTMLLIElement | null>(null)
  const triggerRef = useRef<HTMLButtonElement | null>(null)
  useEffect(() => {
    if (!open) {
      return undefined
    }
    const closeOnOutsidePress = (event: PointerEvent): void => {
      if (isOutside(rootRef.current, event.target)) {
        setOpen(false)
      }
    }
    document.addEventListener('pointerdown', closeOnOutsidePress)
    return () => document.removeEventListener('pointerdown', closeOnOutsidePress)
  }, [open])
  return {
    open,
    panelId,
    rootRef,
    triggerRef,
    toggle: () => setOpen((current) => !current),
    close: () => setOpen(false),
    onKeyDown: (event) => {
      if (event.key === 'Escape' && open) {
        setOpen(false)
        triggerRef.current?.focus()
      }
    },
    onBlur: (event) => {
      if (isOutside(rootRef.current, event.relatedTarget)) {
        setOpen(false)
      }
    },
  }
}
```

Save as `src/blocks/CountrySwitch.tsx`:

```tsx file=src/blocks/CountrySwitch.tsx
'use client'

import { annotatorOf, type BlockProps, isEditMode, slotAnnotatorOf, VitrantSlot } from '@vitrant/react'
import type { ReactNode } from 'react'
import styles from './CountrySwitch.module.css'
import { useDisclosure } from './disclosure.ts'
import { countryHrefFor } from './switch-links.ts'
import { textOf } from './values.ts'
// ... the import of the shared token styles

/**
 * Draws the button and the list of countries. The list opens and closes with the state of the block. A site with no
 * country version of the page has nothing to switch to, so a visitor sees no button. The editor always sees the block.
 */
export default function CountrySwitch(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const annotateSlot = slotAnnotatorOf(props)
  const disclosure = useDisclosure()
  const editing = isEditMode(context)
  const hasLinks = (node.slots?.['countries'] ?? []).some((link) => countryHrefFor(context, link.props) !== undefined)
  if (!hasLinks && !editing) {
    return null
  }
  const open = disclosure.open || editing
  return (
    <li ref={disclosure.rootRef} className={styles['switch']} onKeyDown={disclosure.onKeyDown} onBlur={disclosure.onBlur} {...annotate()}>
      <button
        ref={disclosure.triggerRef}
        type="button"
        className={styles['button']}
        aria-expanded={open}
        aria-controls={disclosure.panelId}
        onClick={disclosure.toggle}
      >
        <span {...annotate('label')}>{textOf(node.props['label'])}</span>
      </button>
      <ul id={disclosure.panelId} className={styles['list']} hidden={!open} {...annotateSlot('countries')}>
        <VitrantSlot {...props} name="countries" annotated />
      </ul>
    </li>
  )
}
```

```ts file=src/blocks/CountryLink.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'country-link',
  label: 'Country link',
  description: 'One country of the country switch.',
  schemaVersion: 1,
  internal: true,
  placeholder: 'Write the name of the country.',
  titleField: 'name',
  fields: {
    code: {
      type: 'text',
      required: true,
      inline: true,
      max: 8,
      label: 'Short name',
      description: 'Shown next to the name, for example AT.',
      example: 'AT',
      semantics: { role: 'none' },
    },
    name: {
      type: 'text',
      required: true,
      max: 60,
      label: 'Country name',
      description: 'The name of the country, as a visitor reads it.',
      example: 'Austria',
      semantics: { role: 'none' },
    },
    country: {
      type: 'text',
      required: true,
      max: 6,
      pattern: '^(?:global|[a-z]{2})$',
      patternMessage: 'Use two lowercase letters, for example at, or the word global.',
      label: 'Country code',
      description: 'Two letters, for example at. Use global for the pages that belong to no country.',
      example: 'at',
    },
  },
}

export default schema
```

Save as `src/blocks/CountryLink.tsx`:

```tsx file=src/blocks/CountryLink.tsx
import { annotatorOf, type BlockProps, isEditMode } from '@vitrant/react'
import type { ReactNode } from 'react'
import SiteLink from '../components/SiteLink.tsx'
import styles from './CountryLink.module.css'
import { countryHrefFor, currentCountryOf } from './switch-links.ts'
import { textOf } from './values.ts'
// ... the import of the shared token styles

/**
 * Draws one country of the switch. The address is the page in that country. A country where the page does not show
 * draws nothing for a visitor, because a link there would open a page that is not there.
 */
export default function CountryLink(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const country = textOf(node.props['country']) ?? ''
  const href = countryHrefFor(context, node.props)
  if (href === undefined && !isEditMode(context)) {
    return null
  }
  const current = currentCountryOf(context.locale) === country
  return (
    <li className={styles['link']} {...annotate()}>
      <SiteLink mode={context.renderMode} href={href} aria-current={current ? 'true' : undefined}>
        <span className={styles['code']} {...annotate('code')}>
          {textOf(node.props['code'])}
        </span>
        <span> {textOf(node.props['name'])}</span>
      </SiteLink>
    </li>
  )
}
```

- A page without a version in a language has no entry for it. Link to the address the editor chose, or draw no link.
- A menu rendered with `VitrantSnapshotView` needs the `page` prop, else its switch has no versions.
- Never build the address of another language by replacing the prefix, because a translated page can have another path.

### Countries

A country address looks like `/de-at/about`, for German in Austria as an example. When one country has its own domain, build a second deployment with `VITRANT_COUNTRY=<code>`, such as `at` (or the option `country`). Only one of the deployments pushes the manifest.

### The language in a query parameter

A site can carry the language as `/about?lang=de`, with `de` as an example. Set it under **Languages** with **Language in addresses**. The build reads it (`VITRANT_LOCALE_PARAMETER`).

- The proxy serves `/about?lang=de` from an internal route, and `/de/about` answers 301 to the parameter form.
- It needs a server. A static export refuses it.
- Write links with `context.resolveLink()` and `sitePathUrl()`, so the form is right.
- After a rename of the parameter, set `VITRANT_FORMER_LOCALE_PARAMETER` to the old name, so old addresses redirect.

Check: open a translated page in each language and each country of the site, use the switch, and read `<html lang>` in the source. A language without words of your own shows the words of the default language.

## Previews

Read this when you test drafts, preview links, or launches.

The integration provides all preview routes. Your part is the preview notice, `PreviewEnd`, `PreviewPending`, and links that stay in the preview. [core/editing.md](../core/editing.md#previews-and-the-preview-notice) describes what editors see.

| Preview | Starts with | Your frontend shows |
| --- | --- | --- |
| The canvas | The editor opens an entry | `/_vitrant/edit` with `EditFrame` |
| A draft page | **Share a preview link** in the editor | `EntryPage` with `renderMode: 'preview'` |
| A launch | **Share the preview** of a launch | The whole site below `/_vitrant/site-preview`, with `sitePreview: true` and `launch` |
| **View as** | The editor chooses a visitor | The page decided for that visitor, with `viewedAs` |

How a preview link works:

1. The link opens `/_vitrant/preview?token=<token>&to=<address>`.
2. The handler stores the token in the HttpOnly cookie `vitrant_preview` and redirects with 303.
3. The proxy sees the cookie and shows drafts.
4. The leave link calls `/_vitrant/leave-preview?to=<address>`, which removes the cookie.

The cookie is `Secure` and `SameSite=None` over HTTPS, and `SameSite=Lax` over HTTP.

- Always serve production over HTTPS, because the admin frames your site from another origin.
- On plain HTTP in development, use the same host name for the admin and the frontend.
- Never cache a request with the `vitrant_preview` cookie in a proxy or CDN in front of the server.
- Never read the token in your code, and never write it into a link.

| Case | Status | What draws |
| --- | --- | --- |
| A preview entry address without a cookie | 404 | The 404 page |
| A token that the API rejects | 403 | `PreviewEnd` with `preview-ended`. The cookie is removed |
| A launch that was published or closed | 410 | `PreviewEnd` with `launch-closed` |
| A draft that cannot render | 200 | The published page, and the notice names the issues |

Preview answers carry `Cache-Control: no-store` and `X-Robots-Tag: noindex, nofollow`.

The site address of the preview comes from **Frontend URL** under **Preview** in the site settings. It must be an http or https address without a query or fragment.

Check: share a preview link of a changed page, open it in a private window, see the notice, and use the leave link. The published page shows.

## Search, files, redirects, and the head

Read this when you add site search, a sitemap, robots, or head tags.

### Site search

Turn it on with `search: { mode, resultsPath }` in `withVitrant()`. Add `search` only for a site with search. `mode` and `resultsPath` must equal **Mode** and **Results path** under **Site search** in the site settings, so read them there first. `/search` is an example.

| `mode` | Searches | Needs |
| --- | --- | --- |
| `off` | Nothing. The route answers `available: false` | |
| `published` | An index of the published pages | The API at request time |
| `server` | The search of the API | The API at request time |

[core/delivery/head-and-search.md](../core/delivery/head-and-search.md#site-search) compares them. `resultsPath` is the content path of your search page, such as `/search`. Create that page in the admin and place the search block on it. The template of that page, `Search.schema.ts`, is below.

```ts
function useVitrantSearch(locale?: string, write?: (address: string) => string): VitrantSearch
```

| Member | Content |
| --- | --- |
| `answer` | `{ available, mode, query or reason, hits: { path, title, summary? }[] }`, or not set |
| `pending`, `failed` | The state of the last request |
| `resultsPath`, `resultsAddress` | The results page, as a path and as an address for `next/link` and `SiteLink` |
| `anchorResultsAddress` | The address for a plain `a` |
| `hrefOf(hit)` | The link of a hit for `next/link` and `SiteLink`. It adds only the base that Next does not write |
| `anchorHrefOf(hit)` | The link of a hit for a plain `a`. It adds the whole base path |
| `run(text, limit?)` | Starts a search. The latest request wins. An empty text clears the answer |

Pass `vitrantAddressOf(vitrantPageOf(context))` as `write`, so links stay inside a launch preview.

Save as `src/blocks/SearchBlock.schema.ts`:

```ts file=src/blocks/SearchBlock.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'search',
  label: 'Search',
  description: 'A search box with the list of matching pages under it.',
  useWhen: 'Use it once on the page that shows search results. For a small box in the header, use Search box.',
  synonyms: ['find', 'results', 'lookup'],
  schemaVersion: 1,
  category: 'navigation',
  placeholder: 'Add the words for the search box.',
  fields: {
    label: {
      type: 'text',
      searchable: false,
      inline: true,
      max: 80,
      label: 'Question',
      description: 'The words above the search box.',
      example: 'What are you looking for?',
      semantics: { role: 'none' },
    },
    placeholder: {
      type: 'text',
      searchable: false,
      max: 80,
      label: 'Hint inside the box',
      description: 'Shown in the empty box.',
      example: 'Search the site',
    },
    buttonLabel: {
      type: 'text',
      searchable: false,
      max: 30,
      label: 'Button label',
      description: 'The words on the search button.',
      example: 'Search',
    },
    emptyText: {
      type: 'text',
      searchable: false,
      max: 200,
      label: 'No-results message',
      description: 'Shown when nothing matches. Say what a visitor can try next.',
      example: 'Nothing matches. Try a shorter word.',
    },
  },
}

export default schema
```

The block names what the results area shows with `searchViewOf`, and it reads and writes the words of the search in the address. Save as `src/blocks/search-view.ts`:

```ts file=src/blocks/search-view.ts
import type { SiteSearchAnswer } from '@vitrant/react'

export type SearchView = 'idle' | 'pending' | 'failed' | 'unavailable' | 'empty' | 'hits'

export interface SearchSituation {
  readonly answer: SiteSearchAnswer | undefined
  readonly pending: boolean
  readonly failed: boolean
}

/**
 * Names what the results area shows. A failed request wins over an old answer, and a search that is switched off
 * says so. An answer with no hit is its own state, because the block shows the words of the editor for it.
 */
export function searchViewOf(search: SearchSituation): SearchView {
  if (search.failed) {
    return 'failed'
  }
  if (search.pending) {
    return 'pending'
  }
  if (search.answer === undefined) {
    return 'idle'
  }
  if (!search.answer.available) {
    return 'unavailable'
  }
  return search.answer.hits.length === 0 ? 'empty' : 'hits'
}

/**
 * Reads the words of a search from the query part of an address.
 */
export function searchTextOf(query: string): string {
  return new URLSearchParams(query).get('q')?.trim() ?? ''
}

/**
 * Writes the address of the results page for some words, so a search can be shared. Empty words clear the query.
 */
export function searchQueryOf(text: string): string {
  const trimmed = text.trim()
  return trimmed.length === 0 ? '' : `?${new URLSearchParams({ q: trimmed }).toString()}`
}
```

Save as `src/blocks/SearchBlock.tsx`:

```tsx file=src/blocks/SearchBlock.tsx
'use client'

import {
  annotatorOf,
  type BlockProps,
  isEditMode,
  useVitrantPublicConfig,
  useVitrantSearch,
  vitrantAddressOf,
  vitrantPageOf,
} from '@vitrant/react'
import { type FormEvent, type ReactNode, useEffect, useRef, useState } from 'react'
import SiteLink from '../components/SiteLink.tsx'
import { blockCopy } from '../copy/block-copy.ts'
import styles from './SearchBlock.module.css'
import { searchQueryOf, searchTextOf, searchViewOf } from './search-view.ts'
import { domIdOf, textOf } from './values.ts'
// ... the import of the shared token styles

/**
 * Draws the search box and the pages that match. The words come from the `q` part of the address when the visitor
 * arrives from the search box of the header, and every search writes them back, so a result can be shared.
 */
export default function SearchBlock(props: BlockProps): ReactNode {
  const { node, context } = props
  const config = useVitrantPublicConfig()
  const annotate = annotatorOf(props)
  const editing = isEditMode(context)
  const copy = blockCopy(context.locale)
  const search = useVitrantSearch(context.locale, vitrantAddressOf(vitrantPageOf(context)))
  const [text, setText] = useState('')
  const started = useRef(false)
  useEffect(() => {
    if (started.current) {
      return
    }
    started.current = true
    const words = searchTextOf(window.location.search)
    if (words.length > 0) {
      setText(words)
      void search.run(words)
    }
  }, [search])
  if (config.search.mode === 'off' && !editing) {
    return null
  }
  const view = searchViewOf(search)
  const inputId = domIdOf(context.occurrenceId, 'words')
  const hits = search.answer?.hits ?? []

  function submit(event: FormEvent<HTMLFormElement>): void {
    event.preventDefault()
    if (editing) {
      return
    }
    window.history.replaceState(null, '', `${window.location.pathname}${searchQueryOf(text)}`)
    void search.run(text)
  }

  return (
    <section className={styles['search']} {...annotate()}>
      <search>
        <form onSubmit={submit}>
          <label htmlFor={inputId} {...annotate('label')}>
            {textOf(node.props['label'])}
          </label>
          <div className={styles['row']}>
            <input
              id={inputId}
              type="search"
              name="q"
              value={text}
              placeholder={textOf(node.props['placeholder'])}
              autoComplete="off"
              onChange={(event) => setText(event.target.value)}
            />
            <button type="submit">{textOf(node.props['buttonLabel']) ?? copy.search}</button>
          </div>
        </form>
      </search>
      <div aria-live="polite">
        {view === 'pending' ? <p>{copy.searching}</p> : null}
        {view === 'failed' ? <p>{copy.searchFailed}</p> : null}
        {view === 'unavailable' ? <p>{copy.searchUnavailable}</p> : null}
        {view === 'empty' ? <p>{textOf(node.props['emptyText']) ?? ''}</p> : null}
        {view === 'hits' ? (
          <>
            <p className={styles['count']}>{copy.hitCount(hits.length)}</p>
            <ul>
              {hits.map((hit) => (
                <li key={hit.path}>
                  <SiteLink mode={context.renderMode} href={search.hrefOf(hit)}>
                    {hit.title}
                  </SiteLink>
                  {hit.summary === undefined ? null : <p>{hit.summary}</p>}
                </li>
              ))}
            </ul>
          </>
        ) : null}
      </div>
    </section>
  )
}
```

The edit page runs no search and shows no results. A visitor sees the block only when the mode of the search is not `off`, and the editor always sees it.

The search page needs its own template. It allows the search block and requires one. Save as `src/templates/Search.schema.ts`:

```ts file=src/templates/Search.schema.ts
import type { TemplateSchema } from '@vitrant/react'
import { ROBOTS_FIELD } from './seo-fields.ts'

const schema: TemplateSchema = {
  name: 'search',
  label: 'Search page',
  description: 'The page that shows the results of a search.',
  schemaVersion: 1,
  kind: 'page',
  titleField: 'title',
  fields: {
    title: {
      type: 'text',
      required: true,
      max: 120,
      label: 'Page title',
      description: 'Shown in the browser tab.',
      example: 'Search',
      semantics: { role: 'none' },
    },
    robots: ROBOTS_FIELD,
  },
  root: {
    label: 'Page content',
    allow: [
      'heading',
      'text',
      'search',
      // ... the blocks 'quarantine' and the other blocks the page allows
    ],
    require: [{ type: 'search', min: 1, max: 1 }],
    min: 1,
    max: 10,
  },
}

export default schema
```

Each text of the schema has `searchable: false`. Else the search page is a hit for the words of its own hint. A new manifest with another `searchable` builds the index again when it becomes active.

Text and rich text fields are in the index with weight 1. `searchable` in a template or block schema changes the weight or leaves a field out.

### File addresses

An editor can give a file of the media library a fixed address, under **Files**. Your frontend needs no code. The proxy redirects or streams the file. [core/delivery/pages.md](../core/delivery/pages.md#file-routes) gives the rules.

### Redirects

The proxy answers the redirects of **Redirects** and the redirects that Vitrant creates when a page moves. Your frontend needs no code. Do not add the same redirects to `next.config.ts`. A static export cannot answer them.

### The head

The integration writes the title, the description, the robots rule, the canonical link, the language alternates, and the Open Graph tags from the entry. You write only `state.head.script` (structured data) with `StructuredData`.

- To change what appears, change the template fields. [core/delivery/head-and-search.md](../core/delivery/head-and-search.md#the-head-of-a-page) names them.
- Canonical links, alternate language links, and the sitemap need the site address. Set **Site address** in the admin. Use `VITRANT_SITE_URL` only for a staging or local host.
- Do not write a second `title` or canonical link in a block.
- Keep `src/app/favicon.ico` for the icon.

### Sitemap and robots

These two routes are yours. The proxy does not touch them.

```ts file=src/app/sitemap.xml/route.ts
import { vitrantSitemapEntries } from '@vitrant/react/next'
import { sitemapXml } from '../../sitemap/sitemap-files.ts'

/**
 * Answers the sitemap of this deployment: the published pages of the languages it serves, with their language versions.
 */
export async function GET(request: Request): Promise<Response> {
  return new Response(sitemapXml(await vitrantSitemapEntries(request)), {
    headers: { 'content-type': 'application/xml; charset=utf-8', 'cache-control': 'public, max-age=300' },
  })
}
```

```ts file=src/app/robots.txt/route.ts
import { vitrantSiteOriginOf } from '@vitrant/react/next'
import { robotsText } from '../../sitemap/sitemap-files.ts'

/**
 * Answers robots.txt: it keeps the tools out of search results and names the sitemap of this deployment.
 */
export async function GET(request: Request): Promise<Response> {
  return new Response(robotsText(await vitrantSiteOriginOf(request)), {
    headers: { 'content-type': 'text/plain; charset=utf-8', 'cache-control': 'public, max-age=300' },
  })
}
```

```ts file=src/sitemap/sitemap-files.ts
import type { VitrantSitemapEntry } from '@vitrant/react'

const XML_ESCAPES: Readonly<Record<string, string>> = { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&apos;' }

/**
 * Escapes the five characters that XML reserves, so an address with a query cannot break the element around it.
 */
export function escapeXml(text: string): string {
  return text.replace(/[&<>"']/g, (character) => XML_ESCAPES[character] ?? character)
}

/**
 * Writes the sitemap of a deployment: one `url` for each page, with the date it was published and one `xhtml:link` for
 * each language version. A site with no page gets a valid file with no `url`.
 */
export function sitemapXml(entries: readonly VitrantSitemapEntry[]): string {
  const urls = entries.map((entry) =>
    [
      '  <url>',
      `    <loc>${escapeXml(entry.loc)}</loc>`,
      ...(entry.lastModified === undefined ? [] : [`    <lastmod>${escapeXml(entry.lastModified)}</lastmod>`]),
      ...entry.alternates.map(
        (alternate) => `    <xhtml:link rel="alternate" hreflang="${escapeXml(alternate.hreflang)}" href="${escapeXml(alternate.href)}" />`,
      ),
      '  </url>',
    ].join('\n'),
  )
  return [
    '<?xml version="1.0" encoding="UTF-8"?>',
    '<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9" xmlns:xhtml="http://www.w3.org/1999/xhtml">',
    ...urls,
    '</urlset>',
    '',
  ].join('\n')
}

/**
 * Writes `robots.txt`. It keeps the tools of Vitrant out of search results and names the sitemap when the deployment
 * knows its origin.
 */
export function robotsText(origin: string | undefined): string {
  return [
    'User-agent: *',
    'Disallow: /_vitrant/',
    'Disallow: /admin/vitrant-not-found/',
    'Allow: /',
    ...(origin === undefined ? [] : [`Sitemap: ${origin.replace(/\/+$/, '')}/sitemap.xml`]),
    '',
  ].join('\n')
}
```

```ts
function vitrantSitemapEntries(request?: Request): Promise<{ loc: string; lastModified?: string; alternates: { hreflang: string; href: string }[] }[]>
function vitrantSiteOrigin(request: Request): string | undefined
function vitrantSiteOriginOf(request: Request): Promise<string | undefined>
```

Always use `vitrantSiteOriginOf()`. It works with one site and several sites.

`vitrantSitemapEntries()` lists pages that are hidden from search engines too, and an entry holds no robots value. Leave such pages out in your route. For pages that you know, filter by `path`. For the results page of the search, take the path from the configuration: `(await vitrantSitemapEntries(request)).filter((entry) => entry.path !== vitrantPublicConfig().search.resultsPath)`. To follow the **Robots** field that an editor sets, make a source with `createApiContentSource({ baseUrl, siteId })` of `@vitrant/react`, and pass the entries through `indexableEntries()` of [core/delivery/pages.md](../core/delivery/pages.md#the-sitemap).

Check: open `/sitemap.xml` and `/robots.txt`.

## Record sources

Read this when an editor must pick a record of your own system, for example a product, in a `record` field. The page shows the current values of the record on each request, and no publish is needed when they change. The example project has a worked example: `src/vitrant/sources.ts`, `src/blocks/ProductBlock.*` for one record, and `src/blocks/ProductRow.*` for a list with `max`. [core/delivery/records.md](../core/delivery/records.md#record-sources) holds the model.

Do the steps in this order.

1. Write the sources file, `src/vitrant/sources.ts`. Each export is a source, and the export name is its id. In this sample, `src/vitrant/products-file.ts` is your own code that reads your system. It exports `ProductValues`, `productsFileOf()`, and `readProducts()`.

```ts file=src/vitrant/sources.ts
import { defineSource } from '@vitrant/react/server'
import { type ProductValues, productsFileOf, readProducts } from './products-file.ts'
// ... the constant that sets the default search limit
export const products = defineSource<ProductValues>({
  label: { one: 'product', other: 'products' },
// ... the search function that finds products for the picker
  get: (ids) => {
    const found = readProducts(productsFileOf(process.env, process.cwd())).filter((product) => ids.includes(product.id))
// ... the previews of the found products
})
```

`search` returns `{ id, title, subtitle?, image? }` rows for the picker. `get` returns `{ items }`, an object that holds the values of each id it knows. An id it does not know is left out. Add `maxAge` (whole seconds) to the answer of `get` when a page may keep its values only for that time. Add `previews`, a map of id to `{ title, subtitle?, image? }`, so a picked record shows its picture and second line in the admin after a reload. The render of a page ignores `previews`. Import with the file extension (`./products-file.ts`), because Node loads this file in development without the build of Next. For the same reason the file cannot use the alias `@/`.

2. In production, open Settings, under Extensions, and connect the address `<your site>/_vitrant/extension`. Vitrant makes the signing secret and shows it once.
3. Set that secret as `VITRANT_EXTENSION_SECRET` in the environment of the server, and restart the server. Without the secret, every call to `/_vitrant/extension` answers 404, and the server log has one line that names `VITRANT_EXTENSION_SECRET`. Never write the secret in `next.config.ts`: `withVitrant()` stops the build for the option `extensionSecret`.
4. In development, start `next dev` with `VITRANT_MANIFEST_TOKEN` set. The integration connects the sources with no address and no secret. A save of the sources file shows in Settings, under Extensions, about one second later. Add the file while `next dev` runs, and restart `next dev` once. The pictures of the records get their thumbnails from the port of `next dev`: the value of `-p`, else the variable `PORT`, else 3000.
5. Add a `record` field to a block schema with `source: 'products'`. The value of the prop is `RecordValue<T> | null`. Show your own text for `null`: a record that is late (more than `recordDeadlineMs`, 2000 by default), fails, or is gone gives `null`.

```ts file=src/blocks/ProductBlock.schema.ts
    product: {
      type: 'record',
      source: 'products',
      required: true,
// ... the label and the description of the field
    },
```

6. Format money and dates with the language and the country of the site (`formatTagOf()`), not with a fixed language or currency. The example block reads the currency from the record.
7. In the editor, the prop holds the stored value `{ source, id, label }` until the values arrive, and keeps it when a source fails. Read `values` only when it is there, and show `label` until then. The example block does this in `src/blocks/product-card.ts`.

How it works:

- The ninth alias, `vitrant-sources`, points at the first of `sources.ts`, `sources.mts`, `sources.js`, and `sources.mjs` in `src/vitrant/`. Without such a file, the integration uses a module with no source. `vitrant-next init` writes nothing for it. See [The eight aliases](setup.md#the-eight-aliases).
- Each export of the file that has a `search` and a `get` function is a source. The export name is the source id.
- The route file `%5Fvitrant/[...vitrant]/route.ts` already serves `/_vitrant/extension`. Add no route file.
- The catch-all page runs the record step after the rules about the visitor. A page with no `record` place skips it and stays static. Every other page renders for each request.
- With `sites: 'by-address'`, the endpoint belongs to no site. It answers at any host, before the step that finds the site.
- The child process of the development connection loads the sources file with plain Node. So each import needs its extension (`./products-file.ts`), and the file cannot use the alias `@/`, a path alias of `tsconfig.json`, or a syntax that Node cannot remove, such as an enum.
- The record step runs in the same process as the sources. A page makes no HTTP call to read its own records.
- A webhook that lists `site.records-changed` drops the cached render of each page that shows a changed record. See [Set up the publish webhook](#set-up-the-publish-webhook).

A page with a record field renders for each request, so the values are never older than the request. Under Cache Components, `maxAge` caps nothing, because Next sets the `cache-control` of a dynamic page. A cache in front of the server keeps the page for its own window, also when a source gives a shorter `maxAge`. Set that window to the oldest age that a value may have. A static export reads the sources once, at build. A source that fails or is missing then leaves `null` until the next build, with one warning for the page in the build log.

| Option of `withVitrant()` | Default | Effect |
| --- | --- | --- |
| `recordDeadlineMs` | `2000` | The time a page waits for all record sources, from 100 to 30000. A wrong value stops the build |
| `extensionName` | `frontendId` | The name in the description of the endpoint |

## Form destinations

Read this when a form must send its submissions to code of your own frontend, for example to save a reservation in your own system. Your frontend is an extension already when it serves record sources, and it serves form destinations from the same sources file, at the same endpoint, with the same secret. [core/delivery/records.md](../core/delivery/records.md#a-form-destination-of-the-frontend) holds the model. The example project also has a destination `testbench` and a page `/test-bench`, which testers use. It is a test bench, so do not copy it as a pattern.

Do the steps in this order.

1. Export a form destination from the sources file, `src/vitrant/sources.ts`, beside the sources. The export name is its id. The id uses lowercase letters, digits, `-`, and `.`.

```ts
import { defineFormDestination } from '@vitrant/react/server'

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

2. Connect the frontend as for record sources, steps 2 to 4 of [Record sources](#record-sources). The alias `vitrant-sources` points at the same file, so the route `/_vitrant/extension`, the description, and the development connection list the form destination with no new wiring. A save of the sources file shows it in Settings, under Extensions, about one second later.
3. In the admin, open **Settings**, **Forms**, add a destination of the kind **Extension**, and pick the frontend and the form destination. The label of the destination shows in the list. **Send test** calls `submit` with `context.test` set to `true`.

What `submit` does:

- `values` holds what the visitor typed, by field name: a text, or `true` or `false` for a checkbox. `context` is `{ siteId, locale, country?, destination, form: { id, name }, entry, path?, submittedAt, test, fields }`.
- It returns `{ message }` to show a sentence to the visitor, or nothing. Both count as sent. `message` is plain text of at most 300 characters, in the language of the page. A longer one is cut.
- It returns `{ refusal }` to refuse, with a sentence that a visitor can act on. The visitor sees it in place of the failure sentence of the form block.
- Vitrant waits 10 seconds for the answer. After that the visitor sees the failure sentence, and nothing is sent again.
- A call with `context.test` set to `true` comes from **Send test** or from `vitrant-extension check`. Store nothing, send nothing, and act on nothing for it.
- Write no value of the visitor in a log, and none in the text of an error.
- A `submit` that throws gives the visitor the failure sentence, and the text of the error never leaves the process.

A static export (`output: 'export'`) has no server, so it has no endpoint and no form destination. A site manager then uses a webhook destination or a standalone extension.

## Delivery modes and caching

Read this when you choose how pages are cached, set up the webhook, or run several servers.

[core/delivery/modes-and-caching.md](../core/delivery/modes-and-caching.md#delivery-modes) explains the three modes.

| Content | Mode |
| --- | --- |
| Pages that change when an editor publishes | `prerendered` with the webhook |
| Many pages, or pages with listings that change often | `on-demand` |
| Pages that must be new on each request | `server-rendered` |

```ts
delivery: {
  defaultMode: 'prerendered',
  routes: [{ pattern: '/articles/**', mode: 'on-demand' }],
  revalidateSeconds: 300,
}
```

| Key | Type | Default | Effect |
| --- | --- | --- | --- |
| `defaultMode` | `'prerendered' \| 'on-demand' \| 'server-rendered'` | `'prerendered'` | The mode of every path without a rule |
| `routes` | `{ pattern, mode, revalidateSeconds? }[]` | `[]` | Rules by path. `pattern` is an absolute path whose last segment can be `*` or `**`. The most specific rule wins |
| `revalidateSeconds` | `number` | `60` | The age for `on-demand` |

**A deployment for one site takes these rules only from `withVitrant()`.** The card **Delivery** under **Frontend and delivery** holds **Default mode**, **Route rules**, and **Revalidate after**. A change there alone changes nothing on your server. The admin shows a note when the two differ, and offers **Use the frontend's values**. The mode `by-address` takes the rules from the admin.

### What the integration does per mode

| Mode | At build | Cache of the page | Without a webhook |
| --- | --- | --- | --- |
| `prerendered` | The published pages are rendered | Kept until the webhook drops it | A changed page stays old |
| `on-demand` | Nothing | Fresh for `revalidateSeconds`, then renewed in the background. Expires after ten times that, at least 300 seconds | New content after the age |
| `server-rendered` | Nothing | None. The answer is `private, no-cache, no-store, max-age=0, must-revalidate` | Always new |

The integration uses `'use cache'` with the tags `path:<locale>:<path>`, `language:<locale>`, and `menus:<locale>`. You do not write these. A publish drops every cached page of its language.

A page published after the build renders at its first request. The server keeps its list of addresses for `VITRANT_TABLE_TTL_MS` (30 seconds), so a new page can take that long without a webhook.

A page with rules about the visitor is decided on each request, whatever its mode.

### Set up the publish webhook

1. Open the site settings, then **Webhooks**.
2. In the card **Add a webhook**, enter `https://www.example.com/_vitrant/revalidate` as **URL** and press **Add webhook**. With a `basePath`, the URL holds it, such as `https://www.example.com/shop/_vitrant/revalidate`.
3. Keep the default events: **A page goes live**, **A page goes off the site**, **Languages change**, **Redirects change**, **Pages published again after a model change**. A frontend with record sources also needs `site.records-changed` in the events of the subscription.
4. Copy the secret. The admin shows it once.
5. Set it as `VITRANT_WEBHOOK_SECRET` in the environment of the server and restart it. A secret of fewer than 16 characters works, and the server warns. Use 16 or more random characters.
6. Press **Send test**, then **Show deliveries**. The delivery succeeds.
7. Publish a change and reload the page. The change shows.

The API calls only public addresses. For a local or private frontend, the operator of Vitrant must allow it. [core/delivery/modes-and-caching.md](../core/delivery/modes-and-caching.md#cache-headers-and-revalidation) tells how.

### Several servers

The cache of `'use cache'` belongs to one process. The process that gets the webhook renews at once, and another one keeps its old copy.

| Setup | Do |
| --- | --- |
| One server | Nothing |
| Several servers, `server-rendered` pages | Nothing |
| Several servers, other modes | Send the webhook to each server, or configure a shared cache handler of Next |

A CDN in front must respect `Cache-Control`, and must pass requests with the cookies `vitrant_preview` and `vitrant_assignment` through.

### When Vitrant is down

The deadline, the pause, and the recovery are the same for every frontend: see [core/delivery/production.md](../core/delivery/production.md#behaviour-when-vitrant-is-down). On Next:

- The proxy reads the route tables of a language before a page renders. Tables it read before stay in use. Without them it answers 503 with `Retry-After: 5` and `Cache-Control: no-store`, and the text `The content service does not answer. Try again in a moment.`
- The last good copy of a page is its entry in the cache of `'use cache'`. Next serves the entry while it renders again in the background, and keeps it when that render fails.
- The tables and the cache live in the memory of the process. After a restart, every page answers 503 until Vitrant answers, also a page the build rendered.
- The first request after a start also waits for Next to load its configuration, about 1.5 seconds.
- The proxy reads in one scope for each request: a read without an answer fails its other reads at once. A page renders in a shared `'use cache'` fill, so each read there waits for the deadline on its own. The requests of other visitors go on.
- `readDeadlineMs` or `VITRANT_READ_DEADLINE_MS` sets the deadline. `next build` waits 30 seconds.

Verify: stop Vitrant, start the frontend, and run `curl -sI http://127.0.0.1:3000/`. The answer is 503 with `retry-after: 5`. Start Vitrant again, and the next request renders the page.

### Static export

A static export is a folder of files. Choose it only when you accept these limits:

| An export has no | Because |
| --- | --- |
| Stored redirects, and redirects for case or trailing slash | There is no proxy |
| Search, forms, and `/_vitrant/menus` | There is no handler |
| Draft previews and launch previews | There is no server |
| `sitemap.xml` and `robots.txt` of the samples | The routes read a request |
| Language in a query parameter | One file per path |
| New content after a publish | You must build again. Point the webhook to the build hook of your host |
| Decisions about the visitor | Every visitor gets the page for no visitor |

An export is its own project folder. Run `vitrant-next init --static` in it. It writes `[[...path]]/layout.tsx`, `[[...path]]/page.tsx`, `(tools)/layout.tsx`, the edit page, the harness page, `src/vitrant/aliases.d.ts`, and `next.config.ts`. The two files that differ from a server project:

```ts
export { generateStaticParams } from '@vitrant/react/next/export-page'
export { default } from '@vitrant/react/next/site-layout'
```

That is `src/app/[[...path]]/layout.tsx`. This is `src/app/[[...path]]/page.tsx`:

```ts
export { default, generateMetadata, generateStaticParams } from '@vitrant/react/next/export-page'
```

`next.config.ts`:

```ts
import { fileURLToPath } from 'node:url'
import { withVitrant } from '@vitrant/react/next'

export default withVitrant({ output: 'export' }, { root: fileURLToPath(new URL('.', import.meta.url)), siteId: 'site', frontendId: 'web' })
```

To share code with a server project, set `blocksDir: '../src/blocks'` and `templatesDir: '../src/templates'`, and re-export your files of `src/vitrant/`.

Build with the API running, because the export lists every published page:

```bash
VITRANT_API_URL=http://127.0.0.1:4400 npx next build
```

The folder `out/` is the site. With the default `trailingSlash`, Next writes `contact.html`, and your host must serve `/contact` from it. Each language has its own `404.html`. Configure your host to answer it for unknown paths. The edit page is part of the export, so editing on the page works. Send `Content-Security-Policy: frame-ancestors <admin origin>` for `/_vitrant/edit` from your host.

## Rules about the visitor

Read this when editors show blocks to an audience or run experiments.

[core/delivery/visitor-rules.md](../core/delivery/visitor-rules.md#rules-about-the-visitor) describes the rules and the signals. In Next you write no code for them. The integration decides in the proxy and the page.

| Step | Who does it |
| --- | --- |
| Draw the cookie `vitrant_assignment` (90 days, HttpOnly, `SameSite=Lax`) for an experiment, only with consent | `proxy.ts` |
| Send `Cache-Control: private, max-age=0, must-revalidate` | `proxy.ts` |
| Read the signals of the request and decide the page | The catch-all page |
| Decide the menus | `vitrantMenusOf()` |

Pages without rules stay static.

Do these:

1. Set `VITRANT_ASSIGNMENT_SECRET` to a random text of at least 16 characters. Without it every visitor sees the first part of each experiment, and the server warns.
2. For the signals country and segments, set `VITRANT_TRUST_PROXY=true` and `VITRANT_COUNTRY_HEADER` or `VITRANT_SEGMENTS_HEADER`. Your proxy must remove these headers from visitor requests, else a visitor sets them.
3. Give the integration the consent of the visitor, as below. Without it no visitor goes into a part of an experiment.
4. Pass `experiments` of `VitrantPageProps` to `vitrantPageFactsOf()`, as the sample page does.

### Consent for experiments

A visitor goes into a part only with consent, and the default is no. Without it the visitor sees the first part and gets no `vitrant_assignment` cookie. Set `VITRANT_ASSIGNMENT_CONSENT_COOKIE` when the site asks visitors for consent before it puts them into a part of an experiment. The cookie banner shows only then. Ask the user for the look and the words of the banner, or for the consent tool that the site has. The cookie `site_consent` is an example.

1. The store. Save the module of [core/delivery/visitor-rules.md](../core/delivery/visitor-rules.md#consent) as `src/components/consent.ts`, with `'use client'` as its first line. Import `createSessionConsent` and `VitrantConsentHook` from `@vitrant/react` in it.
2. The banner. The style file `CookieBanner.module.css` is not shown, because it holds the look. Two rules of the banner are not look: give `banner` the rules `position: sticky` and `inset-block-end: 0`, so it stays at the bottom of the window and leaves room at the end of the page, and give both answers the same weight. A sticky banner can cover the control that has the focus, so the sample keeps the height of the banner in `--cookie-banner-height` on `html` while it shows. Give `html` the rule `scroll-padding-block-end: calc(var(--cookie-banner-height, -0.5rem) + 0.5rem)`. The 0.5rem keeps the focus ring of the control clear of the banner, and without a banner the sum is 0. The padding applies to the two answers of the banner too, so give them `scroll-margin-block-end: calc(-0.5rem - var(--cookie-banner-height, 0px))`. Without this rule, a focus on an answer scrolls the page. The question names everything that a yes allows: the other version of an offer and the embeds. After an answer the focus moves to `main`. `RootLayout` of [The page and the edit frame](page.md#the-page-and-the-edit-frame) draws it after `SiteProviders`, and `SiteCopy` holds its three sentences in each language. Save as `src/components/CookieBanner.tsx`:

```tsx file=src/components/CookieBanner.tsx
'use client'

import { type ReactNode, useEffect, useRef, useState } from 'react'
import styles from './CookieBanner.module.css'
import { asksForConsent, storeConsent } from './consent.ts'

/**
 * Keeps the height of the banner in `--cookie-banner-height` of the page, so the page scrolls a focused control above the banner.
 * The returned function stops the measure and removes the property.
 */
function reserveRoom(element: HTMLElement): () => void {
  const root = document.documentElement
  const measure = (): void => root.style.setProperty('--cookie-banner-height', `${element.getBoundingClientRect().height}px`)
  measure()
  const observer = new ResizeObserver(measure)
  observer.observe(element)
  return () => {
    observer.disconnect()
    root.style.removeProperty('--cookie-banner-height')
  }
}

/**
 * Asks the visitor once for consent and keeps the answer. It draws nothing after an answer, and moves the focus to the content.
 */
export default function CookieBanner(props: {
  readonly label: string
  readonly question: string
  readonly yes: string
  readonly no: string
}): ReactNode {
  const [shown, setShown] = useState(false)
  const banner = useRef<HTMLElement>(null)
  useEffect(() => setShown(asksForConsent()), [])
  useEffect(() => (shown && banner.current ? reserveRoom(banner.current) : undefined), [shown])
  if (!shown) {
    return null
  }
  const answer = (given: boolean) => (): void => {
    storeConsent(given)
    setShown(false)
    document.getElementById('main')?.focus({ preventScroll: true })
  }
  return (
    <aside ref={banner} aria-label={props.label} className={styles['banner']}>
      <div className={styles['inner']}>
        <p className={styles['question']}>{props.question}</p>
        <button type="button" className={styles['answer']} onClick={answer(true)}>
          {props.yes}
        </button>
        <button type="button" className={styles['answer']} onClick={answer(false)}>
          {props.no}
        </button>
      </div>
    </aside>
  )
}
```

3. The server. Set `VITRANT_ASSIGNMENT_CONSENT_COOKIE=site_consent` in the environment of the server. The cookie counts as yes with the value `yes`, `true`, `granted`, `accepted`, or `1`, in any case. Every other value is no.
4. The embeds. In `SiteProviders`, replace `createSessionConsent()` with `createLinkedConsent()` of `./consent.ts`. Without this, each embed still asks on its own.

A server that has `VITRANT_ASSIGNMENT_SECRET` and no `VITRANT_ASSIGNMENT_CONSENT_COOKIE` warns once at start.

A block reads the parts with `context.experiments`, for example to report them to your analytics from a client component in production mode.

- Never cache pages with rules in a shared cache.
- Never rebuild a rule in your own code.

Check: show a block to one audience, publish, and request the page with and without the signal. For an experiment, load the page in a private window: no `vitrant_assignment` cookie. Choose yes in the banner and load it again: the cookie is set.

## Several sites

Read this when one organization runs more than one site on your code.

[core/delivery/several-sites.md](../core/delivery/several-sites.md#several-sites) compares the two ways.

| Way | Choose it when |
| --- | --- |
| One deployment for each site, with its own `VITRANT_SITE_ID` | The sites deploy on their own or differ in code |
| One deployment for all sites, `sites: 'by-address'` | The sites share the code and new sites must work without a deploy |

In the mode `by-address`:

- Set `sites: 'by-address'` in `withVitrant()` or `VITRANT_SITES` at build. `siteId` then has no effect, because the address of the request picks the site.
- Each site names its address under **Site address**. A site can have a path after the domain.
- Remove `basePath`. A static export cannot use this mode.
- Behind a proxy, set `VITRANT_TRUST_PROXY=true` and forward the host.
- Add one webhook in each site, all to the same server.
- The server reads one `VITRANT_WEBHOOK_SECRET`, and the admin makes a different secret for each webhook. So today only the calls of one webhook pass, and the calls of the others answer 401. This is a limit of the product. See [core/delivery/several-sites.md](../core/delivery/several-sites.md#one-webhook-secret-for-several-sites).

Your code must follow these rules:

| Place | Write |
| --- | --- |
| `EntryPage`, `NotFound`, `PreviewEnd` | `site ?? vitrantPublicConfig()` |
| `vitrantPageFactsOf()` | `vitrantPageFactsOf(state, experiments, site)` |
| A client component | `useVitrantPublicConfig()` |
| A path from a listing | `vitrantPageOf(context)?.basePath` before it |
| `robots.txt` | `await vitrantSiteOriginOf(request)` |
| `sitemap.xml` | `vitrantSitemapEntries(request)` |

| A request | Answer |
| --- | --- |
| A host that no site has | 404 `No site answers at this address.` |
| A site that is not available | 503 `This site is not available.` |

Add a test host with `VITRANT_SITE_OVERRIDES='{"localhost:3000":"my-site"}'`. Two sites on one host share cookies.
