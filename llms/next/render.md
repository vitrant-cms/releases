# Next: render content

This file is one of the topic files of the Next docs. Read [setup.md](setup.md) first. [llms.txt](../llms.txt) says when to read each file.

## Contents

- [Render content](#render-content)

## Render content

Read this when a block draws rich text, a table, an image, an embed, a form, or a link.

[core/delivery/rendering.md](../core/delivery/rendering.md#rendering-helpers) gives the value shapes. This section gives the React names.

### Rich text

```ts
function VitrantRichText(props: { value: unknown; components?: RichTextComponents }): ReactNode
```

It draws the document with no element around it, in a server or client component. A plain string draws as paragraphs. Any other value that is no document draws nothing.

```ts file=src/blocks/TextBlock.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'text',
  label: 'Text',
  description: 'Running text with paragraphs, lists, quotes, and links.',
  useWhen: 'Use it for any text longer than a line. For a short intro at the top of a page, use Hero.',
  synonyms: ['paragraph', 'copy', 'body', 'article text'],
  schemaVersion: 1,
  category: 'text',
  placeholder: 'Write some text.',
  fields: {
    body: {
      type: 'richtext',
      required: true,
      inline: true,
      nodes: ['paragraph', 'hardBreak', 'bulletList', 'orderedList', 'listItem', 'blockquote'],
      marks: ['bold', 'italic', 'code', 'link'],
      label: 'Body text',
      description: 'Press Enter for a new paragraph. Select words to add a link or a style.',
      example: 'Every bike gets a free safety check before it leaves the workshop.',
      semantics: { role: 'body' },
    },
  },
}

export default schema
```

The links of a rich text go through `SiteLink`, like every other link of the site. Save the component map as `src/blocks/prose.tsx`:

```tsx file=src/blocks/prose.tsx
import {
  type BlockContext,
  DEFAULT_RICH_TEXT_COMPONENTS,
  RENDER_MODES,
  type RenderMode,
  type RichTextComponents,
  type RichTextElementProps,
  vitrantAddressOf,
  vitrantPageOf,
} from '@vitrant/react'
import type { ReactNode } from 'react'
import SiteLink from '../components/SiteLink.tsx'

const OUTSIDE = /^(?:[a-z][a-z0-9+.-]*:|\/\/)/i

/**
 * Draws a link of a rich text like every other link of the site. `write` keeps the address inside a site preview.
 */
function proseLinkOf(mode: RenderMode, write: (address: string) => string): (props: RichTextElementProps) => ReactNode {
  return function ProseLink(props: RichTextElementProps): ReactNode {
    const external =
      props.href !== undefined && OUTSIDE.test(props.href) && !props.href.startsWith('mailto:') && !props.href.startsWith('tel:')
    return (
      <SiteLink mode={mode} href={props.href === undefined ? undefined : write(props.href)} {...(external ? { rel: 'noopener' } : {})}>
        {props.children}
      </SiteLink>
    )
  }
}

const PROSE = new Map<string, RichTextComponents>(
  RENDER_MODES.flatMap((mode) =>
    [false, true].map((sitePreview) => [
      `${mode}:${sitePreview}`,
      {
        nodes: { ...DEFAULT_RICH_TEXT_COMPONENTS.nodes },
        marks: { ...DEFAULT_RICH_TEXT_COMPONENTS.marks, link: proseLinkOf(mode, vitrantAddressOf({ sitePreview })) },
      },
    ]),
  ),
)

/**
 * Gives the component map of a rich text for the render mode and the page of a block: the default elements and the link
 * of the site.
 */
export function proseComponentsOf(context: BlockContext): RichTextComponents {
  return PROSE.get(`${context.renderMode}:${vitrantPageOf(context)?.sitePreview === true}`) ?? DEFAULT_RICH_TEXT_COMPONENTS
}
```

The map keeps the default elements and replaces the `link` mark. The module makes the maps once, for each render mode and each kind of page, so no render makes a new map. `vitrantAddressOf({ sitePreview })` keeps the address of a link inside a launch preview. A link with a scheme or with `//` at the start gets `rel="noopener"`, except `mailto:` and `tel:`.

Save as `src/blocks/TextBlock.tsx`:

```tsx file=src/blocks/TextBlock.tsx
import { annotatorOf, type BlockProps, isEditMode, VitrantRichText } from '@vitrant/react'
import type { ReactNode } from 'react'
import { proseComponentsOf } from './prose.tsx'
import styles from './TextBlock.module.css'
import { richTextHasText } from './values.ts'
// ... the import of the shared token styles

/**
 * Draws running text through the rich text helper of the adapter. The body is an inline field, so a person edits one
 * plain line on the page, and a body with no text draws nothing for a visitor.
 */
export default function TextBlock(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const body = node.props['body']
  if (!richTextHasText(body) && !isEditMode(context)) {
    return null
  }
  return (
    <div className={styles['prose']} {...annotate()}>
      <div {...annotate('body')}>
        <VitrantRichText value={body} components={proseComponentsOf(context)} />
      </div>
    </div>
  )
}
```

| `components` key | Names | Default element |
| --- | --- | --- |
| `nodes` | `paragraph`, `bulletList`, `orderedList`, `listItem`, `blockquote`, `hardBreak`, `heading` | `p`, `ul`, `ol`, `li`, `blockquote`, `br`, and `h1` to `h6` by level |
| `marks` | `bold`, `italic`, `underline`, `strike`, `code`, `link` | `strong`, `em`, `u`, `s`, `code`, `a` |

An entry is a tag name or a component that receives `{ children?, level?, href? }`. A tag gets `href` only for a link.

- Always spread `DEFAULT_RICH_TEXT_COMPONENTS` when you change one entry, because your map replaces the whole default. A type that your map lacks draws its text without an element.
- Never use `dangerouslySetInnerHTML` for Vitrant values. `VitrantRichText` escapes text and drops unsafe link addresses.
- Put a wrapper element with `annotate('body')` around it for inline editing.
- Name in the schema (`nodes`, `marks`) only what your styles cover.

### Tables

Cells of a `table` field are never typed on the canvas. The editor fills them in the panel, or pastes them from a spreadsheet. When a task needs cells that are typed on the page, build a table block with a slot of row blocks on a `tbody` (`{...slotAnnotatorOf(props)('rows')}` and `VitrantSlot` with `annotated`), and a row block with a `tr` root and one inline `text` field in each `td`. Your code then fixes the columns. The toolbar of a selected row can cover a cell, see [core/editing.md](../core/editing.md#the-toolbar-of-a-short-block).

A field of type `table` holds a caption, columns, and rows.

```ts
function VitrantTable(props: { value: unknown; components?: TableComponents }): ReactNode
```

```ts file=src/blocks/TableBlock.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'table',
  label: 'Table',
  description: 'Rows and columns of short facts, such as prices or opening hours.',
  useWhen: 'Use it when a visitor compares values side by side. For a plain list, use Text.',
  synonyms: ['grid', 'price list', 'spreadsheet', 'schedule'],
  schemaVersion: 1,
  category: 'text',
  placeholder: 'Add columns and rows to show this table.',
  titleField: 'title',
  fields: {
    title: {
      type: 'text',
      inline: true,
      max: 120,
      label: 'Title',
      description: 'Shown above the table. Leave it empty for a table without a title.',
      example: 'Service prices',
      semantics: { role: 'heading', level: 3 },
    },
    table: {
      type: 'table',
      required: true,
      label: 'Table',
      description: 'Add the columns first, then the rows. A cell takes text and links.',
    },
  },
}

export default schema
```

Save as `src/blocks/TableBlock.tsx`:

```tsx file=src/blocks/TableBlock.tsx
import {
  annotatorOf,
  type BlockProps,
  DEFAULT_TABLE_COMPONENTS,
  isEditMode,
  isTableValue,
  type TableComponents,
  VitrantTable,
} from '@vitrant/react'
import type { ReactNode } from 'react'
import { anchorOf } from './anchors.ts'
import { proseComponentsOf } from './prose.tsx'
import styles from './TableBlock.module.css'
import { textOf } from './values.ts'
// ... the import of the shared token styles

const COMPONENTS: TableComponents = {
  ...DEFAULT_TABLE_COMPONENTS,
  headerCell: ({ children, align }) => (
    <th scope="col" className={styles['cell']} data-align={align}>
      {children}
    </th>
  ),
  cell: ({ children, align }) => (
    <td className={styles['cell']} data-align={align}>
      {children}
    </td>
  ),
}

/**
 * Draws a table field as a data table with a header row. The title above it is a heading of the page and an inline field.
 */
export default function TableBlock(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const title = textOf(node.props['title'])
  const table = node.props['table']
  if (!isTableValue(table) && !isEditMode(context)) {
    return null
  }
  return (
    <section className={styles['table']} {...annotate()}>
      {title === undefined && !isEditMode(context) ? null : (
        <h3 id={anchorOf(context)} {...annotate('title')}>
          {title}
        </h3>
      )}
      {isTableValue(table) ? (
        <figure className={styles['figure']}>
          {textOf(table.caption) === undefined ? null : <figcaption className={styles['caption']}>{table.caption}</figcaption>}
          {/* biome-ignore lint/a11y/noNoninteractiveTabindex: a keyboard user must be able to scroll a long table. */}
          <div className={styles['scroll']} tabIndex={0}>
            <VitrantTable
              value={{ columns: table.columns, rows: table.rows }}
              components={{ ...COMPONENTS, richText: proseComponentsOf(context) }}
            />
          </div>
        </figure>
      ) : null}
    </section>
  )
}
```

| `components` key | Draws | Props of a component |
| --- | --- | --- |
| `table`, `caption`, `head`, `body`, `row` | The table parts | `{ children? }` |
| `headerCell` | A column header | `{ children?, column, align, scope: 'col' }` |
| `cell` | A body cell | `{ children?, column, align }` |
| `richText` | The text in cells | A `RichTextComponents` map |

A value that is no table draws nothing. Add `customFieldValues: { [TABLE_FIELD_TYPE]: () => tableValueJsonSchema() }` to the options of `withVitrant()` when a block has a table. The sample draws the caption outside the box that scrolls, as [core/editing.md](../core/editing.md#wide-tables) says. It gives the cells the link of `prose.tsx`, so a link in a cell works like a link in a text.

In the editor, a table of more than 200 rows can have more than one `<tbody>`, so style the rows and the cells, not the `<tbody>`. Give `VitrantTable` the row objects of `node.props`, and define the components of the map outside your block component, as the sample does. If your block builds new row objects or new components each time it renders, the editor draws the whole table again after each edit.

### Images

```ts
function blockImageOf(props: BlockProps, reference: unknown, options?: VitrantImageOptions): VitrantImage | undefined
```

It gives `{ reference, attributes, placeholder?, focal? }`. `attributes` is `src`, `srcSet`, `sizes`, `alt`, `width?`, `height?`, `loading`, and `decoding`, ready to spread on `img`. The Hero block in [Write a block](blocks.md#write-a-block) uses it. `sizes` describes the layout of the sample. Do not copy the value: give the real width of the image in your layout.

| Option | Type | Default | Effect |
| --- | --- | --- | --- |
| `widths` | `number[]` | The `breakpoints` of the block, else the default widths | The candidates of `srcSet` |
| `sizes` | `string` | `100vw` | The `sizes` attribute |
| `format` | `'auto' \| 'jpeg' \| 'webp' \| 'avif' \| 'png'` | The server negotiates | Forces a format |
| `alt` | `string` | The reference, then the media library, then empty | The alt text |
| `loading` | `'lazy' \| 'eager'` | `'lazy'` | The `loading` attribute |

- Always spread `annotate('image')`, with the key of the field, on the element that shows the field: the `img`, a `picture`, or a `video`. It makes the picture selectable on the canvas, and it lets the **Edit photo** dialog show the picture in the frame that the page draws it in, with the `object-fit` and `object-position` of the element. For a CSS background, put it on the element that paints it, and the dialog assumes `cover` and uses the focal point. It exists only in edit mode, so production markup stays clean.
- Mark only an image field of the block itself. Never mark the picture of another entry, such as the cover of an article in a list.
- When the block draws a placeholder for an empty image field in edit mode, put `annotate('image')` on the placeholder.
- Always use a plain `img`. Do not use `next/image`: the asset address carries a signature, and a changed query answers 401.
- Always keep `alt={image.attributes.alt}`, also when it is empty, because empty means decorative.
- Pass `width` and `height` through, so the page does not move when the image loads.
- Use `loading: 'eager'` only for the first large image.
- Use `focal` as `object-position` when your layout crops.
- The API serves only allowed widths. [core/delivery/rendering.md](../core/delivery/rendering.md#rendering-helpers) lists them. Declare other widths in `breakpoints` of the block schema.
- For a reference outside a block, use `vitrantImageOf(environment, reference, options?, blockType?)` with `snapshotEnvironmentOf()`.

For a file that is not an image, use a `link` field with `kinds: ['asset']` and `context.resolveLink()`, or `context.assetUrl(reference)` for an asset field.

### Links

A `link` field holds a reference, not an address. `context.resolveLink(reference)` gives `{ href, external, rel? }`, or `undefined` when the target is not published or the address is not safe.

- Draw no link when it gives `undefined`. The menu block draws the words alone.
- For an external link, add `rel="noopener"` and the `rel` values of the answer. `linkAttributesOf()` in `values.ts` does this.
- The `href` of an internal link already carries the language prefix, and the preview prefix inside a launch preview. Do not add them.
- With a Next `basePath`, a plain `a` must carry it and `next/link` must not. `SiteLink` handles both. For a plain `a` of a search hit, use `anchorHrefOf()`.

### Embeds and consent

An embed is a frame of another site. It loads after the visitor agrees.

```ts
function useVitrantEmbed(address: unknown, options?: { title?: string; loading?: 'lazy' | 'eager' }): VitrantEmbed
```

| Member of the answer | Content |
| --- | --- |
| `state` | `'unknown'` (no provider matches), `'consent'`, or `'granted'` |
| `provider`, `label` | The provider key and its name |
| `aspect` | `[width, height]` |
| `frame` | Only when granted: `src`, `title`, `loading`, `allow?`, `allowFullScreen`, `referrerPolicy`, `sandbox`. Spread it on `iframe` |
| `grant()` | Asks for consent |

```ts file=src/blocks/EmbedBlock.schema.ts
import { type BlockSchema, EMBED_URL_VALIDATOR } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'embed',
  label: 'Embed',
  description: 'A video or a map from another site. It loads after the visitor agrees.',
  useWhen: 'Use it for a video or a map. For a picture, upload it to the media library.',
  synonyms: ['video', 'map', 'iframe', 'youtube'],
  schemaVersion: 1,
  category: 'media',
  placeholder: 'Paste the address of a video or a map.',
  titleField: 'title',
  fields: {
    url: {
      type: 'text',
      required: true,
      max: 500,
      validators: [EMBED_URL_VALIDATOR],
      label: 'Address',
      description: 'The page address of a video or a map. Copy it from the address bar of your browser.',
      example: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
    },
    title: {
      type: 'text',
      max: 120,
      label: 'Frame title',
      description: 'Names the frame for people who use a screen reader.',
      example: 'How to true a wheel',
      semantics: { role: 'none' },
    },
    caption: {
      type: 'text',
      inline: true,
      max: 200,
      label: 'Caption',
      description: 'Shown under the frame. Leave it empty for no caption.',
      example: 'A wheel in the truing stand.',
      semantics: { role: 'caption' },
    },
  },
}

export default schema
```

Save as `src/blocks/EmbedBlock.tsx`:

```tsx file=src/blocks/EmbedBlock.tsx
'use client'

import { annotatorOf, type BlockProps, isEditMode, useVitrantEmbed } from '@vitrant/react'
import type { CSSProperties, ReactNode } from 'react'
import { blockCopy } from '../copy/block-copy.ts'
import styles from './EmbedBlock.module.css'
import { textOf } from './values.ts'
// ... the import of the shared token styles

/**
 * Draws a video or a map from another site. The frame loads only after the visitor agrees: until then the block shows
 * a card that names the provider. An address no provider knows draws nothing for a visitor and a note for the editor.
 */
export default function EmbedBlock(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const copy = blockCopy(context.locale)
  const embed = useVitrantEmbed(node.props['url'], { title: textOf(node.props['title']) })
  const caption = textOf(node.props['caption'])
  const editing = isEditMode(context)
  if (embed.state === 'unknown' && !editing) {
    return null
  }
  const ratio = embed.aspect === undefined ? undefined : ({ '--ratio': `${embed.aspect[0]} / ${embed.aspect[1]}` } as CSSProperties)
  return (
    <figure className={styles['embed']} {...annotate()}>
      <div className={styles['box']} style={ratio}>
        {embed.frame !== undefined ? (
          <iframe className={styles['frame']} {...embed.frame} />
        ) : embed.state === 'consent' ? (
          <div className={styles['consent']}>
            <p>{copy.consentText(embed.label ?? '')}</p>
            <button type="button" onClick={() => void embed.grant()}>
              {copy.consentButton}
            </button>
          </div>
        ) : (
          <p className={styles['consent']}>{copy.embedUnknown}</p>
        )}
      </div>
      {caption === undefined && !editing ? null : <figcaption {...annotate('caption')}>{caption}</figcaption>}
    </figure>
  )
}
```

Consent and providers come from two React contexts. Without them, consent lasts for the browser session and the built-in providers apply: `youtube`, `vimeo`, `google-maps`, `openstreetmap`, `codepen`, `spotify`. All of them need consent.

This consent covers embeds only, and experiments do not read it. To connect your cookie banner or consent tool, pass your own `VitrantConsentHook` to `VitrantConsentContext`, as `SiteProviders` does:

```ts
interface VitrantConsentHook {
  granted(provider: string): boolean
  request(provider: string): Promise<boolean>
  subscribe(listener: () => void): () => void
}
```

- The administrator chooses the providers of the site under **Embeds**. Keep all built-in providers in the frontend.
- `requires.embedProviders` is a hard need: a site that does not allow one of these providers refuses your manifest. Leave it out.
- Never write your own `iframe` from a Vitrant text value. Only `frame` is checked.
- Reserve the space with `aspect`, so the page does not move.
- A server render never shows a frame that needs consent.

### Forms

Build a form from field blocks. A field block has one field of the type `form-input`, and it draws one input. The `form` block takes these blocks in its slot `fields`. It can also take a text block, or a row block that holds field blocks. Read the value of a field with `useVitrantFormInput(node, key)`. Read the published field order with `formDefinitionOf(node)`. The old block `form-field` still works, but never use it for a new form. The rules of the value are in [core/content-model.md](../core/content-model.md#typed-form-inputs). The samples of a form take their words from `blockCopy` of `src/copy/block-copy.ts`, which [page.md](./page.md#entrypage) shows.

Each field block has the same shape. Only `type`, `label`, `description`, and `input` change. Declare one block type for each input type. The block type names are examples. Vitrant reads the field type `form-input`, not the name of the block.

| Block type | Files | `input` |
| --- | --- | --- |
| `form-text` | `FormText.schema.ts`, `FormText.tsx` | `text` |
| `form-email` | `FormEmail.schema.ts`, `FormEmail.tsx` | `email` |
| `form-tel` | `FormTel.schema.ts`, `FormTel.tsx` | `tel` |
| `form-textarea` | `FormTextarea.schema.ts`, `FormTextarea.tsx` | `textarea` |
| `form-select` | `FormSelect.schema.ts`, `FormSelect.tsx` | `select` |
| `form-checkbox` | `FormCheckbox.schema.ts`, `FormCheckbox.tsx` | `checkbox` |
| `form-radio` | `FormRadio.schema.ts`, `FormRadio.tsx` | `radio` |

```ts file=src/blocks/FormText.schema.ts
import type { BlockSchema } from '@vitrant/react'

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

```ts file=src/blocks/FormEmail.schema.ts
import type { BlockSchema } from '@vitrant/react'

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

```ts file=src/blocks/FormTel.schema.ts
import type { BlockSchema } from '@vitrant/react'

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

```ts file=src/blocks/FormTextarea.schema.ts
import type { BlockSchema } from '@vitrant/react'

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

```ts file=src/blocks/FormSelect.schema.ts
import type { BlockSchema } from '@vitrant/react'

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

```ts file=src/blocks/FormCheckbox.schema.ts
import type { BlockSchema } from '@vitrant/react'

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

```ts file=src/blocks/FormRadio.schema.ts
import type { BlockSchema } from '@vitrant/react'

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

The seven components are the same. Each one draws the shared component `VisitorInput.tsx`. File `src/blocks/FormText.tsx`:

```tsx file=src/blocks/FormText.tsx
import type { BlockProps } from '@vitrant/react'
import type { ReactNode } from 'react'
import VisitorInput from './VisitorInput.tsx'

export default function FormText(props: BlockProps): ReactNode {
  return <VisitorInput {...props} />
}
```

Write `FormEmail.tsx`, `FormTel.tsx`, `FormTextarea.tsx`, `FormSelect.tsx`, `FormCheckbox.tsx`, and `FormRadio.tsx` with the same content. In each file, name the function after the file: `FormEmail`, `FormTel`, `FormTextarea`, `FormSelect`, `FormCheckbox`, and `FormRadio`.

File `src/blocks/VisitorInput.tsx` draws each input type, the help, the issue, and the notice of edit mode. It takes its classes from `FormField.module.css`, which this guide does not show:

```tsx file=src/blocks/VisitorInput.tsx
import {
  annotatorOf,
  type BlockProps,
  formInputAttributes,
  formInputProblems,
  isEditMode,
  type RichTextComponents,
  useVitrantFormInput,
  VitrantRichText,
} from '@vitrant/react'
import type { ReactNode } from 'react'
import { blockCopy } from '../copy/block-copy.ts'
import styles from './FormField.module.css'
import { domIdOf } from './values.ts'
// ... the import of the shared token styles

const LABEL_COMPONENTS: RichTextComponents = { nodes: {}, marks: { bold: 'strong', italic: 'em', link: 'a' } }
const SETTING_LABELS: Readonly<Record<string, string>> = { name: 'Field name', label: 'Label', choices: 'Choices' }

/**
 * Draws one typed form-input block with the site field styles, required marker, and edit-mode notices.
 */
export default function VisitorInput(props: BlockProps): ReactNode {
  const answer = useVitrantFormInput(props.node, 'answer')
  const annotate = annotatorOf(props)
  const repeats = props.node.props['_formRepeated']
  const repeated = Array.isArray(repeats) && repeats.includes('answer')
  if (!answer) {
    if (!isEditMode(props.context)) {
      return null
    }
    const gap = SETTING_LABELS[formInputProblems(props.node.props['answer'])[0]?.setting ?? '']
    return (
      <div className={styles['field']} {...annotate()}>
        <p className={styles['incomplete']}>
          {repeated ? (
            'Another field of this form has this name, so visitors do not see this field.'
          ) : gap ? (
            <>
              Visitors do not see this field. Its <strong>{gap}</strong> setting is not complete.
            </>
          ) : (
            'Visitors do not see this field. Its settings are not complete.'
          )}
        </p>
      </div>
    )
  }
  const copy = blockCopy(props.context.locale)
  const id = domIdOf(props.context.occurrenceId, 'control')
  const { autocomplete, ...base } = formInputAttributes(answer, id)
  const errorId = domIdOf(props.context.occurrenceId, 'error')
  const description = [base['aria-describedby'], errorId].filter(Boolean).join(' ')
  const attributes = { ...base, 'aria-describedby': description }
  return (
    <div className={styles['field']} {...annotate()}>
      {answer.input === 'radio' ? (
        <fieldset className={styles['group']}>
          <legend className={styles['label']}>
            {answer.label}
            {answer.required ? <span aria-hidden="true"> *</span> : null}
          </legend>
          {answer.choices?.map((choice) => (
            <label key={choice.value} className={styles['check']}>
              <input type="radio" aria-describedby={description} name={answer.name} required={answer.required} value={choice.value} />
              <span>{choice.label}</span>
            </label>
          ))}
        </fieldset>
      ) : answer.input === 'checkbox' ? (
        <label className={styles['check']} htmlFor={id}>
          <input {...attributes} />
          <span>
            <VitrantRichText value={answer.label} components={LABEL_COMPONENTS} />
            {answer.required ? <span aria-hidden="true">{'\u00a0*'}</span> : null}
          </span>
        </label>
      ) : (
        <>
          <label htmlFor={id}>
            <span className={styles['label']}>{answer.label}</span>
            {answer.required ? <span aria-hidden="true"> *</span> : null}
          </label>
          {answer.input === 'textarea' ? (
            <textarea rows={5} {...attributes} placeholder={answer.placeholder} />
          ) : answer.input === 'select' ? (
            <select defaultValue="" {...attributes}>
              <option value="" disabled={answer.required}>
                {answer.placeholder ?? copy.chooseOne}
              </option>
              {answer.choices?.map((choice) => (
                <option key={choice.value} value={choice.value}>
                  {choice.label}
                </option>
              ))}
            </select>
          ) : (
            <input {...attributes} autoComplete={autocomplete} placeholder={answer.placeholder} />
          )}
        </>
      )}
      {answer.help && (
        <p id={`${id}-help`} className={styles['note']}>
          {answer.help}
        </p>
      )}
      <p id={errorId} className={styles['error']} role="alert" />
    </div>
  )
}
```

`useVitrantFormInput(node, key)` is a plain function, not a React hook. It calls no hook, so a server block can call it, and you can call it inside a condition. It returns `undefined` when the stored value is not complete, or when an earlier field of the form has the same name. Draw nothing for a visitor then, and a notice in edit mode. Otherwise the value has `input`, `name`, `label`, `required`, and, when set, `help`, `placeholder`, `autocomplete`, and `choices`. `formInputAttributes(answer, id, invalid)` gives `id`, `name`, `required`, `type`, `autocomplete`, `aria-invalid`, and `aria-describedby` for an `input`. It adds no class and no style. In JSX, pass `autocomplete` as `autoComplete`. `formInputProblems(value)` lists what is wrong with a stored value. Each problem has a `message`, and a `setting` when one setting caused it. Use it to name the setting in the notice of edit mode.

Draw each input type as follows.

| `answer.input` | Draw |
| --- | --- |
| `text`, `email`, `tel` | An `input`. `formInputAttributes` sets its `type` |
| `textarea` | A `textarea`. Give it the `name`, `id`, and `required` of the attributes, and no `type` |
| `select` | A `select` with a first empty `option` and one `option` for each of `choices`. Use `answer.placeholder` as the text of the empty option |
| `checkbox` | An `input type="checkbox"` and a `label` that holds `<VitrantRichText value={answer.label} />`. The label of a checkbox is rich text, not a string |
| `radio` | A `fieldset` with a `legend` of `answer.label`, and one `input type="radio"` with `name`, `value`, and a `label` for each of `choices` |

Show `answer.help` under the input in an element with the id `<id>-help`, and the issue in an element with the id `<id>-error`. `formInputAttributes` points `aria-describedby` at these ids. For a radio group, set `name`, `value`, and `required` on each radio input yourself, because `formInputAttributes` gives no `value`. A row block has slots of its own, and each slot holds field blocks. Draw the slots with `VitrantSlot`. Vitrant reads the fields of a form in the order of the page, also inside rows.

```ts file=src/blocks/FormRow.schema.ts
import type { BlockSchema } from '@vitrant/react'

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

The row block draws its two slots in a grid. File `src/blocks/FormRow.tsx`:

```tsx file=src/blocks/FormRow.tsx
import { annotatorOf, type BlockProps, VitrantSlot } from '@vitrant/react'
import type { ReactNode } from 'react'
import styles from './FormRow.module.css'
export default function FormRow(props: BlockProps): ReactNode {
  return (
    <div {...annotatorOf(props)()} className={styles['row']}>
      <div>
        <VitrantSlot {...props} name="first" />
      </div>
      <div>
        <VitrantSlot {...props} name="second" />
      </div>
    </div>
  )
}
```

File `src/blocks/FormRow.module.css` holds the layout only:

```css file=src/blocks/FormRow.module.css
.row {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 1rem;
}
```

The API reads a form from the published page. It needs these names: the block type `form` with `name`, `destination`, and the slot `fields`, and child blocks with declared `form-input` fields. Legacy `form-field` blocks also work. [core/delivery/forms.md](../core/delivery/forms.md#forms) gives the rules and the answers.

Save as `src/blocks/FormBlock.schema.ts`:

```ts file=src/blocks/FormBlock.schema.ts
import { type BlockSchema, FORM_DESTINATION_FIELD_TYPE, FORM_NAME_PATTERN } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'form',
  label: 'Form',
  description: 'A form that sends what a visitor types to the address you pick.',
  useWhen: 'Use it for a contact request or a sign-up. For a search box, use Search.',
  synonyms: ['contact', 'enquiry', 'sign up', 'survey'],
  schemaVersion: 1,
  category: 'interaction',
  placeholder: 'Add at least one field to this form.',
  titleField: 'heading',
  fields: {
    name: {
      type: 'text',
      searchable: false,
      required: true,
      max: 64,
      pattern: FORM_NAME_PATTERN.source,
      patternMessage: 'Use lowercase letters, digits, and dashes. Start with a letter.',
      label: 'Form name',
      description: 'Names the form in the list of messages. Pick a name that stays the same.',
      example: 'contact',
    },
    destination: {
      type: FORM_DESTINATION_FIELD_TYPE,
      required: true,
      label: 'Send messages to',
      description: 'Where the messages go. You add destinations under Settings, Forms.',
    },
    heading: {
      type: 'text',
      inline: true,
      max: 120,
      label: 'Heading',
      description: 'Shown above the fields. Leave it empty for a form without a heading.',
      example: 'Ask about a repair',
      semantics: { role: 'heading', level: 2 },
    },
    submitLabel: {
      type: 'text',
      searchable: false,
      max: 40,
      label: 'Send button label',
      description: 'The words on the button that sends the form.',
      example: 'Send message',
    },
    successMessage: {
      type: 'text',
      searchable: false,
      multiline: true,
      max: 300,
      label: 'Thank-you message',
      description:
        'Shown in place of the form after it was sent. A form destination of an extension can answer with its own sentence, which shows in place of this one.',
      example: 'Thank you. We answer within two working days.',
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
      defaultItem: { type: 'form-text', props: { answer: { label: 'New field', name: 'field', input: 'text', required: true } } },
      start: [
        { type: 'form-text', props: { answer: { label: 'Your name', name: 'name', input: 'text', required: true } } },
        { type: 'form-email', props: { answer: { label: 'Your email', name: 'email', input: 'email', required: true } } },
        { type: 'form-textarea', props: { answer: { label: 'Your message', name: 'message', input: 'textarea', required: true } } },
      ],
    },
  },
  sections: [
    { key: 'words', label: 'Words', fields: ['heading', 'submitLabel', 'successMessage'] },
    { key: 'delivery', label: 'Delivery', fields: ['name', 'destination'] },
  ],
}

export default schema
```

The old field block `form-field` stays for forms that exist. A new form uses the field blocks above. Its field `hint` had the key `placeholder` before version 2, so it declares `formerName: 'placeholder'` and Vitrant moves the stored values, see [Rename a field](../core/content-model.md#rename-a-field). Save as `src/blocks/FormField.schema.ts`:

```ts file=src/blocks/FormField.schema.ts
import { type BlockSchema, FORM_FIELD_KINDS, FORM_FIELD_NAME_SCHEMA_PATTERN } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'form-field',
  label: 'Old form field',
  description: 'The old way to add a field. New forms use the field blocks, such as Short text or Checkbox.',
  schemaVersion: 2,
  internal: true,
  placeholder: 'Write the question of this field.',
  titleField: 'label',
  fields: {
    label: {
      type: 'text',
      required: true,
      inline: true,
      max: 80,
      label: 'Question',
      description: 'The words above the field.',
      example: 'Your email address',
      semantics: { role: 'none' },
    },
    name: {
      type: 'text',
      searchable: false,
      required: true,
      max: 64,
      pattern: FORM_FIELD_NAME_SCHEMA_PATTERN,
      patternMessage: 'Use lowercase letters, digits, dashes, and underscores. Start with a letter. The name "website" is taken.',
      label: 'Field name',
      description: 'Names the answer in the message you receive. Pick a name that stays the same.',
      example: 'email',
    },
    kind: {
      type: 'enum',
      options: [...FORM_FIELD_KINDS],
      labels: {
        text: 'One line',
        email: 'Email address',
        tel: 'Phone number',
        textarea: 'Paragraph',
        select: 'Choice list',
        checkbox: 'Check box',
      },
      default: 'text',
      label: 'Answer type',
      description: 'Pick what a visitor can enter.',
    },
    required: {
      type: 'boolean',
      default: false,
      label: 'Visitor must answer',
      description: 'The form does not send while a required field is empty.',
    },
    options: {
      type: 'text',
      searchable: false,
      multiline: true,
      max: 1000,
      label: 'Choices',
      description: 'Only for a choice list. Write one choice on each line.',
      example: 'Repair\nService plan\nParts',
    },
    hint: {
      type: 'text',
      formerName: 'placeholder',
      searchable: false,
      max: 100,
      label: 'Hint inside the field',
      description: 'Shown in the empty field. Do not repeat the question.',
      example: 'name@example.com',
    },
  },
}

export default schema
```

The state of the form sits in `src/blocks/form-state.ts`. Save as `src/blocks/form-state.ts`:

```ts file=src/blocks/form-state.ts
import type { RenderMode, SubmissionIssue } from '@vitrant/react'

export type FormStatus = 'idle' | 'pending' | 'done' | 'failed'

export interface FormState {
  readonly status: FormStatus
  readonly message?: string
  readonly refusal?: string
  readonly issues: readonly SubmissionIssue[]
}

export type FormEvent =
  | { readonly type: 'submit' }
  | { readonly type: 'success'; readonly message?: string }
  | { readonly type: 'failure'; readonly message: string; readonly refusal?: string; readonly issues: readonly SubmissionIssue[] }

export const INITIAL_FORM_STATE: FormState = { status: 'idle', issues: [] }

/**
 * Moves the state of a form on one event. A submit while one is pending changes nothing, and a result that comes
 * while no submit is pending is ignored.
 */
export function formStateAfter(state: FormState, event: FormEvent): FormState {
  switch (event.type) {
    case 'submit':
      return state.status === 'pending' ? state : { status: 'pending', issues: [] }
    case 'success':
      return state.status === 'pending'
        ? { status: 'done', ...(event.message === undefined ? {} : { message: event.message }), issues: [] }
        : state
    case 'failure':
      return state.status === 'pending'
        ? {
            status: 'failed',
            message: event.message,
            ...(event.refusal === undefined ? {} : { refusal: event.refusal }),
            issues: event.issues,
          }
        : state
  }
}

export interface SubmitGuard {
  begin(): boolean
  end(): void
}

/**
 * Makes the guard against a second submit. The state of a component lags one render behind two quick clicks, so the
 * guard keeps its own flag: `begin()` answers false while a submit is on its way.
 */
export function createSubmitGuard(): SubmitGuard {
  let pending = false
  return {
    begin: () => {
      if (pending) {
        return false
      }
      pending = true
      return true
    },
    end: () => {
      pending = false
    },
  }
}

/**
 * Keeps the first message of each field of a refusal, because a field shows one sentence at a time.
 */
export function issuesByField(issues: readonly SubmissionIssue[]): Readonly<Record<string, string>> {
  const messages: Record<string, string> = {}
  for (const issue of issues) {
    if (!Object.hasOwn(messages, issue.field)) {
      messages[issue.field] = issue.message
    }
  }
  return messages
}

/**
 * Says if a form may send in a render mode. Only the live page sends: a preview shows the form and the editor builds it.
 */
export function sendsMessages(renderMode: RenderMode): boolean {
  return renderMode === 'production'
}
```

The field blocks are server blocks, so the form block reaches their controls through the elements of the `form`. Save as `src/blocks/form-dom.ts`:

```ts file=src/blocks/form-dom.ts
/**
 * Finds the paragraph under a control, where the form writes the sentence of a refusal. The field block names it in
 * `aria-describedby`.
 */
function paragraphOf(form: HTMLFormElement, control: Element): HTMLElement | null {
  const id = control.getAttribute('aria-describedby')
  const target = id?.split(/\s+/).at(-1)
  return target ? form.ownerDocument.getElementById(target) : null
}

/**
 * Removes the marks and the sentences of an earlier refusal from every control of a form.
 */
export function clearIssues(form: HTMLFormElement): void {
  for (const control of Array.from(form.elements)) {
    control.removeAttribute('aria-invalid')
    const paragraph = paragraphOf(form, control)
    if (paragraph !== null) {
      paragraph.textContent = ''
    }
  }
}

/**
 * Marks each control that has an issue, writes its sentence under it, and moves the focus to the first one in the order
 * of the form. The fields are server blocks, so the form reaches them through its elements.
 */
export function showIssues(form: HTMLFormElement, messages: Readonly<Record<string, string>>, order: readonly string[]): void {
  clearIssues(form)
  for (const [name, message] of Object.entries(messages)) {
    const controls = form.elements.namedItem(name)
    const control = controls instanceof RadioNodeList ? controls.item(0) : controls
    if (control instanceof HTMLElement) {
      control.setAttribute('aria-invalid', 'true')
      const paragraph = paragraphOf(form, control)
      if (paragraph !== null) {
        paragraph.textContent = message
      }
    }
  }
  const first = order.find((name) => Object.hasOwn(messages, name))
  const control = first === undefined ? null : form.elements.namedItem(first)
  if (control instanceof HTMLElement) {
    control.focus()
  }
}
```

Save as `src/blocks/FormBlock.tsx`:

```tsx file=src/blocks/FormBlock.tsx
'use client'

import {
  annotatorOf,
  type BlockProps,
  formDefinitionOf,
  formSubmitterOf,
  HONEYPOT_FIELD,
  isEditMode,
  readFormValues,
  slotAnnotatorOf,
  VitrantSlot,
} from '@vitrant/react'
import { type FormEvent, type ReactNode, useEffect, useReducer, useRef, useState } from 'react'
import { blockCopy } from '../copy/block-copy.ts'
import { anchorOf } from './anchors.ts'
import styles from './FormBlock.module.css'
import { clearIssues, showIssues } from './form-dom.ts'
import { createSubmitGuard, formStateAfter, INITIAL_FORM_STATE, issuesByField, sendsMessages } from './form-state.ts'
import { domIdOf, pageTitleOf, textOf } from './values.ts'
// ... the import of the shared token styles

/**
 * Draws a form that sends its answers through the form helper of the adapter. The block holds the state: it refuses a
 * second send while the first is on its way, shows the thank-you message after success, and shows the refusal after a
 * failure. The editor sees the form but cannot send it.
 */
export default function FormBlock(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const annotateSlot = slotAnnotatorOf(props)
  const editing = isEditMode(context)
  const copy = blockCopy(context.locale)
  const [state, dispatch] = useReducer(formStateAfter, INITIAL_FORM_STATE)
  const [guard] = useState(createSubmitGuard)
  const startedAt = useRef(0)
  useEffect(() => {
    startedAt.current = Date.now()
  }, [])
  const heading = textOf(node.props['heading'])
  const order = formDefinitionOf(node)?.fields.map((field) => field.name) ?? []

  async function send(event: FormEvent<HTMLFormElement>): Promise<void> {
    event.preventDefault()
    const form = event.currentTarget
    if (!sendsMessages(context.renderMode) || !guard.begin()) {
      return
    }
    clearIssues(form)
    dispatch({ type: 'submit' })
    const result = await formSubmitterOf(context)({
      form: context.occurrenceId,
      values: readFormValues(form),
      startedAt: startedAt.current,
    })
    guard.end()
    if (result.ok) {
      dispatch({ type: 'success', ...(result.message === undefined ? {} : { message: result.message }) })
      return
    }
    dispatch({
      type: 'failure',
      message: result.message,
      ...(result.refusal === undefined ? {} : { refusal: result.refusal }),
      issues: result.issues,
    })
    showIssues(form, issuesByField(result.issues), order)
  }

  if (state.status === 'done') {
    return (
      <section className={styles['form']} {...annotate()}>
        <p role="status" className={styles['thanks']}>
          {state.message ?? textOf(node.props['successMessage']) ?? copy.thanks}
        </p>
      </section>
    )
  }
  return (
    <section className={styles['form']} {...annotate()}>
      {heading === undefined && !editing ? null : (
        <h2 id={anchorOf(context)} {...annotate('heading')}>
          {heading}
        </h2>
      )}
      {context.renderMode === 'preview' ? <p className={styles['note']}>{copy.previewNote}</p> : null}
      <form
        aria-label={heading ?? pageTitleOf(context)}
        onSubmit={(event) => void send(event)}
        noValidate
        aria-busy={state.status === 'pending'}
      >
        <div {...annotateSlot('fields')}>
          <VitrantSlot {...props} name="fields" annotated />
        </div>
        <div className={styles['trap']} aria-hidden="true">
          <input type="text" name={HONEYPOT_FIELD} tabIndex={-1} autoComplete="off" id={domIdOf(context.occurrenceId, 'trap')} />
        </div>
        {state.status === 'failed' && state.issues.length === 0 ? (
          <p role="alert" className={styles['problem']}>
            {state.refusal ?? state.message ?? copy.sendFailed}
          </p>
        ) : null}
        <button type="submit" disabled={state.status === 'pending'}>
          {state.status === 'pending' ? copy.sending : (textOf(node.props['submitLabel']) ?? copy.submit)}
        </button>
      </form>
    </section>
  )
}
```

Set `noValidate` on the `form` element, as the sample does. Then the browser shows no bubbles of its own, and the messages of the issues are the only messages. The block shows the summary line of the whole form only when the refusal has no `issues`. Each field block has a paragraph for its own issue, and `showIssues` writes the message of an issue there. After a refusal, the focus goes to the first field with an issue.

The block shows its own words from `blockCopy`. The `message` of Vitrant exists in English and German only for a field, and in English only for the whole form, so it is the last resort. See [core/delivery/forms.md](../core/delivery/forms.md#send-it).

The element with the class `trap` holds the honeypot input. Your CSS hides it from people. The element has `aria-hidden`, and the input has `tabIndex={-1}`, so screen readers and the keyboard skip it. A filled honeypot answers success and sends nothing. The edit page shows the form but sends nothing.

File `src/blocks/FormBlock.module.css` holds the rule that hides the trap. It is behaviour, not look, so keep it as it is and add your own rules around it:

```css file=src/blocks/FormBlock.module.css
/* ... the rules of the form */
.trap {
  position: absolute;
  inline-size: 1px;
  block-size: 1px;
  overflow: hidden;
  clip-path: inset(50%);
}
/* ... the rules of the problem, the thanks, and the note */
```

Keep the input in the form, and hide it with this rule. A bot fills each input it finds, and a person never sees this one, so a filled value tells them apart. Do not hide it with `display: none` or the attribute `hidden`, because some bots skip an input hidden that way.

Save as `src/blocks/FormField.tsx`:

```tsx file=src/blocks/FormField.tsx
import { annotatorOf, type BlockProps, FORM_FIELD_KINDS, type FormFieldKind, isEditMode, optionsOf } from '@vitrant/react'
import type { ReactNode } from 'react'
import { blockCopy } from '../copy/block-copy.ts'
import styles from './FormField.module.css'
import { domIdOf, textOf } from './values.ts'
// ... the import of the shared token styles

/**
 * Reads the kind of a field. A value the form does not offer reads as a line of text.
 */
function kindOf(value: unknown): FormFieldKind {
  return FORM_FIELD_KINDS.find((kind) => kind === value) ?? 'text'
}

/**
 * Draws one question of a form. The control has no state of its own: the form block reads its value when the visitor
 * sends the form. A field without a name draws nothing for a visitor, because the API would drop its answer.
 */
export default function FormField(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const label = textOf(node.props['label'])
  const repeated = Array.isArray(node.props['_formRepeated']) && node.props['_formRepeated'].length > 0
  const name = repeated ? undefined : textOf(node.props['name'])
  if (name === undefined) {
    return isEditMode(context) ? (
      <p className={styles['note']} {...annotate()}>
        {repeated
          ? 'Another field of this form has this name. Give this field its own name.'
          : 'Visitors cannot answer this field because it has no name. Enter a Field name.'}
      </p>
    ) : null
  }
  const kind = kindOf(node.props['kind'])
  const required = node.props['required'] === true
  const id = domIdOf(context.occurrenceId, 'control')
  const errorId = domIdOf(context.occurrenceId, 'error')
  const placeholder = textOf(node.props['hint'])
  const control = { id, name, required, 'aria-describedby': errorId }
  const labelText = (
    <span className={styles['label']} {...annotate('label')}>
      {label}
    </span>
  )
  if (kind === 'checkbox') {
    return (
      <div className={styles['field']} {...annotate()}>
        <label className={styles['check']} htmlFor={id}>
          <input type="checkbox" {...control} />
          {labelText}
        </label>
        <p id={errorId} className={styles['error']} />
      </div>
    )
  }
  return (
    <div className={styles['field']} {...annotate()}>
      <label htmlFor={id}>
        {labelText}
        {required ? <span aria-hidden="true"> *</span> : null}
      </label>
      {kind === 'textarea' ? (
        <textarea rows={5} placeholder={placeholder} {...control} />
      ) : kind === 'select' ? (
        <select defaultValue="" {...control}>
          <option value="" disabled={required}>
            {blockCopy(context.locale).chooseOne}
          </option>
          {optionsOf(node.props['options']).map((option) => (
            <option key={option} value={option}>
              {option}
            </option>
          ))}
        </select>
      ) : (
        <input
          type={kind === 'tel' ? 'tel' : kind === 'email' ? 'email' : 'text'}
          placeholder={placeholder}
          autoComplete={kind === 'email' ? 'email' : 'off'}
          {...control}
        />
      )}
      <p id={errorId} className={styles['error']} />
    </div>
  )
}
```

```ts
function formSubmitterOf(context: BlockContext, endpoint?: string):
  (input: { form: string; values: Record<string, string | boolean>; startedAt: number }) => Promise<FormSubmitResult>
type FormSubmitResult =
  | { ok: true; message?: string }
  | { ok: false; code: string; message: string; issues: { field: string; code: string; message: string; max?: number }[]; refusal?: string }
```

The function posts to `/_vitrant/forms` of your own site. It never throws. A network failure gives the code `network`. It calls `submitVitrantForm()` of `@vitrant/react` with the site, the language, and the content path of the form block, so call that function yourself only where no block context exists, as [core/delivery/forms.md](../core/delivery/forms.md#send-it) shows.

- A destination of the kind Extension can send a `message` with a sent form and a `refusal` for a submission it refuses. Show `message` in place of your own thank-you text, and `refusal` in place of your own failure line, as the sample does. Draw both as text children, never with `dangerouslySetInnerHTML`. Without them, show your own sentence.
- Always give `formSubmitterOf()` the context of the form block, as the sample does. It sends the content path of the entry, without the language prefix, and posts below the base path.
- A field without a name draws nothing for a visitor, and a notice in edit mode, because the API drops its answer.
- Always use `context.occurrenceId` as `form`.
- Always draw the hidden input named `HONEYPOT_FIELD` and set `startedAt` when the form appears. A form sent within 3 seconds is refused by default.
- Send only when `context.renderMode` is `'production'`, so a preview creates no message.
- Block a second submit while one runs.
- `readFormValues()` reads a checkbox as a boolean. It skips a radio input that is not selected, so a radio group gives the value of the selected input, and nothing when none is selected.

To verify: add a destination under **Forms** in the site settings, publish a page with the form, and send it.

### Styles

The editor shows your components with your styles, because the edit page loads the same CSS. Import global CSS in `RootLayout`. CSS modules work in blocks and components.

- Style by your own classes. Never style `data-vitrant-` attributes.
- Do not use a selector that depends on a child position of a slot, such as `> :first-child`, when edit mode can add elements there.
- For variants that an editor picks, use an `enum` field and map it to a class. Never take a class name or a CSS value from a text field.
