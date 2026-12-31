# Nuxt: the page and the edit frame

This file is one of the topic files of the Nuxt docs. Read [setup.md](setup.md) first. [llms.txt](../llms.txt) says when to read each file.

## Contents

- [The page and the edit frame](#the-page-and-the-edit-frame)

## The page and the edit frame

Read this when you build the layout, the preview notice, or the error page.

The module registers the pages. You give it two components and an error page.

| Address | Module page | Renders |
| --- | --- | --- |
| Every address of the site | catch-all page | `EntryPage.vue` with the published entry |
| `/_vitrant/preview/<entry id>` | entry preview | `EntryPage.vue` with the draft |
| `/_vitrant/site-preview/<address>` | site preview | `EntryPage.vue` with the draft of a launch |
| `/_vitrant/edit` | edit page | `EditFrame.vue` around the tree that the admin sends |
| `/_vitrant/board` | style board | For the theme library only. Add no `Board.vue` |
| `/_vitrant/harness?block=<type>` | block harness | One block with sample content, in development, or with `harness: true` |

See [core/integration.md](../core/integration.md#the-routes-of-an-integration) for the rules behind these routes.

The catch-all page answers every address that the CMS has, so add no catch-all page of your own. A page such as `app/pages/[...slug].vue`, `app/pages/[locale]/[...slug].vue`, or `app/pages/(shop)/[...slug].vue` wins, and no page of Vitrant shows. The module prints a warning at build and in development that names the file, for example `app/pages/[...slug].vue answers every address, so no page of Vitrant shows.` A page with one dynamic segment, such as `app/pages/[slug].vue` or `app/pages/(shop)/[slug].vue`, takes every address with one part, such as `/about`, so every top-level page of Vitrant is hidden. The warning names the file and says so. Remove the file, or move the pages of your app under a fixed prefix that the CMS has no pages under, such as `app/pages/blog/[slug].vue`. A page under a fixed prefix, such as `app/pages/blog/[...slug].vue`, takes the addresses under that prefix from Vitrant and gives no warning. Vitrant then shows no page under that prefix. For a page that must answer an address that the CMS knows, use [pages that your frontend answers itself](site.md#site-search).

### The app file

File `app/app.vue`. The call of `provideVitrantOwnPages()` is only for [pages that your frontend answers itself](site.md#site-search). Leave it out if you have none.

```vue file=app/app.vue
<template>
  <NuxtRouteAnnouncer />
  <NuxtPage />
</template>

<script setup lang="ts">
import { provideVitrantOwnPages, type VitrantPublicConfig } from '@vitrant/vue'
import OwnPage from './vitrant/OwnPage.vue'

const site = useRuntimeConfig().public['vitrant'] as VitrantPublicConfig
provideVitrantOwnPages({
  owns: ({ path }) => site.search.mode !== 'off' && site.search.resultsPath !== undefined && path === site.search.resultsPath,
  page: OwnPage,
})
</script>
```

`app/app.vue` must render `NuxtPage`. The module turns the pages feature of Nuxt on, so you need no `pages` folder.

### The entry page

`EntryPage.vue` renders every page, every article, and every preview. It gets no props. It reads the page with `useVitrantPage()`.

File `app/vitrant/EntryPage.vue`:

```vue file=app/vitrant/EntryPage.vue
<template>
  <SiteShell :locale="snapshot.locale" :route="route">
    <template v-if="region === 'header'" #header>
      <SiteHeader :menu="snapshot" :locale="snapshot.locale" :route="route" />
    </template>
    <template v-if="region === 'footer'" #footer>
      <SiteFooter :menu="snapshot" :locale="snapshot.locale" :route="route" />
    </template>
    <main id="content" class="page" :class="`page--${snapshot.template}`">
      <p v-if="preview.issues.length > 0" class="page__issues" role="alert">
        {{ copy.draftIssues }} {{ reasons }}
      </p>
      <!-- ... the article head, which shows for an article only -->
      <VitrantSnapshotView
        v-if="region === 'page'"
        :snapshot="snapshot"
        :render-mode="page.renderMode"
        :asset-base-url="page.assetBaseUrl"
      />
    </main>
    <PreviewNotice
      v-if="preview.isPreview"
      :leave-url="preview.leaveUrl"
      :locale="snapshot.locale"
      :status="page.status"
      :launch="preview.launch"
      :viewed-as="preview.viewedAs"
    />
  </SiteShell>
</template>

<script setup lang="ts">
import { VitrantSnapshotView } from '@vitrant/vue'
import { computed } from 'vue'
import { siteCopy } from '../copy/site-copy.ts'
import { regionOf } from './regions.ts'

const page = useVitrantPage()
const preview = useVitrantPreviewState()
useHead(page.head)
const snapshot = page.snapshot
const route = snapshot.path
const region = regionOf(snapshot.kind, snapshot.template)
const copy = computed(() => siteCopy(snapshot.locale))
const reasons = computed(() => preview.issues.flatMap((issue) => (issue.message === undefined ? [] : [issue.message])).join(' '))
</script>
```

What the file does:

- `useHead(page.head)` writes the title, the description, the robots tag, the canonical link, the language links, and the structured data.
- `snapshot` is the content. `snapshot.kind` and `snapshot.template` name its type.
- `VitrantSnapshotView` renders the blocks of the snapshot. It adds no element.
- A menu has no page of its own, but an editor can preview it. Then the tree belongs in the header or the footer. `regionOf()` decides that.
- `preview.issues` is filled when a draft cannot render and the published page shows instead.
- `PreviewNotice` shows only in a preview outside the admin.
- The gap in `main` is the head of an article. See [A headline and a date for an article](templates.md#a-headline-and-a-date-for-an-article).

The catch-all page renders `EntryPage.vue` again when the address or the language changes. So you can read `page.snapshot` once in `setup`.

File `app/vitrant/regions.ts`:

```ts file=app/vitrant/regions.ts
import { MENU_KIND } from '@vitrant/vue'

export const HEADER_TEMPLATE = 'site-header'
export const HEADER_MENU_KEY = 'primary'
export const FOOTER_MENU_KEY = 'footer'

export type SiteRegion = 'page' | 'header' | 'footer'

/**
 * Names the region of the site an entry renders in: a menu of the header template in the header, any other menu in
 * the footer, and every other entry in the page.
 */
export function regionOf(kind: string | undefined, template: string | undefined): SiteRegion {
  if (kind !== MENU_KIND) {
    return 'page'
  }
  return template === HEADER_TEMPLATE ? 'header' : 'footer'
}
```

### The edit frame

The admin frames `/_vitrant/edit` and sends the draft tree to it. `EditFrame.vue` puts your layout around the tree, so the editor sees the real page. The tree is the default slot.

| Prop | Type | Value |
| --- | --- | --- |
| `kind` | `string` or undefined | `page`, `data`, `menu`, or another kind of the template |
| `template` | `string` or undefined | The template name |
| `locale` | `string` | The language of the edited entry |
| `route` | `string` | The path of the edited entry |
| `properties` | object | The draft properties. They change while the editor types |

Declare all five props. Vue otherwise puts an undeclared prop on your root element as an attribute.

File `app/vitrant/EditFrame.vue`:

```vue file=app/vitrant/EditFrame.vue
<template>
  <SiteShell :locale="locale" :route="route">
    <template v-if="region === 'header'" #header>
      <SiteHeader :locale="locale" :route="route" editing>
        <slot />
      </SiteHeader>
    </template>
    <template v-if="region === 'footer'" #footer>
      <SiteFooter :locale="locale" :route="route">
        <slot />
      </SiteFooter>
    </template>
    <main id="content" class="page page--editing">
      <!-- ... the article head, which shows for an article only -->
      <slot v-if="region === 'page'" />
    </main>
  </SiteShell>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { regionOf } from './regions.ts'

const props = defineProps<{
  kind?: string | undefined
  template?: string | undefined
  locale: string
  route: string
  properties?: Readonly<Record<string, unknown>>
}>()
const region = computed(() => regionOf(props.kind, props.template))
</script>

<style>
.page--editing {
  min-block-size: 240px;
}
</style>
```

Rules for the frame:

- Always use the same shell, header, footer, and styles as `EntryPage.vue`. An editor judges the page by what the canvas shows.
- Always put a page tree into `main`, and a menu tree into the header or the footer.
- Always draw the site header in a `header` element and the site footer in a `footer` element, outside `main`, `article`, `section`, `aside`, and `nav`. A right click on one of them then offers to edit its menu.
- Always make fixed and sticky bars static in the frame, for example with a class on the shell. A fixed bar covers blocks that the editor then cannot select.
- Always give `main` a minimum height of at least 240 px in the frame. For an entry without blocks, the admin draws a box 180 px high, 24 px below your `header` element, and it covers your footer if `main` is lower.
- Never add `annotate()` calls to the shell. Only the tree is editable here. The edit page stops clicks on links, so the header does not navigate away.

The sample does this:

- The class `page--editing` and its style give `main` the minimum height. Only the `main` of the frame has the class, so a published page does not get the height.
- The frame gives the header the prop `editing`. The header then shows its menu open on a narrow screen too, so the editor can select every item.
- The gap in `main` is the head of an article. See [A headline and a date for an article](templates.md#a-headline-and-a-date-for-an-article).

If the properties of an entry change the look, such as a theme field, read it from `properties` in the frame and from `snapshot.properties` in the entry page.

### The shell

The shell holds the header and the footer, and reads the menus. Both files above use it.

**Example only.** The keys `primary` and `footer`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

File `app/components/SiteShell.vue`:

```vue file=app/components/SiteShell.vue
<template>
  <div class="site">
    <a class="site__skip" href="#content">{{ copy.skipToContent }}</a>
    <slot name="header">
      <SiteHeader :menu="menus[HEADER_MENU_KEY]" :locale="locale" :route="route" />
    </slot>
    <slot />
    <slot name="footer">
      <SiteFooter :menu="menus[FOOTER_MENU_KEY]" :locale="locale" :route="route" />
    </slot>
  <!-- ... the cookie banner -->
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { siteCopy } from '../copy/site-copy.ts'
// ... the import of the site design
import { FOOTER_MENU_KEY, HEADER_MENU_KEY } from '../vitrant/regions.ts'

const props = defineProps<{ locale: string; route: string }>()
const copy = computed(() => siteCopy(props.locale))
const menus = await useVitrantMenus(() => props.locale)
// ... the settings and the site design call
</script>
```

`SiteHeader.vue` and `SiteFooter.vue` are in [Menus](templates.md#menus). The gaps hide the cookie banner of [Consent for experiments](site.md#consent-for-experiments) and the design of a theme. A site without experiments needs neither.

### The preview notice

A preview shows content that visitors do not see. Show a notice with a link to `preview.leaveUrl`. The link must be a plain `a` element.

When the notice is a bar across the full width, put its text in the same column as the page content. Give an inner element the maximum width and the side padding of your page container, here the values of `.page`. Only the background uses the full width. Without this, the text starts at the screen edge and the page content starts further in. The sample below is a small box, so it needs no column.

File `app/components/PreviewNotice.vue`:

```vue file=app/components/PreviewNotice.vue
<template>
  <div class="preview-notice" role="status">
    <span class="preview-notice__dot" aria-hidden="true" />
    <span class="preview-notice__text">
      {{ text }}
      <span v-if="viewedAs" class="preview-notice__viewed-as">{{ copy.viewedAs(viewedAs) }}</span>
    </span>
    <a class="preview-notice__leave" :href="leaveUrl">{{ copy.leavePreview }}</a>
  </div>
</template>

<script setup lang="ts">
import type { VitrantPageState, VitrantPreviewLaunch } from '@vitrant/vue'
import { computed } from 'vue'
import { siteCopy } from '../copy/site-copy.ts'

const props = defineProps<{
  leaveUrl: string
  locale: string
  status: VitrantPageState['status']
  launch?: VitrantPreviewLaunch | undefined
  viewedAs?: string | undefined
}>()
const copy = computed(() => siteCopy(props.locale))
const text = computed(() =>
  props.launch === undefined ? copy.value.previewNotice : copy.value.launchNotice(props.launch.name, props.launch.changes, props.status),
)
</script>

<style>
.preview-notice {
  position: sticky;
  z-index: 30;
  inset-block-end: 1rem;
  /* ... the other rules of the notice */
```

The style keeps the notice in view at the bottom of the window. The gap holds its look.

The four launch sentences and the other words of the site come from one small file. These words are the only place where your project lists languages. English (`en`) and German (`de`) below are examples: write one entry for each language of the site, as the site settings list them. A language without an entry reads the words of the default language of the site.

File `app/copy/site-copy.ts`:

```ts file=app/copy/site-copy.ts
import { languageOf, type SubmissionIssue, type VitrantPageState, type VitrantPublicConfig } from '@vitrant/vue'
import { useRuntimeConfig } from '#imports'

export interface SiteCopy {
  readonly brand: string
  readonly skipToContent: string
  readonly primaryNavigation: string
  readonly footerNavigation: string
  readonly openingHours: string
  readonly socialLinks: string
  readonly menu: string
  readonly closeMenu: string
  readonly language: string
  readonly previewNotice: string
  readonly launchNotice: (name: string, changes: boolean, status: VitrantPageState['status']) => string
  readonly viewedAs: (visitor: string) => string
  readonly leavePreview: string
  readonly draftIssues: string
  readonly readMore: string
  readonly productMissing: string
  readonly embedConsent: (provider: string) => string
  readonly embedAllow: (provider: string) => string
  readonly embedUnknown: string
  readonly embedEmpty: string
  readonly formSending: string
  readonly formSent: string
  readonly formFailed: string
  readonly formIssue: (code: SubmissionIssue['code'], max?: number) => string
  readonly notFoundTitle: string
  readonly notFoundText: string
  readonly errorTitle: string
  readonly errorText: string
  readonly unavailableTitle: string
  readonly unavailableText: string
  readonly previewEndedTitle: string
  readonly previewEndedText: string
  readonly launchClosedTitle: string
  readonly launchClosedText: string
  readonly backHome: string
  readonly backToLiveSite: string
  readonly searchSite: string
  readonly consentLabel: string
  readonly consentQuestion: string
  readonly consentYes: string
  readonly consentNo: string
}

const ENGLISH: SiteCopy = {
  brand: 'Test site',
  skipToContent: 'Skip to content',
  primaryNavigation: 'Primary',
  footerNavigation: 'Footer',
  openingHours: 'Opening hours',
  socialLinks: 'Social links',
  menu: 'Menu',
  closeMenu: 'Close',
  language: 'Language',
  previewNotice: 'Preview. This page shows changes that are not published.',
  launchNotice: (name, changes, status) => {
    if (status === 'not-found') {
      return changes ? `Preview of ${name}. The launch changes what this address shows.` : `Preview of ${name}. No page is at this address.`
    }
    return changes ? `Preview of ${name}. This page changes with the launch.` : `Preview of ${name}. The launch does not change this page.`
  },
  viewedAs: (visitor) => `Viewed as: ${visitor}`,
  leavePreview: 'Leave preview',
  draftIssues: 'The draft cannot render, so the published page is shown.',
  readMore: 'Read more',
  productMissing: 'This product is not available right now.',
  embedConsent: (provider) => `Content from ${provider} loads after you allow it. ${provider} may set cookies and see your address.`,
  embedAllow: (provider) => `Load content from ${provider}`,
  embedUnknown: 'This address is not one the site can embed.',
  embedEmpty: 'Paste the address of a video, a map, a pen, or a playlist.',
  formSending: 'Sending',
  formSent: 'Your message was sent.',
  formFailed: 'The message could not be sent. Check the connection and try again.',
  formIssue: (code, max) =>
    ({
      required: 'Fill in this field.',
      'too-long': `Use ${max} characters or fewer.`,
      'invalid-email': 'Enter an email address.',
      'invalid-phone': 'Enter a phone number.',
      'invalid-option': 'Choose one of the options.',
    })[code],
  notFoundTitle: 'Page not found',
  notFoundText: 'The address may be old, or the page moved.',
  errorTitle: 'Something went wrong',
  errorText: 'The page could not be shown. Try again in a moment.',
  unavailableTitle: 'Back in a moment',
  unavailableText: 'The content of this page is not available for a moment. Try again in a few seconds.',
  previewEndedTitle: 'The preview has ended',
  previewEndedText:
    'The link expired, was revoked, or was not opened in this browser. It also stops when the account that made it is not active. Open the link again. If that fails, ask the person who sent it for a new one.',
  launchClosedTitle: 'The launch is over',
  launchClosedText: 'The launch is no longer active, so its preview is closed. The live site shows what is published now.',
  backHome: 'Back to the start',
  backToLiveSite: 'Open the live site',
  searchSite: 'Search the site',
  consentLabel: 'Cookies',
  consentQuestion:
    'This site needs a cookie to show you another version of an offer and to load embedded content, such as videos and maps. Do you allow it?',
  consentYes: 'Allow',
  consentNo: 'Refuse',
}

const GERMAN: SiteCopy = {
  brand: 'Test site',
  skipToContent: 'Zum Inhalt springen',
// ... the other texts of the German copy
}

const COPY: Readonly<Record<string, SiteCopy>> = { en: ENGLISH, de: GERMAN }

/**
 * Returns the copy of the language of a locale, so "de-at" reads German, or nothing when the site has no copy for it.
 */
function copyOf(locale: string): SiteCopy | undefined {
  const language = languageOf(locale)
  return Object.hasOwn(COPY, language) ? COPY[language] : undefined
}

/**
 * Returns the visitor-facing copy of the site in the language of a locale, and the copy of the default language of the
 * site for a language without copy. English only keeps the type complete.
 */
export function siteCopy(locale: string): SiteCopy {
  return copyOf(locale) ?? copyOf((useRuntimeConfig().public['vitrant'] as VitrantPublicConfig).defaultLocale) ?? ENGLISH
}
```

- Add one object per language of the site. `languageOf()` turns a country tag such as `de-at` into `de`.
- The gap holds the rest of the German object. It has the same keys as `ENGLISH`.
- `defaultLocale` of the public configuration is the default language of the site, from the build. The last `ENGLISH` only keeps the type complete. Write copy for the default language, so visitors never get it.
- Call `siteCopy()` in `setup`, in a `computed`, or in a template, because `useRuntimeConfig()` needs the Nuxt app. The samples of this file read it as `const copy = computed(() => siteCopy(locale))`.

### Styles

The adapter ships no style sheet. The edit page loads your styles, so the canvas looks like the site. The samples of these files ship no look. Their CSS holds what a function needs. `--site-measure` and `--site-gutter` stand for the page width and the side padding of your design. The gap comment stands for the rest of the style sheet, which is the look. When the user gave no design, ask the user before you write styles, see [core/editing.md](../core/editing.md#who-decides-the-look).

File `app/assets/site.css`:

```text file=app/assets/site.css
.visually-hidden {
  position: absolute;
  inline-size: 1px;
  block-size: 1px;
  margin: -1px;
  padding: 0;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
  border: 0;
}
/* ... the rules of the skip link and the shell */
.page {
  flex: 1;
  box-sizing: border-box;
  inline-size: 100%;
  max-inline-size: var(--site-measure);
  margin-inline: auto;
  padding: clamp(1rem, 3vw, 2.5rem) var(--site-gutter) 4rem;

  &[tabindex="-1"]:focus {
    outline: none;
  }
}
```

### The error page

`app/error.vue` shows for an error. It also shows when a preview ends. `vitrantPreviewEndOf(error)` returns `'launch-closed'`, `'preview-ended'`, or undefined.

| Status | Value of `vitrantPreviewEndOf` | Meaning | Show |
| --- | --- | --- | --- |
| 410 | `launch-closed` | The launch is over | A sentence and a link to the live site |
| 403 | `preview-ended` | The preview link expired or was revoked, or the browser has no preview cookie | A sentence that asks to open the link again |
| 404 | undefined | The address has no page and the site has no published 404 entry | A not found text |
| 503 | undefined | The content source or the site is not available | A try again text |

File `app/error.vue`:

```vue file=app/error.vue
<template>
  <div class="site">
    <main id="content" class="page error-page">
      <h1>{{ title }}</h1>
      <p class="error-page__text">{{ text }}</p>
      <a class="error-page__home" :href="home">{{ end === undefined ? copy.backHome : copy.backToLiveSite }}</a>
      <a v-if="search !== undefined" class="error-page__search" :href="search">{{ copy.searchSite }}</a>
    </main>
  </div>
</template>

<script setup lang="ts">
import { routeSplitOf, sitePathUrl, type VitrantPublicConfig, vitrantPreviewEndOf } from '@vitrant/vue'
import type { NuxtError } from 'nuxt/app'
import { computed } from 'vue'
import { siteCopy } from './copy/site-copy.ts'

const props = defineProps<{ error: NuxtError }>()
const site = useRuntimeConfig().public['vitrant'] as VitrantPublicConfig
const route = useRoute()
const locale = routeSplitOf(site, route).locale
const copy = computed(() => siteCopy(locale))
const address = useVitrantAddress()
const liveAddress = useVitrantAddress({ live: true })
const end = computed(() => vitrantPreviewEndOf(props.error))
const start = sitePathUrl(site, locale, '/')
const home = computed(() => (end.value === undefined ? address(start) : liveAddress(start)))
const notFound = computed(() => props.error.statusCode === 404)
const unavailable = computed(() => props.error.statusCode === 503)
const search = computed(() => {
  const { mode, resultsPath } = site.search
  if (!notFound.value || end.value !== undefined || mode === 'off' || resultsPath === undefined) {
    return undefined
  }
  return address(sitePathUrl(site, locale, resultsPath))
})
const title = computed(() => {
  if (end.value !== undefined) {
    return end.value === 'launch-closed' ? copy.value.launchClosedTitle : copy.value.previewEndedTitle
  }
  if (unavailable.value) {
    return copy.value.unavailableTitle
  }
  return notFound.value ? copy.value.notFoundTitle : copy.value.errorTitle
})
const text = computed(() => {
  if (end.value !== undefined) {
    return end.value === 'launch-closed' ? copy.value.launchClosedText : copy.value.previewEndedText
  }
  if (unavailable.value) {
    return copy.value.unavailableText
  }
  return notFound.value ? copy.value.notFoundText : copy.value.errorText
})
useHead({ title })
</script>
```

The module writes `<html lang>`, on this page too.

Always give a way on from a missing page: a link to the home page, and to the search results page when the site has search, see [core/editing.md](../core/editing.md#look-and-layout).

A missing page does not use `error.vue` when the site has a published entry at `notFoundPath`. Then `EntryPage.vue` renders that entry with the status 404. A language without its own 404 entry shows the entry of the default language. So use `snapshot.locale` for the language of the shell, never the address.

### The page state

`useVitrantPage()` returns the state of the current page. Call it only in `EntryPage.vue` or in a component below it. It throws elsewhere.

| Key | Type | Value |
| --- | --- | --- |
| `status` | `'page'` or `'not-found'` | `not-found` for the 404 entry |
| `snapshot` | `Snapshot` | `locale`, `path`, `kind`, `template`, `properties`, and the block tree |
| `renderMode` | `'production'`, `'preview'`, or `'edit'` | |
| `framed` | `boolean` | The admin frames this page |
| `sitePreview` | `boolean` | The page is below `/_vitrant/site-preview` |
| `launch` | `{ name, changes }` or missing | Set when a launch rendered the page |
| `viewedAs` | `string` or missing | The visitor that an editor views the page as |
| `leaveAddress` | `string` or missing | Where the leave link goes, when it is not this address |
| `draftIssues` | `{ code?, message? }[]` | Why the draft could not render |
| `head` | `VitrantHead` | For `useHead()` |
| `assetBaseUrl` | `string` | For `VitrantSnapshotView` |
| `languageVersions` | `{ locale, href }[]` | The same page in other languages |
| `countryVersions` | `{ country, locale, href }[]` | The same page in other countries |

A block that must work outside a page reads the state with `inject(VITRANT_PAGE_KEY, undefined)`.

Verify: open a published page. The source must hold your `main` element and a `title`. It must hold no `data-vitrant-` attribute.
