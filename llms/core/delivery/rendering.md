# Delivery: rendering helpers

This file is one of the topic files of the delivery docs: how a frontend reads published content and serves it. It is the same for every framework. Read [overview.md](../overview.md) and [content-model.md](../content-model.md) before this file. [llms.txt](../../llms.txt) says when to read each file.

## Contents

- [Rendering helpers](#rendering-helpers)

## Rendering helpers

Read this when you render a value of a block: rich text, a table, an image, a link, an embed.

`@vitrant/core` turns Vitrant values into plain data. A framework binding adds elements, components, and injection around it. Use the component or hook of your binding when it has one, because it fills the render environment for you. The files of your stack name them.

| Helper | The binding adds |
| --- | --- |
| `richTextPlanOf()` | A component that maps each item to an element, with a map you can override |
| `tablePlanOf()` | A component that draws `table`, `thead`, `tbody` |
| `vitrantImageOf()` | A hook that returns the image attributes with the environment of the page |
| `embedOf()` | A hook with consent state that updates the view |
| `createBlockContext()` | The injection of `context` into each block |
| `nodeListDecisionOf()` | The component that draws a list of nodes and slots |
| `readFormValues()`, `submitVitrantForm()` | A hook with pending and error state |

Import these names from `@vitrant/core`, which is safe in a browser bundle. The Node entry `@vitrant/core/server` loads Node modules and does not belong in a browser bundle.

A plan is plain data without functions. It survives `JSON.stringify()`, so a server can pass it to the browser. Every item of a list has a `key` that is unique among its siblings and the same on server and browser. Use it as the list key.

### Rich text

```ts
import { type RichTextPlan, richTextPlanOf } from '@vitrant/core'

const ELEMENTS: Record<string, string> = {
  paragraph: 'p',
  bulletList: 'ul',
  orderedList: 'ol',
  listItem: 'li',
  blockquote: 'blockquote',
  bold: 'strong',
  italic: 'em',
  underline: 'u',
  strike: 's',
  code: 'code',
}

const ESCAPES: Record<string, string> = { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;' }

const escapeHtml = (value: string) => value.replace(/[&<>"]/g, (char) => ESCAPES[char] ?? char)

export function planToHtml(plan: RichTextPlan): string {
  return plan
    .map((item) => {
      if (item.kind === 'text') {
        return escapeHtml(item.text)
      }
      if (item.type === 'hardBreak') {
        return '<br>'
      }
      const children = planToHtml(item.children)
      if (item.type === 'link') {
        return `<a href="${escapeHtml(item.href)}">${children}</a>`
      }
      const tag = item.type === 'heading' ? `h${item.level}` : ELEMENTS[item.type]
      return tag === undefined ? children : `<${tag}>${children}</${tag}>`
    })
    .join('')
}

export function richTextHtml(value: unknown): string {
  return planToHtml(richTextPlanOf(value))
}
```

The sample builds HTML text. In a framework, build elements instead.

`richTextPlanOf(value): RichTextPlan` returns a list of items:

| Item | Keys |
| --- | --- |
| Text | `kind: 'text'`, `key`, `text` |
| Node | `kind: 'node'`, `key`, `type`: `paragraph`, `heading`, `bulletList`, `orderedList`, `listItem`, `blockquote`, or `hardBreak`, and `children`. A heading has `level` 1 to 6. |
| Mark | `kind: 'mark'`, `key`, `type`: `bold`, `italic`, `underline`, `strike`, `code`, or `link`, and `children`. A link has `href`. |

- A plain string plans as paragraphs. Any other value that is no document plans as an empty list.
- A node type the format does not know plans its children in place.
- A link with an unsafe `href` stays plain text.
- A heading level other than 1 to 6 becomes 2.
- When your element map leaves a type out, draw its children in place.

`hasText(value)` is `true` for a string with content. `textFromDocument(value)` of `@vitrant/core` returns the plain text of a document, and `isRichTextDocument(value)` checks the shape.

Never write a rich text value or a string of Vitrant as raw HTML.

### Tables

`tablePlanOf(value)` returns `{ caption?, header, rows }`, or `undefined` for a value that is no table.

| Part | Keys |
| --- | --- |
| `header[]` | `key`, `column` (`{ key, label, align?, format? }`), `align` (default `start`), `scope: 'col'`, `label` |
| `rows[]` | `key`, `cells[]` |
| `cells[]` | `key`, `column`, `align`, `content` (a rich text plan, empty for a missing cell) |

Draw `caption` as the table caption and each header as a header cell with its `scope`. A table has no maximum of rows, columns, or characters per cell. Its caption has at most 300 characters. A table can be very long, so let it scroll in its own box and keep the column names in view, see [core/editing.md](../editing.md#wide-tables). A repeater has no maximum unless its field declares `max`.

A column can have a number `format`: `{ style: 'number' | 'percent' | 'currency', decimals?, currency?, compact?, unit? }`. The plan does not apply it, and the cells show as typed. To apply it, read the number with `readTableNumber(text, locale, format)` and write it with `formatTableNumber(value, format, locale)`, both of `@vitrant/core`. Keep the typed text when `readTableNumber()` returns `undefined`. A percent cell holds a fraction after the read.

### Images

An asset field holds an `AssetRef`: `{ assetId, assetVersion?, crop?, focal?, rotate?, mirror?, format?, alt? }`. An empty `alt` means a decorative image.

```ts
import { type RenderEnvironment, vitrantImageOf } from '@vitrant/core'

export function heroImage(environment: RenderEnvironment, reference: unknown) {
  return vitrantImageOf(environment, reference, { widths: [640, 1024, 1536, 1920], sizes: '100vw', loading: 'eager' }, 'hero')
}
```

`vitrantImageOf(environment, reference, options?, blockType?)` returns `{ reference, attributes, placeholder?, focal? }`, or `undefined` when the value is no asset reference.

| Option | Type | Default | Effect |
| --- | --- | --- | --- |
| `widths` | `number[]` | The `breakpoints` of the block, else the default widths | The widths of `srcset` |
| `sizes` | `string` | `100vw` | The `sizes` attribute |
| `format` | `'auto' \| 'jpeg' \| 'webp' \| 'avif' \| 'png'` | Negotiated by the server | Forces a format |
| `alt` | `string` | Reference, then library, then empty | The alt text |
| `loading` | `'lazy' \| 'eager'` | `lazy` | The `loading` attribute |

`attributes` is `src` (the largest width), `srcset`, `sizes`, `alt`, `width?`, `height?` (after the crop), `loading`, and `decoding: 'async'`. `placeholder` is `{ colour, dataUri? }`. `focal` is `{ x, y }` from 0 to 1.

Rules:

- Always set `width` and `height` on the element, so nothing moves when the image loads.
- Always keep the `alt` of the attributes, also when it is empty.
- Set `sizes` to the real width of the image on the page.
- Use `loading: 'eager'` only for the first large image of a page.
- Paint `placeholder.colour` behind the image.
- Use `focal` for `object-position` when your layout crops: `${focal.x * 100}% ${focal.y * 100}%`.
- A missing image gives `undefined`. Draw the layout without it.

#### Allowed widths

The asset route serves only allowed widths: 64 and 160 (thumbnails), the default widths 320, 480, 640, 768, 1024, 1280, 1536, 1920, and 2560, and every width that a block schema declares in `breakpoints` of an active manifest. Any other width answers 400. A new width works after its manifest is active. A width larger than the source image is not requested.

`createImageWidthPolicy(imageWidthTable(manifest), warn?)` keeps requested widths inside the list. The integrations set it in the environment as `imageWidths`. A refused width is left out and reported once: `An image of the block "x" asks for the widths N, which the API refuses with 400. Declare them in the breakpoints of a block schema, or use widths of the default ladder: 320, 480, ...`. Fix it as the message says. `widthAllowlist(manifests)` and `imageWidths(declared, sourceWidth)` of `@vitrant/core` give the lists.

#### Asset URLs

`assetUrl(baseUrl, ref, options?, tables?)` returns a URL. `options` is `{ width?, format? }`. `tables` is `{ assets?, assetToken? }` of the snapshot.

- A URL of the asset route needs a signature that publish put into the `assets` table of the snapshot, or the asset token of the edit page. Always pass the tables. A URL that you build without them answers 401.
- Never change the query of a returned URL. The signature covers it.
- Never build an asset URL from the asset id alone.

`context.assetUrl(ref, options?)` in a block passes the tables itself. `buildSrcSet()` and `buildAssetUrl()` of `@vitrant/core` are the lower functions.

### Links

A link field holds a `LinkRef`:

| Kind | Keys |
| --- | --- |
| `internal` | `entryId`, `anchor?` |
| `external` | `href` (`http`, `https`, `mailto`, or `tel`), `rel?` |
| `asset` | `assetId` |

`resolveLink(environment, ref)` returns `{ href, external, rel? }` or `undefined`. In a block use `context.resolveLink(ref)`.

- An internal link to a page without an address returns `undefined`. Never write an anchor then: draw the text alone, or nothing.
- The `href` of an internal link has the language and not the app base. Your binding or your router adds the base.
- Join `rel` with spaces and write it as the `rel` attribute.
- An `external` link or an asset link is a plain anchor, never a client router link.

### Embeds

An embed field holds a URL. Resolve it against the provider list. Never put the URL itself into a frame.

```ts
import { createEmbedProviderRegistry, createSessionConsent, embedOf, resolveEmbed } from '@vitrant/core'

const providers = createEmbedProviderRegistry()
const consent = createSessionConsent()

export function videoEmbed(url: string) {
  const target = resolveEmbed(providers, url)
  const granted = target !== undefined && consent.granted(target.provider)
  return embedOf(target, granted, {}, async () => {
    if (target !== undefined) {
      await consent.request(target.provider)
    }
  })
}
```

`resolveEmbed(registry, url)` returns `{ provider, label, src, aspect, consent, allow?, title? }` or `undefined`. It accepts `https` only. It also takes the iframe code a provider gives, such as `<iframe src="https://..."></iframe>`, and reads its `src` first. An embed field stores what the editor pasted, so pass the stored value to it as it is. The built-in providers are YouTube (`youtube`, served from the no-cookie domain, 16:9), Vimeo (`vimeo`, with tracking off, 16:9), Google Maps (`google-maps`, 4:3), OpenStreetMap (`openstreetmap`, 4:3), CodePen (`codepen`, 16:9), and Spotify (`spotify`, 5:2). All of them need consent.

`embedOf(target, granted, { title?, loading? }, grant)` returns:

| `state` | What to draw |
| --- | --- |
| `unknown` | Nothing. The value is of no known provider. Do not link it, because it can be iframe code. |
| `consent` | A button with the provider `label` that calls `grant()`. Keep the box at the `aspect` ratio. |
| `granted` | A frame with all keys of `frame` |

`frame` is `{ src, title, loading, allow?, allowfullscreen, referrerpolicy, sandbox }`. The sandbox is `allow-scripts allow-same-origin allow-popups` and the referrer policy `strict-origin-when-cross-origin`. Write all of them.

- Never render the granted state on the server for a provider that needs consent. The server and the first browser render draw `consent`.
- `createSessionConsent()` remembers a grant for the browser tab. To use your consent tool, implement `{ granted(provider), request(provider): Promise<boolean>, subscribe(listener) }` and give it to your binding.
- This consent covers embeds only. Experiments have their own check on the server. [Consent](./visitor-rules.md#consent) shows how to link the two.
- A site can allow fewer providers in the admin. The frontend must still handle `unknown`.

The administrator chooses the providers of the site under **Embeds**. Keep all built-in providers in the frontend. `requires.embedProviders` is a hard need: a site that does not allow one of these providers refuses your manifest. Leave it out. Use it only when your frontend cannot work without a provider.

### The block context

`createBlockContext(node, environment)` builds what a block receives:

| Key | Meaning |
| --- | --- |
| `siteId`, `locale`, `route`, `renderMode` | The page |
| `nodeId`, `occurrenceId` | The node. `occurrenceId` is unique on the page, also when one node appears twice. |
| `headings` | `{ nodeId, occurrenceId, anchor, level, text }[]` of the page |
| `entry.properties` | The properties of the page |
| `experiments` | See [What a block sees](./visitor-rules.md#what-a-block-sees) |
| `assetUrl(ref, options?)` | A signed asset URL |
| `resolveLink(ref)` | A link |

The `RenderEnvironment` behind it is `{ siteId, locale, route, renderMode, links, headings?, properties?, experiments?, imageWidths?, assetBaseUrl, assets?, assetToken? }`. Build it from the snapshot when you render without a binding.

Use `headings` for a table of contents, and set `id` on each heading to its anchor. `isEditMode(renderMode)` is `true` on the edit page.

### Nodes and the registry

`createBlockRegistry(components)` and `mergeBlockRegistries(...registries)` map a block type to your component. A later registry wins.

`nodeListDecisionOf(node, renderMode, registry)` says what to draw for one node:

| `action` | Outside edit mode | In edit mode |
| --- | --- | --- |
| `omit` | A hidden block, an unresolved reference, a quarantined block, or an unknown type | Not used for these |
| `block` | Draw the component | Draw the component with annotations |
| `reference` | Draw the `content` slot | Draw the slot inside an annotated element |
| `unresolved-reference` | Never | Draw a placeholder with the `reason` |
| `unknown-block` | Never | Draw a placeholder with the `type` |

A custom node renderer must follow this table. See [editing.md](../editing.md#annotations).
