# Angular: write a block

This file is one of the topic files of the Angular docs. Read [setup.md](setup.md) first. [llms.txt](../llms.txt) says when to read each file.

## Contents

- [Write a block](#write-a-block)

## Write a block

Read this when you add or change a block.

A block is two files side by side in the block folder: `<name>.schema.ts` (or `.schema.json`) and `<name>.ts`. The schema names the block type. The component file exports a class with `@Component`. The build takes the first exported class after `@Component` and writes the registry from all pairs. You never register a block by hand.

| Rule | Reason |
| --- | --- |
| Always export the schema as the default export, typed `BlockSchema`. | The build loads it with Node. |
| Never import Angular or a component from a schema file. | Node cannot load a decorator. |
| Always import a Vitrant value in a schema file from `@vitrant/angular/server`, and a type with `import type`. | Node cannot load the main entry, which holds components. |
| Always give a block exactly one component file with the same base name. | Zero or two stop the build. |
| Always keep the block type stable after content uses it. | Stored content names the type. See [Schema changes](../core/content-model.md#schema-changes). |
| Never name a helper file `*.schema.ts`. | The build reads it as a schema. |

Put helpers of blocks in a subfolder such as `blocks/lib/`.

### The first block

The schema:

```ts file=src/app/blocks/heading.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'heading',
  label: 'Heading',
  schemaVersion: 1,
  category: 'text',
  description: 'A heading that splits the text of a page. It gets an anchor that other pages can link to.',
  useWhen: 'Use it to start a new part of a page. For the first line of a page use the hero.',
  synonyms: ['title', 'subheading', 'section title'],
  fields: {
    text: {
      type: 'text',
      label: 'Heading text',
      description: 'The words of the heading.',
      example: 'How we glaze a mug',
      inline: true,
      required: true,
      max: 120,
      semantics: { role: 'heading', level: 2, levelField: 'level' },
    },
    level: {
      type: 'enum',
      label: 'Size',
      description: 'A larger size for a main part, a smaller size for a part inside it.',
      options: ['2', '3', '4'],
      labels: { '2': 'Large', '3': 'Medium', '4': 'Small' },
      default: '2',
    },
  },
  translations: { de: { label: 'Überschrift', fields: { text: { label: 'Text der Überschrift' }, level: { label: 'Größe' } } } },
}

export default schema
```

The component:

File `src/app/blocks/heading.ts`:

```ts file=src/app/blocks/heading.ts
import { Component, computed, type InputSignal, input, type Signal } from '@angular/core'
import { type BlockContext, type BlockInputs, type ProjectedNode, VitrantField } from '@vitrant/angular'
import { isEditing, optionProp, textProp } from './lib/props.ts'

const LEVELS = ['2', '3', '4'] as const

@Component({
  selector: 'app-heading',
  imports: [VitrantField],
  template: `
    @if (text() || editing()) {
      @switch (level()) {
        @case ('3') {
          <h3 [id]="anchor()" [vitrantField]="'text'">{{ text() }}</h3>
        }
        @case ('4') {
          <h4 [id]="anchor()" [vitrantField]="'text'">{{ text() }}</h4>
        }
        @default {
          <h2 [id]="anchor()" [vitrantField]="'text'">{{ text() }}</h2>
        }
      }
    }
  `,
  styles: `
    :host {
      display: block;
    }
    h2,
    h3,
    h4 {
      /* ... the margin and line height of the headings */
    }
  `,
})
export class Heading implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly text: Signal<string> = computed(() => textProp(this.node(), 'text'))
  protected readonly level: Signal<(typeof LEVELS)[number]> = computed(() => optionProp(this.node(), 'level', LEVELS, '2'))
  protected readonly anchor: Signal<string | null> = computed(
    () => this.context().headings.find((heading) => heading.occurrenceId === this.context().occurrenceId)?.anchor ?? null,
  )
}
```

Block props are `unknown`. Read each one with a check. These helpers of your project do that.

```ts file=src/app/blocks/lib/props.ts
import type { BlockContext, ProjectedNode } from '@vitrant/angular'

/**
 * Reads a prop as text. A value that is no text reads as an empty text.
 */
export function textProp(node: ProjectedNode, key: string): string {
  const value = node.props[key]
  return typeof value === 'string' ? value : ''
}

/**
 * Reads a prop that names one of the options. Any other value reads as the fallback.
 */
export function optionProp<Option extends string>(node: ProjectedNode, key: string, options: readonly Option[], fallback: Option): Option {
  const value = node.props[key]
  return options.find((option) => option === value) ?? fallback
}

/**
 * Reads a prop as a flag. Only the value true is set.
 */
export function flagProp(node: ProjectedNode, key: string): boolean {
  return node.props[key] === true
}

/**
 * Returns true when the block is drawn for the editor. An inline field draws its element then, also when the field is empty.
 */
export function isEditing(context: BlockContext): boolean {
  return context.renderMode === 'edit'
}

/**
 * Returns true when the block is drawn for the editor or for a preview, where a draft shows.
 */
export function showsDraft(context: BlockContext): boolean {
  return context.renderMode !== 'production'
}

/**
 * Returns true when a rich text value shows something to a visitor: a text with content, or a document with a run of text that has some.
 * An editor clears a field by writing an empty text or an empty document, and a block must treat both like a missing value.
 */
export function hasRichText(value: unknown): boolean {
  if (typeof value === 'string') {
    return value.trim().length > 0
  }
  if (typeof value !== 'object' || value === null) {
    return false
  }
  const { text, content } = value as { readonly text?: unknown; readonly content?: unknown }
  return (typeof text === 'string' && text.trim().length > 0) || (Array.isArray(content) && content.some(hasRichText))
}

/**
 * Reads the title of the page from the properties of its entry: the published value on a page, and the draft value in the editor.
 */
export function pageTitle(context: BlockContext): string {
  const title = context.entry.properties['title']
  return typeof title === 'string' ? title : ''
}
```

The sample blocks write their own words with `blockCopy(locale, defaultLocale)`. It works like `siteCopy()`: one object for each language of the site, and the default language of the site for a language without one.

File `src/app/blocks/lib/copy.ts`. The gap holds the same words in the second language:

```ts file=src/app/blocks/lib/copy.ts
import type { SubmissionIssue } from '@vitrant/angular'
import { copyOf } from '../../copy/default-language.ts'

export type IssueWords = Readonly<Record<SubmissionIssue['code'], (issue: SubmissionIssue) => string>>

export interface BlockCopy {
  readonly issue: IssueWords
  readonly contents: string
  readonly contentsEmpty: string
  readonly more: string
  readonly showEmbed: (label: string) => string
  readonly embedConsent: (provider: string) => string
  readonly embedUnknown: string
  readonly send: string
  readonly sending: string
  readonly sent: string
  readonly formFailed: string
  readonly search: string
  readonly searching: string
  readonly searchFailed: string
  readonly searchUnavailable: string
  readonly noResults: (text: string) => string
  readonly draft: string
  // ... the word for a missing product
  readonly currentLanguage: string
  readonly currentCountry: string
  readonly unavailableHere: string
  readonly legacy: string
}

const ENGLISH: BlockCopy = {
  issue: {
    required: () => 'Fill in this field.',
    'too-long': (issue) => `Use ${issue.max} characters or fewer.`,
    'invalid-email': () => 'Enter an email address.',
    'invalid-phone': () => 'Enter a phone number.',
    'invalid-option': () => 'Choose one of the options.',
  },
  contents: 'On this page',
  contentsEmpty: 'Add headings to the page and the list of contents appears here.',
  more: 'Read more',
  showEmbed: (label) => `Show ${label}`,
  embedConsent: (provider) => `This content comes from ${provider}. It loads after you agree.`,
  embedUnknown: 'This address cannot be shown here.',
  send: 'Send',
  sending: 'Sending',
  sent: 'Thank you. We got your message.',
  formFailed: 'The message could not be sent. Try again.',
  search: 'Search',
  searching: 'Searching',
  searchFailed: 'The search failed. Try again.',
  searchUnavailable: 'The search is not available now.',
  noResults: (text) => `Nothing found for "${text}".`,
  draft: 'Draft',
  // ... the word for a missing product
  currentLanguage: 'Current language',
  currentCountry: 'Country',
  unavailableHere: 'Not available here',
  legacy: 'Old content that needs a new block',
}

// ... the German words of the blocks

const COPY: Readonly<Record<string, BlockCopy>> = { en: ENGLISH, de: GERMAN }

/**
 * Returns the words the blocks write themselves for a locale, by its language. A language without words reads the default language.
 */
export function blockCopy(locale: string, defaultLocale = ''): BlockCopy {
  return copyOf(COPY, locale, defaultLocale, ENGLISH)
}
```

The `translations` key of a block or template schema is another thing. It translates the labels that editors read, and the language of the editor's browser picks it. German (`de`) in the samples of these files is an example.

Every sample block in this file uses these two modules. Property by property, the full schema shape is in [Block schemas](../core/content-model.md#block-schemas).

### The inputs of a block

A block declares the inputs `node` and `context`. `BlockInputs` is the type of that pair. The adapter binds only the inputs that a component declares, so a block can declare one or none.

```ts
readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
readonly context: InputSignal<BlockContext> = input.required<BlockContext>()
```

`ProjectedNode`:

| Field | Meaning |
| --- | --- |
| `type`, `schemaVersion` | The block type and its version |
| `props` | The values of the fields, by field name. A field without a value is absent. |
| `slots` | The child nodes by slot name |
| `occurrenceId` | Unique id of this placement on the page. Use it for element ids. |
| `sourceNodeId`, `sourceEntryId` | The stored node and entry that it comes from |
| `editable` | False for content that belongs to another entry |
| `hiddenBy`, `conditionalOn` | Rules that hide the node. Outside edit mode a hidden node is not drawn. |
| `reference`, `unresolved` | Set on a reference node |
| `provisional` | True while a block is dragged in the editor |

`BlockContext`:

| Field | Type | Meaning |
| --- | --- | --- |
| `siteId` | string | The site |
| `locale` | string | The language of the page. Choose your own words with it. |
| `route` | string | The address of the page |
| `renderMode` | `'production'`, `'preview'`, `'edit'` | Where the block draws |
| `nodeId`, `occurrenceId` | string | Ids of this block |
| `headings` | list of `{ occurrenceId, anchor, level, text }` | The headings of the page, for anchors and a table of contents |
| `entry.properties` | record | The fields of the entry, such as its title. Published values on a page, draft values in the editor. |
| `experiments` | record | The part of each experiment on this page |
| `assetUrl(ref, options?)` | function | The address of an asset. `options`: `{ width?, format? }` |
| `resolveLink(ref)` | function | `{ href, external, rel? }`, or `undefined` for a link whose target does not exist |

The context is a stable object for the life of the block. Its values change in place. Read them inside `computed()` or the template.

A child component of a block that does not take inputs can inject the same values: `injectBlockContext()`, `injectBlockNode()` (a signal), and `injectRenderEnvironment()`. Each throws outside a block.

```ts file=src/app/blocks/lib/field-error.ts
import { Component, computed, inject, type Signal } from '@angular/core'
import { injectBlockContext, injectBlockNode } from '@vitrant/angular'
import { fieldIssueText } from './form-issues.ts'
import { FormIssuesState } from './form-issues-state.ts'
import { textProp } from './props.ts'

@Component({
  selector: 'app-field-error',
  template: `
    @if (text(); as message) {
      <p class="error" role="alert" [id]="id">{{ message }}</p>
    }
  `,
  // ... the styles of the field error
})
export class FieldError {
  private readonly state = inject(FormIssuesState, { optional: true })
  private readonly node = injectBlockNode()
  protected readonly id: string = fieldErrorId(injectBlockContext().occurrenceId)
  protected readonly text: Signal<string | undefined> = computed(() =>
    fieldIssueText(this.state?.byField() ?? {}, textProp(this.node(), 'name')),
  )
}

/**
 * Returns the id of the message under a field. The input names it in `aria-describedby`.
 */
export function fieldErrorId(occurrenceId: string): string {
  return `field-${occurrenceId}-error`
}
```

### The host element

The host element of your component is the element of the block. The adapter adds no wrapper. Choose the element with the selector:

| Selector | Markup | Use it when |
| --- | --- | --- |
| `app-heading` | `<app-heading>` | The block needs no special element. Set `:host { display: block }`. |
| `section[appHero]` | `<section apphero="">` | The block must be a semantic element, or it sits in a list or a table. |

In edit mode the adapter writes `data-vitrant-occurrence`, `data-vitrant-node`, and when it applies `data-vitrant-editable`, `data-vitrant-hidden`, and `data-vitrant-provisional` on the host element. Never write these attributes yourself, and never style with them.

A block may import `@angular/core`, `@angular/common`, and `@vitrant/angular`. A block must not use the Angular router, `@angular/ssr`, or `HttpClient`, and must not read a browser global in a constructor or a field. Use `afterNextRender()` or `afterRenderEffect()` for browser work.

### Inline fields

A field with `inline: true` in the schema (`text` or `richtext`) is typed in the page. Mark the element whose whole text is the field with `[vitrantField]="'fieldName'"`, and import `VitrantField`.

| Rule | Reason |
| --- | --- |
| Always write the property binding `[vitrantField]="'text'"`. | The static `vitrantField="text"` leaves the attribute `vitrantfield` in production markup. |
| Always draw the element in edit mode, also when the field is empty. | An empty field needs a place to click: `@if (text() \|\| editing())`. |
| Never put other content inside the marked element. | The editor replaces the whole text of the element. |
| Never trim, upper-case, or join the value in the template of a marked element. | The editor shows and saves what the element holds. Use CSS for the look. |
| Never put a marked element inside a `<button>` or a `<summary>` in edit mode. | A typed space presses it and ends the typing, see [The element of an inline field](../core/editing.md#the-element-of-an-inline-field). |
| Always add the CSS of [Empty fields](../core/editing.md#empty-fields) to `src/styles.css`. | The editor sets `display: inline-block` on an empty field, also on a heading or a table cell. |

The editor shows the field label as the placeholder of an empty field. See [Inline fields](../core/content-model.md#inline-fields) and [Inline editing](../core/editing.md#inline-editing).

### A component for each field type

This table maps each primitive field type to the value in `node.props` and to the Angular code that draws it. The field options are in [Field types](../core/content-model.md#field-types).

| Field type | Value in `props` | Draw it with |
| --- | --- | --- |
| `text` | string | `{{ value }}`, plus `[vitrantField]` when inline. For `multiline`, set `white-space: pre-line`. |
| `richtext` | rich text document, or an empty string. In the block harness, the example as a plain string | `*vitrantRichText`, see [Rich text](render.md#rich-text) |
| `number` | number | Check `typeof value === 'number'`, then format with `Intl.NumberFormat` and `context.locale` |
| `boolean` | boolean | `flagProp()`: only `true` is on |
| `enum` | one of `options` | `optionProp()` with a fallback, then `@switch` |
| `asset` | asset reference | `injectVitrantImage()` or `img[vitrantImage]`, plus `[vitrantField]` on the `img`, see [Images](render.md#images). For a file link: `context.assetUrl(ref)`. |
| `link` | link reference | `context.resolveLink(ref)`, then your link component. Draw no link for `undefined`. |
| `date` | ISO 8601 string | Format with `Intl.DateTimeFormat` and `context.locale`. For the `timeZone`, see below |
| `reference` | listing item or `null` on a published page, `{ entryId }` in some edit states | `isListingItem(value)`, see [References](templates.md#references) |
| `query` | `{ query, items }` after publish | See [Collections and listings](templates.md#collections-and-listings) |
| `table` | table value | `*vitrantTable`, see [Tables](render.md#tables) |
| `repeater` | list of objects, one per item | `@for` over the list. Read each key of an item with a check. |
| `form-destination` | The destination that the editor chose | Draw nothing. The API reads it when a form is sent. |
| Design field types (`color`, `scheme`, `background`, and others) | see core | [Field types](../core/content-model.md#field-types) |

The languages and countries of the site decide every format. Never write a fixed locale, currency, or time zone into your code. [Dates, numbers, and zones](../core/delivery/languages-countries.md#dates-numbers-and-zones) has the rules.

- Give `Intl` the whole `context.locale`. A tag such as `de-ch` then formats for that country.
- Format a date on the server and in the browser with the same time zone, or hydration finds two texts.
- A day without a time takes `timeZone: 'UTC'`. A time takes `timeZone: localeTimeZone(site, locale)`.
- Money takes `currencyOfLocale(injectVitrantConfig(), locale)` of `@vitrant/angular`. It returns nothing on a Global page. Then take the currency from a field of the block, or write the number alone.
- `injectVitrantConfig()` has the countries with their zones, but not the time zone of the site. A time on a Global page reads `UTC`, unless your server gives the page the `timeZone` of `describeSite()`.

File `src/app/blocks/lib/published-date.ts`:

```ts file=src/app/blocks/lib/published-date.ts
import { formatTagOf } from '@vitrant/angular'

export interface PublishedDate {
  readonly iso: string
  readonly text: string
}

/**
 * Reads a date property of an entry. The text writes the day for the language and country of the page, in UTC, so the server and
 * the browser write the same text. A value that is no date reads as nothing.
 */
export function publishedDateOf(value: unknown, locale: string): PublishedDate | undefined {
  if (typeof value !== 'string' || value.length === 0) {
    return undefined
  }
  const moment = new Date(value)
  if (Number.isNaN(moment.getTime())) {
    return undefined
  }
  return {
    iso: moment.toISOString().slice(0, 10),
    text: new Intl.DateTimeFormat(locale, { dateStyle: 'long', timeZone: 'UTC' }).format(moment),
  }
}

/**
 * Names the language and country a date of the page is written in: the language of the page and the country of the site.
 */
export function dateTagOf(country: string | undefined, locale: string): string {
  return formatTagOf({ country }, locale)
}
```

A menu item holds one link and can hold links of its own. File `src/app/blocks/menu-item.schema.ts`:

```ts file=src/app/blocks/menu-item.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'menu-item',
  label: 'Menu item',
  schemaVersion: 1,
  internal: true,
  description: 'One link in a menu. It can hold links of its own.',
  fields: {
    label: {
      type: 'text',
      label: 'Link text',
      description: 'The words of the link.',
      example: 'Mugs',
      inline: true,
      required: true,
      max: 40,
    },
    link: {
      type: 'link',
      label: 'Link',
      description: 'Where the link goes. Without a link the item is a title for the links under it.',
      semantics: { role: 'primaryLink' },
    },
  },
  slots: {
    items: { label: 'Links under this item', itemType: 'menu-item', max: 20, addLabel: 'Add link' },
  },
  titleField: 'label',
}

export default schema
```

Read a link like this:

```ts file=src/app/blocks/menu-item.ts
import { Component, computed, type InputSignal, inject, input, type Signal } from '@angular/core'
import type { ResolvedLink } from '@vitrant/angular'
import { type BlockContext, type BlockInputs, type ProjectedNode, VitrantField } from '@vitrant/angular'
import { AppSlot } from './lib/app-slot.ts'
import { isCurrentLink } from './lib/current-link.ts'
import { MENU_LEVEL } from './lib/menu-bar.ts'
import { isEditing, textProp } from './lib/props.ts'
import { SiteLink } from './lib/site-link.ts'

@Component({
  selector: 'div[appMenuItem]',
  imports: [AppSlot, VitrantField, SiteLink],
  providers: [{ provide: MENU_LEVEL, useFactory: () => inject(MENU_LEVEL, { skipSelf: true }) + 1 }],
  host: { '[attr.role]': "inList ? 'listitem' : null" },
  template: `
    @if (link(); as target) {
      <app-site-link [href]="target.href" [external]="target.external" [rel]="target.rel" [current]="current()">
        <span [vitrantField]="'label'">{{ label() }}</span>
      </app-site-link>
    } @else if (label() || editing()) {
      <span class="title" [vitrantField]="'label'">{{ label() }}</span>
    }
    @if (hasChildren() || editing()) {
      <div role="list" class="children">
        <ng-container *appSlot="'items'" />
      </div>
    }
  `,
  // ... the styles of the menu item
})
export class MenuItem implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  protected readonly inList: boolean = inject(MENU_LEVEL, { skipSelf: true }) > 0
  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly label: Signal<string> = computed(() => textProp(this.node(), 'label'))
  protected readonly hasChildren: Signal<boolean> = computed(() => (this.node().slots?.['items']?.length ?? 0) > 0)
  protected readonly link: Signal<ResolvedLink | undefined> = computed(() => {
    const ref = this.node().props['link']
    return typeof ref === 'object' && ref !== null
      ? this.context().resolveLink(ref as Parameters<BlockContext['resolveLink']>[0])
      : undefined
  })
  protected readonly current: Signal<boolean> = computed(() => {
    const target = this.link()
    return target !== undefined && isCurrentLink(this.context().route, target.href, target.external)
  })
}
```

The sample menu item uses `isCurrentLink()` and a `MENU_LEVEL` token of your project for the current page and the nesting.

```ts file=src/app/blocks/lib/current-link.ts
const ADDRESS_END = /[?#].*$/
const TRAILING_SLASHES = /\/+$/

/**
 * Cuts the query and the fragment off an address and the slashes off its end. The root stays "/".
 */
function pathOf(address: string): string {
  const path = address.replace(ADDRESS_END, '').replace(TRAILING_SLASHES, '')
  return path.length === 0 ? '/' : path
}

/**
 * Returns true when a link opens the page the visitor is on. The query and the fragment do not count, and a link to another
 * origin never does.
 */
export function isCurrentLink(route: string, href: string, external = false): boolean {
  return !external && route.length > 0 && href.startsWith('/') && pathOf(route) === pathOf(href)
}
```

```ts file=src/app/blocks/lib/menu-bar.ts
import { Injectable, InjectionToken, type Signal, signal, type WritableSignal } from '@angular/core'

export const MENU_LEVEL: InjectionToken<number> = new InjectionToken<number>('menu-level', { providedIn: 'root', factory: () => 0 })

@Injectable({ providedIn: 'root' })
export class MenuBar {
  private readonly current: WritableSignal<string | null> = signal<string | null>(null)
  readonly open: Signal<string | null> = this.current.asReadonly()

  /**
   * Opens a panel and closes the one that was open. A panel that is open closes.
   */
  toggle(id: string): void {
    this.current.update((open) => (open === id ? null : id))
  }

  /**
   * Closes a panel. A panel that is not open stays as it is.
   */
  close(id: string): void {
    this.current.update((open) => (open === id ? null : open))
  }
}
```

A value can be missing, wrong, or empty in a draft, also for a `required` field. Never assume a value. An editor clears a rich text with an empty string or an empty document: treat both as empty (`hasRichText()`).

A short block between other blocks, such as a table row or a menu link, gets the toolbar of the editor inside it, over its text. In edit mode, give it at least 48 px of space above the text with a class of your own. See [core/editing.md](../core/editing.md#the-toolbar-of-a-short-block).

### Slots and children

A slot holds child blocks. Declare it in the schema under `slots`, then draw it with `*vitrantSlot`. See [Slots](../core/content-model.md#slots) for the slot options.

| Form | Markup in production | Markup in edit mode |
| --- | --- | --- |
| `<ng-container *vitrantSlot="'items'" />` | The child blocks only | The child blocks inside `<vitrant-edit-box style="display: block">`, which carries the slot |
| `<ul [vitrantSlotContainer]="'items'"><ng-container *vitrantSlot="'items'; annotated: true" /></ul>` | `<ul>` with the child blocks | The same `<ul>` carries the slot. No extra element. |

Use the second form when an extra element breaks your layout or your HTML: inside `ul`, `ol`, `table`, a CSS grid, or a flex row. `annotated: true` means "my own container is marked, add no box". Always pair `annotated: true` with `[vitrantSlotContainer]` of the same slot name on the parent element. Without the pair the editor cannot drop blocks into the slot.

Put `*vitrantSlot` inside the container element, on an `<ng-container>`. An element with the directive creates the children after itself, not inside it.

The editor gives an empty slot element `display: block` and a minimum height of 40 px, and no width. Where the width of your container comes from its content, such as in a flex row, use the second form and set the width on your own class, such as `.language-list:empty { min-inline-size: 8rem; }`. [Language switch](site.md#language-switch) shows a list of this kind. A slot of width zero takes no click and no drop. Draw an empty container on the edit page only.

The structural directive needs the selector of the adapter, `vitrantSlot`. A project that wants its own selector uses `hostDirectives`. Do not use a subclass with an input alias: the alias overwrites the signal input.

```ts file=src/app/blocks/lib/app-slot.ts
import { Directive } from '@angular/core'
import { VitrantSlot } from '@vitrant/angular'

@Directive({
  selector: '[appSlot]',
  hostDirectives: [{ directive: VitrantSlot, inputs: ['vitrantSlot: appSlot', 'vitrantSlotAnnotated: appSlotAnnotated'] }],
})
export class AppSlot {}
```

A block with its own container:

```ts file=src/app/blocks/menu-column.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'menu-column',
  label: 'Menu column',
  schemaVersion: 1,
  category: 'navigation',
  description: 'A column of links with a title. It sits in a menu panel.',
  useWhen: 'Use it inside a menu panel to group links.',
  synonyms: ['link group'],
  placeholder: 'Add links to this column.',
  fields: {
    label: {
      type: 'text',
      label: 'Column title',
      description: 'The words above the links.',
      example: 'Tableware',
      inline: true,
      required: true,
      max: 40,
    },
  },
  slots: {
    items: { label: 'Links', itemType: 'menu-item', min: 1, max: 12, addLabel: 'Add link' },
  },
  titleField: 'label',
}

export default schema
```

```ts file=src/app/blocks/menu-column.ts
import { Component, computed, type InputSignal, inject, input, type Signal } from '@angular/core'
import { type BlockContext, type BlockInputs, type ProjectedNode, VitrantField, VitrantSlotContainer } from '@vitrant/angular'
import { AppSlot } from './lib/app-slot.ts'
import { MENU_LEVEL } from './lib/menu-bar.ts'
import { isEditing, textProp } from './lib/props.ts'

@Component({
  selector: 'div[appMenuColumn]',
  imports: [AppSlot, VitrantField, VitrantSlotContainer],
  providers: [{ provide: MENU_LEVEL, useFactory: () => inject(MENU_LEVEL, { skipSelf: true }) + 1 }],
  template: `
    @if (label() || editing()) {
      <p class="title" [vitrantField]="'label'">{{ label() }}</p>
    }
    <div role="list" [vitrantSlotContainer]="'items'">
      <ng-container *appSlot="'items'; annotated: true" />
    </div>
  `,
  // ... the styles of the menu column
})
export class MenuColumn implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly label: Signal<string> = computed(() => textProp(this.node(), 'label'))
}
```

Edge cases of a slot:

| Case | What happens |
| --- | --- |
| Empty slot | Nothing in production. In edit mode the editor shows an add control in the box or in your container. |
| A slot that the schema does not declare | The slot draws nothing. |
| Child blocks that are hidden by rules | Not drawn in production, marked in edit mode. |
| A block that hides its children, such as a closed menu panel | Show it in edit mode (`renderMode === 'edit'`), or the editor cannot reach the children. |

To draw a list of nodes yourself, use `*vitrantNodeList="nodes"`. It works inside a block only. Most projects use slots.

### The block registry

The build writes `src/generated/vitrant-registry.ts` from the block pairs. You use it as it is. `createBlockRegistry()` and `mergeBlockRegistries()` exist for tests, and for a project that adds components that it does not write in the block folder. In this sample, `LegacyPromo` is such a component of your own, in `src/app/legacy-promo.ts`:

```ts
import { createBlockRegistry, mergeBlockRegistries, provideVitrantBlocks } from '@vitrant/angular'
import { vitrantRegistry } from '../generated/vitrant-registry'
import { LegacyPromo } from './legacy-promo'

export const blockProviders = provideVitrantBlocks(mergeBlockRegistries(vitrantRegistry, createBlockRegistry({ 'legacy-promo': LegacyPromo })))
```

A lookup uses own keys only, so a type named `constructor` is unknown. A later registry wins.

### An unknown block and a failed block

| Case | Production | Edit mode |
| --- | --- | --- |
| A node type that the registry does not have | Nothing | `<vitrant-placeholder>` with `Unknown block type "<type>"` |
| A placed variant that cannot be shown | Nothing | `<vitrant-placeholder>` with [a sentence that says what to do](../core/editing.md#what-differs-from-the-production-render) |
| A block that throws in its constructor, template, or a lifecycle hook | The host element is removed. The error goes to `ErrorHandler` once. The other blocks draw. | `<vitrant-placeholder>` with `Block "<type>" failed to render.` |
| The quarantine block | Nothing | Your quarantine component, when you write one |

A new version of a node clears its failure. The server passes the ids of failed blocks to the browser, so hydration keeps the siblings.

Vitrant moves content of a removed block type into the quarantine block. Write a component for it, so that editors see what was there.

```ts file=src/app/blocks/quarantine.schema.ts
import { type BlockSchema, QUARANTINE_BLOCK_SCHEMA } from '@vitrant/angular/server'

const schema: BlockSchema = QUARANTINE_BLOCK_SCHEMA

export default schema
```

```ts file=src/app/blocks/quarantine.ts
import { Component, computed, type InputSignal, input, type Signal } from '@angular/core'
import type { BlockContext, BlockInputs, ProjectedNode } from '@vitrant/angular'
import { injectDefaultLanguage } from '../copy/default-language.ts'
import { blockCopy } from './lib/copy.ts'
import { isEditing, textProp } from './lib/props.ts'

@Component({
  selector: 'div[appQuarantine]',
  template: `
    @if (editing()) {
      <p class="title">{{ copy().legacy }}</p>
      @if (reason()) {
        <p>{{ reason() }}</p>
      }
      <p class="origin">{{ origin() }} ({{ context().nodeId }})</p>
    }
  `,
  // ... the styles of the quarantine block
})
export class Quarantine implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  private readonly defaultLanguage = injectDefaultLanguage()
  protected readonly copy = computed(() => blockCopy(this.context().locale, this.defaultLanguage))
  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly origin: Signal<string> = computed(() => textProp(this.node(), 'origin'))
  protected readonly reason: Signal<string> = computed(() => textProp(this.node(), 'reason'))
}
```

### Example images for the block picker

The block picker shows one image per block. Put images into `public/_vitrant/examples/`, named after the block type with every `/` replaced by `__`, with the suffix `.webp` or `.png`, for example `heading.webp`. The build records the files that it finds. A schema can also name an image in `example`. See [Guidance and example images](../core/content-model.md#guidance-and-example-images).

To verify a block: run `ng serve`, open `/_vitrant/harness?block=<type>`, then add the block to a page in the editor. The block shows, its inline fields are typable, and its slots accept blocks.
