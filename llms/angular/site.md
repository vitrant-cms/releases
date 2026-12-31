# Angular: languages, previews, search, delivery, and visitors

This file is one of the topic files of the Angular docs. Read [setup.md](setup.md) first. [llms.txt](../llms.txt) says when to read each file.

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

The build reads the languages, the default language, the prefix rule, and the countries from the site record, unless you name them in options or variables. The values are written into the build. The server uses them until a variable changes them. After you add a language to the site, build again or set `VITRANT_LOCALES`.

When the API is not reachable during a build, the build prints a warning and uses English alone. The build does not stop, and that build serves English alone. English alone is a built-in last resort of the package, not a default to keep.

- A production build must read the languages of the site from the API, or name them with `VITRANT_LOCALES`, `VITRANT_DEFAULT_LOCALE`, `VITRANT_LOCALE_PREFIX`, and `VITRANT_COUNTRIES`.
- Read the build log before you deploy. `The languages of site "<id>" come from the site: ...` is correct. `Until then this run serves English alone.` is not.
- A CI that has no API names these variables with the values of the site.

English (`en`) and German (`de`) in the table are examples.

| `localePrefix` | Default language | Other language |
| --- | --- | --- |
| `always` | `/en/about` | `/de/ueber` |
| `non-default` | `/about` | `/de/ueber` |
| `never` | `/about` | One language per origin |

With `localeParameter` set, the address is `/about?lang=de`. Rules: [Languages](../core/delivery/languages-countries.md#languages).

Your code needs the language in three places:

| Place | Source |
| --- | --- |
| A block | `context().locale` |
| The page and the layout | `page().snapshot.locale`, or your `injectPageLocale()` on error pages |
| Menus and settings | `injectVitrantMenus(locale)`, `injectVitrantSettings(locale)` |

`provideVitrant()` writes `<html lang>` on every page, on the server, in a static output, and after each navigation: the language of the text, else the language of the address. It replaces the `lang` of `index.html`. A route of your own that sets another `lang` in its component keeps it until the visitor leaves the route.

### Language switch

`injectVitrantLanguageVersions()` returns the other versions of the current page as `{ locale, href }`. A language with no version has no entry. Then use a link that the editor chose, or hide the language.

The entries of the switch are items that an editor adds, one for each language of the site. The values in the two schemas, such as `DE`, `Deutsch`, and `de`, are examples.

```ts file=src/app/blocks/locale-switch.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'locale-switch',
  label: 'Language switch',
  schemaVersion: 1,
  category: 'navigation',
  description: 'Links to the same page in the other languages of the site.',
  useWhen: 'Use it in the header of a site with more than one language.',
  synonyms: ['languages', 'translate'],
  placeholder: 'Add the languages of the site.',
  fields: {
    label: {
      type: 'text',
      label: 'Label',
      description: 'Read by a screen reader. It is not drawn.',
      example: 'Language',
      max: 40,
    },
  },
  slots: {
    locales: { label: 'Languages', itemType: 'locale-link', min: 1, max: 12, addLabel: 'Add language' },
  },
}

export default schema
```

```ts file=src/app/blocks/locale-switch.ts
import { Component, computed, type InputSignal, input, type Signal } from '@angular/core'
import { type BlockContext, type BlockInputs, type ProjectedNode, VitrantSlotContainer } from '@vitrant/angular'
import { injectDefaultLanguage } from '../copy/default-language.ts'
import { AppSlot } from './lib/app-slot.ts'
import { blockCopy } from './lib/copy.ts'
import { textProp } from './lib/props.ts'

@Component({
  selector: 'nav[appLocaleSwitch]',
  imports: [AppSlot, VitrantSlotContainer],
  host: { '[attr.aria-label]': 'label()' },
  template: `
    <ul [vitrantSlotContainer]="'locales'">
      <ng-container *appSlot="'locales'; annotated: true" />
    </ul>
  `,
  // ... the styles of the locale switch
})
export class LocaleSwitch implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  private readonly defaultLanguage = injectDefaultLanguage()
  protected readonly label: Signal<string> = computed(
    () => textProp(this.node(), 'label') || blockCopy(this.context().locale, this.defaultLanguage).currentLanguage,
  )
}
```

```ts file=src/app/blocks/locale-link.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'locale-link',
  label: 'Language link',
  schemaVersion: 1,
  internal: true,
  description: 'One language in the language switch.',
  fields: {
    code: {
      type: 'text',
      label: 'Short name',
      description: 'The two letters shown on the link.',
      example: 'DE',
      inline: true,
      required: true,
      max: 6,
    },
    language: {
      type: 'text',
      label: 'Language',
      description: 'The name of the language, written in that language.',
      example: 'Deutsch',
      required: true,
      max: 40,
    },
    locale: {
      type: 'text',
      label: 'Language tag',
      description: 'The tag of the language, such as "de" or "en".',
      example: 'de',
      required: true,
      pattern: '^[a-z]{2,3}(-[a-z0-9]{2,8})*$',
      patternMessage: 'Use a lowercase language tag, such as "de" or "en".',
    },
    link: {
      type: 'link',
      label: 'Page to open',
      description: 'The page the link opens when the current page has no version in this language.',
      kinds: ['internal'],
    },
  },
  titleField: 'language',
}

export default schema
```

```ts file=src/app/blocks/locale-link.ts
import { Component, computed, type InputSignal, input, type Signal } from '@angular/core'
import { type BlockContext, type BlockInputs, injectVitrantLanguageVersions, type ProjectedNode, VitrantField } from '@vitrant/angular'
import { injectDefaultLanguage } from '../copy/default-language.ts'
import { blockCopy } from './lib/copy.ts'
import { isEditing, textProp } from './lib/props.ts'
import { SiteLink } from './lib/site-link.ts'

type Place = 'current' | 'link' | 'unavailable'

@Component({
  selector: 'li[appLocaleLink]',
  imports: [VitrantField, SiteLink],
  host: { '[hidden]': "place() === 'unavailable' && !editing()" },
  template: `
    @if (place() === 'link') {
      <app-site-link [href]="href() ?? ''" [includesBase]="true">
        <span [vitrantField]="'code'" [attr.lang]="locale()" [attr.title]="language()">{{ code() }}</span>
      </app-site-link>
    } @else {
      <span
        [vitrantField]="'code'"
        [class.unavailable]="place() === 'unavailable'"
        [attr.lang]="locale()"
        [attr.title]="place() === 'current' ? language() : copy().unavailableHere"
        [attr.aria-current]="place() === 'current' ? 'true' : null"
        >{{ code() }}</span
      >
    }
  `,
  // ... the styles of the locale link
})
export class LocaleLink implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  private readonly versions = injectVitrantLanguageVersions()
  private readonly defaultLanguage = injectDefaultLanguage()
  protected readonly copy = computed(() => blockCopy(this.context().locale, this.defaultLanguage))
  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly code: Signal<string> = computed(() => textProp(this.node(), 'code'))
  protected readonly language: Signal<string> = computed(() => textProp(this.node(), 'language'))
  protected readonly locale: Signal<string> = computed(() => textProp(this.node(), 'locale'))
  protected readonly href: Signal<string | undefined> = computed(() => {
    const found = this.versions().find((version) => version.locale === this.locale())
    if (found !== undefined) {
      return found.href
    }
    const ref = this.node().props['link']
    return typeof ref === 'object' && ref !== null
      ? this.context().resolveLink(ref as Parameters<BlockContext['resolveLink']>[0])?.href
      : undefined
  })
  protected readonly place: Signal<Place> = computed(() => {
    if (this.locale() === this.context().locale) {
      return 'current'
    }
    return this.href() === undefined ? 'unavailable' : 'link'
  })
}
```

An `href` of a version already carries the base path.

### Countries

A site can serve countries below a path or on a domain of their own. `injectVitrantCountryVersions()` returns `{ country, locale, href }` for each country that has the page. `href` can be an absolute address of another domain: draw it as a plain anchor then.

The country switch is a block with one link block for each country. Files `src/app/blocks/country-switch.schema.ts`, `src/app/blocks/country-switch.ts`, and `src/app/blocks/country-link.schema.ts`:

```ts file=src/app/blocks/country-switch.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'country-switch',
  label: 'Country switch',
  schemaVersion: 1,
  category: 'navigation',
  description: 'Links to the same page for the other countries of the site.',
  useWhen: 'Use it in the header of a site that serves more than one country.',
  synonyms: ['region', 'market'],
  placeholder: 'Add the countries of the site.',
  fields: {
    label: {
      type: 'text',
      label: 'Label',
      description: 'Read by a screen reader. It is not drawn.',
      example: 'Country',
      max: 40,
    },
  },
  slots: {
    countries: { label: 'Countries', itemType: 'country-link', min: 1, max: 24, addLabel: 'Add country' },
  },
}

export default schema
```

```ts file=src/app/blocks/country-switch.ts
import { Component, computed, type InputSignal, input, type Signal } from '@angular/core'
import { type BlockContext, type BlockInputs, type ProjectedNode, VitrantSlotContainer } from '@vitrant/angular'
import { injectDefaultLanguage } from '../copy/default-language.ts'
import { AppSlot } from './lib/app-slot.ts'
import { blockCopy } from './lib/copy.ts'
import { textProp } from './lib/props.ts'

@Component({
  selector: 'nav[appCountrySwitch]',
  imports: [AppSlot, VitrantSlotContainer],
  host: { '[attr.aria-label]': 'label()' },
  template: `
    <ul [vitrantSlotContainer]="'countries'">
      <ng-container *appSlot="'countries'; annotated: true" />
    </ul>
  `,
  styles: `
    :host {
      display: block;
    }
    ul {
      display: flex;
      gap: 0.75rem;
      margin: 0;
      padding: 0;
      list-style: none;
    }
  `,
})
export class CountrySwitch implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  private readonly defaultLanguage = injectDefaultLanguage()
  protected readonly label: Signal<string> = computed(
    () => textProp(this.node(), 'label') || blockCopy(this.context().locale, this.defaultLanguage).currentCountry,
  )
}
```

```ts file=src/app/blocks/country-link.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'country-link',
  label: 'Country link',
  schemaVersion: 1,
  internal: true,
  description: 'One country in the country switch.',
  fields: {
    code: {
      type: 'text',
      label: 'Short name',
      description: 'The letters shown on the link.',
      example: 'AT',
      inline: true,
      required: true,
      max: 8,
    },
    name: {
      type: 'text',
      label: 'Country',
      description: 'The name of the country.',
      example: 'Austria',
      required: true,
      max: 60,
    },
    country: {
      type: 'text',
      label: 'Country code',
      description: 'The code of the country, such as "at", or "global" for the pages that serve every country.',
      example: 'at',
      required: true,
      pattern: '^(global|[a-z]{2})$',
      patternMessage: 'Use "global" or two lowercase letters, such as "at".',
    },
  },
  titleField: 'name',
}

export default schema
```

File `src/app/blocks/country-link.ts`:

```ts file=src/app/blocks/country-link.ts
import { Component, computed, type InputSignal, input, type Signal } from '@angular/core'
import { type BlockContext, type BlockInputs, injectVitrantCountryVersions, type ProjectedNode, VitrantField } from '@vitrant/angular'
import { injectDefaultLanguage } from '../copy/default-language.ts'
import { blockCopy } from './lib/copy.ts'
import { isCurrentLink } from './lib/current-link.ts'
import { isEditing, textProp } from './lib/props.ts'
import { SiteLink } from './lib/site-link.ts'

type Place = 'current' | 'link' | 'unavailable'

@Component({
  selector: 'li[appCountryLink]',
  imports: [VitrantField, SiteLink],
  host: { '[hidden]': "place() === 'unavailable' && !editing()" },
  template: `
    @if (place() === 'link') {
      <app-site-link [href]="href() ?? ''" [includesBase]="true" [external]="external()">
        <span [vitrantField]="'code'" [attr.title]="name()">{{ code() }}</span>
      </app-site-link>
    } @else {
      <span
        [vitrantField]="'code'"
        [class.unavailable]="place() === 'unavailable'"
        [attr.title]="place() === 'current' ? name() : copy().unavailableHere"
        [attr.aria-current]="place() === 'current' ? 'true' : null"
        >{{ code() }}</span
      >
    }
  `,
  // ... the styles of the country link
})
export class CountryLink implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  private readonly versions = injectVitrantCountryVersions()
  private readonly defaultLanguage = injectDefaultLanguage()
  protected readonly copy = computed(() => blockCopy(this.context().locale, this.defaultLanguage))
  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly code: Signal<string> = computed(() => textProp(this.node(), 'code'))
  protected readonly name: Signal<string> = computed(() => textProp(this.node(), 'name'))
  protected readonly href: Signal<string | undefined> = computed(
    () => this.versions().find((version) => version.country === textProp(this.node(), 'country'))?.href,
  )
  protected readonly external: Signal<boolean> = computed(() => !(this.href() ?? '/').startsWith('/'))
  protected readonly place: Signal<Place> = computed(() => {
    const href = this.href()
    if (href === undefined) {
      return 'unavailable'
    }
    return isCurrentLink(this.context().route, href, this.external()) ? 'current' : 'link'
  })
}
```

A deployment that serves the domain of one country sets the option `country` or `VITRANT_COUNTRY`. The build stops when the country is not listed or has no domain. A build without it serves the address of the site and the countries below paths. See [Countries](../core/delivery/languages-countries.md#countries).

Format dates, numbers, and currencies by the language and country of the page, with `Intl`.

To verify: open the page in each language. The address, the `lang` of the document, the menus, and the alternate links match the language.

## Previews

Read this when editors check a draft or a launch on the site, or when a preview does not work.

| Preview | Address | Shows |
| --- | --- | --- |
| Edit page | `/_vitrant/edit`, framed by the admin | The draft being edited |
| Draft in a frame | Any page address, framed, with the preview cookie | The draft of that page, rendered at `/_vitrant/live/<path>` |
| Entry preview | `/_vitrant/preview/<entry>` | The draft of one entry |
| Site preview | `/_vitrant/site-preview/**` | The whole site as it will be after a launch |

The admin creates the preview links. The link first calls `GET /_vitrant/preview?token=...&to=...`, which sets the `vitrant_preview` cookie and redirects. `GET /_vitrant/leave-preview?to=...` removes it. All preview answers are `no-store`. See [Previews and the preview notice](../core/editing.md#previews-and-the-preview-notice).

### The preview notice

You must show a notice on a preview, or a person can think that a draft is live. `injectVitrantPreviewState()` returns a signal:

| Field | Meaning |
| --- | --- |
| `isPreview` | The page shows a draft or a launch |
| `leaveUrl` | The address that ends the preview |
| `issues` | Why the draft could not render. `describeDraftIssues(issues)` makes one sentence. |
| `launch` | `{ name, changes }` of a site preview |
| `sitePreview` | The page is part of a site preview |
| `viewedAs` | The visitor that the person chose, a label |

The leave link must be a plain anchor: the server route removes the cookie, and a router link does not reach it.

Put the notice text in the same column as the page content, with the maximum width and the side padding of your page container. Only the background uses the full width. Without this, the text starts at the screen edge and the page content starts further in.

```ts file=src/app/components/preview-notice.ts
import { Component, computed, type InputSignal, inject, input, type Signal } from '@angular/core'
import { describeDraftIssues, VITRANT_PAGE_STATE } from '@vitrant/angular'
import { injectVitrantPreviewState, type NotFoundPlace } from '@vitrant/angular/router'
import { injectDefaultLanguage } from '../copy/default-language.ts'
import { siteCopy } from '../copy/site-copy.ts'
import { injectPageLocale } from './page-locale.ts'
import { noticeSentencesOf } from './preview-notice-text.ts'

/**
 * The notice above a page that shows a draft or a launch. The leave link is a plain anchor: the leave route has to drop the cookie.
 */
@Component({
  selector: 'app-preview-notice',
  template: `
    @if (shown()) {
      <aside class="notice" [attr.aria-label]="copy().noticeLabel">
        <p class="sentences">{{ sentences().join(' ') }}</p>
        @if (problem(); as text) {
          <p class="problem">{{ text }}</p>
        }
        <a class="leave" [href]="leaveUrl()">{{ copy().leavePreview }}</a>
      </aside>
    }
  `,
  // ... the styles of the preview notice
})
export class PreviewNotice {
  readonly place: InputSignal<NotFoundPlace | undefined> = input<NotFoundPlace | undefined>(undefined)
  readonly language: InputSignal<string> = input('')

  private readonly page = inject(VITRANT_PAGE_STATE)
  private readonly state = injectVitrantPreviewState()

  private readonly locale = injectPageLocale(this.language)
  private readonly defaultLanguage = injectDefaultLanguage()
  protected readonly copy = computed(() => siteCopy(this.locale(), this.defaultLanguage))
  protected readonly shown: Signal<boolean> = computed(() => {
    const state = this.state()
    return this.page() === undefined ? this.place() === 'site-preview' || this.place() === 'entry-preview' : state.isPreview
  })
  protected readonly sentences: Signal<readonly string[]> = computed(() => {
    const state = this.state()
    const page = this.page()
    return noticeSentencesOf(
      {
        sitePreview: page === undefined ? this.place() === 'site-preview' : state.sitePreview,
        launch: state.launch,
        found: page?.status === 'page',
        viewedAs: state.viewedAs,
      },
      this.copy(),
    )
  })
  protected readonly problem: Signal<string> = computed(() => {
    const issues = this.state().issues
    return issues.length === 0 ? '' : describeDraftIssues(issues)
  })
  protected readonly leaveUrl: Signal<string> = computed(() => this.state().leaveUrl)
}
```

```ts file=src/app/components/preview-notice-text.ts
import type { SiteCopy } from '../copy/site-copy.ts'

export interface NoticeFacts {
  readonly sitePreview: boolean
  readonly launch: { readonly name: string; readonly changes: boolean } | undefined
  readonly found: boolean
  readonly viewedAs?: string | undefined
}

/**
 * Chooses the sentences of the preview notice. A launch gives its name and one of four sentences from `changes` and from whether a page is
 * at the address. A preview without a launch says it shows a draft, or, in a site preview, that no launch is known. A preview for a visitor adds who that is.
 */
export function noticeSentencesOf(facts: NoticeFacts, copy: SiteCopy): readonly string[] {
  const sentences = launchSentencesOf(facts, copy)
  return facts.viewedAs === undefined ? sentences : [...sentences, copy.noticeViewedAs(facts.viewedAs)]
}

function launchSentencesOf(facts: NoticeFacts, copy: SiteCopy): readonly string[] {
  const { launch, found, sitePreview } = facts
  if (launch === undefined) {
    if (sitePreview) {
      return found ? [copy.noticeLaunch(copy.unnamedLaunch)] : [copy.noticeLaunch(copy.unnamedLaunch), copy.noticeNoPage]
    }
    return [copy.noticeDraft]
  }
  const opening = copy.noticeLaunch(launch.name)
  if (found) {
    return [opening, launch.changes ? copy.noticeChanges : copy.noticeUnchanged]
  }
  return [opening, launch.changes ? copy.noticeFreed : copy.noticeNoPage]
}
```

On an error page of a preview there is no page state. The notice then uses the `place` input of the not-found component.

### A preview that ended

A preview link can end. Your `previewEnded` component draws it. `injectVitrantPreviewEnd()` returns the reason:

| Value | Status | Meaning |
| --- | --- | --- |
| `launch-closed` | 410 | The launch went live or was cancelled |
| `preview-ended` | 403 | The link expired, was withdrawn, or the person who shared it is not active |

File `src/app/vitrant/preview-ended.ts`:

```ts file=src/app/vitrant/preview-ended.ts
import { Component, computed, effect, inject, type Signal } from '@angular/core'
import { leavePreviewUrl, VitrantHeadService } from '@vitrant/angular'
import { injectVitrantConfig, injectVitrantPreviewEnd, injectVitrantSettings } from '@vitrant/angular/router'
import { errorHeadOf } from '../components/error-head.ts'
import { injectPageLocale } from '../components/page-locale.ts'
import { previewEndTextOf } from '../components/preview-end-text.ts'
import { SiteLayout } from '../components/site-layout.ts'
import { siteNameOf } from '../components/site-name.ts'
import { injectDefaultLanguage } from '../copy/default-language.ts'
import { siteCopy } from '../copy/site-copy.ts'

/**
 * The page of a preview that ended. The code says why: the launch is over, or the link no longer works. The leave link drops the cookie and
 * opens the live site.
 */
@Component({
  selector: 'app-preview-ended',
  imports: [SiteLayout],
  template: `
    <app-site-layout [withMenus]="false">
      <section class="site-message">
        <h1>{{ title() }}</h1>
        <p>{{ text() }}</p>
        <a class="site-action" [href]="liveSite()">{{ copy().openLiveSite }}</a>
      </section>
    </app-site-layout>
  `,
})
export class PreviewEnded {
  private readonly config = injectVitrantConfig()
  private readonly end = injectVitrantPreviewEnd()
  private readonly locale: Signal<string> = injectPageLocale()
  private readonly defaultLanguage = injectDefaultLanguage()
  protected readonly copy = computed(() => siteCopy(this.locale(), this.defaultLanguage))
  private readonly settings = injectVitrantSettings(this.locale)
  private readonly words = computed(() => previewEndTextOf(this.end(), this.copy()))
  protected readonly title: Signal<string> = computed(() => this.words().title)
  protected readonly text: Signal<string> = computed(() => this.words().text)
  protected readonly liveSite: Signal<string> = computed(() => leavePreviewUrl(this.config.basePath, '/'))

  constructor() {
    const head = inject(VitrantHeadService)
    effect(() => head.apply(errorHeadOf({ title: this.title(), siteName: siteNameOf(this.settings()), locale: this.locale() })))
  }
}
```

```ts file=src/app/components/preview-end-text.ts
import type { VitrantPreviewEnd } from '@vitrant/angular'
import type { SiteCopy } from '../copy/site-copy.ts'

/**
 * Chooses the title and the sentence of the page of a preview that ended. The launch that closed has its own words. Every other end
 * (a link that ended or was withdrawn, a rejected token, a person who is no longer active) reads as a link that does not work.
 */
export function previewEndTextOf(code: VitrantPreviewEnd | undefined, copy: SiteCopy): { readonly title: string; readonly text: string } {
  return code === 'launch-closed'
    ? { title: copy.launchClosedTitle, text: copy.launchClosedText }
    : { title: copy.previewEndedTitle, text: copy.previewEndedText }
}
```

`leavePreviewUrl(basePath, '/')` of `@vitrant/angular` builds the link that ends the preview and opens the live site.

### View as

An editor can look at a preview as a visitor of an audience or an experiment part. The page is then decided for that visitor, and `viewedAs` holds a label. Show it in your notice. Your blocks read the parts from `context().experiments` as on the live site. See [View as](../core/editing.md#view-as).

### The site preview

On a page of the site preview, every address of the site needs the prefix of the preview. `injectVitrantAddress()` returns a function that adds it, and returns the address unchanged elsewhere. Your link component calls it, see [Links of your site](page.md#links-of-your-site). See [The site preview](../core/editing.md#the-site-preview).

To verify: in the admin, open **Preview** for a draft, check the notice and the draft, then use the leave link. The published page shows.

## Search, files, redirects, and the head

Read this when you add a search, offer file downloads, or care about redirects, the sitemap, and meta tags.

### Search

Turn the search on in the vitrant options. Add `search` only for a site with search. `mode` and `resultsPath` must equal **Mode** and **Results path** under **Site search** in the site settings, so read them there first. `/search` is an example.

```json
{ "search": { "mode": "published", "resultsPath": "/search" } }
```

| `mode` | Meaning |
| --- | --- |
| `off` | No search. Default. |
| `published` | The index of published pages |
| `server` | The search driver of Vitrant |

`resultsPath` is the path of your results page. The server answers `GET /_vitrant/search?q=&locale=&limit=`. In a block or a component, call `injectVitrantSearch(locale?)`:

| Member | Type | Meaning |
| --- | --- | --- |
| `answer` | `Signal<SiteSearchAnswer \| undefined>` | `{ available: true, mode, query, hits }` or `{ available: false, mode, reason, hits }` |
| `pending`, `failed` | `Signal<boolean>` | A request runs. The last one failed. |
| `resultsPath` | `Signal<string \| undefined>` | The results page |
| `hrefOf(hit)` | function | The address of a hit with the base path |
| `run(text, limit?)` | `Promise<void>` | Runs a search. The latest call wins. It never throws. |

A hit is `{ path, title, summary?, score }`.

Set `searchable: false` on each text of a search block, as the schema below does. Else the search page is a hit for the words of its own hint. A new manifest with another `searchable` builds the index again when it becomes active.

The results page reads `?q=` from the address and hands it to the block. The sample shares the words through a token of your project, which the page component sets ([page sample](page.md#the-page-component)).

```ts file=src/app/blocks/lib/site-search.ts
import { InjectionToken, signal, type WritableSignal } from '@angular/core'
import { injectVitrantSearch, type VitrantSearch } from '@vitrant/angular/router'

export const SITE_SEARCH_QUERY: InjectionToken<WritableSignal<string>> = new InjectionToken<WritableSignal<string>>('site-search-query', {
  providedIn: 'root',
  factory: () => signal(''),
})

export interface SiteSearch {
  readonly search: VitrantSearch
}

/**
 * Returns the site search for a block. It stands on `injectVitrantSearch()`, so a block asks the route `/_vitrant/search` through the adapter
 * and holds no request of its own.
 */
export function injectSiteSearch(): SiteSearch {
  return { search: injectVitrantSearch() }
}
```

File `src/app/blocks/search.schema.ts`:

```ts file=src/app/blocks/search.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'search',
  label: 'Search',
  schemaVersion: 1,
  category: 'navigation',
  description: 'A search box with the list of results under it. It searches the published pages of the site.',
  useWhen: 'Use it once on the search page. For a box in the header use the search field.',
  synonyms: ['find', 'results'],
  fields: {
    label: {
      type: 'text',
      label: 'Label',
      description: 'The words above the box.',
      example: 'Search the site',
      inline: true,
      searchable: false,
      max: 60,
    },
    placeholder: {
      type: 'text',
      label: 'Hint',
      description: 'A grey example inside the empty box.',
      example: 'mug, course, glaze',
      searchable: false,
      max: 60,
    },
    buttonLabel: {
      type: 'text',
      label: 'Button text',
      description: 'The words on the button. Without them the button says "Search".',
      example: 'Search',
      inline: true,
      searchable: false,
      max: 30,
    },
    emptyText: {
      type: 'text',
      label: 'Text for no result',
      description: 'Shown when nothing matches. Without it a standard sentence shows.',
      example: 'We found nothing. Try another word.',
      inline: true,
      searchable: false,
      max: 120,
    },
  },
}

export default schema
```

File `src/app/blocks/search.ts`:

```ts file=src/app/blocks/search.ts
import { afterRenderEffect, Component, computed, type InputSignal, inject, input, type Signal, untracked } from '@angular/core'
import { type BlockContext, type BlockInputs, type ProjectedNode, VitrantField } from '@vitrant/angular'
import { injectDefaultLanguage } from '../copy/default-language.ts'
import { blockCopy } from './lib/copy.ts'
import { isEditing, textProp } from './lib/props.ts'
import { SiteLink } from './lib/site-link.ts'
import { injectSiteSearch, SITE_SEARCH_QUERY } from './lib/site-search.ts'

@Component({
  selector: 'div[appSearch]',
  imports: [VitrantField, SiteLink],
  template: `
    <form role="search" (submit)="ask($event, box.value)">
      <label [for]="boxId()" [vitrantField]="'label'">{{ label() }}</label>
      <div class="row">
        <input #box type="search" name="q" autocomplete="off" [id]="boxId()" [value]="query()" [attr.placeholder]="placeholder()" />
        @if (editing()) {
          <span class="button"><span [vitrantField]="'buttonLabel'">{{ buttonLabel() }}</span></span>
        } @else {
          <button class="button" type="submit">{{ buttonLabel() }}</button>
        }
      </div>
    </form>
    <div class="results" aria-live="polite">
      @if (editing()) {
        <p [vitrantField]="'emptyText'">{{ emptyText() }}</p>
      } @else if (search.pending()) {
        <p>{{ copy().searching }}</p>
      } @else if (search.failed()) {
        <p class="problem">{{ copy().searchFailed }}</p>
      } @else if (search.answer(); as answer) {
        @if (!answer.available) {
          <p class="problem">{{ copy().searchUnavailable }}</p>
        } @else if (answer.hits.length === 0) {
          <p>{{ emptyText() }}</p>
        } @else {
          <ul>
            @for (hit of answer.hits; track hit.path) {
              <li>
                <h2>
                  <app-site-link [href]="search.hrefOf(hit)" [includesBase]="true">{{ hit.title }}</app-site-link>
                </h2>
                @if (hit.summary) {
                  <p>{{ hit.summary }}</p>
                }
              </li>
            }
          </ul>
        }
      }
    </div>
  `,
  styles: `
    /* ... the styles of the search block */
  `,
})
export class SearchBlock implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  protected readonly search = injectSiteSearch().search
  protected readonly query = inject(SITE_SEARCH_QUERY)
  private readonly defaultLanguage = injectDefaultLanguage()
  protected readonly copy = computed(() => blockCopy(this.context().locale, this.defaultLanguage))
  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly boxId: Signal<string> = computed(() => `search-${this.context().occurrenceId}`)
  protected readonly label: Signal<string> = computed(() => textProp(this.node(), 'label') || (this.editing() ? '' : this.copy().search))
  protected readonly placeholder: Signal<string | null> = computed(() => textProp(this.node(), 'placeholder') || null)
  protected readonly buttonLabel: Signal<string> = computed(
    () => textProp(this.node(), 'buttonLabel') || (this.editing() ? '' : this.copy().search),
  )
  protected readonly emptyText: Signal<string> = computed(
    () => textProp(this.node(), 'emptyText') || (this.editing() ? '' : this.copy().noResults(this.query())),
  )

  constructor() {
    afterRenderEffect(() => {
      const text = this.query().trim()
      untracked(() => {
        if (!this.editing() && text.length > 0) {
          void this.search.run(text)
        }
      })
    })
  }

  protected ask(event: Event, text: string): void {
    event.preventDefault()
    if (this.editing()) {
      return
    }
    const words = text.trim()
    if (words.length > 0 && words === this.query()) {
      void this.search.run(words)
      return
    }
    this.query.set(words)
  }
}
```

The edit page shows no results, so it draws `emptyText` for the editor to type into. In edit mode the block shows the stored values alone, without a fallback. `placeholder` stays in the panel, because it is an attribute. The button needs two markups, as the send button of [Forms](render.md#forms) does.

A header search field is a plain `GET` form to the results page. It works before the browser code loads.

File `src/app/blocks/search-field.schema.ts`:

```ts file=src/app/blocks/search-field.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'search-field',
  label: 'Search field',
  schemaVersion: 1,
  category: 'navigation',
  description: 'A small search box for the header. It opens the search page with the words typed.',
  useWhen: 'Use it in the header. On the search page itself use the search block.',
  synonyms: ['search box', 'find'],
  fields: {
    label: {
      type: 'text',
      label: 'Label',
      description: 'Read by a screen reader. It is not drawn.',
      example: 'Search the site',
      searchable: false,
      max: 60,
    },
    placeholder: {
      type: 'text',
      label: 'Hint',
      description: 'A grey example inside the empty box.',
      example: 'Search',
      searchable: false,
      max: 40,
    },
    buttonLabel: {
      type: 'text',
      label: 'Button text',
      description: 'The words on the button. Without them the button says "Search".',
      example: 'Search',
      searchable: false,
      max: 30,
    },
    results: {
      type: 'link',
      label: 'Search page',
      description: 'The page that shows the results.',
      kinds: ['internal'],
      required: true,
      semantics: { role: 'primaryLink' },
    },
  },
}

export default schema
```

File `src/app/blocks/search-field.ts`:

```ts file=src/app/blocks/search-field.ts
import { Location } from '@angular/common'
import { Component, computed, type InputSignal, inject, input, type Signal } from '@angular/core'
import type { BlockContext, BlockInputs, ProjectedNode } from '@vitrant/angular'
import { injectDefaultLanguage } from '../copy/default-language.ts'
import { blockCopy } from './lib/copy.ts'
import { isEditing, textProp } from './lib/props.ts'
import { injectSiteAddress } from './lib/site-link.ts'

@Component({
  selector: 'form[appSearchField]',
  host: { role: 'search', method: 'get', '[attr.action]': 'action()', '[hidden]': '!action() && !editing()' },
  template: `
    <label class="hidden" [for]="boxId()">{{ label() }}</label>
    <input type="search" name="q" autocomplete="off" [id]="boxId()" [attr.placeholder]="placeholder()" />
    <button type="submit">{{ buttonLabel() }}</button>
  `,
  // ... the styles of the search field
})
export class SearchField implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  private readonly address = injectSiteAddress()
  private readonly urls = inject(Location)
  private readonly defaultLanguage = injectDefaultLanguage()
  protected readonly copy = computed(() => blockCopy(this.context().locale, this.defaultLanguage))
  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly boxId: Signal<string> = computed(() => `search-field-${this.context().occurrenceId}`)
  protected readonly label: Signal<string> = computed(() => textProp(this.node(), 'label') || this.copy().search)
  protected readonly placeholder: Signal<string | null> = computed(() => textProp(this.node(), 'placeholder') || null)
  protected readonly buttonLabel: Signal<string> = computed(() => textProp(this.node(), 'buttonLabel') || this.copy().search)
  protected readonly action: Signal<string | null> = computed(() => {
    const ref = this.node().props['results']
    const link =
      typeof ref === 'object' && ref !== null ? this.context().resolveLink(ref as Parameters<BlockContext['resolveLink']>[0]) : undefined
    return link === undefined || link.external ? null : this.urls.prepareExternalUrl(this.address(link.href))
  })
}
```

```json file=src/app/templates/search.schema.json
{
  "$schema": "../../../.vitrant/json-schema/template-schema.json",
  "name": "search",
  "label": "Search page",
  "description": "The page that shows the results of the site search.",
  "schemaVersion": 1,
  "kind": "page",
  "titleField": "title",
  "fields": {
    "title": {
      "type": "text",
      "label": "Page title",
      "description": "Shown in the browser tab.",
      "example": "Search",
      "required": true,
      "max": 70,
      "semantics": {
        "role": "none"
      }
    },
// ... the other fields, sections, and block rules of the search page
```

See [Site search](../core/delivery/head-and-search.md#site-search).

### Files

A file entry has its own address, such as `/files/price-list.pdf`. The request handler answers it: it redirects to the asset, or streams it. You write nothing. A large file or a file with the delivery `proxy` streams through `/_vitrant/assets/...`. See [File routes](../core/delivery/pages.md#file-routes). A static output serves no file routes.

An asset link field is different: `context().resolveLink()` gives the asset address, and the browser loads it from `assetBaseUrl`.

### Redirects

Redirects that Vitrant stores, redirects after a path change, case and trailing slash normalisation, and former language parameters all happen in the request handler. You write nothing. Test them against the built server, not with the client router. See [Redirects](../core/delivery/pages.md#redirects).

### Sitemap and robots

The handler answers `GET /sitemap.xml` and `GET /robots.txt`. Both use the origin of the site settings (`siteUrl`, or the site record), never the host of the request. `robots.txt` disallows `<base>/_vitrant/` and names the sitemap when the origin is known. To serve your own files, put them in `public/`: static files are served first. See [The sitemap](../core/delivery/pages.md#the-sitemap).

The sitemap of the handler lists pages that are hidden from search engines too. To leave them out, answer `/sitemap.xml` in `src/server.ts` before the handler. Read the entries with `sitemapOf(server.source, server.settings, siteOriginOf(server.settings), server.settings.basePath)` of `@vitrant/angular/server`, filter them, and write the file with `sitemapXmlOf()` of `@vitrant/angular/server`. Filter by `path` for pages that you know, or pass the entries through `indexableEntries()` of [The sitemap](../core/delivery/pages.md#the-sitemap) with `server.source`. This needs `server` of `sharedVitrantServer()` in a constant of its own.

### The head

`VitrantHeadService` writes what the entry says. The fields come from the template properties:

| Property | Head output |
| --- | --- |
| `title` | `<title>` |
| `description` | meta description |
| `robots` | meta robots |
| `canonical` | canonical link. Default: the address of the page. |
| `ogTitle`, `ogDescription`, `ogImage` | Open Graph tags |
| `structuredData` | JSON-LD script |

Alternate language links and `x-default` come from the versions of the page. The alternate links, the origin of the canonical link, and the sitemap need the address of the site: **Public address** under **Site address** in the admin, or `VITRANT_SITE_URL`. Without an address the pages have no alternate links, and the sitemap is empty. The build reads **Public address**, so build again after you change it. A draft page gets `noindex, nofollow`. See [The head of a page](../core/delivery/head-and-search.md#the-head-of-a-page).

To verify: view the source of a published page. You find the title, the description, the canonical link, and one alternate link per language.

## Record sources

Read this when an editor must pick a record of your own system, for example a product, in a `record` field. The page shows the current values of the record on each request, and no publish is needed when they change. The example project has a worked example. [core/delivery/records.md](../core/delivery/records.md#record-sources) holds the model.

Do the steps in this order.

1. Write the sources file, `src/app/vitrant/sources.ts`. Each export is a source, and the export name is its id. The option `sources` of the builder names another file.

```ts file=src/app/vitrant/sources.ts
export const products = defineSource<ProductValues>({
  label: { one: 'product', other: 'products' },
  search: (text, context) => {
    const needle = text.trim().toLowerCase()
    return readProducts(productsFileOf(process.env, process.cwd()))
      .filter((product) => product.name.toLowerCase().includes(needle))
      .slice(0, context.limit ?? DEFAULT_SEARCH_LIMIT)
      .map((product) => ({ id: product.id, title: product.name, subtitle: product.line, image: { url: product.image, alt: product.name } }))
  },
```

`search` returns `{ id, title, subtitle?, image? }` rows for the picker. `get` returns `{ items }`, an object that holds the values of each id it knows. An id it does not know is left out. Add `maxAge` (whole seconds) to the answer of `get` when a page may keep its values only for that time. Add `previews`, a map of id to `{ title, subtitle?, image? }`, so a picked record shows its picture and second line in the admin after a reload. The render of a page ignores `previews`. Import `defineSource` from `@vitrant/angular/server`. The development connection loads this file with plain Node, so import with the file extension (`./products-file.ts`) and use no alias of Angular or of the bundler.

2. Read the sources once and pass them to the server. `server.ts` and `app.config.server.ts` both call `sharedVitrantServer()`, and the first call wins. Pass the same `sources` in both, from one module.

```ts file=src/app/vitrant/project-sources.ts
import { type FormDestinations, formDestinationsOf, type RecordSources, recordSourcesOf } from '@vitrant/angular/server'
import * as exported from './sources.ts'

/**
 * The record sources of the project, read once from the exports of its sources file. `src/server.ts` and `src/app/app.config.server.ts`
 * both pass them to `sharedVitrantServer()`, so the endpoint and the render of the pages read the same sources.
 */
export const projectSources: RecordSources = recordSourcesOf(exported, (line) => console.warn(`[vitrant] ${line}`))

/**
 * The form destinations of the project, read once from the same exports. The same two files pass them with the sources.
 */
export const projectFormDestinations: FormDestinations = formDestinationsOf(exported, (line) => console.warn(`[vitrant] ${line}`))
```

```ts file=src/server.ts
const server = sharedVitrantServer(vitrantBuild, process.env, {
  exitCodeOnError: true,
  visitors: visitorOptions,
  sources: projectSources,
  formDestinations: projectFormDestinations,
})
```

`sharedVitrantServer()` and `createVitrantServer()` take four optional options for extensions: `sources`, `formDestinations`, `extensionName` (default: the `extensionName` option of the builder, else the frontend id), and `recordDeadlineMs` (a whole number from 100 to 30000, default 2000). `createVitrantSites()` takes the same four, and each site gets them.

3. In production, open Settings, under Extensions, and connect the address `<your site>/_vitrant/extension`. Vitrant makes the signing secret and shows it once.
4. Set that secret as `VITRANT_EXTENSION_SECRET` in the environment of the server, and restart the server. Without the secret, every call to `/_vitrant/extension` answers 404, and the server log has one line that names `VITRANT_EXTENSION_SECRET`. The secret is no option of `angular.json`.
5. In development, run `ng serve` with the builder `@vitrant/angular:dev-server`, and set `VITRANT_MANIFEST_TOKEN`. The builder connects the sources with no address and no secret when the API is on this machine (else set `VITRANT_SYNC_MANIFEST=true`) and the sources file exists. A save in the folder of the sources file shows in Settings, under Extensions, about one second later.
6. Add a `record` field to a block schema with `source: 'products'`. `max` makes it a list.

```ts file=src/app/blocks/product-row.schema.ts
  fields: {
    products: {
      type: 'record',
      source: 'products',
      max: 4,
      required: true,
      label: 'Products',
      description:
        'The products to show, in the order of the list. The page reads their names, prices, and pictures from the catalogue when it renders.',
    },
  },
```

On the page, each record is `{ id, label, values }`, or `null`. A record that is late (more than `recordDeadlineMs`), fails, or is gone gives `null`, and a `null` in a list keeps its place. Show your own text for `null`. The type of `values` is the type you gave `defineSource()`.

```ts file=src/app/blocks/product-row.ts
export class ProductRow implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  private readonly country = injectSiteCountry()
  private readonly defaultLanguage = injectDefaultLanguage()
  protected readonly copy = computed(() => blockCopy(this.context().locale, this.defaultLanguage))
  protected readonly cards: Signal<readonly ProductCard[]> = computed(() =>
    productCardsOf(this.node().props['products'], formatTagOf({ country: this.country }, this.context().locale)),
  )
}
```

7. Format money and dates with the language and the country of the site (`formatTagOf()`), not with a fixed language or currency. In the editor, the prop holds the stored value `{ source, id, label }` until the values arrive, and keeps it when a source fails. Read `values` only when it is there, and show `label` until then.

How it works:

- The handler answers `GET /_vitrant/extension` and `POST /_vitrant/extension/record-source/search` and `.../get` with `extensionHandler()`. It checks the first segment `extension` before the route table. Any refused call gets the same 401.
- `VitrantServerContext.records?(snapshot, request)` runs the record step. A server with no `sources` gives `null` for every record. The router calls it in the page resolver, for the render on the server and for the entry and site previews, and in the data answer for the router in the browser. The router imports no Node code.
- A late or failed source caps the cache at 30 seconds. The smallest `maxAge` of the sources caps it too. `s-maxage` and `stale-while-revalidate` of the answer shrink to that time, and zero gives `no-store`.
- A prerendered page keeps the values of the build. Give a path with live values a mode that renders on request. See [Delivery modes and caching](#delivery-modes-and-caching).
- With the mode `by-address`, the endpoint belongs to the deployment. `step()` lets it through before the site lookup, and it answers at any host.
- The webhook of a site that lists `site.records-changed` drops the cached render of each page that shows a changed record. The revalidate handler needs no change.
- The dev server hosts the connection in a child process of `hostSourcesConnection()` of `@vitrant/devkit`. The child restarts on each save below the folder of the sources file and closes with the builder.

| Option of the builder | Default | Effect |
| --- | --- | --- |
| `vitrant.sources` | first of `sources.ts`, `sources.mts`, `sources.js`, `sources.mjs` in `src/app/vitrant` | The file that exports the record sources. A name of a missing file stops the builder |

## Form destinations

Read this when a form must send its submissions to code of your own frontend, for example to save a reservation in your own system. Your frontend is an extension already when it serves record sources, and it serves form destinations from the same sources file, at the same endpoint, with the same secret. [core/delivery/records.md](../core/delivery/records.md#a-form-destination-of-the-frontend) holds the model. The example project also has a destination `testbench` and a page `/test-bench`, which testers use. It is a test bench, so do not copy it as a pattern.

Do the steps in this order.

1. Export a form destination from the sources file, `src/app/vitrant/sources.ts`, beside the sources. The export name is its id. The id uses lowercase letters, digits, `-`, and `.`.

```ts
import { defineFormDestination } from '@vitrant/angular/server'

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

2. Pass the destinations to the server with the sources. `projectFormDestinations` in `src/app/vitrant/project-sources.ts` reads them with `formDestinationsOf()`, as step 2 of [Record sources](#record-sources) shows. `src/server.ts` and `src/app/app.config.server.ts` both pass them as the option `formDestinations` of `sharedVitrantServer()`, and `createVitrantSites()` takes the same option. The first call of `sharedVitrantServer()` wins, so pass the same `formDestinations` in both.
3. Connect the frontend as for record sources, steps 3 to 5 of [Record sources](#record-sources). The endpoint, the secret, and the development connection of the builder `@vitrant/angular:dev-server` are the same, and the connection lists the form destination too.
4. In the admin, open **Settings**, **Forms**, add a destination of the kind **Extension**, and pick the frontend and the form destination. The label of the destination shows in the list. **Send test** calls `submit` with `context.test` set to `true`.

What `submit` does:

- `values` holds what the visitor typed, by field name: a text, or `true` or `false` for a checkbox. `context` is `{ siteId, locale, country?, destination, form: { id, name }, entry, path?, submittedAt, test, fields }`.
- It returns `{ message }` to show a sentence to the visitor, or nothing. Both count as sent. `message` is plain text of at most 300 characters, in the language of the page. A longer one is cut.
- It returns `{ refusal }` to refuse, with a sentence that a visitor can act on. The visitor sees it in place of the failure sentence of the form block.
- Vitrant waits 10 seconds for the answer. After that the visitor sees the failure sentence, and nothing is sent again.
- A call with `context.test` set to `true` comes from **Send test** or from `vitrant-extension check`. Store nothing, send nothing, and act on nothing for it.
- Write no value of the visitor in a log, and none in the text of an error.
- A `submit` that throws gives the visitor the failure sentence, and the text of the error never leaves the process.

An Angular build with no server has no endpoint and no form destination. A site manager then uses a webhook destination or a standalone extension.

## Delivery modes and caching

Read this when you choose how pages are rendered and cached.

Each route has a delivery mode. Set it in the `delivery` option.

```json
{
  "delivery": {
    "defaultMode": "prerendered",
    "revalidateSeconds": 60,
    "routes": [
      { "pattern": "/articles/**", "mode": "on-demand", "revalidateSeconds": 300 },
      { "pattern": "/account/*", "mode": "server-rendered" }
    ]
  }
}
```

| Field | Default | Meaning |
| --- | --- | --- |
| `defaultMode` | `prerendered` | The mode of every path without a rule |
| `routes[].pattern` | | An absolute path. `*` at the end matches one segment, `**` any depth and the path itself. |
| `routes[].mode` | | `prerendered`, `on-demand`, or `server-rendered` |
| `routes[].revalidateSeconds` | `revalidateSeconds` | Cache time of the rule |
| `revalidateSeconds` | `60` | Cache time of the other pages |

The most specific rule wins. A pattern names the path without a language prefix. The build adds each language prefix.

What Angular does in each mode:

| Mode | Angular render mode | What happens | When a publish shows |
| --- | --- | --- | --- |
| `prerendered` | `RenderMode.Prerender` | The build writes one file per published page | After the next build |
| `server-rendered` | `RenderMode.Server` | Each request renders | At once, after the table cache |
| `on-demand` | `RenderMode.Server` with cache headers | Each request renders. A cache in front of the server keeps the page. | When your cache drops the page |

What Angular does not do: it keeps no copy of a rendered page and it cannot regenerate one prerendered file. `on-demand` without a cache in front behaves like `server-rendered` with cache headers.

The build reads the published pages from the API to prerender them. A page that the API did not list is rendered by the server on request. When the API is not reachable, the build prints `No page is prerendered, because the content source did not list the published pages.` and continues.

The manifest declares this support: `prerendered` full, `server-rendered` full, `on-demand` with a cache in front. The admin shows editors what your frontend does.

### Which mode

| Need | Mode |
| --- | --- |
| Fast pages that change rarely, with a deploy after publish | `prerendered` |
| Publishes show without a deploy, and you have a CDN that you can purge | `on-demand` |
| Publishes show at once, or the page differs per visitor | `server-rendered` |
| No server at all | Static output |

With `defaultMode: "prerendered"`, a change in Vitrant shows only after a new build. Choose `server-rendered` or `on-demand` when editors expect a publish to show at once. See [Delivery modes](../core/delivery/modes-and-caching.md#delivery-modes) and [Cache headers and revalidation](../core/delivery/modes-and-caching.md#cache-headers-and-revalidation).

### The publish webhook and your cache

In the admin, under **Settings, Webhooks**, add a webhook to `https://<your site>/_vitrant/revalidate` with the events `entry.published`, `entry.unpublished`, `site.languages-changed`, `site.redirects-changed`, and `site.republished`. Add `site.records-changed` when the frontend serves record sources. The admin makes the secret and shows it once. Set it as `VITRANT_WEBHOOK_SECRET` of your server and restart it. A secret with fewer than 16 characters works, and the server warns at start. The server checks the signature and the time, then drops its redirect and route tables for the languages of the call.

For a cache in front, give the handler a `purge` hook. The hook receives the URL paths that changed, with the base path. Never add the base path in the hook. When a call also names whole languages, the hook receives them as its third argument, and every cached page of those languages is wrong. A change of the language settings names languages and no path.

```ts
import { asSiteId, createVitrantRequestHandler, localeTag, type PurgeHook, type VitrantServer } from '@vitrant/angular/server'

export function createHandler(server: VitrantServer, render: (request: Request) => Promise<Response | null>) {
  const siteId = asSiteId(server.settings.siteId)
  const purge: PurgeHook = async (paths, _site, languages = []) => {
    await fetch('https://cdn.example.com/purge', {
      method: 'POST',
      headers: { 'content-type': 'application/json', authorization: `Bearer ${process.env['CDN_TOKEN']}` },
      body: JSON.stringify({ paths, keys: languages.map((language) => localeTag(siteId, language)) }),
    })
  }
  return createVitrantRequestHandler({ server, render, purge })
}
```

`CDN_TOKEN` and the purge address are examples of your CDN. With several server processes, each has its own table cache and a webhook reaches one process. The others read again after `VITRANT_TABLE_TTL_MS`. Your purge hook must reach the cache that all of them share.

The responses carry cache headers and surrogate keys of the content, and each published page also carries the key of its language, `locale:<site id>:<language>`. A cache that cannot purge by key drops all its pages for a call with languages. See [Cache headers and revalidation](../core/delivery/modes-and-caching.md#cache-headers-and-revalidation).

| Answer | Cache rule |
| --- | --- |
| A published page | The headers of its delivery mode |
| A redirect, a 404 | `max-age=0, must-revalidate`. A 404 also has `x-robots-tag: noindex`. |
| A preview, the edit page, the harness, `/_vitrant/*` | `no-store` |
| A page with rules for visitors | `private, max-age=0, must-revalidate` |

### Static output

`ng build --output-mode static`, or `"outputMode": "static"`, writes a prerendered site and no server. The build prints once what the output lacks:

- No draft preview and no site preview. The edit page is a prerendered shell.
- No forms and no search. The manifest declares no search.
- No revalidate route. Pages change with the next build.
- Stored redirects are not applied. The notice counts them: set them at your host.
- No `sitemap.xml` and no file routes. `robots.txt` is written, unless `public/` has one.
- 404 files at `_vitrant/not-found/<language>/index.html`.

Delivery rules for server modes are prerendered like the rest. The language cannot be in a query parameter. The multi-site mode is not possible.

Your host must serve the 404 file with status 404. The nginx example below has English (`en`) as the default language and German (`de`) as a second one. Write one `location` for each other language of your site:

```text
server {
  root /usr/share/nginx/html;
  index index.html;
  error_page 404 /_vitrant/not-found/en/index.html;

  location / {
    try_files $uri $uri/index.html =404;
  }

  location /de/ {
    error_page 404 /_vitrant/not-found/de/index.html;
    try_files $uri $uri/index.html =404;
  }
}
```

Set `VITRANT_ASSET_BASE_URL` at build: the static files keep that address. See [Static generation](../core/delivery/modes-and-caching.md#static-generation).

### The not-found pages

| Request | Answer |
| --- | --- |
| Unknown path, site has a published 404 entry (path `notFoundPath`) | 404 with the entry, drawn by your page component |
| Unknown path, no 404 entry | 404 with your `notFound` component |
| Content source unreachable | 503 with `retry-after`, your `notFound` component |
| A missing static file | 404 with the 404 page |

A prerendered page is still served while the content source is down.

The deadline, the pause, and the recovery are the same for every frontend: see [core/delivery/production.md](../core/delivery/production.md#behaviour-when-vitrant-is-down). On Angular, the last good copy is a prerendered page, and the redirect and route tables the server read before. The tables live in the memory of the process. After a restart, every page that is not prerendered answers 503 until Vitrant answers. Menus and settings that cannot be read give no menu and the defaults. During the outage the log names the outage once, and it does not warn about the menus and the settings of each page.

Each request reads in its own scope: the request handler and the server render of the page share one. A read without an answer fails the other reads of that request at once, and the requests of other visitors go on. `VITRANT_READ_DEADLINE_MS` sets the deadline. The Vitrant builder sets `VITRANT_ANGULAR_BUILD=1` while it builds and prerenders, so those reads wait 30 seconds.

To verify delivery: run the built server and read the headers of one page of each mode.

```bash
curl -sI http://localhost:4000/ | grep -i cache-control
curl -sI http://localhost:4000/articles/first | grep -i cache-control
```

## Rules about the visitor

Read this when editors show blocks to some visitors only, or run an experiment.

Editors set audiences and experiments in the admin. The published page then holds a table of rules. Your server decides the page for each request. Your blocks get a normal page: a hidden block is not in it. See [Rules about the visitor](../core/delivery/visitor-rules.md#rules-about-the-visitor).

| Where | What is decided |
| --- | --- |
| A published page or 404 page on the server | Audience and experiment part for this request |
| Client navigation (`/_vitrant/resolve`) | The same, on the server |
| Menus | Audience for this request. No new part is assigned and no cookie is set. |
| Previews | The visitor of "view as", or no audience and the first part |
| A prerender or a static output | No audience and the first part of each experiment |

The undecided page never reaches the browser: not in HTML, not in the transfer state, not in a data answer.

What your project must do:

1. Set `VITRANT_ASSIGNMENT_SECRET` (16 characters or more) on the server. Without it every visitor sees the first part, and the server warns once.
2. Give the server the consent of the visitor, see [Consent for experiments](#consent-for-experiments). Without it no visitor goes into a part and no cookie is set.
3. When your proxy knows the country or the segments of a visitor, set `VITRANT_COUNTRY_HEADER` or `VITRANT_SEGMENTS_HEADER` and `VITRANT_TRUST_PROXY=true`. Your proxy must remove these headers from the request of the visitor.
4. Pass the same options in `server.ts` and `app.config.server.ts`. Keep them in one file.

`VitrantVisitorOptions`:

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `consent` | `(request: Request) => boolean` | `() => false` | Only `true` puts the visitor into a part and sets the cookie `vitrant_assignment` (up to 90 days) |
| `signalMapping` | `Partial<SignalMapping>` of `@vitrant/angular` | See below | Which header or query parameter each signal reads. `null` turns a signal off. |

| Signal | Default source |
| --- | --- |
| `visitorLanguage` | header `accept-language` |
| `deviceClass` | `sec-ch-ua-mobile` and `user-agent` |
| `referrerHost` | header `referer` |
| `campaignSource`, `campaignMedium`, `campaignName` | query `utm_source`, `utm_medium`, `utm_campaign` |
| `visitorCountry`, `segments` | Off. Set by the header variables. |

Pages with rules are never prerendered: the build leaves them out and says so. Every page of a language whose menu has rules is also not prerendered. A page that gets a rule after the build is served as built until the next build. A cache in front must not key such a page by its address alone.

Your block can read the part of an experiment from `context().experiments`, a record of experiment id to part id. `injectVitrantExperiments()` gives the same for the page, for your analytics. The adapter sends nothing to any analytics tool.

To verify: set the secret, publish a page with an experiment, and load it in a private window. The page answers `cache-control: private` and sets no `vitrant_assignment` cookie. Choose yes in the banner and load the page again: the cookie is set.

### Consent for experiments

A visitor goes into a part only with consent, and the default is no. `ng add` writes `visitorOptions` as `{}`, so no visitor goes into a part until you do these four steps. Set `VITRANT_ASSIGNMENT_CONSENT_COOKIE` when the site asks visitors for consent before it puts them into a part of an experiment. The cookie banner shows only then. Ask the user for the look and the words of the banner, or for the consent tool that the site has. The cookie `site_consent` with the value `yes` is an example.

1. The store. Save the module of [core/delivery/visitor-rules.md](../core/delivery/visitor-rules.md#consent) as `src/app/vitrant/consent-cookie.ts`, and import `createSessionConsent` and `VitrantConsentHook` from `@vitrant/angular` in place of `@vitrant/core`.
2. The banner. It shows only when `VITRANT_ASSIGNMENT_CONSENT_COOKIE` is set where the page renders: at the build for a prerendered page, and at the start of the server for every other page. The adapter does not read this variable. It is the switch of your project, so a site without experiments shows no banner. The server hands its answer to the browser in the transfer state. Save as `src/app/vitrant/consent-banner.ts`:

```ts file=src/app/vitrant/consent-banner.ts
import { type EnvironmentProviders, inject, makeStateKey, provideEnvironmentInitializer, type StateKey, TransferState } from '@angular/core'

const CONSENT_BANNER: StateKey<boolean> = makeStateKey<boolean>('consent-banner')

/**
 * Tells the browser whether the site asks for consent: only when `VITRANT_ASSIGNMENT_CONSENT_COOKIE` is set where the
 * page renders. Give it in the config of the server.
 */
export function provideConsentBanner(env: Readonly<Record<string, string | undefined>>): EnvironmentProviders {
  return provideEnvironmentInitializer(() => {
    inject(TransferState).set(CONSENT_BANNER, env['VITRANT_ASSIGNMENT_CONSENT_COOKIE'] !== undefined)
  })
}

/**
 * Reads whether the site asks for consent, as the server rendered the page. A page without that answer does not ask.
 */
export function injectAsksForConsent(): boolean {
  return inject(TransferState).get(CONSENT_BANNER, false)
}
```

   Add `provideConsentBanner(process.env)` to the providers of `app.config.server.ts`, see [The application providers](setup.md#the-application-providers). The sample has no look. Two rules of the banner are not look: give the host element `app-cookie-banner` `display: block`, `position: sticky` and `inset-block-end: 0`, with `display: flex`, `flex-direction: column` and `min-block-size: 100dvh` on `app-root` and `margin-block-start: auto` on the banner, so it stays at the bottom of the window, also on a short page, and leaves room at the end of the page, and give both answers the same weight. A sticky banner can cover the control that has the focus, so the sample keeps the height of the banner in `--cookie-banner-height` on `html` while it shows. Give `:root` the rule `scroll-padding-block-end: calc(var(--cookie-banner-height, -0.5rem) + 0.5rem)`. The 0.5rem keeps the focus ring of the control clear of the banner, and without a banner the sum is 0. The padding applies to the two answers of the banner too, so give them `scroll-margin-block-end: calc(-0.5rem - var(--cookie-banner-height, 0px))`. Without this rule, a focus on an answer scrolls the page. The question names everything that a yes allows: the other version of an offer and the embeds. After an answer the focus moves to `main`. Save as `src/app/components/cookie-banner.ts`:

```ts file=src/app/components/cookie-banner.ts
import {
  afterNextRender,
  Component,
  DestroyRef,
  type ElementRef,
  effect,
  type InputSignal,
  inject,
  input,
  type Signal,
  signal,
  viewChild,
  type WritableSignal,
} from '@angular/core'
import { injectAsksForConsent } from '../vitrant/consent-banner.ts'
import { asksForConsent, storeConsent } from '../vitrant/consent-cookie.ts'

@Component({
  selector: 'app-cookie-banner',
  template: `
    @if (shown()) {
      <aside #banner [attr.aria-label]="label()">
        <p>{{ question() }}</p>
        <button type="button" (click)="answer(true)">{{ yes() }}</button>
        <button type="button" (click)="answer(false)">{{ no() }}</button>
      </aside>
    }
  `,
})
export class CookieBanner {
  readonly label: InputSignal<string> = input.required<string>()
  readonly question: InputSignal<string> = input.required<string>()
  readonly yes: InputSignal<string> = input.required<string>()
  readonly no: InputSignal<string> = input.required<string>()
  protected readonly shown: WritableSignal<boolean> = signal(false)
  private readonly banner: Signal<ElementRef<HTMLElement> | undefined> = viewChild<ElementRef<HTMLElement>>('banner')
  private readonly asked = injectAsksForConsent()
  private observer: ResizeObserver | undefined

  constructor() {
    afterNextRender(() => this.shown.set(this.asked && asksForConsent()))
    effect(() => {
      const element = this.banner()?.nativeElement
      if (element) {
        this.reserveRoom(element)
      } else {
        this.releaseRoom()
      }
    })
    inject(DestroyRef).onDestroy(() => this.releaseRoom())
  }

  /**
   * Keeps the height of the banner in `--cookie-banner-height` of the page, so the page scrolls a focused control above the banner.
   */
  private reserveRoom(element: HTMLElement): void {
    this.releaseRoom()
    const measure = (): void =>
      document.documentElement.style.setProperty('--cookie-banner-height', `${element.getBoundingClientRect().height}px`)
    measure()
    this.observer = new ResizeObserver(measure)
    this.observer.observe(element)
  }

  /**
   * Stops the measure and removes `--cookie-banner-height` from the page.
   */
  private releaseRoom(): void {
    if (!this.observer) {
      return
    }
    this.observer.disconnect()
    this.observer = undefined
    document.documentElement.style.removeProperty('--cookie-banner-height')
  }

  /**
   * Stores the answer of the visitor, closes the banner, and moves the focus to the content without a scroll.
   */
  protected answer(given: boolean): void {
    storeConsent(given)
    this.shown.set(false)
    document.getElementById('main')?.focus({ preventScroll: true })
  }
}
```

   Add `CookieBanner` to the `imports` of `App`, and write it after `<router-outlet />`. `App` reads the words from `SiteCopy` of [The layout](page.md#the-layout) in the language of the page, so the banner of a German page asks in German. Add `cookieLabel`, `cookieQuestion`, `cookieYes` and `cookieNo` to `SiteCopy`. The words are examples: write them in your own words. File `src/app/app.ts`:

```ts file=src/app/app.ts
import { Component, computed, type Signal } from '@angular/core'
import { RouterOutlet } from '@angular/router'
import { CookieBanner } from './components/cookie-banner.ts'
import { injectPageLocale } from './components/page-locale.ts'
import { injectDefaultLanguage } from './copy/default-language.ts'
import { type SiteCopy, siteCopy } from './copy/site-copy.ts'

@Component({
  imports: [RouterOutlet, CookieBanner],
  selector: 'app-root',
  templateUrl: './app.html',
})
export class App {
  private readonly locale: Signal<string> = injectPageLocale()
  private readonly defaultLanguage = injectDefaultLanguage()
  protected readonly copy: Signal<SiteCopy> = computed(() => siteCopy(this.locale(), this.defaultLanguage))
}
```

   File `src/app/app.html`:

```html file=src/app/app.html
<router-outlet />
<app-cookie-banner
  [label]="copy().cookieLabel"
  [question]="copy().cookieQuestion"
  [yes]="copy().cookieYes"
  [no]="copy().cookieNo"
/>
```

3. The server. File `src/app/vitrant/visitor-options.ts`:

```ts file=src/app/vitrant/visitor-options.ts
import type { VitrantVisitorOptions } from '@vitrant/angular/server'
import { hasConsent } from './consent-cookie.ts'

export const visitorOptions: VitrantVisitorOptions = {
  consent: (request) => hasConsent(request.headers.get('cookie') ?? ''),
}
```

4. The embeds. In `src/app/components/consent.ts` of [Embeds](render.md#embeds), let `provideSiteConsent()` return `provideVitrantConsent(createLinkedConsent())`, with `createLinkedConsent` from `../vitrant/consent-cookie.ts`. Without this, each embed still asks on its own.

A server that has `VITRANT_ASSIGNMENT_SECRET` and no `consent` function warns once at start.

## Several sites

Read this when one deployment must serve every site of a Vitrant install.

By default a deployment serves one site (`siteId`). With the mode `by-address`, one server answers every site by the address in its site record. Choose it at build:

```bash
VITRANT_SITES=by-address ng build
NG_ALLOWED_HOSTS=www.example.com,www.example.org \
  VITRANT_API_URL=https://vitrant-api.example.internal \
  VITRANT_SITES=by-address \
  node dist/my-site/server/server.mjs
```

| Rule | Reason |
| --- | --- |
| Always use the output mode `server` with base href `/`. | Each site has its own prefix from its record. A static output serves one site. |
| Always use the `server.ts` that runs the site step, and `provideVitrantSiteServer()`. | A render without its site stops with an error. |
| Always list every host of every site in `NG_ALLOWED_HOSTS`, as bare host names. | Angular refuses a page for another host with 400. See [Allowed hosts](ship.md#allowed-hosts). |
| Never list `x-forwarded-prefix` in `NG_TRUST_PROXY_HEADERS`. | The prefix comes from the site records. |

Every host that reaches the server needs an entry, also for one site on two domains: the second domain, the address with and without `www`, and a staging subdomain. The build then needs no site, no API address, and no secret: the server reads them when it starts. No page is prerendered. The manifest says that `prerendered` is served as `server-rendered`.

The [server sample](setup.md#the-server-file) shows the order in `server.ts`:

1. `webRequestOf()` builds the request.
2. `sites.step(request)` finds the site. It returns `answer` (send it), `free` (a path of the sample sets: pass it on), or `site` (store the site and set `req.url` to `step.address`).
3. Static files.
4. `siteHandler(request, site)` for a site. It renders with `angularApp.handle(request, context)`.

Use the request that the step returns, when it returns one: it read the body of a webhook.

The configuration of the server side:

```ts
server.settings.sites === undefined ? provideVitrantServer(server) : provideVitrantSiteServer(server)
```

| Setting | Source in the mode |
| --- | --- |
| Site id, prefix, origin, country | The address index of Vitrant |
| Languages, countries, 404 path, delivery rules, search | The description of each site |
| `apiUrl`, asset base, admin origins, webhook secret, proxy trust, manifest, blocks | The deployment, the same for all sites |

`VITRANT_SITE_OVERRIDES` maps a host that is not in a record, such as a staging host: `{"staging.example.com":"my-site"}` or `{"staging.example.com":{"siteId":"my-site","country":"at"}}`.

The webhook of a site can call an internal address, such as `http://site:4000/_vitrant/revalidate`. Use the root path, not the prefix of a site. The server reads one `VITRANT_WEBHOOK_SECRET`, and the admin makes a different secret for each webhook. So today only the calls of one webhook pass, and the calls of the others answer 401. This is a limit of the product. See [core/delivery/several-sites.md](../core/delivery/several-sites.md#one-webhook-secret-for-several-sites). The server reads the site from the signed body. An unknown site answers 404 `The call names no site this deployment serves.` The `purge` hook of `createVitrantSiteHandler()` gets a second argument `{ siteId, prefix, origin? }` and can be called once for each address of the site. Its paths already start with the prefix of the site, so never add it.

Sample sets: a path below `/_vitrant/samples/` belongs to no site. The step returns `free`. A project that serves sample content mounts its own route after the step. See [Several sites](../core/delivery/several-sites.md#several-sites).

To verify: request the same path with two `Host` headers and compare.

```bash
curl -s -H 'Host: www.example.com' http://localhost:4000/ | grep '<title>'
curl -s -H 'Host: www.example.org' http://localhost:4000/ | grep '<title>'
```
