# The content model

Read this file before you write a block, a template, or any code that reads content. It defines the data your code receives, the schemas you declare, and the checks Vitrant runs on them. Read [overview.md](./overview.md) first.

## Contents

- [Entries, nodes, and snapshots](#entries-nodes-and-snapshots)
- [Block schemas](#block-schemas)
- [Field types](#field-types)
- [Slots](#slots)
- [Inline fields](#inline-fields)
- [Templates](#templates)
- [Collections, listings, and references](#collections-listings-and-references)
- [Frontend settings](#frontend-settings)
- [Menus](#menus)
- [Header and footer](#header-and-footer)
- [Layouts and section styles](#layouts-and-section-styles)
- [Guidance and example images](#guidance-and-example-images)
- [The manifest](#the-manifest)
- [Generated types and JSON Schemas](#generated-types-and-json-schemas)
- [Schema changes](#schema-changes)
- [The promotion gate](#the-promotion-gate)
- [Lint, budgets, and CI checks](#lint-budgets-and-ci-checks)
- [Typed form inputs](#typed-form-inputs)

## Entries, nodes, and snapshots

Read this when your code receives content and you must know its shape.

### The entry

Vitrant stores every piece of content as an entry. Your frontend does not read stored entries. It reads snapshots, which publish or a preview builds from entries. You see the entry shape only in migrations and in seed documents.

| Key | Type | Meaning |
| --- | --- | --- |
| `id` | string | The entry id. |
| `siteId` | string | The site that holds the entry. |
| `kind` | string | `page`, `data`, `menu`, `file`, `settings`, `variant`, `audience`, or `experiment`. |
| `locale` | string | A lowercase language tag, such as `en` or `de-at`. |
| `translationKey` | string | One value for all language versions of one entry. |
| `translatedFrom` | `{ entryId, version }`, optional | The version the translation started from. |
| `path` | string, optional | The address of a page, without the language prefix. |
| `template` | string | The template name. |
| `properties` | object | The values of the template fields. |
| `root` | list of nodes | The top-level blocks. |
| `status` | `draft`, `in_review`, `published` | The state of the entry. |
| `version` | string `"major.minor"` | A new entry has `0.1`. A save raises the minor number. A publish raises the major number. |

### The node

A node is one stored block. The languages of one page hold the same blocks, in the same order and nesting, with the same `conditions`. Their field values are their own.

| Key | Type | Meaning |
| --- | --- | --- |
| `id` | string | Stays the same for the life of the block. |
| `layoutId` | string, optional | The id the block has in every language of its page. Absent means `id`. Vitrant writes it. |
| `type` | string | The block type of the schema, or `ref` for a placed variant. |
| `schemaVersion` | number | The block schema version that the node was written for. |
| `props` | object | The field values by field key. |
| `slots` | `Record<string, Node[]>`, optional | The child blocks by slot key. |
| `ref` | `{ entryId, entryVersion? }`, optional | The variant that a `ref` node places. |
| `conditions` | list, optional | The visibility rules an editor set on the block. |
| `anchors` | `Record<string, string>`, optional | Pinned heading anchors by field key. Vitrant writes them. |

### The snapshot

A snapshot is the rendered form of one entry. Your frontend renders it and needs no other call for its content. A page snapshot has the type `Snapshot`, and `path` is always set. Menus use `EntrySnapshot`, where `path` is optional.

| Key | Type | Meaning |
| --- | --- | --- |
| `snapshotVersion` | `2` | The snapshot format. The parser also reads format 1. |
| `siteId`, `locale`, `path` | string | Where the snapshot belongs. |
| `entryId`, `entryVersion`, `kind`, `template` | string | The source entry. |
| `properties` | object | The template field values, resolved as the table below says. |
| `root` | `ProjectedNode[]` | The blocks to render, in order. |
| `links` | `Record<entryId, path>` | The target address of every internal link on the page. |
| `headings` | `{ nodeId, occurrenceId, anchor, level, text }[]`, optional | The headings of the page, for a table of contents and for anchors. |
| `assets` | `Record<string, AssetResolution>`, optional | The facts of every asset on the page. The key comes from the asset reference, so use the rendering helpers to read it. |
| `file` | object, optional | Set for a file route. |
| `tags` | `string[]` | The cache tags of the page. |
| `renderedAt`, `validUntil` | ISO 8601 string | `validUntil` is set when a date rule or a relative date list changes the page later. |
| `requestPhase`, `deferred` | optional | Set when the page has rules about the visitor. See [delivery/visitor-rules.md](./delivery/visitor-rules.md#rules-about-the-visitor). |
| `designTokens` | optional | Theme values of the theme library. A publish for a custom frontend writes none. |
| `records` | `{ occurrenceId?, path }[]`, optional | Where the record values of the page sit. Set when the page has a `record` field. See [record](#record). |

`parseSnapshot(input)` and `parseEntrySnapshot(input)` from `@vitrant/core` return a `Result`: `{ ok: true, value }` or `{ ok: false, error }`. `isPastValidity(snapshot, now)` returns true after `validUntil`. The content sources of `@vitrant/core` already parse, so call these only on JSON you read yourself.

### The projected node

A snapshot holds projected nodes, not stored nodes. Your block component receives one projected node and one block context.

| Key | Type | Meaning |
| --- | --- | --- |
| `occurrenceId` | string | Unique on the page. Use it as a list key and as an element id. |
| `sourceNodeId`, `sourceEntryId` | string | The stored node and its entry. One variant placed two times gives the same source ids and two occurrence ids. |
| `type`, `schemaVersion` | string, number | As on the stored node. |
| `props` | object | The field values. |
| `slots` | `Record<string, ProjectedNode[]>`, optional | The child blocks. |
| `editable` | boolean | `false` for content that comes from a placed variant. |
| `conditionalOn` | optional | The block has a visibility rule. |
| `hiddenBy` | optional | Only in edit mode: a rule hides the block. |
| `reference` | optional | The variant that a placement came from. |
| `unresolved` | `missing-entry`, `cycle`, `chain-too-long`, optional | The variant cannot be shown. |
| `provisional` | boolean, optional | The node waits for a server render in edit mode. |

A placed variant is a node of type `ref`. Its slot `content` holds the blocks of the variant, and they have `editable: false`. A variant can place another variant, to a depth of 4. The adapter renders `ref` nodes. Never register a component for `ref`.

### The block context

| Key | Type | Meaning |
| --- | --- | --- |
| `siteId`, `locale`, `route` | string | The site, the language tag, and the path of the page. |
| `renderMode` | `production`, `preview`, `edit` | Which render this is. `isEditMode(context)` tests for `edit`. |
| `nodeId`, `occurrenceId` | string | The ids of this block. |
| `headings` | list | The headings of the page. Empty where none are known. |
| `entry.properties` | object | The template values of the page, such as its title. |
| `experiments` | `Record<string, string>` | The experiment parts of this render. Empty without experiments. |
| `assetUrl(ref, { width?, format? })` | string | The image or file address of an asset reference. |
| `resolveLink(ref)` | `{ href, external, rel? }` or `undefined` | The address of a link value. `undefined` when the target has no address. |

Types: `ProjectedNode` and `BlockContext` from `@vitrant/core`.

### What publish changes in the values

| Field type | Stored value | Value in a published snapshot |
| --- | --- | --- |
| `link` | `LinkRef` | The same `LinkRef`. The target goes into `links` or `assets`. |
| `asset`, `background` | `AssetRef` | The same reference. The facts go into `assets`. |
| `reference` | `{ entryId, entryVersion? }` | A `ListingItem`, or `null`. |
| `query` | `ListingQuery` | A `ResolvedListing`: `{ query, items }`. |
| `repeater` | list of objects | The same list, with its links and assets resolved. |
| Every other type | the value | The same value. |

Publish also removes blocks that a rule hides and variants that cannot be resolved. A block with an unknown field keeps the value.

### What the page must draw

| Node | Production and preview | Edit mode |
| --- | --- | --- |
| Normal block | Your component | Your component |
| Hidden by a rule | Nothing | A hidden marker |
| Unresolved variant | Nothing | A placeholder |
| Type without a component | Nothing | A placeholder |
| Type `quarantine` | Nothing | Your component, when you have one |

The adapter makes these decisions. Never write your own filter over `root` or `slots`: render both with the node list of your adapter.

`quarantine` is the block type for imported legacy content that matched no block. Declare it only for a legacy import.

## Block schemas

Read this when you add or change a block.

A block is one schema file and one component file with the same base name, such as `Hero.schema.ts` and `Hero` plus the component suffix of your stack. The files of your stack give the folder. The build stops when a schema has no component.

### Schema files

| Suffix | Content |
| --- | --- |
| `.schema.ts`, `.schema.mts`, `.schema.js`, `.schema.mjs` | The schema as the default export, or as a named export `schema`. |
| `.schema.json` | The schema as JSON. It can name a `$schema` for editor help. |

A value with `type` is a block schema. A value with `name` and `root` is a template.

- Always keep a schema module loadable by Node alone, because the build imports it with Node and not with your bundler.
- Always use `import type` for types, and write the file extension in relative imports.
- Never use path aliases, framework imports, `enum`, or `namespace` in a schema module.

```ts
import type { BlockSchema } from '@vitrant/core'

const schema: BlockSchema = {
  type: 'hero',
  label: 'Hero',
  description: 'The opening of a page: a headline, an intro, and one button.',
  useWhen: 'Use it once at the top of a page.',
  synonyms: ['banner', 'masthead', 'intro'],
  category: 'layout',
  schemaVersion: 1,
  fields: {
    headline: {
      type: 'text',
      required: true,
      inline: true,
      max: 120,
      semantics: { role: 'heading', level: 1 },
      example: 'Grow vegetables on a balcony',
    },
    intro: { type: 'text', inline: true, multiline: true, max: 400, semantics: { role: 'summary' } },
    button: { type: 'link', kinds: ['internal', 'external'], label: 'Button link', semantics: { role: 'primaryLink' } },
    buttonLabel: { type: 'text', max: 40, label: 'Button label' },
    image: { type: 'asset', accept: ['image'], semantics: { role: 'media' } },
  },
  breakpoints: [640, 1024, 1536, 2560],
}

export default schema
```

### Block schema keys

The schema object is strict: an unknown key stops the build. `parseBlockSchema(input)` from `@vitrant/core` returns a `Result` with a list of problems.

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `type` | string, required | - | The block id. Lowercase letters and digits with `-`, `.`, or `/` between parts. `ref` is reserved. |
| `label` | string, required | - | The name the editor sees. |
| `schemaVersion` | integer from 1, required | - | See [Schema changes](#schema-changes). |
| `fields` | object, required | - | The fields by key. A key starts with a lowercase letter and uses letters and digits. |
| `category` | string | none | The group in the **Blocks** panel. |
| `description` | string | none | One sentence about the block. |
| `useWhen` | string, 200 or less | none | When to choose this block and not a similar one. |
| `synonyms` | up to 20 strings of 40 or less | none | Words an editor can search for. |
| `example` | string, 500 or less | build can fill it | An example image: a path that starts with one `/`, or an `https` address. |
| `translations` | object by language tag | none | Translated guidance. See [Guidance and example images](#guidance-and-example-images). |
| `placeholder` | string | none | The sentence the editor shows when the block renders nothing. |
| `purpose` | lowercase id, 64 or less | none | A role such as `hero` or `notice`. The quality checks and the admin read it. |
| `barLayouts` | up to 12 strings | none | Layout values of an announcement bar block. Theme use. |
| `primitive` | `section`, `row`, `stack`, `grid`, `group` | none | Marks a layout block. See the nesting rules below. |
| `internal` | boolean | `false` | The **Blocks** panel does not offer the block. Use it for child blocks, such as a form field. |
| `serverOnly` | boolean | `false` | The block renders only on the server. The editor shows it again after a save. It can have no inline field. |
| `fieldOrder` | list of field keys | declared order | The build writes it. |
| `titleField` | key of a `text` or `richtext` field | the first heading field | The field that names the block in the outline. |
| `sections` | list of `{ key, label, fields, advanced? }` | one group | Groups the fields in the form. The first section is open. A field belongs to one section. Other fields show under **Other**. |
| `slots` | object of slot definitions | none | See [Slots](#slots). A slot key must differ from every field key. |
| `slotOrder` | list of slot keys | declared order | The order of the slots in the admin. |
| `breakpoints` | ascending list of widths | the default ladder | The image widths of this block. |
| `budget` | `{ scriptBytes?, styleBytes?, renderMs?, justification? }` | none | A higher cost allowance. A budget without `justification` is a lint error. |

There is no schema key for visibility rules. An editor sets rules on a placed block, for dates, languages, countries, a manual switch, audiences, and experiments.

### Image widths

`DEFAULT_BREAKPOINTS` is 320, 480, 640, 768, 1024, 1280, 1536, 1920, and 2560. The asset service renders only these widths, 64, 160, and the widths that a block declares in `breakpoints`. It answers 400 for every other width. Always declare a width such as 3840 in `breakpoints` before your component asks for it. The lint prints the suggestion `breakpoints-off-ladder` for each width outside `DEFAULT_BREAKPOINTS`, so use widths of that list when the lint must have no finding.

### Layout blocks and nesting

| Rule | Message |
| --- | --- |
| A `section` cannot be inside a `section`. A `row` cannot be inside a `row`. | `A section cannot sit inside a section. Move it out of the section, or use a stack or a group.` |
| Layout blocks nest to a depth of 4. | An error at depth 5 and a warning at depth 4. |

The build also refuses a schema whose slots allow a forbidden nesting.

### Verify a block

Run the build of your frontend. It names every schema problem, and it stops on a lint error. Then open the admin: the block is in the **Blocks** panel of a template that allows it.

## Field types

Read this when you choose a field or render its value.

Every field value can be missing. `required` stops publish, but a draft and a preview can render an incomplete block. A `default` goes into a new block only. It does not change stored content. Always write a component that renders with every value missing.

### Keys of every field

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `type` | string, required | - | The field type. |
| `label` | string | from the key | The form label. |
| `description` | string | none | Help text under the field. |
| `required` | boolean | `false` | Publish stops while the value is empty. |
| `default` | a value of the type | none | The value of a new block. |
| `validators` | list of keys | none | Extra checks. The stock image has one: `embed-url`. |
| `example` | string, 200 or less (a `number` field also takes a number) | none | An example the admin shows. |
| `semantics` | `{ role, level?, levelField? }` | none | What the value means. See below. |
| `searchable` | boolean or `{ weight }` from 0.1 to 10 | `text` and `richtext` are indexed with weight 1 | Controls site search. Set `false` on a text that is no content: a hint, a button text, a text for no result, a thank-you text, and a form name. Else the search page is a hit for the words of its own hint. A change builds the search index again when its manifest becomes active, see [delivery/head-and-search.md](./delivery/head-and-search.md#site-search). |
| `design` | boolean | `false` | Marks a field that changes only the look. The admin treats it as a design setting of the block. |
| `presentation` | see [Presentations](#presentations) | plain control | A richer control. |
| `formerName` | a field key | none | The key this field had in the previous schema version. Raise `schemaVersion` with it, and Vitrant moves each stored value from that key to this field. See [Rename a field](#rename-a-field). |

### The field types

| Type | Value | Empty | How to render |
| --- | --- | --- | --- |
| `text` | string | missing or `""` | As text. Never as HTML. |
| `richtext` | rich text document | missing or an empty `content` | The rich text helper. |
| `number` | number | missing | As text. Test for `undefined`, because `0` is a value. |
| `boolean` | `true` or `false` | missing | Read a missing value as `false`. |
| `enum` | one option string | missing | Map each option to markup. Give an unknown value the default look. |
| `asset` | `AssetRef` | missing | The image helper or `context.assetUrl`. |
| `link` | `LinkRef` | missing | `context.resolveLink`. Draw no link for `undefined`. |
| `reference` | `ListingItem` or `null` | missing or `null` | From the item properties. |
| `date` | ISO 8601 string | missing | Format it with the language and time zone of the page. See [delivery/languages-countries.md](./delivery/languages-countries.md#dates-numbers-and-zones). |
| `query` | `ResolvedListing` | missing, or `items: []` | One element for each item. |
| `repeater` | list of objects | missing or `[]` | One element for each object. |
| `table` | table value | missing, or no rows | The table helper. |
| `record` | `RecordValue<T>` or `null`, or a list of them with `max` | `null`, or `[]` | Your own text for `null`, and the values for the rest. See [record](#record). |
| `form-input` | `FormInputValue` | missing, or a value that fails its check | The form input helper of your adapter. See [Typed form inputs](#typed-form-inputs). |

The helpers are in [delivery/rendering.md](./delivery/rendering.md#rendering-helpers) and in the files of your stack.

### text

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `min`, `max` | number | none | Length limits in characters. Publish stops above `max`. Vitrant never cuts the text. |
| `pattern` | regular expression string | none | The value must match, with Unicode rules. |
| `patternMessage` | string, 300 or less | a generic sentence | What the editor reads when `pattern` fails. |
| `inline` | boolean | `false` | Editable on the page. |
| `multiline` | boolean | `false` | Accepts line breaks. Your element must keep them, for example with CSS `white-space: pre-line`. |
| `translatable` | boolean | `false` | One value for each language, stored as `Record<locale, string>`. Use it only in a settings template, because only the settings publish picks the text of the language. |

### richtext

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `inline` | boolean | `false` | Editable on the page while the value is one plain line. |
| `nodes` | list of `paragraph`, `heading`, `bulletList`, `orderedList`, `listItem`, `blockquote`, `hardBreak`, `text` | all | The node types an editor can use. |
| `marks` | list of `bold`, `italic`, `underline`, `strike`, `code`, `link` | all | The marks an editor can use. |
| `headingLevels` | list of 1 to 6 | all | The heading levels. |

The value is `{ type: 'doc', content: [...] }`. Each node is `{ type, text?, attrs?, marks?, content? }`. A link mark holds `attrs.href`. The depth limit is 32. A string is not valid as a stored value, so never change a stored `text` field to `richtext`. The block harness is the exception in rendering: it passes the `example` string, see [Rich text in place](editing.md#rich-text-in-place).

Helpers from `@vitrant/core`: `isRichTextDocument(value)`, `textFromDocument(value)`, `documentFromText(text)`, `isPlainLine(value)`, `childrenOf(node)`, and `isSafeHref(href)`. `isSafeHref` accepts `http`, `https`, `mailto`, `tel`, a path with one `/`, `#`, and `./`. Always test an `href` with it when you write your own renderer, because the value comes from an editor.

### number, boolean, and date

| Type | Name | Default | Effect |
| --- | --- | --- | --- |
| `number` | `min`, `max` | none | Value limits. |
| `number` | `integer` | `false` | Whole numbers only. |
| `date` | `withTime` | `true` | `false` stores a day as `"YYYY-MM-DD"`. |

Format a day (`withTime: false`) in UTC, so the day does not move with the time zone.

### enum

| Name | Type | Effect |
| --- | --- | --- |
| `options` | list, at least one, required | The stored values. |
| `labels` | `Record<option, string>` | The words the editor sees. |
| `icons` | `Record<option, string>` | With `icon-segments`, one icon for each option. |
| `shapes` | `Record<option, shape>` | With `chips`: `square`, `soft`, `round`, `pill`, `outline`, `underline`. |
| `thumbnails` | `Record<option, string>` | With `layout-picker`: the picture of each option. |
| `starred` | list of options | With `layout-picker`: the recommended options. |

A required `enum` without `default` starts empty, and the editor must choose. Give a `default` when one option is the usual one.

### asset

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `accept` | list of `image`, `video`, `audio`, `document` | all | The files the picker offers. |
| `points` | `{ slot, x, y }` | none | With `numbered-points`: the editor places numbers on the image. `slot` is a repeatable slot, and `x` and `y` are number fields of its item block. |

The value is an `AssetRef`. It is never an address.

| Key | Type | Meaning |
| --- | --- | --- |
| `assetId` | string | The file in the media library. |
| `assetVersion` | number, optional | A fixed version of the file. |
| `crop` | `{ x, y, w, h }`, 0 to 1 | The part of the image to show. |
| `focal` | `{ x, y }`, 0 to 1 | The point that must stay visible. |
| `rotate`, `mirror` | `90`, `180`, `270` and `true` | Image changes. |
| `format` | `auto`, `jpeg`, `webp`, `avif`, `png` | The output format. |
| `alt` | string, optional | The alt text for this use. `""` means decorative. Missing means: use the alt text of the file. |

`AssetResolution` in `snapshot.assets` holds `version`, `width`, `height`, `contentType`, `alt`, `crop`, `focal`, `rotate`, `mirror`, `signature`, and `placeholder` (`{ colour, dataUri? }`). A file that does not exist gives a warning and a placeholder. A file in the trash stops publish.

Never build an asset address by hand, because the address carries a signature. Use `context.assetUrl` or the image helper.

### link

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `kinds` | list of `internal`, `external`, `asset` | all | The link kinds the editor can pick. |

| Value | Meaning |
| --- | --- |
| `{ kind: 'internal', entryId, anchor? }` | A page of the site. `anchor` is a heading anchor without `#`. |
| `{ kind: 'external', href, rel? }` | An absolute `http`, `https`, `mailto`, or `tel` address. |
| `{ kind: 'asset', assetId }` | A file of the media library. |

An internal link to a page that is not published stops the publish of a page. In a list item or a referenced entry, Vitrant leaves that link out. Always pass the value to `context.resolveLink` and handle `undefined`.

### reference

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `kinds` | list of entry kinds | all | The kinds the picker offers. |
| `templates` | list of template names | all | The templates the picker offers. |

See [Collections, listings, and references](#collections-listings-and-references).

### query

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `sources` | list of source keys | all | The stock image has one source, `entry-kind`, which the admin calls **Entries**. |
| `maxLimit` | number | 500 | The most items an editor can ask for. |
| `fixed` | partial `ListingQuery` | none | Parts of the query that the block fixes. |

See [Collections, listings, and references](#collections-listings-and-references).

### record

A `record` field holds a record of a system outside Vitrant, for example a product. An extension offers the records. The extension is a service that an administrator connects, or the sources file of your own frontend. See [delivery/records.md](./delivery/records.md#record-sources).

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `source` | registry key, required | - | The id of the record source that the field reads. |
| `max` | whole number from 2 to 50 | none | Makes the field an ordered list of at most this many records. Without it the field holds one record. |

Vitrant stores `{ source, id, label }` for each record. `label` is the name at the time of picking. Vitrant stores no other value of the record, and a publish does not call the extension.

A published snapshot lists the places of the record values in `records`. Each place has the `path` from the props of a block to the value, and the `occurrenceId` of that block. A value of the template properties has no `occurrenceId`. Read the places and never guess a record from the shape of a value.

Your frontend replaces each stored value before the block renders (the record step). The prop is then `RecordValue<T>`, which is `{ id, label, values }`, or `null`. `T` is the type that the source gives to `defineSource()`. `null` stands for a record that is late, that fails, or that the source does not know. Render your own text for `null`. In edit mode the prop can still hold the stored `{ source, id, label }` until the values arrive, so show `label` then.

Format a price or a date in `values` with the language and the country of the page. Never use a fixed language or currency.

### repeater

A repeater is a list of small objects inside one block. Use a slot instead when the editor must select, drag, or edit the items on the page.

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `fields` | 1 to 12 fields, required | - | The fields of one item. No `repeater`, `richtext`, `query`, `reference`, `table`, or `form-destination`. |
| `fieldOrder` | list of keys | declared order | The order in the form. |
| `itemLabel` | key of a `text` item field | none | The title of an item row. |
| `addLabel` | string, 60 or less | a default | The add button. |
| `min`, `max` | whole number, 0 or more | none | The item count. A list without `max` has no maximum. |

```ts
import type { BlockSchema } from '@vitrant/core'

const schema: BlockSchema = {
  type: 'opening-hours',
  label: 'Opening hours',
  schemaVersion: 1,
  fields: {
    days: {
      type: 'repeater',
      itemLabel: 'day',
      addLabel: 'Add a day',
      max: 7,
      fields: {
        day: { type: 'text', required: true, max: 30 },
        hours: { type: 'text', required: true, max: 30 },
      },
    },
  },
}

export default schema
```

### table

`{ type: 'table' }` takes no extra options. The value is:

| Key | Type | Limit |
| --- | --- | --- |
| `columns` | `{ key, label, align?, format? }[]`, `align` is `start`, `center`, `end` | none |
| `rows` | `Record<columnKey, { type: 'text', text, marks? }[]>[]` | none |
| `caption` | string, optional | 300 characters |

A column `format` is `{ style: 'number' | 'percent' | 'currency', decimals?, currency?, compact?, unit? }`. `formatTableNumber(value, format, locale)` writes a number that way. `isTableValue(value)` tests a value.

### Design field types

These field types give the editor design controls inside a block. The stock image has them. Your component must map each value to your own CSS.

| Type | Options | Value |
| --- | --- | --- |
| `color` | `contrastWith` (key of another color field), `minContrast` 1 to 21 | A CSS color string. |
| `palette` | `roles` (ids) | `Record<role, color>` |
| `scheme` | `options` of `base`, `soft`, `brand`, `strong`, `contrast` | One of these names. |
| `font-pair` | `pairs` (ids) | An id. |
| `type-scale` | `steps` (ids) | An id. |
| `background` | `kinds` of `none`, `image`, `video` | `{ kind, asset?, overlay? }`, overlay 0 to 3. |
| `visibility` | none | A list of devices where the block must hide: `desktop`, `tablet`, `phone`. |
| `section-style` | `styles` (ids) | A section style id. See [Layouts and section styles](#layouts-and-section-styles). |
| `time` | `seconds` (boolean), `min`, `max` | `"09:30"`, or `"09:30:00"` with seconds. |
| `icon` | `icons` (ids) | An icon id. |
| `multi-enum` | `options` (required), `labels`, `min`, `max` | A list of strings. |

An id uses lowercase letters, digits, and `-`. Draw `visibility` with CSS media queries, so the block stays in the HTML.

Never put a color or another editor value into a `style` attribute or a style sheet without a check, because a value can reach CSS. Compare with a list of allowed values, or accept only a color pattern.

The type `site-design` belongs to the theme library. Never declare it: the manifest push refuses it with 422, see [Errors of the manifest](#errors-of-the-manifest).

### Presentations

| Field type | `presentation` values |
| --- | --- |
| `enum` | `segmented`, `icon-segments`, `chips`, `layout-picker` |
| `multi-enum` | `chips` |
| `asset` | `numbered-points` |

`layout-picker` works only on a field with the key `layout`.

### Form fields

`{ type: 'form-destination' }` lets the editor choose where a form sends its data. The site manager defines destinations in **Settings**, under the **Forms** section of the site. A destination can be an extension, and the sources file of your own frontend can export one (see [delivery/records.md](./delivery/records.md#a-form-destination-of-the-frontend)). The value is the destination name. Never put an address or a secret into a block field.

Vitrant recognizes a form by these block types and keys. Use them exactly, or a submission fails.

| Block type | Required keys | Optional keys |
| --- | --- | --- |
| `form` | `name` (text), `destination` (`form-destination`), slot `fields` | `heading` |
| any block that holds a question | a field of type `form-input` | - |
| `newsletter` | `destination` (`form-destination`) | `name`, `emailLabel` |
| `form-field` (old block) | `label`, `name`, `kind` | `required` (boolean), `options` (one choice for each line, for `select`) |

A question is a block with one field of type `form-input`. Build a new form from such blocks, one block for each input type. The field type holds the label, the name, and the answer settings. See [Typed form inputs](#typed-form-inputs). The form slot `fields` can also hold other blocks, such as a block that lays out two questions in a row. See [Layout blocks in a form](#layout-blocks-in-a-form).

Give the slot `fields` a `start`, so that a new form comes with its questions. See [Starting blocks](#starting-blocks).

```ts
fields: {
  allow: ['form-text', 'form-email', 'form-textarea'],
  addLabel: 'Add field',
  start: [
    { type: 'form-text', props: { answer: { label: 'Your name', name: 'name', input: 'text', required: true } } },
    { type: 'form-email', props: { answer: { label: 'Your email', name: 'email', input: 'email', required: true } } },
    { type: 'form-textarea', props: { answer: { label: 'Your message', name: 'message', input: 'textarea', required: true } } },
  ],
},
```

The block `form-field` is the old way to build a form. It keeps working for content that uses it, and a form can mix it with typed blocks. Do not use it for a new form. Its `kind` is `text`, `email`, `tel`, `textarea`, `select`, or `checkbox`.

A form name matches `^[a-z][a-z0-9-]{0,63}$`. A field name matches `^(?!website$)[a-z][a-z0-9_-]{0,63}$`, because `website` is the hidden spam field. The constants are `FORM_NAME_PATTERN`, `FORM_FIELD_NAME_SCHEMA_PATTERN`, and `HONEYPOT_FIELD`. Submission is in [delivery/forms.md](./delivery/forms.md#forms).

### Embeds

An embed is a block of type `embed` with a `text` field `url` that has `validators: ['embed-url']`.

```ts
import type { BlockSchema } from '@vitrant/core'

const schema: BlockSchema = {
  type: 'embed',
  label: 'Embed',
  schemaVersion: 1,
  fields: {
    url: { type: 'text', required: true, max: 2000, validators: ['embed-url'], label: 'Address' },
    title: { type: 'text', max: 120, label: 'Frame title', semantics: { role: 'caption' } },
  },
}

export default schema
```

The providers are `youtube`, `vimeo`, `google-maps`, `openstreetmap`, `codepen`, and `spotify`. A site can allow fewer of them under **Embeds** in its settings. Render with the embed helper of your adapter, never with the stored value as the frame source, because only the helper builds a checked address. The stored value is what the editor pasted: the address or the iframe code of the provider. Read it only through the embed helper of your adapter, never as a link or as a frame source.

| Message | Cause | Fix |
| --- | --- | --- |
| `This site does not allow embeds from X. ...` | The site list does not have the provider. | Allow it in the site settings. |
| `This X URL cannot be embedded. Paste the URL of ...` | The address is the wrong page of the provider. | Paste the address that the message names. |
| `The URL is not one this site can embed. Paste a link from ...` | No provider matches. | Use a listed provider. |

### Semantics

| Role | Field type | Meaning |
| --- | --- | --- |
| `heading` | `text`, `richtext` | A heading. `level` 1 to 6 (default 2), or `levelField`: the key of an `enum` or `number` field. |
| `summary`, `caption`, `body` | `text`, `richtext` | A summary, a caption, or running text. |
| `alt` | `text` | The alt text of the media. |
| `decorative` | `boolean` | The media carries no information. |
| `media` | `asset` | The main media. |
| `primaryLink` | `link` | The main link. |
| `none` | any | No role. |

Each role except `heading` and `none` can be used on one field of a schema. Vitrant reads roles for the outline, heading anchors, search, and quality checks. Always give a heading field the role `heading`, because the table of contents and the anchors come from it.

### Messages an editor can see

| Message | Cause |
| --- | --- |
| `The text must have at most N characters. It has X.` | Longer than `max`. |
| `The value must be one of: ...` | An `enum` value that is not an option. |
| `The link kind must be one of: ...` | A link kind outside `kinds`. |
| `The value must be an ISO 8601 date string.` | A bad date. |
| `Rich text must be a document object, not a plain string. The block needs a migration that wraps the text.` | A field changed from `text` to `richtext`. Restore the type and add a new field. |
| `This list shows at most N items. It is set to X.` | A query above `maxLimit`. |
| `Add at least N items. There are X.` and `Keep at most N items. There are X.` | A repeater count. |

## Slots

Read this when a block or a template holds other blocks.

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `label` | string | from the key | The name in the admin. |
| `allow` | list of block types | none | The types the slot accepts. |
| `itemType` | block type | none | Makes a repeatable list: add, remove, and reorder in the form. |
| `min`, `max` | number | none | The child count. |
| `require` | `{ type, min, max? }[]` | none | A count for one type. |
| `addLabel` | string | `Add to <label>`; without a `label`, `Add <block>` when one block type fits, else `Add block` | The add button of a repeatable list. |
| `defaultItem` | `{ type, props?, slots? }` | `itemType` | The block that the add button creates. `slots` works as in `start`. |
| `start` | `{ type, props?, slots? }[]` | none | The blocks the slot holds when its entry or its block is new. See [Starting blocks](#starting-blocks). |

A slot needs `allow` or `itemType`. Types in `require` and `defaultItem` must be allowed. The sum of the required minimums must fit `max`. A placed variant counts as an allowed block when its block is allowed.

```ts
import type { BlockSchema } from '@vitrant/core'

const schema: BlockSchema = {
  type: 'card-row',
  label: 'Card row',
  schemaVersion: 1,
  fields: {
    title: { type: 'text', inline: true, max: 80, semantics: { role: 'heading', level: 2 } },
  },
  slots: {
    cards: { label: 'Cards', itemType: 'card', addLabel: 'Add a card', max: 6 },
  },
}

export default schema
```

The `card` block is `internal: true` when it must not stand alone.

Render a slot with the slot component of your adapter, and mark its container element, so the editor can drop blocks there. See [editing.md](./editing.md#slots-in-edit-mode).

- Always render a slot container in edit mode, also when it is empty, because the editor cannot add into a missing element.
- Always test your layout with each count from zero to `max` children, see [editing.md](./editing.md#look-and-layout).
- Never read the markup of a child. Read its `props` only to arrange it.

### Starting blocks

`start` gives a new entry or a new block its first blocks. Put it on a template `root` or on a slot of a block. The editor can change or remove these blocks.

- `props` go over the field defaults. A `query` field that has no value gets a new list, see [A list block](#a-list-block).
- `slots` gives the blocks of each slot of a starting block. A slot that you leave out starts with its own `start`. `slots: { key: [] }` keeps that slot empty.
- Each new block gets a new id.
- A start can hold fewer blocks than `min`. A required field without a value stays empty, and the editor fills it before publish.

The build refuses a start, and the message names the template or the block, the slot, and the problem, when:

- a block type, a slot, or a field is unknown, or the slot does not allow the type;
- the start holds more blocks than `max` or than the `max` of a `require` count;
- a form field is outside a form, or two form fields have the same name;
- a value does not fit its field, or the value is an asset, a reference, a record, or a link of the kind `internal` or `asset`, because these belong to one site;
- a start holds its own block again without end.

A manifest with a `start` or with `slots` in a `defaultItem` has format 1.9. Upgrade the Vitrant install before you deploy such a frontend. See [overview.md](./overview.md).

A new entry gets the start of its template root in the admin and through the write API when the call sends no `root`. See [import.md](./import.md).

## Inline fields

Read this when an editor must type on the page.

A field is inline when its type is `text` or `richtext` and it has `inline: true`. No other type can be inline. A template field is never edited on the page.

These values are panel fields. The editor changes them in the panel at the right side, never by typing on the page:

- Every field of a template, such as the title, the description, and a date of an article. The panel shows them while no block is selected. To show one on the page, draw it from the properties of the entry. For a text that the editor types on the page, use an inline field of a block.
- Alt text, link targets, and form settings.
- Every cell of a `table` field. When a task needs cells that are typed on the page, make the table a block with a slot of row blocks, and give each row block one inline `text` field for each cell. The columns are then fixed by your code, and the editor loses the spreadsheet paste of the `table` field.

| Field | What the editor does on the page |
| --- | --- |
| `text` | Types plain text. Enter commits a single-line field. |
| `text` with `multiline` | Types several lines. |
| `richtext` | Types only while the value is one plain line. Otherwise the editor uses the panel. |

Mark the element that shows the value and nothing else, with the field helper of your adapter. See [editing.md](./editing.md#inline-editing).

- Always give the marked element only the value of the field, because the editor replaces its text.
- Always render the marked element in edit mode when the value is empty, so the editor can click it.
- Never mark a field of a `serverOnly` block, because the lint rejects it.

## Templates

Read this when you add a page type, a data type, a menu, a file route, or settings.

A template defines the fields of an entry and the blocks its root accepts. A template file is `name.schema.json` or `name.schema.ts` in the templates folder of your stack.

| Name | Type | Default | Effect |
| --- | --- | --- | --- |
| `name` | lowercase id with `-`, required | - | The stored template name. Never rename it. |
| `label` | string, required | - | The name the editor sees. |
| `schemaVersion` | integer from 1, required | - | See [Schema changes](#schema-changes). |
| `kind` | `page`, `data`, `menu`, `file`, `settings` | `page` | What an entry of the template is. |
| `fields` | object, required | - | The same field definitions as a block. |
| `root` | slot definition, required | - | The blocks the entry accepts. |
| `ownPage` | boolean | `false` | For `data`: each entry gets its own address from its title. |
| `titleField` | field key | `title` | The property that names an entry. |
| `description`, `translations` | | none | Guidance. |
| `fieldOrder`, `sections` | | declared order | As on a block. |

The field key `$sample` is reserved. Template field values arrive in `snapshot.properties` and in `context.entry.properties`.

| Kind | Has an address | Root blocks | Use |
| --- | --- | --- | --- |
| `page` | yes | allowed | A page. |
| `data` | only with `ownPage: true` | at least one type | Articles, products, people, and other records. |
| `menu` | no | allowed | A menu. See [Menus](#menus). |
| `file` | yes | none: `"root": { "allow": [] }` | A file at an address. |
| `settings` | no | none | See [Frontend settings](#frontend-settings). |

Every template except `file` and `settings` must allow at least one block type at its root, also a `data` template that you read only through lists.

Vitrant has its own template for variants. A template of kind `variant` is ignored. The kinds `audience` and `experiment` belong to Vitrant. Your integration declares no other kinds.

### A page template

```json
{
  "name": "page",
  "label": "Page",
  "schemaVersion": 1,
  "fields": {
    "title": { "type": "text", "required": true, "max": 120, "semantics": { "role": "heading", "level": 1 } },
    "description": { "type": "text", "max": 160, "semantics": { "role": "summary" } },
    "robots": { "type": "enum", "options": ["index,follow", "noindex,follow", "index,nofollow", "noindex,nofollow"] },
    "ogImage": { "type": "asset", "accept": ["image"], "label": "Share image" }
  },
  "root": { "allow": ["hero", "card-row", "embed"] }
}
```

The head helpers read these property names. A name that the template does not declare adds nothing to the head. See [delivery/head-and-search.md](./delivery/head-and-search.md#the-head-of-a-page).

| Property | Field type |
| --- | --- |
| `title`, `description`, `canonical`, `ogTitle`, `ogDescription` | `text` |
| `robots` | `enum` of the four values above |
| `ogImage` | `asset` |
| `structuredData` | `text`, JSON-LD. Invalid JSON is not written. |

### A file template

A file template must have an `asset` field with the key `file`. Use `FILE_TEMPLATE_FIELDS`, which also gives the download name, the browser behavior, the delivery, and the sitemap switch.

```ts
import { FILE_KIND, FILE_TEMPLATE_FIELDS, type TemplateSchema } from '@vitrant/core'

const schema: TemplateSchema = {
  name: 'document',
  label: 'Document',
  schemaVersion: 1,
  kind: FILE_KIND,
  fields: {
    title: { type: 'text', required: true, max: 120 },
    ...FILE_TEMPLATE_FIELDS,
  },
  titleField: 'title',
  root: { allow: [] },
}

export default schema
```

Serving the file is in [delivery/pages.md](./delivery/pages.md#file-routes).

## Collections, listings, and references

Read this when a page shows other entries.

### Collections

A collection is a named view of entries in the admin. Declare collections in the options of your integration.

| Name | Type | Required | Effect |
| --- | --- | --- | --- |
| `key` | lowercase id with `-` | yes | The id. |
| `label` | string | yes | The name in the admin. |
| `templates` | list of template names, at least one | yes | The entries of the collection. |
| `defaultSort` | `{ field, direction: 'asc' \| 'desc' }` | no | The order of the list view and of a new list block. |
| `columns` | list of field keys, or `title`, `path`, `status`, `locale`, `template`, `kind`, `updatedAt`, `updatedBy` | no | The columns of the list view. |

```json
{
  "key": "articles",
  "label": "Articles",
  "templates": ["article"],
  "defaultSort": { "field": "publishedAt", "direction": "desc" },
  "columns": ["title", "publishedAt"]
}
```

### A list block

A list block is a block with a `query` field.

```ts
import type { BlockSchema } from '@vitrant/core'

const schema: BlockSchema = {
  type: 'article-list',
  label: 'Article list',
  schemaVersion: 1,
  fields: {
    title: { type: 'text', inline: true, semantics: { role: 'heading', level: 2 } },
    query: { type: 'query', required: true, maxLimit: 20, fixed: { filters: { templates: ['article'] } } },
  },
}

export default schema
```

A new list block gets its `query` value: the `default` of the field, else what the field fixes and at most 10 entries. A block that the template root requires or starts with gets it too, in the admin and through the write API.

The published value of `query` is a `ResolvedListing`: `{ query: ListingQuery, items: ListingItem[] }`. `isResolvedListing(value)` tests it. In edit mode the value can be the stored query for a short time, so always test it.

| `ListingItem` key | Type | Meaning |
| --- | --- | --- |
| `entryId` | string | The entry. |
| `locale`, `kind`, `template` | string | Its language, kind, and template. |
| `path` | string, optional | The link address, with the language and the domain where needed. Missing for an entry without a page. |
| `version` | string | The entry version. |
| `properties` | object | The template values. |
| `draft` | `true`, optional | Only in edit mode and preview: the item shows unpublished changes. |

Links and assets inside `properties` resolve. A `query` or `reference` field inside `properties` is not resolved: it holds the stored value.

Use `item.path` as the `href` without changes. Draw an item without `path` as text.

| `ListingQuery` key | Type | Meaning |
| --- | --- | --- |
| `source` | string | `entry-kind`. |
| `limit` | 1 to 500 | The number of items. |
| `sort` | `{ field, direction }` | A property name of the entries. Text sorts without case and accents. |
| `filters` | object | The table below. |
| `pins` | list of entry ids | **Pinned item** entries: they come first, in this order. |
| `fallback` | `default-locale` | Fills with entries of the default language. |
| `excludeSelf` | boolean | By default a list leaves out the entry it is on. |

| Filter | Type | Meaning |
| --- | --- | --- |
| `templates` | list | Only these templates. |
| `kind` | string | Only this kind. |
| `tags` | list | Entries whose `tags` property has all of these. |
| `sameTags` | boolean | Entries that share a tag with the page of the list. |
| `dateField`, `from`, `to` | property name and day | A period. `from` and `to` are `YYYY-MM-DD`, `today`, `today+7d`, or `today-30d`. |
| `pinsOnly` | boolean | Only the pinned entries. |

For the tag filters, declare a field with the key `tags` whose value is a list of strings, for example a `multi-enum` field.

- There is no pagination and no offset. A list returns up to `limit` items.
- A list never holds audiences, experiments, or settings.
- A page of a country also lists the Global entries that the country shows.
- A pin of another site, or a pin the country does not show, is left out.
- A source or filter that fails gives an empty list and a warning.
- Always render the empty list: show nothing, or a sentence that you write.

A publish of an entry also refreshes the pages whose lists show it.

### References

A `reference` field points to one entry. In a published page the value is a `ListingItem`, or `null` when the target is not published or not shown for the country. In edit mode the value can still be `{ entryId }`. Test with `isListingItem(value)` from `@vitrant/core` before you read `properties`.

### Variants

A variant is one block that editors keep once and place on several pages. You declare nothing for variants. Your components render them like all other blocks. A block of a placed variant has `editable: false`.

## Frontend settings

Read this when editors must change values for the whole site, such as a logo, a phone number, or a footer line.

Declare one template of kind `settings`. A manifest can have only one.

```json
{
  "name": "site-settings",
  "label": "Site settings",
  "schemaVersion": 1,
  "kind": "settings",
  "fields": {
    "siteName": { "type": "text", "max": 40, "label": "Name on your website" },
    "logo": { "type": "asset", "accept": ["image"] },
    "contactPage": { "type": "link", "kinds": ["internal"] }
  },
  "root": { "allow": [] }
}
```

The admin then shows these fields in **Settings** of the site, in the section **Name, logo and contact**. This file set calls them the frontend settings. A site whose manifest has no settings template has no such section. Editors change the values and choose **Publish settings**. Settings reach the website only after a publish.

### Read the settings

Your adapter has a function for the settings. The framework-free call is `readSiteSettings` from `@vitrant/core`:

```ts
import { createApiContentSource, readSiteSettings, settingsAssetUrl, settingsLink } from '@vitrant/core'

const source = createApiContentSource({ baseUrl: 'http://127.0.0.1:4400', siteId: 'demo' })
const settings = await readSiteSettings(source, 'en', { assetBaseUrl: 'http://127.0.0.1:4400/assets' })
const logo = settingsAssetUrl(settings, settings['logo'])
const contact = settingsLink(settings, settings['contactPage'])
```

English (`en`) in this sample is an example. Give the language of the page.

| Function | Returns |
| --- | --- |
| `readSiteSettings(source, locale, { assetBaseUrl? })` | `SiteSettings`: the properties by field key, or `{}` when nothing is published. Pass `assetBaseUrl` to get asset and link addresses. |
| `settingsAssetUrl(settings, ref)` | The address of an asset value, or `undefined`. |
| `settingsLink(settings, ref)` | `{ href, external, rel? }`, or `undefined` for an internal target without a page. |

`readSiteSettings` can also return the keys `_assetUrls`, `_linkPaths`, `_designTokens`, and `_designLayouts`. Never declare field keys that start with `_`.

- Always give every settings value a fallback, because a new site has no published settings.
- Never put a key, token, or password into settings, because settings are public.
- A setting is one value for all languages, unless it is a `translatable` text field.
- Never rename the settings template, because the stored settings keep the old name and the promotion gate refuses the change.
- Do not use `richtext` for settings. Use `text`.

Verify: publish the settings in the admin and reload a page of the site.

Do not declare a `design` section or a `site-design` field in your frontend. **Site Design** is only for sites on the theme library, and a custom frontend never shows it. The manifest push refuses both with 422 `site-design-library-only`. The admin writes: `Your website brings its own design. Only a website with a theme has its design edited in Vitrant, so this site has no Site Design, and visitors see no change.`

## Menus

Read this when the site has a navigation or a footer menu.

A menu is an entry of a template with `kind: 'menu'`. It publishes as a block tree, and your blocks render it. The adapter draws no menu markup for you.

```json
{
  "name": "menu",
  "label": "Menu",
  "schemaVersion": 1,
  "kind": "menu",
  "fields": {
    "title": { "type": "text", "required": true, "max": 60 },
    "key": { "type": "text", "required": true, "max": 40, "pattern": "^[a-z][a-z0-9-]*$" }
  },
  "root": { "itemType": "menu-item", "addLabel": "Add menu item", "max": 40 }
}
```

```ts
import type { BlockSchema } from '@vitrant/core'

const schema: BlockSchema = {
  type: 'menu-item',
  label: 'Menu item',
  schemaVersion: 1,
  internal: true,
  fields: {
    label: { type: 'text', required: true, inline: true, max: 60 },
    link: { type: 'link', kinds: ['internal', 'external'] },
  },
  slots: { items: { label: 'Nested items', itemType: 'menu-item', max: 20 } },
}

export default schema
```

The key of a menu is its `key` property when it matches `^[a-z][a-z0-9-]*$`, and the entry id otherwise. Your code asks for a menu by key, so tell editors which key to use.

The menus of one language are a `MenuTable`: `{ menus: Record<key, EntrySnapshot> }`. A content source returns them with `menus(locale)`, and your adapter has a function for them. Render `menus[key].root` with the node list of your adapter and `menus[key]` as the snapshot, so links resolve.

- A key can be missing. Render no menu then, without an error.
- A language without its own menu gets the menu of the default language. Its links lead to the published translation of each page, else to the page in the language of the menu. Such a menu snapshot has `borrowedHomeHref`, the home page that a logo links to.
- A country gets the Global menu for a key it has no own menu for.
- A link to a target that is no longer public has no address. Show the label alone.

## Header and footer

Read this when you build the header or the footer of the site.

### What Vitrant gives and what it does not

| Vitrant gives | Where |
| --- | --- |
| The menus of the site, read by key and by language | [Menus](#menus) |
| One settings template for the name, the logo, the contact data, and the footer line | [Frontend settings](#frontend-settings) |
| The edit regions: on the edit page a menu entry is drawn in the header or the footer where it lives | [The edit frame](./editing.md#the-edit-frame) |
| The right-click menu on the site header and the site footer, with **Edit** and the name of the menu | [Right-click menu](./editing.md#right-click-menu) |

Vitrant gives no markup and no style. Your project draws the header and the footer with its own elements. The design comes from the user.

### The parts

A header holds these parts. Draw only the parts the site has.

- The brand: the name and the logo, read from the settings.
- The header menu, read by its key.
- Extra blocks that the template of the header menu allows, such as a search field, and a switch for the language and a switch for the country. A switch is built from the language versions and the country versions of the page, never from guessed addresses.
- A menu button on phones, which opens and closes the header menu.

A footer holds these parts.

- The footer menu, read by its key.
- Legal links, such as the imprint and the privacy page. Make them items of the footer menu, so that an editor changes them.
- The footer line, read from the settings.
- A link to the privacy choices, when the site asks for consent. See [Consent](./delivery/visitor-rules.md#consent).

### Rules

- Always read every visible word of the header and the footer from the menus and the settings. Never write a name, a link, a language, a country, or a menu key into your code as a fact of one site.
- Always read which menus the site has, and use their keys. Write the key into the description of the template, so that editors know which key to use.
- A missing menu draws nothing, without an error. An empty menu hides its region, so that no gap stays.
- A language without its own menu gets the menu of the default language. A country gets the Global menu for a key it has no own menu for. See [Menus](#menus).
- A link to a target that is no longer public has no address. Show the label alone.
- Always draw the site header in a `header` element and the site footer in a `footer` element, outside the blocks and outside `article`, `aside`, `main`, `nav`, `section`, and `dialog`. The right-click menu finds them by these elements.
- On the edit page, draw a menu entry in its own region: a header menu in the header, a footer menu in the footer. The editor then edits it as the header or the footer. See [The edit frame](./editing.md#the-edit-frame).

### A footer menu template

A footer menu is a menu entry with the key of the footer. Its template has the kind `menu`, the fields `title` and `key`, and a root that allows the blocks of the footer.

**Example only.** The key `footer`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

```json
{
  "name": "footer-menu",
  "label": "Footer menu",
  "description": "The links at the end of every page, such as the imprint and the privacy page.",
  "schemaVersion": 1,
  "kind": "menu",
  "titleField": "title",
  "fields": {
    "title": {
      "type": "text",
      "required": true,
      "max": 60,
      "label": "Menu name",
      "description": "The name that editors see in the list of menus."
    },
    "key": {
      "type": "text",
      "required": true,
      "max": 40,
      "pattern": "^[a-z][a-z0-9-]*$",
      "label": "Place",
      "description": "The place on the site that shows this menu. The site reads \"footer\".",
      "example": "footer"
    }
  },
  "root": {
    "itemType": "menu-item",
    "allow": ["locale-switch", "country-switch"],
    "addLabel": "Add link",
    "min": 1,
    "max": 40
  }
}
```

`menu-item` is the block of [Menus](#menus). `locale-switch` and `country-switch` are blocks that your site declares. Leave them out when the site needs no switch in the footer.

### How to check

1. Right-click the header in the admin. The menu offers **Edit** with the name of the header menu. Edit a link, publish, and reload the page. Do the same for the footer.
2. Open a page in a language that has no menu of its own. The header and the footer show the menu of the default language.
3. Remove the key of a menu in a test site, or open a site that has no footer menu. The page draws without the footer menu and without an error.
4. Change the name or the footer line in the site settings and publish them. The header and the footer show the change on the next load.

## Layouts and section styles

Read this when editors must choose the arrangement of a block.

### Layouts

For a choice of arrangements of one block, declare an `enum` field with the key `layout`.

```json
{
  "layout": {
    "type": "enum",
    "options": ["stacked", "split"],
    "labels": { "stacked": "Stacked", "split": "Split" },
    "presentation": "layout-picker",
    "design": true,
    "default": "stacked"
  }
}
```

Read `node.props.layout` and give a missing or unknown value the layout of your first option.

### Section styles

A section style arranges the items of a block by position, such as one large item and a list. Declare the styles once in your frontend code. Pass the list to your integration (option `sectionStyles`), and import the same list in the component.

| Name | Type | Required | Effect |
| --- | --- | --- | --- |
| `id` | lowercase id | yes | The stored value. |
| `label` | string, 60 or less | no | The name in the picker. |
| `roles` | `{ id, min, max }[]` | yes | The positions. `min` 0 to 50, `max` 1 to 50. The roles must cover the range of the style. |
| `min`, `max` | 1 to 50 | yes | The item count of the style. |
| `phoneMap` | lowercase id | yes | A name for the phone arrangement. Your CSS decides what it does. |
| `fallback` | style id or `null` | no | The style to draw when there are too few items. No loop. |

The block needs one `section-style` field and exactly one slot.

```ts
import type { SectionStyleDeclaration } from '@vitrant/core'

export const SECTION_STYLES: readonly SectionStyleDeclaration[] = [
  {
    id: 'list',
    label: 'List',
    roles: [{ id: 'items', min: 1, max: 24 }],
    min: 1,
    max: 24,
    phoneMap: 'stack',
    fallback: null,
  },
  {
    id: 'feature-list',
    label: 'Feature and list',
    roles: [
      { id: 'feature', min: 1, max: 1 },
      { id: 'list', min: 2, max: 5 },
    ],
    min: 3,
    max: 6,
    phoneMap: 'stack',
    fallback: 'list',
  },
]
```

Draw with `sectionStylePlan` from `@vitrant/core`:

```ts
import { type ProjectedNode, sectionStylePlan } from '@vitrant/core'
import { SECTION_STYLES } from './section-styles.ts'

export function arrange(node: ProjectedNode) {
  const items = node.slots?.['items'] ?? []
  const style = typeof node.props['style'] === 'string' ? node.props['style'] : 'list'
  const plan = sectionStylePlan({ style, styles: SECTION_STYLES, items })
  return plan.ok ? plan.value : undefined
}
```

| Plan key | Meaning |
| --- | --- |
| `requested`, `style` | The stored style, and the style to draw. |
| `placed` | `{ item, role }[]` in order. |
| `notPlaced` | Items above `max`. Visitors do not see them. The editor shows **Not placed** with the reason. |
| `fallback` | `{ from, cause: 'count' \| 'not-drawn', reason }` when another style is drawn. |

When the stored id is not declared, the result is `{ ok: false }`. Draw all items as a plain list then. The editor reads reasons such as `X needs N items, so this section shows as Y.`

## Guidance and example images

Read this when editors must find the correct block.

| Key | Where it shows |
| --- | --- |
| `label`, `category` | The **Blocks** panel. |
| `description`, `useWhen` | The description of the block. |
| `synonyms` | The search of the panel. |
| `example` | The picture of the block. |
| `placeholder` | The empty block on the page. |
| field `description`, `example` | The form. |

Translate guidance with `translations`, by language tag. These are the words that editors read, so they follow the language of the editor's browser, not the languages of the site. German (`de`) below is an example:

```json
{
  "translations": {
    "de": {
      "label": "Aufmacher",
      "description": "Der Anfang einer Seite.",
      "useWhen": "Einmal ganz oben verwenden.",
      "synonyms": ["Banner"],
      "fields": { "headline": { "label": "Überschrift" } }
    }
  }
}
```

An example image is either the `example` key of the schema, or a file in the folder `_vitrant/examples/` of your public folder. The file name is the block type with every `/` replaced by `__`, with the suffix `.webp` or `.png`. The build adds the address of each file that exists. The `example` key wins. An internal block gets no image. You make these image files yourself, for example from a screenshot of the block.

## The manifest

Read this when you connect the build of your frontend to Vitrant.

The manifest is the JSON description of your frontend: blocks, templates, collections, and facts such as languages and delivery modes. The admin builds its forms and its **Blocks** panel from the active manifest. The API validates content with it.

### Contents

| Key | Content |
| --- | --- |
| `manifestVersion` | The manifest format: `1.7`, `1.8` when a field declares `formerName`, or `1.9` when a slot declares `start` or a `defaultItem` declares `slots`. |
| `frontendId` | Must equal the **Frontend id** of each site that uses the frontend. |
| `deploymentId` | The id of this build. |
| `requires` | `{ fieldTypes, conditionTypes, querySources, embedProviders }`: what Vitrant must provide. |
| `blocks`, `templates`, `collections` | Your declarations. |
| `frontend` | `canvasWidth`, `sectionStyles`, `delivery`, `search`, `languages`, `siteUrl`, `deliverySupport`, `requestRules`, `longTables`. |

Your integration builds the manifest from the schema files. It fills `requires.fieldTypes` from the field types and validators you use. Add `requires.embedProviders` only when your frontend cannot work without those providers: a site that does not allow one then refuses the manifest.

`canvasWidth` is the page width of the editor canvas, 320 to 3840, default 1280. Set it to the width of your desktop layout.

The stock image provides the field types `table`, `repeater`, `form-input`, `form-destination`, the design field types, the validator `embed-url`, the query source `entry-kind`, and the six embed providers. It provides no way to add your own field type, query source, or validator. Always build with the listed types.

### Build and push

The build of your integration does these steps. The files of your stack give the commands and options.

1. It finds the schema files and the components.
2. It builds the manifest and stops with `The manifest is not valid:` and each problem.
3. It lints the manifest and stops on an error.
4. It writes JSON Schemas.
5. It pushes the manifest, when you turn the push on.

The push is `POST {api}/api/v1/manifest/{frontendId}` with `authorization: Bearer <manifest token>` and the body `{ manifest, environment?, activate? }`. The default environment is `production`. The answer is 200 when the manifest passes the promotion gate, and 409 with a report when it does not. `GET {api}/api/v1/manifest/{frontendId}/active?environment=` with the same header returns `{ frontendId, deploymentId, manifest, receivedAt }`, or 404 when nothing is active. The token is in [overview.md](./overview.md#tokens-secrets-and-where-they-live).

For your own script, `@vitrant/devkit` exports `readFrontendSchemas`, `discoverFrontend`, `buildFrontendManifest`, `emitManifest`, `serializeManifest`, `pushManifest`, `sendManifest`, and `lintManifest`. Read their signatures in the type declarations of the package.

### Development sync

A development server of an integration pushes the manifest again after each schema save. Sync uses a loopback address by default. Set `VITRANT_SYNC_MANIFEST=true` to use another host.

| Message | Cause | Fix |
| --- | --- | --- |
| `The Vitrant manifest is not synced with the API. Set VITRANT_MANIFEST_TOKEN to the same value on the frontend and the API.` | No token. | Set `VITRANT_MANIFEST_TOKEN`. |
| `Vitrant manifest <id> is active in the API: N blocks, M templates, content <hash>. The admin picks it up within seconds.` | Success. | None. |
| `Vitrant manifest unchanged: the API already runs content <hash>, activated as deployment <id>. Nothing to sync.` | No schema change. | None. |
| `The Vitrant API at <url> did not answer, so the manifest was not synced: ...` | The API is down or the address is wrong. | Start the API, then save a schema again. |
| `... does not accept the manifest token ...` | A wrong token. | Copy the token again. |
| `The Vitrant API refused manifest <id>. The previous manifest stays active and the admin keeps using it.` | The promotion gate. | Read the report and fix the schema. |
| `Vitrant warning: Block "<label>" (<type>) no longer declares the field "<key>". N entries hold a value in this field. ...` | A removed or renamed field that stored entries still hold. The manifest is active. | Declare the field again. For a rename, declare `formerName: "<key>"` on the new field and raise `schemaVersion`. See [Rename a field](#rename-a-field). |

### Errors of the manifest

| Message | Fix |
| --- | --- |
| `Manifest format X is newer than this API reads (Y). Upgrade the API before the frontend.` | Upgrade the Vitrant install. |
| `Manifest format major N is not supported. Supported: 1.` | Use matching package versions. |
| `Block type "X" is declared more than once.` | Give each schema its own `type`. |
| `The field "X" names its own key as its former name. ...` | Name the key the field had before, or remove `formerName`. |
| `The field "X" names "Y" as its former name, but "Y" is still a field here. ...` | Remove the field `Y`, or remove `formerName`. A former name is a key the schema no longer declares. |
| `The fields "X" and "Z" both name "Y" as their former name. ...` | Keep `formerName: "Y"` on one field only. |
| `A field takes one former name, a text such as "title".` | Give `formerName` one key, not a list. |
| 422 `site-design-library-only`: `Site Design is for the theme library only. The frontend "X" is a custom frontend. Remove ...` | Remove the `design` option and each `site-design` field. Do not use the frontend id `theme-library` for a custom frontend: it is the id of the theme library, and a site route refuses it for a site that no theme made with 422 `theme-library-frontend`. |
| `Slot references the unknown block type "X".` | Add the block, or remove it from `allow`. |
| `Entry kind "X" is not built in and not declared in "kinds".` | Use a built-in kind. |
| `Template "X" makes file routes, so it must declare the asset field "file".` | Add `FILE_TEMPLATE_FIELDS`. |

## Generated types and JSON Schemas

Read this when you want typed block props or editor help in JSON files.

### JSON Schemas

The integration writes three JSON Schema files into its build output: `block-schema.json`, `template-schema.json`, and `portable-content.json` for seed documents. Point `$schema` of a `.schema.json` file at the matching one. The files of your stack give the folder.

### TypeScript types

No integration writes TypeScript types for you. `generateManifestTypes(manifest, options?)` from `@vitrant/devkit` returns the source text of one module. `generateBlockTypes(schema, options?)` does one block.

```ts
import { writeFile } from 'node:fs/promises'
import { generateManifestTypes } from '@vitrant/devkit'
import type { Manifest } from '@vitrant/core'
import manifestJson from './manifest.json' with { type: 'json' }

await writeFile('vitrant-types.ts', generateManifestTypes(manifestJson as unknown as Manifest))
```

Use the path of the manifest file that your build writes. The files of your stack name it.

| Option | Type | Effect |
| --- | --- | --- |
| `contentModelImport` | string | The import path of the content model types. The default is `@vitrant/core`. A project that installs only a framework package sets this to that package. |
| `customFieldTypes` | `Record<type, string \| { type, from?, importName? }>` | The TypeScript type of a field type that would be `unknown`. |

The module has, for each block, `<Name>Props`, `<Name>Slots`, `<Name>SlotName`, `<NAME>_SLOT_TYPES`, and `<Name>Block`. For each template it has `<Name>Properties`. It also has `BlockTypeMap`, `BlockType`, `TemplateTypeMap`, and `TemplateName`. It throws when two names give the same identifier.

| Field type | TypeScript type |
| --- | --- |
| `text`, `date` | `string` |
| `number`, `boolean` | `number`, `boolean` |
| `enum` | a union of the options |
| `asset` | `AssetRef` |
| `link` | `LinkRef`, narrowed by `kinds` |
| `reference` | `ListingItem \| EntryReference \| null` |
| `query` | `ResolvedListing` |
| `record` | `RecordValue<unknown> \| null`, or a list of them with `max` |
| `richtext` and other types | `unknown` |

A prop is optional unless the field is required. A draft can miss a required value, so keep your guards.

## Schema changes

Read this when you change a schema of a site that has content.

Stored content stays. A new schema must read old content.

**Raise `schemaVersion` only to rename a field with `formerName`.** Any other higher version needs a migration, the stock image holds none for your schemas, and the promotion gate then refuses the manifest. For every other change, keep the number and make only changes that keep stored content valid.

Never lower `schemaVersion`, because content with a higher version is an error.

| Change | Do it | Result for stored content |
| --- | --- | --- |
| Add an optional field | yes | The field is empty. Give your component a fallback. |
| Add an enum option, raise a `max`, lower a `min` | yes | Stays valid. |
| Change a label, description, or guidance | yes | No change. |
| Add a block or a template, or allow more types in a slot | yes | No change. |
| Remove a field | possible | The value stays and the editor sees a warning. The push warns too. |
| Rename a field | yes, with `formerName` and the next `schemaVersion` | Vitrant moves each value to the new key. See [Rename a field](#rename-a-field). |
| Rename a field without `formerName` | no | The old value stays under the old key, and the new field is empty. The push warns about the old key as a removed field. |
| Change a field type, lower a `max`, add a `pattern`, remove an enum option | no | The gate refuses when a stored value becomes invalid. |
| Make a field required | no | The gate refuses when an entry has no value. |
| Remove or rename a block or template that entries use | no | The gate refuses. |

A removed field never refuses a manifest. When stored entries hold a value in it, the push and the development sync print a warning. The warning names the block or the template, the field key, and the number of entries that hold a value. A field of a list counts as `<list>[].<key>`, such as `items[].caption`. `vitrant-schema lint <manifest.json> --previous <previous manifest.json>` warns about the same field before a push, without the number.

### Rename a field

Do these steps in one change:

1. Give the field its new key.
2. Add `formerName` with the old key to the field.
3. Raise `schemaVersion` of the block or the template by 1.
4. Change your component to read the new key.

```ts
export default {
  type: 'hero',
  label: 'Hero',
  schemaVersion: 2,
  fields: {
    headline: { type: 'text', label: 'Headline', formerName: 'title' },
  },
} satisfies BlockSchema
```

When the manifest is active, Vitrant moves the value of `title` to `headline` in every entry. It moves the value in the editor, in a preview, and at publish. The live pages that hold a value under the old key are published again with the value under the new key. A background job does this: the push answers at once, and the job publishes 50 pages at a time. **Settings, Frontends and manifests** shows its progress in the card of the frontend. No editor has to do anything. A page that an editor publishes while the job runs keeps the version of the editor. A page that the job cannot publish keeps its live version. It then has unpublished changes with the moved values, and an editor fixes the page and publishes it. The job covers the sites that render with the frontend when the manifest becomes active. A site that starts to use the frontend later keeps its live pages as they are until each page is published again.

- Vitrant moves a value only when the new key is empty. When an entry holds a value under both keys, both stay, and the push prints the removed-field warning for that entry.
- An empty value under the old key is dropped.
- A field of a list can have `formerName` too. Vitrant moves the value inside each item. The list itself can have a new key and a `formerName` in the same change.
- Keep `formerName` on the field in later versions. Content that nobody opened since the rename moves only while the field names its old key.
- A field takes one former name. For a second rename, give the field the newest old key. A value under the key of two renames back does not move, and the push warns about it.
- Each field must name another former key. A former name must not be a key the schema still declares.
- `formerName` without a higher `schemaVersion` moves nothing. The push warns: `The field "headline" declares "title" as its former name, but schemaVersion stays at 1, so nothing moves. Raise schemaVersion to 2.` The lint warns with the rule `former-name-without-step`, also for `formerName` at `schemaVersion: 1`.

When you need another breaking change, add a new field with a new key and keep the old field. Let your component read the new key first and the old key second. Remove the old field after editors move the content.

When you need a new shape of a whole block, add a new block type, such as `hero-wide`. Keep the old type and its component. Do not set `internal: true` on the old type while entries hold it at the top level, because the gate refuses that.

`@vitrant/core` exports `defineBlockMigration({ blockType, fromVersion, toVersion, name, migrate })` and `defineTemplateMigration`. They run only in a custom API image. No one outside this repository can build that image today, because the API package of Vitrant is published nowhere. Do not write a migration.

## The promotion gate

Read this when a manifest push is refused.

The **Promotion gate** runs on every push. It checks the manifest against the stored content of the sites of this frontend. A refused manifest changes nothing: the previous manifest stays active.

| Report | Cause | Fix |
| --- | --- | --- |
| Manifest validation problems | The manifest is not valid. | Fix the named schema. |
| `Host "x" does not provide every requirement: ...` | Vitrant lacks a field type, source, or provider. | Use the stock types, or upgrade the install. |
| `Block type "x" is not declared but N entries use it.` | You removed or renamed a block. | Keep the block. |
| `Template "x" is not declared but N entries use it.` | You removed or renamed a template. | Keep the template. |
| `N entries would stop validating under this manifest: ...` | A change made stored values invalid. | Make the change additive. |
| `N entries fail migration: ... No block migration moves "x" from version 1.` | You raised `schemaVersion` of a schema with no `formerName`. | Restore the old number. For a rename, declare `formerName` on the field. |
| `N entries would stop validating under this manifest: ... blocks only live inside other blocks.` | You set `internal: true` on a block that entries hold at the top level. | Remove `internal: true`. |
| `Settings template "X" cannot replace "Y": ...` | You renamed the settings template. | Restore the old name. |
| `Frontend "X" needs embeds from Y, and site "Z" does not allow them. ...` | `requires.embedProviders` and the site list differ. | Allow the provider, or remove the requirement. |

Only new errors block. An entry that was invalid before does not.

Always push the manifest from the same build that you deploy, because the admin draws forms for the active manifest and the page draws the deployed components.

## Lint, budgets, and CI checks

Read this when you set up a pipeline or read a lint report.

### Lint

`lintManifest(manifest, { previous? })` returns `{ findings, errors, warnings, suggestions }`. Pass the active manifest as `previous` to find removed fields. A finding is `{ rule, severity, path, message, fix }`. `formatLintReport(report)` writes it as text, and `lintBlocks(report)` returns true when there are errors. The build of your integration runs it.

| Rule | Severity |
| --- | --- |
| `manifest-invalid`, `server-only-with-inline-field`, `template-root-allows-nothing`, `slot-allows-nothing-visible`, `budget-without-justification` | error |
| `block-label-missing`, `block-description-missing`, `block-synonyms-duplicate`, `translation-field-unknown`, `field-label-generic`, `semantics-role-missing`, `inline-field-with-pattern`, `pattern-without-message`, `text-max-tiny`, `unknown-field-in-default-item`, `breakpoints-unsorted`, `canvas-width-narrow`, `section-style-without-fallback`, `variant-template-unused`, `settings-field-reads-as-secret`, `settings-field-richtext` | warning |
| `field-removed` (only with a previous manifest), `former-name-without-step` | warning |
| `block-use-when-missing`, `block-category-missing`, `enum-without-labels`, `section-leaves-fields-out`, `breakpoints-off-ladder`, `required-field-without-default-in-item` | suggestion |

`semantics-role-missing` fires for a field key with a word such as `title` or `headline` and no role. `canvas-width-narrow` fires below 1024.

### Release check

`checkAppendOnly(previousManifest, nextManifest)` returns `{ ok, findings }`. It finds removed blocks, fields, slots, enum options, and section styles, and narrower item counts. A field that a new field names in `formerName` is no finding when `schemaVersion` rises. `formatReleaseReport` writes it as text. Run it in your pipeline against the active manifest.

### A check for your pipeline

```ts
import { readFile } from 'node:fs/promises'
import { checkAppendOnly, formatLintReport, formatReleaseReport, lintBlocks, lintManifest } from '@vitrant/devkit'

const [previous, next] = await Promise.all(
  process.argv.slice(2).map(async (file) => JSON.parse(await readFile(file, 'utf8'))),
)
const lint = lintManifest(next)
console.log(formatLintReport(lint))
const release = checkAppendOnly(previous, next)
console.log(formatReleaseReport(release))
process.exit(lintBlocks(lint) || !release.ok ? 1 : 0)
```

Run it with two manifest files: first the active one, which is the `manifest` key of the answer of the active route, then the new one from your build.

### The command line

`@vitrant/devkit` also has a command line, `vitrant-schema`. Install the package as a development dependency. Then run the command with `npx`.

```bash
npx --no vitrant-schema lint manifest.json --strict
npx --no vitrant-schema release-check previous-manifest.json manifest.json
```

| Command | Does |
| --- | --- |
| `lint <manifest.json or schema folder> [--strict]` | Lints. With `--strict`, a warning fails the command too. |
| `release-check <previous manifest.json> <next manifest.json>` | Fails when a value of the previous release is gone. |
| `collect <schema folder>... --out <file> --frontend-id <id>` | Builds a manifest from schema files. |
| `push <manifest.json> --api <url> --frontend-id <id> [--activate]` | Sends it with `VITRANT_MANIFEST_TOKEN`. |
| `json-schema <output folder> [--manifest <file or folder>]` | Writes the JSON Schema files for code editors. |

The usage text that the command prints names another path to the file. Always type the path under `node_modules`.

### Budgets

The `budget` key of a block raises its script, style, or render time allowance. The published packages hold no budget measurement. Keep each block small, and load code only where the block is used.

### Verify

1. Run the build. It reports no lint error.
2. Push to a local Vitrant install. The message says that the manifest is active.
3. Open the admin. Add each new block to a page, then publish the page.
4. Open the page on the site. Test it with the optional fields empty.

## Typed form inputs

Read this when a block holds one question of a form. A question is a block with a field of type `form-input`. Build one block for each input type. A form block holds these blocks in its slot `fields`. For the form block, see [Form fields](#form-fields). For the submission, see [delivery/forms.md](./delivery/forms.md#forms).

### Declare a question

```ts
import type { BlockSchema } from '@vitrant/core'

const schema: BlockSchema = {
  type: 'form-email',
  label: 'Email address',
  schemaVersion: 1,
  internal: true,
  fields: { answer: { type: 'form-input', input: 'email', label: 'Form input', required: true } },
}
```

- Set `input` in the declaration. It is one of `FORM_INPUTS`: `text`, `email`, `tel`, `textarea`, `select`, `checkbox`, `radio`. The lint refuses any other value with "Choose a supported input type.".
- Never set a `default` on the declaration. The lint refuses it with "A form input needs its own name. Remove the default.", because each stored input needs its own name.
- Add `form-input` to `requires.fieldTypes`. The build does it for you.
- `required` on the declaration is the common field key: publish stops while the editor has not set the question. It is not the `required` of the value.
- Set `internal: true`. The **Blocks** panel then does not offer the block at the root of a page, and a drop there is refused with "<label> blocks only work inside a form. Put the block into the fields of a form.".
- Let the slot `fields` of the form name the block type in `allow`.
- Change the `input` of a released block only with a new field. The release check reports `The input type of "<key>" in "<block>" changed. Add a field for the new input type.`.

### The value

The editor stores a `FormInputValue` in the field. It is an object that the schema reads strictly: a key that the input does not use makes the value invalid. Every value has `input`, `name`, `label`, and `required`.

| `input` | Keys besides the four | Notes |
| --- | --- | --- |
| `text` | `help`, `placeholder`, `autocomplete` | `autocomplete` is one of `name`, `given-name`, `family-name`, `organization`, `street-address`, `postal-code`, `country-name`. |
| `email` | `help`, `placeholder` | |
| `tel` | `help`, `placeholder` | |
| `textarea` | `help`, `placeholder` | |
| `select` | `help`, `placeholder`, `choices` | 1 to 100 choices. |
| `radio` | `help`, `choices` | 2 to 20 choices. No `placeholder`. |
| `checkbox` | `help` | The `label` is rich text. No `placeholder`. |

```json
{ "input": "radio", "name": "plan", "label": "Which plan do you want?", "required": true, "choices": [{ "value": "basic", "label": "Basic" }, { "value": "pro", "label": "Pro" }] }
```

Rules for the keys:

- `required` is a boolean, and the value must have it. It says whether the visitor must answer.
- `label` is 1 to 80 characters. `help` and `placeholder` are at most 200 characters. A text is trimmed, and it has no `<` and no `>`.
- `name` is the key of the answer in a submission. It matches `^(?!website$)[a-z][a-z0-9_-]{0,63}$`: it starts with a lowercase letter, has at most 64 characters, and uses lowercase letters, digits, `-`, and `_`. `website` is reserved for the hidden spam field (`HONEYPOT_FIELD`).
- A choice is `{ value, label }`. `value` and `label` have 1 to 80 characters each. No two choices share a value.
- The label of a `checkbox` is a rich text document with one paragraph. It can use the marks bold, italic, and link, and no other mark or node. Its plain text has 1 to 500 characters. A link uses `http`, `https`, `mailto`, `tel`, a path on the site, an anchor that starts with `#`, or a path that starts with `./` or `../`. The plain text has no `<` and no `>`. A plain string is read as one paragraph of plain text.

`formInputProblems(value, field?)` lists what is wrong with a value. A problem is `{ setting?, choice?, boxes?, message }`. `setting` is a `FormInputSetting`: `label`, `name`, `required`, `help`, `placeholder`, `autocomplete`, or `choices`. A message names the setting as the admin names it, for example "Use at most 80 characters in the label." or "Choice 1 and choice 2 have the same value. Give each choice its own value.". With the declaration as `field`, it also compares the input type.

### Layout blocks in a form

A block in the slot `fields` can hold other blocks in its own slots. A layout block can put questions side by side, for example a row with two cells. Such a block declares slots with `allow`, and the form slot allows the block. For example, a block `form-row` with the slots `first` and `second` can hold one typed block in each. Your frontend declares such a block, or you add the Form starting point of the model editor, which ships a `form-row` block ("Row of fields") with the slots `first` and `second`.

Publish walks the whole tree below the form. A question in a layout block belongs to the form, in the same way as a question that is a direct child. See [What publish does](#what-publish-does-with-a-form).

### What publish does with a form

This section is the view of the content model. For what your frontend reads from `_form`, see [delivery/forms.md](./delivery/forms.md#what-publish-writes-into-a-form). For the message that a destination receives, see [delivery/forms.md](./delivery/forms.md#the-message-of-a-destination).

At render, Vitrant writes `_form` on every `form` node: `{ version: 1, fields, repeats }`. `_form` and `_formRepeated` are reserved prop keys. Never declare a field with one of them.

- **The walk.** `formInputsOf(form, schemaOf)` visits the nodes depth first. Of one node it takes first its own question fields, then the children of its slots, in the order of `slotOrder`, the slots of the schema, and then the slots that the node has. It does not enter a `form` or a `newsletter` inside the form.
- **`fields`.** One entry for each question: `occurrenceId`, `key`, `name`, `label`, `required`, `input`, and `choices` (`select`, `radio`) or `links` (`checkbox`, a list of `{ text, href }`). For a checkbox, `label` is the plain text of its rich text label. An entry of an old `form-field` block has `legacy: true`, its `kind` as `input`, and the key `name`.
- **Left out.** A question whose value fails its check, for example no name or no label, is not in `fields`. A question whose `input` differs from its declaration is not in `fields` either. A visitor cannot see or send it.
- **`repeats`.** The first question of a name is kept. Each later question of the same name goes to `repeats` as `{ occurrenceId, key }`, and the block gets `_formRepeated` with its keys. `formInputOf(node, key)` answers `undefined` for such a key, so the block draws nothing for a visitor.
- **The definition.** `buildFormDefinition(node, id)` reads `_form`. A `radio` is a `select` there, with the values of its choices as options. Without `_form`, it reads only the old `form-field` blocks of the slot `fields`.

Two placement rules stop a publish:

| Code | Sentence | Cause |
| --- | --- | --- |
| `nested-form` | `A form cannot hold another form. Move "<block>" outside the other form.` | A `form` whose nearest `form` or `newsletter` block above it is a `form`. |
| `input-outside-form` | `This <block> field is not inside a form, so no visitor can send it. Move it into a form.` | A block that declares a `form-input` field and has no `form` as the nearest `form` or `newsletter` block above it. |

`<block>` is the label of the block, or its type when the label is missing. A block inside a `newsletter` is outside a form. Both codes carry the `nodeId` of the block. They are errors in the validation of an entry and when Vitrant publishes the page itself: a publish by a person, a scheduled publish, a launch, a republish of the page, a republish after a model change, and a publish that carries a `reason`. A page that a republish after a model change cannot render keeps its live version, and the report of the job lists it with the sentence. Settings, Frontends and manifests links that report. They are warnings in a draft render, in a launch preview, in a render of a menu or of the settings, and when a change in another entry renders this page again. A republish of the whole site and the refresh after an unpublish give warnings too.

### Helpers

| Name | Does |
| --- | --- |
| `FORM_INPUTS` | The list of the seven inputs. |
| `formInputsOf(form, schemaOf)` | The walk above. It answers every question in order, repeats included. |
| `formInputProblems(value, field?)` | The problems of one value, each with its setting. |
| `buildFormDefinition(node, id)` | The `FormDefinition` that the API checks a submission against. |
| `validateSubmission()` | Checks the answers of a visitor. |

Your adapter has a helper that reads one question in a block. See the files of your stack, which `llms.txt` lists.
