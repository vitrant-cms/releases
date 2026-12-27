# Angular: render content

This file is one of the topic files of the Angular docs. Read [setup.md](setup.md) first. [llms.txt](../llms.txt) says when to read each file.

## Contents

- [Render content](#render-content)

## Render content

Read this when a block draws rich text, a table, an image, an embed, or a form.

### Rich text

`<ng-container *vitrantRichText="value; components: map" />` draws a rich text value. It adds no element of its own. Without `components` it uses `DEFAULT_RICH_TEXT_COMPONENTS`.

```ts file=src/app/blocks/text.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'text',
  label: 'Text',
  schemaVersion: 2,
  category: 'text',
  description: 'Running text with paragraphs, lists, quotes, and links.',
  useWhen: 'Use it for any text longer than one line.',
  synonyms: ['paragraph', 'copy', 'body text'],
  placeholder: 'Write the text of this block.',
  fields: {
    body: {
      type: 'richtext',
      label: 'Body text',
      description: 'Use bold, italic, and links where they help the reader.',
      example: 'Each cup is dried for a week before it goes into the kiln.',
      nodes: ['paragraph', 'heading', 'bulletList', 'orderedList', 'listItem', 'blockquote', 'hardBreak'],
      marks: ['bold', 'italic', 'code', 'link'],
      headingLevels: [3, 4],
      semantics: { role: 'body' },
    },
  },
  translations: {
    de: { label: 'Text', description: 'Fließtext mit Absätzen, Listen, Zitaten und Links.', fields: { body: { label: 'Text' } } },
  },
}

export default schema
```

```ts file=src/app/blocks/text.ts
import { Component, computed, type InputSignal, input, type Signal } from '@angular/core'
import type { BlockContext, BlockInputs, ProjectedNode } from '@vitrant/angular'
import { VitrantRichText } from '@vitrant/angular'
import { hasRichText, isEditing } from './lib/props.ts'
import { PROSE_COMPONENTS } from './lib/prose.ts'

@Component({
  selector: 'div[appText]',
  imports: [VitrantRichText],
  template: `
    @if (filled() || editing()) {
      <ng-container *vitrantRichText="body(); components: prose" />
    }
  `,
  // ... the styles of the text block
})
export class TextBlock implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  protected readonly prose = PROSE_COMPONENTS
  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly body: Signal<unknown> = computed(() => this.node().props['body'])
  protected readonly filled: Signal<boolean> = computed(() => hasRichText(this.body()))
}
```

In your project, make `body` inline, so an editor can type a one-line text on the page and a click on a longer one opens the panel. Add `inline: true` to the field, put `*vitrantRichText` inside a `<div [vitrantField]="'body'">`, and import `VitrantField`.

A map has `nodes` and `marks`. Each entry is a name from `VITRANT_TAGS` or a component of yours. A map is the whole map: a type that it leaves out draws only its children. Spread the default map to keep the defaults.

| Type | Default | Inputs of a component |
| --- | --- | --- |
| node `paragraph` | `p` | none |
| node `heading` | `h1` to `h6` by level | `level` |
| node `bulletList`, `orderedList`, `listItem` | `ul`, `ol`, `li` | none |
| node `blockquote`, `hardBreak` | `blockquote`, `br` | none |
| mark `bold`, `italic`, `underline`, `strike`, `code` | `strong`, `em`, `u`, `s`, `code` | none |
| mark `link` | `a` | `href` |

`VITRANT_TAGS` is: `p`, `div`, `span`, `section`, `blockquote`, `h1`, `h2`, `h3`, `h4`, `h5`, `h6`, `ul`, `ol`, `li`, `strong`, `b`, `em`, `i`, `u`, `s`, `del`, `code`, `mark`, `small`, `sub`, `sup`, `a`, `br`, `table`, `caption`, `thead`, `tbody`, `tr`, `th`, `td`. Another name throws.

A component of a map draws its children with `<ng-container *vitrantChildren />`. Never use `<ng-content />`: the server render then fails with `NG0503`. A component gets only the inputs that it declares.

A link with an unsafe address, such as `javascript:`, draws as plain text. Text always goes through Angular text binding, never through `innerHTML`.

This map sends links through the link component of the site, and draws table cells with their alignment.

```ts file=src/app/blocks/lib/prose.ts
import { Component, computed, type InputSignal, input, type Signal } from '@angular/core'
import {
  DEFAULT_RICH_TEXT_COMPONENTS,
  DEFAULT_TABLE_COMPONENTS,
  type RichTextComponents,
  type TableComponents,
  VitrantChildren,
} from '@vitrant/angular'
import { SiteLink } from './site-link.ts'

const EXTERNAL_ADDRESS = /^[a-z][a-z0-9+.-]*:/i

/**
 * Returns true when the address of a link in a text leaves the site: it has a scheme, such as https: or mailto:.
 */
export function leavesTheSite(href: string): boolean {
  return EXTERNAL_ADDRESS.test(href) || href.startsWith('//')
}

@Component({
  selector: 'app-prose-link',
  imports: [VitrantChildren, SiteLink],
  template: `<app-site-link [href]="href()" [external]="external()"><ng-container *vitrantChildren /></app-site-link>`,
})
export class ProseLink {
  readonly href: InputSignal<string> = input.required<string>()
  protected readonly external: Signal<boolean> = computed(() => leavesTheSite(this.href()))
}

@Component({
  selector: 'th[appHeaderCell]',
  imports: [VitrantChildren],
  template: '<ng-container *vitrantChildren />',
  host: { '[class.is-center]': "align() === 'center'", '[class.is-end]': "align() === 'end'", '[attr.scope]': 'scope()' },
  // ... the styles of the header cell
})
export class HeaderCell {
  readonly scope: InputSignal<string | undefined> = input<string | undefined>(undefined)
  readonly align: InputSignal<string | undefined> = input<string | undefined>(undefined)
}

@Component({
  selector: 'td[appCell]',
  imports: [VitrantChildren],
  template: '<ng-container *vitrantChildren />',
  host: { '[class.is-center]': "align() === 'center'", '[class.is-end]': "align() === 'end'" },
  // ... the styles of the cell
})
export class Cell {
  readonly align: InputSignal<string | undefined> = input<string | undefined>(undefined)
}

export const PROSE_COMPONENTS: RichTextComponents = {
  nodes: { ...DEFAULT_RICH_TEXT_COMPONENTS.nodes },
  marks: { ...DEFAULT_RICH_TEXT_COMPONENTS.marks, link: ProseLink },
}

export const TABLE_COMPONENTS: TableComponents = {
  ...DEFAULT_TABLE_COMPONENTS,
  headerCell: HeaderCell,
  cell: Cell,
  richText: PROSE_COMPONENTS,
}
```

### Tables

Cells of a `table` field are never typed on the canvas. The editor fills them in the panel, or pastes them from a spreadsheet. When a task needs cells that are typed on the page, build a table block with a slot of row blocks on a `tbody` (`[vitrantSlotContainer]="'rows'"` and `*vitrantSlot` with `annotated: true`), and a row block whose host is a `tr` with one inline `text` field in each `td`. Your code then fixes the columns. The toolbar of a selected row can cover a cell, see [core/editing.md](../core/editing.md#the-toolbar-of-a-short-block).

`<ng-container *vitrantTable="value; components: map" />` draws a table value. The parts of a table map are `table`, `caption`, `head`, `body`, `row`, `headerCell`, `cell`, and `richText` (the rich text map for cell content). Without `components` it uses `DEFAULT_TABLE_COMPONENTS`.

| Part | Default | Inputs of a component |
| --- | --- | --- |
| `headerCell` | `th` with `scope` | `scope`, `align` |
| `cell` | `td` | `align` |
| Others | The matching tag | none |

| Rule | Reason |
| --- | --- |
| Always give a table component an attribute selector on the real element, such as `th[appHeaderCell]`. | The browser moves an unknown element out of a table, and hydration fails. |
| Always use components for `headerCell` and `cell` when the editor can align columns. | A tag from `VITRANT_TAGS` draws no alignment, because the adapter writes no class and no style. |

File `src/app/blocks/table.ts`:

```ts file=src/app/blocks/table.ts
import { Component, computed, type InputSignal, input, type Signal } from '@angular/core'
import {
  type BlockContext,
  type BlockInputs,
  isTableValue,
  type ProjectedNode,
  type TableValue,
  VitrantField,
  VitrantTable,
} from '@vitrant/angular'
import { isEditing, textProp } from './lib/props.ts'
import { TABLE_COMPONENTS } from './lib/prose.ts'

@Component({
  selector: 'figure[appTable]',
  imports: [VitrantField, VitrantTable],
  template: `
    @if (title() || editing()) {
      <figcaption [vitrantField]="'title'">{{ title() }}</figcaption>
    }
    @if (table(); as value) {
      @if (value.caption) {
        <p class="table-caption">{{ value.caption }}</p>
      }
      <div class="table-scroll" tabindex="0">
        <ng-container *vitrantTable="{ columns: value.columns, rows: value.rows }; components: components" />
      </div>
    }
  `,
  styles: `
    /* ... the styles of the table block */
  `,
})
export class TableBlock implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  protected readonly components = TABLE_COMPONENTS
  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly title: Signal<string> = computed(() => textProp(this.node(), 'title'))
  protected readonly table: Signal<TableValue | undefined> = computed(() => {
    const value = this.node().props['table']
    return isTableValue(value) && value.columns.length > 0 ? value : undefined
  })
}
```

The sample draws the caption outside the box that scrolls. Put the table style of [core/editing.md](../core/editing.md#wide-tables) into your global stylesheet. `*vitrantTable` draws nothing for a value that is no table.

In the editor, a table of more than 200 rows can have more than one `<tbody>`, so style the rows and the cells, not the `<tbody>`. Give `*vitrantTable` the row objects of `node().props`. If your block builds new row objects, the editor draws the whole table again after each edit. Read data that changes in a cell component from a signal, so a long table shows it.

### Images

`injectVitrantImage(reference, options?)` returns a signal of `VitrantImage`, or `undefined` for a value that is no asset. You draw the `img` and mark it with `[vitrantField]`, see [Mark the element of an image field](#mark-the-element-of-an-image-field). `sizes` describes the layout of the sample. Do not copy the value: give the real width of the image in your layout.

| Option | Type | Default | Effect |
| --- | --- | --- | --- |
| `widths` | number list | The widths of the block schema, else the default widths | Widths in `srcset` |
| `sizes` | string | `100vw` | The `sizes` attribute |
| `format` | asset format | The format of the reference | Output format |
| `alt` | string | The `alt` of the reference, then of the media library, then empty | Alternative text |
| `loading` | `lazy` or `eager` | `lazy` | Use `eager` for the image at the top of the page |

`VitrantImage` has `reference`, `attributes` (`src`, `srcset`, `sizes`, `alt`, `width`, `height`, `loading`, `decoding`), `placeholder` (`colour`, `dataUri?`), and `focal` (`x` and `y` from 0 to 1).

```ts file=src/app/blocks/hero.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'hero',
  label: 'Hero',
  schemaVersion: 2,
  category: 'layout',
  description: 'A large opening for a page: a headline, a short intro, one button, and a picture.',
  useWhen: 'Use it once at the top of a page, before the text.',
  synonyms: ['banner', 'masthead', 'opening'],
  placeholder: 'Write a headline for this hero.',
  fields: {
    headline: {
      type: 'text',
      label: 'Headline',
      description: 'The main line of the page. Without it the hero shows the title of the page.',
      example: 'Cups that last a lifetime',
      inline: true,
      max: 90,
      semantics: { role: 'heading', level: 1 },
    },
    intro: {
      type: 'text',
      label: 'Intro',
      description: 'Two or three sentences under the headline.',
      example: 'We throw every mug by hand in our studio in Moosbach.',
      inline: true,
      multiline: true,
      max: 300,
      semantics: { role: 'summary' },
    },
    cta: {
      type: 'link',
      label: 'Button link',
      description: 'Where the button goes.',
      kinds: ['internal', 'external'],
      semantics: { role: 'primaryLink' },
    },
    ctaLabel: {
      type: 'text',
      label: 'Button text',
      description: 'The words on the button. Without them the button says "Read more".',
      example: 'See the mugs',
      max: 40,
    },
    image: {
      type: 'asset',
      label: 'Picture',
      description: 'A photo of the studio or of a piece. Set the focal point in the media library.',
      accept: ['image'],
      semantics: { role: 'media' },
    },
    imageAlt: {
      type: 'text',
      label: 'Picture description',
      description: 'What the picture shows, for a visitor who cannot see it. Leave it empty to use the text of the media library.',
      example: 'A potter shapes a mug on the wheel',
      max: 160,
      semantics: { role: 'alt' },
    },
  },
  sections: [
    { key: 'words', label: 'Words', fields: ['headline', 'intro'] },
    { key: 'button', label: 'Button', fields: ['cta', 'ctaLabel'] },
    { key: 'picture', label: 'Picture', fields: ['image', 'imageAlt'] },
  ],
  breakpoints: [640, 1024, 1536, 2560],
  translations: {
    de: {
      label: 'Aufmacher',
      description: 'Der große Anfang einer Seite: Überschrift, kurzer Einleitungstext, ein Knopf und ein Bild.',
      useWhen: 'Einmal oben auf der Seite, vor dem Text.',
      synonyms: ['Banner', 'Kopfbereich'],
      fields: {
        headline: { label: 'Überschrift' },
        intro: { label: 'Einleitung' },
        cta: { label: 'Link des Knopfs' },
        ctaLabel: { label: 'Text des Knopfs' },
        image: { label: 'Bild' },
        imageAlt: { label: 'Bildbeschreibung' },
      },
    },
  },
}

export default schema
```

```ts file=src/app/blocks/hero.ts
import { Component, computed, type InputSignal, input, type Signal } from '@angular/core'
import type { ResolvedLink } from '@vitrant/angular'
import { type BlockContext, type BlockInputs, injectVitrantImage, type ProjectedNode, VitrantField } from '@vitrant/angular'
import { injectDefaultLanguage } from '../copy/default-language.ts'
import { blockCopy } from './lib/copy.ts'
import { type ImageProperties, imagePropertiesOf } from './lib/image-style.ts'
import { isEditing, pageTitle, textProp } from './lib/props.ts'
import { SiteLink } from './lib/site-link.ts'

@Component({
  selector: 'section[appHero]',
  imports: [VitrantField, SiteLink],
  template: `
    <div class="copy">
      @if (headline() || editing()) {
        <h1 [vitrantField]="'headline'">{{ headline() }}</h1>
      }
      @if (intro() || editing()) {
        <p class="intro" [vitrantField]="'intro'">{{ intro() }}</p>
      }
      @if (cta(); as link) {
        <p class="action">
          <app-site-link [href]="link.href" [external]="link.external" [rel]="link.rel" variant="button">{{ ctaLabel() }}</app-site-link>
        </p>
      }
    </div>
    @if (image(); as drawn) {
      <img
        class="picture"
        [vitrantField]="'image'"
        [attr.src]="drawn.attributes.src"
        [attr.srcset]="drawn.attributes.srcset"
        [attr.sizes]="drawn.attributes.sizes"
        [attr.alt]="drawn.attributes.alt"
        [attr.width]="drawn.attributes.width"
        [attr.height]="drawn.attributes.height"
        [attr.loading]="drawn.attributes.loading"
        [style.--focal-x]="properties().focalX"
        [style.--focal-y]="properties().focalY"
        [style.--placeholder]="properties().placeholder"
      />
    }
  `,
  // ... the styles of the hero
})
export class Hero implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly headline: Signal<string> = computed(() => textProp(this.node(), 'headline') || pageTitle(this.context()))
  protected readonly intro: Signal<string> = computed(() => textProp(this.node(), 'intro'))
  private readonly defaultLanguage = injectDefaultLanguage()
  protected readonly ctaLabel: Signal<string> = computed(
    () => textProp(this.node(), 'ctaLabel') || blockCopy(this.context().locale, this.defaultLanguage).more,
  )
  protected readonly cta: Signal<ResolvedLink | undefined> = computed(() => {
    const ref = this.node().props['cta']
    return typeof ref === 'object' && ref !== null
      ? this.context().resolveLink(ref as Parameters<BlockContext['resolveLink']>[0])
      : undefined
  })
  protected readonly image = injectVitrantImage(
    computed(() => this.node().props['image']),
    computed(() => ({
      alt: textProp(this.node(), 'imageAlt') || undefined,
      sizes: '(min-width: 64rem) 50vw, 100vw',
      loading: 'eager' as const,
    })),
  )
  protected readonly properties: Signal<ImageProperties> = computed(() => imagePropertiesOf(this.image()))
}
```

In your project, make `ctaLabel` inline, because an editor sees it as the button text. Add `inline: true` to the field, and wrap the text of the link in `<span [vitrantField]="'ctaLabel'">`. In edit mode, show the stored value alone, without the fallback.

The directive `img[vitrantImage]` writes the attributes for you. Pass options in `[vitrantImageOptions]`. For a value that is no asset it writes nothing, but Angular writes `src=""`, so draw the `img` inside `@if`.

File `src/app/blocks/promo-tile.schema.ts`:

```ts file=src/app/blocks/promo-tile.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'promo-tile',
  label: 'Promo tile',
  schemaVersion: 1,
  category: 'navigation',
  description: 'A picture with a short text and a link. It points to one page.',
  useWhen: 'Use it in a menu panel or on a page to point to one page with a picture.',
  synonyms: ['teaser', 'card', 'feature'],
  placeholder: 'Choose a picture and a link for this tile.',
  fields: {
    image: {
      type: 'asset',
      label: 'Picture',
      description: 'A picture in landscape format. Set the focal point in the media library.',
      accept: ['image'],
      semantics: { role: 'media' },
    },
    eyebrow: {
      type: 'text',
      label: 'Small line',
      description: 'A few words above the title.',
      example: 'New',
      max: 30,
    },
    label: {
      type: 'text',
      label: 'Tile title',
      description: 'The main words of the tile.',
      example: 'The spring glaze',
      max: 60,
      semantics: { role: 'none' },
    },
    text: {
      type: 'text',
      label: 'Short text',
      description: 'One or two sentences.',
      example: 'Soft green, fired twice.',
      inline: true,
      multiline: true,
      max: 160,
      semantics: { role: 'summary' },
    },
    link: {
      type: 'link',
      label: 'Link',
      description: 'The page the tile opens.',
      required: true,
      semantics: { role: 'primaryLink' },
    },
    linkLabel: {
      type: 'text',
      label: 'Link text',
      description: 'The words of the link. Without them the link says "Read more".',
      example: 'See the glaze',
      max: 40,
    },
  },
  breakpoints: [320, 480, 640],
  titleField: 'label',
}

export default schema
```

File `src/app/blocks/promo-tile.ts`:

```ts file=src/app/blocks/promo-tile.ts
import { Component, computed, type InputSignal, input, type Signal } from '@angular/core'
import type { ResolvedLink } from '@vitrant/angular'
import {
  type BlockContext,
  type BlockInputs,
  injectVitrantImage,
  type ProjectedNode,
  VitrantField,
  VitrantImageElement,
} from '@vitrant/angular'
import { injectDefaultLanguage } from '../copy/default-language.ts'
import { blockCopy } from './lib/copy.ts'
import { type ImageProperties, imagePropertiesOf } from './lib/image-style.ts'
import { isEditing, textProp } from './lib/props.ts'
import { SiteLink } from './lib/site-link.ts'

@Component({
  selector: 'article[appPromoTile]',
  imports: [VitrantField, VitrantImageElement, SiteLink],
  template: `
    @if (image()) {
      <img
        class="picture"
        [vitrantField]="'image'"
        [vitrantImage]="node().props['image']"
        [vitrantImageOptions]="{ sizes: '(min-width: 40rem) 20rem, 100vw' }"
        [style.--focal-x]="properties().focalX"
        [style.--focal-y]="properties().focalY"
        [style.--placeholder]="properties().placeholder"
      />
    }
    <div class="body">
      @if (eyebrow()) {
        <p class="eyebrow">{{ eyebrow() }}</p>
      }
      @if (label()) {
        <h3>{{ label() }}</h3>
      }
      @if (text() || editing()) {
        <p class="text" [vitrantField]="'text'">{{ text() }}</p>
      }
      @if (link(); as target) {
        <app-site-link [href]="target.href" [external]="target.external" [rel]="target.rel">{{ linkLabel() }}</app-site-link>
      }
    </div>
  `,
  // ... the styles of the promo tile
})
export class PromoTile implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  protected readonly image = injectVitrantImage(computed(() => this.node().props['image']))
  protected readonly properties: Signal<ImageProperties> = computed(() => imagePropertiesOf(this.image()))
  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly eyebrow: Signal<string> = computed(() => textProp(this.node(), 'eyebrow'))
  protected readonly label: Signal<string> = computed(() => textProp(this.node(), 'label'))
  protected readonly text: Signal<string> = computed(() => textProp(this.node(), 'text'))
  private readonly defaultLanguage = injectDefaultLanguage()
  protected readonly linkLabel: Signal<string> = computed(
    () => textProp(this.node(), 'linkLabel') || blockCopy(this.context().locale, this.defaultLanguage).more,
  )
  protected readonly link: Signal<ResolvedLink | undefined> = computed(() => {
    const ref = this.node().props['link']
    return typeof ref === 'object' && ref !== null
      ? this.context().resolveLink(ref as Parameters<BlockContext['resolveLink']>[0])
      : undefined
  })
}
```

The focal point and the placeholder colour become CSS custom properties, so a block writes no inline rule.

```ts file=src/app/blocks/lib/image-style.ts
import type { VitrantImage } from '@vitrant/angular'

export interface ImageProperties {
  readonly focalX: string | null
  readonly focalY: string | null
  readonly placeholder: string | null
}

/**
 * Turns the focal point and the placeholder colour of an image into the values of three custom properties. The style sheet of a
 * block reads them, so no block writes a rule inline.
 */
export function imagePropertiesOf(image: VitrantImage | undefined): ImageProperties {
  const percent = (fraction: number): string => `${Math.round(fraction * 1000) / 10}%`
  return {
    focalX: image?.focal === undefined ? null : percent(image.focal.x),
    focalY: image?.focal === undefined ? null : percent(image.focal.y),
    placeholder: image?.placeholder?.colour ?? null,
  }
}
```

Declare the widths of your layout in the schema (`breakpoints`), so the API serves them. Give the application the width table of the manifest. Then an image asks only for widths that the API serves. The API refuses other widths with 400.

```ts file=src/app/components/image-widths.ts
import { isPlatformServer } from '@angular/common'
import {
  type EnvironmentProviders,
  inject,
  makeEnvironmentProviders,
  makeStateKey,
  PLATFORM_ID,
  provideAppInitializer,
  TransferState,
} from '@angular/core'
import { type ImageWidthTable, imageWidthTable, type Manifest, provideVitrantImageWidths } from '@vitrant/angular'

const WIDTHS_KEY = makeStateKey<ImageWidthTable>('site-image-widths')
const NO_WIDTHS: ImageWidthTable = { allowed: [], blocks: {} }
const held: { table: ImageWidthTable } = { table: NO_WIDTHS }

const heldTable: ImageWidthTable = {
  get allowed() {
    return held.table.allowed
  },
  get blocks() {
    return held.table.blocks
  },
}

/**
 * Builds the width table of the images from the manifest the build wrote. The generated module holds the manifest as plain data, so its
 * type is wider than `Manifest`.
 */
export function widthTableOf(manifest: object): ImageWidthTable {
  return imageWidthTable(manifest as Manifest)
}

/**
 * Gives the application the width policy of the blocks, so an image asks the API only for widths it serves. The server reads the manifest
 * and passes the table on in the transfer state, so a visitor's browser never loads the manifest. A page the browser renders alone loads it.
 */
export function provideSiteImageWidths(load: () => Promise<object>): EnvironmentProviders {
  return makeEnvironmentProviders([
    provideAppInitializer(async () => {
      const transfer = inject(TransferState)
      const server = isPlatformServer(inject(PLATFORM_ID))
      const carried = transfer.get(WIDTHS_KEY, undefined)
      held.table = carried ?? widthTableOf(await load())
      if (server) {
        transfer.set(WIDTHS_KEY, held.table)
      }
    }),
    provideVitrantImageWidths(heldTable),
  ])
}
```

Use either `img[vitrantImage]` or `NgOptimizedImage` on one element, never both. For `NgOptimizedImage` features such as `priority`, pass the attributes of `injectVitrantImage()` to `ngSrc` and `ngSrcset`.

### Mark the element of an image field

Mark the element that shows an image field with `[vitrantField]="'image'"`, where `image` is the key of the field, and import `VitrantField`. The samples of [Images](#images) do it. The mark makes the picture selectable on the canvas. It also lets the **Edit photo** dialog show the picture in the frame that the page draws it in, with the `object-fit` and `object-position` of the element.

| Rule | Reason |
| --- | --- |
| Mark the `img`, the `picture`, or the `video`. | The page reports the box of the marked element, and for these three also its `object-fit` and `object-position`. |
| For a CSS background, mark the element that shows it. | The dialog then assumes `cover` and uses the focal point. |
| Always write the property binding `[vitrantField]="'image'"`. | The static `vitrantField="image"` leaves the attribute `vitrantfield` in production markup. |
| Mark only an image field of the block itself. | A picture of another entry, such as the cover of an article in a list, is not a field of this block. |
| When the block draws a placeholder for an empty image field in edit mode, mark the placeholder. | The editor can then select the field and open the dialog. |

The mark exists only in edit mode, so the production markup stays clean. Without the mark, the dialog says `The page does not mark this picture. This view cannot show where the picture sits on the page. Ask your developer to mark it.`

### Embeds

`injectVitrantEmbed(address, options?)` turns an address of a video or a map into a signal of `VitrantEmbed`. `options`: `{ title?, loading? }`.

| `state` | Meaning | Draw |
| --- | --- | --- |
| `unknown` | No provider handles the address | Nothing live. A hint in edit mode. |
| `consent` | The provider needs consent | A button that calls `embed().grant()` |
| `granted` | The frame may load | `<iframe [vitrantEmbedFrame]="embed().frame">` |

The other fields are `provider`, `label`, and `aspect` (`[width, height]`). The server render and the first browser render say `consent` for a provider that needs consent, so both match.

```ts file=src/app/blocks/embed.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'embed',
  label: 'Embedded video or map',
  schemaVersion: 1,
  category: 'media',
  description: 'A video or a map from another site. It loads only after the visitor agrees.',
  useWhen: 'Use it for a video or a map. For a picture use the hero or the promo tile.',
  synonyms: ['iframe', 'youtube', 'external frame'],
  placeholder: 'Paste the address of a video or a map.',
  fields: {
    url: {
      type: 'text',
      label: 'Address',
      description: 'The address of the video or the map, as the site shows it in the browser.',
      example: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
      validators: ['embed-url'],
      required: true,
      max: 500,
    },
    title: {
      type: 'text',
      label: 'Title',
      description: 'What the frame is about. A screen reader reads it before the frame.',
      example: 'The kiln on a firing day',
      max: 120,
      semantics: { role: 'alt' },
    },
    caption: {
      type: 'text',
      label: 'Caption',
      description: 'Shown under the frame.',
      example: 'A firing takes about twelve hours.',
      inline: true,
      max: 200,
      semantics: { role: 'caption' },
    },
  },
}

export default schema
```

```ts file=src/app/blocks/embed.ts
import { Component, computed, type InputSignal, input, type Signal } from '@angular/core'
import {
  type BlockContext,
  type BlockInputs,
  injectVitrantEmbed,
  type ProjectedNode,
  type VitrantEmbed,
  VitrantEmbedFrameElement,
  VitrantField,
} from '@vitrant/angular'
import { injectDefaultLanguage } from '../copy/default-language.ts'
import { blockCopy } from './lib/copy.ts'
import { isEditing, textProp } from './lib/props.ts'

@Component({
  selector: 'figure[appEmbed]',
  imports: [VitrantEmbedFrameElement, VitrantField],
  template: `
    @switch (embed().state) {
      @case ('granted') {
        <div class="frame" [style.--aspect]="aspect()">
          <iframe [vitrantEmbedFrame]="embed().frame"></iframe>
        </div>
      }
      @case ('consent') {
        <div class="consent">
          <p>{{ copy().embedConsent(label()) }}</p>
          <button type="button" (click)="embed().grant()">{{ copy().showEmbed(label()) }}</button>
        </div>
      }
      @default {
        @if (editing()) {
          <p class="consent">{{ copy().embedUnknown }}</p>
        }
      }
    }
    @if (caption() || editing()) {
      <figcaption [vitrantField]="'caption'">{{ caption() }}</figcaption>
    }
  `,
  // ... the styles of the embed block
})
export class Embed implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  private readonly defaultLanguage = injectDefaultLanguage()
  protected readonly copy = computed(() => blockCopy(this.context().locale, this.defaultLanguage))
  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly caption: Signal<string> = computed(() => textProp(this.node(), 'caption'))
  protected readonly embed: Signal<VitrantEmbed> = injectVitrantEmbed(
    computed(() => textProp(this.node(), 'url') || undefined),
    computed(() => ({ title: textProp(this.node(), 'title') || undefined })),
  )
  protected readonly provider: Signal<string> = computed(() => this.embed().provider ?? '')
  protected readonly label: Signal<string> = computed(() => this.embed().label ?? this.provider())
  protected readonly aspect: Signal<string | null> = computed(() => {
    const ratio = this.embed().aspect
    return ratio === undefined ? null : `${ratio[0]} / ${ratio[1]}`
  })
}
```

Never bind `src`, `sandbox`, or `allow` on an `iframe` yourself: Angular refuses (`NG0910`, `NG0904`). `iframe[vitrantEmbedFrame]` writes them, with the sandbox `allow-scripts allow-same-origin allow-popups`, and only for an `https://` address.

Without a consent provider, the grant lasts for the browser tab. Give your consent tool with `provideVitrantConsent()`. The hook has `granted(provider)`, `request(provider)`, and `subscribe(listener)`. To give the embeds the answer of your cookie banner, see [Consent for experiments](site.md#consent-for-experiments).

File `src/app/components/consent.ts`:

```ts file=src/app/components/consent.ts
import type { EnvironmentProviders } from '@angular/core'
import type { VitrantConsentHook } from '@vitrant/angular'
import { provideVitrantConsent } from '@vitrant/angular'

export const CONSENT_KEY = 'site-embed-consent'

type ConsentStorage = Pick<Storage, 'getItem' | 'setItem'>

function save(storage: ConsentStorage | undefined, grants: ReadonlySet<string>): void {
  try {
    storage?.setItem(CONSENT_KEY, JSON.stringify([...grants]))
  } catch {
    return
  }
}

/**
 * Builds the consent of the site: a provider the visitor agreed to stays agreed to for the tab. A storage that fails keeps the grant in memory.
 */
export function createSiteConsent(storage: () => ConsentStorage | undefined): VitrantConsentHook {
  const listeners = new Set<() => void>()
  let grants: Set<string> | undefined
  const current = (): Set<string> => {
    if (grants === undefined) {
      grants = new Set<string>()
      try {
        const stored: unknown = JSON.parse(storage()?.getItem(CONSENT_KEY) ?? '[]')
        for (const provider of Array.isArray(stored) ? stored : []) {
          if (typeof provider === 'string') {
            grants.add(provider)
          }
        }
      } catch {
        grants.clear()
      }
    }
    return grants
  }
  return {
    granted: (provider) => current().has(provider),
    request: async (provider) => {
      current().add(provider)
      save(storage(), current())
      for (const listener of [...listeners]) {
        listener()
      }
      return true
    },
    subscribe: (listener) => {
      listeners.add(listener)
      return () => listeners.delete(listener)
    },
  }
}

/**
 * Gives the application the consent of the site, kept in the session storage of the browser tab.
 */
export function provideSiteConsent(): EnvironmentProviders {
  return provideVitrantConsent(createSiteConsent(() => (typeof sessionStorage === 'undefined' ? undefined : sessionStorage)))
}
```

The built-in provider registry knows six providers. The administrator chooses the providers of the site under **Embeds**. Keep all built-in providers in the frontend. `requires.embedProviders` is a hard need: a site that does not allow one of these providers refuses your manifest. Leave it out.

File `src/app/components/embed-providers.ts`:

```ts file=src/app/components/embed-providers.ts
import type { EnvironmentProviders } from '@angular/core'
import { createEmbedProviderRegistry, provideVitrantEmbedProviders } from '@vitrant/angular'

/**
 * Gives the application every built-in embed provider. The administrator of the site decides which of them editors can use.
 */
export function provideSiteEmbedProviders(): EnvironmentProviders {
  return provideVitrantEmbedProviders(createEmbedProviderRegistry())
}
```

### Forms

Build a form from field blocks. A field block has one field of the type `form-input`, and it draws one input. The `form` block takes these blocks in its slot `fields`. It can also take a text block, or a row block that holds field blocks. Read the value of a field with `injectVitrantFormInput(key)`. Read the published field order with `formDefinitionOf(node)`. The old block `form-field` still works, but never use it for a new form. The rules of the value are in [core/content-model.md](../core/content-model.md#typed-form-inputs). The samples of a form take their words from `blockCopy` of `src/app/blocks/lib/copy.ts`, which [blocks.md](./blocks.md#the-first-block) shows, and the default language from `src/app/copy/default-language.ts`, which [page.md](./page.md#the-page-component) shows.

Each field block has the same shape. Only `type`, `label`, `description`, and `input` change. Declare one block type for each input type. The block type names are examples. Vitrant reads the field type `form-input`, not the name of the block.

| Block type | Files | `input` |
| --- | --- | --- |
| `form-text` | `form-text.schema.ts`, `form-text.ts` | `text` |
| `form-email` | `form-email.schema.ts`, `form-email.ts` | `email` |
| `form-tel` | `form-tel.schema.ts`, `form-tel.ts` | `tel` |
| `form-textarea` | `form-textarea.schema.ts`, `form-textarea.ts` | `textarea` |
| `form-select` | `form-select.schema.ts`, `form-select.ts` | `select` |
| `form-checkbox` | `form-checkbox.schema.ts`, `form-checkbox.ts` | `checkbox` |
| `form-radio` | `form-radio.schema.ts`, `form-radio.ts` | `radio` |

```ts file=src/app/blocks/form-text.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'form-text',
  label: 'Short text',
  description: 'A short text field for a form.',
  schemaVersion: 1,
  internal: true,
  category: 'interaction',
  fields: { answer: { type: 'form-input', input: 'text', label: 'Form input', required: true } },
}
export default schema
```

```ts file=src/app/blocks/form-email.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'form-email',
  label: 'Email address',
  description: 'An email address field for a form.',
  schemaVersion: 1,
  internal: true,
  category: 'interaction',
  fields: { answer: { type: 'form-input', input: 'email', label: 'Form input', required: true } },
}
export default schema
```

```ts file=src/app/blocks/form-tel.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'form-tel',
  label: 'Phone number',
  description: 'A phone number field for a form.',
  schemaVersion: 1,
  internal: true,
  category: 'interaction',
  fields: { answer: { type: 'form-input', input: 'tel', label: 'Form input', required: true } },
}
export default schema
```

```ts file=src/app/blocks/form-textarea.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'form-textarea',
  label: 'Long text',
  description: 'A long text field for a form.',
  schemaVersion: 1,
  internal: true,
  category: 'interaction',
  fields: { answer: { type: 'form-input', input: 'textarea', label: 'Form input', required: true } },
}
export default schema
```

```ts file=src/app/blocks/form-select.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'form-select',
  label: 'Choice',
  description: 'A choice field for a form.',
  schemaVersion: 1,
  internal: true,
  category: 'interaction',
  fields: { answer: { type: 'form-input', input: 'select', label: 'Form input', required: true } },
}
export default schema
```

```ts file=src/app/blocks/form-checkbox.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'form-checkbox',
  label: 'Checkbox',
  description: 'A checkbox field for a form.',
  schemaVersion: 1,
  internal: true,
  category: 'interaction',
  fields: { answer: { type: 'form-input', input: 'checkbox', label: 'Form input', required: true } },
}
export default schema
```

```ts file=src/app/blocks/form-radio.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'form-radio',
  label: 'Radio group',
  description: 'A radio group field for a form.',
  schemaVersion: 1,
  internal: true,
  category: 'interaction',
  fields: { answer: { type: 'form-input', input: 'radio', label: 'Form input', required: true } },
}
export default schema
```

The seven components are the same, except for the selector and the class name. Each one draws the shared component `VisitorInput`. File `src/app/blocks/form-text.ts`:

```ts file=src/app/blocks/form-text.ts
import { Component, input } from '@angular/core'
import type { BlockContext, BlockInputs, ProjectedNode } from '@vitrant/angular'
import { VisitorInput } from './lib/visitor-input.ts'
@Component({
  selector: 'div[appFormText]',
  imports: [VisitorInput],
  template: '<app-visitor-input [node]="node()" [context]="context()" />',
})
export class FormText implements BlockInputs {
  readonly node = input.required<ProjectedNode>()
  readonly context = input.required<BlockContext>()
}
```

Write the other six files with the same content. Only the class name and the selector change:

| File | Class | Selector |
| --- | --- | --- |
| `form-email.ts` | `FormEmail` | `div[appFormEmail]` |
| `form-tel.ts` | `FormTel` | `div[appFormTel]` |
| `form-textarea.ts` | `FormTextarea` | `div[appFormTextarea]` |
| `form-select.ts` | `FormSelect` | `div[appFormSelect]` |
| `form-checkbox.ts` | `FormCheckbox` | `div[appFormCheckbox]` |
| `form-radio.ts` | `FormRadio` | `div[appFormRadio]` |

File `src/app/blocks/lib/visitor-input.ts` draws each input type, the help, the issue, and the notice of edit mode. The gap line stands for the styles of the component.

```ts file=src/app/blocks/lib/visitor-input.ts
import { Component, computed, inject, input } from '@angular/core'
import {
  type BlockContext,
  formInputAttributes,
  formInputProblems,
  injectVitrantFormInput,
  isEditMode,
  type ProjectedNode,
  type RichTextComponents,
  VitrantRichText,
} from '@vitrant/angular'
import { FormIssuesState } from './form-issues-state.ts'

const SETTING_LABELS: Readonly<Record<string, string>> = { name: 'Field name', label: 'Label', choices: 'Choices' }

@Component({
  selector: 'app-visitor-input',
  imports: [VitrantRichText],
  template: `
    @if (answer(); as field) {
      @if (field.input === 'radio') {
        <fieldset>
          <legend>
            {{ field.label }}
            @if (field.required) {
              <span class="mark" aria-hidden="true">*</span>
            }
          </legend>
          @for (choice of field.choices; track choice.value) {
            <label class="check">
              <input type="radio" [name]="field.name" [required]="field.required" [value]="choice.value" />
              <span>{{ choice.label }}</span>
            </label>
          }
        </fieldset>
      } @else if (field.input === 'checkbox') {
        <label class="check" [for]="id()">
          <input
            type="checkbox"
            [id]="id()"
            [name]="field.name"
            [required]="field.required"
            [attr.aria-invalid]="issue() ? 'true' : null"
            [attr.aria-describedby]="attributes()?.['aria-describedby']"
          />
          <span>
            <ng-container [vitrantRichText]="field.label" [vitrantRichTextComponents]="labelComponents" />
            @if (field.required) {
              <span class="mark" aria-hidden="true">*</span>
            }
          </span>
        </label>
      } @else {
        <label [for]="id()">{{ field.label }}</label>
        @if (field.required) {
          <span class="mark" aria-hidden="true">*</span>
        }
        @switch (field.input) {
          @case ('textarea') {
            <textarea
              rows="5"
              [id]="id()"
              [name]="field.name"
              [required]="field.required"
              [attr.placeholder]="field.placeholder"
              [attr.aria-invalid]="issue() ? 'true' : null"
              [attr.aria-describedby]="attributes()?.['aria-describedby']"
            ></textarea>
          }
          @case ('select') {
            <select
              [id]="id()"
              [name]="field.name"
              [required]="field.required"
              [attr.aria-invalid]="issue() ? 'true' : null"
              [attr.aria-describedby]="attributes()?.['aria-describedby']"
            >
              <option value="">{{ field.placeholder ?? 'Choose' }}</option>
              @for (choice of field.choices; track choice.value) {
                <option [value]="choice.value">{{ choice.label }}</option>
              }
            </select>
          }
          @default {
            <input
              [type]="attributes()?.type"
              [id]="id()"
              [name]="field.name"
              [required]="field.required"
              [attr.autocomplete]="attributes()?.autocomplete"
              [attr.placeholder]="field.placeholder"
              [attr.aria-invalid]="issue() ? 'true' : null"
              [attr.aria-describedby]="attributes()?.['aria-describedby']"
            />
          }
        }
      }
      @if (field.help) {
        <p class="note" [id]="id() + '-help'">{{ field.help }}</p>
      }
      @if (issue()) {
        <p class="error" role="alert" [id]="id() + '-error'">{{ issue() }}</p>
      }
    } @else if (editing()) {
      <p class="incomplete">
        @if (repeated()) {
          Another field of this form has this name, so visitors do not see this field.
        } @else if (gap(); as setting) {
          Visitors do not see this field. Its <strong>{{ setting }}</strong> setting is not complete.
        } @else {
          Visitors do not see this field. Its settings are not complete.
        }
      </p>
    }
  `,
// ... the styles of the visitor input
})
export class VisitorInput {
  readonly node = input.required<ProjectedNode>()
  readonly context = input.required<BlockContext>()
  private readonly issues = inject(FormIssuesState, { optional: true })
  readonly labelComponents: RichTextComponents = { nodes: {}, marks: { bold: 'strong', italic: 'em', link: 'a' } }
  readonly issue = computed(() => this.issues?.byField()[this.answer()?.name ?? '']?.join(' '))
  readonly answer = injectVitrantFormInput('answer')
  readonly repeated = computed(() => {
    const repeats = this.node().props['_formRepeated']
    return Array.isArray(repeats) && repeats.includes('answer')
  })
  readonly gap = computed(() => SETTING_LABELS[formInputProblems(this.node().props['answer'])[0]?.setting ?? ''])
  readonly id = computed(() => `field-${this.node().occurrenceId}-answer`)
  readonly editing = computed(() => isEditMode(this.context()))
  readonly attributes = computed(() => {
    const field = this.answer()
    return field && formInputAttributes(field, this.id(), Boolean(this.issue()))
  })
}
```

`injectVitrantFormInput(key)` needs an injection context, such as a field initializer of a block. It returns a signal of the value of the field `key`. The signal is `undefined` when the stored value is not complete, or when an earlier field of the form has the same name. Draw nothing for a visitor then, and a notice in edit mode. Otherwise the value has `input`, `name`, `label`, `required`, and, when set, `help`, `placeholder`, `autocomplete`, and `choices`. `formInputAttributes(value, id, invalid)` gives `id`, `name`, `required`, `type`, `autocomplete`, `aria-invalid`, and `aria-describedby` for an `input`, with no class and no style. Angular has no spread for attributes, so bind them one by one. `formInputProblems(value)` lists what is wrong with a stored value. Each problem has a `message`, and a `setting` when one setting caused it. Use it to name the setting in the notice of edit mode.

Draw each input type as follows.

| `value.input` | Draw |
| --- | --- |
| `text`, `email`, `tel` | An `input` with that `type` |
| `textarea` | A `textarea` |
| `select` | A `select` with a first empty `option` and one `option` for each of `choices`. Use `value.placeholder` as the text of the empty option |
| `checkbox` | An `input type="checkbox"` and a `label` that holds an element with `[vitrantRichText]="value.label"`. The label of a checkbox is rich text, not a string |
| `radio` | A `fieldset` with a `legend` of `value.label`, and one `input type="radio"` with `name`, `value`, and a `label` for each of `choices` |

Show `value.help` under the input in an element with the id `<id>-help`, and the issue in an element with the id `<id>-error`. Set `aria-invalid` on the input that has an issue, and `aria-describedby` on the ids of the help and the issue. A row block has slots of its own, and each slot holds field blocks. Draw the slots with `*appSlot`, as the form block does. Vitrant reads the fields of a form in the order of the page, also inside rows.

```ts file=src/app/blocks/form-row.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const fields = {
  allow: ['form-text', 'form-email', 'form-tel', 'form-textarea', 'form-select', 'form-checkbox', 'form-radio', 'form-field', 'text'],
  max: 1,
}
const schema: BlockSchema = {
  type: 'form-row',
  label: 'Row of fields',
  description: 'Two cells for questions in the same form.',
  schemaVersion: 1,
  internal: true,
  fields: {},
  slots: { first: { label: 'First cell', ...fields }, second: { label: 'Second cell', ...fields } },
}
export default schema
```

```ts file=src/app/blocks/form-row.ts
import { Component, input } from '@angular/core'
import type { BlockContext, BlockInputs, ProjectedNode } from '@vitrant/angular'
import { AppSlot } from './lib/app-slot.ts'
@Component({
  selector: 'div[appFormRow]',
  imports: [AppSlot],
  template: `<div><ng-container *appSlot="'first'"/></div><div><ng-container *appSlot="'second'"/></div>`,
// ... the styles of the form row
})
export class FormRow implements BlockInputs {
  readonly node = input.required<ProjectedNode>()
  readonly context = input.required<BlockContext>()
}
```

The gap line stands for the grid layout of the row.

A form block holds field blocks in a slot. The component sends the values with `injectVitrantFormSubmit()`, which posts to `/_vitrant/forms` below the base path. The server relays the request to the API, sets the site itself, and refuses a body over 64 KB. It needs no `@angular/forms`. `injectVitrantFormSubmit()` and a form block do not send from a menu, because `submit()` takes no menu key. For a form in a menu, call `submitVitrantForm()` of `@vitrant/angular` and set `menu`, see [Send it](../core/delivery/forms.md#send-it).

The result of the helper:

| Member | Type | Meaning |
| --- | --- | --- |
| `submit(input)` | `(input) => Promise<FormSubmitResult>` | `input`: `{ form, values, startedAt?, site?, locale?, path? }`. `values` is a form element or a record. Leave out `startedAt`: the helper sends the time at which your component called `injectVitrantFormSubmit()`. Leave out `path`, see below. |
| `pending` | `Signal<boolean>` | A request is open. A second `submit` returns the same promise. |
| `result` | `Signal<FormSubmitResult \| undefined>` | `{ ok: true, message? }` or `{ ok: false, code, message, issues, refusal? }` |
| `done` | `Signal<boolean>` | A request finished |
| `issues` | `Signal<Record<string, string[]>>` | Messages by field name |

Inside a block the site and the language come from the context. Pass `form: context().occurrenceId`: the API reads the destination of that block from the published page.

Inside a block, leave out `path`. The helper sends the content path of the entry, which differs from the address of the visitor on a page in a second language. Outside a block, give `site`, `locale`, and `path`, the content path.

File `src/app/blocks/form.schema.ts`:

```ts file=src/app/blocks/form.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'form',
  label: 'Form',
  schemaVersion: 1,
  category: 'interaction',
  description: 'A form that sends a message. The fields are blocks inside it.',
  useWhen: 'Use it when a visitor should write to you. For a link to an email address use the text block.',
  synonyms: ['contact form', 'enquiry', 'message'],
  placeholder: 'Add fields to this form.',
  fields: {
    name: {
      type: 'text',
      label: 'Form name',
      description: 'A short name in lowercase letters. The messages carry it.',
      example: 'studio-contact',
      required: true,
      searchable: false,
      pattern: '^[a-z][a-z0-9-]{0,63}$',
      patternMessage: 'Use lowercase letters, digits, and dashes. Start with a letter.',
    },
    destination: {
      type: 'form-destination',
      label: 'Send messages to',
      description: 'The place the messages go to. An administrator sets the places under Settings.',
      required: true,
    },
    heading: {
      type: 'text',
      label: 'Heading',
      description: 'A line above the fields.',
      example: 'Write to the studio',
      inline: true,
      max: 80,
      semantics: { role: 'heading', level: 2 },
    },
    submitLabel: {
      type: 'text',
      label: 'Button text',
      description: 'The words on the send button. Without them the button says "Send".',
      example: 'Send message',
      searchable: false,
      max: 30,
    },
    successMessage: {
      type: 'text',
      label: 'Thank-you text',
      description:
        'Shown after the message is sent. Without it a standard sentence shows. A form destination of an extension can answer with its own sentence, which shows in place of this one.',
      example: 'Thank you. We write back within two days.',
      searchable: false,
      max: 200,
    },
  },
  slots: {
    fields: {
      label: 'Fields',
      allow: [
        'form-text',
        'form-email',
        'form-tel',
        'form-textarea',
        'form-select',
        'form-checkbox',
        'form-radio',
        'form-field',
        'text',
        'form-row',
      ],
      min: 1,
      max: 20,
      addLabel: 'Add field',
      defaultItem: {
        type: 'form-textarea',
        props: { answer: { label: 'New field', name: 'field', input: 'textarea', required: true } },
      },
      start: [
        { type: 'form-text', props: { answer: { label: 'Your name', name: 'name', input: 'text', required: true } } },
        { type: 'form-email', props: { answer: { label: 'Your email', name: 'email', input: 'email', required: true } } },
        { type: 'form-textarea', props: { answer: { label: 'Your message', name: 'message', input: 'textarea', required: true } } },
      ],
    },
  },
}

export default schema
```

File `src/app/blocks/form.ts`:

```ts file=src/app/blocks/form.ts
import {
  afterNextRender,
  Component,
  computed,
  ElementRef,
  effect,
  Injector,
  type InputSignal,
  inject,
  input,
  type Signal,
} from '@angular/core'
import {
  type BlockContext,
  type BlockInputs,
  injectVitrantFormSubmit,
  type ProjectedNode,
  VITRANT_PAGE_STATE,
  VitrantField,
  VitrantSlotContainer,
} from '@vitrant/angular'
import { injectDefaultLanguage } from '../copy/default-language.ts'
import { AppSlot } from './lib/app-slot.ts'
import { blockCopy } from './lib/copy.ts'
import { formFailureText, formSentText } from './lib/form-issues.ts'
import { FormIssuesState } from './lib/form-issues-state.ts'
import { issueTextsOf } from './lib/issue-texts.ts'
import { isEditing, textProp } from './lib/props.ts'

@Component({
  selector: 'form[appForm]',
  imports: [AppSlot, VitrantField, VitrantSlotContainer],
  providers: [FormIssuesState],
  host: { '(submit)': 'send($event)', novalidate: '' },
  template: `
    @if (heading() || editing()) {
      <h2 [vitrantField]="'heading'">{{ heading() }}</h2>
    }
    @if (sent() || editing()) {
      <p class="sent" role="status" [vitrantField]="'successMessage'">{{ successText() }}</p>
    }
    @if (!sent()) {
      <div class="fields" [vitrantSlotContainer]="'fields'">
        <ng-container *appSlot="'fields'; annotated: true" />
      </div>
      <div class="trap" aria-hidden="true">
        <input type="text" name="website" tabindex="-1" autocomplete="off" />
      </div>
      @if (failure(); as text) {
        <p class="failure" role="alert">{{ text }}</p>
      }
      @if (editing()) {
        <span class="button"><span [vitrantField]="'submitLabel'">{{ submitLabel() }}</span></span>
      } @else {
        <button class="button" type="submit" [disabled]="form.pending()">{{ form.pending() ? copy().sending : submitLabel() }}</button>
      }
    }
  `,
  styles: `
    /* ... the host, heading, and field styles of the form */
    .trap {
      position: absolute;
      inline-size: 1px;
      block-size: 1px;
      overflow: hidden;
      clip-path: inset(50%);
    }
    /* ... the sent and failure message styles of the form */
  `,
})
export class FormBlock implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  protected readonly form = injectVitrantFormSubmit()
  private readonly page = inject(VITRANT_PAGE_STATE)
  private readonly state = inject(FormIssuesState)
  private readonly host = inject<ElementRef<HTMLElement>>(ElementRef)
  private readonly injector = inject(Injector)
  private readonly defaultLanguage = injectDefaultLanguage()
  protected readonly copy = computed(() => blockCopy(this.context().locale, this.defaultLanguage))
  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly heading: Signal<string> = computed(() => textProp(this.node(), 'heading'))
  protected readonly submitLabel: Signal<string> = computed(
    () => textProp(this.node(), 'submitLabel') || (this.editing() ? '' : this.copy().send),
  )
  protected readonly successText: Signal<string> = computed(
    () => formSentText(this.form.result()) ?? (textProp(this.node(), 'successMessage') || (this.editing() ? '' : this.copy().sent)),
  )
  protected readonly sent: Signal<boolean> = computed(() => this.form.result()?.ok === true)
  protected readonly failure: Signal<string | undefined> = computed(() => {
    const result = this.form.result()
    return result !== undefined && !result.ok && result.issues.length === 0
      ? (formFailureText(result) ?? this.copy().formFailed)
      : undefined
  })

  constructor() {
    effect(() => this.state.show(issueTextsOf(this.form.result(), this.copy().issue)))
  }

  protected send(event: Event): void {
    event.preventDefault()
    if (this.editing()) {
      return
    }
    const path = this.page()?.snapshot.path
    const values = event.target as HTMLFormElement
    void this.form
      .submit({ form: this.context().occurrenceId, values, ...(path === undefined ? {} : { path }) })
      .then(() => this.focusFirstIssue())
  }

  private focusFirstIssue(): void {
    const focus = (): void => this.host.nativeElement.querySelector<HTMLElement>('[aria-invalid="true"]')?.focus()
    afterNextRender(focus, { injector: this.injector })
  }
}
```

Set `novalidate` on the `form` element, as the sample does. Then the browser shows no bubbles of its own, and the messages of the issues are the only messages. Show the line of the whole form (`failure`) only when the refusal has no `issues`. For an issue with a field, the field shows its message, and no line on top of the form repeats it.

The send button needs two markups, because a typed space presses a `<button>`, see [The element of an inline field](../core/editing.md#the-element-of-an-inline-field). Style the class `button` in `src/styles.css`, for the `<button>` and the `<span>` alike. The edit page shows the thank-you text too, because the editor cannot send the form to see it.

The `.trap` rule in the styles of the sample hides the honeypot input. It is behaviour, not look, so keep it as it is. Keep the input in the form, and hide it with this rule. A bot fills each input it finds, and a person never sees this one, so a filled value tells them apart. Do not hide it with `display: none` or the attribute `hidden`, because some bots skip an input hidden that way.

The sample shares the field messages through a small service of your project.

```ts file=src/app/blocks/lib/form-issues-state.ts
import { Injectable, type Signal, signal, type WritableSignal } from '@angular/core'

@Injectable()
export class FormIssuesState {
  private readonly current: WritableSignal<Readonly<Record<string, readonly string[]>>> = signal({})
  readonly byField: Signal<Readonly<Record<string, readonly string[]>>> = this.current.asReadonly()

  /**
   * Replaces the messages the form shows at its fields.
   */
  show(issues: Readonly<Record<string, readonly string[]>>): void {
    this.current.set(issues)
  }
}
```

```ts file=src/app/blocks/lib/form-issues.ts
import type { FormSubmitResult } from '@vitrant/angular'

export const FORM_FIELD_KINDS = ['text', 'email', 'tel', 'textarea', 'select', 'checkbox'] as const
export type FormFieldKind = (typeof FORM_FIELD_KINDS)[number]

/**
 * Joins the messages of one field into one sentence line. A field without a message answers nothing.
 */
export function fieldIssueText(issues: Readonly<Record<string, readonly string[]>>, name: string): string | undefined {
  const messages = Object.hasOwn(issues, name) ? (issues[name] ?? []) : []
  return messages.length === 0 ? undefined : messages.join(' ')
}

/**
 * Returns the message for the whole form: the sentence of an extension's refusal, or else the sentence of a failure that
 * names no field. A failure with issues is shown at the fields, and a sent form has no message.
 */
export function formFailureText(result: FormSubmitResult | undefined): string | undefined {
  return result === undefined || result.ok || result.issues.length > 0 ? undefined : (result.refusal ?? result.message)
}

/**
 * Returns the sentence an extension sent with a sent form, or nothing when the form is not sent or the extension said nothing.
 */
export function formSentText(result: FormSubmitResult | undefined): string | undefined {
  return result?.ok === true ? result.message : undefined
}

/**
 * Splits the options of a select field into one option per line. Empty lines go.
 */
export function optionList(text: string): readonly string[] {
  return text
    .split('\n')
    .map((line) => line.trim())
    .filter((line) => line.length > 0)
}
```

The `message` of Vitrant exists in English and German only for a field, and in English only for the whole form. So the form shows your own words per `code`, see [Send it](../core/delivery/forms.md#send-it). File `src/app/blocks/lib/issue-texts.ts`:

```ts file=src/app/blocks/lib/issue-texts.ts
import type { FormSubmitResult } from '@vitrant/angular'
import type { IssueWords } from './copy.ts'

export function issueTextsOf(result: FormSubmitResult | undefined, words: IssueWords): Readonly<Record<string, readonly string[]>> {
  const texts: Record<string, string[]> = {}
  for (const issue of result === undefined || result.ok ? [] : result.issues) {
    const text = words[issue.code]?.(issue) ?? issue.message
    texts[issue.field] = [...(texts[issue.field] ?? []), text]
  }
  return texts
}
```

`formSentText()` and `formFailureText()` of `form-issues.ts` read the sentence of an extension: `message` of a sent form and `refusal` of a failure. The block shows that sentence in place of its own, and shows its own when the extension sent none. Both are plain text: bind them with `{{ }}` and never with `[innerHTML]`.

The old field block `form-field` draws one control per kind. Use it only to keep a form that exists. A new form uses the field blocks above. Its field `hint` had the key `placeholder` before version 2, so it declares `formerName: 'placeholder'` and Vitrant moves the stored values, see [Rename a field](../core/content-model.md#rename-a-field):

File `src/app/blocks/form-field.schema.ts`:

```ts file=src/app/blocks/form-field.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'form-field',
  label: 'Old form field',
  schemaVersion: 2,
  internal: true,
  description: 'The old way to add a field. New forms use the field blocks, such as Short text or Checkbox.',
  fields: {
    label: {
      type: 'text',
      label: 'Question',
      description: 'The words above the field.',
      example: 'Your email address',
      inline: true,
      required: true,
      max: 80,
    },
    name: {
      type: 'text',
      label: 'Field name',
      description: 'A short name in lowercase letters. The message carries the answer under this name.',
      example: 'email',
      required: true,
      searchable: false,
      pattern: '^(?!website$)[a-z][a-z0-9_-]{0,63}$',
      patternMessage: 'Use lowercase letters, digits, dashes, and underscores. Start with a letter. Do not use "website".',
    },
    kind: {
      type: 'enum',
      label: 'Kind of answer',
      description: 'What the visitor can enter.',
      options: ['text', 'email', 'tel', 'textarea', 'select', 'checkbox'],
      labels: {
        text: 'One line',
        email: 'Email address',
        tel: 'Phone number',
        textarea: 'Several lines',
        select: 'Choice from a list',
        checkbox: 'Check box',
      },
      default: 'text',
      required: true,
    },
    required: {
      type: 'boolean',
      label: 'Required',
      description: 'The visitor must answer before the form is sent.',
      default: false,
    },
    options: {
      type: 'text',
      label: 'Choices',
      description: 'One choice per line. Only a choice from a list uses them.',
      example: 'Mugs\nCourses\nSomething else',
      multiline: true,
      searchable: false,
      max: 1000,
    },
    hint: {
      type: 'text',
      formerName: 'placeholder',
      label: 'Hint',
      description: 'A grey example inside the empty field.',
      example: 'name@example.com',
      searchable: false,
      max: 80,
    },
  },
  sections: [
    { key: 'question', label: 'Question', fields: ['label', 'kind', 'required'] },
    { key: 'details', label: 'Details', fields: ['name', 'options', 'hint'], advanced: true },
  ],
  titleField: 'label',
}

export default schema
```

```ts file=src/app/blocks/form-field.ts
import { Component, computed, type InputSignal, inject, input, type Signal } from '@angular/core'
import { type BlockContext, type BlockInputs, type ProjectedNode, VitrantField } from '@vitrant/angular'
import { FieldError, fieldErrorId } from './lib/field-error.ts'
import { FORM_FIELD_KINDS, type FormFieldKind, fieldIssueText, optionList } from './lib/form-issues.ts'
import { FormIssuesState } from './lib/form-issues-state.ts'
import { flagProp, isEditing, optionProp, textProp } from './lib/props.ts'

@Component({
  selector: 'div[appFormField]',
  imports: [VitrantField, FieldError],
  template: `
    @if (!name()) {
      @if (editing()) {
        <p>{{ repeated() ? 'Another field of this form has this name. Give this field its own name.' : 'Visitors cannot answer this field because it has no name. Enter a Field name.' }}</p>
      }
    } @else {
    @if (kind() !== 'checkbox') {
      <label [for]="inputId()" [vitrantField]="'label'">{{ label() }}</label>
      @if (required()) {
        <span class="mark" aria-hidden="true">*</span>
      }
    }
    @switch (kind()) {
      @case ('textarea') {
        <textarea
          rows="5"
          [id]="inputId()"
          [name]="name()"
          [required]="required()"
          [attr.placeholder]="placeholder()"
          [attr.aria-invalid]="problem() ? 'true' : null"
          [attr.aria-describedby]="problem() ? errorId() : null"
        ></textarea>
      }
      @case ('select') {
        <select
          [id]="inputId()"
          [name]="name()"
          [required]="required()"
          [attr.aria-invalid]="problem() ? 'true' : null"
          [attr.aria-describedby]="problem() ? errorId() : null"
        >
          <option value="">{{ placeholder() ?? 'Choose' }}</option>
          @for (option of options(); track option) {
            <option [value]="option">{{ option }}</option>
          }
        </select>
      }
      @case ('checkbox') {
        <input
          type="checkbox"
          [id]="inputId()"
          [name]="name()"
          [required]="required()"
          [attr.aria-invalid]="problem() ? 'true' : null"
          [attr.aria-describedby]="problem() ? errorId() : null"
        />
        <label [for]="inputId()" [vitrantField]="'label'">{{ label() }}</label>
      }
      @default {
        <input
          [type]="kind() === 'tel' ? 'tel' : kind() === 'email' ? 'email' : 'text'"
          [id]="inputId()"
          [name]="name()"
          [required]="required()"
          [attr.placeholder]="placeholder()"
          [attr.autocomplete]="kind() === 'email' ? 'email' : null"
          [attr.aria-invalid]="problem() ? 'true' : null"
          [attr.aria-describedby]="problem() ? errorId() : null"
        />
      }
    }
    <app-field-error />
    }
  `,
  styles: `
    :host {
      display: block;
    }
    label {
      display: inline-block;
      margin-bottom: 0.25rem;
      font-weight: 600;
    }
    .mark {
      margin-inline-start: 0.25em;
    }
    input:not([type='checkbox']),
    textarea,
    select {
      display: block;
      box-sizing: border-box;
      width: 100%;
      padding: 0.5em 0.75em;
      border: 1px solid var(--site-line, #d9d0c3);
      border-radius: 0.375rem;
      font: inherit;
    }
    input[type='checkbox'] {
      margin-inline-end: 0.5em;
    }
    input[type='checkbox'] + label {
      font-weight: 400;
    }
  `,
})
export class FormField implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  protected readonly editing = computed(() => isEditing(this.context()))
  private readonly state = inject(FormIssuesState, { optional: true })
  protected readonly kind: Signal<FormFieldKind> = computed(() => optionProp(this.node(), 'kind', FORM_FIELD_KINDS, 'text'))
  protected readonly label: Signal<string> = computed(() => textProp(this.node(), 'label'))
  protected readonly repeated: Signal<boolean> = computed(() => {
    const repeats = this.node().props['_formRepeated']
    return Array.isArray(repeats) && repeats.length > 0
  })
  protected readonly name: Signal<string> = computed(() => (this.repeated() ? '' : textProp(this.node(), 'name')))
  protected readonly required: Signal<boolean> = computed(() => flagProp(this.node(), 'required'))
  protected readonly placeholder: Signal<string | null> = computed(() => textProp(this.node(), 'hint') || null)
  protected readonly options: Signal<readonly string[]> = computed(() => optionList(textProp(this.node(), 'options')))
  protected readonly inputId: Signal<string> = computed(() => `field-${this.context().occurrenceId}`)
  protected readonly errorId: Signal<string> = computed(() => fieldErrorId(this.context().occurrenceId))
  protected readonly problem: Signal<string | undefined> = computed(() => fieldIssueText(this.state?.byField() ?? {}, this.name()))
}
```

| Rule | Reason |
| --- | --- |
| Always add the hidden input named `website` and keep it out of the tab order. | It is the trap for bots. A filled value marks the submission as spam. |
| Never name a field `website`. | That name is reserved for the trap. |
| For a field without a name, draw nothing for a visitor, and a notice in edit mode. The sample above does not do this, so add it. | The API cannot take a value without a name. The id of the node is no name, because the API refuses it. |
| Never send in edit mode. | A click of the editor must not send a message. |
| Always show the `issues` next to their fields. | The API validates on the server. |

A form does not work in a static output. See [Forms](../core/delivery/forms.md#forms) for destinations and limits.

### The head of a page

`injectVitrantPage()().head` is a `VitrantHead`: `title`, `htmlAttrs.lang`, `meta`, `link`, `script` (structured data). `VitrantHeadService.apply(head)` writes it into the document, removes the entries of the page before, and leaves your other tags alone. `clear()` removes all of them. Call `apply()` on every page, the error pages too. See [Search, files, redirects, and the head](site.md#search-files-redirects-and-the-head) for the fields that it reads.

To verify rich content: view the page source. You find no `data-vitrant-` attribute, the `img` tags have `srcset`, and the `title` matches the entry.
