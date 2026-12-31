# Angular: the page and the edit frame

This file is one of the topic files of the Angular docs. Read [setup.md](setup.md) first. [llms.txt](../llms.txt) says when to read each file.

## Contents

- [The page and the edit frame](#the-page-and-the-edit-frame)

## The page and the edit frame

Read this when you write the page component, the layout, the error pages, or the edit frame.

### The page state

The resolver of a route reads the content, sets the page state, and then your component draws. Read the state with `injectVitrantPage()`. It is a signal of `VitrantPageState`.

| Field | Type | Meaning |
| --- | --- | --- |
| `status` | `'page'` or `'not-found'` | `not-found`: the snapshot is the 404 entry of the language |
| `snapshot` | Snapshot of the entry | The input of `*vitrantSnapshotView`. `snapshot.locale`, `snapshot.path`, `snapshot.properties`, `snapshot.root`, `snapshot.headings` |
| `renderMode` | `'production'`, `'preview'`, or `'edit'` | `preview`: the page shows a draft |
| `framed` | boolean | The page is inside the frame of the admin |
| `sitePreview` | boolean | The page is a page of the site preview of a launch |
| `launch` | `{ name, changes }` or absent | The launch of a site preview |
| `viewedAs` | string or absent | The label of the visitor that a preview shows the page for |
| `leaveAddress` | string or absent | Where leaving the preview goes |
| `draftIssues` | list of `{ code?, message? }` | Why a draft could not render. The page then shows the published version. |
| `head` | `VitrantHead` | Title, language, meta, links, and structured data |
| `assetBaseUrl` | string | Where images of this page load from |
| `languageVersions` | list of `{ locale, href }` | The page in the other languages |
| `countryVersions` | list of `{ country, locale, href }` | The page for the other countries |

`injectVitrantPage()` throws on a page that has no state: the not-found component and the preview-ended component. There, use `inject(VITRANT_PAGE_STATE)`, which is a signal of the state or `undefined`.

### The page component

The page component must do three things: draw the snapshot, write the head, and give the blocks the route. This is a complete page.

```ts file=src/app/vitrant/entry-page.ts
import { Component, computed, effect, inject, type Signal } from '@angular/core'
import { toSignal } from '@angular/core/rxjs-interop'
import { ActivatedRoute } from '@angular/router'
import { injectVitrantExperiments, injectVitrantPage, VitrantHeadService, VitrantSnapshotView } from '@vitrant/angular'
import { map } from 'rxjs'
import { SITE_SEARCH_QUERY } from '../blocks/lib/site-search.ts'
import { injectCurrentRoute } from '../components/current-route.ts'
import { SiteLayout } from '../components/site-layout.ts'

/**
 * The page of the site: the layout around the blocks of the entry. It writes the head of the page, names the parts of the experiments the
 * visitor sees, and hands the search words of the address to the search block.
 */
@Component({
  selector: 'app-entry-page',
  imports: [VitrantSnapshotView, SiteLayout],
  template: `
    <app-site-layout [attr.data-vitrant-versions]="versions()">
      <ng-container *vitrantSnapshotView="page().snapshot; renderMode: page().renderMode; route: route()" />
    </app-site-layout>
  `,
})
export class EntryPage {
  protected readonly page = injectVitrantPage()
  protected readonly route = injectCurrentRoute()
  private readonly experiments = injectVitrantExperiments()
  protected readonly versions: Signal<string | null> = computed(() => {
    const pairs = Object.entries(this.experiments()).map(([id, arm]) => `${id}=${arm}`)
    return pairs.length === 0 ? null : pairs.join(' ')
  })

  constructor() {
    const head = inject(VitrantHeadService)
    effect(() => head.apply(this.page().head))
    const query = inject(SITE_SEARCH_QUERY)
    const words: Signal<string> = toSignal(inject(ActivatedRoute).queryParamMap.pipe(map((params) => params.get('q')?.trim() ?? '')), {
      initialValue: inject(ActivatedRoute).snapshot.queryParamMap.get('q')?.trim() ?? '',
    })
    effect(() => query.set(words()))
  }
}
```

- `*vitrantSnapshotView="snapshot; renderMode: mode; route: route"` draws the whole tree of the entry. It adds no element.
- `renderMode` defaults to `production`. Always pass the render mode of the page state, or a preview looks like the live page to your blocks.
- `route` is the address of the visitor. Blocks read it as `context.route` to mark the current link and to build anchors.
- `VitrantHeadService.apply(head)` writes the head on the server and in the browser. Call it in an `effect`, so a client navigation updates it.
- `SITE_SEARCH_QUERY` and `injectCurrentRoute()` are helpers of your project. See [Search](site.md#search) and the next sample.

The address of the page comes from the router. The handler renders a 404 page at an internal route with the asked address in the query, so a helper must read that.

```ts file=src/app/components/current-route.ts
import { inject, type Signal } from '@angular/core'
import { toSignal } from '@angular/core/rxjs-interop'
import { NavigationEnd, Router } from '@angular/router'
import { filter, map } from 'rxjs'

const BEFORE_QUERY = /[?#].*$/s

/**
 * Cuts the query and the fragment off an address of the router, which leaves the address of the page as a visitor wrote it.
 */
export function pathOf(url: string): string {
  return url.replace(BEFORE_QUERY, '')
}

/**
 * Reads the address the visitor asked for. The handler renders a 404 page at an internal route and names the address in its query,
 * so that address wins over the route. Every other URL gives its path.
 */
export function visitorAddressOf(url: string): string {
  const match = /^\/_vitrant\/not-found\/[^/?#]+\?(?:[^#]*&)?address=([^&#]*)/.exec(url)
  const asked = match?.[1] === undefined ? undefined : safeDecode(match[1])
  return asked?.startsWith('/') && !asked.startsWith('//') ? pathOf(asked) : pathOf(url)
}

function safeDecode(text: string): string | undefined {
  try {
    return decodeURIComponent(text)
  } catch {
    return undefined
  }
}

/**
 * Returns the address of the page in the router, without query and fragment, as a signal that follows every navigation.
 */
export function injectCurrentRoute(): Signal<string> {
  const router = inject(Router)
  return toSignal(
    router.events.pipe(
      filter((event) => event instanceof NavigationEnd),
      map(() => visitorAddressOf(router.url)),
    ),
    { initialValue: visitorAddressOf(router.url) },
  )
}
```

An error page has no page state, so its language comes from the address. `routeLocaleOf()` of `@vitrant/angular` reads it with the public settings.

```ts file=src/app/components/page-locale.ts
import { computed, inject, type Signal } from '@angular/core'
import { routeLocaleOf, VITRANT_PAGE_STATE } from '@vitrant/angular'
import { injectVitrantConfig } from '@vitrant/angular/router'
import { injectCurrentRoute } from './current-route.ts'

/**
 * Returns the language the page speaks as a signal: the language it is told, else the language of the page, else the one the address names.
 * An error page has no page, so the address decides, also below the prefix of the site preview.
 */
export function injectPageLocale(language?: Signal<string>): Signal<string> {
  const config = injectVitrantConfig()
  const page = inject(VITRANT_PAGE_STATE)
  const route = injectCurrentRoute()
  return computed(() => (language?.() ?? '') || page()?.snapshot.locale || routeLocaleOf(config, { path: route(), query: {} }))
}
```

The address of the home page of a language comes from `sitePathUrl()`. On a page of the site preview it needs the prefix of the preview.

```ts file=src/app/components/home-address.ts
import { sitePathUrl, sitePreviewAddress } from '@vitrant/angular'

export interface HomeAddressInput {
  readonly config: Parameters<typeof sitePathUrl>[0]
  readonly language: string
  readonly sitePreview: boolean
}

/**
 * Writes the address of the home page of a language, below the prefix of the site preview when the page is a page of it.
 */
export function homeAddressOf(input: HomeAddressInput): string {
  const address = sitePathUrl(input.config, input.language, '/')
  return input.sitePreview ? sitePreviewAddress(address) : address
}
```

### The layout

The layout is your component. This sample has the skip link, the preview notice, the header with the primary menu, the main region, and the footer. The edit frame reuses it.

The name, the logo, the footer line, and the contact link come from the [site settings](templates.md#site-settings). Never write them into your code. Without a name, the header shows the words of the home link.

**Example only.** The keys `primary` and `footer`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

File `src/app/components/site-layout.ts`:

```ts file=src/app/components/site-layout.ts
import { Location, NgTemplateOutlet } from '@angular/common'
import {
  Component,
  computed,
  ElementRef,
  type InputSignal,
  inject,
  input,
  type Signal,
  signal,
  type TemplateRef,
  type WritableSignal,
} from '@angular/core'
import { hasText, VITRANT_PAGE_STATE, VitrantSnapshotView } from '@vitrant/angular'
import {
  injectVitrantConfig,
  injectVitrantMenus,
  injectVitrantSettings,
  type NotFoundPlace,
  vitrantSettingsAssetUrl,
  vitrantSettingsLink,
} from '@vitrant/angular/router'
import { SiteLink } from '../blocks/lib/site-link.ts'
import { injectDefaultLanguage } from '../copy/default-language.ts'
import { siteCopy } from '../copy/site-copy.ts'
import { injectCurrentRoute } from './current-route.ts'
import { homeAddressOf } from './home-address.ts'
import { injectPageLocale } from './page-locale.ts'
import { PreviewNotice } from './preview-notice.ts'
import type { Region } from './regions.ts'
import { siteNameOf } from './site-name.ts'

/**
 * The frame of every page of the site: the skip link, the preview notice, the header with the primary menu, the main region, and the
 * footer with the footer menu. The edit frame passes the edited page's address and a template for the menu an editor edits.
 */
@Component({
  selector: 'app-site-layout',
  imports: [VitrantSnapshotView, NgTemplateOutlet, PreviewNotice, SiteLink],
  host: { '(keydown.escape)': 'escape($event)' },
  template: `
    <a class="site-skip" [href]="skipAddress()">{{ copy().skipLink }}</a>
    <app-preview-notice [place]="place()" [language]="locale()" />
    <header class="site-header">
      <div class="site-bar">
        <app-site-link class="site-brand" [href]="homeAddress()">
          @if (logo(); as source) {
            <img [src]="source" [alt]="brand()" />
          } @else {
            {{ brand() }}
          }
        </app-site-link>
        @if (hasHeaderMenu()) {
          <button
            #toggle
            class="site-menu-toggle"
            type="button"
            aria-controls="site-navigation"
            [attr.aria-expanded]="open()"
            (click)="open.set(!open())"
          >
            {{ copy().menuButton }}
          </button>
        }
      </div>
      @if (hasHeaderMenu()) {
        <nav
          id="site-navigation"
          class="site-nav"
          [class.site-nav--open]="open()"
          [attr.aria-label]="copy().mainNavigation"
          (click)="followed($event)"
        >
          @if (edited() === 'header' && editTemplate(); as template) {
            <ng-container *ngTemplateOutlet="template" />
          } @else if (menus()['primary']; as menu) {
            <ng-container *vitrantSnapshotView="menu; route: menuRoute()" />
          }
        </nav>
      }
    </header>
    <main id="main" class="site-main" tabindex="-1">
      @if (edited() === 'main' && editTemplate(); as template) {
        <ng-container *ngTemplateOutlet="template" />
      } @else {
        <ng-content />
      }
    </main>
    <footer class="site-footer">
      @if (hasFooterMenu()) {
        <nav class="site-footer-nav" [attr.aria-label]="copy().footerNavigation">
          @if (edited() === 'footer' && editTemplate(); as template) {
            <ng-container *ngTemplateOutlet="template" />
          } @else if (menus()['footer']; as menu) {
            <ng-container *vitrantSnapshotView="menu; route: menuRoute()" />
          }
        </nav>
      }
      @if (contact(); as link) {
        <app-site-link [href]="link.href" [external]="link.external" [rel]="link.rel">{{ contactLabel() }}</app-site-link>
      }
      @if (footerNote(); as note) {
        <p class="site-footer-line">{{ note }}</p>
      }
    </footer>
  `,
})
export class SiteLayout {
  readonly language: InputSignal<string> = input('')
  readonly current: InputSignal<string> = input('')
  readonly address: InputSignal<string> = input('')
  readonly withMenus: InputSignal<boolean> = input(true)
  readonly place: InputSignal<NotFoundPlace | undefined> = input<NotFoundPlace | undefined>(undefined)
  readonly edited: InputSignal<Region | undefined> = input<Region | undefined>(undefined)
  readonly editTemplate: InputSignal<TemplateRef<unknown> | undefined> = input<TemplateRef<unknown> | undefined>(undefined)

  protected readonly open: WritableSignal<boolean> = signal(false)

  private readonly config = injectVitrantConfig()
  private readonly page = inject(VITRANT_PAGE_STATE)
  private readonly location = inject(Location)
  private readonly host = inject<ElementRef<HTMLElement>>(ElementRef)

  protected readonly locale: Signal<string> = injectPageLocale(this.language)
  private readonly defaultLanguage = injectDefaultLanguage()
  protected readonly copy = computed(() => siteCopy(this.locale(), this.defaultLanguage))
  protected readonly menus = injectVitrantMenus(this.locale)
  private readonly settings = injectVitrantSettings(this.locale)
  protected readonly brand: Signal<string> = computed(() => siteNameOf(this.settings()) || this.copy().homeLink)
  protected readonly logo: Signal<string | undefined> = computed(() => vitrantSettingsAssetUrl(this.settings(), this.settings()['logo']))
  protected readonly footerNote: Signal<string> = computed(() => textOf(this.settings()['footerNote']))
  protected readonly contactLabel: Signal<string> = computed(() => textOf(this.settings()['contactLabel']))
  protected readonly contact = computed(() =>
    this.contactLabel() === '' ? undefined : vitrantSettingsLink(this.settings(), this.settings()['contact']),
  )
  protected readonly route: Signal<string> = injectCurrentRoute()
  protected readonly menuRoute: Signal<string> = computed(() => this.address() || this.route())
  protected readonly skipAddress: Signal<string> = computed(
    () => `${this.location.prepareExternalUrl(this.current() || this.route())}#main`,
  )
  protected readonly homeAddress: Signal<string> = computed(() =>
    homeAddressOf({
      config: this.config,
      language: this.locale(),
      sitePreview: this.page()?.sitePreview === true || this.place() === 'site-preview',
    }),
  )
  protected readonly hasHeaderMenu: Signal<boolean> = computed(
    () => this.edited() === 'header' || (this.withMenus() && hasItems(this.menus()['primary'])),
  )
  protected readonly hasFooterMenu: Signal<boolean> = computed(
    () => this.edited() === 'footer' || (this.withMenus() && hasItems(this.menus()['footer'])),
  )

  protected escape(event: Event): void {
    const target = event.target
    if (this.open() && target instanceof Element && target.closest('[appmenupanel]') === null) {
      this.open.set(false)
      this.host.nativeElement.querySelector<HTMLElement>('.site-menu-toggle')?.focus()
    }
  }

  protected followed(event: Event): void {
    if (event.target instanceof Element && event.target.closest('a') !== null) {
      this.open.set(false)
    }
  }
}

function textOf(value: unknown): string {
  return hasText(value) ? value : ''
}

function hasItems(menu: { readonly root: readonly unknown[] } | undefined): boolean {
  return menu !== undefined && menu.root.length > 0
}
```

File `src/app/components/site-name.ts`:

```ts file=src/app/components/site-name.ts
import { hasText } from '@vitrant/angular'

export function siteNameOf(settings: Readonly<Record<string, unknown>>): string {
  const name = settings['siteName']
  return hasText(name) ? name : ''
}
```

The words of the sample layout and error pages come from `siteCopy(locale, defaultLocale)`, a plain module of your project. These word modules are the only place where your project lists languages. English (`en`) and German (`de`) are examples: write one object for each language of the site, as the site settings list them. A language without an object reads the words of the default language of the site.

File `src/app/copy/default-language.ts`:

```ts file=src/app/copy/default-language.ts
import { languageOf } from '@vitrant/angular'
import { injectVitrantConfig } from '@vitrant/angular/router'

/**
 * Reads the default language of the site of this render. Call it in a constructor or a field, never in a module, because
 * one server can render several sites at once. A component outside a page of the site reads none.
 */
export function injectDefaultLanguage(): string {
  try {
    return languageOf(injectVitrantConfig().defaultLocale)
  } catch {
    return ''
  }
}

/**
 * Picks the words of the language of the locale, else the words of the default language, else the last words.
 */
export function copyOf<Copy>(entries: Readonly<Record<string, Copy>>, locale: string, defaultLocale: string, last: Copy): Copy {
  const entryOf = (language: string): Copy | undefined => (Object.hasOwn(entries, language) ? entries[language] : undefined)
  return entryOf(languageOf(locale)) ?? entryOf(languageOf(defaultLocale)) ?? last
}
```

Each component that writes words reads the default language in a field, and passes it with the language of the page:

```ts
private readonly defaultLanguage = injectDefaultLanguage()
protected readonly copy = computed(() => siteCopy(this.locale(), this.defaultLanguage))
```

Never keep the default language in a module. In the mode `by-address`, one process renders many sites at the same time, so a value in a module can give a visitor the words of another site.

File `src/app/copy/site-copy.ts`. The gap holds the same words in the second language:

```ts file=src/app/copy/site-copy.ts
import { copyOf } from './default-language.ts'

export interface SiteCopy {
  readonly skipLink: string
  readonly menuButton: string
  readonly mainNavigation: string
  readonly footerNavigation: string
  readonly homeLink: string
  readonly searchLink: string
  readonly notFoundTitle: string
  readonly notFoundText: (address: string) => string
  readonly notFoundHint: string
  readonly unavailableTitle: string
  readonly unavailableText: string
  readonly tryAgain: string
  readonly launchClosedTitle: string
  readonly launchClosedText: string
  readonly previewEndedTitle: string
  readonly previewEndedText: string
  readonly leavePreview: string
  readonly openLiveSite: string
  readonly noticeLabel: string
  readonly noticeDraft: string
  readonly noticeLaunch: (launch: string) => string
  readonly noticeChanges: string
  readonly noticeUnchanged: string
  readonly noticeFreed: string
  readonly noticeNoPage: string
  readonly noticeViewedAs: (visitor: string) => string
  readonly unnamedLaunch: string
  readonly draftProblems: string
  readonly cookieLabel: string
  readonly cookieQuestion: string
  readonly cookieYes: string
  readonly cookieNo: string
}

const ENGLISH: SiteCopy = {
  skipLink: 'Skip to the content',
  menuButton: 'Menu',
  mainNavigation: 'Main',
  footerNavigation: 'Footer',
  homeLink: 'Go to the home page',
  searchLink: 'Search the site',
  notFoundTitle: 'Page not found',
  notFoundText: (address) => `Nothing is published at ${address}.`,
  notFoundHint: 'The address may have changed.',
  unavailableTitle: 'This page is not available now',
  unavailableText: 'The site could not read its content. Try again in a minute.',
  tryAgain: 'Try again',
  launchClosedTitle: 'This preview is over',
  launchClosedText: 'The launch went live or was cancelled, so its preview closed. Open the live site to see the pages.',
  previewEndedTitle: 'This preview link does not work now',
  previewEndedText:
    'The link ended, was withdrawn, or the person who shared it is no longer active. Ask that person for a new link, or open the live site.',
  leavePreview: 'Leave the preview',
  openLiveSite: 'Open the live site',
  noticeLabel: 'Preview',
  noticeDraft: 'You see a draft. Visitors see the published page.',
  noticeLaunch: (launch) => `Preview of ${launch}.`,
  noticeChanges: 'This page changes with the launch.',
  noticeUnchanged: 'The launch does not change this page.',
  noticeFreed: 'The launch changes what this address shows.',
  noticeNoPage: 'No page is at this address.',
  noticeViewedAs: (visitor) => `Viewed as: ${visitor}`,
  unnamedLaunch: 'a launch',
  draftProblems: 'The draft has a problem.',
  cookieLabel: 'Cookies',
  cookieQuestion:
    'This site needs a cookie to show you another version of an offer and to load embedded content, such as videos and maps. Do you allow it?',
  cookieYes: 'Allow',
  cookieNo: 'Refuse',
}

// ... the German words of the layout

const COPY: Readonly<Record<string, SiteCopy>> = { en: ENGLISH, de: GERMAN }

/**
 * Returns the words the layout and the error pages of the site write, by the language of the locale. A language without words reads the default language.
 */
export function siteCopy(locale: string, defaultLocale = ''): SiteCopy {
  return copyOf(COPY, locale, defaultLocale, ENGLISH)
}
```

`ENGLISH` as the last argument only keeps the types complete. Write words for the default language of the site, so visitors never get it.

### Links of your site

The adapter has no link component. Decide the kind of link in one component of your own.

| Case | Draw | Reason |
| --- | --- | --- |
| A live page links to a page of this site | `routerLink` | Client navigation. The router asks the server for redirects. |
| A page in a preview, in the site preview, on the edit page, or in a frame | Plain `<a href>` | A draft renders only for a document request with the preview cookie. |
| Another origin, `mailto:`, `tel:` | Plain `<a href>` | The router does not navigate there. |
| A path of the site that ends with `/` | Plain `<a href>` | The router drops the slash, so the server could not redirect it. |
| Any plain anchor to a path of this site | Add the base path with `Location.prepareExternalUrl()`, and the preview prefix with `injectVitrantAddress()` | The browser does not add either. |

```ts file=src/app/blocks/lib/site-link.ts
import { Location, NgTemplateOutlet } from '@angular/common'
import { Component, computed, type InputSignal, inject, input, type Signal, ViewEncapsulation } from '@angular/core'
import { Router, RouterLink } from '@angular/router'
import { VITRANT_BLOCK_CONTEXT, VITRANT_PAGE_STATE } from '@vitrant/angular'
import { injectVitrantAddress, injectVitrantConfig } from '@vitrant/angular/router'

export interface AddressParts {
  readonly path: string
  readonly query: Readonly<Record<string, string>>
  readonly fragment: string | undefined
}

export const LINK_VARIANTS = ['plain', 'button', 'tile'] as const
export type LinkVariant = (typeof LINK_VARIANTS)[number]

const PARSE_BASE = 'http://site.invalid'
const TOOL_PREFIX = '/_vitrant/'

/**
 * Splits an address of the site into the path, the query, and the fragment, which is what the router link takes.
 */
export function addressParts(address: string): AddressParts {
  const parsed = new URL(address, PARSE_BASE)
  return {
    path: parsed.pathname,
    query: Object.fromEntries(parsed.searchParams),
    fragment: parsed.hash.length > 1 ? parsed.hash.slice(1) : undefined,
  }
}

/**
 * Decides how a link opens. A live page of this site links with the router. A preview, the edit page, a page of the site preview,
 * an address of another origin, and an address that is no path of this site link with a plain anchor.
 */
export function opensWithRouter(input: { readonly href: string; readonly external: boolean; readonly live: boolean }): boolean {
  return input.live && !input.external && input.href.startsWith('/') && !input.href.startsWith('//') && !endsWithSlash(input.href)
}

/**
 * Cuts the base path off an address that carries it. An address that does not carry it stays as it is.
 */
export function withoutBase(href: string, base: string): string {
  const prefix = base.replace(/\/+$/, '')
  if (
    prefix === '' ||
    !(href === prefix || href.startsWith(`${prefix}/`) || href.startsWith(`${prefix}?`) || href.startsWith(`${prefix}#`))
  ) {
    return href
  }
  const rest = href.slice(prefix.length)
  return rest.startsWith('/') ? rest : `/${rest}`
}

/**
 * Returns true for an address of a page below the root that ends with a slash. The router writes such an address without the slash, so
 * the link stays a plain anchor and the server decides what the slash means.
 */
function endsWithSlash(href: string): boolean {
  const path = href.split(/[?#]/)[0] ?? ''
  return path.length > 1 && path.endsWith('/')
}

/**
 * Returns the function that writes an address of the site as the page links it: below the prefix on a page of the site preview.
 */
export function injectSiteAddress(): (address: string) => string {
  return injectVitrantAddress()
}

@Component({
  selector: 'app-site-link',
  imports: [RouterLink, NgTemplateOutlet],
  encapsulation: ViewEncapsulation.None,
  template: `
    <ng-template #label><ng-content /></ng-template>
    @if (viaRouter()) {
      <a
        [class]="classes()"
        [routerLink]="parts().path"
        [queryParams]="parts().query"
        [fragment]="parts().fragment"
        [attr.aria-current]="current() ? 'page' : null"
      >
        <ng-container [ngTemplateOutlet]="label" />
      </a>
    } @else {
      <a [class]="classes()" [href]="written()" [attr.rel]="relText()" [attr.aria-current]="current() ? 'page' : null">
        <ng-container [ngTemplateOutlet]="label" />
      </a>
    }
  `,
  // ... the styles of the site link
})
export class SiteLink {
  readonly href: InputSignal<string> = input.required<string>()
  readonly external: InputSignal<boolean> = input<boolean>(false)
  readonly rel: InputSignal<readonly string[] | undefined> = input<readonly string[] | undefined>(undefined)
  readonly current: InputSignal<boolean> = input<boolean>(false)
  readonly variant: InputSignal<LinkVariant> = input<LinkVariant>('plain')
  readonly includesBase: InputSignal<boolean> = input<boolean>(false)

  private readonly address = injectSiteAddress()
  private readonly page = inject(VITRANT_PAGE_STATE)
  private readonly context = inject(VITRANT_BLOCK_CONTEXT, { optional: true })
  private readonly router = inject(Router)
  private readonly urls = inject(Location)

  protected readonly classes: Signal<string> = computed(() => `site-link site-link--${this.variant()}`)
  protected readonly site: Signal<string> = computed(() =>
    this.includesBase() ? withoutBase(this.href(), this.urls.prepareExternalUrl('')) : this.href(),
  )
  protected readonly parts: Signal<AddressParts> = computed(() => addressParts(this.site()))
  protected readonly written: Signal<string> = computed(() => {
    const href = this.site()
    return this.external() || !href.startsWith('/') || href.startsWith('//') ? href : this.urls.prepareExternalUrl(this.address(href))
  })
  protected readonly relText: Signal<string | null> = computed(() => {
    const rel = this.rel()
    return rel === undefined || rel.length === 0 ? null : rel.join(' ')
  })
  protected readonly viaRouter: Signal<boolean> = computed(() =>
    opensWithRouter({
      href: this.site(),
      external: this.external(),
      live:
        (this.context?.renderMode ?? this.page()?.renderMode) === 'production' &&
        this.page()?.sitePreview !== true &&
        this.page()?.framed !== true &&
        !this.router.url.startsWith(TOOL_PREFIX),
    }),
  )
}

/**
 * Reads the country of the site in an injection context. An application without `provideVitrant()`, as in a block test, has none.
 */
export function injectSiteCountry(): string | undefined {
  try {
    return injectVitrantConfig().siteCountry
  } catch {
    return undefined
  }
}
```

Pass `[includesBase]="true"` for an address that already carries the base path: `hrefOf()` of the search, and the addresses of language and country versions.

When you use `routerLink`, the browser asks `GET /_vitrant/resolve` for the decision of the target. A redirect is followed, a missing page shows the 404 entry, and a published file or another origin loads as a document.

### The not-found page

The `notFound` component draws two cases: a missing page of a site without a 404 entry, and a content source that does not answer (status 503). A site with a 404 entry draws it with your page component, with `status: 'not-found'`.

| Input | Type | Meaning |
| --- | --- | --- |
| `place` | `'answer'`, `'site-preview'`, `'entry-preview'`, or `'twin'` | Where the page is missing |
| `language` | string | The language of the address |
| `address` | string | The address that was asked for |

The adapter sets these inputs for a missing page only. For an unavailable content source and for an ended preview it sets none, so give each input a default. To tell a missing page from an unavailable source, read the route data `vitrant`, a `VitrantRouteResult`, and check `kind === 'unavailable'`.

Always give a way on from a missing page: a link to the home page, and to the search results page when the site has search, see [core/editing.md](../core/editing.md#look-and-layout). A published 404 entry holds the words of the editor, so keep both ways in your header too.

File `src/app/vitrant/not-found.ts`:

```ts file=src/app/vitrant/not-found.ts
import { Location } from '@angular/common'
import { Component, computed, effect, type InputSignal, inject, input, type Signal } from '@angular/core'
import { toSignal } from '@angular/core/rxjs-interop'
import { ActivatedRoute } from '@angular/router'
import { sitePathUrl, sitePreviewAddress, VitrantHeadService } from '@vitrant/angular'
import { injectVitrantConfig, injectVitrantSettings, type NotFoundPlace, type VitrantRouteResult } from '@vitrant/angular/router'
import { map } from 'rxjs'
import { SiteLink } from '../blocks/lib/site-link.ts'
import { injectCurrentRoute } from '../components/current-route.ts'
import { errorHeadOf } from '../components/error-head.ts'
import { homeAddressOf } from '../components/home-address.ts'
import { injectPageLocale } from '../components/page-locale.ts'
import { SiteLayout } from '../components/site-layout.ts'
import { siteNameOf } from '../components/site-name.ts'
import { injectDefaultLanguage } from '../copy/default-language.ts'
import { siteCopy } from '../copy/site-copy.ts'

/**
 * The page of a site without a 404 entry, and the page of a content source that does not answer. The route tells which of the two it is.
 */
@Component({
  selector: 'app-not-found',
  imports: [SiteLayout, SiteLink],
  template: `
    <app-site-layout [language]="locale()" [place]="place()" [current]="asked()">
      <section class="site-message">
        @if (unavailable()) {
          <h1>{{ copy().unavailableTitle }}</h1>
          <p>{{ copy().unavailableText }}</p>
          <a class="site-action" [href]="here()">{{ copy().tryAgain }}</a>
        } @else {
          <h1>{{ copy().notFoundTitle }}</h1>
          <p class="address">{{ copy().notFoundText(address()) }}</p>
          <p>{{ copy().notFoundHint }}</p>
          <app-site-link variant="button" [href]="home()">{{ copy().homeLink }}</app-site-link>
          @if (search(); as results) {
            <app-site-link [href]="results">{{ copy().searchLink }}</app-site-link>
          }
        }
      </section>
    </app-site-layout>
  `,
})
export class NotFound {
  readonly place: InputSignal<NotFoundPlace> = input<NotFoundPlace>('answer')
  readonly language: InputSignal<string> = input('')
  readonly address: InputSignal<string> = input('')

  private readonly config = injectVitrantConfig()
  private readonly location = inject(Location)
  private readonly route = injectCurrentRoute()
  protected readonly locale: Signal<string> = injectPageLocale(this.language)
  private readonly defaultLanguage = injectDefaultLanguage()
  protected readonly copy = computed(() => siteCopy(this.locale(), this.defaultLanguage))
  private readonly settings = injectVitrantSettings(this.locale)
  protected readonly unavailable: Signal<boolean> = toSignal(
    inject(ActivatedRoute).data.pipe(map((data) => (data['vitrant'] as VitrantRouteResult | undefined)?.kind === 'unavailable')),
    { initialValue: false },
  )
  protected readonly asked: Signal<string> = computed(() =>
    this.place() === 'site-preview' && this.address() !== '' ? sitePreviewAddress(this.address()) : this.address(),
  )
  protected readonly here: Signal<string> = computed(() => this.location.prepareExternalUrl(this.route()))
  protected readonly home: Signal<string> = computed(() =>
    homeAddressOf({ config: this.config, language: this.locale(), sitePreview: this.place() === 'site-preview' }),
  )
  protected readonly search: Signal<string | undefined> = computed(() => {
    const { mode, resultsPath } = this.config.search
    if (mode === 'off' || resultsPath === undefined) {
      return undefined
    }
    const address = sitePathUrl(this.config, this.locale(), resultsPath)
    return this.place() === 'site-preview' ? sitePreviewAddress(address) : address
  })

  constructor() {
    const head = inject(VitrantHeadService)
    effect(() => {
      const copy = this.copy()
      head.apply(
        errorHeadOf({
          title: this.unavailable() ? copy.unavailableTitle : copy.notFoundTitle,
          siteName: siteNameOf(this.settings()),
          locale: this.locale(),
        }),
      )
    })
  }
}
```

File `src/app/components/error-head.ts`:

```ts file=src/app/components/error-head.ts
import type { VitrantHead } from '@vitrant/angular'

/**
 * Builds the head of an error page: a title with the name of the site, the language of the page, and a robots entry that keeps the
 * page out of a search index. An empty name leaves the title alone.
 */
export function errorHeadOf(input: { readonly title: string; readonly siteName: string; readonly locale: string }): VitrantHead {
  return {
    title: input.siteName === '' ? input.title : `${input.title} | ${input.siteName}`,
    htmlAttrs: { lang: input.locale },
    meta: [{ name: 'robots', content: 'noindex' }],
    link: [],
    script: [],
  }
}
```

To verify: open an address that does not exist. The status is 404. Then stop the Vitrant API, wait for `VITRANT_TABLE_TTL_MS`, and open a server-rendered page. The status is 503 and your unavailable text shows.

### The edit frame

The admin edits a page in a frame on `/_vitrant/edit`. The page renders in the browser only. Your edit frame draws the edited entry inside your layout, so that the editor sees the real design.

```ts file=src/app/vitrant/edit-frame.ts
import { Component, computed, effect, type Signal, signal, type WritableSignal } from '@angular/core'
import { VitrantEditView } from '@vitrant/angular'
import { injectVitrantEditing } from '@vitrant/angular/router'
import { regionOf } from '../components/regions.ts'
import { SiteLayout } from '../components/site-layout.ts'

/**
 * The frame of the edit page: the layout of the site around the entry the editor opened. A header menu or a footer menu fills its own
 * region, so an editor edits a menu as the header or the footer. Every other entry fills the main region.
 */
@Component({
  selector: 'app-edit-frame',
  imports: [VitrantEditView, SiteLayout],
  template: `
    @if (edit.status(); as status) {
      <p class="site-edit-status" role="status">{{ status }}</p>
    }
    <ng-template #entry>
      @if (edit.session(); as session) {
        @if (edit.site(); as site) {
          <ng-container *vitrantEditView="session; site: site" />
        }
      }
    </ng-template>
    <app-site-layout [language]="locale()" [address]="address()" [edited]="region()" [editTemplate]="entry" />
  `,
})
export class EditFrame {
  protected readonly edit = injectVitrantEditing()
  private readonly properties: WritableSignal<Readonly<Record<string, unknown>>> = signal({})
  protected readonly locale: Signal<string> = computed(() => this.edit.site()?.locale ?? '')
  protected readonly region = computed(() => regionOf(this.properties()))
  protected readonly address: Signal<string> = computed(() => this.edit.site()?.route ?? '')

  constructor() {
    effect((onCleanup) => {
      const session = this.edit.session()
      if (session === undefined) {
        return
      }
      this.properties.set(session.store.state.properties)
      onCleanup(session.store.subscribe((state) => this.properties.set(state.properties)))
    })
  }
}
```

- `injectVitrantEditing()` returns `session`, `site`, and `status` as signals. The session exists only inside a frame, after the first render.
- Draw `status()` while it is not empty. Outside a frame it says `This page is the editing surface. Open it from the admin.`
- `*vitrantEditView="session; site: site"` draws the tree of the session and follows every change of the editor.
- `site().route` is the path of the page. It follows a move or a rename, and the view does not draw again. Give it to the menus you draw around the entry, because the router only knows `/_vitrant/edit` there.
- A header menu or a footer menu is edited as an entry of its own. Draw it in its region, so the editor sees it as the header.

```ts file=src/app/components/regions.ts
export const REGIONS = ['header', 'main', 'footer'] as const
export type Region = (typeof REGIONS)[number]

const MENU_KEYS: Readonly<Record<string, Region>> = { primary: 'header', footer: 'footer' }

/**
 * Decides where the edit frame draws an entry: a menu the site reads as its header menu or its footer menu fills that region, and
 * every other entry fills the main region.
 */
export function regionOf(properties: Readonly<Record<string, unknown>>): Region {
  const key = properties['key']
  return typeof key === 'string' && Object.hasOwn(MENU_KEYS, key) ? (MENU_KEYS[key] ?? 'main') : 'main'
}
```

The edit page adds the styles of the editor placeholders itself. You do not import any CSS.

Rules for the edit frame:

- Never send an `X-Frame-Options` header from your server or proxy, and never a `frame-ancestors` policy without the admin origin. The admin frames the edit page and your pages.
- Never redirect from the edit page, and never put a login wall, a consent wall, or an age gate on it.
- Never draw content of the live site twice around the edited entry. The editor measures your elements.
- Never put a fixed overlay over the edited area. It blocks clicks of the editor.
- Always draw the layout of your site around the entry. The canvas then shows the real width.
- Always give the main region a minimum height of at least 240 px on the edit page. For an entry without blocks, the admin draws a box 180 px high, 24 px below your `header` element, and it covers your footer if the region is lower.

How the admin and the page talk is in [How edit mode works](../core/editing.md#how-edit-mode-works).

### The harness page

`/_vitrant/harness?block=<type>` draws one block alone with sample content from its schema. Add `&capture` to draw the block without edit marks, for screenshots. The harness needs the option `manifest` of `vitrantRoutes()`. A production build serves the route too. Without the option `manifest` the page shows the message that it needs the manifest.

The harness gives a `richtext` field its example as a plain string, not as a document. `*vitrantRichText` and `hasRichText()` take both. A block that tests the value with `isRichTextDocument()` draws nothing here.

To verify the edit page: open a page in the admin editor. Your layout shows, you can click a block, and you can type into an inline field.
