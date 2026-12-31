# Next: the page and the edit frame

This file is one of the topic files of the Next docs. Read [setup.md](setup.md) first. [llms.txt](../llms.txt) says when to read each file.

## Contents

- [The page and the edit frame](#the-page-and-the-edit-frame)

## The page and the edit frame

Read this when you build the layout around the content, the preview notice, or the frame that the editor shows.

### Server and client components

| Import | In a server component | In a client component |
| --- | --- | --- |
| `@vitrant/react`: `VitrantSnapshotView`, `VitrantNodeList`, `VitrantSlot`, `VitrantRichText`, `VitrantTable`, and every plain function | Yes | Yes |
| `@vitrant/react`: `useVitrantEmbed`, `useVitrantSearch`, `useVitrantPublicConfig`, `useVitrantSiteConfig`, `VitrantConsentContext`, `VitrantEmbedProvidersContext` | No | Yes |
| `@vitrant/react/edit` | No | Yes |
| `@vitrant/react/next` | Yes | No. It runs Node code |

`EntryPage`, `RootLayout`, `NotFound`, and `PreviewEnd` are server components. `EditFrame` is a client component. A server component cannot pass a function to a client component. The adapter handles this for blocks. For your own components, pass data and not functions.

### EntryPage

`src/vitrant/EntryPage.tsx` has a default export that receives `VitrantPageProps`. It can be `async`.

| Prop | Type | Content |
| --- | --- | --- |
| `state` | `VitrantPageState` | The page to draw. See the next table |
| `address` | `string` | The path the visitor asked for, with the language prefix and the query where the page knows it |
| `experiments` | `Record<string, string>` or not set | The experiment parts of this visitor. Pass it to `vitrantPageFactsOf()` |
| `site` | `VitrantPublicConfig` or not set | Set only in the mode `by-address`. Use `site ?? vitrantPublicConfig()` |

| Field of `state` | Content |
| --- | --- |
| `status` | `'page'` or `'not-found'`. With `'not-found'`, `snapshot` is your 404 page |
| `snapshot` | The entry to draw: `kind`, `template`, `locale`, `path`, `properties`, `root` (the blocks), `links`, `assets` |
| `renderMode` | `'production'` for a visitor, `'preview'` for a draft. The edit page does not use `EntryPage` |
| `framed` | The request comes from a frame, such as the admin canvas |
| `sitePreview` | The page is part of a launch preview below `/_vitrant/site-preview` |
| `launch` | `{ name, changes }` inside a launch preview |
| `viewedAs` | A sentence that names the visitor the editor chose under **View as** |
| `draftIssues` | Why a draft cannot render. The page then shows the published content |
| `leaveAddress` | Where the leave link goes, when it differs from `address` |
| `head` | `{ title?, htmlAttrs, meta, link, script }`. The integration writes the metadata. You write `script` |
| `assetBaseUrl` | Pass it to `VitrantSnapshotView` |
| `languageVersions`, `countryVersions` | Published versions of this page: `{ locale, href }` and `{ country, locale, href }` |

Your page must do five things:

1. Draw the blocks with `VitrantSnapshotView` and the `registry` and `imageWidths` of `vitrant-blocks`.
2. Pass `renderMode`, `assetBaseUrl`, `route`, and `page` to it. `route` is `vitrantAddressOf(facts)(address)`.
3. Draw the preview notice when `vitrantPreviewStateOf()` says `isPreview`.
4. Write `state.head.script` (structured data).
5. Place a menu that is being previewed in its region. A menu is an entry too.

The full page, with a header menu, a footer menu, site settings, the title of an article, and the preview notice. Save as `src/vitrant/EntryPage.tsx`:

```tsx file=src/vitrant/EntryPage.tsx
import {
  type EntrySnapshot,
  formatTagOf,
  type VitrantPageProps,
  VitrantSnapshotView,
  vitrantAddressOf,
  vitrantPageFactsOf,
  vitrantPreviewStateOf,
  vitrantPublicConfig,
} from '@vitrant/react'
import { vitrantMenusOf, vitrantSettingsOf } from '@vitrant/react/next'
import type { ReactNode } from 'react'
import { imageWidths, registry } from 'vitrant-blocks'
import { isCurrentLink } from '../blocks/current-link.ts'
import PageTitle from '../components/PageTitle.tsx'
import PreviewNotice from '../components/PreviewNotice.tsx'
import SiteShell from '../components/SiteShell.tsx'
import StructuredData from '../components/StructuredData.tsx'
import { siteCopy } from '../copy/site-copy.ts'
import { homeOf } from './addresses.ts'
import { menuDrawsAnything } from './menu-content.ts'
import { pageHeadingOf } from './page-heading.ts'
import { previewNoticeOf } from './preview-notice.ts'
import { FOOTER_MENU_KEY, HEADER_MENU_KEY, menuOf, placementOf, regionOf } from './regions.ts'
import { showsBrandMark } from './site-settings.ts'

/**
 * Draws a page of the site: the notice of a preview, the header and the footer with their menus, and the blocks of the
 * entry. A menu that is opened alone fills its own region. Every address it writes stays inside a site preview.
 */
export default async function EntryPage({ state, address, experiments, site }: VitrantPageProps): Promise<ReactNode> {
  const config = site ?? vitrantPublicConfig()
  const { snapshot } = state
  const copy = siteCopy(snapshot.locale)
  const facts = vitrantPageFactsOf(state, experiments, site)
  const route = vitrantAddressOf(facts)(address)
  const menus = await vitrantMenusOf(snapshot.locale, { sitePreview: state.sitePreview })
  const settings = await vitrantSettingsOf(snapshot.locale)
  const view = (entry: EntrySnapshot): ReactNode => (
    <VitrantSnapshotView
      snapshot={entry}
      registry={registry}
      imageWidths={imageWidths}
      renderMode={state.renderMode}
      assetBaseUrl={state.assetBaseUrl}
      route={route}
      page={facts}
    />
  )
  const draws = (entry: EntrySnapshot): boolean =>
    menuDrawsAnything({ ...entry, assetBaseUrl: state.assetBaseUrl }, { page: facts, has: (type) => registry.has(type) })
  const menuView = (entry: EntrySnapshot | undefined): ReactNode => (entry !== undefined && draws(entry) ? view(entry) : undefined)
  const region = regionOf(snapshot)
  const placement = placementOf<ReactNode>(region, region === 'page' ? undefined : menuView(snapshot), {
    header: menuView(menuOf(menus, HEADER_MENU_KEY)),
    footer: menuView(menuOf(menus, FOOTER_MENU_KEY)),
  })
  const notice = previewNoticeOf({
    preview: vitrantPreviewStateOf(state, { path: address, ...(config.basePath === undefined ? {} : { basePath: config.basePath }) }),
    status: state.status,
    copy,
  })
  const home = homeOf(config, facts, snapshot.locale)
  const heading = pageHeadingOf(snapshot, formatTagOf({ country: config.siteCountry }, snapshot.locale))
  return (
    <SiteShell
      locale={snapshot.locale}
      homeAddress={`${site?.basePath ?? ''}${home.address}`}
      mode={state.renderMode}
      homeCurrent={isCurrentLink(route, home.address)}
      header={placement.header}
      footer={placement.footer}
      showMark={showsBrandMark(settings)}
      notice={notice === undefined ? undefined : <PreviewNotice locale={snapshot.locale} notice={notice} />}
    >
      <StructuredData scripts={state.head.script} />
      {placement.body === 'content' && heading !== undefined ? <PageTitle heading={heading} /> : null}
      {placement.body === 'content' ? view(snapshot) : null}
      {placement.body === 'note' ? <p>{copy.menuPreview}</p> : null}
      {placement.body === 'menu' ? (
        <nav aria-label={typeof snapshot.properties['title'] === 'string' ? snapshot.properties['title'] : undefined}>
          <ul>{menuView(snapshot)}</ul>
        </nav>
      ) : null}
    </SiteShell>
  )
}
```

The shell that the page and the edit frame share: the notice, the header, the content, and the footer. The header and the footer draw each menu in a `ul` list, because menu blocks draw `li` elements.

**Example only.** The keys `primary` and `footer`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

The look of each component sits in a CSS module next to it, such as `SiteShell.module.css`. This guide shows none of them. Write these files, or use your own classes.

Save as `src/components/SiteShell.tsx`:

```tsx file=src/components/SiteShell.tsx
import type { RenderMode } from '@vitrant/react'
import type { ReactNode } from 'react'
import SiteFooter from './SiteFooter.tsx'
import SiteHeader from './SiteHeader.tsx'
import styles from './SiteShell.module.css'

export interface SiteShellProps {
  readonly locale: string
  readonly homeAddress: string
  readonly mode: RenderMode
  readonly homeCurrent: boolean
  readonly header: ReactNode
  readonly footer: ReactNode
  readonly notice?: ReactNode
  readonly showMark?: boolean
  readonly children?: ReactNode
}

/**
 * Draws the notice, the header, the content, and the footer. Its outermost element names the language of the page.
 */
export default function SiteShell(props: SiteShellProps): ReactNode {
  return (
    <div className={styles['shell']} lang={props.locale}>
      {props.notice}
      <SiteHeader
        locale={props.locale}
        homeAddress={props.homeAddress}
        homeCurrent={props.homeCurrent}
        mode={props.mode}
        menu={props.header}
        showMark={props.showMark ?? true}
      />
      <main id="main" tabIndex={-1} className={styles['main']}>
        {props.children}
      </main>
      <SiteFooter locale={props.locale} menu={props.footer} />
    </div>
  )
}
```

Save as `src/components/SiteHeader.tsx`:

```tsx file=src/components/SiteHeader.tsx
import type { RenderMode } from '@vitrant/react'
import type { ReactNode } from 'react'
import { siteCopy } from '../copy/site-copy.ts'
import Brand from './Brand.tsx'
import HeaderMenu from './HeaderMenu.tsx'
import styles from './SiteHeader.module.css'
import SiteLink from './SiteLink.tsx'

export interface SiteHeaderProps {
  readonly locale: string
  readonly homeAddress: string
  readonly homeCurrent: boolean
  readonly mode: RenderMode
  readonly menu: ReactNode
  readonly showMark?: boolean
}

/**
 * Draws the brand and the header menu inside a list. A site without a header menu draws the brand alone, with no empty
 * list and no empty landmark.
 */
export default function SiteHeader(props: SiteHeaderProps): ReactNode {
  const copy = siteCopy(props.locale)
  return (
    <header className={styles['header']}>
      <div className={styles['bar']}>
        <SiteLink
          mode={props.mode}
          href={props.homeAddress}
          className={styles['brand']}
          aria-current={props.homeCurrent ? 'page' : undefined}
        >
          <Brand showMark={props.showMark !== false} markClassName={styles['mark']} />
        </SiteLink>
        {props.menu === undefined || props.menu === null ? null : (
          <HeaderMenu buttonLabel={copy.menuButton} navLabel={copy.mainNavigation}>
            {props.menu}
          </HeaderMenu>
        )}
      </div>
    </header>
  )
}
```

`src/components/Brand.tsx` draws the name of the site, and the mark of the site before it when `showMark` is true. This guide does not show it, because the name and the mark come from the user. Its props are `showMark: boolean` and `markClassName?: string | undefined`, the class of the mark. Ask the user for the name and the mark, such as a logo as an SVG.

The header menu opens behind one button on a narrow screen. Save as `src/components/HeaderMenu.tsx`:

```tsx file=src/components/HeaderMenu.tsx
'use client'

import { type ReactNode, useEffect, useId, useRef, useState } from 'react'
import styles from './HeaderMenu.module.css'

export interface HeaderMenuProps {
  readonly buttonLabel: string
  readonly navLabel: string
  readonly children?: ReactNode
}

/**
 * Draws the header menu behind one button at narrow widths. Without a script the menu stays open, so it is a plain list.
 * Escape closes the menu and returns the focus to the button, and a click on a link closes it.
 */
export default function HeaderMenu(props: HeaderMenuProps): ReactNode {
  const [open, setOpen] = useState(false)
  const menuId = useId()
  const wrap = useRef<HTMLDivElement | null>(null)
  const button = useRef<HTMLButtonElement | null>(null)
  const nav = useRef<HTMLElement | null>(null)

  useEffect(() => {
    const root = wrap.current
    if (!open || root === null) {
      return undefined
    }
    const closeOnEscape = (event: KeyboardEvent): void => {
      if (event.key === 'Escape' && nav.current?.querySelector('[aria-expanded="true"]') == null) {
        setOpen(false)
        button.current?.focus()
      }
    }
    const closeOnLink = (event: MouseEvent): void => {
      if (event.target instanceof Element && event.target.closest('a') !== null) {
        window.setTimeout(() => setOpen(false), 0)
      }
    }
    root.addEventListener('keydown', closeOnEscape)
    root.addEventListener('click', closeOnLink)
    return () => {
      root.removeEventListener('keydown', closeOnEscape)
      root.removeEventListener('click', closeOnLink)
    }
  }, [open])

  return (
    <div ref={wrap} className={styles['wrap']}>
      <button
        ref={button}
        type="button"
        className={styles['toggle']}
        aria-expanded={open}
        aria-controls={menuId}
        onClick={() => setOpen((current) => !current)}
      >
        <svg className={styles['bars']} viewBox="0 0 24 24" aria-hidden="true" focusable="false">
          <path d="M4 7h16M4 12h16M4 17h16" />
        </svg>
        <span>{props.buttonLabel}</span>
      </button>
      <nav ref={nav} id={menuId} className={styles['nav']} aria-label={props.navLabel} data-open={open ? 'true' : undefined}>
        <ul className={styles['menu']}>{props.children}</ul>
      </nav>
    </div>
  )
}
```

- Hide the list behind the button in your CSS only on a narrow screen and only when scripts run, with `@media (scripting: enabled)`. Show it when `data-open` is `true`.

Save as `src/components/SiteFooter.tsx`. The gap comment stands for one sentence under the menu, such as what the shop does. Ask the user for it, or leave it out.

```tsx file=src/components/SiteFooter.tsx
import type { ReactNode } from 'react'
import { siteCopy } from '../copy/site-copy.ts'
import styles from './SiteFooter.module.css'

export interface SiteFooterProps {
  readonly locale: string
  readonly menu: ReactNode
}

/**
 * Draws the footer menu over one line about the shop. The menu holds `li` elements, so the footer wraps them in a list. A
 * site without a footer menu draws the line alone.
 */
export default function SiteFooter(props: SiteFooterProps): ReactNode {
  const copy = siteCopy(props.locale)
  return (
    <footer className={styles['footer']}>
      <div className={styles['inner']}>
        {props.menu === undefined || props.menu === null ? null : (
          <nav aria-label={copy.footerNavigation}>
            <ul className={styles['menu']}>{props.menu}</ul>
          </nav>
        )}
        /* ... the footer line under the menu */
      </div>
    </footer>
  )
}
```

Which region an entry fills. Save as `src/vitrant/regions.ts`:

```ts file=src/vitrant/regions.ts
import type { EntrySnapshot } from '@vitrant/react'

export const HEADER_MENU_KEY = 'primary'
export const FOOTER_MENU_KEY = 'footer'
export const HEADER_TEMPLATE = 'site-header'

export type Region = 'page' | 'header' | 'footer' | 'menu'
export type MenuSet = Readonly<Record<string, EntrySnapshot>>

export interface RegionSubject {
  readonly kind?: string | undefined
  readonly template?: string | undefined
  readonly properties: Readonly<Record<string, unknown>>
}

export type Body = 'content' | 'note' | 'menu'

export interface Placement<Part> {
  readonly header: Part | undefined
  readonly footer: Part | undefined
  readonly body: Body
}

/**
 * Tells which part of the site an entry fills. A page fills the content. A menu fills the header when its key is
 * `primary` or its template is the header template, and the footer when its key is `footer`. Any other menu stands alone.
 */
export function regionOf(subject: RegionSubject): Region {
  if (subject.kind !== 'menu') {
    return 'page'
  }
  const key = subject.properties['key']
  if (key === FOOTER_MENU_KEY) {
    return 'footer'
  }
  return key === HEADER_MENU_KEY || subject.template === HEADER_TEMPLATE ? 'header' : 'menu'
}

/**
 * Finds a menu by its key. A key that is named like a member of an object, such as `constructor`, finds nothing.
 */
export function menuOf(menus: MenuSet, key: string): EntrySnapshot | undefined {
  return Object.hasOwn(menus, key) ? menus[key] : undefined
}

/**
 * Decides what the header, the footer, and the content show. A menu that is opened alone fills its own region.
 */
export function placementOf<Part>(
  region: Region,
  own: Part,
  published: { readonly header: Part | undefined; readonly footer: Part | undefined },
): Placement<Part> {
  switch (region) {
    case 'header':
      return { header: own, footer: published.footer, body: 'note' }
    case 'footer':
      return { header: published.header, footer: own, body: 'note' }
    case 'menu':
      return { ...published, body: 'menu' }
    default:
      return { ...published, body: 'content' }
  }
}
```

Address helpers that respect the base path, the language, and a site preview:

```ts file=src/vitrant/addresses.ts
import { fromSitePreviewAddress, sitePathUrl, splitSiteAddress, type VitrantPublicConfig, vitrantAddressOf } from '@vitrant/react'

type AddressConfig = Pick<VitrantPublicConfig, 'defaultLocale' | 'localePrefix' | 'localeParameter' | 'countries' | 'country' | 'basePath'>
type Facts = Parameters<typeof vitrantAddressOf>[0]

/**
 * Returns the base path the site runs below, without a closing slash. A site at the root has an empty one.
 */
export function basePathOf(config: Pick<VitrantPublicConfig, 'basePath'>): string {
  return (config.basePath ?? '').replace(/\/+$/, '')
}

/**
 * Writes an address of the site as a link of this site: below the site preview inside a site preview, and below the
 * base path of the app. An address that is no path of the site, such as a whole URL or a fragment, stays as it is.
 */
export function siteHrefOf(config: Pick<VitrantPublicConfig, 'basePath'>, page: Facts, address: string): string {
  const written = vitrantAddressOf(page)(address)
  return written.startsWith('/') && !written.startsWith('//') ? `${basePathOf(config)}${written}` : written
}

export interface Home {
  readonly address: string
  readonly href: string
}

/**
 * Writes the address of the home page of a language. `address` is the address of the site, and `href` is the link of this
 * site: below the site preview inside one, and below the base path.
 */
export function homeOf(config: AddressConfig, page: Facts, locale: string): Home {
  const address = vitrantAddressOf(page)(sitePathUrl(config, locale, '/'))
  return { address, href: siteHrefOf(config, page, sitePathUrl(config, locale, '/')) }
}

/**
 * Writes an address of the live site. It never points into a site preview, because a reader whose preview ended has no
 * preview to stay in.
 */
export function liveHrefOf(config: Pick<VitrantPublicConfig, 'basePath'>, address: string): string {
  return siteHrefOf(config, undefined, address)
}

/**
 * Reads the language of an address of the site: the first segment, or the language parameter, as the site names it. An
 * address that names none belongs to the default language.
 */
export function localeOfAddress(config: AddressConfig & Pick<VitrantPublicConfig, 'locales'>, address: string): string {
  const [path = '', ...rest] = address.split('#', 1)[0]?.split('?') ?? []
  return splitSiteAddress(config, path, rest.join('?'), config.country).locale
}

export interface Place {
  readonly locale: string
  readonly page: { readonly sitePreview: boolean }
}

/**
 * Tells where a visitor is from the path of the browser: the language of the page, and whether the path lies below the site
 * preview. An error page uses it to write links that stay where the visitor is.
 */
export function placeOf(config: AddressConfig & Pick<VitrantPublicConfig, 'locales'>, pathname: string): Place {
  const inside = fromSitePreviewAddress(pathname)
  return { locale: localeOfAddress(config, inside ?? pathname), page: { sitePreview: inside !== undefined } }
}
```

A menu without a block that a visitor sees gets no list and no landmark. Each block of a menu has one rule for when it draws nothing, and the file below asks the same rules. Save as `src/vitrant/menu-content.ts`:

```ts file=src/vitrant/menu-content.ts
import {
  isHiddenNode,
  type LinkRef,
  type ProjectedNode,
  type RenderEnvironment,
  type ResolvedLink,
  resolveLink,
  type VitrantPageFacts,
} from '@vitrant/react'
import { countryHrefAmong, languageHrefAmong } from '../blocks/switch-links.ts'
import { linkOf, textOf } from '../blocks/values.ts'

export interface MenuContentInput {
  readonly root: readonly ProjectedNode[]
  readonly links: RenderEnvironment['links']
  readonly assets?: RenderEnvironment['assets']
  readonly assetBaseUrl: string
}

export interface MenuContentOptions {
  readonly page: Pick<VitrantPageFacts, 'languageVersions' | 'countryVersions'> | undefined
  readonly has: (type: string) => boolean
}

/**
 * Says whether a menu draws anything a visitor sees. Each block of a menu has one rule for when it draws nothing, and this
 * function asks the same rules, so the header and the footer leave out the list and the landmark of a menu that is empty.
 */
export function menuDrawsAnything(menu: MenuContentInput, options: MenuContentOptions): boolean {
  const resolve = (link: LinkRef): ResolvedLink | undefined => resolveLink(menu, link)
  return menu.root.some((node) => drawsAnything(node, resolve, options))
}

/**
 * Applies the rule of one block: a hidden block and a type that the registry lacks draw nothing, a link draws with a
 * label, a column with a title or an item, a switch with an address, and the search box with a results page.
 */
function drawsAnything(node: ProjectedNode, resolve: (link: LinkRef) => ResolvedLink | undefined, options: MenuContentOptions): boolean {
  if (isHiddenNode(node) || !options.has(node.type)) {
    return false
  }
  const slot = (name: string): readonly ProjectedNode[] => node.slots?.[name] ?? []
  switch (node.type) {
    case 'menu-item':
      return textOf(node.props['label']) !== undefined
    case 'menu-column':
      return textOf(node.props['label']) !== undefined || slot('items').length > 0
    case 'search-field': {
      const results = linkOf(node.props['results'])
      return results !== undefined && resolve(results) !== undefined
    }
    case 'locale-switch':
      return slot('locales').some((link) => languageHrefAmong(options.page?.languageVersions ?? [], resolve, link.props) !== undefined)
    case 'country-switch':
      return slot('countries').some((link) => countryHrefAmong(options.page?.countryVersions ?? [], link.props) !== undefined)
    default:
      return true
  }
}
```

The block types are the menu blocks of this guide. When you add a menu block that can draw nothing, add its rule here.

Whether a link opens the page the visitor is on. The brand and the menu items mark that link with `aria-current`. Save as `src/blocks/current-link.ts`:

```ts file=src/blocks/current-link.ts
const OUTSIDE_ADDRESS = /^(?:[a-z][a-z0-9+.-]*:|\/\/)/i

/**
 * Cuts the query and the fragment off an address and the closing slash off every path but the root.
 */
export function pathOfAddress(address: string): string {
  const path = address.split(/[?#]/, 1)[0] ?? ''
  return path.length > 1 ? path.replace(/\/+$/, '') : path
}

/**
 * Says whether a link opens the page the visitor is on. An address outside the site never does, and the query and
 * the fragment of a link do not count.
 */
export function isCurrentLink(route: string, href: string): boolean {
  return !OUTSIDE_ADDRESS.test(href) && pathOfAddress(href) === pathOfAddress(route)
}
```

The title of an article. Every page needs one `h1`. A landing page draws it in its first block. The blocks of an article and of the search page draw none, so the page draws the title of the entry. Save as `src/vitrant/page-heading.ts`:

```ts file=src/vitrant/page-heading.ts
import { publishedDateOf } from '../blocks/published-date.ts'

export const TITLE_HEADING_TEMPLATES: readonly string[] = ['article', 'search']

export interface PageHeading {
  readonly title: string
  readonly published: { readonly iso: string; readonly text: string } | undefined
}

/**
 * Gives the heading of level one for a page whose blocks draw none: the title of an article with its date, and the title
 * of the search page. A landing page draws its own heading in its first block.
 */
export function pageHeadingOf(
  page: { readonly template: string | undefined; readonly properties: Readonly<Record<string, unknown>> },
  locale: string,
): PageHeading | undefined {
  const title = page.properties['title']
  if (
    page.template === undefined ||
    !TITLE_HEADING_TEMPLATES.includes(page.template) ||
    typeof title !== 'string' ||
    title.trim().length === 0
  ) {
    return undefined
  }
  return { title, published: publishedDateOf(page.properties['publishedAt'], locale) }
}
```

`TITLE_HEADING_TEMPLATES` names the templates whose blocks draw no `h1`. Name the templates of your site. Save as `src/blocks/published-date.ts`:

```ts file=src/blocks/published-date.ts
const DAY = /^(\d{4})-(\d{2})-(\d{2})/

export interface PublishedDate {
  readonly iso: string
  readonly text: string
}

/**
 * Formats the day of a date field in the language of the page. The day is read as written and shown in UTC, so
 * the server and the browser always print the same day. A value that is no date reads as nothing.
 */
export function publishedDateOf(value: unknown, locale: string): PublishedDate | undefined {
  const match = typeof value === 'string' ? DAY.exec(value) : null
  if (match === null) {
    return undefined
  }
  const date = new Date(Date.UTC(Number(match[1]), Number(match[2]) - 1, Number(match[3])))
  if (Number.isNaN(date.getTime()) || date.toISOString().slice(0, 10) !== match[0]) {
    return undefined
  }
  return { iso: match[0], text: new Intl.DateTimeFormat(locale, { dateStyle: 'long', timeZone: 'UTC' }).format(date) }
}
```

Save as `src/components/PageTitle.tsx`:

```tsx file=src/components/PageTitle.tsx
import type { ReactNode } from 'react'
import type { PageHeading } from '../vitrant/page-heading.ts'
import styles from './PageTitle.module.css'

/**
 * Draws the heading of level one of a page whose blocks draw none, with the date of an article under it.
 */
export default function PageTitle(props: { readonly heading: PageHeading }): ReactNode {
  const { title, published } = props.heading
  return (
    <header className={styles['title']}>
      <h1>{title}</h1>
      {published === undefined ? null : (
        <p>
          <time dateTime={published.iso}>{published.text}</time>
        </p>
      )}
    </header>
  )
}
```

The value of the site settings that the header reads. The template is in [Settings](templates.md#settings). Save as `src/vitrant/site-settings.ts`:

```ts file=src/vitrant/site-settings.ts
import type { SiteSettings } from '@vitrant/react'

/**
 * Answers whether the header draws its mark. Only a published `false` hides it, so a site with no settings draws it.
 */
export function showsBrandMark(settings: SiteSettings): boolean {
  return settings['showBrandMark'] !== false
}
```

The sentences of your interface in each language. Content comes from Vitrant. Sentences that no editor changes live in code: `src/copy/site-copy.ts` for the shell and for the pages that are not content, and `src/copy/block-copy.ts` for the blocks. These two files are the only place where your project lists languages. English (`en`) and German (`de`) below are examples: write one entry for each language of the site, as the site settings list them.

Save as `src/copy/site-copy.ts`:

```ts file=src/copy/site-copy.ts
import { languageOf } from '@vitrant/react'

export interface SiteCopy {
  readonly skipLink: string
  readonly mainNavigation: string
  readonly menuButton: string
  readonly footerNavigation: string
  // ... the other sentences of the shell, as in the sample file
  readonly previewLabel: string
  readonly previewDraft: string
  readonly previewOf: (launch: string) => string
  readonly viewedAs: (visitor: string) => string
  readonly previewChangesPage: string
  readonly previewKeepsPage: string
  readonly previewChangesAddress: string
  readonly previewNoPage: string
  readonly leavePreview: string
  readonly menuPreview: string
  readonly endedClosedHeading: string
  readonly endedClosedText: string
  readonly endedRevokedHeading: string
  readonly endedRevokedText: string
  readonly openLivePage: string
  readonly missingHeading: string
  readonly missingText: string
  readonly previewMissingHeading: string
  readonly previewMissingText: string
  readonly errorHeading: string
  readonly errorText: string
  readonly errorRetry: string
  readonly homeLink: string
  readonly cookieLabel: string
  readonly cookieQuestion: string
  readonly cookieYes: string
  readonly cookieNo: string
}

const ENGLISH: SiteCopy = {
  skipLink: 'Skip to the content',
  mainNavigation: 'Main',
  menuButton: 'Menu',
  footerNavigation: 'Footer',
  // ... the footer line and the other sentences of the shell
  previewLabel: 'Preview',
  previewDraft: 'This is a draft. Visitors do not see it yet.',
  previewOf: (launch) => `Preview of ${launch}.`,
  viewedAs: (visitor) => `Viewed as: ${visitor}`,
  previewChangesPage: 'This page changes with the launch.',
  previewKeepsPage: 'The launch does not change this page.',
  previewChangesAddress: 'The launch changes what this address shows.',
  previewNoPage: 'No page is at this address.',
  leavePreview: 'Leave the preview',
  menuPreview: 'This preview shows the menu in its place on the site.',
  endedClosedHeading: 'This preview has ended',
  endedClosedText: 'The launch went live, or someone canceled it. Open the live page to see the site as it is now.',
  endedRevokedHeading: 'This preview link does not work anymore',
  endedRevokedText:
    'Someone revoked the link, it expired, or the person who shared it is no longer active. Ask that person for a new link.',
  openLivePage: 'Open the live page',
  missingHeading: 'Page not found',
  missingText: 'No page is at this address. Check the address, or go to the home page.',
  previewMissingHeading: 'This preview has no draft',
  previewMissingText: 'The entry has no draft to show. Someone may have removed it.',
  errorHeading: 'Something went wrong',
  errorText: 'The page did not load. Try again. If it keeps failing, come back later.',
  errorRetry: 'Try again',
  homeLink: 'Go to the home page',
  cookieLabel: 'Cookies',
  cookieQuestion:
    'This site needs a cookie to show you another version of an offer and to load embedded content, such as videos and maps. Do you allow it?',
  cookieYes: 'Allow',
  cookieNo: 'Refuse',
}

const GERMAN: SiteCopy = {
  skipLink: 'Zum Inhalt springen',
  mainNavigation: 'Hauptmenü',
  menuButton: 'Menü',
  footerNavigation: 'Fußzeile',
  // ... the footer line and the other sentences of the shell
  previewLabel: 'Vorschau',
  previewDraft: 'Das ist ein Entwurf. Besucher sehen ihn noch nicht.',
  previewOf: (launch) => `Vorschau von ${launch}.`,
  viewedAs: (visitor) => `Ansicht als: ${visitor}`,
  previewChangesPage: 'Diese Seite ändert sich mit dem Launch.',
  previewKeepsPage: 'Der Launch ändert diese Seite nicht.',
  previewChangesAddress: 'Der Launch ändert, was diese Adresse zeigt.',
  previewNoPage: 'Unter dieser Adresse gibt es keine Seite.',
  leavePreview: 'Vorschau verlassen',
  menuPreview: 'Diese Vorschau zeigt das Menü an seinem Platz auf der Seite.',
  endedClosedHeading: 'Diese Vorschau ist beendet',
  endedClosedText:
    'Der Launch ist live, oder jemand hat ihn abgebrochen. Öffne die Live-Seite, um die Seite so zu sehen, wie sie jetzt ist.',
  endedRevokedHeading: 'Dieser Vorschau-Link funktioniert nicht mehr',
  endedRevokedText:
    'Jemand hat den Link zurückgezogen, er ist abgelaufen, oder die Person, die ihn geteilt hat, ist nicht mehr aktiv. Frag diese Person nach einem neuen Link.',
  openLivePage: 'Live-Seite öffnen',
  missingHeading: 'Seite nicht gefunden',
  missingText: 'Unter dieser Adresse gibt es keine Seite. Prüf die Adresse, oder geh zur Startseite.',
  previewMissingHeading: 'Diese Vorschau hat keinen Entwurf',
  previewMissingText: 'Für diesen Eintrag gibt es keinen Entwurf. Vielleicht hat ihn jemand entfernt.',
  errorHeading: 'Da ist etwas schiefgelaufen',
  errorText: 'Die Seite wurde nicht geladen. Versuch es noch einmal. Wenn es weiter nicht klappt, komm später wieder.',
  errorRetry: 'Noch einmal versuchen',
  homeLink: 'Zur Startseite',
  cookieLabel: 'Cookies',
  cookieQuestion:
    'Diese Website braucht ein Cookie, um dir eine andere Version eines Angebots zu zeigen und um eingebettete Inhalte wie Videos und Karten zu laden. Erlaubst du das?',
  cookieYes: 'Erlauben',
  cookieNo: 'Ablehnen',
}

const COPIES: Readonly<Record<string, SiteCopy>> = { en: ENGLISH, de: GERMAN }

/**
 * Picks the sentences of the site for the language of a page. A language without its own sentences gets English.
 */
export function siteCopy(locale: string): SiteCopy {
  const language = languageOf(locale.toLowerCase())
  return (Object.hasOwn(COPIES, language) ? COPIES[language] : undefined) ?? ENGLISH
}
```

- The gap comments stand for `footerLine`, the sentence under the footer menu, in the interface and in each language.
- `languageOf()` takes the language of a tag, so `de-at` reads the German sentences.
- A language without an entry gets English. When the default language of the site is not English, return the entry of that language in the last step.
- In the mode `by-address`, write an entry for every language of every site.

The sentences that the blocks add themselves, such as the button of a form or the text of an embed before consent. Save as `src/copy/block-copy.ts`:

```ts file=src/copy/block-copy.ts
import { languageOf } from '@vitrant/react'

export interface BlockCopy {
  readonly contents: string
  readonly featured: string
  readonly readMore: string
  readonly learnMore: string
  readonly draft: string
  readonly articlesPending: string
  readonly productMissing: string
  readonly consentText: (provider: string) => string
  readonly consentButton: string
  readonly embedUnknown: string
  readonly submit: string
  readonly sending: string
  readonly thanks: string
  readonly sendFailed: string
  readonly previewNote: string
  readonly chooseOne: string
  readonly search: string
  readonly searching: string
  readonly searchFailed: string
  readonly searchUnavailable: string
  readonly hitCount: (count: number) => string
  readonly language: string
  readonly country: string
  readonly closeMenu: string
  readonly quarantineNote: string
}

const ENGLISH: BlockCopy = {
  contents: 'On this page',
  featured: 'Featured',
  readMore: 'Read more',
  learnMore: 'Learn more',
  draft: 'Draft',
  articlesPending: 'The articles appear here once the page is published.',
  productMissing: 'This product is not available right now.',
  consentText: (provider) => `This content comes from ${provider}. Loading it can set cookies.`,
  consentButton: 'Load content',
  embedUnknown: 'This address cannot be embedded. Check it in the block.',
  submit: 'Send',
  sending: 'Sending...',
  thanks: 'Thank you. Your message was sent.',
  sendFailed: 'The message was not sent. Try again.',
  previewNote: 'This is a preview. The form does not send.',
  chooseOne: 'Choose one',
  search: 'Search',
  searching: 'Searching...',
  searchFailed: 'The search did not answer. Try again.',
  searchUnavailable: 'The search is not available right now.',
  hitCount: (count) => (count === 1 ? '1 page found' : `${count} pages found`),
  language: 'Language',
  country: 'Country',
  closeMenu: 'Close',
  quarantineNote: 'Legacy content. Rebuild it with blocks before you publish.',
}

const GERMAN: BlockCopy = {
  contents: 'Auf dieser Seite',
  featured: 'Empfohlen',
  readMore: 'Weiterlesen',
  learnMore: 'Mehr erfahren',
  draft: 'Entwurf',
  articlesPending: 'Die Artikel erscheinen hier, sobald die Seite veröffentlicht ist.',
  productMissing: 'Dieses Produkt ist gerade nicht verfügbar.',
  consentText: (provider) => `Dieser Inhalt kommt von ${provider}. Beim Laden können Cookies gesetzt werden.`,
  consentButton: 'Inhalt laden',
  embedUnknown: 'Diese Adresse lässt sich nicht einbetten. Prüfe sie im Block.',
  submit: 'Senden',
  sending: 'Wird gesendet ...',
  thanks: 'Danke. Deine Nachricht wurde gesendet.',
  sendFailed: 'Die Nachricht wurde nicht gesendet. Versuch es noch einmal.',
  previewNote: 'Das ist eine Vorschau. Das Formular sendet nicht.',
  chooseOne: 'Bitte wählen',
  search: 'Suchen',
  searching: 'Suche läuft ...',
  searchFailed: 'Die Suche hat nicht geantwortet. Versuch es noch einmal.',
  searchUnavailable: 'Die Suche ist gerade nicht verfügbar.',
  hitCount: (count) => (count === 1 ? '1 Seite gefunden' : `${count} Seiten gefunden`),
  language: 'Sprache',
  country: 'Land',
  closeMenu: 'Schließen',
  quarantineNote: 'Alter Inhalt. Baue ihn mit Blöcken nach, bevor du veröffentlichst.',
}

const COPIES: Readonly<Record<string, BlockCopy>> = { en: ENGLISH, de: GERMAN }

/**
 * Picks the sentences of the blocks for the language of a page. A language without its own sentences gets English.
 */
export function blockCopy(locale: string): BlockCopy {
  const language = languageOf(locale.toLowerCase())
  return (Object.hasOwn(COPIES, language) ? COPIES[language] : undefined) ?? ENGLISH
}
```

- Keep only the sentences of the blocks that your site has. `quarantineNote` belongs to a block for old content, and `productMissing` to a product block.

Structured data:

```tsx file=src/components/StructuredData.tsx
import type { ReactNode } from 'react'

export interface StructuredDataScript {
  readonly type: string
  readonly innerHTML: string
}

/**
 * Draws the JSON-LD scripts of a page. The text goes in raw, because React escapes it, and `structuredDataScript()` has
 * already written every less-than sign as an escape, so the text cannot end the element.
 */
export default function StructuredData(props: { readonly scripts: readonly StructuredDataScript[] }): ReactNode {
  return props.scripts.map((script, index) => (
    <script
      // biome-ignore lint/security/noDangerouslySetInnerHtml: JSON-LD needs raw text, and structuredDataScript() escapes every "<".
      dangerouslySetInnerHTML={{ __html: script.innerHTML }}
      // biome-ignore lint/suspicious/noArrayIndexKey: the list is fixed for one render and two scripts can carry the same text.
      key={index}
      type={script.type}
    />
  ))
}
```

### Links

Next can navigate in the browser. A preview must not, because the admin frame shows a draft only for a document request. Use one link component for every internal link.

```tsx file=src/components/SiteLink.tsx
'use client'

import type { RenderMode } from '@vitrant/react'
import Link from 'next/link'
import type { AnchorHTMLAttributes, ReactNode } from 'react'
import { siteHref } from '../blocks/base-path.ts'
import { leaveFrameNavigation, linkKindOf } from './site-link.ts'

export type SiteLinkProps = Omit<AnchorHTMLAttributes<HTMLAnchorElement>, 'href'> & {
  readonly href: string | undefined
  readonly mode: RenderMode
}

/**
 * Draws a link of the site: `next/link` for a published page, a plain anchor for every other mode and address, so a draft
 * stays in its frame.
 */
export default function SiteLink(props: SiteLinkProps): ReactNode {
  const { mode, href, children, ...anchor } = props
  if (href === undefined) {
    return <a {...anchor}>{children}</a>
  }
  return linkKindOf(mode, href) === 'client' ? (
    <Link href={href} onNavigate={(event) => leaveFrameNavigation(window, siteHref(href))(event)} {...anchor}>
      {children}
    </Link>
  ) : (
    <a href={siteHref(href)} {...anchor}>
      {children}
    </a>
  )
}
```

```ts file=src/components/site-link.ts
import { DEFAULT_ASSET_BASE_URL, isNeverContentPath, type RenderMode } from '@vitrant/react'

export type LinkKind = 'client' | 'plain'

const FRAMEWORK_PREFIXES: readonly string[] = ['/_next', '/__next', DEFAULT_ASSET_BASE_URL]

/**
 * Says whether an address is a page of this site that the app can render: a path, not a whole URL, and not below a prefix
 * of Vitrant, of Next, or of the asset route.
 */
export function isSiteAddress(href: string): boolean {
  return href.startsWith('/') && !href.startsWith('//') && !isNeverContentPath(href.split(/[?#]/, 1)[0] ?? '', FRAMEWORK_PREFIXES)
}

/**
 * Decides how a link is drawn. Only a published page links to a page of this site through the framework, so the visitor
 * navigates in the browser. A preview, the edit page, and an address of anything else stay plain anchors.
 */
export function linkKindOf(mode: RenderMode, href: string): LinkKind {
  return mode === 'production' && isSiteAddress(href) ? 'client' : 'plain'
}

export interface FrameWindow {
  readonly self: unknown
  readonly top: unknown
  readonly location: { assign(address: string): void }
}

/**
 * Says whether a window sits inside a frame, as the preview of the admin does.
 */
export function isFramed(win: Pick<FrameWindow, 'self' | 'top'>): boolean {
  return win.self !== win.top
}

/**
 * Gives the handler of a navigation by the framework link. Inside a frame it cancels the navigation in the browser and
 * loads the address as a document, because the frame shows a draft only for a document request.
 */
export function leaveFrameNavigation(win: FrameWindow, address: string): (event: { preventDefault(): void }) => void {
  return (event) => {
    if (isFramed(win)) {
      event.preventDefault()
      win.location.assign(address)
    }
  }
}
```

```ts file=src/blocks/base-path.ts
import { vitrantPublicConfig } from '@vitrant/react'

/**
 * Puts the base path in front of an address of the site. A whole URL, a fragment, and an address that has the base path
 * already stay as they are.
 */
export function withBasePath(href: string, basePath: string): string {
  const base = basePath.replace(/\/+$/, '')
  const isPath = href.startsWith('/') && !href.startsWith('//')
  const carriesBase = href === base || [`${base}/`, `${base}?`, `${base}#`].some((start) => href.startsWith(start))
  return base.length === 0 || !isPath || carriesBase ? href : `${base}${href}`
}

/**
 * Takes the base path off an address that carries it, so the framework link can write it once. Any other address stays.
 */
export function withoutBasePath(href: string, basePath: string): string {
  const base = basePath.replace(/\/+$/, '')
  const carriesBase = href === base || [`${base}/`, `${base}?`, `${base}#`].some((start) => href.startsWith(start))
  if (base.length === 0 || !carriesBase) {
    return href
  }
  const rest = href.slice(base.length)
  return rest.length === 0 || !rest.startsWith('/') ? `/${rest}` : rest
}

/**
 * Reads the base path the site runs below. A block that renders outside a build has no public configuration and no
 * base path.
 */
export function basePathOfSite(): string {
  try {
    return vitrantPublicConfig().basePath ?? ''
  } catch {
    return ''
  }
}

/**
 * Writes an address of the site as a link below the base path of the app.
 */
export function siteHref(href: string): string {
  return withBasePath(href, basePathOfSite())
}
```

- Always pass `mode={context.renderMode}`, or `state.renderMode` in the page.
- Never use `next/link` directly in a block, because a link in a preview then leaves the draft.

### The preview notice

A person who opens a preview link must see that the page is a draft and how to leave. `vitrantPreviewStateOf()` answers `isPreview` only for a draft outside the admin frame, so the canvas stays clean.

The words of the notice come from one function, so the page and the not-found page say the same. Save as `src/vitrant/preview-notice.ts`:

```ts file=src/vitrant/preview-notice.ts
import { describeDraftIssues, type VitrantPreviewState } from '@vitrant/react'
import type { SiteCopy } from '../copy/site-copy.ts'

export interface PreviewNotice {
  readonly label: string
  readonly lead: string
  readonly detail: string | undefined
  readonly issues: string | undefined
  readonly viewedAs: string | undefined
  readonly leaveHref: string
}

export interface PreviewNoticeInput {
  readonly preview: Pick<VitrantPreviewState, 'isPreview' | 'launch' | 'issues' | 'leaveUrl' | 'viewedAs'>
  readonly status: 'page' | 'not-found'
  readonly copy: SiteCopy
}

/**
 * Decides the notice of a preview: none, the draft sentence, or the launch name with one of four sentences. The status of
 * the page and the mark `changes` pick the sentence. A draft viewed as a visitor also names that visitor.
 */
export function previewNoticeOf(input: PreviewNoticeInput): PreviewNotice | undefined {
  const { preview, status, copy } = input
  if (!preview.isPreview) {
    return undefined
  }
  const issues = preview.issues.length === 0 ? undefined : describeDraftIssues(preview.issues)
  const viewedAs = preview.viewedAs === undefined ? undefined : copy.viewedAs(preview.viewedAs)
  const base = { label: copy.previewLabel, issues, viewedAs, leaveHref: preview.leaveUrl }
  const { launch } = preview
  if (launch === undefined) {
    return { ...base, lead: copy.previewDraft, detail: undefined }
  }
  return { ...base, lead: copy.previewOf(launch.name), detail: launchSentenceOf(status, launch.changes, copy) }
}

/**
 * Picks the sentence for a launch: the status of the page and the mark `changes` give four cases.
 */
function launchSentenceOf(status: 'page' | 'not-found', changes: boolean, copy: SiteCopy): string {
  if (status === 'page') {
    return changes ? copy.previewChangesPage : copy.previewKeepsPage
  }
  return changes ? copy.previewChangesAddress : copy.previewNoPage
}
```

Save as `src/components/PreviewNotice.tsx`:

```tsx file=src/components/PreviewNotice.tsx
import type { ReactNode } from 'react'
import { siteCopy } from '../copy/site-copy.ts'
import type { PreviewNotice as PreviewNoticeContent } from '../vitrant/preview-notice.ts'
import styles from './PreviewNotice.module.css'

/**
 * Draws the notice of a preview: what the reader sees, whether the launch changes it, and the link that leaves the preview.
 */
export default function PreviewNotice(props: { readonly locale: string; readonly notice: PreviewNoticeContent }): ReactNode {
  const { notice } = props
  return (
    <aside className={styles['notice']} aria-label={notice.label}>
      <div className={styles['inner']}>
        <div className={styles['words']}>
          <p className={styles['lead']}>
            <strong>{notice.lead}</strong>
            {notice.detail === undefined ? null : ` ${notice.detail}`}
          </p>
          {notice.viewedAs === undefined ? null : <p className={styles['viewed']}>{notice.viewedAs}</p>}
          {notice.issues === undefined ? null : <p className={styles['issues']}>{notice.issues}</p>}
        </div>
        <a className={styles['leave']} href={notice.leaveHref}>
          {siteCopy(props.locale).leavePreview}
        </a>
      </div>
    </aside>
  )
}
```

- `leaveUrl` is `/_vitrant/leave-preview` with the path to return to. It removes the preview cookie. Use a plain `a`, not `next/link`.
- Never hide the notice in CSS for small screens, because a draft then looks live.
- Always put the notice text in the same column as the page content, with the maximum width and the side padding of your page container, else the text starts at the screen edge. Only the background uses the full width.

### RootLayout

The integration has three root layouts: for the pages, for the 404 page, and for the tools. Each calls your `src/vitrant/RootLayout.tsx`. Import your global style sheet here. `language` is the language of the text on pages and on the 404 answer, and the default language on tool pages. Always write `<html lang={props.language}>`. When the layout is a client component, or draws `html` in a component of its own, the integration cannot correct a fixed `lang` in the server HTML. It then corrects it in the browser, and `next dev` prints a warning with this line. Save as `src/vitrant/RootLayout.tsx`:

```tsx file=src/vitrant/RootLayout.tsx
import type { ReactNode } from 'react'
import CookieBanner from '../components/CookieBanner.tsx'
import SiteProviders from '../components/SiteProviders.tsx'
import SkipLink from '../components/SkipLink.tsx'
import { siteCopy } from '../copy/site-copy.ts'
// ... the import of the shared token styles
import '../styles/site.css'

export interface RootLayoutProps {
  readonly language: string
  readonly children?: ReactNode
}

/**
 * Draws the document of the site: the language, the skip link, the providers of the embeds, and the cookie banner of a site
 * that sets a consent cookie. It reads no cookie and no header, so a published page stays static.
 */
export default function RootLayout(props: RootLayoutProps): ReactNode {
  const copy = siteCopy(props.language)
  return (
    <html lang={props.language}>
      <body>
        <SkipLink label={copy.skipLink} />
        <SiteProviders>{props.children}</SiteProviders>
        {process.env['VITRANT_ASSIGNMENT_CONSENT_COOKIE'] === undefined ? null : (
          <CookieBanner label={copy.cookieLabel} question={copy.cookieQuestion} yes={copy.cookieYes} no={copy.cookieNo} />
        )}
      </body>
    </html>
  )
}
```

The banner shows only for a site that sets `VITRANT_ASSIGNMENT_CONSENT_COOKIE`. A site without experiments needs neither the variable nor the banner. See [Rules about the visitor](site.md#rules-about-the-visitor).

The skip link jumps to `main`, which has the id `main`. Its CSS module keeps it out of sight until it has focus. Save as `src/components/SkipLink.tsx`:

```tsx file=src/components/SkipLink.tsx
import type { ReactNode } from 'react'
import styles from './SkipLink.module.css'

/**
 * Draws the link that lets a keyboard user jump over the header to the content. It stays out of sight until it has focus.
 */
export default function SkipLink(props: { readonly label: string }): ReactNode {
  return (
    <a className={styles['skip']} href="#main">
      {props.label}
    </a>
  )
}
```

The providers must be a client component. Save as `src/components/SiteProviders.tsx`:

```tsx file=src/components/SiteProviders.tsx
'use client'

import { createEmbedProviderRegistry, createSessionConsent, VitrantConsentContext, VitrantEmbedProvidersContext } from '@vitrant/react'
import { type ReactNode, useState } from 'react'

/**
 * Gives the embeds of the site their consent and their providers. Consent lasts for the browser tab. A site with a real
 * consent tool replaces `createSessionConsent()` with a hook that asks that tool. The site accepts the built-in providers.
 */
export default function SiteProviders(props: { readonly children?: ReactNode }): ReactNode {
  const [consent] = useState(() => createSessionConsent())
  const [providers] = useState(() => createEmbedProviderRegistry())
  return (
    <VitrantConsentContext.Provider value={consent}>
      <VitrantEmbedProvidersContext.Provider value={providers}>{props.children}</VitrantEmbedProvidersContext.Provider>
    </VitrantConsentContext.Provider>
  )
}
```

- A site with a cookie banner gives `createLinkedConsent()` in place of `createSessionConsent()`, so one answer counts for the experiments and the embeds. See [Rules about the visitor](site.md#rules-about-the-visitor).
- The administrator chooses under **Embeds** which providers the site allows.

`src/styles/site.css` holds the global rules of the site, and `.preview-pending` for `PreviewPending`. Some rules are needed for a function and are no look: hide the skip link until it has focus, hide the trap field of a form, and give `.preview-pending` the height of the page. When the user gave no design, ask the user before you write more styles, see [core/editing.md](../core/editing.md#who-decides-the-look).

### EditFrame

The edit page at `/_vitrant/edit` draws the blocks of the draft in the browser. `EditFrame` wraps them in the same header and footer as the page, so an editor sees the real layout. `children` is the live content that the editor changes.

| Prop | Content |
| --- | --- |
| `kind` | The entry kind: `page`, `data`, `menu`, `settings`, or not set |
| `template` | The template name, or not set |
| `locale` | The language of the draft |
| `route` | The address of the draft |
| `properties` | The draft properties of the entry, live |
| `children` | The edited blocks |

Save as `src/vitrant/EditFrame.tsx`:

```tsx file=src/vitrant/EditFrame.tsx
'use client'

import { type EntrySnapshot, formatTagOf, useVitrantPublicConfig, VitrantSnapshotView } from '@vitrant/react'
import { useVitrantMenus, useVitrantSettings } from '@vitrant/react/edit'
import type { ReactNode } from 'react'
import { imageWidths, registry } from 'vitrant-blocks'
import PageTitle from '../components/PageTitle.tsx'
import SiteShell from '../components/SiteShell.tsx'
import { siteCopy } from '../copy/site-copy.ts'
import { homeOf } from './addresses.ts'
import { menuDrawsAnything } from './menu-content.ts'
import { pageHeadingOf } from './page-heading.ts'
import { FOOTER_MENU_KEY, HEADER_MENU_KEY, menuOf, placementOf, regionOf } from './regions.ts'
import { showsBrandMark } from './site-settings.ts'

export interface EditFrameProps {
  readonly kind: string | undefined
  readonly template: string | undefined
  readonly locale: string
  readonly route: string
  readonly properties: Readonly<Record<string, unknown>>
  readonly children?: ReactNode
}

/**
 * Draws the regions of the site around the edit view. A menu that is edited fills its own region, so an editor sees a
 * header menu as a header. The other regions show the published menus.
 */
export default function EditFrame(props: EditFrameProps): ReactNode {
  const config = useVitrantPublicConfig()
  const menus = useVitrantMenus(props.locale) ?? {}
  const settings = useVitrantSettings(props.locale) ?? {}
  const copy = siteCopy(props.locale)
  const menuView = (entry: EntrySnapshot | undefined): ReactNode =>
    entry !== undefined &&
    menuDrawsAnything({ ...entry, assetBaseUrl: config.assetBaseUrl }, { page: undefined, has: (type) => registry.has(type) }) ? (
      <VitrantSnapshotView
        snapshot={entry}
        registry={registry}
        imageWidths={imageWidths}
        assetBaseUrl={config.assetBaseUrl}
        route={props.route}
      />
    ) : undefined
  const region = regionOf(props)
  const placement = placementOf<ReactNode>(region, props.children, {
    header: menuView(menuOf(menus, HEADER_MENU_KEY)),
    footer: menuView(menuOf(menus, FOOTER_MENU_KEY)),
  })
  const home = homeOf(config, undefined, props.locale)
  const heading = pageHeadingOf(props, formatTagOf({ country: config.siteCountry }, props.locale))
  return (
    <SiteShell
      locale={props.locale}
      homeAddress={home.address}
      mode="edit"
      homeCurrent={false}
      header={placement.header}
      footer={placement.footer}
      showMark={showsBrandMark(settings)}
    >
      {placement.body === 'content' && heading !== undefined ? <PageTitle heading={heading} /> : null}
      {placement.body === 'content' ? props.children : null}
      {placement.body === 'note' ? <p>{copy.menuPreview}</p> : null}
      {placement.body === 'menu' ? (
        <nav aria-label={typeof props.properties['title'] === 'string' ? props.properties['title'] : undefined}>
          <ul>{props.children}</ul>
        </nav>
      ) : null}
    </SiteShell>
  )
}
```

- `useVitrantMenus(locale)` gives the published menus. It answers `undefined` until they arrive.
- `useVitrantSettings(locale)` gives the draft values of the settings while an editor edits them, else the published values. It answers `undefined` until they arrive and `{}` on failure.
- Always keep `children` mounted in one place, because moving it ends an inline edit.
- Always make the frame and the page use the same elements and classes, because the editor must show what visitors get.
- The edit page and the previews set `document.documentElement.lang` to the language of the draft.
- Always give `main` a height of at least 240 px on the edit page. For an entry without blocks, the admin draws a box 180 px high, 24 px below your `header` element, and it covers your footer if `main` is lower. One way is a shell at least as high as the screen, with `main` filling the space between the header and the footer, such as `min-block-size: 100dvh` on the shell, `display: flex` with `flex-direction: column`, and `flex: 1 0 auto` on `main`.

### Pages that are not content

`NotFound` draws when no 404 entry exists for the address. The integration names the `place`:

| `place` | When | Status |
| --- | --- | --- |
| `answer` | A visitor asked for an unknown address | 404 |
| `site-preview` | An unknown address inside a launch preview | 404 |
| `entry-preview` | A preview of an entry that has no draft | 404 |
| `twin` | An unknown address in a framed request of the admin | 200 |

The component draws its own `<title>`. `address` is empty on the 404 answer. Never read headers to guess the place. Always give a way on: a link to the home page, and the menus of the language. A site with search can also link to its search results page, see [core/editing.md](../core/editing.md#look-and-layout).

Save as `src/vitrant/NotFound.tsx`:

```tsx file=src/vitrant/NotFound.tsx
import {
  type EntrySnapshot,
  type VitrantPageFacts,
  type VitrantPublicConfig,
  VitrantSnapshotView,
  vitrantAddressOf,
  vitrantPublicConfig,
} from '@vitrant/react'
import { vitrantMenusOf } from '@vitrant/react/next'
import type { ReactNode } from 'react'
import { imageWidths, registry } from 'vitrant-blocks'
import MessagePage from '../components/MessagePage.tsx'
import PreviewNotice from '../components/PreviewNotice.tsx'
import SiteLink from '../components/SiteLink.tsx'
import { siteCopy } from '../copy/site-copy.ts'
import { homeOf } from './addresses.ts'
import { menuDrawsAnything } from './menu-content.ts'
import { type NotFoundWhere, notFoundNoticeOf, notFoundPlaceOf, notFoundWordsOf } from './not-found.ts'
import { FOOTER_MENU_KEY, HEADER_MENU_KEY, menuOf } from './regions.ts'

export interface NotFoundProps {
  readonly language: string
  readonly address: string
  readonly place: NotFoundWhere
  readonly sitePreview: boolean
  readonly framed: boolean
  readonly site?: VitrantPublicConfig
}

/**
 * Draws the page for an address with nothing at it and no 404 entry: the shell with the menus of the language when it
 * can read them, one heading, one sentence, and the way home. Inside a site preview the way home stays inside it.
 */
export default async function NotFound(props: NotFoundProps): Promise<ReactNode> {
  const config = props.site ?? vitrantPublicConfig()
  const prefix = props.site?.basePath ?? ''
  const place = notFoundPlaceOf(props.place)
  const facts: VitrantPageFacts = {
    status: 'not-found',
    framed: props.framed,
    sitePreview: props.sitePreview,
    languageVersions: [],
    countryVersions: [],
  }
  const copy = siteCopy(props.language)
  const words = notFoundWordsOf(place.kind, copy)
  const home = homeOf(config, facts, props.language)
  const menus = await vitrantMenusOf(props.language, { sitePreview: props.sitePreview })
  const route = vitrantAddressOf(facts)(props.address)
  const notice = notFoundNoticeOf({ where: props.place, framed: props.framed, address: route, basePath: config.basePath ?? '', copy })
  const menuView = (entry: EntrySnapshot | undefined): ReactNode =>
    entry !== undefined &&
    menuDrawsAnything({ ...entry, assetBaseUrl: config.assetBaseUrl }, { page: facts, has: (type) => registry.has(type) }) ? (
      <VitrantSnapshotView
        snapshot={entry}
        registry={registry}
        imageWidths={imageWidths}
        renderMode={place.mode}
        assetBaseUrl={config.assetBaseUrl}
        route={route}
        page={facts}
      />
    ) : undefined
  return (
    <MessagePage
      locale={props.language}
      homeAddress={`${prefix}${home.address}`}
      mode={place.mode}
      title={words.title}
      notice={notice === undefined ? undefined : <PreviewNotice locale={props.language} notice={notice} />}
      heading={words.heading}
      text={words.text}
      header={menuView(menuOf(menus, HEADER_MENU_KEY))}
      footer={menuView(menuOf(menus, FOOTER_MENU_KEY)) ?? null}
    >
      <SiteLink mode={place.mode} href={`${prefix}${home.address}`}>
        {copy.homeLink}
      </SiteLink>
    </MessagePage>
  )
}
```

The place decides the mode, the words, and the notice. Save as `src/vitrant/not-found.ts`:

```ts file=src/vitrant/not-found.ts
import { previewStateOf, type RenderMode } from '@vitrant/react'
import type { SiteCopy } from '../copy/site-copy.ts'
import { type PreviewNotice, previewNoticeOf } from './preview-notice.ts'

/**
 * Where the integration draws the component: the 404 answer, an address of a site preview, the preview of one entry, or
 * the twin of a framed request. The integration names it, so the component reads no header.
 */
export type NotFoundWhere = 'answer' | 'site-preview' | 'entry-preview' | 'twin'

export type NotFoundKind = 'address' | 'entry-preview'

export interface NotFoundPlace {
  readonly kind: NotFoundKind
  readonly mode: RenderMode
}

export interface NotFoundWords {
  readonly title: string
  readonly heading: string
  readonly text: string
}

/**
 * Tells what the page shows for the place that draws it. The 404 answer shows the live site, and every other place shows
 * a draft. An entry preview says that the entry has no draft, and every other place says that no page is at the address.
 */
export function notFoundPlaceOf(where: NotFoundWhere): NotFoundPlace {
  return { kind: where === 'entry-preview' ? 'entry-preview' : 'address', mode: where === 'answer' ? 'production' : 'preview' }
}

/**
 * Picks the title, the heading, and the sentence. An address with no page says so, and an entry with no draft says that
 * instead, because the reader did not type that address. The title is the heading.
 */
export function notFoundWordsOf(kind: NotFoundKind, copy: SiteCopy): NotFoundWords {
  return kind === 'entry-preview'
    ? { title: copy.previewMissingHeading, heading: copy.previewMissingHeading, text: copy.previewMissingText }
    : { title: copy.missingHeading, heading: copy.missingHeading, text: copy.missingText }
}

/**
 * Builds the notice of a page that is not found: every place that draws a draft outside the frame of the admin says so and
 * links out of the preview, as the page of an entry does. The fallback does not know the launch of a site preview.
 */
export function notFoundNoticeOf(input: {
  readonly where: NotFoundWhere
  readonly framed: boolean
  readonly address: string
  readonly basePath: string
  readonly copy: SiteCopy
}): PreviewNotice | undefined {
  const preview = previewStateOf(
    { renderMode: notFoundPlaceOf(input.where).mode, framed: input.framed, sitePreview: input.where === 'site-preview', draftIssues: [] },
    { baseUrl: input.basePath, path: input.address, insideFrame: false },
  )
  return previewNoticeOf({ preview, status: 'not-found', copy: input.copy })
}
```

`NotFound`, `PreviewEnd`, and the error page share one layout: the header with the brand, a heading, a sentence, and the links for what to do next. Save as `src/components/MessagePage.tsx`:

```tsx file=src/components/MessagePage.tsx
import type { RenderMode } from '@vitrant/react'
import type { ReactNode } from 'react'
import styles from './MessagePage.module.css'
import SiteFooter from './SiteFooter.tsx'
import SiteHeader from './SiteHeader.tsx'

export interface MessagePageProps {
  readonly locale: string
  readonly homeAddress: string
  readonly mode: RenderMode
  readonly title?: string
  readonly heading: string
  readonly text: string
  readonly header?: ReactNode
  readonly footer?: ReactNode
  readonly notice?: ReactNode
  readonly children?: ReactNode
}

/**
 * Draws a page that says one thing: a heading, a sentence, and the links for what to do next. It draws the brand, and a
 * header menu only when it gets one. It draws the footer only when `footer` is set, and `null` gives the line alone.
 * React moves the `title` into the head.
 */
export default function MessagePage(props: MessagePageProps): ReactNode {
  return (
    <div className={styles['page']} lang={props.locale}>
      {props.title === undefined ? null : <title>{props.title}</title>}
      {props.notice}
      <SiteHeader locale={props.locale} homeAddress={props.homeAddress} homeCurrent={false} mode={props.mode} menu={props.header ?? null} />
      <main id="main" tabIndex={-1} className={styles['main']}>
        <h1 className={styles['heading']}>{props.heading}</h1>
        <p className={styles['text']}>{props.text}</p>
        <div className={styles['actions']}>{props.children}</div>
      </main>
      {props.footer === undefined ? null : <SiteFooter locale={props.locale} menu={props.footer} />}
    </div>
  )
}
```

`PreviewEnd` draws when a preview link no longer works. The proxy sets the status: 403 with `preview-ended`, 410 with `launch-closed`.

Save as `src/vitrant/PreviewEnd.tsx`:

```tsx file=src/vitrant/PreviewEnd.tsx
import { type VitrantPublicConfig, vitrantPublicConfig } from '@vitrant/react'
import type { ReactNode } from 'react'
import MessagePage from '../components/MessagePage.tsx'
import { siteCopy } from '../copy/site-copy.ts'
import { homeOf, liveHrefOf, localeOfAddress } from './addresses.ts'
import { previewEndSentencesOf } from './preview-end.ts'

/**
 * Draws the page of a preview that ended, with a title in the language of the address. It says why, and links to the
 * live page, never back into the preview.
 */
export default function PreviewEnd(props: {
  readonly code: string
  readonly address: string
  readonly site?: VitrantPublicConfig
}): ReactNode {
  const config = props.site ?? vitrantPublicConfig()
  const locale = localeOfAddress(config, props.address)
  const copy = siteCopy(locale)
  const sentences = previewEndSentencesOf(props.code, copy)
  return (
    <MessagePage
      locale={locale}
      homeAddress={`${props.site?.basePath ?? ''}${homeOf(config, undefined, locale).address}`}
      mode="preview"
      title={sentences.title}
      heading={sentences.heading}
      text={sentences.text}
    >
      <a href={liveHrefOf(config, props.address)}>{copy.openLivePage}</a>
    </MessagePage>
  )
}
```

`PREVIEW_END_CODES` names the two codes. Save as `src/vitrant/preview-end.ts`:

```ts file=src/vitrant/preview-end.ts
import { PREVIEW_END_CODES } from '@vitrant/react'
import type { SiteCopy } from '../copy/site-copy.ts'

export interface PreviewEndSentences {
  readonly title: string
  readonly heading: string
  readonly text: string
}

/**
 * Picks the words for a preview that ended. A launch that ended and a link that stopped working need different next
 * steps, so each code has its own heading and its own sentence. The title is the heading. No word shows a code.
 */
export function previewEndSentencesOf(code: string, copy: SiteCopy): PreviewEndSentences {
  return code === PREVIEW_END_CODES.closed
    ? { title: copy.endedClosedHeading, heading: copy.endedClosedHeading, text: copy.endedClosedText }
    : { title: copy.endedRevokedHeading, heading: copy.endedRevokedHeading, text: copy.endedRevokedText }
}
```

`PreviewPending` shows while a preview reads its draft. A preview page streams, and React shows the content about 300 ms after the first paint. Draw an empty frame of the page height, so the page does not jump.

Save as `src/vitrant/PreviewPending.tsx`:

```tsx file=src/vitrant/PreviewPending.tsx
import type { ReactNode } from 'react'

/**
 * Draws what a preview shows while its draft loads: an empty frame with the height of the page and the line of the header.
 */
export default function PreviewPending(): ReactNode {
  return <div className="preview-pending" aria-busy="true" />
}
```

Error boundaries of Next. They are client components. Both draw one error page in the language of the path. Save as `src/components/ErrorPage.tsx`:

```tsx file=src/components/ErrorPage.tsx
import { vitrantPublicConfig } from '@vitrant/react'
import type { ReactNode } from 'react'
import { siteCopy } from '../copy/site-copy.ts'
import { homeOf, placeOf } from '../vitrant/addresses.ts'
import MessagePage from './MessagePage.tsx'
import SiteLink from './SiteLink.tsx'

/**
 * Draws the page of a server error in the language of the path. The visitor can try again or go home. It shows no code,
 * no message of the error, and no stack.
 */
export default function ErrorPage(props: { readonly pathname: string; readonly reset: () => void }): ReactNode {
  const config = vitrantPublicConfig()
  const place = placeOf(config, props.pathname)
  const copy = siteCopy(place.locale)
  const mode = place.page.sitePreview ? 'preview' : 'production'
  const home = homeOf(config, place.page, place.locale).address
  return (
    <MessagePage locale={place.locale} homeAddress={home} mode={mode} heading={copy.errorHeading} text={copy.errorText}>
      <button type="button" onClick={props.reset}>
        {copy.errorRetry}
      </button>
      <SiteLink mode={mode} href={home}>
        {copy.homeLink}
      </SiteLink>
    </MessagePage>
  )
}
```

Save as `src/app/error.tsx`:

```tsx file=src/app/error.tsx
'use client'

import { usePathname } from 'next/navigation.js'
import ErrorPage from '../components/ErrorPage.tsx'

export default function ErrorBoundary(props: { readonly error: unknown; readonly reset: () => void }) {
  return <ErrorPage pathname={usePathname()} reset={props.reset} />
}
```

`global-error.tsx` replaces the root layout, so it draws `RootLayout` itself. It knows no path, so it uses the default language. Save as `src/app/global-error.tsx`:

```tsx file=src/app/global-error.tsx
'use client'

import { vitrantPublicConfig } from '@vitrant/react'
import ErrorPage from '../components/ErrorPage.tsx'
import RootLayout from '../vitrant/RootLayout.tsx'

export default function GlobalError(props: { readonly error: unknown; readonly reset: () => void }) {
  return (
    <RootLayout language={vitrantPublicConfig().defaultLocale}>
      <ErrorPage pathname="" reset={props.reset} />
    </RootLayout>
  )
}
```

Check: open a page, then open the same page in the editor. The header, the footer, and the content look the same.
