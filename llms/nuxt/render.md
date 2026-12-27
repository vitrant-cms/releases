# Nuxt: render content

This file is one of the topic files of the Nuxt docs. Read [setup.md](setup.md) first. [llms.txt](../llms.txt) says when to read each file.

## Contents

- [Render content](#render-content)

## Render content

Read this when a block shows text, images, links, tables, embeds, or a form.

### Rich text

`VitrantRichText` renders a rich text value in place. It adds no element of its own.

File `app/blocks/TextBlock.schema.ts`:

```ts file=app/blocks/TextBlock.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'text',
  label: 'Text',
  description: 'Running text with paragraphs, lists, and links.',
  useWhen: 'Use it for the running text of a page. For the opening headline, use Hero.',
  synonyms: ['paragraph', 'copy', 'body text', 'rich text', 'article'],
  schemaVersion: 2,
  category: 'text',
  fields: {
    body: {
      type: 'richtext',
      required: true,
      inline: true,
      nodes: ['paragraph', 'hardBreak', 'bulletList', 'orderedList', 'listItem'],
      marks: ['bold', 'italic', 'link'],
      example: 'We deliver seeds and soil for small gardens. Every box comes with a planting plan for the season.',
      semantics: { role: 'body' },
    },
  },
}

export default schema
```

File `app/blocks/TextBlock.vue`:

```vue file=app/blocks/TextBlock.vue
<template>
  <div class="text" v-bind="annotate()">
    <div class="text__body" v-bind="annotate('body')">
      <VitrantRichText :value="node.props.body" :components="PROSE_COMPONENTS" />
    </div>
  </div>
</template>

<script setup lang="ts">
import { type BlockProps, useAnnotate, VitrantRichText } from '@vitrant/vue'
import { PROSE_COMPONENTS } from './prose.ts'

defineProps<BlockProps>()
const annotate = useAnnotate()
</script>
```

| Prop | Type | Default | Effect |
| --- | --- | --- | --- |
| `value` | `unknown` | required | A rich text document, or a plain string, which becomes paragraphs |
| `components` | `RichTextComponents` | `DEFAULT_RICH_TEXT_COMPONENTS` | The element or component for each node and mark |

- Node keys: `paragraph`, `heading`, `bulletList`, `orderedList`, `listItem`, `blockquote`, `hardBreak`.
- Mark keys: `bold`, `italic`, `underline`, `strike`, `code`, `link`.
- A value in the map is a tag name or a Vue component. A component gets the children in its default slot. A heading component gets `level`. A link component gets `href`.
- A heading without an entry renders as `h1` to `h6` by its level. Another node without an entry renders its children only.
- A link with an unsafe address renders as text.
- Limit the editor to what your layout can draw with `nodes`, `marks`, and `headingLevels` in the schema.

The text block gives `components` the map `PROSE_COMPONENTS` of the site. The file `app/blocks/prose.ts` holds it, and [Tables](#tables) shows the file.

`renderRichText(value, components)` returns the same children for a render function. Never use `v-html` for rich text.

Style lists, links, and paragraphs inside your text element. Check a link, a long word, and two paragraphs.

### Images

Use `useVitrantImage()` in `setup`. It returns a computed `VitrantImage`, or undefined when the value is not an image reference.

The image, its focal point, and its alt text are panel fields. The editor never types them on the page. `sizes` describes the layout of the sample. Do not copy the value: give the real width of the image in your layout.

| Option | Type | Default | Effect |
| --- | --- | --- | --- |
| `widths` | `number[]` | the `breakpoints` of the block, else 320, 480, 640, 768, 1024, 1280, 1536, 1920, 2560 | The widths in `srcset` |
| `sizes` | `string` | `'100vw'` | The `sizes` attribute. Always set it to the real width of the image |
| `format` | `AssetFormat` | chosen by the API | A file format |
| `alt` | `string` | the alt text of the field, else of the media library, else `''` | The alt text |
| `loading` | `'lazy'` or `'eager'` | `'lazy'` | Use `'eager'` for the first image of a page |

`VitrantImage` holds:

- `attributes`: `src`, `srcset`, `sizes`, `alt`, `width`, `height`, `loading`, `decoding`. Spread them on an `img`.
- `placeholder`: `{ colour, dataUri? }`, when known.
- `focal`: `{ x, y }` from 0 to 1, when an editor set a focal point.

File `app/blocks/image-style.ts` gives the placeholder and the focal point to your CSS:

```ts file=app/blocks/image-style.ts
import type { VitrantImage } from '@vitrant/vue'

/**
 * Hands the placeholder colour and the focal point of an image to the stylesheet as custom properties, so the site's
 * CSS decides how a loading image looks and where a cropped image centres.
 */
export function imageStyle(image: VitrantImage): Readonly<Record<string, string>> {
  return {
    ...(image.placeholder === undefined ? {} : { '--image-placeholder': image.placeholder.colour }),
    ...(image.focal === undefined ? {} : { '--image-focus': `${Math.round(image.focal.x * 100)}% ${Math.round(image.focal.y * 100)}%` }),
  }
}
```

The hero is the first block of a page, so its image loads at once. File `app/blocks/HeroBlock.schema.ts`:

```ts file=app/blocks/HeroBlock.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'hero',
  label: 'Hero',
  description: 'The opening of a page: a headline, an intro, and one call to action.',
  useWhen: 'Use it once at the top of a landing page. For running text further down, use Text.',
  synonyms: ['banner', 'header', 'masthead', 'intro', 'teaser'],
  schemaVersion: 1,
  category: 'layout',
  fields: {
    headline: {
      type: 'text',
      required: true,
      inline: true,
      max: 120,
      description: 'The first line a visitor reads. Keep it short.',
      example: 'Grow vegetables on a balcony',
      semantics: { role: 'heading', level: 1 },
      searchable: { weight: 5 },
    },
    intro: {
      type: 'text',
      inline: true,
      multiline: true,
      max: 400,
      description: 'One or two sentences under the headline.',
      example: 'Plans, seeds, and tools for small spaces, delivered each season.',
      semantics: { role: 'summary' },
      searchable: { weight: 2 },
    },
    cta: {
      type: 'link',
      kinds: ['internal', 'external'],
      label: 'Button link',
      description: 'The page the button opens.',
      semantics: { role: 'primaryLink' },
    },
    ctaLabel: {
      type: 'text',
      max: 40,
      label: 'Button label',
      description: 'The words on the button. Say what happens when a visitor clicks it.',
      example: 'See the plans',
    },
    image: {
      type: 'asset',
      accept: ['image'],
      description: 'Shown across the top of the block, above the headline.',
      semantics: { role: 'media' },
    },
  },
  breakpoints: [640, 1024, 1536, 2560],
}

export default schema
```

File `app/blocks/HeroBlock.vue`:

```vue file=app/blocks/HeroBlock.vue
<template>
  <header class="hero" v-bind="annotate()">
    <img
      v-if="image !== undefined"
      class="hero__image"
      :style="imageStyle(image)"
      v-bind="{ ...image.attributes, ...annotate('image') }"
    >
    <h1 :id="anchor" v-bind="annotate('headline')">{{ node.props.headline }}</h1>
    <p v-if="hasText(node.props.intro)" class="hero__intro" v-bind="annotate('intro')">{{ node.props.intro }}</p>
    <a
      v-if="link !== undefined"
      class="hero__action"
      :href="link.href"
      :rel="link.rel?.join(' ')"
    >
      {{ hasText(node.props.ctaLabel) ? node.props.ctaLabel : copy.readMore }}
    </a>
  </header>
</template>

<script setup lang="ts">
import { type BlockProps, hasText, isLinkRef, useAnnotate, useVitrantImage } from '@vitrant/vue'
import { computed } from 'vue'
import { siteCopy } from '../copy/site-copy.ts'
import { anchorOf } from './anchors.ts'
import { imageStyle } from './image-style.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const link = computed(() => (isLinkRef(props.node.props.cta) ? props.context.resolveLink(props.node.props.cta) : undefined))
const image = useVitrantImage(() => props.node.props.image, { sizes: '100vw', loading: 'eager' })
const anchor = computed(() => anchorOf(props.context))
const copy = computed(() => siteCopy(props.context.locale))
</script>
```

In your project, make `ctaLabel` inline, because an editor sees it as the button text. Add `inline: true` to the field and spread `annotate('ctaLabel')` on the link. In edit mode, show the stored value alone, without the fallback `copy.readMore`, because the page compares the text of the element with the stored value.

A card shows an image in a grid. File `app/blocks/Card.schema.ts`:

```ts file=app/blocks/Card.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'card',
  label: 'Card',
  description: 'One card: an image, a title, a short text, and a link.',
  schemaVersion: 1,
  internal: true,
  fields: {
    title: { type: 'text', required: true, inline: true, max: 80, example: 'Planting plans', semantics: { role: 'heading', level: 3 } },
    text: { type: 'text', inline: true, multiline: true, max: 240, example: 'A plan for each season.' },
    image: { type: 'asset', accept: ['image'] },
    link: { type: 'link', kinds: ['internal', 'external', 'asset'], label: 'Card link' },
  },
  breakpoints: [320, 480, 640, 1024],
}

export default schema
```

File `app/blocks/Card.vue`:

```vue file=app/blocks/Card.vue
<template>
  <div class="card" v-bind="annotate()">
    <img
      v-if="image !== undefined"
      v-bind="{ ...image.attributes, ...annotate('image') }"
    >
    <h3 v-bind="annotate('title')">
      <a v-if="link !== undefined && !editing" :href="link.href" :rel="link.rel?.join(' ')">
        {{ node.props.title }}
      </a>
      <template v-else>{{ node.props.title }}</template>
    </h3>
    <p
      v-if="hasText(node.props.text) || editing"
      v-bind="annotate('text')"
    >
      {{ node.props.text }}
    </p>
  </div>
</template>

<script setup lang="ts">
import { type BlockProps, hasText, isEditMode, isLinkRef, useAnnotate, useVitrantImage } from '@vitrant/vue'
import { computed } from 'vue'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const editing = computed(() => isEditMode(props.context))
const link = computed(() => (isLinkRef(props.node.props.link) ? props.context.resolveLink(props.node.props.link) : undefined))
const image = useVitrantImage(() => props.node.props.image, { sizes: '(min-width: 48rem) 22rem, 100vw' })
</script>

<style>
.card {
  /* ... the box, padding, border, and background of the card */
  & img {
    max-inline-size: 100%;
    block-size: auto;
  /* ... the space and radius of the image */
  }
/* ... the rules of the title and the text */
}
</style>
```

Rules for images:

- Always keep `width` and `height` on the `img`, which the attributes give, and let CSS scale it with `block-size: auto`. Then the page does not move while images load.
- Always declare the widths in `breakpoints` of the block. The API serves only widths of the default list and of the `breakpoints` in the active manifest, plus 64 and 160. Another width answers 400.
- Take the widths from the default list: 320, 480, 640, 768, 1024, 1280, 1536, 1920, 2560. The manifest lint prints the suggestion `breakpoints-off-ladder` for another width, such as 960.
- Never build an image URL from an asset id. It has no signature and answers 401.
- Always render the block well without an image.

`vitrantImageOf(environment, reference, options, blockType)` is the same computation outside a component, for example in a loop over list items. Get `environment` with `useRenderEnvironment()`.

For a video or a download, use `context.assetUrl(reference)` after `isAssetRef(value)`.

### Links

A link field holds a reference to a page, a file, or an external address. The editor chooses the target in the panel. Only the link text can be an inline field of its own. Resolve the reference:

```ts
const link = computed(() => (isLinkRef(props.node.props.link) ? props.context.resolveLink(props.node.props.link) : undefined))
```

```html
<a v-if="link !== undefined" :href="link.href" :rel="link.rel?.join(' ')">Label</a>
```

- An internal link resolves to the address that the publish wrote. It follows a rename after the next publish. An anchor is added when the editor chose one.
- An external link comes back with its `rel` values.
- A file link resolves to the signed file address.
- A target that is not published resolves to undefined. Then render no `a` element.
- Never join a locale and a path yourself. Use `sitePathUrl(site, locale, path)` from `@vitrant/vue` with the public configuration as `site`, and wrap it in `useVitrantAddress()`.

A normal `a` element loads a new document. `NuxtLink` gives a faster change of page inside the app. Both work with `link.href`. If the app runs below `app.baseURL` other than `/`, resolved links already carry that base, and `NuxtLink` adds it again. Use `a` for resolved links in that case.

### Tables

Cells of a `table` field are never typed on the canvas. The editor fills them in the panel at the right side, or pastes them from a spreadsheet.

When a task needs cells that are typed on the page, do not use the `table` field. Build two blocks:

- A table block with a slot `rows` and `itemType` set to the row block. Its container is `<tbody v-bind="annotateSlot('rows')">` with `<VitrantSlot name="rows" annotated />` inside.
- A row block with `internal: true`, with `<tr v-bind="annotate()">` as its root, one `text` field with `inline: true` for each column, and `<td v-bind="annotate('price')">{{ node.props.price }}</td>` for each field.

Your code then fixes the columns. The toolbar of a selected row can cover a cell, see [core/editing.md](../core/editing.md#the-toolbar-of-a-short-block).

Else use the `table` field: add `customFieldValues` and the `table` field type as in the sample configuration.

File `app/blocks/TableBlock.schema.ts`:

```ts file=app/blocks/TableBlock.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'table',
  label: 'Table',
  description: 'Rows and columns of data with a header row and a caption.',
  useWhen:
    'Use it for data a reader compares, such as prices or opening hours. Cells never span, so for boxes side by side use another block.',
  synonyms: ['data', 'grid', 'pricing', 'comparison', 'spreadsheet', 'matrix'],
  schemaVersion: 1,
  category: 'text',
  placeholder: 'A table with no cells yet. Add columns and rows in the Table field, or paste them from a spreadsheet.',
  fields: {
    title: {
      type: 'text',
      inline: true,
      max: 120,
      label: 'Heading',
      description: 'Shown above the table. Leave it empty for a table without a heading.',
      example: 'What each plan costs',
      semantics: { role: 'heading', level: 2 },
      searchable: { weight: 3 },
    },
    table: {
      type: 'table',
      required: true,
      label: 'Table',
      description: 'The columns, the rows, and the caption. Cells hold text and links, and the first row is the header.',
      searchable: true,
    },
  },
}

export default schema
```

File `app/blocks/TableBlock.vue`:

```vue file=app/blocks/TableBlock.vue
<template>
  <section class="table-block" v-bind="annotate()">
    <h2 v-if="hasText(node.props.title)" :id="anchor" v-bind="annotate('title')">
      {{ node.props.title }}
    </h2>
    <figure v-if="table !== undefined" class="table-block__figure">
      <figcaption v-if="hasText(table.caption)" class="table-block__caption">{{ table.caption }}</figcaption>
      <div class="table-block__scroll" tabindex="0">
        <VitrantTable
          :value="{ columns: table.columns, rows: table.rows }"
          :components="DATA_TABLE_COMPONENTS"
        />
      </div>
    </figure>
    <p v-else-if="editing" class="table-block__placeholder">{{ schema.placeholder }}</p>
  </section>
</template>

<script setup lang="ts">
import { type BlockProps, hasText, isEditMode, isTableValue, useAnnotate, VitrantTable } from '@vitrant/vue'
import { computed } from 'vue'
import { anchorOf } from './anchors.ts'
import { DATA_TABLE_COMPONENTS } from './prose.ts'
import schema from './TableBlock.schema.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const table = computed(() =>
  isTableValue(props.node.props.table) && props.node.props.table.columns.length > 0 ? props.node.props.table : undefined,
)
const editing = computed(() => isEditMode(props.context))
const anchor = computed(() => anchorOf(props.context))
</script>
```

| Prop of `VitrantTable` | Type | Default | Effect |
| --- | --- | --- | --- |
| `value` | `unknown` | required | A table value. Another value renders nothing |
| `components` | `TableComponents` | `DEFAULT_TABLE_COMPONENTS` | Parts: `table`, `caption`, `head`, `body`, `row`, `headerCell`, `cell`, `richText` |

The sample draws the caption outside the box that scrolls, and gives `VitrantTable` the value without the caption. Give the box `table-block__scroll` the style of [core/editing.md](../core/editing.md#wide-tables).

A component for `cell` or `headerCell` gets `column` and `align` (`'start'`, `'center'`, or `'end'`). A header cell also gets `scope="col"`. A tag name gets no `align`, so give a component when alignment must show. Always let a wide table wrap its columns first, and scroll inside its own box.

In the editor, a table of more than 200 rows can have more than one `<tbody>`, so style the rows and the cells, not the `<tbody>`. Give `VitrantTable` the row objects of `node.props`. If your block builds new row objects, the editor draws the whole table again after each edit.

The sample takes `DATA_TABLE_COMPONENTS` from `app/blocks/prose.ts`, the file with `PROSE_COMPONENTS` of the text block. The map gives the cells of the table to two components, and `richText` gives the rich text of a cell the map of the text block. File `app/blocks/prose.ts`:

```ts file=app/blocks/prose.ts
import type { RichTextComponents, TableComponents } from '@vitrant/vue'
import TableDataCell from '../components/TableDataCell.vue'
import TableHeaderCell from '../components/TableHeaderCell.vue'

export const PROSE_COMPONENTS: RichTextComponents = {
  nodes: { paragraph: 'p', bulletList: 'ul', orderedList: 'ol', listItem: 'li', blockquote: 'blockquote', hardBreak: 'br' },
  marks: { bold: 'strong', italic: 'em', underline: 'u', strike: 's', code: 'code', link: 'a' },
}

export const DATA_TABLE_COMPONENTS: TableComponents = {
  table: 'table',
  caption: 'caption',
  head: 'thead',
  body: 'tbody',
  row: 'tr',
  headerCell: TableHeaderCell,
  cell: TableDataCell,
  richText: PROSE_COMPONENTS,
```

File `app/components/TableHeaderCell.vue`:

```vue file=app/components/TableHeaderCell.vue
<template>
  <th class="data-table__header" :class="`data-table__header--${align}`" :scope="scope">
    <slot />
  </th>
</template>

<script setup lang="ts">
import type { TableColumn } from '@vitrant/vue'

defineProps<{ column: TableColumn; align: string; scope: string }>()
</script>
```

File `app/components/TableDataCell.vue`:

```vue file=app/components/TableDataCell.vue
<template>
  <td class="data-table__cell" :class="`data-table__cell--${align}`">
    <slot />
  </td>
</template>

<script setup lang="ts">
import type { TableColumn } from '@vitrant/vue'

defineProps<{ column: TableColumn; align: string }>()
```

### Embeds and consent

An embed field is a `text` field with `validators: ['embed-url']`. The administrator chooses the providers of the site under **Embeds**. Keep all built-in providers in the frontend. `requires.embedProviders` is a hard need: a site that does not allow one of these providers refuses your manifest. Leave it out.

File `app/blocks/EmbedBlock.schema.ts`:

```ts file=app/blocks/EmbedBlock.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'embed',
  label: 'Embed',
  description: 'A video, a map, a pen, or a playlist from an allowed provider. Paste the address of the page.',
  useWhen: 'Use it to show content that lives on another site, such as a video or a map, inside the page.',
  synonyms: ['video', 'youtube', 'map', 'iframe', 'playlist', 'media'],
  schemaVersion: 1,
  category: 'media',
  fields: {
    url: {
      type: 'text',
      required: true,
      max: 2000,
      validators: ['embed-url'],
      label: 'Address',
      description: 'A link from YouTube, Vimeo, Google Maps, OpenStreetMap, CodePen, or Spotify.',
      example: 'https://www.openstreetmap.org/export/embed.html?bbox=16.3650,48.2050,16.3800,48.2120&layer=mapnik',
    },
    title: {
      type: 'text',
      max: 120,
      description: 'Read by screen readers as the name of the frame.',
      example: 'Map of the way to our shop',
      semantics: { role: 'caption' },
    },
    caption: {
      type: 'text',
      inline: true,
      max: 200,
      description: 'Shown under the frame for every visitor.',
      example: 'The shop is a five minute walk from the station.',
    },
  },
}

export default schema
```

File `app/blocks/EmbedBlock.vue`:

```vue file=app/blocks/EmbedBlock.vue
<template>
  <figure class="embed" v-bind="annotate()">
    <p v-if="!hasText(node.props.url)" class="embed__empty" v-bind="annotate('url')">{{ copy.embedEmpty }}</p>
    <div
      v-else
      class="embed__box"
      :class="`embed__box--${embed.state}`"
      :style="aspect"
      v-bind="annotate('url')"
    >
      <iframe v-if="embed.state === 'granted'" class="embed__frame" v-bind="embed.frame" />
      <template v-else-if="embed.state === 'consent'">
        <p class="embed__notice">{{ copy.embedConsent(embed.label ?? '') }}</p>
        <button type="button" class="embed__allow" @click="embed.grant">{{ copy.embedAllow(embed.label ?? '') }}</button>
      </template>
      <p v-else class="embed__notice">{{ copy.embedUnknown }}</p>
    </div>
    <figcaption v-if="hasText(node.props.caption)" class="embed__caption" v-bind="annotate('caption')">{{ node.props.caption }}</figcaption>
  </figure>
</template>

<script setup lang="ts">
import { type BlockProps, hasText, useAnnotate, useVitrantEmbed } from '@vitrant/vue'
import { computed } from 'vue'
import { siteCopy } from '../copy/site-copy.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const copy = computed(() => siteCopy(props.context.locale))
const embed = useVitrantEmbed(
  () => props.node.props.url,
  () => ({ title: hasText(props.node.props.title) ? props.node.props.title : undefined }),
)
const aspect = computed(() =>
  embed.value.aspect === undefined ? {} : { '--embed-aspect': `${embed.value.aspect[0]} / ${embed.value.aspect[1]}` },
)
</script>
```

`useVitrantEmbed(address, options)` returns a computed object:

| Key | Value |
| --- | --- |
| `state` | `'unknown'` (no allowed provider), `'consent'` (ask first), or `'granted'` |
| `provider`, `label`, `aspect` | The provider, its name, and its `[width, height]` ratio |
| `frame` | In `granted`: the `iframe` attributes `src`, `title`, `loading`, `allow`, `allowfullscreen`, `referrerpolicy`, `sandbox` |
| `grant()` | Asks the consent hook and grants |

The options are `title` and `loading`. The server render is never `granted` for a provider that needs consent. `EMBED_SANDBOX` and `EMBED_REFERRER_POLICY` hold the values of the frame.

The built-in consent remembers a grant until the browser tab closes (`createSessionConsent()`). This consent covers embeds only, and experiments do not read it. To give the embeds the answer of your cookie banner, or of a consent tool, call `provideVitrantConsent(hook)` in `app.vue`, as [Rules about the visitor](site.md#rules-about-the-visitor) shows. A `VitrantConsentHook` has `granted(provider)`, `request(provider)`, which returns a promise of `boolean`, and `subscribe(listener)`, which returns a function that removes the listener. To allow fewer providers on a page, call `provideEmbedProviders(registry)` with a registry of `EmbedProvider` values from `@vitrant/vue`.

### Forms

Build a form from field blocks. A field block has one field of the type `form-input`, and it draws one input. The `form` block takes these blocks in its slot `fields`. It can also take a text block, or a row block that holds field blocks. Read the value of a field with `useVitrantFormInput(key)`. Read the published field order with `formDefinitionOf(node)`. The old block `form-field` still works, but never use it for a new form. The rules of the value are in [core/content-model.md](../core/content-model.md#typed-form-inputs). The samples of a form take their words from `siteCopy` of `app/copy/site-copy.ts`, which [page.md](./page.md#the-preview-notice) shows.

Each field block has the same shape. Only `type`, `label`, `description`, and `input` change. Declare one block type for each input type. The block type names are examples. Vitrant reads the field type `form-input`, not the name of the block.

| Block type | Files | `input` |
| --- | --- | --- |
| `form-text` | `FormText.schema.ts`, `FormText.vue` | `text` |
| `form-email` | `FormEmail.schema.ts`, `FormEmail.vue` | `email` |
| `form-tel` | `FormTel.schema.ts`, `FormTel.vue` | `tel` |
| `form-textarea` | `FormTextarea.schema.ts`, `FormTextarea.vue` | `textarea` |
| `form-select` | `FormSelect.schema.ts`, `FormSelect.vue` | `select` |
| `form-checkbox` | `FormCheckbox.schema.ts`, `FormCheckbox.vue` | `checkbox` |
| `form-radio` | `FormRadio.schema.ts`, `FormRadio.vue` | `radio` |

```ts file=app/blocks/FormText.schema.ts
import type { BlockSchema } from '@vitrant/vue'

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

```ts file=app/blocks/FormEmail.schema.ts
import type { BlockSchema } from '@vitrant/vue'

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

```ts file=app/blocks/FormTel.schema.ts
import type { BlockSchema } from '@vitrant/vue'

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

```ts file=app/blocks/FormTextarea.schema.ts
import type { BlockSchema } from '@vitrant/vue'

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

```ts file=app/blocks/FormSelect.schema.ts
import type { BlockSchema } from '@vitrant/vue'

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

```ts file=app/blocks/FormCheckbox.schema.ts
import type { BlockSchema } from '@vitrant/vue'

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

```ts file=app/blocks/FormRadio.schema.ts
import type { BlockSchema } from '@vitrant/vue'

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

The seven components are the same. Each one draws the shared component `VisitorInput.vue`. File `app/blocks/FormText.vue`:

```vue file=app/blocks/FormText.vue
<template>
  <VisitorInput :node="node" :context="context" />
</template>
<script setup lang="ts">
import type { BlockProps } from '@vitrant/vue'
import VisitorInput from '../components/VisitorInput.vue'

defineProps<BlockProps>()
</script>
```

Write `FormEmail.vue`, `FormTel.vue`, `FormTextarea.vue`, `FormSelect.vue`, `FormCheckbox.vue`, and `FormRadio.vue` with the same content.

File `app/components/VisitorInput.vue` draws each input type, the help, the issue, and the notice of edit mode:

```vue file=app/components/VisitorInput.vue
<template>
  <div
    v-if="answer"
    class="form-field"
    :class="`form-field--${answer.input}`"
    v-bind="annotate()"
  >
    <fieldset
      v-if="answer.input === 'radio'"
      class="form-field__group"
      :aria-describedby="attributes?.['aria-describedby']"
    >
      <legend class="form-field__label">
        {{ answer.label }}<span v-if="answer.required" aria-hidden="true"> *</span>
      </legend>
      <label v-for="choice in answer.choices" :key="choice.value" class="form-field__check">
        <input
          type="radio"
          :name="answer.name"
          :value="choice.value"
          :required="answer.required"
        >
        <span>{{ choice.label }}</span>
      </label>
    </fieldset>
    <label v-else-if="answer.input === 'checkbox'" class="form-field__check" :for="id">
      <input v-bind="attributes">
      <span>
        <VitrantRichText :value="answer.label" :components="labelComponents" />
        <span v-if="answer.required" aria-hidden="true">&nbsp;*</span>
      </span>
    </label>
    <template v-else>
      <label :for="id" class="form-field__label">
        {{ answer.label }}<span v-if="answer.required" aria-hidden="true"> *</span>
      </label>
      <textarea
        v-if="answer.input === 'textarea'"
        rows="5"
        v-bind="attributes"
        :placeholder="answer.placeholder"
      />
      <select v-else-if="answer.input === 'select'" v-bind="attributes">
        <option value="">{{ answer.placeholder ?? 'Choose' }}</option>
        <option v-for="choice in answer.choices" :key="choice.value" :value="choice.value">{{ choice.label }}</option>
      </select>
      <input v-else v-bind="attributes" :placeholder="answer.placeholder">
    </template>
    <p v-if="answer.help" :id="`${id}-help`" class="form-field__note">{{ answer.help }}</p>
    <p
      v-if="issue"
      :id="`${id}-error`"
      class="form-field__error"
      role="alert"
    >
      {{ issue.message }}
    </p>
  </div>
  <div v-else-if="isEditMode(context)" class="form-field" v-bind="annotate()">
    <p class="form-field__incomplete">
      <template v-if="repeated">Another field of this form has this name, so visitors do not see this field.</template>
      <template v-else-if="gap">Visitors do not see this field. Its
        <strong>{{ gap }}</strong>
        setting is not complete.</template>
      <template v-else>Visitors do not see this field. Its settings are not complete.</template>
    </p>
  </div>
</template>

<script setup lang="ts">
import {
  type BlockProps,
  formInputAttributes,
  formInputProblems,
  isEditMode,
  type RichTextComponents,
  useAnnotate,
  useVitrantFormInput,
  VitrantRichText,
} from '@vitrant/vue'
import { computed, inject } from 'vue'
import { FORM_ISSUES_KEY } from '../blocks/form-issues.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const answer = useVitrantFormInput('answer')
const repeated = computed(() => {
  const repeats = props.node.props['_formRepeated']
  return Array.isArray(repeats) && repeats.includes('answer')
})
const issues = inject(FORM_ISSUES_KEY, undefined)
const issue = computed(() => issues?.value.find((item) => item.field === answer.value?.name))
const id = computed(() => `field-${props.node.occurrenceId}-answer`)
const attributes = computed(() => answer.value && formInputAttributes(answer.value, id.value, Boolean(issue.value)))
const labelComponents: RichTextComponents = { nodes: {}, marks: { bold: 'strong', italic: 'em', link: 'a' } }
const SETTING_LABELS: Readonly<Record<string, string>> = { name: 'Field name', label: 'Label', choices: 'Choices' }
const gap = computed(() => SETTING_LABELS[formInputProblems(props.node.props['answer'])[0]?.setting ?? ''])
</script>
```

`useVitrantFormInput(key)` takes the key of the field and returns a computed value. The value is `undefined` when the stored value is not complete, or when an earlier field of the form has the same name. Draw nothing for a visitor then, and a notice in edit mode. Otherwise the value has `input`, `name`, `label`, `required`, and, when set, `help`, `placeholder`, `autocomplete`, and `choices`. `formInputAttributes(answer, id, invalid)` gives `id`, `name`, `required`, `type`, `autocomplete`, `aria-invalid`, and `aria-describedby` for an `input`, with no class and no style. `formInputProblems(value)` lists what is wrong with a stored value. Each problem has a `message`, and a `setting` when one setting caused it. Use it to name the setting in the notice of edit mode. Import these names from `@vitrant/vue`. The module does not auto-import them.

Draw each input type as follows.

| `answer.input` | Draw |
| --- | --- |
| `text`, `email`, `tel` | An `input`. `formInputAttributes` sets its `type` |
| `textarea` | A `textarea`. Give it the `name`, `id`, and `required` of the attributes, and no `type` |
| `select` | A `select` with a first empty `option` and one `option` for each of `choices`. Use `answer.placeholder` as the text of the empty option |
| `checkbox` | An `input type="checkbox"` and a `label` that holds `<VitrantRichText :value="answer.label" />`. The label of a checkbox is rich text, not a string |
| `radio` | A `fieldset` with a `legend` of `answer.label`, and one `input type="radio"` with `name`, `value`, and a `label` for each of `choices` |

Show `answer.help` under the input in an element with the id `<id>-help`, and the issue in an element with the id `<id>-error`. `formInputAttributes` points `aria-describedby` at these ids. For a radio group, set `name`, `value`, and `required` on each radio input yourself, because `formInputAttributes` gives no `value`. A row block has slots of its own, and each slot holds field blocks. Draw the slots with `VitrantSlot`. Vitrant reads the fields of a form in the order of the page, also inside rows.

```ts file=app/blocks/FormRow.schema.ts
import type { BlockSchema } from '@vitrant/vue'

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

```vue file=app/blocks/FormRow.vue
<template>
  <div class="form-row" v-bind="annotate()">
    <div>
      <VitrantSlot name="first" />
    </div>
    <div>
      <VitrantSlot name="second" />
    </div>
  </div>
</template>
<script setup lang="ts">
import { type BlockProps, useAnnotate, VitrantSlot } from '@vitrant/vue'

defineProps<BlockProps>()
const annotate = useAnnotate()
</script>
```

A form is a block with a slot of field blocks. The module posts to `/_vitrant/forms` on your origin and passes the message to Vitrant. A site manager sets the destination (email or webhook) in the admin. Without a destination the form cannot be published. The destination, the field names, and the other settings of a form are panel fields. Only its visible texts can be inline.

File `app/blocks/FormBlock.schema.ts`:

```ts file=app/blocks/FormBlock.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'form',
  label: 'Form',
  description: 'A form visitors fill in. The message goes to the destination a site manager set up.',
  useWhen: 'Use it when visitors send you something, such as a question, a booking, or a request for a quote.',
  synonyms: ['contact', 'email', 'enquiry', 'signup', 'newsletter', 'feedback'],
  schemaVersion: 1,
  category: 'interaction',
  fields: {
    name: {
      type: 'text',
      required: true,
      searchable: false,
      max: 64,
      pattern: '^[a-z][a-z0-9-]*$',
      patternMessage: 'Use lowercase letters, digits, and dashes, starting with a letter.',
      label: 'Form name',
      description: 'Names the form in every message. Lowercase letters, digits, and dashes.',
    },
    destination: { type: 'form-destination', required: true, label: 'Send to' },
    heading: {
      type: 'text',
      inline: true,
      max: 120,
      description: 'Shown above the fields.',
      example: 'Ask us anything',
      semantics: { role: 'heading', level: 2 },
    },
    submitLabel: { type: 'text', searchable: false, max: 40, default: 'Send', label: 'Button label' },
    successMessage: {
      type: 'text',
      searchable: false,
      multiline: true,
      max: 300,
      default: 'Thank you. Your message was sent.',
      label: 'Message after sending',
      description: 'A form destination of an extension can answer with its own sentence, which shows in place of this one.',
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
      addLabel: 'Add field',
      defaultItem: { type: 'form-text', props: { answer: { label: 'New field', name: 'field', input: 'text', required: true } } },
      min: 1,
      max: 20,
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

File `app/blocks/FormBlock.vue`:

```vue file=app/blocks/FormBlock.vue
<template>
  <section class="form" v-bind="annotate()">
    <h2 v-if="hasText(node.props.heading)" :id="anchor" v-bind="annotate('heading')">{{ node.props.heading }}</h2>
    <p
      v-if="state === 'sent' || editing"
      class="form__success"
      role="status"
      v-bind="annotate('successMessage')"
    >
      {{ sentMessage ?? textOf('successMessage') }}
    </p>
    <form
      v-if="state !== 'sent'"
      ref="form"
      class="form__fields"
      novalidate
      @submit.prevent="send"
    >
      <div class="form__items" v-bind="annotateSlot('fields')">
        <VitrantSlot name="fields" annotated />
      </div>
      <div class="form__trap" aria-hidden="true">
        <input
          type="text"
          :name="HONEYPOT_FIELD"
          tabindex="-1"
          autocomplete="off"
        >
      </div>
      <p v-if="failure !== undefined" class="form__error" role="alert">{{ failure }}</p>
      <span v-if="editing" class="form__submit">
        <span v-bind="annotate('submitLabel')">{{ textOf('submitLabel') }}</span>
      </span>
      <button
        v-else
        type="submit"
        class="form__submit"
        :disabled="state === 'sending'"
      >
        {{ state === 'sending' ? copy.formSending : textOf('submitLabel') }}
      </button>
    </form>
  </section>
</template>

<script setup lang="ts">
import {
  type BlockProps,
  HONEYPOT_FIELD,
  hasText,
  isEditMode,
  readFormValues,
  type SubmissionIssue,
  useAnnotate,
  useAnnotateSlot,
  VitrantSlot,
} from '@vitrant/vue'
import { computed, nextTick, onMounted, provide, ref, useTemplateRef } from 'vue'
import { siteCopy } from '../copy/site-copy.ts'
import { anchorOf } from './anchors.ts'
import schema from './FormBlock.schema.ts'
import { FORM_ISSUES_KEY } from './form-issues.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const annotateSlot = useAnnotateSlot()
const submitter = useVitrantFormSubmit()
const form = useTemplateRef<HTMLFormElement>('form')
const state = ref<'idle' | 'sending' | 'sent'>('idle')
const failure = ref<string | undefined>(undefined)
const sentMessage = ref<string | undefined>(undefined)
const issues = ref<readonly SubmissionIssue[]>([])
const startedAt = ref(0)
const editing = computed(() => isEditMode(props.context))
const copy = computed(() => siteCopy(props.context.locale))
const anchor = computed(() => anchorOf(props.context))
provide(FORM_ISSUES_KEY, issues)

/**
 * Reads the text of a field of the block. In edit mode it is the stored value alone, and in a live page it falls back
 * to the default of the field, or to the sentence of the site for the message after sending.
 */
function textOf(field: 'submitLabel' | 'successMessage'): string {
  const value = props.node.props[field]
  const fallback = field === 'submitLabel' ? schema.fields['submitLabel']?.default : copy.value.formSent
  return hasText(value) ? value : !editing.value && hasText(fallback) ? fallback : ''
}

/**
 * Sends the values to the site's forms route and shows the outcome: the success message, the field issues the API
 * reported, the sentence of a refusal, or the site's own sentence for any other failure.
 */
async function send(): Promise<void> {
  if (form.value === null || editing.value) {
    return
  }
  state.value = 'sending'
  failure.value = undefined
  sentMessage.value = undefined
  issues.value = []
  const result = await submitter.submit({
    locale: props.context.locale,
    path: props.context.route,
    form: props.node.occurrenceId,
    values: readFormValues(form.value),
    startedAt: startedAt.value,
  })
  if (result.ok) {
    sentMessage.value = result.message
    state.value = 'sent'
    return
  }
  state.value = 'idle'
  issues.value = result.issues
  failure.value = result.issues.length > 0 ? undefined : (result.refusal ?? copy.value.formFailed)
  const first = result.issues[0]
  if (first !== undefined) {
    await nextTick()
    ;(form.value?.elements.namedItem(first.field) as HTMLElement | null)?.focus()
  }
}

onMounted(() => {
  startedAt.value = Date.now()
})
</script>
```

The send button needs two markups, because a typed space presses a `<button>`, also when the annotated element is inside the button, see [core/editing.md](../core/editing.md#the-element-of-an-inline-field). Style the class `form__submit` for the `<button>` and the `<span>` alike. The edit page shows the success message too, because the editor cannot send the form to see it. In edit mode `textOf()` gives the stored value alone, without a fallback. On a live page it falls back to the `default` of the schema, and for the success message to `copy.formSent`. `send()` also moves the focus to the first field with an issue.

The block sends `context.route` as `path`. In this frontend, `context.route` is the content path of the page, which the API needs: the page component gives the blocks `snapshot.path`.

The style of `FormBlock.vue` holds the rule that hides the trap. It is behaviour, not look, so keep it as it is and add your own rules around it. The sample shows only that rule. File `app/blocks/FormBlock.vue`:

```vue file=app/blocks/FormBlock.vue
<style>
.form {
  /* ... the rules of the inputs, the button, and the fields */
  & .form__trap {
    position: absolute;
    inline-size: 1px;
    block-size: 1px;
    overflow: hidden;
    clip-path: inset(50%);
  }
  /* ... the rules of the error and the success message */
}
</style>
```

Keep the input in the form, and hide it with this rule. A bot fills each input it finds, and a person never sees this one, so a filled value tells them apart. Do not hide it with `display: none` or the attribute `hidden`, because some bots skip an input hidden that way.

The old field block `form-field` stays for forms that exist. A new form uses the field blocks above. Its field `hint` had the key `placeholder` before version 2, so it declares `formerName: 'placeholder'` and Vitrant moves the stored values, see [Rename a field](../core/content-model.md#rename-a-field). File `app/blocks/FormField.schema.ts`:

```ts file=app/blocks/FormField.schema.ts
import { type BlockSchema, FORM_FIELD_NAME_SCHEMA_PATTERN, HONEYPOT_FIELD } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'form-field',
  label: 'Old form field',
  description: 'The old way to add a field. New forms use the field blocks, such as Short text or Checkbox.',
  schemaVersion: 2,
  internal: true,
  fields: {
    label: { type: 'text', required: true, inline: true, max: 80, example: 'Your email address' },
    name: {
      type: 'text',
      required: true,
      searchable: false,
      max: 64,
      pattern: FORM_FIELD_NAME_SCHEMA_PATTERN,
      patternMessage: `Use lowercase letters, digits, dashes, and underscores, starting with a letter. "${HONEYPOT_FIELD}" is reserved.`,
      label: 'Field name',
      description: `Names the value in the message. Lowercase letters, digits, dashes, and underscores. "${HONEYPOT_FIELD}" is reserved.`,
    },
    kind: {
      type: 'enum',
      required: true,
      default: 'text',
      options: ['text', 'email', 'tel', 'textarea', 'select', 'checkbox'],
      labels: {
        text: 'Short text',
        email: 'Email address',
        tel: 'Phone number',
        textarea: 'Long text',
        select: 'Choice',
        checkbox: 'Checkbox',
      },
    },
    required: { type: 'boolean', default: false },
    options: {
      type: 'text',
      searchable: false,
      multiline: true,
      max: 1000,
      label: 'Choices',
      description: 'One choice per line, for the choice kind.',
    },
    hint: {
      type: 'text',
      formerName: 'placeholder',
      searchable: false,
      max: 80,
      label: 'Placeholder',
      description: 'Shown inside the empty input. Put instructions in the label, because this text goes away when a visitor types.',
      example: 'jane@example.com',
    },
  },
}

export default schema
```

File `app/blocks/FormField.vue`:

```vue file=app/blocks/FormField.vue
<template>
  <div
    v-if="name !== undefined || editing"
    class="form-field"
    :class="`form-field--${kind}`"
    v-bind="annotate()"
  >
    <label v-if="kind === 'checkbox'" class="form-field__check">
      <input
        :id="inputId"
        type="checkbox"
        :name="name"
        :required="required"
        :aria-describedby="errorId"
      >
      <span v-bind="annotate('label')">{{ node.props.label }}</span>
    </label>
    <template v-else>
      <label :for="inputId" class="form-field__label" v-bind="annotate('label')">
        {{ node.props.label }}<span v-if="required" aria-hidden="true"> *</span>
      </label>
      <textarea
        v-if="kind === 'textarea'"
        :id="inputId"
        :name="name"
        :required="required"
        :placeholder="placeholder"
        :aria-describedby="errorId"
        rows="5"
      />
      <select
        v-else-if="kind === 'select'"
        :id="inputId"
        :name="name"
        :required="required"
        :aria-describedby="errorId"
      >
        <option value="">Choose</option>
        <option v-for="option in options" :key="option" :value="option">{{ option }}</option>
      </select>
      <input
        v-else
        :id="inputId"
        :type="kind === 'tel' ? 'tel' : kind === 'email' ? 'email' : 'text'"
        :name="name"
        :required="required"
        :placeholder="placeholder"
        :aria-describedby="errorId"
        :autocomplete="kind === 'email' ? 'email' : undefined"
      >
    </template>
    <p
      v-if="issue !== undefined"
      :id="errorId"
      class="form-field__error"
      role="alert"
    >
      {{ issue }}
    </p>
    <p v-if="repeated" class="form-field__note">Another field of this form has this name. Give this field its own name.</p>
    <p v-else-if="name === undefined" class="form-field__note">
      This field has no
      <strong>Field name</strong>, so visitors do not see it.
    </p>
  </div>
</template>

<script setup lang="ts">
import { type BlockProps, hasText, isEditMode, optionsOf, useAnnotate } from '@vitrant/vue'
import { computed, inject } from 'vue'
import { FORM_ISSUES_KEY } from './form-issues.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const issues = inject(FORM_ISSUES_KEY, undefined)
const repeated = computed(() => Array.isArray(props.node.props._formRepeated) && props.node.props._formRepeated.length > 0)
const name = computed(() => (!repeated.value && hasText(props.node.props.name) ? props.node.props.name : undefined))
const editing = computed(() => isEditMode(props.context))
const kind = computed(() => (typeof props.node.props.kind === 'string' ? props.node.props.kind : 'text'))
const required = computed(() => props.node.props.required === true)
const placeholder = computed(() => (hasText(props.node.props.hint) ? props.node.props.hint : undefined))
const options = computed(() => optionsOf(props.node.props.options))
const inputId = computed(() => `field-${props.node.occurrenceId}`)
const issue = computed(() => issues?.value.find((item) => item.field === name.value)?.message)
const errorId = computed(() => (issue.value === undefined ? undefined : `${inputId.value}-error`))
</script>
```

File `app/blocks/form-issues.ts`:

```ts file=app/blocks/form-issues.ts
import type { SubmissionIssue } from '@vitrant/vue'
import type { InjectionKey, Ref } from 'vue'

export const FORM_ISSUES_KEY: InjectionKey<Ref<readonly SubmissionIssue[]>> = Symbol('form-issues')
```

`FormField.vue` above shows the `message` of Vitrant as it is. That text exists in English and German only, as [core/delivery/forms.md](../core/delivery/forms.md#send-it) tells. Show your own words in each language of the site instead. Give `siteCopy()` a function `formIssue(code, max)`. It returns the sentence for a `code`, and nothing for a code that your words do not have. Then replace the line `const issue = computed(...)` with these lines, and import `siteCopy` from `../copy/site-copy.ts`:

```ts
const copy = computed(() => siteCopy(props.context.locale))
const issue = computed(() => {
  const found = issues?.value.find((item) => item.field === name.value)
  return found === undefined ? undefined : (copy.value.formIssue(found.code, found.max) ?? found.message)
})
```

The contract of a form:

- Set `novalidate` on the `form` element, as the sample does. Then the browser shows no bubbles of its own, and the messages of the issues are the only messages.
- Show the line of the whole form (`failure`) only when the refusal has no `issues`, as the sample does. For an issue with a field, show only the message at the field.
- `readFormValues(form)` reads the values by input `name`. A checkbox becomes a boolean. A radio input that is not selected gives no value, so a radio group gives the value of the selected input, and nothing when none is selected. It adds the hidden trap field `HONEYPOT_FIELD`.
- `useVitrantFormSubmit().submit()` takes `{ locale, path, form, values, startedAt, menu? }`. `form` is `node.occurrenceId`. `startedAt` is the time the form showed, in milliseconds. Set `menu` to the menu key when the form is inside a menu.
- The result is `{ ok: true, message? }` or `{ ok: false, code, message, issues, refusal? }`. A destination of the kind Extension can send a `message` with a sent form and a `refusal` for a submission it refuses. Show `message` in place of your own success text, and `refusal` in place of your own failure line, as the sample does. Both are plain text: write them with `{{ }}` and never with `v-html`. Without them, show your own sentence. Each issue has `field`, `code` (`required`, `too-long`, `invalid-email`, `invalid-phone`, `invalid-option`), `message`, and `max` for `too-long`. The `message` of an issue exists in English and German only, and the `message` of the whole form in English only. Show your own words per `code`, and use `message` only for a code that your words do not have.
- A form sent too fast answers the code `too-fast`.
- The input `name` of each field must equal the value of its name field, so an issue finds its input.
- A field without a name draws nothing for a visitor, and a notice in edit mode, because the API drops its answer. Never use the node id as a name. Write the notice of the sample in the words of your project.
- `submitVitrantForm(endpoint, payload, fetch?)` is the plain function behind the composable. Use it only for your own endpoint, as [core/delivery/forms.md](../core/delivery/forms.md#send-it) shows.

Show a label for every input, an error next to its input, and a success text. Do not send in edit mode.

Behind a reverse proxy set `VITRANT_TRUST_PROXY=true`. Else all visitors share one rate limit. `useVitrantFormSubmit()` posts to `/_vitrant/forms` below the base path of the app, or below the path of the site with several sites.

Verify: publish a page with each of these blocks. Every image loads with status 200, every link opens its page, a form answers with its success message, and an embed loads only after consent. In the editor, each block with empty fields still shows something to click.
