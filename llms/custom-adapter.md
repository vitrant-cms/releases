# Write your own adapter

This file tells you how to write an adapter for a framework that has no `@vitrant` adapter, such as Svelte, Solid, Lit, Astro, or a server template engine. Read [core/overview.md](core/overview.md) first, because it defines the words that this file uses.

## Contents

- [Basics](#basics)
- [Advanced](#advanced)
- [Troubleshooting](#troubleshooting)
- [API reference](#api-reference)

## Basics

Read this when you start an adapter. These sections are enough to render published pages, run edit mode, and pass the conformance suite.

### What an adapter is

An adapter is the code between your framework and Vitrant. Vitrant gives you a tree of projected nodes. Your adapter draws that tree with the components of the site. In edit mode, it also tells the admin what it drew.

The code samples of this file use no framework. A block is a function that returns HTML text. This works as it is for a JavaScript template engine. For a component framework, replace the function with a component and keep every other rule.

All `@vitrant` packages are JavaScript. A server in another language can read published JSON from the [read routes](./core/delivery/sources.md#the-read-routes) and draw it with its own templates. The edit page still needs your blocks in JavaScript, because the browser draws the draft. You then write each block twice, and the suite tests the JavaScript copy only.

An import of content from another system needs no adapter. A script in any language uses the import calls of [core/import.md](core/import.md).

A web component framework can render into shadow trees. Always render the blocks into the light DOM, because the session reads annotations, rectangles, and typed text there.

An adapter has these duties:

| Duty | What you do | The name that does the work |
| --- | --- | --- |
| Block registry | Map each block type to a component. | `createBlockRegistry()` |
| Node list | Decide for each node what to draw. | `nodeListDecisionOf()` |
| Slots | Draw the child nodes of a slot in their order. | `slotList()`, `slotAttributes()` |
| Placed variants | Draw the `content` slot of a `ref` node. | `REFERENCE_CONTENT_SLOT` |
| Block context | Give each block its context. | `createBlockContext()` |
| Error isolation | Keep the page when one block throws. | `blockErrorAttributes()`, `blockFailure()` |
| Unknown blocks | Draw a placeholder in edit mode and nothing for visitors. | `unknownBlockAttributes()` |
| Annotations | Mark elements in edit mode only. | `annotationAttributes()` |
| Log lines | Show an address in a log line or a message without its user name, password, query, and fragment. | `addressForMessage()` |
| Reactive binding | Render each tree the admin sends, then report it. | `createEditSession()` |
| Stable elements | Keep an element when its node stays. | the keyed update of your framework |
| Server render and hydration | Write the same markup on the server and the client. | your framework |
| Conformance | Pass every case of the suite. | `registerConformanceSuite()` |

The edit session does the pointer events, the context menu, the keys, the paste, the typing on the page, the carets of colleagues, the rectangles, and the scrolling. Never write your own code for these.

Follow these rules:

- Never add an element, a class, or a style of your own to a production page, because the look of the site belongs to the project.
- Never write a `data-vitrant-*` attribute outside edit mode, because visitors must get clean markup.
- Never filter the node tree yourself. Always ask `nodeListDecisionOf()`, because it knows hidden, unknown, and imported nodes.
- Always escape every value from Vitrant before you write it into HTML, because editors type these values.
- Always pass links and rich text through the helpers, because the helpers refuse addresses that run code.
- Never send a token or a secret to code that runs in the browser.
- Always keep the element of a node across renders in edit mode, because a replaced element ends the typing of the editor.

### The packages you build on

| Entry | Purpose | Runs in |
| --- | --- | --- |
| `@vitrant/core` | Types of nodes, snapshots, and schemas. Messages, annotation names, the edit mode runtime, content sources, and rendering rules. | server, browser |
| `@vitrant/core/server` | Everything of `@vitrant/core`, plus the parts that need Node: the disk source, the webhook check, and the visitor cookie. | server |
| `@vitrant/devkit` | Manifest build, lint, push, and types, and the command `vitrant-schema`. | Node |
| `@vitrant/devkit/browser` | The manifest build, lint, and types without Node. | browser |
| `@vitrant/devkit/conformance` | The tests that your adapter must pass. | your test runner |

All packages are ES modules. Use Node 24.24.0 or later. Older releases have known vulnerabilities.

Always import `@vitrant/core` in code that reaches the browser, because `@vitrant/core/server` loads Node modules. Always keep `@vitrant/core` and `@vitrant/devkit` at the same version.

```bash
npm install @vitrant/core
npm install --save-dev @vitrant/devkit @types/node happy-dom typescript vitest
```

### Build your adapter step by step

Do the steps in this order. Each step names its files and has one check.

| Step | Add these files | Section that shows them | Check |
| --- | --- | --- | --- |
| 1. Package | `package.json`, `tsconfig.json` | this section | `npm install` ends without an error. |
| 2. Block contract | `src/html.ts`, `src/block.ts`, `src/render.ts` | [The block contract](#the-block-contract), [Render a snapshot](#render-a-snapshot) | `npx tsc -p tsconfig.json` prints nothing. |
| 3. Published page | `src/server-page.ts`, `scripts/check-page.ts` | [Render a snapshot](#render-a-snapshot) | The script prints status 200 and the page markup. |
| 4. Render cases | `src/morph.ts`, `test/fixture-blocks.ts`, `test/adapter-under-test.ts`, `test/conformance.test.ts` (first form) | [Edit mode](#edit-mode-on-the-edit-session), [The conformance suite](#the-conformance-suite) | `8 failed`, `26 passed`, `4 skipped` |
| 5. Session cases | `src/edit-view.ts`, `test/edit-connect.ts`, `test/conformance.test.ts` (second form) | [Edit mode](#edit-mode-on-the-edit-session), [The conformance suite](#the-conformance-suite) | `37 passed`, `1 skipped` |
| 6. Hydration | `test/hydrate.ts`, `test/conformance.test.ts` (final form) | [Hydration](#hydration), [The conformance suite](#the-conformance-suite) | `39 passed` |
| 7. Edit page | `src/edit-page.ts`, `edit.html` | [Edit mode](#edit-mode-on-the-edit-session) | The page shows in the admin and a click selects a block. |

The test command of steps 4 to 6 is:

```bash
npx vitest run --maxWorkers=1
```

The 8 failures of step 4 are the cases that need an edit session: `entry-properties-session`, `handshake`, `inline-editing`, `pointer-forwarding`, `pointer-drag-forwarding`, `pointer-contextmenu`, `pointer-contextmenu-area`, and `key-forwarding`. Each fails with `No "vitrant.handshake.offer" message arrived within 2000ms.` The case `inline-shared-text` also needs an edit session. The suite skips it in step 4, because the adapter lists no capability yet.

File `package.json`. A gap, a comment that starts with `...`, stands for lines that you do not copy. The first one stands for the name and the version of your package, and the second one for the `dependencies` and `devDependencies` that the `npm install` commands above add:

```json file=package.json
{
// ... the name and the version of your package
  "type": "module",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "default": "./dist/index.js"
    },
    "./server": {
      "types": "./dist/server.d.ts",
      "default": "./dist/server.js"
    }
  },
  "files": [
    "dist"
  ],
  "scripts": {
    "build": "tsc -p tsconfig.build.json",
    "test": "vitest run",
    "typecheck": "tsc -p tsconfig.json"
  },
// ... the dependencies and devDependencies of your package
}
```

File `tsconfig.json`:

```json file=tsconfig.json
{
  "compilerOptions": {
    "target": "es2022",
    "module": "nodenext",
    "lib": ["es2023", "dom", "dom.iterable"],
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "allowImportingTsExtensions": true,
    "noEmit": true,
    "skipLibCheck": true,
    "types": ["node"]
  },
  "include": ["src", "test", "scripts"]
}
```

### Render a snapshot

A snapshot is the published JSON of one entry. Its `root` is the list of projected nodes that you draw. Publish already removed hidden blocks and resolved links, assets, and lists.

The node list is the heart of the adapter. `renderNodes()` asks `nodeListDecisionOf()` about each node and follows the answer.

| `decision.action` | When | What you draw |
| --- | --- | --- |
| `omit` | A hidden or imported node outside edit mode. An unknown type or a broken variant outside edit mode. | Nothing. |
| `reference` | A placed variant, a node of type `ref`. | The nodes of its `content` slot. When `decision.annotated` is `true`, put one `div` with the annotation attributes around them. |
| `unresolved-reference` | Edit mode only. The variant cannot be shown. | A placeholder with `unresolvedAttributes()`. |
| `unknown-block` | Edit mode only. The registry has no component for the type. | A placeholder with `unknownBlockAttributes()`, and report it. |
| `block` | All other nodes. | The component of the type. |

File `src/render.ts`:

```ts file=src/render.ts
import {
  annotationAttributes,
  blockErrorAttributes,
  createBlockContext,
  isEditMode,
  nodeListDecisionOf,
  type ProjectedNode,
  REFERENCE_CONTENT_SLOT,
  type RenderEnvironment,
  slotAttributes,
  slotList,
  unknownBlockAttributes,
  unresolvedAttributes,
  unresolvedSentence,
} from '@vitrant/core'
import type { Block, Blocks } from './block.ts'
import { attributes, escapeText } from './html.ts'

export interface RenderOptions {
  readonly blocks: Blocks
  readonly environment: RenderEnvironment
  readonly onBlockError?: (error: unknown, node: ProjectedNode) => void
  readonly onUnknownBlock?: (node: ProjectedNode) => void
}

export function renderNodes(nodes: readonly ProjectedNode[], options: RenderOptions): string {
  return nodes.map((node) => renderNode(node, options)).join('')
}

function renderNode(node: ProjectedNode, options: RenderOptions): string {
  const mode = options.environment.renderMode
  const block = options.blocks.get(node.type)
  const decision = nodeListDecisionOf(node, mode, options.blocks)
  switch (decision.action) {
    case 'omit':
      return ''
    case 'reference': {
      const content = renderNodes(slotList(node.slots, REFERENCE_CONTENT_SLOT), options)
      return decision.annotated ? `<div${attributes(annotationAttributes(node, mode))}>${content}</div>` : content
    }
    case 'unresolved-reference':
      return `<div${attributes(unresolvedAttributes(node, mode))}>${escapeText(unresolvedSentence(decision.reason))}</div>`
    case 'unknown-block':
      options.onUnknownBlock?.(node)
      return `<div${attributes(unknownBlockAttributes(node, mode))}>Unknown block type "${escapeText(decision.type)}"</div>`
    case 'block':
      return block === undefined ? '' : renderBlock(node, block, options)
  }
}

function renderBlock(node: ProjectedNode, block: Block, options: RenderOptions): string {
  const mode = options.environment.renderMode
  try {
    return block({
      node,
      context: createBlockContext(node, options.environment),
      environment: options.environment,
      annotate: (field) => attributes(annotationAttributes(node, mode, field)),
      annotateSlot: (slot) => attributes(slotAttributes(node, mode, slot)),
      slot: (name) => renderNodes(slotList(node.slots, name), options),
    })
  } catch (error) {
    options.onBlockError?.(error, node)
    if (!isEditMode(options.environment)) {
      return ''
    }
    return `<div${attributes(blockErrorAttributes(node, mode, error))}>Block "${escapeText(node.type)}" failed to render.</div>`
  }
}
```

The server page reads the resolution of an address from a content source and draws the snapshot. `createApiContentSource()` reads the published content of the Vitrant API. It needs no token. The other sources and all resolution kinds are in [core/delivery/sources.md](core/delivery/sources.md#content-sources).

File `src/server-page.ts`:

```ts file=src/server-page.ts
import {
  assetBaseUrlOf,
  createApiContentSource,
  DEFAULT_API_URL,
  DEFAULT_ASSET_BASE_URL,
  type EntrySnapshot,
  type ImageWidthPolicy,
  isSourceUnavailable,
  nonEmpty,
  type RenderEnvironment,
  type RenderMode,
  ROOT_PATH,
} from '@vitrant/core'
import type { Blocks } from './block.ts'
import { renderNodes } from './render.ts'

export interface PageOptions {
  readonly blocks: Blocks
  readonly assetBaseUrl?: string
  readonly imageWidths?: ImageWidthPolicy
  readonly renderMode?: RenderMode
  readonly experiments?: Readonly<Record<string, string>>
}

export function snapshotEnvironment(snapshot: EntrySnapshot, options: PageOptions): RenderEnvironment {
  return {
    siteId: snapshot.siteId,
    locale: snapshot.locale,
    route: snapshot.path ?? ROOT_PATH,
    renderMode: options.renderMode ?? 'production',
    experiments: options.experiments,
    links: snapshot.links,
    assets: snapshot.assets,
    headings: snapshot.headings,
    properties: snapshot.properties,
    assetBaseUrl: options.assetBaseUrl ?? DEFAULT_ASSET_BASE_URL,
    imageWidths: options.imageWidths,
  }
}

export function renderSnapshot(snapshot: EntrySnapshot, options: PageOptions): string {
  return renderNodes(snapshot.root, {
    blocks: options.blocks,
    environment: snapshotEnvironment(snapshot, options),
    onBlockError: (error, node) => console.error(`Block "${node.type}" failed to render.`, error),
  })
}

export interface PageAnswer {
  readonly status: number
  readonly html?: string
  readonly location?: string
  readonly retryAfter?: number
}

const apiUrl = nonEmpty(process.env['VITRANT_API_URL']) ?? DEFAULT_API_URL
const source = createApiContentSource({ baseUrl: apiUrl, siteId: process.env['VITRANT_SITE_ID'] ?? '' })

export async function answerPage(path: string, locale: string, options: PageOptions): Promise<PageAnswer> {
  const page = { ...options, assetBaseUrl: options.assetBaseUrl ?? assetBaseUrlOf({}, apiUrl, process.env) }
  const resolution = await source.resolve(path, locale).catch((error: unknown) => {
    if (isSourceUnavailable(error)) {
      return undefined
    }
    throw error
  })
  if (resolution === undefined) {
    return { status: 503, retryAfter: 5 }
  }
  if (resolution.kind === 'redirect') {
    return { status: resolution.status, location: resolution.to }
  }
  if (resolution.kind === 'site-not-found') {
    console.error(resolution.message)
    return { status: 503 }
  }
  if (resolution.kind === 'page') {
    return { status: 200, html: renderSnapshot(resolution.snapshot, page) }
  }
  if (resolution.kind === 'not-found' && resolution.snapshot !== undefined) {
    return { status: 404, html: renderSnapshot(resolution.snapshot, page) }
  }
  return { status: 404 }
}
```

`snapshotEnvironment()` fills the render environment from the snapshot. The environment is the one input of all blocks.

| Key of `RenderEnvironment` | Type | Default | Effect |
| --- | --- | --- | --- |
| `siteId` | `SiteId` | required | `context.siteId` |
| `locale` | `string` | required | `context.locale` |
| `route` | `string` | required | `context.route`. A menu has no path, so give `/`. |
| `renderMode` | `'production' \| 'preview' \| 'edit'` | required | Controls placeholders and annotations. |
| `links` | `Record<entryId, path>` | required | Resolves internal links. A missing entry gives no link. |
| `assetBaseUrl` | `string` | required | The start of every image and file address. `DEFAULT_ASSET_BASE_URL` is `/assets`. |
| `assets` | `Record<assetId, AssetResolution>` | none | Version, signature, size, alt text, and placeholder of each asset. |
| `assetToken` | `string` | none | Signs assets of a draft in edit mode. |
| `headings` | `SnapshotHeading[]` | empty list | `context.headings` |
| `properties` | `object` | empty object | `context.entry.properties` |
| `experiments` | `Record<string, string>` | empty object | `context.experiments` |
| `imageWidths` | `ImageWidthPolicy` | none | Keeps image widths inside the list that the API accepts. |

The browser must reach the addresses below `assetBaseUrl`. `assetBaseUrlOf({}, apiUrl, env)` from `@vitrant/core` gives the base that the integrations use. A base on your own origin needs a route that serves the files. See [core/integration.md](core/integration.md#file-routes-and-the-file-base).

The environment variables of this sample are:

| Name | Required | Default | Effect | Example | Browser-safe |
| --- | --- | --- | --- | --- | --- |
| `VITRANT_API_URL` | in production | `http://127.0.0.1:4400` | The address of the Vitrant API. | `https://vitrant.example.com` | yes |
| `VITRANT_SITE_ID` | yes | none | The site to read. | `demo` | yes |
| `VITRANT_ASSET_BASE_URL` | when the browser cannot reach the API address | `<API address>/assets` | The start of image and file addresses. | `https://vitrant.example.com/assets` | yes |

The full list of variables is in [core/delivery/production.md](core/delivery/production.md#environment-variables-and-runtime-options).

File `scripts/check-page.ts`:

```ts file=scripts/check-page.ts
import { defineBlocks } from '../src/block.ts'
import { escapeText } from '../src/html.ts'
import { answerPage } from '../src/server-page.ts'

const blocks = defineBlocks({ hero: ({ node }) => `<h1>${escapeText(node.props['headline'])}</h1>` })

const [path = '/', locale] = process.argv.slice(2)
if (locale === undefined) {
  throw new Error('Give a path and a language of the site, such as: / de')
}

console.log(await answerPage(path, locale, { blocks }))
```

Run it with a published home page:

```bash
VITRANT_API_URL=http://localhost:4400 VITRANT_SITE_ID=demo node scripts/check-page.ts / en
```

`en` is an example. Pass a language of your site. `source.describeSite()` lists them, with the default language.

The output is `{ status: 200, html: '...' }`. A `status: 404` without `html` means that the path is not published. A `status: 503` without `retryAfter` means that the API does not know the site id, and the log line says where to fix it. A `status: 503` with `retryAfter: 5` means that the API did not answer. Send it with the header `Retry-After: 5` and `Cache-Control: no-store`.

The sample keeps one content source for the process. A read of the API source waits 2.5 seconds for an answer. Set `readDeadlineMs` of `createApiContentSource()` for another deadline, and a longer one for a build. After a refused connection or an unknown host, the source fails every read at once for 1 second. A source made for each request loses that pause. In your server, run each request in `runInReadScope(() => answerPage(path, locale, options), request)` of `@vitrant/core/server`, with the request object of your server as `request`. A read without an answer then fails the other reads of that request at once, and the requests of other visitors go on. [core/delivery/production.md](core/delivery/production.md#behaviour-when-vitrant-is-down) tells the whole behaviour.

Handle these cases:

| Case | Result of the sample |
| --- | --- |
| Empty page, `root: []` | An empty string. Draw your page frame around it. |
| `redirect` | The status and the target of Vitrant. Send both. |
| `not-found` with a snapshot | Draw the 404 entry of the editor with status 404. |
| `not-found` without a snapshot | Draw your own 404 page, with a way on: a link to the home page, and to the search results page when the site has search. See [core/editing.md](core/editing.md#look-and-layout). |
| `file` | The sample answers 404. Answer file routes as [core/integration.md](core/integration.md#file-routes-and-the-file-base) tells. |
| A second language | Pass its tag as `locale`. The snapshot carries the links of that language. |
| A country | Pass the tag of language and country, such as `de-at`, as `locale`. |
| A second site | Pass its id in `siteId`. Never share a content source between sites. |

### The block contract

A block receives one projected node and one block context. The context is the same in every framework.

| Key of the context | Type | Meaning |
| --- | --- | --- |
| `siteId`, `locale`, `route` | `string` | The site, the language tag, and the path. |
| `renderMode` | `'production' \| 'preview' \| 'edit'` | Which render this is. `isEditMode(context)` tests for `edit`. |
| `nodeId` | `NodeId` | The `sourceNodeId` of the node. One variant placed twice has one `nodeId`. |
| `occurrenceId` | `OccurrenceId` | Unique on the page. Use it as list key. |
| `headings` | `SnapshotHeading[]` | The headings of the page, in order. |
| `entry.properties` | `object` | The template values of the entry. Read only. |
| `experiments` | `Record<string, string>` | The experiment parts of this render. |
| `assetUrl(ref, { width?, format? })` | `string` | The address of an image or a file. |
| `resolveLink(ref)` | `{ href, external, rel? } \| undefined` | The address of a link value. |

Build it with `createBlockContext(node, environment)` from `@vitrant/core`. Its keys are getters on the environment, so a context follows a changed environment. Never copy the context into a plain object when your framework keeps components alive.

To set the anchor of a heading block, find the heading of the occurrence: `context.headings.find((heading) => heading.occurrenceId === context.occurrenceId)?.anchor`. Write it as the `id` of the heading element.

The sample adapter adds four helpers to the node and the context:

| Prop | Type | Meaning |
| --- | --- | --- |
| `environment` | `RenderEnvironment` | For the image helper, which needs the asset tables. |
| `annotate(field?)` | `string` | The annotation attributes of the block, or of one field. Empty outside edit mode. |
| `annotateSlot(slot)` | `string` | The annotation attributes of a slot element. Empty outside edit mode. |
| `slot(name)` | `string` | The markup of the child nodes of a slot. |

File `src/html.ts`:

```ts file=src/html.ts
export function escapeText(value: unknown): string {
  return String(value ?? '')
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
}

export function attributes(pairs: Readonly<Record<string, string | undefined>>): string {
  return Object.entries(pairs)
    .filter((pair): pair is [string, string] => pair[1] !== undefined)
    .map(([name, value]) => ` ${name}="${escapeText(value).replace(/"/g, '&quot;')}"`)
    .join('')
}
```

File `src/block.ts`:

```ts file=src/block.ts
import { type BlockContext, type BlockRegistry, createBlockRegistry, type ProjectedNode, type RenderEnvironment } from '@vitrant/core'

export interface BlockProps {
  readonly node: ProjectedNode
  readonly context: BlockContext
  readonly environment: RenderEnvironment
  readonly annotate: (field?: string) => string
  readonly annotateSlot: (slot: string) => string
  readonly slot: (name: string) => string
}

export type Block = (props: BlockProps) => string

export type Blocks = BlockRegistry<Block>

export function defineBlocks(blocks: Readonly<Record<string, Block>>): Blocks {
  return createBlockRegistry(blocks)
}
```

Obey these rules in every block:

- Always render with every field missing, because a draft can be incomplete.
- Always render one root element in edit mode, because the admin selects that element.
- Never keep data of one render in a module variable, because a server renders many pages at once.
- Never change `node.props`, because the same object can appear twice on one page.

A component framework gives these four helpers as functions, directives, or components. Spread the attribute object of `annotationAttributes()` onto the element. Give the slot helper a way to choose the tag of the wrapper, because a list needs `ul` and a table row needs `tr`.

### The block registry

A registry maps block types to components.

| Function | Signature | Behavior |
| --- | --- | --- |
| `createBlockRegistry` | `<T>(components: Record<string, T>) => BlockRegistry<T>` | Uses own keys only, so a type such as `constructor` is unknown. |
| `mergeBlockRegistries` | `<T>(...registries: BlockRegistry<T>[]) => BlockRegistry<T>` | A type in a later registry wins. |

A `BlockRegistry<T>` has `get(type)`, which returns `T | undefined`, `has(type)`, and `types()`.

File `src/campaign-blocks.ts` lets a later registry win:

```ts file=src/campaign-blocks.ts
import { mergeBlockRegistries } from '@vitrant/core'
import { defineBlocks } from './block.ts'
import { contentBlocks } from './content-blocks.ts'

const campaign = defineBlocks({ hero: ({ annotate }) => `<header data-campaign${annotate()}></header>` })

export const registry = mergeBlockRegistries(contentBlocks, campaign)
```

Never register a component for the type `ref`, because the node list draws placed variants. The registry keys must equal the `type` values of the block schemas. [Build the integration](#build-the-integration) shows how to write the registry from the schema files.

### Slots

A slot is a named list of child nodes in `node.slots`. Read it with `slotList(node.slots, name)` from `@vitrant/core`. It returns an empty list for a missing slot. Draw the list with your node list, so child blocks get the same decisions as root blocks.

| Case | Production and preview | Edit mode |
| --- | --- | --- |
| Slot with blocks | The blocks, in the order of the list. | The blocks inside an element with the slot annotation. |
| Empty or missing slot | Your choice. Leave the wrapper out when it has no style. | Always an element with the slot annotation, so the editor can add a block. |

The slot element must directly hold the child blocks. It can be the own container element of the block, such as a `ul`, or one extra wrapper that you add in edit mode only.

### Error isolation and unknown blocks

One broken block must not stop the page. Catch the error of each block on its own.

| Case | Production and preview | Edit mode | Report to the admin |
| --- | --- | --- | --- |
| A block throws | Nothing | `<div>` with `blockErrorAttributes()` and the text `Block "<type>" failed to render.` | `session.reportError(blockFailure(error, node))` |
| Unknown type | Nothing | `<div>` with `unknownBlockAttributes()` and the text `Unknown block type "<type>"` | `session.reportUnknownBlocks(type, [occurrenceId])` |
| Broken variant | Nothing | `<div>` with `unresolvedAttributes()` and the text of `unresolvedSentence(reason)` | none |

The reason of a broken variant is `missing-entry`, `cycle`, or `chain-too-long`. The attribute keeps the reason. The editor reads the [sentence of the reason](core/editing.md#what-differs-from-the-production-render), which says what to do.

`blockErrorAttributes()`, `unknownBlockAttributes()`, and `unresolvedAttributes()` add their marker in every render mode. Call them in edit mode only. The sample reaches the last two only in edit mode, because `nodeListDecisionOf()` answers `omit` otherwise. It tests the mode itself for the error case.

- Always log a block error on the server, because the visitor sees nothing.
- Always report each failure one time, not on every render.
- Never write the error message into a production page, because it can hold private data.

In a component framework, use its error boundary around each block. An error boundary often works in the browser only. Test the server render with a throwing block, which the case `error-isolation` does.

### Render helpers

Vitrant gives you plain objects for the values that need rules. Your adapter turns them into the elements of your framework. Behavior of each value is in [core/delivery/rendering.md](core/delivery/rendering.md#rendering-helpers).

| Value | Helper | Returns | When there is nothing |
| --- | --- | --- | --- |
| Link | `context.resolveLink(ref)` | `{ href, external, rel? }` | `undefined`. Draw no link. |
| Asset address | `context.assetUrl(ref, options)` | `string` | Always a string. Test the value of the field first. |
| Image | `vitrantImageOf(environment, ref, options, blockType)` | `{ attributes, placeholder?, focal? }` | `undefined`. Draw no image. |
| Rich text | `richTextPlanOf(value)` | a tree of items | `[]` |
| Table | `tablePlanOf(value)` | `{ caption?, header, rows }` | `undefined` |
| Text | `hasText(value)` | `true` for a string with content | `false` |
| Embed | `resolveEmbed()` then `embedOf()` | state and frame | state `unknown` |
| Form | `readFormValues()`, `submitVitrantForm()` | values, result with `message?` or `refusal?` | a result with `ok: false` |
| Field of a form | `formInputOf(node, key)`, `formInputAttributes()` | the value, the attributes | `undefined`. Draw nothing for a visitor. |

#### Rich text

`richTextPlanOf()` takes a rich text document or a string. A string becomes paragraphs. It joins adjacent text runs, so server and client make the same text nodes. It keeps a link only when the address is safe.

| Item | Keys | Draw |
| --- | --- | --- |
| text | `kind: 'text'`, `key`, `text` | The escaped text. |
| block | `kind: 'node'`, `key`, `type`, `children` | `paragraph`, `bulletList`, `orderedList`, `listItem`, `blockquote`, `hardBreak` |
| heading | `kind: 'node'`, `type: 'heading'`, `level` from 1 to 6, `children` | A heading of that level. The default level is 2. |
| mark | `kind: 'mark'`, `key`, `type`, `children` | `bold`, `italic`, `underline`, `strike`, `code` |
| link | `kind: 'mark'`, `type: 'link'`, `href`, `children` | A link with that `href`. |

File `src/rich-text.ts`:

```ts file=src/rich-text.ts
import { type RichTextPlan, type RichTextPlanItem, richTextPlanOf } from '@vitrant/core'
import { attributes, escapeText } from './html.ts'

const NODE_TAGS = { paragraph: 'p', bulletList: 'ul', orderedList: 'ol', listItem: 'li', blockquote: 'blockquote' } as const
const MARK_TAGS = { bold: 'strong', italic: 'em', underline: 'u', strike: 's', code: 'code' } as const

export function richTextHtml(value: unknown): string {
  return planHtml(richTextPlanOf(value))
}

export function planHtml(plan: RichTextPlan): string {
  return plan.map(itemHtml).join('')
}

function itemHtml(item: RichTextPlanItem): string {
  if (item.kind === 'text') {
    return escapeText(item.text)
  }
  const children = planHtml(item.children)
  if (item.kind === 'mark') {
    return item.type === 'link'
      ? `<a${attributes({ href: item.href })}>${children}</a>`
      : `<${MARK_TAGS[item.type]}>${children}</${MARK_TAGS[item.type]}>`
  }
  if (item.type === 'hardBreak') {
    return '<br>'
  }
  const tag = item.type === 'heading' ? `h${item.level}` : NODE_TAGS[item.type]
  return `<${tag}>${children}</${tag}>`
}
```

#### Images, tables, embeds, and forms

| Option of `vitrantImageOf` | Type | Default | Effect |
| --- | --- | --- | --- |
| `widths` | `number[]` | the widths of the block, then the default list | The candidates of `srcset`. |
| `sizes` | `string` | `100vw` | The `sizes` attribute. |
| `format` | `AssetFormat` | none | Asks the asset service for one format. |
| `alt` | `string` | the alt text of the reference, then of the library, then empty | The `alt` attribute. |
| `loading` | `'lazy' \| 'eager'` | `lazy` | Use `eager` for the first image of a page. |

`attributes` holds `src`, `srcset`, `sizes`, `alt`, `width?`, `height?`, `loading`, and `decoding`. `width` and `height` are present when publish knows the size. `focal` is `{ x, y }` from 0 to 1. Use it as the object position in CSS.

A table plan has `header` cells with `key`, `column`, `align`, `scope`, and `label`. Each row has `cells` with `key`, `column`, `align`, and `content`, which is a rich text plan.

An embed has three states. `unknown` means that no provider accepts the address. `consent` means that the visitor must agree first, so draw a button and no frame. `granted` has the `frame` attributes. A server render must pass `false` as the grant, so no third party loads before the visitor agrees.

A form block posts to a route of your frontend, and that route relays the body to the API. The `form` value of the payload is the `occurrenceId` of the form block. The `site` and `locale` values are those of the page. `path` is the content path of the page, `snapshot.path`, never the address of the request: on a page in a second language the address answers 404 `form-not-found`. Send `startedAt`, the time at which the form appeared, and move the focus to the first field with an issue. A form in a menu also sends `menu`. Post to the forms route below your base path. A form field without a name draws nothing outside edit mode, and a notice in edit mode. See [core/delivery/forms.md](core/delivery/forms.md#forms).

A field block has one field of the type `form-input`. Read it with `formInputOf(node, key)`. The function returns the value, or `undefined` when the stored value is not complete, or when an earlier field of the form has the same name. Draw nothing for a visitor then, and a notice in edit mode. Otherwise the value has `input` (`text`, `email`, `tel`, `textarea`, `select`, `checkbox`, or `radio`), `name`, `label`, `required`, and, when set, `help`, `placeholder`, `autocomplete`, and `choices`. The label of a checkbox is rich text: draw it with the plan of `richTextPlanOf(value)`. All other labels are strings. `formInputAttributes(input, id, invalid)` gives `id`, `name`, `required`, `type`, `autocomplete`, `aria-invalid`, and `aria-describedby`. It adds no class and no style. It gives no `type` for `select` and `textarea`, and no `value` for a radio input. `formInputProblems(value)` lists what is wrong with a stored value, and the `setting` of each problem when there is one.

| `input` | Draw |
| --- | --- |
| `text`, `email`, `tel` | An `input` with the attributes |
| `textarea` | A `textarea` |
| `select` | A `select` with a first empty `option` and one `option` for each of `choices` |
| `checkbox` | An `input type="checkbox"` inside a `label` that holds the rich text of `label` |
| `radio` | A `fieldset` with a `legend` of `label`, and one `input type="radio"` with `name`, `value`, and a `label` for each of `choices` |

Read the fields of a published form in the order of the page with `formDefinitionOf(node)`. A form can hold layout blocks, such as a row with slots of its own. Draw them as any other block. Set `novalidate` on the `form` element, so the browser shows no bubbles of its own. Show the message of the whole form only when the refusal has no `issues`. For an issue with a field, show only the message at the field. The theme library uses a linked error summary instead. The summary lists every issue, and each issue links to its field. The issue also shows at its field.

These blocks use all the helpers. They assume block types `hero`, `prose`, `data-table`, `embed`, and `form`.

File `src/content-blocks.ts`:

```ts file=src/content-blocks.ts
import {
  createEmbedProviderRegistry,
  embedOf,
  FORM_FIELDS_SLOT,
  hasText,
  type LinkRef,
  resolveEmbed,
  slotList,
  tablePlanOf,
  vitrantImageOf,
} from '@vitrant/core'
import { type Blocks, defineBlocks } from './block.ts'
import { attributes, escapeText } from './html.ts'
import { planHtml, richTextHtml } from './rich-text.ts'

const providers = createEmbedProviderRegistry()

export const contentBlocks: Blocks = defineBlocks({
  hero: ({ node, context, environment, annotate }) => {
    const { headline, button, buttonLabel, image } = node.props
    const anchor = context.headings.find((heading) => heading.occurrenceId === context.occurrenceId)?.anchor
    const link = button === undefined ? undefined : context.resolveLink(button as LinkRef)
    const picture = vitrantImageOf(environment, image, { sizes: '(min-width: 64rem) 50vw, 100vw' }, node.type)
    const media =
      picture === undefined
        ? ''
        : `<img${attributes(Object.fromEntries(Object.entries(picture.attributes).map(([name, value]) => [name, String(value)])))}${annotate('image')}>`
    const action =
      link === undefined || !hasText(buttonLabel)
        ? ''
        : `<a${attributes({ href: link.href, rel: link.rel?.join(' ') })}>${escapeText(buttonLabel)}</a>`
    return `<header${annotate()}><h1${attributes({ id: anchor })}${annotate('headline')}>${escapeText(headline)}</h1>${action}${media}</header>`
  },
  prose: ({ node, annotate }) => `<div${annotate()}>${richTextHtml(node.props['body'])}</div>`,
  'data-table': ({ node, annotate }) => {
    const table = tablePlanOf(node.props['table'])
    if (table === undefined) {
      return `<div${annotate()}></div>`
    }
    const caption = table.caption === undefined ? '' : `<figcaption>${escapeText(table.caption)}</figcaption>`
    const head = table.header
      .map((cell) => `<th${attributes({ scope: cell.scope, 'data-align': cell.align })}>${escapeText(cell.label)}</th>`)
      .join('')
    const rows = table.rows
      .map((row) => {
        const cells = row.cells.map((cell) => `<td${attributes({ 'data-align': cell.align })}>${planHtml(cell.content)}</td>`).join('')
        return `<tr>${cells}</tr>`
      })
      .join('')
    const body = `<table><thead><tr>${head}</tr></thead><tbody>${rows}</tbody></table>`
    return `<figure${annotate()}>${caption}<div class="table-scroll" tabindex="0">${body}</div></figure>`
  },
  embed: ({ node, annotate }) => {
    const url = node.props['url']
    const target = typeof url === 'string' ? resolveEmbed(providers, url) : undefined
    const embed = embedOf(target, false, {}, async () => {})
    if (embed.state === 'unknown') {
      return `<div${annotate()}></div>`
    }
    if (embed.frame === undefined) {
      return `<div${annotate()}><button type="button"${attributes({ 'data-embed': String(url) })}>Load ${escapeText(embed.label)}</button></div>`
    }
    const { src, title, loading, allow, referrerpolicy, sandbox } = embed.frame
    return `<div${annotate()}><iframe${attributes({ src, title, loading, allow, referrerpolicy, sandbox, allowfullscreen: '' })}></iframe></div>`
  },
  form: ({ node, annotate, annotateSlot, slot }) => {
    const fields = slotList(node.slots, FORM_FIELDS_SLOT).length === 0 ? '' : slot(FORM_FIELDS_SLOT)
    const honeypot = '<input type="text" name="website" tabindex="-1" autocomplete="off" aria-hidden="true" hidden>'
    return `<form${annotate()}${attributes({ 'data-form': node.occurrenceId, novalidate: '' })}><div${annotateSlot(FORM_FIELDS_SLOT)}>${fields}</div>${honeypot}<button type="submit">Send</button><p role="status"></p></form>`
  },
})
```

The markup above is complete without script. This client file adds the form submission and the embed consent. Call both functions after the page loads.

File `src/client.ts`:

```ts file=src/client.ts
import { createEmbedProviderRegistry, createSessionConsent, embedOf, readFormValues, resolveEmbed, submitVitrantForm } from '@vitrant/core'

export interface PageFacts {
  readonly siteId: string
  readonly locale: string
  readonly path: string
}

const providers = createEmbedProviderRegistry()
const consent = createSessionConsent()

export function startForms(page: PageFacts): void {
  const startedAt = Date.now()
  for (const form of document.querySelectorAll<HTMLFormElement>('form[data-form]')) {
    form.addEventListener('submit', async (event) => {
      event.preventDefault()
      const status = form.querySelector('[role="status"]') as HTMLElement
      const result = await submitVitrantForm('/_vitrant/forms', {
        site: page.siteId,
        locale: page.locale,
        path: page.path,
        form: form.dataset['form'] ?? '',
        values: readFormValues(form),
        startedAt,
      })
      status.textContent = result.ok
        ? (result.message ?? 'Thank you.')
        : [result.refusal ?? result.message, ...result.issues.map((issue) => issue.message)].join(' ')
      const first = result.ok ? undefined : result.issues[0]
      const field = first === undefined ? null : form.elements.namedItem(first.field)
      if (field instanceof HTMLElement) {
        field.focus()
      }
    })
  }
}

export function startEmbeds(): void {
  for (const button of document.querySelectorAll<HTMLButtonElement>('button[data-embed]')) {
    const target = resolveEmbed(providers, button.dataset['embed'] ?? '')
    if (target === undefined) {
      continue
    }
    const show = (): void => {
      const embed = embedOf(target, consent.granted(target.provider), {}, async () => {})
      if (embed.frame === undefined || !button.isConnected) {
        return
      }
      const frame = document.createElement('iframe')
      for (const [name, value] of Object.entries(embed.frame)) {
        frame.setAttribute(name, value === true ? '' : String(value))
      }
      button.replaceWith(frame)
    }
    button.addEventListener('click', () => void consent.request(target.provider))
    consent.subscribe(show)
    show()
  }
}
```

The words of these two files, such as `Send`, `Load`, and `Thank you.`, are English examples. The status line also shows the `message` of Vitrant, which exists in English and German only for a field, and in English only for the whole form. Write your own words per `code`, in each language of the site. See [core/delivery/languages-countries.md](core/delivery/languages-countries.md#the-words-your-own-code-writes) and [core/delivery/forms.md](core/delivery/forms.md#send-it).

The route `/_vitrant/forms` of `client.ts` is a route of your server. See [core/integration.md](core/integration.md#the-routes-of-an-integration).

To verify the helpers, render a page that has a rich text link with the address `javascript:alert(1)`. The page must show the text without a link.

### Header and footer

Read this when you decide what your adapter offers for the header and the footer of a site. The parts and the rules of both are in [core/content-model.md](core/content-model.md#header-and-footer). Your adapter draws no markup for them. It gives the project three things.

| The adapter offers | How |
| --- | --- |
| A menu read by key for one language | A function that returns `source.menus(locale)`, the `MenuTable` of that language, and `{}` when the read fails. A missing key gives `undefined`, and the project draws nothing. See [core/content-model.md](core/content-model.md#menus). |
| A way to draw a menu snapshot | Draw `menus[key]` with `renderSnapshot()` of [Render a snapshot](#render-a-snapshot), so the node list draws `menus[key].root` and the links of the menu resolve through its own snapshot. Draw nothing for an empty menu. |
| The edit region of a menu | The edit frame gets `kind`, `template`, and `properties`. For a menu entry, draw the draft tree in the header or the footer, and draw the published menus in the other regions. See [core/editing.md](core/editing.md#the-edit-frame). |

- Never read a menu by position or by name. A key is the only stable address, and the project learns the keys from the menus of the site.
- Never throw when a menu read fails. The page draws without the menu.
- Keep the `header` and the `footer` element of the project outside the blocks. The edit session finds them for the right-click menu, and your adapter writes no code for it.

To verify, publish a menu with a key, read it with your function, and draw it in the header. Then edit the same menu in the admin, and check that the canvas shows the draft in the header.

### Edit mode on the edit session

In edit mode the admin frames your edit page. The page and the admin talk with messages. `createEditSession()` from `@vitrant/core` does the whole page side: handshake, tree store, rectangles, pointer, keys, paste, inline editing, carets, and scrolling.

Your adapter does four things with it:

1. Subscribe to the tree with `session.subscribe()`.
2. Render the tree with `renderMode: 'edit'`.
3. Call `session.reportRendered()` after the DOM changed.
4. Report failed and unknown blocks.

The order of step 3 matters. `reportRendered()` acknowledges the tree and measures the elements. A call before the DOM changed reports old rectangles, and the admin draws its outlines in the wrong place. In a framework that updates the DOM later, call it from the callback that runs after the update.

`session.subscribe()` does not call the listener at once. It calls it for each new tree.

Take these values from `session.store.state` for each render:

| State key | Goes into the environment as |
| --- | --- |
| `links` | `links` |
| `assets`, `assetToken` | `assets`, `assetToken` |
| `properties` | `properties` |
| `experiments` | `experiments` |

The admin sends no headings. Compute them with `projectedHeadings(roots, manifest)` from `@vitrant/core`. Without a manifest, give an empty list.

The elements of a node must stay the same elements across renders. A component framework does this when you use `occurrenceId` as the key of each list item. The sample writes HTML text, so it needs its own update function. `morph()` changes the live DOM to match the new markup. It keeps elements with the same tag and annotation keys. It does not touch the element that the editor types into. The session writes what other people type into that element, so never replace it and never write its text while `data-vitrant-inline-editing` is on it.

File `src/morph.ts`:

```ts file=src/morph.ts
const INLINE_EDITING = 'data-vitrant-inline-editing'
const KEY_ATTRIBUTES = ['data-vitrant-occurrence', 'data-vitrant-field', 'data-vitrant-slot']

export function morph(root: Element, html: string): void {
  const template = root.ownerDocument.createElement('template')
  template.innerHTML = html
  morphChildren(root, template.content)
}

function keyOf(node: Node): string {
  if (node.nodeType !== 1) {
    return String(node.nodeType)
  }
  const element = node as Element
  return [element.tagName, ...KEY_ATTRIBUTES.map((name) => element.getAttribute(name))].join(' ')
}

function morphChildren(current: Node, next: Node): void {
  const spare: Node[] = [...current.childNodes]
  const wanted: Node[] = [...next.childNodes]
  wanted.forEach((node, index) => {
    const found = spare.findIndex((candidate) => keyOf(candidate) === keyOf(node))
    const kept = found === -1 ? undefined : spare.splice(found, 1)[0]
    const placed = kept ?? node
    if (current.childNodes[index] !== placed) {
      current.insertBefore(placed, current.childNodes[index] ?? null)
    }
    if (kept !== undefined) {
      morphNode(kept, node)
    }
  })
  for (const node of spare) {
    current.removeChild(node)
  }
}

function morphNode(current: Node, next: Node): void {
  if (current.nodeType !== 1) {
    if (current.nodeValue !== next.nodeValue) {
      current.nodeValue = next.nodeValue
    }
    return
  }
  const from = current as Element
  const to = next as Element
  if (from.hasAttribute(INLINE_EDITING)) {
    return
  }
  for (const name of from.getAttributeNames()) {
    if (!to.hasAttribute(name)) {
      from.removeAttribute(name)
    }
  }
  for (const name of to.getAttributeNames()) {
    const value = to.getAttribute(name) ?? ''
    if (from.getAttribute(name) !== value) {
      from.setAttribute(name, value)
    }
  }
  morphChildren(from, to)
}
```

File `src/edit-view.ts`:

```ts file=src/edit-view.ts
import {
  blockFailure,
  DEFAULT_ASSET_BASE_URL,
  type EditSession,
  type ImageWidthPolicy,
  type Manifest,
  type ProjectedNode,
  projectedHeadings,
  type SiteId,
} from '@vitrant/core'
import type { Blocks } from './block.ts'
import { morph } from './morph.ts'
import { renderNodes } from './render.ts'

export interface EditViewOptions {
  readonly session: EditSession
  readonly root: Element
  readonly blocks: Blocks
  readonly siteId: SiteId
  readonly locale: string
  readonly route: string
  readonly assetBaseUrl?: string
  readonly imageWidths?: ImageWidthPolicy | undefined
  readonly manifest?: Manifest
  readonly links?: Readonly<Record<string, string>>
}

export function openEditView(options: EditViewOptions): () => void {
  const { session, root, blocks, siteId, locale, route, manifest } = options
  const reported = new Set<string>()
  const once = (key: string, report: () => void): void => {
    if (!reported.has(key)) {
      reported.add(key)
      report()
    }
  }
  const show = (roots: readonly ProjectedNode[]): void => {
    const state = session.store.state
    const failures: (() => void)[] = []
    const html = renderNodes(roots, {
      blocks,
      environment: {
        siteId,
        locale,
        route: state.path ?? route,
        renderMode: 'edit',
        links: { ...options.links, ...state.links },
        assets: state.assets,
        assetToken: state.assetToken,
        properties: state.properties,
        experiments: state.experiments,
        headings: manifest === undefined ? [] : projectedHeadings(roots, manifest),
        assetBaseUrl: options.assetBaseUrl ?? DEFAULT_ASSET_BASE_URL,
        imageWidths: options.imageWidths,
      },
      onBlockError: (error, node) => {
        const failure = blockFailure(error, node)
        failures.push(() => once(`${node.occurrenceId} ${failure.message}`, () => session.reportError(failure)))
      },
      onUnknownBlock: (node) => {
        failures.push(() => once(node.occurrenceId, () => session.reportUnknownBlocks(node.type, [node.occurrenceId])))
      },
    })
    morph(root, html)
    for (const report of failures) {
      report()
    }
    session.reportRendered()
  }
  return session.subscribe(show)
}
```

While the editor types, the session keeps the old value of that field in the tree that you receive. So your render does not move the caret. Never keep your own copy of the typed text.

The edit page starts the session in the browser. It is a page of your own at the route `/_vitrant/edit`.

File `src/edit-page.ts`:

```ts file=src/edit-page.ts
import {
  asSiteId,
  createEditSession,
  createWindowTransport,
  describeSessionState,
  EDIT_PAGE_STYLES,
  editLocaleOf,
  editPathOf,
  type ImageWidthPolicy,
  type LocaleSite,
  type Manifest,
  parentOriginHint,
} from '@vitrant/core'
import type { Blocks } from './block.ts'
import { openEditView } from './edit-view.ts'

export interface EditPageSettings {
  readonly site: LocaleSite
  readonly siteId: string
  readonly frontendId: string
  readonly deploymentId: string
  readonly adminOrigins: readonly string[]
  readonly assetBaseUrl: string
  readonly blocks: Blocks
  readonly imageWidths?: ImageWidthPolicy | undefined
  readonly manifest: Manifest
}

export function startEditPage(settings: EditPageSettings): () => void {
  const root = document.querySelector('#edit-root') as Element
  const status = document.querySelector('#edit-status') as HTMLElement
  const framed = window.parent !== window
  const styles = document.createElement('style')
  styles.textContent = EDIT_PAGE_STYLES
  document.head.append(styles)
  if (!framed) {
    status.textContent = describeSessionState(undefined, framed)
    return () => styles.remove()
  }
  const query = Object.fromEntries(new URLSearchParams(window.location.search))
  const locale = editLocaleOf(settings.site, query)
  const route = editPathOf(settings.site, query)
  const session = createEditSession({
    transport: createWindowTransport({
      self: window,
      peer: window.parent,
      allowedOrigins: settings.adminOrigins,
      peerOriginHint: parentOriginHint(window),
    }),
    frontendId: settings.frontendId,
    deploymentId: settings.deploymentId,
    route,
    root,
    window,
  })
  const stopStatus = session.onState((state) => {
    status.textContent = describeSessionState(state, framed)
    status.hidden = status.textContent === ''
  })
  const stopView = openEditView({
    session,
    root,
    blocks: settings.blocks,
    siteId: asSiteId(settings.siteId),
    locale,
    route,
    assetBaseUrl: settings.assetBaseUrl,
    manifest: settings.manifest,
    imageWidths: settings.imageWidths,
  })
  return () => {
    stopStatus()
    stopView()
    session.dispose()
    styles.remove()
  }
}
```

File `edit.html`:

```html file=edit.html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="robots" content="noindex">
    <title>Edit</title>
  </head>
  <body>
    <p id="edit-status" role="status"></p>
    <div id="edit-root"></div>
    <script type="module" src="/edit.js"></script>
  </body>
</html>
```

`lang="en"` in this file is an example. Write the default language of the site there, or let your server fill it from `source.describeSite()`.

`/edit.js` is the bundle that your build tool makes from a module that calls `startEditPage()`. Add the styles of the site to this page, so the editor sees the real look.

| Setting of `startEditPage` | Where the value comes from | Browser-safe |
| --- | --- | --- |
| `site` | The languages of the site: `locales`, `defaultLocale`, `localePrefix`, and `localeParameter` and `countries` when the site has them. `source.describeSite()` returns them. | yes |
| `siteId` | `VITRANT_SITE_ID` | yes |
| `frontendId` | The **Frontend id** of the site. It must equal the id of your manifest. | yes |
| `deploymentId` | The deployment id of your manifest. | yes |
| `adminOrigins` | `adminOriginsOf({}, process.env, apiUrl)` on the server. | yes |
| `assetBaseUrl` | The same base as the published pages. | yes |
| `blocks` | Your registry. | yes |
| `manifest` | The manifest of your build. | yes |

The server must send these headers with the edit page. File `src/edit-headers.ts`:

```ts file=src/edit-headers.ts
import { adminOriginsOf, frameAncestorsPolicy } from '@vitrant/core'

export function editPageHeaders(env: Readonly<Record<string, string | undefined>>): Readonly<Record<string, string>> {
  const origins = adminOriginsOf({}, env, env['VITRANT_API_URL'])
  return {
    'content-security-policy': frameAncestorsPolicy(origins),
    'cache-control': 'no-store',
  }
}
```

| Name | Required | Default | Effect | Example | Browser-safe |
| --- | --- | --- | --- | --- | --- |
| `VITRANT_ADMIN_ORIGINS` | in production | local development origins and the API origin | The admin origins, as a comma list. | `https://admin.example.com` | yes |

- Never send `X-Frame-Options` with the edit page, because it stops the canvas.
- Never redirect from the edit page, because the admin then loses the connection.
- Never put the edit page behind a cookie banner or a login wall, because the editor cannot pass it.
- Never load the edit bundle on a production page, because visitors must not pay for it.

To verify the edit page, open its address in the browser without the admin. It shows `This page is the editing surface. Open it from the admin.` Then set the **Frontend URL** of the site and open a page in the admin. The blocks show, a click selects one, and a second click on an inline text lets you type.

### Long tables in edit mode

A table has no maximum. In the editor, a table with more than 200 rows can arrive in parts: the page shows the first rows, is ready, and then draws the rest in steps. `growingRows()` from `@vitrant/core` decides which rows show and when. It also sets the column widths, keeps the page at its place, and tells the admin how far the page is. Without it, your table is drawn in one piece, which is correct but slow for thousands of rows.

1. Make one `growingRows({ table, draw })` for each table, on the edit page, after the session is connected. The first tree arrives after that, so make it with the first drawing. It returns `undefined` on every other page. Then draw the table as you do today.
2. In each drawing, call `update(rows)` and draw one `<tbody>` for each part, with `part.key` as its key. Draw `part.templatesBefore` empty `template` elements before the rows and `part.templatesAfter` after them. They keep `tr:nth-child(even)` and `:last-child` of your styles right.
3. Draw the rows of a part again only when `part.rows` is another array. One added row changes the templates of many parts, and the rows of one.
4. Call `drawn()` after each drawing and before the browser paints. Then call `session.reportRendered()`.
5. Call `dispose()` when the table leaves the page.

`draw` must draw the table again and return after the DOM changed, or return a promise that resolves then. In a framework that updates the DOM later, use the function that does it at once. For one drawing the list can hold a part with the key `widest`. Draw it as every other part. It is measured and gone before the browser paints.

File `src/long-table.ts`:

```ts file=src/long-table.ts
import { growingRows, type RowPart, type TableRow } from '@vitrant/core'

export interface LongTable {
  readonly show: (rows: readonly TableRow[]) => void
  readonly leave: () => void
}

interface DrawnPart {
  readonly body: HTMLTableSectionElement
  readonly part: RowPart
}

export function longTable(table: HTMLTableElement, drawRow: (row: TableRow) => HTMLTableRowElement): LongTable {
  const drawn = new Map<string, DrawnPart>()
  let rows: readonly TableRow[] = []
  const draw = (): void => {
    const parts: readonly RowPart[] = growing?.update(rows) ?? [{ key: 'rows', rows, templatesBefore: 0, templatesAfter: 0 }]
    const keys = new Set(parts.map((part) => part.key))
    for (const [key, { body }] of drawn) {
      if (!keys.has(key)) {
        body.remove()
        drawn.delete(key)
      }
    }
    let before: Element | null = table.tHead
    for (const part of parts) {
      const known = drawn.get(part.key)
      const body = known?.body ?? table.ownerDocument.createElement('tbody')
      if (known?.part.rows !== part.rows) {
        body.replaceChildren(...templates(body, part.templatesBefore), ...part.rows.map(drawRow), ...templates(body, part.templatesAfter))
      } else if (known.part.templatesBefore !== part.templatesBefore || known.part.templatesAfter !== part.templatesAfter) {
        for (const template of body.querySelectorAll(':scope > template')) {
          template.remove()
        }
        body.prepend(...templates(body, part.templatesBefore))
        body.append(...templates(body, part.templatesAfter))
      }
      drawn.set(part.key, { body, part })
      if (before === null) {
        table.prepend(body)
      } else if (before.nextElementSibling !== body) {
        before.after(body)
      }
      before = body
    }
    growing?.drawn()
  }
  const growing = growingRows({ table: () => table, draw })
  return {
    show(next) {
      rows = next
      draw()
    },
    leave() {
      growing?.dispose()
    },
  }
}

function templates(body: Element, count: number): readonly Element[] {
  return Array.from({ length: count }, () => body.ownerDocument.createElement('template'))
}
```

Always give a block its whole table, because a block can count the rows. A list that your block draws with its own loop comes in one piece. For thousands of items, use a table or show the items on several pages.

To verify, open a page with a table of 2,000 rows in the admin. The first rows show at once, and the last row shows some seconds later at most. Change a cell while the rows arrive. The change shows at once.

### Annotations in edit mode

An annotation is a `data-vitrant-*` attribute. It tells the admin which element shows which block, field, or slot. Annotations exist in edit mode only. The admin view of them is in [core/editing.md](core/editing.md#annotations).

| Helper | Put the result on | Returns outside edit mode |
| --- | --- | --- |
| `annotationAttributes(node, renderMode)` | The one outermost element of a block. | `{}` |
| `annotationAttributes(node, renderMode, field)` | The element that holds the value of an inline field and nothing else. | `{}` |
| `annotationAttributes(node, renderMode, field)` | The element that shows an image or video field: the `img`, the `picture`, or the `video`. | `{}` |
| `slotAttributes(node, renderMode, slot)` | The element that directly holds the child blocks of a slot. | `{}` |
| `unknownBlockAttributes(node, renderMode)` | The unknown block placeholder. | the marker. Do not call it. |
| `blockErrorAttributes(node, renderMode, error)` | The error placeholder. | the marker. Do not call it. |
| `unresolvedAttributes(node, renderMode)` | The broken variant placeholder. | the marker. Do not call it. |

In edit mode, never put an annotated element inside a `<button>` or a `<summary>`, and never annotate one of them: a typed space presses it and ends the typing. Draw another element with the same style there, see [core/editing.md](core/editing.md#the-element-of-an-inline-field). An empty field element gets `display: inline-block` from the editor, so tell your users the CSS of [Empty fields](core/editing.md#empty-fields).

These are all the attributes. `ANNOTATION_ATTRIBUTES` from `@vitrant/core` holds the names.

| Attribute | Key in `ANNOTATION_ATTRIBUTES` | Element | Value | Who writes it |
| --- | --- | --- | --- | --- |
| `data-vitrant-occurrence` | `occurrence` | block, field, slot, placeholder | `node.occurrenceId` | the helpers |
| `data-vitrant-node` | `node` | block, field, slot, placeholder | `node.sourceNodeId` | the helpers |
| `data-vitrant-field` | `field` | field | the field key | the helpers |
| `data-vitrant-slot` | `slot` | slot | the slot key | the helpers |
| `data-vitrant-editable` | `editable` | block, field, slot of a node with `editable: false` | `false` | the helpers |
| `data-vitrant-hidden` | `hidden` | block of a hidden node | the rule types of `node.hiddenBy`, joined with a space | the helpers |
| `data-vitrant-provisional` | `provisional` | block of a provisional node | empty | the helpers |
| `data-vitrant-unknown-block` | `unknownBlock` | placeholder | the block type | the helpers |
| `data-vitrant-block-error` | `blockError` | placeholder | the error message | the helpers |
| `data-vitrant-unresolved` | `unresolved` | placeholder | `missing-entry`, `cycle`, or `chain-too-long` | the helpers |
| `data-vitrant-inline-editing` | `inlineEditing` | the field element in use | empty | the edit session |
| `data-vitrant-context-complete` | `contextComplete` | the context fixture of the suite | `true` or `false` | your test fixture |
| `data-vitrant-context` | `contextValue` | six elements in the context fixture | one context value | your test fixture |
| `data-vitrant-context-headings` | `contextHeadings` | the context fixture | the number of headings | your test fixture |

The edit session adds three style or layer attributes of its own to the page: `data-vitrant-placeholders`, `data-vitrant-cursor-layer`, and `data-vitrant-cursor`. Do not remove these elements.

In edit mode the markup of a block looks like this:

```html
<section data-vitrant-occurrence="o1" data-vitrant-node="n1">
  <h2 data-vitrant-occurrence="o1" data-vitrant-node="n1" data-vitrant-field="title">Our work</h2>
  <ul data-vitrant-occurrence="o1" data-vitrant-node="n1" data-vitrant-slot="items"></ul>
</section>
```

- Always put only the value inside a field element, because the session reads its whole text.
- Always put the field annotation of an image or video field on the element that shows it, see [Field marks on media](#field-marks-on-media).
- Never add white space around the value in a template that keeps it.
- Never show a fallback text for an empty field in edit mode. `EDIT_PAGE_STYLES` shows the field name in an empty element.
- Always give a multiline field the CSS `white-space: pre-line`.
- Never put a block annotation on an element with `display: contents`, because it has no box.

### Field marks on media

A field annotation is not only for inline text. Put it on the element that shows an image or video field, with the key of the field, so the admin can select the picture and the **Edit photo** dialog can show it in the frame that the page draws it in.

`collectRects()` reports the box of every element that carries a field annotation. When the element is an `img`, a `picture`, or a `video`, the report also holds `media` with the computed `object-fit` and `object-position`, taken from the `img` inside a `picture`. The dialog needs a rect with this field key and a box larger than zero. It waits one second for it. Then it says `The page does not mark this picture. This view cannot show where the picture sits on the page. Ask your developer to mark it.`

- Always annotate the `img`, the `picture`, or the `video`, and never a wrapper around it, because only these three give `object-fit` and `object-position`.
- For a CSS background, annotate the element that paints it. The dialog then assumes `cover` and uses the focal point.
- Write the annotation in edit mode only, as every helper does, so production markup stays clean.
- Annotate only an image field of the block itself, and not the picture of another entry.
- When a block draws a placeholder for an empty image field in edit mode, annotate the placeholder.
- `EDIT_PAGE_STYLES` gives an empty annotated element `display: inline-block`, except an `img` or a `video`, which keep the display of your page.

### The conformance suite

The suite does not check the look. Check your pages as [core/editing.md](core/editing.md#look-and-layout) says: each slot with each count up to its maximum, each table at 390 px, and the 404 page.

The conformance suite is a list of 38 cases in `@vitrant/devkit/conformance`. Each case mounts or renders your adapter and checks the result. An adapter that passes every case gives Vitrant what it needs.

You give the suite an object of type `AdapterUnderTest`.

| Key | Type | Default | Effect |
| --- | --- | --- | --- |
| `name` | `string` | required | Shows in the test names. |
| `mount` | `(input: MountInput) => Promise<MountedAdapter>` | required | Renders in a DOM, and runs edit mode when the input has a transport. |
| `renderToString` | `(input: MountInput) => Promise<string>` | required | The server render. |
| `hydrate` | `(input, serverHtml) => Promise<HydratedAdapter>` | none | Without it, `hydration-parity` is skipped. |
| `capabilities` | `string[]` | none | With `experiments`, the two experiment cases run. With `shared-text`, `inline-shared-text` runs. |
| `frameworkAttributes` | `string[]` | none | Attributes that your framework writes itself. The suite ignores them when it compares markup. |

`MountInput` has these keys:

| Key | Type | Meaning |
| --- | --- | --- |
| `roots` | `ProjectedNode[]` | The tree to render. Empty when a transport sends the tree. |
| `context` | `MountContext` | `siteId`, `locale`, `route`, `renderMode`, and optional `headings`, `properties`, `experiments`. |
| `transport` | `Transport` | Present for an edit session. Create the session over it. |
| `links` | `Record<string, string>` | The link table of the environment. |
| `assets` | `Record<string, AssetResolution>` | The asset table of the environment. |

A `MountedAdapter` has these members:

| Member | What it must do |
| --- | --- |
| `html()` | Return the markup of the container, without the container element. |
| `root` | The container element. The session cases dispatch events on it. |
| `replaceTree(roots)` | Render another tree and resolve after the DOM changed. |
| `applyPatch(patch)` | Apply the patch with `applyTreePatch(roots, patch, FIXTURE_ENTRY_ID)`, render, and resolve after the DOM changed. |
| `rects()` | Return `collectRects(container)`. |
| `unmount()` | Dispose the session and remove the container. Later calls must fail. |

A `HydratedAdapter` also has `serverElements` and `hydrationProblems()`. See [Hydration](#hydration).

#### The fixture blocks

The suite renders trees of 8 block types. Your test must register a component of your framework for each. `CONFORMANCE_BLOCK_TYPES` holds the type names, and `CONFORMANCE_BLOCKS` holds their schemas.

| Key | Type | Fields and slots | What the component must render |
| --- | --- | --- | --- |
| `text` | `conformance/text` | `body` | The text of `body` in an element with the field annotation, inside the block element. |
| `container` | `conformance/container` | `title`, slot `items` | `title` with the field annotation when present, the `items` slot inside the block element, and one `input` element. |
| `throws` | `conformance/throws` | none | It throws during the render. |
| `contextEcho` | `conformance/context-echo` | none | In edit mode: `data-vitrant-context-complete` (`true` when `missingBlockContextKeys(context)` is empty), `data-vitrant-context-headings` with the number of headings, and six elements with `data-vitrant-context` that hold `siteId`, `locale`, `route`, `renderMode`, `nodeId`, `occurrenceId`, in this order. Outside edit mode: the element only. |
| `propertyEcho` | `conformance/property-echo` | none | `context.entry.properties.title`, or nothing, in every mode. |
| `experimentsEcho` | `conformance/experiments-echo` | none | `experimentsEchoText(context.experiments)`, or the text `experiments:none` when that is empty. |
| `linkEcho` | `conformance/link-echo` | `label`, `link` | One `a` element with `label` as its only text. From `context.resolveLink(link)`: `href`, `data-external` with `true` or `false`, and `rel` joined with spaces. No attribute when the link does not resolve. |
| `assetEcho` | `conformance/asset-echo` | `label`, `asset`, `width`, `format` | An `a` element with `label` as text and `href` from `context.assetUrl(asset, options)`. Pass `width` only when it is a number and `format` only when it is a string. |

File `test/fixture-blocks.ts`:

```ts file=test/fixture-blocks.ts
import { ANNOTATION_ATTRIBUTES, type AssetFormat, type AssetRef, isEditMode, type LinkRef, missingBlockContextKeys } from '@vitrant/core'
import { CONFORMANCE_BLOCK_TYPES, experimentsEchoText, RESOLUTION_ATTRIBUTES } from '@vitrant/devkit/conformance'
import { type Blocks, defineBlocks } from '../src/block.ts'
import { attributes, escapeText } from '../src/html.ts'

export const fixtureBlocks: Blocks = defineBlocks({
  [CONFORMANCE_BLOCK_TYPES.text]: ({ node, annotate }) =>
    `<p${annotate()}><span${annotate('body')}>${escapeText(node.props['body'])}</span></p>`,
  [CONFORMANCE_BLOCK_TYPES.container]: ({ node, annotate, annotateSlot, slot }) => {
    const title = node.props['title']
    const heading = title === undefined ? '' : `<h2${annotate('title')}>${escapeText(title)}</h2>`
    return `<section${annotate()}>${heading}<div${annotateSlot('items')}>${slot('items')}</div><input type="text" aria-label="Conformance input"></section>`
  },
  [CONFORMANCE_BLOCK_TYPES.throws]: () => {
    throw new Error('conformance fixture throws on purpose')
  },
  [CONFORMANCE_BLOCK_TYPES.contextEcho]: ({ context, annotate }) => {
    if (!isEditMode(context)) {
      return `<div${annotate()}></div>`
    }
    const marks = {
      [ANNOTATION_ATTRIBUTES.contextComplete]: String(missingBlockContextKeys(context).length === 0),
      [ANNOTATION_ATTRIBUTES.contextHeadings]: String(context.headings.length),
    }
    const values = [context.siteId, context.locale, context.route, context.renderMode, context.nodeId, context.occurrenceId]
    const echoes = values.map((value) => `<span${attributes({ [ANNOTATION_ATTRIBUTES.contextValue]: value })}></span>`).join('')
    return `<div${annotate()}${attributes(marks)}>${echoes}</div>`
  },
  [CONFORMANCE_BLOCK_TYPES.propertyEcho]: ({ context, annotate }) => `<p${annotate()}>${escapeText(context.entry.properties['title'])}</p>`,
  [CONFORMANCE_BLOCK_TYPES.experimentsEcho]: ({ context, annotate }) =>
    `<p${annotate()}>${escapeText(experimentsEchoText(context.experiments) || 'experiments:none')}</p>`,
  [CONFORMANCE_BLOCK_TYPES.linkEcho]: ({ node, context, annotate }) => {
    const link = context.resolveLink(node.props['link'] as LinkRef)
    const marks = {
      [RESOLUTION_ATTRIBUTES.href]: link?.href,
      [RESOLUTION_ATTRIBUTES.rel]: link?.rel?.join(' '),
      [RESOLUTION_ATTRIBUTES.external]: link === undefined ? undefined : String(link.external),
    }
    return `<a${annotate()}${attributes(marks)}>${escapeText(node.props['label'])}</a>`
  },
  [CONFORMANCE_BLOCK_TYPES.assetEcho]: ({ node, context, annotate }) => {
    const { asset, width, format, label } = node.props
    const url = context.assetUrl(asset as AssetRef, {
      ...(typeof width === 'number' ? { width } : {}),
      ...(typeof format === 'string' ? { format: format as AssetFormat } : {}),
    })
    return `<a${annotate()}${attributes({ [RESOLUTION_ATTRIBUTES.href]: url })}>${escapeText(label)}</a>`
  },
})
```

#### The adapter under test

This file connects the sample adapter to the suite. It has no edit mode until you pass `connect`.

File `test/adapter-under-test.ts`:

```ts file=test/adapter-under-test.ts
import {
  applyTreePatch,
  CAPABILITIES,
  collectRects,
  DEFAULT_ASSET_BASE_URL,
  type EntryId,
  type ProjectedNode,
  type Transport,
} from '@vitrant/core'
import type { AdapterUnderTest, MountedAdapter, MountInput } from '@vitrant/devkit/conformance'
import type { Blocks } from '../src/block.ts'
import { morph } from '../src/morph.ts'
import { renderNodes } from '../src/render.ts'

export type Connect = (input: MountInput & { readonly transport: Transport }, root: Element) => () => void

export interface AdapterOptions {
  readonly blocks: Blocks
  readonly entryId: EntryId
  readonly document: Document
  readonly connect?: Connect
}

export function htmlOf(blocks: Blocks, input: MountInput, roots: readonly ProjectedNode[]): string {
  return renderNodes(roots, {
    blocks,
    environment: { ...input.context, links: input.links ?? {}, assets: input.assets, assetBaseUrl: DEFAULT_ASSET_BASE_URL },
  })
}

export function attach(document: Document, markup: string): Element {
  const container = document.createElement('div')
  container.innerHTML = markup
  document.body.appendChild(container)
  return container
}

export function mountInto(options: AdapterOptions, input: MountInput, container: Element): MountedAdapter {
  let roots = input.roots
  let alive = true
  const { transport } = input
  const disconnect = transport === undefined ? undefined : options.connect?.({ ...input, transport }, container)
  const assertAlive = (): void => {
    if (!alive) {
      throw new Error('The adapter was unmounted.')
    }
  }
  const show = (next: readonly ProjectedNode[]): void => {
    assertAlive()
    roots = next
    morph(container, htmlOf(options.blocks, input, roots))
  }
  return {
    root: container,
    html: () => {
      assertAlive()
      return container.innerHTML
    },
    replaceTree: async (next) => show(next),
    applyPatch: async (patch) => {
      const applied = applyTreePatch(roots, patch, options.entryId)
      if (!applied.ok) {
        throw new Error(applied.error.message)
      }
      show(applied.value)
    },
    rects: () => {
      assertAlive()
      return collectRects(container)
    },
    unmount: () => {
      alive = false
      disconnect?.()
      container.remove()
    },
  }
}

export function createAdapter(options: AdapterOptions): AdapterUnderTest {
  return {
    name: 'acme-adapter',
    capabilities: options.connect === undefined ? [] : CAPABILITIES,
    renderToString: async (input) => htmlOf(options.blocks, input, input.roots),
    mount: async (input) => {
      const markup = input.transport === undefined ? htmlOf(options.blocks, input, input.roots) : ''
      return mountInto(options, input, attach(options.document, markup))
    },
  }
}
```

The test file `test/conformance.test.ts` in its first form, for step 4:

```ts file=test/conformance.test.ts step
import { FIXTURE_ENTRY_ID, registerConformanceSuite } from '@vitrant/devkit/conformance'
import { Window } from 'happy-dom'
import { describe, it } from 'vitest'
import { createAdapter } from './adapter-under-test.ts'
import { fixtureBlocks } from './fixture-blocks.ts'

const window = new Window()
const options = {
  blocks: fixtureBlocks,
  entryId: FIXTURE_ENTRY_ID,
  document: window.document as unknown as Document,
}
const adapter = createAdapter(options)

registerConformanceSuite(adapter, { describe, it, skip: it.skip })
```

Step 5 adds the edit session.

File `test/edit-connect.ts`:

```ts file=test/edit-connect.ts
import { createEditSession } from '@vitrant/core'
import type { Blocks } from '../src/block.ts'
import { openEditView } from '../src/edit-view.ts'
import type { Connect } from './adapter-under-test.ts'

export function connectEditSession(blocks: Blocks): Connect {
  return ({ transport, context }, root) => {
    const session = createEditSession({
      transport,
      frontendId: 'acme-web',
      deploymentId: 'conformance',
      route: context.route,
      root,
      window: root.ownerDocument.defaultView as Window,
      retryMs: 20,
    })
    const close = openEditView({ session, root, blocks, siteId: context.siteId, locale: context.locale, route: context.route })
    return () => {
      close()
      session.dispose()
    }
  }
}
```

`retryMs: 20` makes the handshake offer repeat often, so the test does not wait. Do not set it in your edit page.

The test file in its second form:

```ts file=test/conformance.test.ts step
import { FIXTURE_ENTRY_ID, registerConformanceSuite } from '@vitrant/devkit/conformance'
import { Window } from 'happy-dom'
import { describe, it } from 'vitest'
import { createAdapter } from './adapter-under-test.ts'
import { connectEditSession } from './edit-connect.ts'
import { fixtureBlocks } from './fixture-blocks.ts'

const window = new Window()
const options = {
  blocks: fixtureBlocks,
  entryId: FIXTURE_ENTRY_ID,
  document: window.document as unknown as Document,
  connect: connectEditSession(fixtureBlocks),
}
const adapter = createAdapter(options)

registerConformanceSuite(adapter, { describe, it, skip: it.skip })
```

Step 6 adds hydration, which [Hydration](#hydration) shows. The final test file also fails when a case is skipped.

File `test/conformance.test.ts`:

```ts file=test/conformance.test.ts
import { FIXTURE_ENTRY_ID, registerConformanceSuite, runConformanceSuite } from '@vitrant/devkit/conformance'
import { Window } from 'happy-dom'
import { afterAll, describe, expect, it } from 'vitest'
import { createAdapter } from './adapter-under-test.ts'
import { connectEditSession } from './edit-connect.ts'
import { fixtureBlocks } from './fixture-blocks.ts'
import { withHydrate } from './hydrate.ts'

const window = new Window()
const options = {
  blocks: fixtureBlocks,
  entryId: FIXTURE_ENTRY_ID,
  document: window.document as unknown as Document,
  connect: connectEditSession(fixtureBlocks),
}
const adapter = withHydrate(createAdapter(options), options)

registerConformanceSuite(adapter, { describe, it, skip: it.skip })

describe('conformance gate', () => {
  afterAll(async () => {
    await window.happyDOM.close()
  })

  it('passes every case and skips none', async () => {
    const result = await runConformanceSuite(adapter)
    expect(result.failed).toEqual([])
    expect(result.skipped).toEqual([])
    expect(result.conformant).toBe(true)
  })
})
```

The samples give the adapter its own happy-dom `Window`. A component framework often needs a global `document`. Then set the test environment of your runner to happy-dom or jsdom and give the suite that document.

`registerConformanceSuite(adapter, runner)` works with every runner that has `describe`, `it`, and a skip function. It registers the block `adapter conformance: <name>` and one test `<id>: <title>` for each case. To run without a test runner, call `runConformanceSuite(adapter)`.

| Key of the result | Type | Meaning |
| --- | --- | --- |
| `passed` | `string[]` | The case ids that passed. |
| `failed` | `{ id, error }[]` | The case ids that failed, with the message. |
| `skipped` | `{ id, reason }[]` | The cases that your adapter cannot run. |
| `pending` | `string[]` | Cases of the suite that are not active. |
| `complete` | `boolean` | No case is skipped or pending, and you did not pass `only`. |
| `conformant` | `boolean` | No case failed, and you did not pass `only`. |

Never accept `conformant: true` alone. It stays true when cases are skipped. Test that `skipped` is empty too.

To run some cases only, use `runConformanceSuite(adapter, { only: ['render-tree'] })`. The result is then never `conformant`.

#### Render cases

| Case | Checks | Fails with |
| --- | --- | --- |
| `render-tree` | Every node renders in document order. | `The first text body is missing.`, `The second text body is missing.`, `Nodes are not rendered in document order.` |
| `render-slots` | Slot content renders inside its parent. | `The container title is missing.`, `The nested text body is missing.`, `Slot content is not rendered inside its parent.` |
| `annotations-in-edit-mode` | Every node has occurrence, node, and field annotations. | `Occurrence annotations`, `Source node annotations`, `Inline field annotations for "body"`, each with the expected and the actual value. |
| `slot-annotations` | Every slot has an annotated element, also an empty one. | `Slot annotations`, `A slot container carries no source node annotation.`, `Block elements next to the slot containers` |
| `no-annotations-in-production` | Production and preview, server and client, write no annotation, in 9 fixture trees. | `Attribute <attribute> in <mode> <path> output of fixture <number>` |
| `unknown-block-placeholder` | Placeholder in edit mode, nothing in production. | `Unknown block placeholder in edit mode`, `Unknown block placeholder in production`, `Siblings of the unknown block are missing.` |
| `error-isolation` | A throwing block leaves a placeholder in edit mode and nothing in production. The other blocks stay. | `Error placeholder in edit mode`, `Error placeholder in production`, `Siblings of the throwing block are missing in edit mode.`, `... in production.` |
| `block-context` | The context is complete, and `nodeId` and `occurrenceId` differ inside a placed variant. | `Block context completeness`, `Echoed block context values`, `Headings of the entry in the block context` |
| `duplicate-occurrences` | One variant placed twice gives two occurrences, marked not editable. | `Occurrences of the variant text`, `The two occurrences share one occurrence id.`, `Variant content is not marked non-editable.` |
| `provisional-marker` | A provisional node has its marker in edit mode only. | `Provisional marker`, `The provisional node was not rendered.`, `Provisional marker in production` |
| `hidden-marker` | A hidden node has `data-vitrant-hidden="manual-toggle"` in edit mode and is absent in production. | `Hidden marker`, `The hidden node was removed instead of marked.`, `A node hidden by a condition was rendered in production.`, `The visible sibling is missing in production.` |
| `unresolved-reference-placeholder` | A broken variant leaves a placeholder in edit mode and nothing in production. | `Unresolved placeholder in edit mode`, `Unresolved placeholder in production`, `The sibling of the unresolved reference is missing in production.` |
| `ssr-csr-parity` | `renderToString()` and `mount()` write the same production markup. | `Client markup versus server markup` |
| `whitespace-parity` | Spaces, tabs, line breaks, and non-breaking spaces of 8 texts stay, on both paths. | `Client markup versus server markup of the whitespace fixtures`, `Texts in the <path> output`, `Text of "<label>" in the <path> output` |
| `entry-properties` | `context.entry.properties` reaches blocks outside edit mode. | `The <mode> client render reads no entry properties.`, `... server render ...`, `A render without entry properties shows properties.` |
| `link-resolution` | Internal, external, mail, and file links resolve. A missing target gives no link, also for names such as `__proto__`. | `Labels of the echo blocks <where>`, `Anchors <where>`, `Attributes of "<label>" <where>` |
| `asset-resolution` | Asset addresses follow the asset table, crop, width, and format. | the same three messages |

The `link-resolution` and `asset-resolution` cases compare the text nodes of the output with the labels. Write no other text in these two fixtures.

#### Tree change cases

These cases call `replaceTree()` and `applyPatch()`. They use no edit session.

| Case | Checks | Fails with |
| --- | --- | --- |
| `replace-tree` | A new tree replaces the old one. | `The replaced tree is not rendered.`, `The previous tree is still rendered.` |
| `apply-projection-update` | An update of one placement of a variant leaves the other placement. | `The replaced reference content is not rendered.`, `The other placement of the same variant was replaced too.`, `Block order after the update` |
| `apply-whole-projection-update` | An update without an occurrence replaces the whole tree. | `The replacement projection is not rendered.`, `The previous projection is still rendered.` |
| `apply-set-prop` | A changed value shows. | `The changed prop is not rendered.`, `The previous prop value is still rendered.` |
| `apply-text` | A text change shows. | `The text change is not rendered.`, `The deletion of the text change was not applied.` |
| `apply-insert` | A new node shows at its place, at the root and in a slot. | `Root order after insert`, `Slot order after insert` |
| `apply-move` | A moved node shows at its new place. | `Root order after move` |
| `apply-remove` | A removed node disappears. | `The removed node is still rendered.`, `The remaining node is missing.` |
| `rects-report` | Edit mode gives one rectangle for each occurrence and slot. | `Occurrences with rects`, `Slots with rects`, `A rect has a negative size.` |

`Block order after the update` counts the element around a placed variant as a block.

#### Edit session cases

The suite plays the admin over the transport of the input. It waits 2000 ms for each message. A missing message fails with `No "<type>" message arrived within 2000ms.`

| Case | Checks | Fails with |
| --- | --- | --- |
| `entry-properties-session` | The offer lists `entry-properties`. A draft property shows before the acknowledgement. | `The adapter does not offer the entry properties capability.`, `The offer shares no protocol version with this build.`, `Acknowledged revision`, `The block does not show the draft property "<title>".` |
| `handshake` | Offer, accept, first tree, ready, rectangles, patches, a skipped revision, and an unknown message. | `The negotiated version is not one this build supports.`, `Acknowledged revision`, `Ready revision`, `Occurrences in the first rect report`, `The first tree is not rendered.`, `Acknowledged revision after a patch`, `The patch is not rendered.`, `A patch that skips a revision`, `A rejected patch changed the tree.`, `Acknowledged revision after an unknown message`, `The removal after an unknown message is not rendered.` |
| `inline-editing` | The field becomes editable, typing sends text changes, and the end restores it. | `The inline field is not editable after vitrant.inline.start.`, `Source node of the inline change`, `Text changes of the inline edit`, `Reason the inline edit ended`, `The field is still editable after the edit ended.` |
| `inline-shared-text` | Runs when `capabilities` lists `shared-text`. The letters of another person show in the open field. A new tree draws the rest of the page and leaves the field. | `The inline field is not editable after vitrant.inline.start.`, `Open text after a change of another person`, `Acknowledged revision during the inline edit`, `The rest of the tree is not rendered during an inline edit.`, `A render during the inline edit replaced the open field.`, `Open text after a render during the inline edit`, `Count of the changes that the page has seen`, `The field does not show the text of the tree after the edit ended.` |
| `pointer-forwarding` | A click and a hover name the annotated target. A click is cancelled. | `The inline field element is missing.`, `Occurrence of the click`, `Field of the click`, `Coordinates of the click`, `The click was not cancelled, so a link in the content would navigate.`, `Occurrence of the hover`, `Coordinates of the hover` |
| `pointer-drag-forwarding` | A press, a move, and a release arrive after the admin accepted `drag`. | `The block element is missing.`, `Occurrence of the press`, `The press was not cancelled, so the page would select text during a drag.`, `Coordinates of the move`, `Occurrence of the release` |
| `pointer-contextmenu` | A right-click and Shift+F10 on a block go to the admin. An input and an inline edit keep the native menu. | `The block or its inline field element is missing.`, `Occurrence of the context menu`, `Source of a right-click`, `Coordinates of a right-click`, `The context menu was not cancelled, so the native menu would open over the admin menu.`, `Source of Shift+F10`, `The container fixture renders no input element.`, `A context menu in an input inside a block was forwarded, so the person loses spelling suggestions.` |
| `pointer-contextmenu-area` | A right-click on the footer of the page names the area. | `Area of a context menu on the footer`, `A context menu on the footer names a block.`, `Coordinates of a right-click on the footer`, `The context menu on the footer was not cancelled, so the native menu would open over the admin menu.` |
| `key-forwarding` | Shortcuts and a paste go to the admin, but not from an input or an inline edit. | `Key and code of the forwarded shortcut`, `The modifiers of the forwarded shortcut are wrong.`, `The save shortcut was not cancelled, so the browser would save the page instead.`, `Text of the forwarded paste`, `The paste was not cancelled in the page.`, `A key or a paste <where> was forwarded, so it would not reach the text the person types in.`, `A key or a paste <where> was cancelled, so the text does not change.` |

The session does all of this. When one of these cases fails, look at your use of the session first: the `root` option, `reportRendered()`, the annotations, and elements that you replace.

#### Long table cases

`LONG_TABLE_CASES` is a list of its own. Run it when your adapter draws tables. It needs one more block, `LONG_TABLE_BLOCK_TYPE` with the schema `LONG_TABLE_BLOCK`. Its component must render the text `longTableCountText(props.table)` and the table.

| Case | Checks | Fails with |
| --- | --- | --- |
| `long-list-count` | The block gets all 1,000 rows with the first drawing. | `The block did not get all rows with the first drawing.`, `The first drawing shows no row.` |
| `long-table-complete` | The last row shows without another message. | `Rows of the complete table` |
| `long-table-edit-while-growing` | Changes of row 1 and row 990 and a new row arrive while the table grows. | `The page had <n> rows and then only <m>.`, `Rows after the changes`, `The block did not get the new row.` |
| `long-table-without-parts` | An admin without `page-parts` gets all rows at once and no progress. | `Rows of the first drawing`, `The page sent its progress to an admin that did not name page-parts.` |

Run them with `registerConformanceSuite(adapter, { describe, it, skip: it.skip }, LONG_TABLE_CASES)`. An adapter that draws each table in one piece passes them too.

#### Hydration and experiment cases

| Case | Runs when | Checks | Fails with |
| --- | --- | --- | --- |
| `hydration-parity` | The adapter has `hydrate`. | Hydration keeps every server element, also beside a throwing block. | See [Hydration](#hydration). |
| `experiments` | `capabilities` lists `experiments`. | `context.experiments` reaches blocks in every mode. It is an empty object without experiments. | `The <mode> client render reads no experiments.`, `... server render ...`, `A render without experiments shows experiments.`, `A render without experiments gives the block no empty map.` |
| `experiments-session` | `capabilities` lists `experiments`. | The parts of a tree message reach the blocks. | `The adapter does not offer the experiments capability.`, `The block does not show the part "<part>" that View as names.` |

The `capabilities` of the adapter under test must name what your edit page offers. The sample gives `CAPABILITIES` from `@vitrant/core`, which the edit session offers by default except `board`.

## Advanced

Read this when the basics work and you want a complete adapter.

### Hydration

Read this part when your framework renders on the server and takes over the same DOM in the browser.

Hydration must keep the server elements. A framework that replaces them loses focus, scroll position, and typed form values. The case `hydration-parity` checks this. It gives your adapter the markup of its own `renderToString()`.

Your `hydrate()` function does these steps:

1. Put `serverHtml` into a container in the document.
2. Record every element of the container in `serverElements`, before hydration.
3. Hydrate with the same input.
4. Collect every warning or error that your framework reports about a mismatch.
5. Resolve after hydration ended. Await the promise or the callback of your framework.

| Member of `HydratedAdapter` | Type | Meaning |
| --- | --- | --- |
| `serverElements` | `readonly Element[]` | The elements of the server markup, recorded before hydration. |
| `hydrationProblems()` | `() => readonly string[]` | What the framework reported. An empty list means no mismatch. |
| all of `MountedAdapter` | | The same members as `mount()` returns. |

The sample has no component runtime. Its hydration draws the client markup over the server markup with `morph()` and reports a problem when the markup changed.

File `test/hydrate.ts`:

```ts file=test/hydrate.ts
import type { AdapterUnderTest } from '@vitrant/devkit/conformance'
import { morph } from '../src/morph.ts'
import { type AdapterOptions, attach, htmlOf, mountInto } from './adapter-under-test.ts'

export function withHydrate(adapter: AdapterUnderTest, options: AdapterOptions): AdapterUnderTest {
  return {
    ...adapter,
    hydrate: async (input, serverHtml) => {
      const container = attach(options.document, serverHtml)
      const serverElements = [...container.querySelectorAll('*')]
      const serverMarkup = container.innerHTML
      morph(container, htmlOf(options.blocks, input, input.roots))
      const problems = container.innerHTML === serverMarkup ? [] : ['The client render differs from the server markup.']
      return { ...mountInto(options, input, container), serverElements, hydrationProblems: () => problems }
    },
  }
}
```

| Failure message | Cause | Fix |
| --- | --- | --- |
| `Texts in the server output` | The server output lacks a text of the fixture. | Check the server render of text and container blocks. |
| `Problems the framework reported while it hydrated` | A mismatch warning. | Make server and client render the same. See [Server and client parity](#server-and-client-parity). |
| `Markup after hydration versus markup of the server` | Hydration changed the markup. | The same. |
| `The adapter recorded no element of the server markup.` | `serverElements` is empty. | Record the elements before hydration. |
| `Elements after hydration versus elements of the server markup` | The count changed. | The framework added or removed an element. |
| `Hydration replaced the element at position <n>, a "<tag>" element.` | The framework made a new element. | Use stable keys. Check the error boundary. |
| `The block "<text>" is missing after hydration.` | A block beside a throwing block disappeared. | Give each block its own boundary. |
| `The server markup holds no element with the text "<text>".` | The server dropped a sibling of the throwing block. | Catch the error for each block on the server. |
| `Hydration replaced the element with the text "<text>".` | The failed block made the client build its siblings again. | See the paragraph below. |
| `Attribute <attribute> after hydration in production` | An annotation appeared. | Test the render mode in your helpers. |
| `The hydrated adapter exposes no DOM root. The hydration case compares the DOM it hydrated.` | `root` is missing. | Return the container as `root`. |

A block that throws needs care. Some frameworks leave a marker or nothing for it on the server and then build the whole list again on the client. Record the occurrence ids of the failed blocks during the server render. Send them with the page data. On the client, skip these blocks during hydration.

If your framework writes its own attributes into the markup, list their names in `frameworkAttributes`. The suite then ignores them in the comparisons. Never list a `data-vitrant-*` name.

A site that never hydrates, such as a server template engine, can leave `hydrate` out. The suite then skips `hydration-parity`. Change the gate of the final test file to expect that one skip.

### Server and client parity

Read this part when the editor and the published page show different markup.

The editor renders in the browser. Visitors get the server render. Both must give the same page. Follow these rules:

- Always render from the node and the context only, because other inputs differ between server and browser.
- Never read `window`, `document`, the screen size, or storage while you render.
- Never use the current time or a random number while you render.
- Always format dates, numbers, and money with the language of the context and the countries of the site, never with a fixed locale, currency, or time zone, because the administrator sets them. See [core/delivery/languages-countries.md](core/delivery/languages-countries.md#dates-numbers-and-zones).
- Always keep the white space of a text value as it is. Never trim it in a template.
- Always write one text node for one value. Adjacent parts join in HTML and then do not match.
- Always keep the order of class names stable, because the suite compares attribute values as text.
- Never give one block a different render on the server, such as a loading state.

The suite treats these differences as equal:

- comments, and white space between tags
- a slash on a void element
- attribute order and quoting
- the case of element and attribute names
- character references

It treats every other difference as a failure.

Verify with `adapter conformance` cases `ssr-csr-parity` and `whitespace-parity`. Verify your site by loading a page with the browser console open. It must show no mismatch warning.

### Context menu, keys, and paste

Read this part when a block handles mouse or keyboard events.

The edit session listens on the document in the capture phase. You write no code for it. The admin view is in [core/editing.md](core/editing.md#context-menu-keys-and-paste).

| Event in the canvas | What the session does |
| --- | --- |
| Pointer move | Sends the annotated target and the position, once for each frame. |
| Click | Cancels the default action, so no link opens, and sends the target. |
| Middle click | Cancels the default action. |
| Press, move, release on a block | Cancels the text selection and sends them, after the admin accepted `drag`. |
| Right-click, Menu key, Shift+F10 on a block | Cancels the browser menu and sends the target. |
| The same on the header or footer of the page | Sends the area `header` or `footer`. |
| The same on other parts, in an input, or during typing | Nothing. The browser menu opens. |
| A forwarded shortcut | Cancels it and sends it. |
| Paste | Cancels it and sends text and HTML. |

The forwarded keys are Escape, Shift+Escape, Delete, Backspace, and with Cmd or Ctrl: S, Z, Shift+Z, Y, D, C, X, and K. Alt with a digit from 1 to 9 is forwarded too.

A key or a paste stays in the page in these cases:

- The person types in an input, a text area, a select, or editable content.
- An input method composes text. No key goes to the admin then.
- An inline edit runs. Cmd or Ctrl with S still goes to the admin. When the admin accepted `shared-text`, Cmd or Ctrl with Z, Shift+Z, and Y go to the admin from an inline edit too, after the unsent letters.
- A handler of your page called `preventDefault()`.
- The paste is longer than `MAX_PASTE_LENGTH` characters.

Follow these rules:

- Never call `preventDefault()` on `keydown`, `paste`, or `contextmenu` in edit mode, because the admin then gets nothing.
- Never rely on a click handler to show content in edit mode, because a click selects. Show tabs, accordions, and menus open in edit mode.
- Always use a `header` and a `footer` element for the page frame, outside `main`, `section`, `article`, `aside`, `nav`, and dialogs. The attribute `role="banner"` or `role="contentinfo"` also counts.
- Always let the document scroll in edit mode. The session scrolls the window to a selected block, not a scroll container inside the page.

A block inside a shadow tree works for the pointer: the session finds the annotation of the shadow host. The helpers that find rectangles read the light DOM only. Never put an annotation inside a shadow tree.

To verify, open a page in the admin, right-click a block, and press Ctrl+S or Cmd+S while the focus is in the canvas. The admin menu opens, and the admin saves.

### Collaborator carets and presence

Read this part when two editors work on one page.

The session draws the carets and the selected text of colleagues. It adds a layer to `body` with its own style element. When the admin accepts the capability `caret-places`, the session sends the places of the carets, and the admin draws the names. The admin also sends how the caret looks (`vitrant.presence.bar`). The session checks these values and applies them. With an older admin the session draws the names too, and a caret 2 pixels wide. With `block-frames` the session also draws the frames around blocks in a layer of its own, and with `caret-room` it says where a name covers no letter. The session can add an element with `data-vitrant-frame-layer` to an open dialog or popover of the site while a block in it has a frame. The name shows when a colleague arrives in a text, jumps, or goes on after a rest of 2400 ms. While they type on, it hides after 2400 ms.

A caret shows when all of these are true:

- The field is an inline field with its annotation on the page.
- The page renders the block of the value that holds the cursor of the colleague.

Your adapter does nothing for it. Keep field elements stable, and call `reportRendered()` after each render, so the layer moves the carets. `session.store.state.presence` holds the participants by channel, when your edit page wants to show them itself. Each participant has `userId`, `displayName`, `colour`, `selection?`, and `state`.

Never give `html` or `body` a transform or `position: relative` in edit mode, because the layer places carets from the top left corner of the document.

### The block harness

Read this part when you want a page that shows one block with sample content, without an admin.

The harness is a fake admin from `@vitrant/core`. Your page connects an edit session to it with a memory transport pair. The harness admin builds the tree from a sample node. A sample node holds a plain string in a `richtext` field, so your rich text rendering must draw a string too. The harness admin accepts the capabilities `rects`, `pointer`, and `inline-text`, and starts typing when you click an inline field.

File `src/harness-page.ts`:

```ts file=src/harness-page.ts
import {
  asSiteId,
  createEditSession,
  createMemoryTransportPair,
  EDIT_PAGE_STYLES,
  findBlockSchema,
  type Manifest,
  sampleLinks,
  sampleNode,
  startHarnessAdmin,
} from '@vitrant/core'
import type { Blocks } from './block.ts'
import { openEditView } from './edit-view.ts'

export function startHarness(manifest: Manifest, blocks: Blocks, blockType: string, root: Element): () => void {
  const schema = findBlockSchema(manifest, blockType)
  if (schema === undefined) {
    root.textContent = `The manifest has no block "${blockType}".`
    return () => {}
  }
  const styles = root.ownerDocument.createElement('style')
  styles.textContent = EDIT_PAGE_STYLES
  root.ownerDocument.head.append(styles)
  let node = sampleNode(schema, manifest.blocks)
  const { admin, frontend } = createMemoryTransportPair()
  const stopAdmin = startHarnessAdmin(
    admin,
    () => node,
    () => {},
    (next) => {
      node = next
    },
  )
  const session = createEditSession({
    transport: frontend,
    frontendId: manifest.frontendId,
    deploymentId: manifest.deploymentId,
    route: '/',
    root,
    window: root.ownerDocument.defaultView as Window,
  })
  const stopView = openEditView({
    session,
    root,
    blocks,
    siteId: asSiteId('harness'),
    locale: 'en',
    route: '/',
    manifest,
    links: sampleLinks(),
  })
  return () => {
    stopAdmin()
    stopView()
    session.dispose()
    styles.remove()
  }
}
```

`sampleNode(schema, blocks, depth)` builds a node with a value for each field. It takes the `default`, then the `example`, then a sample value. It fills slots to a depth of 2.

| Field type | Sample value |
| --- | --- |
| `text`, `richtext` | The `example`, or a placeholder text. |
| `number` | The `example`. A required number takes 1. |
| `boolean` | A required boolean takes `true`. |
| `link` | A required link takes the sample entry `sample-1`, or `https://example.com/sample`. |
| `query` | A list of 3 items from `sampleListing()`. |
| `table` | A small table from `sampleTable()`. |

Give the blocks `sampleLinks()` as links and `sampleHeadings()` as headings, so link blocks and heading lists show something. For a language or country switch, use `sampleLanguageVersions(locales, defaultLocale)` and `sampleCountryVersions(defaultLocale)`.

`locale: 'en'` in the harness is an example. Use the default language of your sample site.

`startHarnessAdmin(transport, node, onRects, onNode)` returns a function that stops it. `node` returns the current sample node. `onNode` receives the node after each typed change, and `onRects` receives the rectangles. Call it before you create the session.

Serve the harness at a route of your own, such as `/_vitrant/harness`, in development only.

To verify, open the harness with a block type of your manifest. The block shows with sample text. An unknown type shows `The manifest has no block "<type>".`

### Build the integration

Read this part when you connect your adapter to the build and the server of a framework.

An integration adds the routes and the build steps around the adapter. [core/integration.md](core/integration.md#what-an-integration-adds-to-a-binding) describes all of them. These pages and rules apply to every framework:

| Part | See |
| --- | --- |
| Routes | [The routes of an integration](core/integration.md#the-routes-of-an-integration) |
| The page for every address | [The catch-all page](core/integration.md#the-catch-all-page) |
| The edit page | [The edit page](core/integration.md#the-edit-page) |
| Previews and the preview notice | [The preview pages](core/integration.md#the-preview-pages), [The site preview page](core/integration.md#the-site-preview-page) |
| File routes and assets | [File routes and the file base](core/integration.md#file-routes-and-the-file-base) |
| Search | [The search route](core/integration.md#the-search-route) |
| Cache removal after publish | [The revalidation route](core/integration.md#the-revalidation-route) |
| Caching | [Cache rules per delivery mode](core/integration.md#cache-rules-per-delivery-mode) |
| Static sites | [Static output](core/integration.md#static-output) |
| The base path, from **Path after the domain** | [The base path](./core/delivery/addresses.md#the-base-path) |
| Markup checks | [Markup rules and how to check them](core/integration.md#markup-rules-and-how-to-check-them) |

These parts are special to your adapter.

#### The server binding

The reference server of [core/integration.md](core/integration.md#what-an-integration-adds-to-a-binding) asks for a binding with a `page(view)` function. Draw the blocks there with `renderSnapshot(view.state.snapshot, { blocks, assetBaseUrl: view.state.assetBaseUrl, renderMode: view.state.renderMode, experiments: view.experiments })`. Put the result into your document with the head, the preview notice, the header, and the footer. A draft has the render mode `preview`.

Put the text of the preview notice in the same column as the page content, with the maximum width and the side padding of your page container. [core/editing.md](core/editing.md#the-preview-notice) lists what the notice must hold.

#### The edit frame

The edit page draws only the blocks of one entry. Draw the header and the footer of the site around the edit root, so the editor sees the real page. The edit page address has the parameters `route`, `locale`, `kind`, and `template`. After somebody moves or renames the page, `session.store.state.path` has the new path. Read the draft settings of the site from `session.store.state.settings` and pass them through `resolveSettings()` from `@vitrant/core`. Fall back to the published settings while it is `undefined`. See [core/editing.md](core/editing.md#the-edit-frame).

#### Visitor rules

A snapshot with `requestPhase: true` has blocks that a rule shows or hides for each visitor. Your server must apply the rules before it renders. The adapter only gets the result and passes the experiment parts as `environment.experiments`. See [core/delivery/visitor-rules.md](core/delivery/visitor-rules.md#rules-about-the-visitor).

An experiment needs consent, and the default is no. Pass `assignment.consent` with the answer of the cookie banner of the project, and warn once at start when `VITRANT_ASSIGNMENT_SECRET` is set and nothing gives consent. [core/delivery/visitor-rules.md](core/delivery/visitor-rules.md#consent) shows the whole path.

#### The manifest and the registry

Your build finds the block schemas and the components, builds the manifest, and writes the registry. A block is a schema file `Name.schema.ts` and a component file `Name` plus your component suffix in the same folder. `componentSuffixes` names the suffix of your framework, such as `.svelte`. The sample uses `.ts`. The block schema format is in [core/content-model.md](core/content-model.md#block-schemas).

File `src/blocks/Hero.schema.ts`:

```ts file=src/blocks/Hero.schema.ts
import type { BlockSchema } from '@vitrant/core'

const schema: BlockSchema = {
  type: 'hero',
  label: 'Hero',
  description: 'The opening of a page: a headline and one button.',
  useWhen: 'Use it once at the top of a page.',
  category: 'layout',
  schemaVersion: 1,
  fields: {
    headline: { type: 'text', required: true, inline: true, max: 120, semantics: { role: 'heading', level: 1 } },
    button: { type: 'link', label: 'Button link', semantics: { role: 'primaryLink' } },
    buttonLabel: { type: 'text', max: 40, label: 'Button label' },
  },
}

export default schema
```

In your project, add `inline: true` to `buttonLabel`, because an editor sees it as the button text. Then put the field annotation on an element that holds only that text, as in [Annotations in edit mode](#annotations-in-edit-mode).

File `src/blocks/Hero.ts`:

```ts file=src/blocks/Hero.ts
import type { Block } from '../block.ts'
import { escapeText } from '../html.ts'

const Hero: Block = ({ node, annotate }) =>
  `<header${annotate()}><h1${annotate('headline')}>${escapeText(node.props['headline'])}</h1></header>`

export default Hero
```

File `src/templates/page.schema.json`:

```json file=src/templates/page.schema.json
{
  "name": "page",
  "label": "Page",
  "schemaVersion": 1,
  "fields": { "title": { "type": "text", "required": true, "max": 120, "semantics": { "role": "heading", "level": 1 } } },
  "root": { "allow": ["hero"] }
}
```

File `scripts/build-manifest.ts`:

```ts file=scripts/build-manifest.ts
import { mkdir, writeFile } from 'node:fs/promises'
import { join, relative, resolve } from 'node:path'
import { imageWidthTable } from '@vitrant/core'
import {
  buildFrontendManifest,
  DEFAULT_EXAMPLES_BASE,
  discoverExampleFiles,
  discoverFrontend,
  formatLintReport,
  generateManifestTypes,
  lintBlocks,
  lintManifest,
  pushManifest,
  serializeManifest,
} from '@vitrant/devkit'

const outDir = resolve('src/generated')
const discovered = await discoverFrontend([resolve('src/blocks'), resolve('src/templates')], { componentSuffixes: ['.ts'] })
const manifest = buildFrontendManifest({
  frontendId: 'acme-web',
  deploymentId: process.env['VITRANT_DEPLOYMENT_ID'] ?? `local-${Date.now()}`,
  discovered,
  examples: { base: DEFAULT_EXAMPLES_BASE, files: await discoverExampleFiles(resolve('public/_vitrant/examples')) },
})

const report = lintManifest(manifest)
console.log(formatLintReport(report))
if (lintBlocks(report)) {
  process.exit(1)
}

const registry = [
  "import { createImageWidthPolicy } from '@vitrant/core'",
  "import { defineBlocks } from '../block.ts'",
  ...discovered.blocks.map((block, index) => `import block${index} from '${relative(outDir, block.componentFile)}'`),
  `export const blocks = defineBlocks({ ${discovered.blocks.map((block, index) => `${JSON.stringify(block.type)}: block${index}`).join(', ')} })`,
  `export const imageWidths = createImageWidthPolicy(${JSON.stringify(imageWidthTable(manifest))})`,
  '',
].join('\n')

await mkdir(outDir, { recursive: true })
await writeFile(join(outDir, 'manifest.json'), serializeManifest(manifest))
await writeFile(join(outDir, 'vitrant-types.ts'), generateManifestTypes(manifest))
await writeFile(join(outDir, 'registry.ts'), registry)

const token = process.env['VITRANT_MANIFEST_TOKEN']
if (process.argv.includes('--push') && token !== undefined) {
  await pushManifest(process.env['VITRANT_API_URL'] ?? '', token, manifest, { activate: true })
}
```

`buildFrontendManifest()` sets `frontend.longTables`, which says that this frontend draws a table of any length. So your table component must draw every row and every column. `tablePlanOf()` keeps them all.

| Name | Required | Default | Effect | Example | Browser-safe |
| --- | --- | --- | --- | --- | --- |
| `VITRANT_DEPLOYMENT_ID` | no | `local-<time>` | The id of this build. | `2f4c9a1` | yes |
| `VITRANT_MANIFEST_TOKEN` | for a push | none | The manifest token of the API. | from your secret store | never |
| `VITRANT_SCHEMA_LOAD_TIMEOUT_MS` | no | `180000` | How long a schema module may take to load. | `300000` | yes |
| `VITRANT_API_URL` | for a push | none | The address of the API. | `https://vitrant.example.com` | yes |

Run the build, then verify it:

```bash
node scripts/build-manifest.ts
```

It prints `Manifest lint: no findings.` and writes `manifest.json`, `vitrant-types.ts`, and `registry.ts` into `src/generated`. Add `--push` to activate the manifest in Vitrant. Then the block shows in the **Blocks** panel of the admin.

In development, call `syncManifestInDevelopment()` after each schema change instead of `pushManifest()`. It pushes only to an API on a loopback address, and it logs the outcome. `affectsManifest(path, blocksDir, templatesDir, componentSuffixes)` tells your file watcher whether a changed file can change the manifest.

You can also use `vitrant-schema`, the command of `@vitrant/devkit`:

```bash
npx --no vitrant-schema collect src/blocks src/templates --out manifest.json --frontend-id acme-web --component-suffix .ts
npx --no vitrant-schema lint manifest.json --strict
npx --no vitrant-schema push manifest.json --api https://vitrant.example.com --frontend-id acme-web --activate
```

The first command prints `Wrote manifest <deploymentId> of frontend "acme-web" with 1 blocks and 1 templates into manifest.json.`

The build must declare how the frontend serves delivery modes, languages, and search. Pass these as `frontend` to `buildFrontendManifest()`. See [core/integration.md](core/integration.md#the-build-discover-collect-and-push).

### Record sources

Read this part when your integration lets a project read records of its own system, for example products, into a `record` field. [core/delivery/records.md](core/delivery/records.md#record-sources) holds the model: the sources, the record step, the endpoint, the form destinations of the frontend, and the event `site.records-changed`. [core/content-model.md](core/content-model.md#record) holds the field. This part says what your adapter wires.

| Part | What you do |
| --- | --- |
| The sources of a project | Read the exports of the project's sources file with `recordSourcesOf(exports, warn)` of `@vitrant/core/server`. The project writes `defineSource()` from the same entry. Find the file with `sourcesFileOf(base, folder, option)` of `@vitrant/devkit`: the first of `sources.ts`, `sources.mts`, `sources.js`, and `sources.mjs` |
| The record step | After the rules about the visitor, call `snapshotRecordStepOf(snapshot, sources, { deadlineMs })`, or `recordStepOf(response, sources, { deadlineMs })` on the answer of `resolve()`. Run it for each request, also for the draft and the previews. Pass `validForSeconds` to `cacheControlWithin(control, seconds)` for the `Cache-Control` of the answer |
| The deadline | Read the option with `recordDeadlineOf(value, optionName)`. The default is 2000 milliseconds, and the range is 100 to 30000 |
| The form destinations of a project | Read the same exports with `formDestinationsOf(exports, warn)` of `@vitrant/core/server`. The project writes `defineFormDestination()` from the same entry. Read them once, as the sources. A framework with no server for the page has none |
| The endpoint | Mount `/_vitrant/extension` and the paths below it with `extensionHandler({ sources, formDestinations, secret, name })`, a function from a Web `Request` to a `Response`. Build it once for the process and pass it the method, the headers, and the raw body of each request as they came, because it checks the call signature and remembers each one-time value. Read the secret with `extensionSecretOf(env)` at start. A server with no secret never builds the handler. `VITRANT_EXTENSION_SECRET` is then unset or empty, as `extensionSecretOf()` reads it. Every request to `/_vitrant/extension` and the paths below it gets 404 with an empty body and `cache-control: no-store`. The server writes one log line, once for the process, that names `VITRANT_EXTENSION_SECRET`. Never pass an empty secret to `extensionHandler()`: it throws for one |
| Several sites | Let the endpoint pass before the step that finds the site. It belongs to the deployment |
| The webhook | Nothing new. Your revalidate route drops the paths of `site.records-changed` like those of `entry.published` |
| The development connection | Call `hostSourcesConnection({ config, token })` of `@vitrant/devkit` in your dev server. The runner reads the form destinations from the sources file too, and the connection answers their calls. `config` is `{ apiUrl, frontendId, environment?, name, file, imageBase? }`, and `token` is `VITRANT_MANIFEST_TOKEN`. The host runs the connection in a child process, because Node loads the sources file with no build step. Call `restart()` when `isSourcesFile()` or `isInSourcesFolder()` says a saved path belongs to the sources, and `setImageBase(origin)` when you know the origin of your dev server (`listenOriginOf(address, secure)` gives it). Call `close()` when the dev server ends. The runner is the entry `@vitrant/devkit/connection-runner`, which the host finds by this name. Never import it |

**A server that cannot pass a Web `Request`.** Some servers give you the method, the path, the headers, and the raw body, but no `Request`. Build the endpoint on `extensionAnswerer({ sources, formDestinations, name })` then. The answerer checks no header, so your code checks the call first. It needs all four checks: a timestamp within 5 minutes, the signature with `verifyExtensionSignature()`, the call signature with `verifyExtensionCallSignature()`, and the one-time value in one `createExtensionCallMemory()` that you build once for the process. Read the operation from the path as the handler does: a GET gives `description`, and a POST ends in `/record-source/search`, `/record-source/get`, or `/form-destination/submit`. When a check fails, answer the one refusal, 401 with the fixed body, and nothing else. Read the secret as the endpoint row says, and mount this only when the secret is set.

```ts
import {
  createExtensionCallMemory,
  EXTENSION_HEADERS,
  extensionAnswerer,
  verifyExtensionCallSignature,
  verifyExtensionSignature,
} from '@vitrant/core/server'

const answer = extensionAnswerer({ sources, formDestinations, name: 'Shop' })
const memory = createExtensionCallMemory() // one memory for the process, not one for each call
const operations = ['record-source/search', 'record-source/get', 'form-destination/submit']
const refused = { status: 401, body: { error: { message: 'The call was refused. Check the signing secret and the clock of this server.' } } }

function operationOf(method: string, path: string): string | undefined {
  const clean = path.replace(/\/+$/, '')
  return method === 'GET' ? 'description' : method === 'POST' ? operations.find((name) => clean.endsWith(`/${name}`)) : undefined
}

async function answerCall(call: { method: string; path: string; headers: Headers; body: string }, secret: string) {
  const operation = operationOf(call.method, call.path)
  const timestamp = call.headers.get(EXTENSION_HEADERS.timestamp) ?? ''
  const signature = call.headers.get(EXTENSION_HEADERS.signature) ?? ''
  const callSignature = call.headers.get(EXTENSION_HEADERS.callSignature) ?? ''
  const fresh = Math.abs(Date.now() - Date.parse(timestamp)) <= 300000
  const signed = verifyExtensionSignature(timestamp, call.body, secret, signature)
  const checked = operation && verifyExtensionCallSignature(callSignature, { method: call.method, operation, body: call.body }, secret)
  if (!operation || !fresh || !signed || !checked || !(await memory.remember(checked.once, checked.until))) {
    return refused
  }
  return answer(operation, operation === 'description' ? undefined : JSON.parse(call.body))
}
```

`answerCall()` gives `{ status, body }`. Send the body as JSON with `cache-control: no-store`. Refuse a body over 256 KiB before you read it. A body that is no JSON gives 422, or 500 for `form-destination/submit`, as the handler does. Run `extensionEndpointProblems()` on this code, see the conformance cases below.

A dev server that is not Node-based, or an extension that is no frontend, uses the command `vitrant-extension` instead. See [The devkit commands](#the-devkit-commands).

#### The conformance cases of the record step and the endpoint

`@vitrant/devkit/conformance` has two sets of frontend cases. Both are data plus a hook, like the checks of the visitor rules. An integration passes when the list of problems is empty. Run both from your tests.

| Check | What the hook does |
| --- | --- |
| `recordStepProblems(hook, cases = RECORD_STEP_CASES)` | The hook gets `{ snapshot, sources, deadlineMs }` and answers `{ snapshot, validForSeconds? }`. It runs your own render step on a page with record places. The cases hold the order of ids, a source that never answers (null at the deadline), an unknown id (null, and a list keeps its place), the smallest `maxAge`, a failed source (null and 30 seconds), a page with no records, a record in the properties, and more than 200 ids |
| `extensionEndpointProblems(hook, tools, cases = EXTENSION_ENDPOINT_CASES)` | The hook gets `{ request: { method, path, headers, body }, sources, formDestinations, secret, name }` and answers `{ status, body }`. Pass `formDestinations` to your endpoint. `tools.sign(timestamp, body, secret)` is `signExtensionCall` of `@vitrant/core/server`. `tools.signCall(timestamp, call, secret, once)` is `extensionCallSignatureOf(timestamp, call, [secret], once)`. Without `signCall` the run gives one problem and no case. The cases hold the description, a signed `search` and `get`, the form destinations (the description, a delivered submission with and without a message, the flag `test`, a message cut at 300 characters, a refusal with 422, a destination that throws with 500 and no error text, an unknown id with 404, and a body that is no submission with 500), and the one refusal for each wrong call, such as a wrong signature, a stale timestamp, a missing or wrong call signature, the same call sent a second time, a wrong method or path, and a body over 256 KiB. Keep one endpoint, with its memory of one-time values, for all calls of a run. The case `no-secret` passes when every call gets either 404 with an empty body or the one refusal |

The types of the hooks are `RecordStepHook`, `RecordStepInput`, `RecordStepOutcome`, `RecordStepCase`, `ExtensionEndpointHook`, `ExtensionEndpointInput`, `ExtensionEndpointOutcome`, `ExtensionEndpointTools`, `ExtensionEndpointSignedCall`, and `ExtensionEndpointCase`. Build the sources of the hook through your own wiring, so the test shows that your integration keeps no rule of its own.

#### The devkit commands

The package `@vitrant/devkit` has the command `vitrant-extension`. Both commands need Node 24.24.0 or later.

```bash
export VITRANT_DEVELOPMENT_KEY=vxd_...
vitrant-extension dev --api https://vitrant.example.com --target http://localhost:4500
export VITRANT_EXTENSION_SECRET=<the secret>
vitrant-extension check https://products.example.com/vitrant
```

- `dev` holds a development connection and passes each call of Vitrant to your local server. `--api` is required. The key comes from `VITRANT_DEVELOPMENT_KEY` or `--key`, and starts with `vxd_`. `--target` is `http://localhost:4500`. The description is read from `GET <target>`, and `search` and `get` go to `POST <target>/record-source/<operation>`. A form submission goes to `POST <target>/form-destination/submit`. With `VITRANT_EXTENSION_SECRET` or `--secret`, each call is signed as Vitrant signs it. A target that restarts is read again within 2 seconds. Ctrl+C exits 0.
- `check <url>` tests an address against the contract of extensions and needs no Vitrant. It needs the secret. It prints one line per check, and it exits 0 only when no check failed, 1 when a check failed or the secret is missing, and 2 for wrong arguments.
- A custom adapter can call the same code: `extensionCommand(argv, env, output, signal?)`, `runExtensionDev(options)`, and `checkExtension({ url, secret, fetch?, now? })`, which returns findings `{ check, status: 'pass' | 'fail' | 'note', message }`.

### Generated types for your framework

Read this part when block components must have typed props.

`generateManifestTypes(manifest)` returns the source text of one TypeScript module. The sample build writes it to `src/generated/vitrant-types.ts`. For each block `<Name>` it has `<Name>Props`, `<Name>Slots`, `<Name>SlotName`, `<NAME>_SLOT_TYPES`, and `<Name>Block`. The field type table is in [core/content-model.md](core/content-model.md#generated-types-and-json-schemas).

Give your framework a typed way to declare a block. This helper types the props of one block type. File `src/typed-block.ts`:

```ts file=src/typed-block.ts
import type { ProjectedNode } from '@vitrant/core'
import type { Block, BlockProps } from './block.ts'
import type { BlockTypeMap } from './generated/vitrant-types.ts'

export function typedBlock<Type extends keyof BlockTypeMap>(
  render: (props: BlockProps & { readonly node: ProjectedNode & { readonly props: BlockTypeMap[Type]['props'] } }) => string,
): Block {
  return (props) => render(props as never)
}
```

A required prop can still be missing in a draft. Keep your guards.

For a template language that is not TypeScript, read the manifest JSON and write the types of your language from `manifest.blocks[].fields`. For editor help in JSON schema files, `jsonSchemaTemplates(() => manifest)` returns files with `filename` and `getContents()` to write into your build output.

### Budgets and example images

Read this part when blocks are heavy, or editors need pictures of blocks.

A block schema can raise its allowance with `budget: { scriptBytes?, styleBytes?, renderMs?, justification? }`. A budget without `justification` stops the build with the lint rule `budget-without-justification`. The packages measure no budget. Keep the visitor page free of adapter script. The render files of your adapter run on the server. Only the code for forms, embeds, and your own blocks runs in the browser.

An example image shows a block in the **Blocks** panel. Put a `.webp` or `.png` file into your public folder at `_vitrant/examples/`. The file name is the block type with every `/` replaced by `__`, and `exampleFileStem(type)` returns it. `discoverExampleFiles(directory)` lists the files, and `buildFrontendManifest()` writes the address of each into the manifest, as the sample build does. Your server must serve the folder at `/_vitrant/examples/`. For an app below a base path, put the base path in front of `DEFAULT_EXAMPLES_BASE`. An internal block gets no image.

To make the images, open the harness for each block type and take a screenshot of the block element.

To verify, build, and search `manifest.json` for `"example": "/_vitrant/examples/`.

### Ship your adapter

Read this part when other projects will install your adapter.

#### Package shape

The sample package has two entry points. `.` holds code for server and browser. `./server` holds code that reads content, which imports `@vitrant/core/server`.

File `src/index.ts`:

```ts file=src/index.ts
export * from './block.ts'
export * from './edit-page.ts'
export * from './edit-view.ts'
export * from './harness-page.ts'
export * from './html.ts'
export * from './morph.ts'
export * from './render.ts'
export * from './rich-text.ts'
```

File `src/server.ts`:

```ts file=src/server.ts
export * from './server-page.ts'
```

File `tsconfig.build.json`:

```json file=tsconfig.build.json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "noEmit": false,
    "rootDir": "src",
    "outDir": "dist",
    "declaration": true,
    "rewriteRelativeImportExtensions": true
  },
  "include": ["src/index.ts", "src/server.ts"]
}
```

```bash
npm run build
```

The folder `dist` then holds JavaScript and type declarations.

#### Dependencies and versions

- Always list your framework in `peerDependencies`, so the site uses one copy of it.
- Always list `@vitrant/core` in `dependencies`, with a caret range.
- Never list `@vitrant/devkit` in `dependencies` when only your build and your tests import it, because it is a development tool.
- Always upgrade `@vitrant/core` and `@vitrant/devkit` together, to the same version, because `@vitrant/devkit` pins one version of the core.

The edit page and the admin agree on a protocol version at the start. Your adapter has no code for it. `createEditSession()` offers the versions of `SUPPORTED_PROTOCOL_VERSIONS`, which are the current one and the one before it. A site must be built and deployed again after a package upgrade, because the build holds the adapter code. See [core/overview.md](core/overview.md#versions-and-compatibility).

#### The handshake

| Step | Direction | Message |
| --- | --- | --- |
| 1 | page to admin | `vitrant.handshake.offer`, again every 400 ms, up to 50 times |
| 2 | admin to page | `vitrant.handshake.accept` with one version and the capabilities, or `vitrant.handshake.reject` |
| 3 | admin to page | `vitrant.tree.replace` |
| 4 | page to admin | `vitrant.tree.ack`, `vitrant.status.ready`, `vitrant.rects.report`, after `reportRendered()` |

The window transport accepts a message only from the parent window and from an allowed origin.

#### No visitor-visible element

Your adapter renders no element that a visitor can see or that styles the page. In production the page holds only the markup of the project components. `adapterMarkupProblems()` from `@vitrant/devkit/conformance` finds three kinds of traces in the `body` of a page:

- a class that starts with `vitrant-`
- an attribute that starts with `data-vitrant-`
- an inline style that sets more than custom properties or `display: none`

File `test/markup.test.ts`:

```ts file=test/markup.test.ts
import { adapterMarkupProblems, contextEchoTree, mountContext, nestedTree } from '@vitrant/devkit/conformance'
import { expect, it } from 'vitest'
import { htmlOf } from './adapter-under-test.ts'
import { fixtureBlocks } from './fixture-blocks.ts'

it('writes no adapter markup into a production page', () => {
  const input = { roots: [...nestedTree(), ...contextEchoTree()], context: mountContext('production') }
  expect(adapterMarkupProblems(htmlOf(fixtureBlocks, input, input.roots))).toEqual([])
})
```

Run this check on pages of your sample site too. File `scripts/check-markup.ts`:

```ts file=scripts/check-markup.ts
import { adapterMarkupProblems } from '@vitrant/devkit/conformance'

const answer = await fetch('http://localhost:3000/')
console.log(adapterMarkupProblems(await answer.text()))
```

The output is `[]`.

If a project component needs an inline style, name its class in `styleAllowedOn`.

Also check the preview and language rules of the pages with `previewNoticeProblems()`, `sitePreviewProblems()`, and `pageLanguageProblems()`. [core/integration.md](core/integration.md#markup-rules-and-how-to-check-them) tells when to run them.

#### Checklist before a release

1. `npm run typecheck` prints nothing.
2. `npm test` shows every case passed and none skipped.
3. The edit page opens in the admin, and you can select, type, drag, and right-click.
4. A published page has no `data-vitrant-*` attribute.
5. The server log shows a thrown block, and the page still shows its other blocks.
6. Open your sample site in every language of the site. A language without words of your own shows the words of the default language. Dates, numbers, and currencies follow the language and the country of the page.
7. On the pages of your sample site, no word breaks inside a heading, button, label, or link at any width from 360 px to 1920 px. Set `hyphens: auto` only on body text in a language that needs it, with a `:lang()` selector such as `:lang(de)`. Never set it on a heading, button, label, or link.

## Troubleshooting

Read this when a test fails, the build stops, or the canvas does not work. The messages of single conformance cases are in [The conformance suite](#the-conformance-suite) and [Hydration](#hydration).

### Messages of the conformance suite

| Message | Cause | Fix |
| --- | --- | --- |
| `No "vitrant.handshake.offer" message arrived within 2000ms.` | `mount()` created no session for the transport of the input. | Call `createEditSession()` when `input.transport` exists. |
| `No "vitrant.tree.ack" message arrived within 2000ms.` | The adapter did not call `reportRendered()`, or the render threw. | Subscribe to the session and report after each render. |
| `No "vitrant.status.ready" message arrived within 2000ms.` | The same. | The same. |
| `No "vitrant.rects.report" message arrived within 2000ms.` | No `reportRendered()`, or `root` is not the container of the blocks. | Give the session the container as `root`. |
| `<label>: expected "<expected>", got "<actual>".` | A comparison of a case failed. The label is in the case table. | Compare the two values. |
| `The adapter "<name>" has no hydrate function.` | A hydration helper ran on an adapter without `hydrate`. | Add `hydrate`, or do not call the helper. |
| `Unknown conformance case ids: <ids>.` | `only` names a case that does not exist. | Use the ids of the case tables. |
| `The conformance run selected no active cases.` | `only` or `cases` is empty. | Pass at least one id. |
| `The adapter was unmounted.` | The sample throws this when a case uses an unmounted adapter. | Do not share one mounted adapter between tests. |

A case can pass alone and fail in the full run. Then look for state that stays between mounts, such as a listener that `unmount()` does not remove.

### Messages of the edit session

The session sends these to the admin as `vitrant.status.error` with a code.

| Code | Message | Cause | Fix |
| --- | --- | --- | --- |
| `block-failed` | `Block "<type>" failed to render: <message>` | You reported a thrown block. | Fix the block. It must render with each value empty. |
| `inline-target-missing` | `Field "<field>" of occurrence "<id>" is not an editable inline element.` | No element with the field annotation, or the node is not editable. | Add the field annotation. |
| `unsupported-protocol` | `Protocol version <version> was not negotiated. Supported: 1, 2.` | A message of another protocol version arrived. | Use packages of one release. |
| `patch-rejected` | `Revision <r> skips <next>.`, `Revision <r> is not after <current>.`, or `A patch arrived before the first tree.` | A patch did not fit the tree. The admin then sends the whole tree. | Nothing, unless it repeats. |
| `invalid-message` | the validation problems | A message did not match its schema. | Use packages that match the version of the install. |

A stale patch that the page already applied is ignored without a message.

### The status line of the edit page

`describeSessionState(state, framed)` returns these texts.

| Message | Cause | Fix |
| --- | --- | --- |
| `This page is the editing surface. Open it from the admin.` | The page is not in a frame. | Open it from the admin. |
| `Waiting for the admin. Open this page from the editor.` | No answer yet. | Wait. Then check the admin origins. |
| `No admin answered. Open this page from the editor.` | 50 offers got no answer. | Add the admin origin to `VITRANT_ADMIN_ORIGINS`. |
| `The admin refused this frontend: <reason>.` | `no-common-version`, `origin-not-allowed`, or `deployment-mismatch`. | Upgrade, fix the origin, or deploy the current build. |
| `Connected. Waiting for the page.` | The admin did not send a tree yet, or `reportRendered()` was never called. | Check your subscription. |
| empty | The page is ready. | None. |

### Problems in the canvas

| What you see | Cause | Fix |
| --- | --- | --- |
| Blocks show but a click selects nothing | No block annotation. | Put `annotate()` on the root element of each block. |
| Outlines sit at the wrong place | `reportRendered()` runs before the DOM changed. | Call it after the update of your framework. |
| **Edit photo** says `The page does not mark this picture. This view cannot show where the picture sits on the page. Ask your developer to mark it.` | The element that shows the image field has no field annotation, so `collectRects()` reports no rect for the field. | Put `annotationAttributes(node, mode, field)` on the `img`. See [Field marks on media](#field-marks-on-media). |
| Typing stops after a few letters | The field element is replaced at each render. | Key list items by `occurrenceId`. Keep the element. |
| Typed text appears twice | Your component keeps its own copy of the value. | Render from the node only. |
| An empty slot takes no block | No slot annotation, or the slot element is not rendered when empty. | Render the slot element in edit mode. |
| A link opens in the canvas | A script of the page navigates on `pointerdown` or `mousedown`. | Do not navigate in edit mode. |
| The canvas stays empty | A CSP or `X-Frame-Options` header stops the frame, or the admin origin is missing. | Send the headers of [Edit mode](#edit-mode-on-the-edit-session). |
| Images are broken in a draft | The environment has no `assetToken`. | Pass `state.assetToken`. |
| Internal links are missing in a draft | The environment has no `links`. | Pass `state.links`. |

### Messages of the build

| Message | Cause | Fix |
| --- | --- | --- |
| `Block "<type>" has the schema <file> but no component <names>.` | No component file next to the schema. | Add the file, or fix `componentSuffixes`. |
| `Block "<type>" has the schema <file> and more than one component: <files>. Keep one of them.` | Two component files have the base name. | Keep one. |
| `Schema files could not be loaded:` | Node cannot import a schema module. | Remove framework imports, path aliases, and `enum` from schema modules. |
| `Schema files are not valid:` | A schema breaks a rule. | Read the lines below the message. |
| `The API refused the manifest with status <status>.` | The push failed. | Read the report that follows. |
| `VITRANT_MANIFEST_TOKEN is not set. Set it to the manifest token of the API.` | The push command has no token. | Set the variable. |
| `The Vitrant module needs at least one admin origin. Set "adminOrigins" or VITRANT_ADMIN_ORIGINS.` | The list of origins is empty. | Set one of the two. |
| `"<entry>" is not a usable origin allowlist entry. Use the form "https://host[:port]".` | An origin has a path or a wildcard. | Write the origin only. |
| `The transport needs at least one allowed origin.` | `allowedOrigins` is empty. | Pass the admin origins to the page. |
| `An image of the block "<type>" asks for the widths <widths>, which the API refuses with 400. ...` | A width that no schema declares. | Add the width to `breakpoints` of the block. |

## API reference

Read this when you need the exact name, signature, or default. Each part lists the names that an adapter author uses. The type declarations of the packages hold every other name.

### @vitrant/devkit/conformance

```ts
interface MountContext {
  readonly siteId: SiteId
  readonly locale: string
  readonly route: string
  readonly renderMode: RenderMode
  readonly headings?: readonly SnapshotHeading[]
  readonly properties?: Readonly<Record<string, unknown>>
  readonly experiments?: Readonly<Record<string, string>>
}

interface MountInput {
  readonly roots: readonly ProjectedNode[]
  readonly context: MountContext
  readonly transport?: Transport
  readonly links?: Readonly<Record<string, string>>
  readonly assets?: Readonly<Record<string, AssetResolution>>
}

interface MountedAdapter {
  html(): string
  readonly root?: Element
  replaceTree(roots: readonly ProjectedNode[]): Promise<void>
  applyPatch(patch: TreePatch): Promise<void>
  rects(): readonly RectReport[]
  unmount(): void
}

interface HydratedAdapter extends MountedAdapter {
  readonly serverElements: readonly Element[]
  hydrationProblems(): readonly string[]
}

interface AdapterUnderTest {
  readonly name: string
  readonly capabilities?: readonly string[]
  readonly frameworkAttributes?: readonly string[]
  mount(input: MountInput): Promise<MountedAdapter>
  renderToString(input: MountInput): Promise<string>
  hydrate?(input: MountInput, serverHtml: string): Promise<HydratedAdapter>
}
```

#### Running the suite

| Name | Signature | Notes |
| --- | --- | --- |
| `CONFORMANCE_CASES` | `readonly ConformanceCase[]` | The 37 cases. |
| `LONG_TABLE_CASES` | `readonly ConformanceCase[]` | The 4 [long table cases](#long-table-cases). |
| `registerConformanceSuite` | `(adapter, runner: { describe, it, skip }, cases = CONFORMANCE_CASES) => void` | `skip` receives the name of a skipped case. |
| `runConformanceSuite` | `(adapter, options?: { cases?, only? }) => Promise<SuiteResult>` | Runs without a test runner. Throws for unknown ids and an empty selection. |
| `withMounted` | `(adapter, input, body) => Promise<T>` | Mounts, runs `body`, unmounts. For your own tests. |
| `withHydrated` | `(adapter, input, serverHtml, body) => Promise<T>` | The same with `hydrate`. |
| `mountedHtml` | `(adapter, input) => Promise<string>` | The markup of one mount. |

File `test/simple-markup.ts`:

```ts file=test/simple-markup.ts
import { type AdapterUnderTest, mountContext, mountedHtml, simpleTree } from '@vitrant/devkit/conformance'

export function simpleMarkup(adapter: AdapterUnderTest): Promise<string> {
  return mountedHtml(adapter, { roots: simpleTree(), context: mountContext('production') })
}
```

#### Your own cases

| Name | Signature | Notes |
| --- | --- | --- |
| `defineCase` | `(definition) => ConformanceCase` | A case with `id`, `title`, `requirement`, `run(adapter)`, and optional `skipReason`. |
| `definePendingCase` | `(definition) => ConformanceCase` | A case that is listed and not run, with `pendingReason`. |
| `skipReasonOf` | `(testCase, adapter) => string \| undefined` | Why a case does not run for an adapter. |
| `CASE_STATUSES` | `readonly string[]` | The status values of a case. |
| `check` | `(condition, message) => void` | Throws `ConformanceFailure` when the condition is false. |
| `checkEqual` | `(actual, expected, label) => void` | Throws with the two values as JSON. |
| `ConformanceFailure` | class | The error of a failed check. |

Pass your cases as the third argument: `registerConformanceSuite(adapter, runner, [...CONFORMANCE_CASES, myCase])`.

#### Fixtures

| Name | Meaning |
| --- | --- |
| `CONFORMANCE_BLOCK_TYPES` | Keys `text`, `container`, `throws`, `contextEcho`, `propertyEcho`, `experimentsEcho`, `linkEcho`, `assetEcho`. |
| `CONFORMANCE_BLOCKS` | The 8 block schemas. |
| `LONG_TABLE_BLOCK_TYPE`, `LONG_TABLE_BLOCK`, `LONG_TABLE_NODE_ID`, `LONG_TABLE_ROW_COUNT` | The block of the long table cases, its schema, its node id, and 1,000. |
| `longTable()`, `longTableRow(name)`, `longTableTree(value?)`, `longTableCountText(value)`, `longTableRowNames(html)` | The table, one row, the tree, the text the block must print, and the names of the rows in the markup. |
| `ANNOTATION_ATTRIBUTES` | The same object as in `@vitrant/core`. |
| `RESOLUTION_ATTRIBUTES` | `{ href: 'href', rel: 'rel', external: 'data-external' }` |
| `FIXTURE_ENTRY_ID` | The entry id for `applyTreePatch()`. |
| `FIXTURE_VARIANT_ID`, `UNKNOWN_BLOCK_TYPE`, `fixtureIds` | Ids and the unknown type of the trees. |
| `textNode(id, body)`, `containerNode(id, items, title?)` | Build stored nodes. Project them with `projectPlain()`. |
| `simpleTree`, `simpleTreeWithContainer`, `nestedTree`, `emptySlotTree` | Projected trees for rendering. |
| `unknownBlockTree`, `throwingTree`, `contextEchoTree`, `duplicateReferenceTree`, `unresolvedReferenceTree`, `hiddenTree`, `provisionalTree` | Trees for the edge cases. |
| `propertyEchoTree`, `experimentsEchoTree`, `whitespaceTree`, `hydrationTree`, `linkTree`, `assetTree` | Trees for single cases. |
| `replacementForPlacement(placementId)` | The new content of one variant placement. |
| `mountContext(renderMode)` | Site `conformance-site`, language `en`, route `/conformance`. |
| `contextHeadings()`, `contextProperties(title?)`, `contextExperiments(arm?)`, `experimentsEchoText(experiments)` | Context values of the fixtures. |
| `WHITESPACE_FIXTURES`, `HYDRATION_TEXTS` | The texts of the parity cases. |
| `LINK_FIXTURES`, `ASSET_FIXTURES`, `linkTable`, `assetTable` | The expected link and asset results and their tables. |

#### Comparing markup

| Name | Signature | Notes |
| --- | --- | --- |
| `normalizeHtml` | `(html, options?: { ignoredAttributes? }) => string` | Equal results for markup that differs only in form. |
| `textNodesOf`, `containsText` | read the texts of markup | |
| `escapeText`, `escapeAttribute` | `(value: string) => string` | The escaping the suite expects. |
| `countAttribute`, `attributeValues`, `openingTags`, `elementsWithAttribute` | find attributes and tags in markup | |
| `blockElements` | `(html, occurrenceAttribute, fieldAttribute, slotAttribute = 'data-vitrant-slot')` | The elements that carry a block annotation. |

#### Page checks

Each returns a list of problems. An empty list means a pass.

| Name | Signature | Checks |
| --- | --- | --- |
| `adapterMarkupProblems` | `(html, options?: { styleAllowedOn? })` | No `vitrant-` class, no `data-vitrant-` attribute, no styling inline style. |
| `previewNoticeProblems` | `(html, pageUrl)` | A preview has a link to `/_vitrant/leave-preview?to=<path>`. `LEAVE_PREVIEW_PATH` holds the path. |
| `sitePreviewProblems` | `(html, pageUrl)` | Links and forms of a site preview stay below `/_vitrant/site-preview`. |
| `pageLanguageProblems` | `(html, { locale, canonical, hreflang?, alternates? })` | The `lang` attribute, the canonical link, and the alternate links. |
| `siteResolutionProblems` | `(resolve, cases = SITE_RESOLUTION_CASES) => Promise<string[]>` | For a deployment of several sites. `resolve` receives `{ entries, overrides?, request }` and returns `{ siteId, country?, prefix, path }` or `undefined`. |
| `visitorRuleProblems` | `(hook, tools, cases = VISITOR_RULE_CASES) => Promise<string[]>` | For visitor rules. `hook` renders `{ snapshot, request, config }` and returns `{ status, html, payloads, cacheControl, setCookie, varianceKey? }`. `tools.signedAssignmentCookie` signs the cookie. Pass `signedAssignmentCookie` of `@vitrant/core/server`. |

| `recordStepProblems` | `(hook, cases = RECORD_STEP_CASES) => Promise<readonly string[]>` | The record step. See [Record sources](#record-sources) |
| `extensionEndpointProblems` | `(hook, { sign, signCall }, cases = EXTENSION_ENDPOINT_CASES) => Promise<readonly string[]>` | The endpoint `/_vitrant/extension` |

`ADAPTER_CLASS_PREFIX`, `ANNOTATION_ATTRIBUTE_PREFIX`, `SITE_RESOLUTION_CASES`, `VISITOR_RULE_CASES`, `VISITOR_RULE_PAGE`, and the `VISITOR_RULE_*` values are exported for your own checks.

File `test/preview-page-problems.ts`:

```ts file=test/preview-page-problems.ts
import { pageLanguageProblems, previewNoticeProblems } from '@vitrant/devkit/conformance'

export function previewPageProblems(html: string): readonly string[] {
  return [
    ...previewNoticeProblems(html, 'https://www.example.com/about'),
    ...pageLanguageProblems(html, { locale: 'en', canonical: 'https://www.example.com/about' }),
  ]
}
```

`en` is an example. Pass the language of the page that you check.

#### Types of the suite

```ts
interface ConformanceCase {
  readonly id: string
  readonly title: string
  readonly requirement: string
  readonly status: CaseStatus
  readonly pendingReason?: string
  readonly skipReason?: (adapter: AdapterUnderTest) => string | undefined
  readonly run: (adapter: AdapterUnderTest) => Promise<void>
}

type CaseStatus = 'active' | 'pending'

interface TestRunner {
  readonly describe: (name: string, body: () => void) => void
  readonly it: (name: string, body: () => Promise<void>) => void
  readonly skip: (name: string, body: () => Promise<void>) => void
}

interface RunOptions {
  readonly cases?: readonly ConformanceCase[]
  readonly only?: readonly string[]
}

interface CaseFailure {
  readonly id: string
  readonly error: string
}

interface CaseSkip {
  readonly id: string
  readonly reason: string
}

interface SuiteResult {
  readonly adapter: string
  readonly passed: readonly string[]
  readonly failed: readonly CaseFailure[]
  readonly pending: readonly string[]
  readonly skipped: readonly CaseSkip[]
  readonly complete: boolean
  readonly conformant: boolean
}
```

`complete` is true when `only` is not set. `conformant` is true when `complete` is true and `failed` is empty.

#### Types of the fixtures and the markup helpers

```ts
type ConformanceBlockType = (typeof CONFORMANCE_BLOCK_TYPES)[keyof typeof CONFORMANCE_BLOCK_TYPES]

interface WhitespaceFixture {
  readonly label: string
  readonly body: string
}

type ResolutionAttributes = Readonly<Partial<Record<'href' | 'rel' | 'data-external', string>>>

interface LinkFixture {
  readonly label: string
  readonly link: LinkRef
  readonly attributes: ResolutionAttributes
}

interface AssetFixture {
  readonly label: string
  readonly asset: AssetRef
  readonly width?: number
  readonly format?: AssetFormat
  readonly attributes: ResolutionAttributes
}

interface NormalizeOptions {
  readonly ignoredAttributes?: readonly string[] | undefined
}

type ElementAttributes = Readonly<Record<string, string>>

interface OpeningTag {
  readonly name: string
  readonly attributes: ElementAttributes
}
```

`openingTags()` returns `OpeningTag[]`. `elementsWithAttribute()` and `blockElements()` return `ElementAttributes[]`. `LinkRef`, `AssetRef`, and `AssetFormat` come from `@vitrant/core`.

#### Types of the page checks

```ts
interface AdapterMarkupOptions {
  readonly styleAllowedOn?: readonly string[]
}

interface ExpectedAlternate {
  readonly hreflang: string
  readonly href: string
}

interface PageLanguage {
  readonly locale: string
  readonly canonical: string
  readonly hreflang?: string
  readonly alternates?: readonly ExpectedAlternate[]
}
```

`styleAllowedOn` lists class names. An element with one of these classes can carry an inline style.

#### Types of the site resolution check

```ts
type SiteResolutionHook = (input: SiteResolutionInput) => ResolvedSiteAnswer | undefined | Promise<ResolvedSiteAnswer | undefined>

interface SiteResolutionInput {
  readonly entries: readonly SiteAddressEntry[]
  readonly overrides?: SiteOverrides
  readonly request: SiteResolutionRequest
}

interface SiteResolutionRequest {
  readonly host: string
  readonly path: string
  readonly protocol?: 'http' | 'https'
}

interface ResolvedSiteAnswer {
  readonly siteId: string
  readonly country?: string
  readonly prefix: string
  readonly path: string
}

interface SiteResolutionCase {
  readonly id: string
  readonly title: string
  readonly entries: readonly SiteAddressEntry[]
  readonly overrides?: SiteOverrides
  readonly request: SiteResolutionRequest
  readonly expected: ResolvedSiteAnswer | null
}
```

`SiteAddressEntry` and `SiteOverrides` come from `@vitrant/core`.

#### Types of the visitor rule check

```ts
type VisitorRuleHook = (input: VisitorRuleInput) => ServedVisitorPage | Promise<ServedVisitorPage>

interface VisitorRuleInput {
  readonly snapshot: EntrySnapshot
  readonly request: VisitorRuleRequest
  readonly config: VisitorRuleConfig
}

interface VisitorRuleRequest {
  readonly headers: Readonly<Record<string, string>>
  readonly query: Readonly<Record<string, string>>
  readonly cookies: Readonly<Record<string, string>>
}

interface VisitorRuleConfig {
  readonly mode: 'live' | 'preview'
  readonly now: Date
  readonly secrets: readonly string[]
  readonly seed: string
  readonly consent: boolean
  readonly trustedProxy: boolean
  readonly countryHeader: string
  readonly secure: boolean
  readonly deliveryMode: DeliveryMode
  readonly revalidateSeconds: number
  readonly viewAs?: SignalSet
}

interface ServedVisitorPage {
  readonly status: number
  readonly html: string
  readonly payloads: readonly string[]
  readonly cacheControl: string | undefined
  readonly setCookie: string | undefined
  readonly varianceKey?: string
}

interface VisitorRuleTools {
  readonly signedAssignmentCookie: (seed: string, entries: Readonly<Record<string, string>>, secret: string, now: Date) => string
}

interface VisitorRuleCase {
  readonly id: string
  readonly title: string
  readonly snapshot: EntrySnapshot
  readonly request: Partial<VisitorRuleRequest>
  readonly config?: Partial<VisitorRuleConfig>
  readonly held?: Readonly<Record<string, string>>
  readonly expected: {
    readonly visible: readonly string[]
    readonly hidden: readonly string[]
    readonly varianceKey?: string
    readonly cacheControl: string
    readonly setsCookie: boolean
    readonly clearsCookie?: boolean
  }
}
```

`EntrySnapshot` and `SignalSet` come from `@vitrant/core`. `DeliveryMode` comes from `@vitrant/core`. `payloads` holds each data payload that the visitor receives beside the HTML. The check searches the payloads for hidden texts too.

The cases use these values. Your hook receives the matching ones in `config` and `request`.

| Name | Value | Meaning |
| --- | --- | --- |
| `VISITOR_RULE_SECRET` | `'conformance-secret-made-up-for-the-cases'` | The signing secret of the cases. Never use it on a real site. |
| `VISITOR_RULE_COUNTRY_HEADER` | `'x-conformance-country'` | The request header that holds the country. |
| `VISITOR_RULE_NOW` | `2026-10-27T10:00:00.000Z` as a `Date` | The time of a request. |
| `VISITOR_RULE_SEED_A`, `VISITOR_RULE_SEED_B` | 32 times `0`, 32 times `1` | Visitor seeds that get the first part and the second part. |
| `VISITOR_RULE_EXPERIMENT` | `'hero-test'` | The id of the experiment of the fixture page. |
| `VISITOR_RULE_EXPERIMENT_SEED` | 32 times `5` | The seed of the experiment. It must never reach the visitor. |
| `VISITOR_RULE_ARM_A`, `VISITOR_RULE_ARM_B` | `'aaaaaaaa'`, `'bbbbbbbb'` | The ids of the two parts. |
| `VISITOR_RULE_ASSIGNMENT_COOKIE` | `'vitrant_assignment'` | The name of the assignment cookie. |
| `VISITOR_RULE_TEXTS` | `Record<string, string>` | The marker texts that a case expects as visible or hidden. |

### Edit session names of @vitrant/core

#### The edit session

```ts
interface EditSessionOptions {
  readonly transport: Transport
  readonly frontendId: string
  readonly deploymentId: string
  readonly route: string
  readonly root: Element | Document
  readonly window: Window
  readonly capabilities?: readonly string[]
  readonly surface?: 'page' | 'board'
  readonly versions?: readonly number[]
  readonly retryMs?: number
  readonly maxAttempts?: number
}
```

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `transport` | `Transport` | required | The channel to the admin. |
| `frontendId`, `deploymentId` | `string` | required | Name your frontend and build in the offer. |
| `route` | `string` | required | The content path, sent with `vitrant.status.ready`. A later path comes as `store.state.path`. |
| `root` | `Element \| Document` | required | Where the blocks are. Rectangles and fields are read from it. |
| `window` | `Window` | required | For scroll and size events. |
| `capabilities` | `string[]` | all but `board` | What the page offers. |
| `surface` | `'page' \| 'board'` | `page` | `board` is for the design tool of the theme library only. |
| `versions` | `number[]` | `SUPPORTED_PROTOCOL_VERSIONS` | The protocol versions of the offer. |
| `retryMs` | `number` | `400` | The wait between offers. |
| `maxAttempts` | `number` | `50` | The number of offers. |

| Member of `EditSession` | Signature | Effect |
| --- | --- | --- |
| `state` | `{ handshake, edit, inline, ready }` | The current state. |
| `store` | `EditStore` | `store.state` holds the tree and its tables. |
| `subscribe` | `((roots, state) => void) => unsubscribe` | Each new tree. Not called at once. |
| `onState` | `((state) => void) => unsubscribe` | Each change of the session state. |
| `reportRendered` | `() => void` | Call after the DOM changed. |
| `reportError` | `({ code, message, occurrenceId? }) => void` | Sends `vitrant.status.error`. |
| `reportUnknownBlocks` | `(type, occurrenceIds) => void` | Sends `vitrant.status.unknown-block`. |
| `board` | `BoardChannel` | The design tool of the theme library. A custom frontend does not use it. |
| `dispose` | `() => void` | Removes listeners and closes the transport. |

`EditState` has `entryId`, `revision`, `roots`, `links`, `assets`, `assetToken`, `properties`, `experiments`, `settings?`, `viewAs`, `path?`, and `presence`. `path` is the path that the page has now, after somebody moved or renamed it. Render with `state.path ?? route`.

Other names of the session: `blockFailure(error, node)` builds the error report. `describeSessionState(state, framed)` returns the status text. `capabilitiesForSurface(surface)`, `DRAG_CAPABILITY`, and `SESSION_ERROR_CODES` (`invalidMessage`, `unsupportedProtocol`, `patchRejected`, `inlineTargetMissing`, `blockFailed`). `pinField(roots, target, value)` and `touchesOnlyPinnedField(patches, nodeId, field)` keep a typed field stable, and the session calls them.

File `src/watch-status.ts`:

```ts file=src/watch-status.ts
import { describeSessionState, type EditSession } from '@vitrant/core'

export function watchStatus(session: EditSession, element: Element): () => void {
  return session.onState((state) => {
    element.textContent = describeSessionState(state, true)
  })
}
```

#### Transports

| Name | Signature | Notes |
| --- | --- | --- |
| `Transport` | `{ send(envelope), subscribe(listener), close() }` | `subscribe` returns an unsubscribe function. |
| `createWindowTransport` | `({ self, peer, allowedOrigins, peerOriginHint?, takesLastWords? }) => Transport` | Accepts messages from `peer` and an allowed origin only. Throws without an origin. `takesLastWords` is for the admin side only. Leave it out. |
| `parentOriginHint` | `(window) => string \| undefined` | The origin of the parent, when the browser tells it. |
| `createMemoryTransportPair` | `() => { admin, frontend }` | For tests and the harness. |

#### Annotations, patches, and state

| Name | Signature | Notes |
| --- | --- | --- |
| `annotationAttributes` | `(node, renderMode, field?) => Record<string, string>` | `{}` outside edit mode. |
| `slotAttributes` | `(node, renderMode, slot) => Record<string, string>` | `{}` outside edit mode. |
| `unknownBlockAttributes`, `unresolvedAttributes` | `(node, renderMode) => Record<string, string>` | Call in edit mode only. |
| `blockErrorAttributes` | `(node, renderMode, error) => Record<string, string>` | Call in edit mode only. |
| `unresolvedSentence` | `(reason) => string` | The text of the broken variant placeholder. |
| `readAnnotation` | `(element) => { occurrenceId, nodeId, field?, slot?, editable } \| undefined` | Reads the attributes back. |
| `annotatedAncestor`, `elementOf` | `(target) => Element \| undefined` | For your own edit page tools. |
| `isElement`, `isDocument`, `isHiddenNode`, `errorMessage` | small tests | |
| `EDIT_PAGE_STYLES` | `string` | Add to the edit page. Shows empty slots and fields. An empty slot element gets `display: block` and a minimum height of 40 px, and no width. |
| `placeholderStyles`, `PLACEHOLDER_STYLE_ATTRIBUTE` | `(roots, placeholders) => string` | The session adds these styles itself. |
| `applyTreePatch` | `(roots, patch, entryId) => Result<roots, { code, message }>` | For your tests. The session applies patches itself. |
| `replaceReferenceContent` | `(roots, occurrenceId, nodes) => Result` | One variant placement. Codes `occurrence-not-found`, `not-a-reference`. `PATCH_ERROR_CODES` lists them. |
| `growingRows` | `({ table, draw }) => GrowingRows \| undefined` | `update(rows) => RowPart[]`, `drawn()`, `growing`, `dispose()`. Options: `GrowingRowsOptions`. See [Long tables in edit mode](#long-tables-in-edit-mode). |
| `createEditStore` | `() => EditStore` | `state`, `replace()`, `patch()`, `setPresence()`, `subscribe()`. `STORE_ERROR_CODES`: `no-tree`, `revision-gap`, `stale-revision`. |

File `src/patch-helpers.ts`:

```ts file=src/patch-helpers.ts
import { annotationAttributes, applyTreePatch, type EntryId, type ProjectedNode, readAnnotation, type TreePatch } from '@vitrant/core'

export function patched(roots: readonly ProjectedNode[], patch: TreePatch, entryId: EntryId): readonly ProjectedNode[] {
  const result = applyTreePatch(roots, patch, entryId)
  return result.ok ? result.value : roots
}

export function markerOf(node: ProjectedNode, element: Element): string | undefined {
  for (const [name, value] of Object.entries(annotationAttributes(node, 'edit'))) {
    element.setAttribute(name, value)
  }
  return readAnnotation(element)?.occurrenceId
}
```

#### The parts of the session

The session uses these parts. Use them only when you build your own edit page runtime, which this file does not advise.

| Name | Signature | Default |
| --- | --- | --- |
| `startHandshake` | `({ transport, frontendId, deploymentId, capabilities?, versions?, retryMs?, maxAttempts?, onState, onConnected? }) => { state, dispose() }` | `HANDSHAKE_RETRY_MS` 400, `HANDSHAKE_MAX_ATTEMPTS` 50. States `offering`, `connected`, `rejected`, `timed-out`. |
| `createInlineEditor` | `({ root, onChange, onEnd, onCaret?, shared?, onOwn?, onShown?, onHistory? }) => { active, start(), stop(), flush(), settle(), receive(), toShown(), dispose() }` | Sets `contenteditable` and `data-vitrant-inline-editing`. |
| `diffText`, `caretOffsets`, `textOffset`, `pointAtOffset` | text changes and caret positions | |
| `createPointerForwarder` | `({ document, window, send, drag?, contextMenu?, pageArea?, onHover? }) => { dispose() }` | `onHover` hears each hover that the page sends to the admin. |
| `pointerPayload`, `contextMenuPayload`, `pageAreaOf`, `innermostTarget`, `isContextMenuKey`, `isTextEntry`, `isInsideInlineEditing` | the rules of pointer and context menu | |
| `createKeyForwarder`, `keyDownPayload` | `({ document, send, enabled, saveEnabled?, historyEnabled?, givesLetters?, flush? }) => { dispose() }` | While `givesLetters` answers `true`, a letter that still reaches the page goes to the admin. A text field and an inline edit keep it. |
| `collectRects` | `(root, { unstable? }?) => RectReport[]` | Your `rects()` uses it. |
| `createRectReporter` | `({ root, window, onReport, header?, growing? }) => { request(), dispose() }` | With `growing`, a report comes at most every 200 ms while it returns `true`. |
| `pageHeaderRect`, `isBlankBlock`, `viewportOf`, `sameRects`, `findRect`, `findSlotRect` | rectangle helpers | |
| `revealElement`, `revealScrollTop` | `(root, window, { occurrenceId, field?, margin? }, atOnce?) => boolean` | `DEFAULT_REVEAL_MARGIN` 160. |
| `createCursorLayer` | `({ root, window, now?, reportsPlaces?, reportsRoom?, onPlaces?, toShown? }) => { render(participants), refresh(), shape(bar), typed(target, changes, text), untyped(target), dispose() }` | `CURSOR_LABEL_HIDE_MS` 2400. |
| `CURSOR_LAYER_ATTRIBUTE`, `CURSOR_ATTRIBUTE`, `CURSOR_SELECTION_ATTRIBUTE`, `CURSOR_LAYER_STYLES` | the caret layer | |

#### The harness

| Name | Signature |
| --- | --- |
| `sampleNode` | `(schema, blocks, depth = SAMPLE_NODE_DEPTH) => Node` |
| `sampleProps` | `(schema) => props` |
| `sampleLinks`, `sampleHeadings`, `sampleTable` | `() => table` |
| `sampleListing` | `(source) => ResolvedListing` |
| `sampleLanguageVersions` | `(locales, defaultLocale) => { locale, href }[]` |
| `sampleCountryVersions` | `(defaultLocale) => { locale, href, country }[]` |
| `startHarnessAdmin` | `(transport, node: () => Node, onRects, onNode) => stop` |
| `HARNESS_ENTRY_ID`, `SAMPLE_LINK_ENTRY_ID`, `SAMPLE_EXTERNAL_HREF`, `SAMPLE_LISTING_ITEMS`, `SAMPLE_NODE_DEPTH` | constants |

### Protocol names of @vitrant/core

You need this package for names and origin rules. The session sends and reads the messages.

#### Messages

| Type | Direction | Payload |
| --- | --- | --- |
| `vitrant.handshake.offer` | page to admin | `versions`, `capabilities`, `frontendId`, `deploymentId` |
| `vitrant.handshake.accept` | admin to page | `version`, `capabilities` |
| `vitrant.handshake.reject` | admin to page | `reason`, `supportedVersions` |
| `vitrant.tree.replace` | admin to page | `entryId`, `revision`, `roots`, and optional `viewAs`, `links`, `assets`, `assetToken`, `properties`, `experiments`, `settings`, `placeholders`, `path` (only with `page-path`), `menus` (only with `menus`) |
| `vitrant.tree.patch` | admin to page | `revision`, `patches` |
| `vitrant.tree.ack` | page to admin | `revision` |
| `vitrant.rects.request` | admin to page | empty |
| `vitrant.rects.report` | page to admin | `revision`, `viewport`, `rects`, `header?` |
| `vitrant.pointer.hover`, `.click`, `.down`, `.move`, `.up` | page to admin | `occurrenceId?`, `field?`, `slot?`, `x`, `y`, `button?`, `modifiers` |
| `vitrant.pointer.contextmenu` | page to admin | the same, `source`, `area?` |
| `vitrant.status.ready` | page to admin | `revision`, `route` |
| `vitrant.status.error` | page to admin | `code`, `message`, `occurrenceId?` |
| `vitrant.status.unknown-block` | page to admin | `type`, `occurrenceIds` |
| `vitrant.status.leaving` | page to admin | empty, when the page goes. `soon: true`, on `beforeunload` while a text is open. Only with `page-leaving` |
| `vitrant.presence.update` | admin to page | `channel`, `participants` |
| `vitrant.presence.carets` | page to admin | `carets`: `userId`, `occurrenceId`, `field`, `nameTurn`, `rect`. A `nameTurn` of 0 hides the name. `room` is optional: places near the caret without a letter, best first, only with `caret-room`. `own` is optional: the box of the caret of the person at this page while a name shows. Only with the capability `caret-places` |
| `vitrant.presence.bar` | admin to page | `width`, `corners`, `ringWidth`, `ringColour`, `zoom`, all optional. How the caret of a colleague looks. Only with the capability `caret-places` |
| `vitrant.frames.show` | admin to page | `frames`, `looks`, `zoom`, `pointed`. The frames around blocks that the page draws. Only with `block-frames` |
| `vitrant.frames.moving` | page to admin | `moving`: the page scrolls, or rests again. Only with `block-frames` |
| `vitrant.scroll.reveal` | admin to page | `occurrenceId`, `field?`, `margin?` |
| `vitrant.scroll.to` | admin to page | `x`, `y` in CSS pixels. Only with the capability `page-scroll` |
| `vitrant.parts.progress` | page to admin | `PartsProgress`: `revision`, `drawn`, `total`, `complete` |
| `vitrant.parts.focus` | admin to page | `PartsFocus`: `selected`, `hold` |
| `vitrant.inline.start` | admin to page | `occurrenceId`, `field`, `multiline?`, `cursor?` (only with `inline-cursor`) |
| `vitrant.inline.stop` | admin to page | `occurrenceId`, `field` |
| `vitrant.inline.text` | admin to page | the target, `changes`, `seen`, `own?` |
| `vitrant.inline.change` | page to admin | the target, `nodeId`, `changes`, `seen?` |
| `vitrant.inline.end` | page to admin | the target, `reason`: `commit`, `cancel`, `blur`, `lost` |
| `vitrant.inline.caret` | page to admin | the target, `anchor`, `head` |
| `vitrant.key.down` | page to admin | `key`, `code`, `modifiers`, `repeat` |
| `vitrant.clipboard.paste` | page to admin | `text`, `html?` |
| `vitrant.board.parts`, `.layouts`, `.scroll` | admin to page | design tool of the theme library |
| `vitrant.board.select`, `.edit`, `.expand` | page to admin | design tool of the theme library |

`vitrant.inline.text` and `seen` exist once the admin accepted `shared-text`: they carry what other people type into the open field. `createEditSession()` handles them.

`menus` of a `vitrant.tree.replace` holds draft menus by menu key, each a `ProjectedMenu`: `entryId`, `locale`, `roots`, `properties?`, `template?`. Their links and pictures are in `links`, `assets` and `assetToken` of the message. A page that draws menus draws these in place of the published menus of the same key, on the edit page and on the style board. `EditState.menus` holds them.

A change of a `vitrant.tree.patch` is `{ kind: 'operations', operations }` or `{ kind: 'projection', updates: [{ occurrenceId, nodes }] }`. The context menu, key, paste, and board messages exist from version 2.

Every message is an envelope `{ protocol, type, id, payload, replyTo? }`.

#### Names

| Name | Meaning |
| --- | --- |
| `PROTOCOL_VERSION`, `SUPPORTED_PROTOCOL_VERSIONS`, `supportedVersionRange(current)` | `2` and `[1, 2]`. |
| `MESSAGE_TYPES`, `MessagePayloads`, `MESSAGE_FIRST_VERSIONS`, `isKnownMessageType`, `isMessageTypeInVersion` | The message names and their versions. |
| `createEnvelope`, `parseEnvelope`, `createMessageId`, `familyOf` | Envelope helpers. |
| `createMessage(type, payload, options?)`, `messageFactory(version)` | Build a message, for tests. |
| `parseMessage(input, { protocol? }?)` | `kind`: `message`, `unsupported-protocol`, `unknown-type`, `invalid-payload`, `not-an-envelope`. |
| `isMessageOfType(message, type)` | Narrows the type. |
| `negotiate(offer, { versions?, capabilities })` | The admin side of the handshake, for tests. |
| `CAPABILITIES` | `inline-text`, `rects`, `pointer`, `presence`, `viewport-resize`, `drag`, `text-cursor`, `context-menu`, `keys`, `entry-properties`, `page-area`, `experiments`, `settings`, `board`, `placeholders`, `page-header`, `page-parts`, `list-edits`, `shared-text`, `page-scroll`, `caret-places`, `block-frames`, `caret-room`, `inline-cursor`, `page-leaving`, `page-path`, `menus`. |
| `PRESENCE_CAPABILITY`, `TEXT_CURSOR_CAPABILITY`, `CONTEXT_MENU_CAPABILITY`, `KEYS_CAPABILITY`, `ENTRY_PROPERTIES_CAPABILITY`, `PAGE_AREA_CAPABILITY`, `EXPERIMENTS_CAPABILITY`, `SETTINGS_CAPABILITY`, `BOARD_CAPABILITY`, `PLACEHOLDERS_CAPABILITY`, `PAGE_HEADER_CAPABILITY`, `PAGE_PARTS_CAPABILITY`, `LIST_EDITS_CAPABILITY`, `SHARED_TEXT_CAPABILITY`, `PAGE_SCROLL_CAPABILITY`, `CARET_PLACES_CAPABILITY`, `BLOCK_FRAMES_CAPABILITY`, `CARET_ROOM_CAPABILITY`, `INLINE_CURSOR_CAPABILITY`, `PAGE_LEAVING_CAPABILITY`, `PAGE_PATH_CAPABILITY`, `MENUS_CAPABILITY` | One constant for each of these capabilities. |
| `ANNOTATION_ATTRIBUTES`, `OCCURRENCE_SELECTOR`, `annotationSelector(occurrenceId, field?)`, `slotSelector(occurrenceId, slot)`, `escapeSelectorValue(value)` | Annotation names and CSS selectors. |
| `FORWARDED_KEYS`, `FORWARDED_ALT_CODE`, `isForwardedKey(event)`, `MAX_PASTE_LENGTH` | Key forwarding. |
| `HANDSHAKE_REJECT_REASONS`, `INLINE_END_REASONS`, `CONTEXT_MENU_SOURCES`, `PAGE_AREAS`, `SURFACES` | Allowed values. |

#### Origins

| Name | Signature | Notes |
| --- | --- | --- |
| `adminOriginsOf` | `({ adminOrigins? }, env, apiUrl?) => string[]` | The option, then `VITRANT_ADMIN_ORIGINS`, then `DEFAULT_ADMIN_ORIGINS` with the API origin. |
| `adminOriginsAreDefault` | `({ adminOrigins? }, env) => boolean` | `true` when neither is set. |
| `DEFAULT_ADMIN_ORIGINS` | `string[]` | `127.0.0.1` and `localhost` on ports 5173 and 4400. |
| `parseOriginAllowlist` | `(entries) => string[]` | Throws for an entry that is not an origin. |
| `normalizeOrigin`, `normalizeAllowedOrigin` | `(value) => string \| undefined` | One form of an origin. |
| `isOriginAllowed` | `(origin, allowlist) => boolean` | |
| `frameAncestorsPolicy` | `(adminOrigins) => string` | The CSP value. Throws without an origin. |
| `safeSitePath` | `(target) => string` | Turns a redirect target into a path of the site. |

### Delivery names of @vitrant/core

Import these from `@vitrant/core`, or from `@vitrant/core/server` on a server. The content sources and the server rules are in [core/delivery/sources.md](core/delivery/sources.md#content-sources).

| Name | Signature | Notes |
| --- | --- | --- |
| `nodeListDecisionOf` | `(node, renderMode, { has(type) }) => decision` | `NODE_LIST_ACTIONS` lists the actions. |
| `createBlockRegistry`, `mergeBlockRegistries` | see [The block registry](#the-block-registry) | Type `BlockRegistry<T>`. |
| `createBlockContext` | `(node, environment) => BlockContext` | Type `RenderEnvironment`. |
| `assetUrl` | `(baseUrl, ref, options?, tables?) => string` | `tables`: `{ assets?, assetToken? }`. |
| `assetResolutionOf` | `(tables, ref) => AssetResolution \| undefined` | |
| `resolveLink` | `(environment, ref) => ResolvedLink \| undefined` | |
| `vitrantImageOf` | `(environment, ref, options = {}, blockType?) => VitrantImage \| undefined` | `DEFAULT_IMAGE_SIZES` is `100vw`. |
| `imageOf` | `(environment, ref, options, blockType, policy)` | The same with an explicit width policy. |
| `createImageWidthPolicy` | `(table, warn?) => ImageWidthPolicy` | The table comes from `imageWidthTable(manifest)`. `warn` runs once for each message. |
| `requestedImageWidths`, `intrinsicSize` | width helpers | |
| `richTextPlanOf` | `(value) => RichTextPlan` | `RICH_TEXT_HEADING_LEVELS`, `DEFAULT_RICH_TEXT_HEADING_LEVEL` 2. |
| `tablePlanOf` | `(value) => TablePlan \| undefined` | `DEFAULT_TABLE_ALIGNMENT` is `start`. |
| `hasText` | `(value) => value is string` | Trimmed text with content. |
| `embedOf` | `(target, granted, { title?, loading? }, grant) => VitrantEmbed` | `loading` defaults to `lazy`. `EMBED_SANDBOX`, `EMBED_REFERRER_POLICY`. |
| `createSessionConsent` | `() => { granted(provider), request(provider), subscribe(listener) }` | A grant lasts for the browser tab. Replace it with your consent tool. Experiments do not read it. |
| `readFormValues` | `(form) => Record<string, string \| boolean>` | A checkbox gives a boolean. A radio input that is not selected gives nothing. Adds the empty trap field `website`. |
| `formInputOf` | `(node, key) => FormInputValue \| undefined` | Reads one `form-input` field. `undefined` when it is not complete or an earlier field has the same name. |
| `formInputAttributes` | `(input, id, invalid?) => { id, name, required, type?, autocomplete?, 'aria-invalid'?, 'aria-describedby'? }` | Semantic attributes, no class, no style. |
| `formInputProblems` | `(value, field?) => FormInputProblem[]` | A `FormInputProblem` has a `message`, and a `setting` (`FormInputSetting`) when one setting caused it. |
| `formDefinitionOf` | `(node) => FormDefinition \| undefined` | The fields of a published `form` node in the order of the page. |
| `submitVitrantForm` | `(endpoint, payload, fetch?) => Promise<{ ok: true, message? } \| { ok: false, code, message, issues, refusal? }>` | `code` is `network` or `http-<status>` when the server gives none. `message` of a success and `refusal` of a failure are the sentence of a form destination that an extension runs, see the rule in [core/delivery/forms.md](core/delivery/forms.md#send-it). |
| `formRelayOf` | `({ raw, siteId, declaredLength? }) => { ok, body } \| { ok: false, status, error }` | For your server route. `FORM_SUBMIT_PATH`, `FORM_BODY_LIMIT_BYTES` 64 KB. |
| `EDIT_ROUTE` | `'/_vitrant/edit'` | |
| `editLocaleOf`, `editPathOf` | `(site, query) => string` | Read the language and path of the edit page address. |
| `queryText` | `(value) => string \| undefined` | One query parameter. |
| `resolveSettings` | `(properties, { assets?, links?, assetToken?, assetBaseUrl })` | Draft settings on the edit page. |
| `settingsUnder`, `settingsOfAnswer` | settings helpers | |
| `createApiContentSource` | `({ baseUrl, siteId, fetch? }) => ContentSource` | `@vitrant/core` and `/server`. |

File `src/core-helpers.ts`:

```ts file=src/core-helpers.ts
import { asAssetId, asEntryId, assetResolutionOf, assetUrl, formRelayOf, resolveLink } from '@vitrant/core'

const tables = { assets: { logo: { version: 2, width: 200, height: 80 } } }

export const logoUrl = assetUrl('/assets', { assetId: asAssetId('logo') }, { width: 320 }, tables)
export const logoWidth = assetResolutionOf(tables, { assetId: asAssetId('logo') })?.width
export const contact = resolveLink(
  { links: { contact: '/contact' }, assetBaseUrl: '/assets' },
  { kind: 'internal', entryId: asEntryId('contact') },
)
export const relay = formRelayOf({ raw: '{"form":"o1","values":{}}', siteId: 'demo' })
```

### Content model names of @vitrant/core

| Name | Notes |
| --- | --- |
| `ProjectedNode`, `TableRow`, `BlockContext`, `EntrySnapshot`, `Snapshot`, `AssetRef`, `LinkRef`, `ResolvedLink`, `Manifest`, `BlockSchema`, `TemplateSchema` | Types. |
| `REFERENCE_NODE_TYPE` (`ref`), `REFERENCE_CONTENT_SLOT` (`content`) | Placed variants. |
| `slotList(slots, name)` | The nodes of a slot, or `[]`. |
| `isEditMode({ renderMode })`, `RENDER_MODES` | The render mode. |
| `missingBlockContextKeys(context)` | For the context fixture. |
| `projectPlain(roots, entryId)`, `projectTree` | Turn stored nodes into projected nodes, for tests. |
| `projectedHeadings(roots, manifest)` | The headings of an edited tree. |
| `findBlockSchema(manifest, type)` | One schema of a manifest. |
| `ROOT_PATH`, `DEFAULT_ASSET_BASE_URL` | `/` and `/assets`. |
| `asSiteId`, `asEntryId`, `asNodeId`, `asAssetId` | Typed ids. |
| `isAssetRef`, `isLinkRef`, `isSafeHref`, `isRichTextDocument`, `textFromDocument` | Tests of values. |
| `createEmbedProviderRegistry`, `resolveEmbed(registry, url)` | The embed target of an address. |
| `imageWidthTable(manifest)`, `buildAssetUrl`, `assetIntentKey` | Asset addresses and widths. |
| `FORM_FIELDS_SLOT`, `HONEYPOT_FIELD` | `fields` and `website`. |

### @vitrant/devkit

| Name | Signature | Notes |
| --- | --- | --- |
| `discoverFrontend` | `(directories, { componentSuffixes, fresh?, timeoutMs? }) => Promise<{ blocks, schemas, templates }>` | Throws the first problem. `blocks` has `type`, `schemaFile`, `componentFile`. |
| `findFrontend` | the same, returns a `Result` with every problem | |
| `readFrontendSchemas` | `(directories, options?)` | Schemas without a component check. |
| `componentSuffixesOf`, `componentFilesOf` | `(suffixes)`, `(schemaFile, suffixes)` | The expected component files. |
| `affectsManifest` | `(path, blocksDir, templatesDir, componentSuffixes) => boolean` | For a file watcher. |
| `discoverSchemaFiles`, `loadSchemaFiles`, `collectSchemas` | the steps of discovery | A module exports the schema as default or as `schema`. |
| `buildFrontendManifest` | `({ frontendId, deploymentId, discovered, requires?, collections?, examples?, frontend? }) => Manifest` | Throws for an invalid manifest. |
| `emitManifest` | `(input) => Result<Manifest, issues>` | The same without a throw. |
| `serializeManifest` | `(manifest) => string` | The file form. |
| `manifestContentHash`, `manifestFingerprint` | `(manifest) => string` | Compare two builds. |
| `lintManifest`, `formatLintReport`, `lintBlocks` | `(manifest, { previous? }) => report` | `lintBlocks(report)` is `true` when the build must stop. With `previous`, the manifest your build wrote before, it warns about each removed field. |
| `pushManifest` | `(apiUrl, token, manifest, { environment?, activate?, fetch?, redirect?, onWarning? }) => Promise<unknown>` | Throws when the API refuses. `onWarning` gets each warning of an accepted push. Log it. |
| `sendManifest` | the same, returns `{ status, ok, stored, activated, blockers, warnings, message, body }` | |
| `pushManifestUnlessActive` | `(apiUrl, token, manifest, { environment?, fetch? })` | `kind`: `same`, `pushed`, `refused`, `unavailable`. `pushed` carries `warnings`. |
| `syncManifestInDevelopment` | `({ apiUrl, token, manifest, environment?, fetch?, log })` | Returns `activated`, `unchanged`, `refused`, `skipped`, or `unreachable`. `log` has `info`, `warn`, `error`, `success`. |
| `isLoopbackUrl` | `(url) => boolean` | |
| `jsonSchemaTemplates` | `(() => manifest, { directory? }) => files` | `directory` defaults to `vitrant-json-schema`. |
| `generateManifestTypes`, `generateBlockTypes` | `(manifest or schema, { contentModelImport?, customFieldTypes? }) => string` | |
| `tsTypeFor`, `identifierFor`, `constantFor` | helpers of the type generator | |
| `discoverExampleFiles`, `exampleFileStem`, `DEFAULT_EXAMPLES_BASE`, `EXAMPLE_EXTENSIONS` | example images | |
| `hostSourcesConnection` | `({ config, token, spawn?, runner? }) => SourcesConnectionHost` | Holds the development connection of a dev server in a child process. `SourcesConnectionHost` has `restart()`, `setImageBase(origin)`, and `close()`. `SourcesConnectionConfig` is `{ apiUrl, frontendId, environment?, name, file, imageBase? }`. `RunnerSpawner` and `RunnerHandle` are for tests. |
| `sourcesFileOf`, `isSourcesFile`, `isInSourcesFolder` | `(base, folder, option?) => string \| undefined`, `(path, base, folder, option?)`, `(path, base, sourcesFile)` | The sources file, and whether a saved path is that file or is in its folder |
| `listenOriginOf` | `(address, secure) => string \| undefined` | The origin of a dev server, as a runner on the same machine reaches it |
| `extensionCommand` | `(argv, env, { out, err }, signal?, send?) => Promise<number>` | The command `vitrant-extension`. `ExtensionCommandOutput` is `{ out, err }` |
| `runExtensionDev` | `(options: ExtensionDevOptions) => Promise<ExtensionDevelopment>` | `dev`. `ExtensionDevOptions`: `api`, `target`, `key`, `secret?`, `fetch?`, `pollMs?`, `now?`, `log`. `ExtensionDevelopment` has `stopped` and `close()` |
| `checkExtension` | `(options: ExtensionCheckOptions) => Promise<readonly ExtensionCheckFinding[]>` | `check`. `ExtensionCheckOptions`: `url`, `secret`, `fetch?`, `now?` |
| `projectPageFiles`, `isProjectPageFile` | `(srcDir, vitrantDir, names)`, `(path, vitrantDir, names)` | The page components a project writes itself. `names` is a `ProjectPageNames`. |

Types: `DiscoveredFrontend` and `BlockModuleEntry` of discovery, `CollectIssue`, `LintReport`, `DevSyncLogger`, `DevSyncOutcome`, and `ManifestStartPush`.

| Command | Arguments | Exit code |
| --- | --- | --- |
| `lint` | `<manifest.json or schema directory> [--strict]` | 1 for an error. With `--strict`, also for a warning. |
| `json-schema` | `<output directory> [--manifest <file or directory> [--frontend-id <id>]]` | 1 for a manifest that cannot be read. |
| `release-check` | `<previous manifest.json> <next manifest.json>` | 1 when a value is gone that a site may have stored. |
| `collect` | `<directory>... --out <file> --frontend-id <id> [--deployment-id <id>] [--component-suffix <suffix>]... [--delivery-support <modes>]` | 1 for a problem. |
| `push` | `<manifest.json> --api <url> --frontend-id <id> [--environment <name>] [--activate]` | 0 only when stored, and activated when asked. |

The command `vitrant-extension` has its own table in [The devkit commands](#the-devkit-commands). A wrong command line exits with 2. `push` reads `VITRANT_MANIFEST_TOKEN` and follows no redirect.
