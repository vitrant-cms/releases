# Next: write a block

This file is one of the topic files of the Next docs. Read [setup.md](setup.md) first. [llms.txt](../llms.txt) says when to read each file.

## Contents

- [Write a block](#write-a-block)

## Write a block

Read this when you add a block that editors can place.

A block is two files with the same base name in `src/blocks/`: `Name.schema.ts` and `Name.tsx`. The schema says which fields an editor fills. The component draws them. A schema without a component stops the build, and so does a schema with two. A template schema has no component.

[core/content-model.md](../core/content-model.md#block-schemas) describes every key of a schema. This section shows how React draws each kind of value.

### The component

```ts
interface BlockProps {
  readonly node: ProjectedNode
  readonly context: BlockContext
}
```

The component is the default export. It receives nothing else.

- `node.props` holds the field values by field name. Each value is `unknown`. Check it before you use it.
- `node.slots` holds the child blocks by slot name.
- `node.type` is the block type.

| Member of `context` | Type | Content |
| --- | --- | --- |
| `siteId` | `string` | The site |
| `locale` | `string` | The language tag, such as `de` or `de-at` |
| `route` | `string` | The address of the page |
| `renderMode` | `'production' \| 'preview' \| 'edit'` | Where the block renders |
| `nodeId` | `string` | The id of the block in its entry |
| `occurrenceId` | `string` | The id of this placement. Use it for element ids and form names |
| `headings` | `{ nodeId, occurrenceId, anchor, level, text }[]` | The headings of the page, for anchors and a table of contents |
| `entry.properties` | `Record<string, unknown>` | The fields of the page: its title and more. In edit mode, the draft values |
| `experiments` | `Record<string, string>` | The experiment parts of this visitor |
| `assetUrl(ref, options?)` | `string` | The address of a file. `options.width` for an image width |
| `resolveLink(ref)` | `{ href, external, rel? }` or `undefined` | The address of a link field. `undefined` when the target is not published |

Value readers that the samples share. Save as `src/blocks/values.ts`:

```ts file=src/blocks/values.ts
import {
  type BlockContext,
  hasText,
  isLinkRef,
  isListingItem,
  isResolvedListing,
  type LinkRef,
  type ListingItem,
  type ResolvedLink,
  type ResolvedListing,
  type RichTextPlan,
  richTextPlanOf,
} from '@vitrant/react'

/**
 * Reads a field as text with content. An editor clears a field by writing an empty string, so that reads as missing.
 */
export function textOf(value: unknown): string | undefined {
  return hasText(value) ? value : undefined
}

/**
 * Says if a rich text has a run of text anywhere in it. A document with an empty paragraph has none, and an editor
 * who clears a field leaves exactly that behind.
 */
export function richTextHasText(value: unknown): boolean {
  const found = (items: RichTextPlan): boolean =>
    items.some((item) => (item.kind === 'text' ? item.text.trim().length > 0 : found(item.children)))
  return found(richTextPlanOf(value))
}

/**
 * Reads a field as a link reference, or as nothing when the value is no link.
 */
export function linkOf(value: unknown): LinkRef | undefined {
  return isLinkRef(value) ? value : undefined
}

/**
 * Reads a field as a listing that publish ran, or as nothing while the listing is not resolved.
 */
export function listingOf(value: unknown): ResolvedListing | undefined {
  return isResolvedListing(value) ? value : undefined
}

/**
 * Reads a reference field as the entry it was expanded into. A target that is not published and an unexpanded
 * reference both read as nothing.
 */
export function itemOf(value: unknown): ListingItem | undefined {
  return isListingItem(value) ? value : undefined
}

/**
 * Reads the title of a listed entry. An entry without a title reads as its id, so a card never shows an empty line.
 */
export function itemTitleOf(item: ListingItem): string {
  return textOf(item.properties['title']) ?? item.entryId
}

/**
 * Gives the attributes an anchor needs for a resolved link: an outside address opens with a safe `rel`.
 */
export function linkAttributesOf(link: ResolvedLink): { readonly href: string; readonly rel?: string } {
  if (!link.external) {
    return { href: link.href }
  }
  const rel = new Set(['noopener', ...(link.rel ?? [])])
  return { href: link.href, rel: [...rel].join(' ') }
}

/**
 * Turns an occurrence id into a text that is safe as the id of an element.
 */
export function domIdOf(occurrenceId: string, part?: string): string {
  const id = occurrenceId.replace(/[^A-Za-z0-9_-]/g, '-')
  return part === undefined ? id : `${id}-${part}`
}

/**
 * Reads the title of the page from the entry properties in the context. A page shows its published title, and the
 * editor shows the title of the draft, because the context gives each mode its own properties.
 */
export function pageTitleOf(context: Pick<BlockContext, 'entry'>): string | undefined {
  return textOf(context.entry.properties['title'])
}
```

```ts file=src/blocks/anchors.ts
import type { BlockContext } from '@vitrant/react'

/**
 * Finds the address of the heading this block draws: the anchor publish pinned for its placement. A block with
 * no heading in the list of the page has no address.
 */
export function anchorOf(context: Pick<BlockContext, 'headings' | 'occurrenceId'>): string | undefined {
  return context.headings.find((heading) => heading.occurrenceId === context.occurrenceId)?.anchor
}
```

### Field types and their values

| Field type | Value in `node.props` | Empty value | Draw it with |
| --- | --- | --- | --- |
| `text` | `string` | Missing or `''` | `textOf()` |
| `richtext` | A document object. In the block harness, a plain string | Missing, or a document with no text | `VitrantRichText`, which draws both |
| `number` | `number` | Missing | `Intl.NumberFormat` with `context.locale`. For money, see [Words, dates, and numbers](site.md#words-dates-and-numbers) |
| `boolean` | `boolean` | Missing reads as `false` | A condition |
| `enum` | One of `options` | Missing | Map to a class or tag. Always handle an unknown value |
| `date` | ISO 8601 string. With `withTime: false`, `YYYY-MM-DD` | Missing | `Intl.DateTimeFormat` with `context.locale`. Use `timeZone: 'UTC'` for a day without a time, else see [Words, dates, and numbers](site.md#words-dates-and-numbers) |
| `link` | `LinkRef` (internal, external, or asset) | Missing | `context.resolveLink()` |
| `asset` | `AssetRef` | Missing | `blockImageOf()` or `context.assetUrl()` |
| `repeater` | A list of records with the item fields | Missing or `[]` | Filter and map |
| `table` | A table value with columns and rows | Missing or no columns | `VitrantTable` |
| `reference` | The referenced entry (`ListingItem`) after publish | Missing when not published | `isListingItem()` |
| `query` | A resolved listing `{ query, items }` | Not resolved before the first publish | `isResolvedListing()` |
| `form-destination` | An id of a form destination | Missing | Never draw it |

[core/content-model.md](../core/content-model.md#field-types) lists every option of each type. Never write a fixed currency into a block. Take it from the content, else from the country of the page, see [Words, dates, and numbers](site.md#words-dates-and-numbers).

An item of a repeater has at most 12 fields. A repeater has no maximum of items unless the field declares `max`. An item field cannot be `repeater`, `richtext`, `query`, `reference`, `table`, or `form-destination`. `itemLabel` is the key of a text item field. `RepeaterItem` is the type of one item.

### A block with text, a link, and an image

```ts file=src/blocks/Hero.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'hero',
  label: 'Hero',
  description: 'The top of a page: a headline, a short intro, one button, and an image.',
  useWhen: 'Use it once at the top of a landing page. For running text further down, use Text.',
  synonyms: ['banner', 'masthead', 'teaser', 'opener'],
  schemaVersion: 2,
  category: 'layout',
  placeholder: 'Add a headline to show this hero.',
  titleField: 'headline',
  fields: {
    headline: {
      type: 'text',
      required: true,
      inline: true,
      max: 120,
      label: 'Headline',
      description: 'The first line a visitor reads. Keep it short.',
      example: 'Fix it once. Ride it for years.',
      semantics: { role: 'heading', level: 1 },
      searchable: { weight: 5 },
    },
    intro: {
      type: 'text',
      inline: true,
      multiline: true,
      max: 400,
      label: 'Intro',
      description: 'One or two sentences under the headline.',
      example: 'Repairs, service plans, and parts for every kind of bike.',
      semantics: { role: 'summary' },
      searchable: { weight: 2 },
    },
    action: {
      type: 'link',
      kinds: ['internal', 'external'],
      label: 'Button link',
      description: 'The page the button opens. Pick a section of the page to jump to it.',
      semantics: { role: 'primaryLink' },
    },
    actionLabel: {
      type: 'text',
      max: 40,
      label: 'Button label',
      description: 'The words on the button. Say what happens when a visitor clicks it.',
      example: 'Book a service',
    },
    image: {
      type: 'asset',
      accept: ['image'],
      label: 'Image',
      description: 'Shown next to the headline on wide screens. Set a focal point so the crop keeps the subject.',
      semantics: { role: 'media' },
    },
    imageAlt: {
      type: 'text',
      max: 200,
      label: 'Image description',
      description: 'Say what the image shows, for people who cannot see it. Leave it empty when the image is only decoration.',
      example: 'A mechanic adjusts the brakes of a green road bike.',
      semantics: { role: 'alt' },
    },
  },
  sections: [
    { key: 'words', label: 'Words', fields: ['headline', 'intro'] },
    { key: 'button', label: 'Button', fields: ['action', 'actionLabel'] },
    { key: 'picture', label: 'Picture', fields: ['image', 'imageAlt'] },
  ],
  breakpoints: [640, 1024, 1536, 2560],
}

export default schema
```

The block draws its picture with three helpers. Save them as `src/blocks/image-style.ts`:

```ts file=src/blocks/image-style.ts
import type { CSSProperties } from 'react'

export interface FocalPoint {
  readonly x: number
  readonly y: number
}

export interface DrawnImage {
  readonly attributes: { readonly width?: number | undefined }
  readonly placeholder?: { readonly colour: string } | undefined
}

/**
 * Turns a focal point into the custom properties the style sheet reads for `object-position`. Without a focal
 * point the picture stays centred.
 */
export function focalStyle(focal: FocalPoint | undefined): CSSProperties {
  const percent = (value: number): string => `${Math.round(Math.min(1, Math.max(0, value)) * 100)}%`
  return (focal === undefined ? {} : { '--focal-x': percent(focal.x), '--focal-y': percent(focal.y) }) as CSSProperties
}

/**
 * Turns the placeholder colour of a picture into the custom property the style sheet paints behind it, so the frame
 * has a colour before the file arrives.
 */
export function placeholderStyle(placeholder: { readonly colour: string } | undefined): CSSProperties {
  return (placeholder === undefined ? {} : { '--placeholder': placeholder.colour }) as CSSProperties
}

/**
 * Keeps an image a page can show. Publish gives a picture its size when the library has the file. A picture
 * without a size and without a placeholder points at a file the library lacks, so a visitor gets no frame for it.
 */
export function shownImage<Image extends DrawnImage>(image: Image | undefined, editing: boolean): Image | undefined {
  if (image === undefined) {
    return undefined
  }
  return editing || image.attributes.width !== undefined || image.placeholder !== undefined ? image : undefined
}
// ... the helper that makes a CSS url from an address
```

`focalStyle()` and `placeholderStyle()` give custom properties, so your style sheet decides how the picture is cropped and what shows behind it. `shownImage()` drops a picture whose file the media library does not hold. In edit mode it keeps every picture.

Save as `src/blocks/Hero.tsx`:

```tsx file=src/blocks/Hero.tsx
import { annotatorOf, type BlockProps, blockImageOf, isEditMode } from '@vitrant/react'
import type { ReactNode } from 'react'
import SiteLink from '../components/SiteLink.tsx'
import { blockCopy } from '../copy/block-copy.ts'
import { anchorOf } from './anchors.ts'
import styles from './Hero.module.css'
import { focalStyle, placeholderStyle, shownImage } from './image-style.ts'
import { linkAttributesOf, linkOf, textOf } from './values.ts'
// ... the import of the shared token styles

const HERO_SIZES = '(min-width: 64rem) 40vw, 100vw'

/**
 * Draws the top of a page. The block draws nothing a visitor sees while every field is empty, and the editor
 * always gets the section, so a person can click it and fill it.
 */
export default function Hero(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const editing = isEditMode(context)
  const headline = textOf(node.props['headline'])
  const intro = textOf(node.props['intro'])
  const actionLabel = textOf(node.props['actionLabel'])
  const action = linkOf(node.props['action'])
  const link = action === undefined ? undefined : context.resolveLink(action)
  const image = shownImage(
    blockImageOf(props, node.props['image'], { alt: textOf(node.props['imageAlt']), sizes: HERO_SIZES, loading: 'eager' }),
    editing,
  )
  if (!editing && headline === undefined && intro === undefined && link === undefined && image === undefined) {
    return null
  }
  return (
    <section className={styles['hero']} {...annotate()}>
      // ... the words column that holds the headline, the intro, and the action
        {headline === undefined && !editing ? null : (
          <h1 id={anchorOf(context)} {...annotate('headline')}>
            {headline}
          </h1>
        )}
        {intro === undefined && !editing ? null : (
          <p className={styles['intro']} {...annotate('intro')}>
            {intro}
          </p>
        )}
        {link === undefined ? null : (
          <SiteLink mode={context.renderMode} className={styles['action']} {...linkAttributesOf(link)}>
            {actionLabel ?? blockCopy(context.locale).learnMore}
          </SiteLink>
        )}
      // ... the end of the words column
      {image === undefined ? null : (
        <div className={styles['picture']} style={placeholderStyle(image.placeholder)}>
          <img
            {...image.attributes}
            alt={image.attributes.alt}
            className={styles['image']}
            style={focalStyle(image.focal)}
            {...annotate('image')}
          />
        </div>
      )}
    </section>
  )
}
```

The words that a block adds itself, such as `learnMore` for a button without a label, come from `blockCopy(context.locale)`. Write them in each language of the site.

In your project, make `actionLabel` inline, because an editor sees it as the button text. Add `inline: true` to the field, and wrap the text of the link in a `span` with `{...annotate('actionLabel')}`. In edit mode, draw the link also while the text is empty.

### A block with a choice field

The heading level comes from an `enum`. The anchor comes from the page, so links to sections work.

```ts file=src/blocks/Heading.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'heading',
  label: 'Heading',
  description: 'A heading that starts a section of the page and gets an address you can link to.',
  useWhen: 'Use it to split a long page into sections. For the first line of a page, use Hero.',
  synonyms: ['subheading', 'section title', 'chapter'],
  schemaVersion: 2,
  category: 'text',
  placeholder: 'Write the heading.',
  titleField: 'text',
  fields: {
    text: {
      type: 'text',
      required: true,
      inline: true,
      max: 160,
      label: 'Heading text',
      description: 'The words of the heading.',
      example: 'What a service includes',
      semantics: { role: 'heading', levelField: 'level' },
      searchable: { weight: 3 },
    },
    level: {
      type: 'enum',
      options: ['2', '3', '4'],
      labels: { '2': 'Section', '3': 'Subsection', '4': 'Small heading' },
      default: '2',
      label: 'Size',
      description: 'Pick the size that fits where the heading sits. A subsection sits below a section.',
    },
  },
}

export default schema
```

Save as `src/blocks/Heading.tsx`:

```tsx file=src/blocks/Heading.tsx
import { annotatorOf, type BlockProps, DEFAULT_HEADING_LEVEL, headingLevelIn, isEditMode } from '@vitrant/react'
import type { ReactNode } from 'react'
import { anchorOf } from './anchors.ts'
import styles from './Heading.module.css'
import { textOf } from './values.ts'
// ... the import of the shared token styles

const ELEMENTS = ['h1', 'h2', 'h3', 'h4', 'h5', 'h6'] as const

/**
 * Draws a heading with the address publish pinned for it, so a link can jump to the section. The size comes from the
 * level field of the block through the same rule the outline of the page uses.
 */
export default function Heading(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const text = textOf(node.props['text'])
  if (text === undefined && !isEditMode(context)) {
    return null
  }
  const level = headingLevelIn({ field: 'text', level: DEFAULT_HEADING_LEVEL, levelField: 'level' }, node.props)
  const Element = ELEMENTS[level - 1] ?? 'h2'
  return (
    <div className={styles['heading']} {...annotate()}>
      <Element id={anchorOf(context)} {...annotate('text')}>
        {text}
      </Element>
    </div>
  )
}
```

`headingLevelIn()` gives the level that the editor picked in the `level` field, as the outline of the page does. When the editor picked none, it gives the level that you pass, here `DEFAULT_HEADING_LEVEL`.

Rich text, tables, embeds, and forms are in [Render content](render.md#render-content). Listings and references are in [Templates, menus, settings, and collections](templates.md#templates-menus-settings-and-collections).

### Inline fields and annotations

An inline field is a field that an editor types into on the page. Set `inline: true` on each `text` or `richtext` field that the page shows as the text of an element. Keep a value of an attribute, a value that code reads, and a field of a template in the panel. Then mark two elements:

| Helper | Signature | Put it on |
| --- | --- | --- |
| `annotatorOf(props)` | `(field?: string) => AnnotationAttributes` | `annotate()` on the root element of the block. `annotate('field')` on the element that holds the text of that field, and `annotate('image')` on the element that shows an image field, see [Images](render.md#images) |
| `slotAnnotatorOf(props)` | `(slot: string) => AnnotationAttributes` | Your own element that contains a slot |

Outside edit mode both give `{}`, so a visitor gets no `data-vitrant-` attribute.

- Always give the whole text content of the element to one field, because the editor reads the text of that element back. Put labels and icons in other elements.
- Always keep the element of an inline field stable. A changed `key` or a conditional wrapper ends the inline edit.
- In edit mode, never put an inline field inside a `<button>` or a `<summary>`, because a typed space presses it, see [core/editing.md](../core/editing.md#the-element-of-an-inline-field).
- Add the CSS of [Empty fields](../core/editing.md#empty-fields) to your global stylesheet, because the editor sets `display: inline-block` on an empty field, also on a heading or a table cell.
- Always draw the element in edit mode also when the field is empty, because the editor clicks into it.
- Never format, truncate, or change the case of an inline value in JavaScript, because the editor would save the changed text. Use CSS.
- Never draw one field twice with `annotate('field')`.
- A single-line field takes no line break. A `multiline` field does. Use `white-space: pre-line` in CSS to show the breaks.

[core/editing.md](../core/editing.md#inline-editing) has the full rules.

### Slots

A slot is a place in a block that holds child blocks. The schema declares it under `slots`. [core/content-model.md](../core/content-model.md#slots) lists its keys.

```ts
type VitrantSlotProps = BlockProps & { readonly name: string; readonly annotated?: boolean }
```

| Case | Write |
| --- | --- |
| The adapter can add the container | `<VitrantSlot {...props} name="items" />`. In edit mode it adds a `div` with the slot annotation. In production it adds nothing |
| Your element is the container (`ul`, a grid) | `<ul {...slotAnnotatorOf(props)('items')}><VitrantSlot {...props} name="items" annotated /></ul>` |

Use the second form for lists and grids. A `div` between a grid and its items breaks the layout in the editor only.

A repeatable slot holds many items of one type: set `itemType`, `defaultItem`, `addLabel`, `min`, and `max`. The item block sets `internal: true`, so the palette does not offer it alone. A slot that must take several block types uses `allow` in place of `itemType`. The form block below is an example: its slot `fields` allows the field blocks.

- When `node.slots?.['items']` is empty, draw no list for a visitor. Draw the container in edit mode, so an editor can add the first item.
- Always give the empty container a width where its width comes from its content, such as in a flex row. The editor gives an empty slot element `display: block` and a minimum height of 40 px, and no width. A slot of width zero takes no click and no drop. Set it on your own class, such as `.language-list:empty { min-inline-size: 8rem; }`. [The language and country switch](site.md#the-language-and-country-switch) shows a list of this kind.
- Never reorder, filter, or slice the children of a slot, because the editor then shows an order that the content does not have.

### Server blocks and client blocks

A block is a server component unless the first statement of its own file is `'use client'`.

| The block needs | Make it |
| --- | --- |
| Only its props | A server block. It ships no JavaScript |
| State, an effect, an event handler, or a hook | A client block |

- Always put `'use client'` in the block file. A file that only re-exports a client component stops the build.
- Never make a block `async`, because the edit page runs every block as a client component.
- A server block calls `annotatorOf()`, `vitrantPageOf()`, and the other plain functions. It cannot call a hook.
- A client block can hold server blocks in a slot. A server block can hold client blocks.
- A client block gets the link table of the page in its payload. Keep blocks that need no state as server blocks.

### Entry properties

`context.entry.properties` holds the fields of the page template. Use it when a block repeats a value of the page, such as the title as an accessible name or a date under a heading. Read it, never store it. In edit mode the values follow the draft.

### Render mode

Use `isEditMode(context)` of `@vitrant/react` to draw empty elements and placeholders for the editor.

| `renderMode` | Audience | What a block does |
| --- | --- | --- |
| `production` | Visitors | Full behaviour |
| `preview` | A person who looks at a draft | Looks like production. Sends no form, counts no view |
| `edit` | The editor on the canvas | Draws empty fields, opens closed panels, does not navigate, does not send |

- Always open menus, tabs, accordions, and disclosure panels in edit mode, or give the editor a way to open them, because a hidden block cannot be clicked.
- Never autoplay or animate away content in edit mode.

### Unknown, hidden, and failed blocks

| Case | A visitor gets | The editor gets |
| --- | --- | --- |
| A block that an editor hid | Nothing | The block, marked hidden |
| A type your build does not have | Nothing | `Unknown block type "<type>"` |
| A block that throws | Nothing. Its neighbours render | `Block "<type>" failed to render.` |
| A placed variant that cannot be shown | Nothing | [A sentence that says what to do](../core/editing.md#what-differs-from-the-production-render) |

A block that throws on a prerendered page stops `next build`. Next names the page. Fix the block: check each value before you use it, because old content and drafts can miss fields.

### Rules for a good block

- Always set `label`, `description`, `useWhen`, and `placeholder` in the schema, and a `label` and `description` on each field, because editors read them in the admin.
- Always handle the missing value of each field, also of a required one, because a draft can be incomplete.
- Always make ids from `context.occurrenceId`, because one block can appear twice on a page.
- Never fetch content in a block. Content comes in `node.props`.
- Never use `window` or `document` during render, because the server renders first.
- Never use `Math.random()` or the current time in markup, because the server and the browser must agree.
- A short block between other blocks, such as a table row or a menu link, gets the toolbar of the editor inside it, over its text. In edit mode, give it at least 48 px of space above the text with a class of your own. See [core/editing.md](../core/editing.md#the-toolbar-of-a-short-block).

### Try a block alone

Open `http://localhost:3000/_vitrant/harness?block=hero` in dev. It shows the block with sample values and an edit session. Add `&capture` to show the block alone. Internal blocks are not in the list.

The harness gives a `richtext` field its example as a plain string, not as a document. `VitrantRichText` and `richTextHasText()` take both. A block that tests the value with `isRichTextDocument()` draws nothing here.

A production build serves `/_vitrant/harness` too, as long as the file `src/app/(tools)/%5Fvitrant/harness/page.tsx` exists. `vitrant-next init` writes that file. The page shows your block schemas with sample values and reads no content. When a production site must not have the page, delete the file and set `harness: false`, else `next dev` asks for the file.

The palette of the editor shows an image of each block. Put `public/_vitrant/examples/<type>.webp` or `<type>.png` for each block type, then build. In a type with `/`, write `__`. A schema can name its own image with `example`. [core/content-model.md](../core/content-model.md#guidance-and-example-images) gives the guidance.
