# Nuxt: write a block

This file is one of the topic files of the Nuxt docs. Read [setup.md](setup.md) first. [llms.txt](../llms.txt) says when to read each file.

## Contents

- [Write a block](#write-a-block)

## Write a block

Read this when you add or change a block.

A block is a schema and a component. The schema says what an editor can change. The component draws it. See [core/content-model.md](../core/content-model.md#block-schemas) for every schema key and [core/content-model.md](../core/content-model.md#field-types) for every field type and option.

### The schema

File `app/blocks/QuoteBlock.schema.ts`:

```ts file=app/blocks/QuoteBlock.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'quote',
  label: 'Quote',
  description: 'A quoted sentence with the person who said it.',
  useWhen: 'Use it to let a customer or an expert speak in their own words.',
  synonyms: ['testimonial', 'citation', 'review'],
  schemaVersion: 1,
  category: 'text',
  placeholder: 'A quote with no words yet. Type the quote here.',
  fields: {
    text: {
      type: 'text',
      required: true,
      inline: true,
      multiline: true,
      max: 300,
      description: 'The words of the person, without quotation marks.',
      example: 'The plans made our balcony a garden.',
    },
    author: { type: 'text', inline: true, max: 80, description: 'The name of the person.', example: 'Mira Holt' },
    source: { type: 'link', kinds: ['external'], label: 'Source link', description: 'Where the quote comes from.' },
    tone: {
      type: 'enum',
      options: ['plain', 'accent'],
      labels: { plain: 'Plain', accent: 'Accent colour' },
      default: 'plain',
      label: 'Tone',
    },
    large: { type: 'boolean', default: false, label: 'Large type' },
  },
}

export default schema
```

Rules that make a block good for editors:

- Always give a block a `label`, a `description`, a `useWhen` sentence, `synonyms`, and a `category`. The palette and its search use them.
- Always give every field a `label` or a clear key, and a `description` when the key does not say everything. Give text fields an `example`.
- Always give an `enum` the `labels` of its options, and a `default`.
- Always set `inline: true` on a `text` field that the page shows as the text of an element, such as a heading, a button text, or a link text, and spread `annotate('<field>')` on that element. Without both, a click only selects the block.
- In edit mode, never put an annotated element inside a `<button>` or a `<summary>`, because a typed space presses it, see [core/editing.md](../core/editing.md#the-element-of-an-inline-field).
- Add the CSS of [Empty fields](../core/editing.md#empty-fields) to your global stylesheet, because the editor sets `display: inline-block` on an empty field, also on a heading or a table cell.
- Keep a field in the panel when the page does not show it as text: a value in an attribute (alt text, input placeholder, frame title), a text that only a screen reader reads, a value that code reads (an address, a form field name, a language tag), and every field of a template.
- Always set `max` to the length your layout can hold.
- Always declare `semantics` on a heading field, such as `{ role: 'heading', level: 2 }`, or `{ role: 'none' }` for a kicker. Anchors, the outline, and the checks read it.
- Never use one field for a list. A repeatable part is a slot with an item block.
- Never change the type or the key of a field, or tighten a limit, on a block that has stored content. Add a new field or a new block type. See [core/content-model.md](../core/content-model.md#schema-changes).

### The component

File `app/blocks/QuoteBlock.vue`:

```vue file=app/blocks/QuoteBlock.vue
<template>
  <figure
    class="quote"
    :data-tone="tone"
    :data-large="node.props.large === true ? '' : undefined"
    v-bind="annotate()"
  >
    <blockquote v-bind="annotate('text')">{{ node.props.text }}</blockquote>
    <figcaption v-if="hasText(node.props.author) || editing">
      <a v-if="link !== undefined && !editing" :href="link.href" :rel="link.rel?.join(' ')">
        {{ node.props.author }}
      </a>
      <span v-else v-bind="annotate('author')">{{ node.props.author }}</span>
    </figcaption>
  </figure>
</template>

<script setup lang="ts">
import { type BlockProps, hasText, isEditMode, isLinkRef, useAnnotate } from '@vitrant/vue'
import { computed } from 'vue'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const editing = computed(() => isEditMode(props.context))
const tone = computed(() => (props.node.props.tone === 'accent' ? 'accent' : 'plain'))
const link = computed(() => (isLinkRef(props.node.props.source) ? props.context.resolveLink(props.node.props.source) : undefined))
</script>
```

`data-tone` and `data-large` are hooks for your CSS. Style them in a `<style>` block of the component or in your style sheet, from the design of the user.

A block component gets exactly two props, `node` and `context`. Declare them with `defineProps<BlockProps>()`.

| `node` key | Value |
| --- | --- |
| `type` | The block type |
| `props` | The field values, as `Record<string, unknown>` |
| `slots` | The child blocks of each slot |
| `occurrenceId` | Unique on the page. Use it for element ids |
| `sourceNodeId` | The id of the node in the entry. It repeats when a reference places the node twice |
| `hiddenBy` | Set when a rule hides the node. The adapter handles it |

| `context` key | Value |
| --- | --- |
| `siteId`, `locale`, `route` | The site, the language, and the path of the entry |
| `renderMode` | `production`, `preview`, or `edit`. Test for edit with `isEditMode(context)` |
| `nodeId`, `occurrenceId` | The ids of this block |
| `headings` | The headings of the page with their anchors |
| `entry.properties` | The properties of the entry, read only. The draft values on the edit page |
| `experiments` | The experiment parts this visitor sees |
| `resolveLink(ref)` | `{ href, external, rel? }`, or undefined when the target is not published |
| `assetUrl(ref, options?)` | A signed file URL. Prefer `useVitrantImage()` for images |

`useBlockContext()` returns the same context in a child component of a block.

Rules for components:

- Spread `annotate()` on the outer element. Spread `annotate('<field>')` on the element that shows an inline field. Outside edit mode both return `{}`.
- Check each value: `hasText()` for text, `typeof value === 'number'`, `value === true`, `isLinkRef()`, `isAssetRef()`, `isTableValue()`, `isResolvedListing()`, `isListingItem()`. Test a rich text with `textFromDocument(value).trim()` of `@vitrant/vue`. A cleared text field holds `''`.
- Render nothing visible for a missing value in production. In edit mode keep the annotated element, so the editor can type into it.
- Do not follow links in edit mode. Show a plain element, so a click selects the text.
- A short block between other blocks, such as a table row or a menu link, gets the toolbar of the editor inside it, over its text. In edit mode, give it at least 48 px of space above the text with a class of your own. See [core/editing.md](../core/editing.md#the-toolbar-of-a-short-block).
- The component renders on the server. Use `window` and `document` only in `onMounted` or in event handlers.
- Style with your own classes. Do not use inline `style` attributes except custom properties such as `--image-focus`.

### Field types in a component

| Field type | Value in `node.props` | Read it with |
| --- | --- | --- |
| `text` | `string` | `hasText()` |
| `richtext` | a rich text document. In the block harness, a plain string | `VitrantRichText`, which draws both |
| `number` | `number` | `typeof value === 'number'` |
| `boolean` | `boolean` | `value === true` |
| `enum` | one of `options` | compare with the options, with a fallback |
| `date` | ISO 8601 text | `hasText()`, then `Intl.DateTimeFormat` with `context.locale`. For the time zone, see [Dates, numbers, and money](site.md#dates-numbers-and-money) |
| `asset` | an asset reference | `useVitrantImage()` or `context.assetUrl()` |
| `link` | a link reference | `isLinkRef()`, then `context.resolveLink()` |
| `reference` | a `ListingItem`, `null`, or `{ entryId }` on the canvas | `isListingItem()` |
| `query` | a `ResolvedListing` | `isResolvedListing()` |
| `table` | a table value | `isTableValue()`, then `VitrantTable` |
| `section-style` | the id of a style | [Section styles](templates.md#section-styles) |
| `form-destination` | a destination of the site | do not read it |

A block with a number, a date, and a reference field looks like this.

File `app/blocks/FeaturedEntry.schema.ts`:

```ts file=app/blocks/FeaturedEntry.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'featured-entry',
  label: 'Featured article',
  description: 'One article as a card, with an offer date and a price.',
  useWhen: 'Use it to point at one article. For the newest articles, use Article list.',
  synonyms: ['teaser', 'highlight', 'card'],
  schemaVersion: 1,
  category: 'listing',
  placeholder: 'A card with no article yet. Choose one in the Article field.',
  fields: {
    entry: { type: 'reference', templates: ['article'], required: true, label: 'Article' },
    price: { type: 'number', min: 0, label: 'Price', example: 26.9 },
    currency: {
      type: 'text',
      pattern: '^[A-Z]{3}$',
      patternMessage: 'Write the three capital letters of the currency, such as CHF.',
      label: 'Currency',
      description: 'Leave it empty for the currency of the country of the page.',
      example: 'CHF',
    },
    until: { type: 'date', label: 'Offer ends', description: 'Leave it empty for an offer without an end.' },
  },
  breakpoints: [320, 640, 1024],
}

export default schema
```

File `app/blocks/FeaturedEntry.vue`:

```vue file=app/blocks/FeaturedEntry.vue
<template>
  <article class="featured" v-bind="annotate()">
    <template v-if="entry !== undefined">
      <img v-if="image !== undefined" v-bind="image.attributes">
      <h3>
        <a
          v-if="entry.path !== undefined && !editing"
          :href="address(entry.path)"
        >
          {{ title }}
        </a>
        <span v-else>{{ title }}</span>
      </h3>
      <p v-if="price !== undefined">{{ price }}</p>
      <p v-if="until !== undefined">
        <time :datetime="until.value">{{ until.text }}</time>
      </p>
    </template>
    <p v-else-if="editing">{{ schema.placeholder }}</p>
  </article>
</template>

<script setup lang="ts">
import {
  type BlockProps,
  currencyOfLocale,
  hasText,
  isEditMode,
  isListingItem,
  useAnnotate,
  useRenderEnvironment,
  type VitrantPublicConfig,
  vitrantImageOf,
} from '@vitrant/vue'
import { computed } from 'vue'
import schema from './FeaturedEntry.schema.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const address = useVitrantAddress()
const environment = useRenderEnvironment()
const site = useRuntimeConfig().public['vitrant'] as VitrantPublicConfig
const editing = computed(() => isEditMode(props.context))
const entry = computed(() => (isListingItem(props.node.props.entry) ? props.node.props.entry : undefined))
const title = computed(() => (hasText(entry.value?.properties['title']) ? entry.value.properties['title'] : ''))
const image = computed(() =>
  vitrantImageOf(environment, entry.value?.properties['ogImage'], { widths: schema.breakpoints, sizes: '20rem' }),
)
const price = computed(() => {
  const value = props.node.props.price
  if (typeof value !== 'number') {
    return undefined
  }
  const typed = props.node.props.currency
  const currency = hasText(typed) && /^[A-Z]{3}$/.test(typed) ? typed : currencyOfLocale(site, props.context.locale)
  const money = currency === undefined ? {} : { style: 'currency' as const, currency }
  return new Intl.NumberFormat(props.context.locale, money).format(value)
})
const until = computed(() => {
  const value = props.node.props.until
  const day = hasText(value) ? value.slice(0, 10) : ''
  const at = new Date(`${day}T00:00:00Z`)
  if (Number.isNaN(at.getTime()) || at.toISOString().slice(0, 10) !== day) {
    return undefined
  }
  return { value: day, text: new Intl.DateTimeFormat(props.context.locale, { dateStyle: 'long', timeZone: 'UTC' }).format(at) }
})
</script>
```

### Slots

A slot is a list of child blocks. Declare it in `slots`:

- `{ label, allow: ['text', 'quote'] }` takes several block types.
- `{ label, itemType: 'card', addLabel }` is a list of one type. The item block usually has `internal: true`.
- `min`, `max`, and `require` set limits. A slot key must not equal a field key.

Render a slot with `VitrantSlot`:

| Prop | Type | Default | Effect |
| --- | --- | --- | --- |
| `name` | `string` | required | The slot key |
| `annotated` | `boolean` | `false` | Your own element already carries `annotateSlot(name)` |
| `tag` | `string` | `'div'` | The element that `VitrantSlot` adds in edit mode when `annotated` is false |

Outside edit mode `VitrantSlot` adds no element. In edit mode, without `annotated`, it adds a wrapper element. A wrapper breaks a list, a grid, or a flex row. So the normal form is: spread `annotateSlot('<name>')` on your container, and pass `annotated`.

The block below is the list of a language switch. [The language switch](site.md#the-language-switch) holds its item block and the published versions of the page.

File `app/blocks/LocaleSwitch.schema.ts`:

```ts file=app/blocks/LocaleSwitch.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'locale-switch',
  label: 'Language switch',
  description: 'Short links to the other languages of the site, with the current language marked.',
  useWhen: 'Use it once in the site header of every language, with a link to each language of the site.',
  synonyms: ['translation', 'country', 'region', 'i18n'],
  schemaVersion: 1,
  category: 'navigation',
  fields: {
    label: {
      type: 'text',
      max: 40,
      default: 'Language',
      label: 'List label',
      description: 'Read out by screen readers before the languages.',
      searchable: false,
    },
  },
  slots: {
    locales: {
      label: 'Languages',
      itemType: 'locale-link',
      addLabel: 'Add language',
      min: 1,
      max: 12,
    },
  },
}

export default schema
```

File `app/blocks/LocaleSwitch.vue`:

```vue file=app/blocks/LocaleSwitch.vue
<template>
  <li class="locale-switch" v-bind="annotate()">
    <span :id="labelId" class="visually-hidden">{{ label }}</span>
    <ul class="locale-switch__list" :aria-labelledby="labelId" v-bind="annotateSlot('locales')">
      <VitrantSlot name="locales" annotated />
    </ul>
  </li>
</template>

<script setup lang="ts">
import { type BlockProps, hasText, useAnnotate, useAnnotateSlot, VitrantSlot } from '@vitrant/vue'
import { computed } from 'vue'
import schema from './LocaleSwitch.schema.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const annotateSlot = useAnnotateSlot()
const labelId = computed(() => `locale-switch-${props.node.occurrenceId.replace(/[^A-Za-z0-9_-]/g, '-')}`)
const label = computed(() => {
  const value = props.node.props.label
  const fallback = schema.fields['label']?.default
  return hasText(value) ? value : hasText(fallback) ? fallback : ''
})
</script>

<!-- ... the style block of the language switch -->
```

Rules for slots:

- Always render the container in edit mode, also when the slot is empty. The editor draws **Add** into it. A `v-if` on the number of items must also be true in edit mode, as in the [menu item](templates.md#menus).
- Always give the empty container a width where its width comes from its content, such as a flex row. The editor gives an empty slot element `display: block` and a minimum height of 40 px, and no width. A slot of width zero gets no **Add** area and takes no click and no drop. For the list of the language switch above, add `.locale-switch__list:empty { min-inline-size: 8rem; }`.
- Always check a layout with each count of items from zero to the maximum. No item stands alone on a row beside empty space, see [core/editing.md](../core/editing.md#look-and-layout). [Section styles](templates.md#section-styles) shows a grid that does this.
- Never wrap `VitrantSlot` in an extra element per item. If your layout needs a box around each item, loop over the nodes yourself with `slotList(node.slots, '<name>')` and render each with `VitrantNodeList`, as in [Section styles](templates.md#section-styles).

`VitrantNodeList` takes the prop `nodes`. It renders them with the boundary of each block, so a failed block and an unknown type are handled.

### Inline fields

An inline field is a field an editor changes by typing on the page. Set `inline: true` in the schema, and put `v-bind="annotate('<field>')"` on the one element whose text is the field value.

- The element must hold only the value. Do not add icons, quotes marks, or other text inside it.
- Draw marks such as quotation marks or a required star with CSS or with a sibling element.
- Keep the element in edit mode while the value is empty.
- For rich text, annotate the element around `VitrantRichText`.
- For an image field, put `annotate('image')`, with the key of the field, on the element that shows it: the `img`, a `picture`, or a `video`. It makes the picture selectable on the canvas, and it lets the **Edit photo** dialog show the picture in the frame that the page draws it in, with the `object-fit` and `object-position` of the element.
- For an image that is a CSS background, mark the element that paints it. The dialog then assumes `cover` and uses the focal point.
- The mark exists only in edit mode, so production markup stays clean. Mark only an image field of the block itself, and not the picture of another entry. When the block draws a placeholder for an empty image field in edit mode, mark the placeholder.

See [core/editing.md](../core/editing.md#inline-editing).

### Entry properties in a block

A block reads facts of its entry from `context.entry.properties`. For example, a block shows the date of its article:

```ts
const date = computed(() => props.context.entry.properties['publishedAt'])
```

Use this instead of a second block field that repeats the property.

### Headings and anchors

`context.headings` holds the anchor of every heading field of the page. Give your heading element that id, so links and a table of contents work.

File `app/blocks/anchors.ts`. `tableOfContentsTree()` is only for a table of contents block that reads `context.headings`.

```ts file=app/blocks/anchors.ts
import type { BlockContext, SnapshotHeading } from '@vitrant/vue'

export interface TableOfContentsItem {
  readonly anchor: string
  readonly text: string
  readonly level: number
  readonly children: readonly TableOfContentsItem[]
}

export const TABLE_OF_CONTENTS_TOP_LEVEL = 2

/**
 * Reads the anchor publish resolved for the heading of this block, so the heading renders the id a link points at.
 */
export function anchorOf(context: Pick<BlockContext, 'headings' | 'nodeId' | 'occurrenceId'>): string | undefined {
  const own = context.headings.find((heading) => heading.occurrenceId === context.occurrenceId)
  return (own ?? context.headings.find((heading) => heading.nodeId === context.nodeId))?.anchor
}

/**
 * Nests the headings of a page from level 2 down to the lowest level asked for. The page title, level 1, is left
 * out, and a heading that skips a level nests under the nearest one above it.
 */
export function tableOfContentsTree(headings: readonly SnapshotHeading[], lowestLevel: number): readonly TableOfContentsItem[] {
  const roots: TableOfContentsItem[] = []
  const trail: { readonly level: number; readonly children: TableOfContentsItem[] }[] = []
  for (const heading of headings) {
    if (heading.level < TABLE_OF_CONTENTS_TOP_LEVEL || heading.level > lowestLevel || heading.text.trim().length === 0) {
      continue
    }
    while (trail.length > 0 && (trail.at(-1)?.level ?? 0) >= heading.level) {
      trail.pop()
    }
    const children: TableOfContentsItem[] = []
    const item: TableOfContentsItem = { anchor: heading.anchor, text: heading.text, level: heading.level, children }
    ;(trail.at(-1)?.children ?? roots).push(item)
    trail.push({ level: heading.level, children })
  }
  return roots
}
```

File `app/blocks/HeadingBlock.schema.ts`:

```ts file=app/blocks/HeadingBlock.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'heading',
  label: 'Heading',
  description: 'One heading that starts a section of the page and gets an anchor.',
  useWhen: 'Use it to start a section of running text. The page title is level 1, so start at level 2.',
  synonyms: ['section', 'subheading', 'chapter', 'anchor', 'h2'],
  schemaVersion: 1,
  category: 'text',
  fields: {
    text: {
      type: 'text',
      required: true,
      inline: true,
      max: 120,
      label: 'Heading text',
      description: 'The words of the heading. Keep them short: the table of contents lists them.',
      example: 'How delivery works',
      semantics: { role: 'heading', levelField: 'level' },
      searchable: { weight: 4 },
    },
    level: {
      type: 'enum',
      options: ['2', '3', '4'],
      labels: { '2': 'Level 2, a section', '3': 'Level 3, a part of a section', '4': 'Level 4, a part of that' },
      default: '2',
      label: 'Level',
      description: 'How the heading nests under the ones above it. Do not skip a level.',
    },
  },
}

export default schema
```

File `app/blocks/HeadingBlock.vue`:

```vue file=app/blocks/HeadingBlock.vue
<template>
  <div class="heading" v-bind="annotate()">
    <component
      :is="tag"
      :id="anchor"
      class="heading__text"
      v-bind="annotate('text')"
    >
      {{ node.props.text }}
    </component>
  </div>
</template>

<script setup lang="ts">
import { type BlockProps, DEFAULT_HEADING_LEVEL, headingLevelIn, useAnnotate } from '@vitrant/vue'
import { computed } from 'vue'
import { anchorOf } from './anchors.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const tag = computed(() => `h${headingLevelIn({ field: 'text', level: DEFAULT_HEADING_LEVEL, levelField: 'level' }, props.node.props)}`)
const anchor = computed(() => anchorOf(props.context))
</script>

<!-- ... the style block of the heading -->
```

### The block registry

The module builds the registry from your block folder. You write no registry code. It loads each component only when a page uses it.

You need the registry functions only for a render outside the module, such as your own unit test:

```ts
import { createBlockRegistry, mergeBlockRegistries, provideBlockRegistry } from '@vitrant/vue'
import { defineComponent, h } from 'vue'

const Plain = defineComponent({ props: ['node', 'context'], setup: () => () => h('div') })

export function useTestRegistry(): void {
  provideBlockRegistry(mergeBlockRegistries(createBlockRegistry({ quote: Plain }), createBlockRegistry({ text: Plain })))
}
```

Call such a function in the `setup` of a component.

### A failed block

If a block throws while it renders, the page still renders. Visitors see nothing in the place of the block. The editor sees `Block "<type>" failed to render.` and the admin gets a report. A type that has no component shows `Unknown block type "<type>"` in the editor and nothing on the site. A placed variant that cannot be shown leaves [a sentence that says what to do](../core/editing.md#what-differs-from-the-production-render) in the editor.

Do not use a throw for a normal empty state. Check the value and render the empty state.

### Look at one block alone

Open `http://127.0.0.1:3000/_vitrant/harness?block=quote` while `nuxt dev` runs. It shows the block with the `example` of each field, with the editing outlines, and without Vitrant. Change the properties on the page to test long text, empty values, and many items.

The harness gives a `richtext` field its example as a plain string, not as a document. `VitrantRichText` and `textFromDocument()` take both. A block that tests the value with `isRichTextDocument()` draws nothing here, and its example image is blank.

Verify for every new block:

1. The harness shows it, and each inline field accepts text.
2. `npm run dev` prints no lint error for its schema.
3. The palette of the editor offers it with its label and description.
4. A page with the block, published with all fields empty that may be empty, still looks right.
