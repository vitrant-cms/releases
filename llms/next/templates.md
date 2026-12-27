# Next: templates, menus, settings, and collections

This file is one of the topic files of the Next docs. Read [setup.md](setup.md) first. [llms.txt](../llms.txt) says when to read each file.

## Contents

- [Templates, menus, settings, and collections](#templates-menus-settings-and-collections)

## Templates, menus, settings, and collections

Read this when you define what an editor can create, or when a block lists other entries.

To fill a template with content of another system, a script uses the import calls of [core/import.md](../core/import.md).

A template is a schema in `src/templates/` without a component. Its `kind` decides what it is:

| `kind` | What an editor creates | Has an address | You draw it with |
| --- | --- | --- | --- |
| `page` | A page of blocks | Yes | `EntryPage` |
| `data` | A record, such as an article. With `ownPage: true` it also has a page | Only with `ownPage` | Listings, references, and `EntryPage` |
| `menu` | A menu | No | `vitrantMenusOf()` and `VitrantSnapshotView` |
| `settings` | One set of values for the site | No | `vitrantSettingsOf()` |

[core/content-model.md](../core/content-model.md#templates) describes every key.

A template field is never typed on the page. The editor changes the title, the description, a date, and every other template field in the panel at the right side, while no block is selected. For a headline and a date on an article page, choose one way:

- The editor writes them once, in the panel: draw them from `snapshot.properties` in `EntryPage` and from `properties` in `EditFrame`, or from `context.entry.properties` in a block. Give that template no block with a headline of its own.
- The editor types the headline on the page: use an inline field of a block, and require the block with `root.require`. The page title is then a second value for the browser tab, search results, and lists.

### Page templates

A root can declare `start`: the blocks that a new entry of the template holds at first, such as a heading, a text, and a form for a contact page. The editor can change or remove them. The form block in render.md uses `start` on its slot `fields`, so that a new form comes with its questions. See [core/content-model.md](../core/content-model.md#starting-blocks).

`root.allow` names the blocks that an editor can place. `titleField` names the field that is the title. The head fields of a page come from the template, so add them to every page template. Save as `src/templates/seo-fields.ts`:

```ts file=src/templates/seo-fields.ts
import { type FieldDefinition, ROBOTS_OPTIONS } from '@vitrant/react'

export const ROBOTS_FIELD: FieldDefinition = {
  type: 'enum',
  options: [...ROBOTS_OPTIONS],
  labels: {
    'index,follow': 'Show in search results',
    'noindex,follow': 'Hide the page, follow its links',
    'index,nofollow': 'Show the page, do not follow its links',
    'noindex,nofollow': 'Hide the page, do not follow its links',
  },
  default: 'index,follow',
  label: 'Search engines',
  description: 'Tells search engines what to do with the page.',
}

export const SEO_FIELDS: Readonly<Record<string, FieldDefinition>> = {
  description: {
    type: 'text',
    multiline: true,
    max: 300,
    label: 'Summary',
    description: 'One or two sentences. Search engines show it under the title.',
    example: 'Repairs, service plans, and parts for every kind of bike.',
    semantics: { role: 'summary' },
  },
  ogTitle: {
    type: 'text',
    max: 120,
    label: 'Title on shared links',
    description: 'Shown when someone shares the page. Without it, the page title applies.',
    semantics: { role: 'none' },
  },
  ogDescription: {
    type: 'text',
    multiline: true,
    max: 300,
    label: 'Summary on shared links',
    description: 'Shown when someone shares the page. Without it, the summary applies.',
  },
  ogImage: {
    type: 'asset',
    accept: ['image'],
    label: 'Picture on shared links',
    description: 'Shown when someone shares the page.',
    semantics: { role: 'media' },
  },
  robots: ROBOTS_FIELD,
  canonical: {
    type: 'text',
    max: 500,
    pattern: '^https?://\\S+$',
    patternMessage: 'Write the full address, starting with https://.',
    label: 'Main address',
    description: 'Only for a page that also exists at another address. Without it, the address of the page applies.',
    example: 'https://www.example.com/guide',
  },
  structuredData: {
    type: 'text',
    multiline: true,
    max: 5000,
    label: 'Structured data',
    description: 'JSON-LD for search engines. A text that is not valid JSON is ignored.',
  },
}
```

The full page template that goes with the blocks in this file is `landing`. It opens with a hero and then holds blocks. It replaces the starter template `page`, so delete `src/templates/Page.schema.ts` when you add it. Add each block type that you define to `allow`, and remove the types you do not have. The `require` entry sets the count of one block type: this page needs exactly one hero.

Save as `src/templates/Landing.schema.ts`:

```ts file=src/templates/Landing.schema.ts
import type { TemplateSchema } from '@vitrant/react'
import { SEO_FIELDS } from './seo-fields.ts'

const schema: TemplateSchema = {
  name: 'landing',
  label: 'Landing page',
  description: 'A page that opens with a hero and then tells one story in blocks.',
  schemaVersion: 1,
  kind: 'page',
  titleField: 'title',
  fields: {
    title: {
      type: 'text',
      required: true,
      max: 120,
      label: 'Page title',
      description: 'Shown in the browser tab and in search results.',
      example: 'Hillside Cycles',
      semantics: { role: 'none' },
      searchable: { weight: 4 },
    },
    ...SEO_FIELDS,
  },
  sections: [
    { key: 'page', label: 'Page', fields: ['title', 'description'] },
    { key: 'share', label: 'Shared links', fields: ['ogTitle', 'ogDescription', 'ogImage'] },
    { key: 'search-engines', label: 'Search engines', fields: ['robots', 'canonical', 'structuredData'], advanced: true },
  ],
  root: {
    label: 'Page content',
    allow: [
      'hero',
      'heading',
      'text',
      'table',
      // ... the table of contents block
      'article-list',
      // ... the product, product row, and promo tile blocks
      'embed',
      'form',
      // ... the quarantine block
    ],
    // ... the item type of the failing blocks
    require: [{ type: 'hero', min: 1, max: 1 }],
    min: 1,
    max: 40,
  },
}

export default schema
```

A data template with its own page:

Save as `src/templates/Article.schema.ts`:

```ts file=src/templates/Article.schema.ts
import type { TemplateSchema } from '@vitrant/react'
import { SEO_FIELDS } from './seo-fields.ts'

const schema: TemplateSchema = {
  name: 'article',
  label: 'Article',
  description: 'A dated article that the article list picks up by itself.',
  schemaVersion: 1,
  kind: 'data',
  ownPage: true,
  titleField: 'title',
  fields: {
    title: {
      type: 'text',
      required: true,
      max: 120,
      label: 'Title',
      description: 'The name of the article. The article list and the search show it.',
      example: 'Choose a chain that lasts',
      semantics: { role: 'none' },
      searchable: { weight: 4 },
    },
    publishedAt: {
      type: 'date',
      withTime: false,
      required: true,
      label: 'Published on',
      description: 'The day the article counts as published. The article list sorts by it.',
    },
    ...SEO_FIELDS,
  },
  sections: [
    { key: 'article', label: 'Article', fields: ['title', 'publishedAt', 'description'] },
    { key: 'share', label: 'Shared links', fields: ['ogTitle', 'ogDescription', 'ogImage'] },
    { key: 'search-engines', label: 'Search engines', fields: ['robots', 'canonical', 'structuredData'], advanced: true },
  ],
  root: {
    label: 'Article content',
    allow: [
      'heading',
      'text',
      'table',
      // ... the table of contents block
      'embed',
      // ... the quarantine block
    ],
    min: 1,
    max: 40,
  },
}

export default schema
```

### Listings and references

A `query` field is a list that fills itself. A `reference` field points to one entry that the editor picks. Publish puts the results into the page, so your block fetches nothing.

```ts file=src/blocks/ArticleList.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'article-list',
  label: 'Article list',
  description: 'A list of articles that fills itself when an article is published.',
  useWhen: 'Use it to show the newest articles on a page. The list changes by itself when an article goes live.',
  synonyms: ['blog', 'news', 'feed', 'latest posts'],
  schemaVersion: 1,
  category: 'listing',
  placeholder: 'The articles appear here once you pick how many to show.',
  fields: {
    title: {
      type: 'text',
      inline: true,
      max: 120,
      label: 'Heading',
      description: 'Shown above the list. Leave it empty for a list without a heading.',
      example: 'Latest articles',
      semantics: { role: 'heading', level: 2 },
    },
    featured: {
      type: 'reference',
      kinds: ['data'],
      templates: ['article'],
      label: 'Featured article',
      description: 'Shown first and larger, with its summary. Leave it empty for a plain list.',
    },
    articles: {
      type: 'query',
      required: true,
      maxLimit: 20,
      fixed: { filters: { templates: ['article'] }, sort: { field: 'publishedAt', direction: 'desc' } },
      label: 'Articles to show',
      description: 'Pick how many articles the list shows. Pin an article to show it first.',
    },
  },
  sections: [
    { key: 'list', label: 'List', fields: ['title', 'articles'] },
    { key: 'highlight', label: 'Highlight', fields: ['featured'] },
  ],
}

export default schema
```

The block shows the day of an article with `publishedDateOf` from `src/blocks/published-date.ts` above. Save as `src/blocks/ArticleList.tsx`:

```tsx file=src/blocks/ArticleList.tsx
import { annotatorOf, type BlockProps, blockImageOf, isEditMode, type ListingItem, type RenderMode, vitrantPageOf } from '@vitrant/react'
import type { ReactNode } from 'react'
import SiteLink from '../components/SiteLink.tsx'
import { blockCopy } from '../copy/block-copy.ts'
import styles from './ArticleList.module.css'
import { anchorOf } from './anchors.ts'
import { shownImage } from './image-style.ts'
import { publishedDateOf } from './published-date.ts'
import { itemOf, itemTitleOf, listingOf, pageTitleOf, textOf } from './values.ts'
// ... the import of the shared token styles

const COVER_SIZES = '(min-width: 42rem) 42rem, 100vw'

/**
 * Draws the date of an article as a time element in the language of the page.
 */
function Published(props: { readonly item: ListingItem; readonly locale: string }) {
  const date = publishedDateOf(props.item.properties['publishedAt'], props.locale)
  return date === undefined ? null : <time dateTime={date.iso}>{date.text}</time>
}

/**
 * Draws the title of an article as a link, below the prefix of the site when the page has one. An article without an address
 * stays a plain title.
 */
function ArticleTitle(props: { readonly item: ListingItem; readonly mode: RenderMode; readonly base: string }) {
  const title = itemTitleOf(props.item)
  return props.item.path === undefined ? (
    <span>{title}</span>
  ) : (
    <SiteLink mode={props.mode} href={`${props.base}${props.item.path}`}>
      {title}
    </SiteLink>
  )
}

/**
 * Draws the heading, the featured article with its share image, and the listing. A reference to an unpublished article
 * and a listing that is not resolved draw nothing. A list without a heading is named by the title of the page.
 */
export default function ArticleList(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const editing = isEditMode(context)
  const copy = blockCopy(context.locale)
  const base = vitrantPageOf(context)?.basePath ?? ''
  const title = textOf(node.props['title'])
  const featured = itemOf(node.props['featured'])
  const listing = listingOf(node.props['articles'])
  const cover = shownImage(blockImageOf(props, featured?.properties['ogImage'], { alt: '', sizes: COVER_SIZES }), editing)
  const items = (listing?.items ?? []).filter((item) => item.entryId !== featured?.entryId)
  if (!editing && featured === undefined && items.length === 0) {
    return null
  }
  return (
    <section className={styles['list']} aria-label={title ?? pageTitleOf(context)} {...annotate()}>
      {title === undefined && !editing ? null : (
        <h2 id={anchorOf(context)} {...annotate('title')}>
          {title}
        </h2>
      )}
      {featured === undefined ? null : (
        <article className={styles['featured']}>
          {cover === undefined ? null : <img {...cover.attributes} alt={cover.attributes.alt} className={styles['cover']} />}
          <p className={styles['label']}>{copy.featured}</p>
          <h3>
            <ArticleTitle item={featured} mode={context.renderMode} base={base} />
          </h3>
          <Published item={featured} locale={context.locale} />
          {textOf(featured.properties['description']) === undefined ? null : <p>{textOf(featured.properties['description'])}</p>}
        </article>
      )}
      {listing === undefined && editing ? <p className={styles['note']}>{copy.articlesPending}</p> : null}
      {items.length === 0 ? null : (
        <ul>
          {items.map((item) => (
            <li key={item.entryId}>
              <ArticleTitle item={item} mode={context.renderMode} base={base} />
              <Published item={item} locale={context.locale} />
              {item.draft === true ? <span className={styles['draft']}>{copy.draft}</span> : null}
            </li>
          ))}
        </ul>
      )}
    </section>
  )
}
```

| Value | Shape |
| --- | --- |
| A resolved query | `{ query, items: ListingItem[] }` |
| A reference | `ListingItem` |
| `ListingItem` | `entryId`, `locale`, `kind`, `template`, `path?`, `version`, `properties`, `draft?` |

- Check with `isResolvedListing()` and `isListingItem()` of `@vitrant/react`.
- `item.path` is not set for a data entry without a page. Draw its title without a link.
- Handle zero items, one item, and many.
- In the editor a new listing shows no items until it is resolved. Draw a sentence in edit mode.
- In the mode of several sites, put `vitrantPageOf(context)?.basePath` before `item.path`, as the sample does.

[core/content-model.md](../core/content-model.md#collections-listings-and-references) lists the query options. The option `collections` of `withVitrant()` adds a list view for editors.

### Menus

A menu is an entry of a `menu` template. Its field `key` says where your site shows it. The samples use `primary` for the header and `footer` for the footer. `primary` and `footer` are examples. First read the menus that the site has and use their keys. Write the key into the description of the template.

**Example only.** The key `primary`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

Save as `src/templates/SiteHeader.schema.ts`:

```ts file=src/templates/SiteHeader.schema.ts
import { MENU_KEY_PATTERN, type TemplateSchema } from '@vitrant/react'

const schema: TemplateSchema = {
  name: 'site-header',
  label: 'Header menu',
  description: 'The menu in the header: links, menu panels, a search box, and the switches for language and country.',
  schemaVersion: 1,
  kind: 'menu',
  titleField: 'title',
  fields: {
    title: {
      type: 'text',
      required: true,
      max: 80,
      label: 'Name',
      description: 'The name of the menu in the list of menus. Visitors do not see it.',
      example: 'Header',
      semantics: { role: 'none' },
    },
    key: {
      type: 'text',
      required: true,
      max: 40,
      pattern: MENU_KEY_PATTERN.source,
      patternMessage: 'Use lowercase letters, digits, and dashes. Start with a letter.',
      label: 'Place',
      description: 'Says where the site shows the menu. Use primary for the header.',
      example: 'primary',
    },
  },
  root: {
    label: 'Menu content',
    itemType: 'menu-item',
    allow: [
      // ... the menu column block
      'locale-switch',
      'country-switch',
    ],
    min: 1,
    max: 12,
  },
}

export default schema
```

**Example only.** The key `footer`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

A template can be a JSON file. `$schema` gives completion and checks in an editor. The path points to a file that the build writes. Save as `src/templates/Menu.schema.json`:

```json file=src/templates/Menu.schema.json
{
  "$schema": "../vitrant/generated/json-schema/template-schema.json",
  "name": "menu",
  "label": "Footer menu",
  "description": "A menu of columns and links for the footer.",
  "schemaVersion": 1,
  "kind": "menu",
  "titleField": "title",
  "fields": {
    "title": {
      "type": "text",
      "required": true,
      "max": 80,
      "label": "Name",
      "description": "The name of the menu in the list of menus. Visitors do not see it.",
      "example": "Footer",
      "semantics": { "role": "none" }
    },
    "key": {
      "type": "text",
      "required": true,
      "max": 40,
      "pattern": "^[a-z][a-z0-9-]*$",
      "patternMessage": "Use lowercase letters, digits, and dashes. Start with a letter.",
      "label": "Place",
      "description": "Says where the site shows the menu. Use footer for the footer.",
      "example": "footer"
    }
  },
  "root": {
    "label": "Menu content",
    "itemType": "menu-item",
    "allow": ["menu-column", "locale-switch", "country-switch"],
    "min": 1,
    "max": 12
  }
}
```

The same folder `src/vitrant/generated/json-schema/` holds `block-schema.json` for `*.schema.json` block files and `portable-content.json` for content files. Build once before your editor can find them.

```ts file=src/blocks/MenuItem.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'menu-item',
  label: 'Menu link',
  description: 'One link of a menu. It can hold links of its own.',
  schemaVersion: 1,
  internal: true,
  placeholder: 'Write the words of the link.',
  titleField: 'label',
  fields: {
    label: {
      type: 'text',
      required: true,
      inline: true,
      max: 60,
      label: 'Link text',
      description: 'The words a visitor clicks.',
      example: 'Opening hours',
      semantics: { role: 'none' },
    },
    link: {
      type: 'link',
      kinds: ['internal', 'external'],
      label: 'Link',
      description: 'The page the link opens. Pick a section of the page to jump to it. Leave it empty for a title without a link.',
      semantics: { role: 'primaryLink' },
    },
  },
  slots: {
    items: {
      label: 'Links below',
      itemType: 'menu-item',
      max: 20,
      addLabel: 'Add link below',
      defaultItem: { type: 'menu-item', props: { label: 'New link' } },
    },
  },
}

export default schema
```

A link carries `aria-current` on the page it opens. `isCurrentLink` is in `src/blocks/current-link.ts` above. Save as `src/blocks/MenuItem.tsx`:

```tsx file=src/blocks/MenuItem.tsx
import { annotatorOf, type BlockProps, isEditMode, slotAnnotatorOf, VitrantSlot } from '@vitrant/react'
import type { ReactNode } from 'react'
import SiteLink from '../components/SiteLink.tsx'
import { isCurrentLink } from './current-link.ts'
import styles from './MenuItem.module.css'
import { linkAttributesOf, linkOf, textOf } from './values.ts'
// ... the import of the shared token styles

/**
 * Draws one link of a menu, with the links below it. The link carries `aria-current` on the page it opens. A link whose
 * target the link table lacks stays a plain title, so a visitor never gets a dead anchor.
 */
export default function MenuItem(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const annotateSlot = slotAnnotatorOf(props)
  const label = textOf(node.props['label'])
  const target = linkOf(node.props['link'])
  const link = target === undefined ? undefined : context.resolveLink(target)
  const editing = isEditMode(context)
  const children = node.slots?.['items'] ?? []
  if (label === undefined && !editing) {
    return null
  }
  const text = <span {...annotate('label')}>{label}</span>
  return (
    <li className={styles['item']} {...annotate()}>
      {link === undefined ? (
        <span className={styles['title']}>{text}</span>
      ) : (
        <SiteLink
          mode={context.renderMode}
          {...linkAttributesOf(link)}
          aria-current={isCurrentLink(context.route, link.href) ? 'page' : undefined}
        >
          {text}
        </SiteLink>
      )}
      {children.length === 0 && !editing ? null : (
        <ul {...annotateSlot('items')}>
          <VitrantSlot {...props} name="items" annotated />
        </ul>
      )}
    </li>
  )
}
```

```ts file=src/blocks/MenuColumn.schema.ts
import type { BlockSchema } from '@vitrant/react'

const schema: BlockSchema = {
  type: 'menu-column',
  label: 'Menu column',
  description: 'A column of links with a title. It also holds a language switch or a country switch.',
  useWhen: 'Use it inside a menu panel or in the footer to group links under one title.',
  synonyms: ['link group', 'link list', 'footer column'],
  schemaVersion: 1,
  category: 'navigation',
  placeholder: 'Write the title of the column.',
  titleField: 'label',
  fields: {
    label: {
      type: 'text',
      required: true,
      inline: true,
      max: 60,
      label: 'Column title',
      description: 'Shown above the links.',
      example: 'Repairs',
      semantics: { role: 'none' },
    },
  },
  slots: {
    items: {
      label: 'Links',
      itemType: 'menu-item',
      allow: ['locale-switch', 'country-switch'],
      min: 1,
      max: 12,
      addLabel: 'Add link',
      defaultItem: { type: 'menu-item', props: { label: 'New link' } },
    },
  },
}

export default schema
```

Save as `src/blocks/MenuColumn.tsx`:

```tsx file=src/blocks/MenuColumn.tsx
import { annotatorOf, type BlockProps, isEditMode, slotAnnotatorOf, VitrantSlot } from '@vitrant/react'
import type { ReactNode } from 'react'
import styles from './MenuColumn.module.css'
import { textOf } from './values.ts'
// ... the import of the shared token styles

/**
 * Draws a column of a menu: a title over a list of links. A column with no link and no title draws nothing for a visitor.
 */
export default function MenuColumn(props: BlockProps): ReactNode {
  const { node, context } = props
  const annotate = annotatorOf(props)
  const annotateSlot = slotAnnotatorOf(props)
  const title = textOf(node.props['label'])
  const editing = isEditMode(context)
  if (title === undefined && (node.slots?.['items'] ?? []).length === 0 && !editing) {
    return null
  }
  return (
    <li className={styles['column']} {...annotate()}>
      {title === undefined && !editing ? null : (
        <p className={styles['title']} {...annotate('label')}>
          {title}
        </p>
      )}
      <ul {...annotateSlot('items')}>
        <VitrantSlot {...props} name="items" annotated />
      </ul>
    </li>
  )
}
```

```ts
function vitrantMenusOf(locale: string, options?: { sitePreview?: boolean }): Promise<Record<string, EntrySnapshot>>
```

It gives the published menus by key, from the server cache. With `sitePreview: true` it gives the menus of the launch. A read that fails does not throw. A site without a menu gives no entry for that key, so draw no empty `nav`.

- Always pass `state.sitePreview`, so a launch preview shows its menus.
- Always render a menu with `VitrantSnapshotView`, not by reading its nodes, so the editor can edit it.
- When an editor opens a menu entry, the page and the edit frame receive it as the snapshot. `regions.ts` puts it in its place.
- Test a menu without items, with one item, with a nested item, and with a long label in each language.

### Settings

Save as `src/templates/SiteSettings.schema.ts`:

```ts file=src/templates/SiteSettings.schema.ts
import type { TemplateSchema } from '@vitrant/react'

const schema: TemplateSchema = {
  name: 'site-settings',
  label: 'Site settings',
  description: 'The look of the whole site. Everything here is public on the website.',
  schemaVersion: 1,
  kind: 'settings',
  fields: {
    showBrandMark: {
      type: 'boolean',
      default: true,
      label: 'Show the mark in the header',
      description: 'The small drawing in front of the site name in the header.',
    },
  },
  root: { allow: [] },
}

export default schema
```

This template has one field, a switch for the mark in front of the site name. A settings field can also hold an asset, such as a logo, or a link, such as a contact link. The two helpers below resolve them.

```ts
function vitrantSettingsOf(locale: string): Promise<SiteSettings>
function vitrantSettingsAssetUrl(settings: SiteSettings, reference: unknown): string | undefined
function vitrantSettingsLink(settings: SiteSettings, reference: unknown): ResolvedLink | undefined
```

`settings` is a record of the published values by field name. Resolve asset and link values with the two helpers, because settings are not a block and have no block context. Before the first publish of the settings the record is empty, so draw the site without them.

- Never put a secret into a settings field. Every value is public.
- The admin shows the fields of this template in the site settings, in the section **Name, logo and contact**. Settings reach the website after **Publish settings**. [core/content-model.md](../core/content-model.md#frontend-settings) holds the rules.

### Header and footer

Read this when you build the header or the footer of the site. [Header and footer](../core/content-model.md#header-and-footer) holds the parts and the rules that do not depend on the framework.

| Part | Where it is |
| --- | --- |
| The header, the main region, and the footer | `SiteShell.tsx`, `SiteHeader.tsx`, and `SiteFooter.tsx` in [The page and the edit frame](page.md#the-page-and-the-edit-frame) |
| The template of the header menu | `SiteHeader.schema.ts` in [Menus](#menus) |
| The template of the footer menu | `Menu.schema.json` in [Menus](#menus) |
| The values of the whole site, such as the mark in front of the site name | [Settings](#settings) |
| The header and the footer on the edit page | [EditFrame](page.md#editframe) |

`SiteHeader` and `SiteFooter` draw the header menu and the footer menu in `ul` lists inside the `header` element and the `footer` element. A menu that draws nothing gets no list, see `menuDrawsAnything()`. The page and `EditFrame` pass each menu as a `ReactNode`, which they draw with `VitrantSnapshotView`. `EditFrame` reads the menus with `useVitrantMenus(locale)` and finds each by its key. On the edit page a menu with the key `footer` fills the footer, and the editor edits it as the footer.

The footer menu template is the `Menu.schema.json` sample in [Menus](#menus). Its key is `footer`. The same template serves any key that the layout draws.

- Always read the keys of the menus that the site has. When the site names a footer menu otherwise, change `FOOTER_MENU_KEY` in `src/vitrant/regions.ts`.
- Never write a value that an editor changes, such as a logo, a link, or a footer line, into the shell. Read it from the [settings](#settings).
