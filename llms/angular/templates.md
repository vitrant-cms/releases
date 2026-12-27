# Angular: templates, menus, settings, and collections

This file is one of the topic files of the Angular docs. Read [setup.md](setup.md) first. [llms.txt](../llms.txt) says when to read each file.

## Contents

- [Templates, menus, settings, and collections](#templates-menus-settings-and-collections)

## Templates, menus, settings, and collections

Read this when editors need a new kind of page, a menu, site settings, or a list of entries.

To fill a template with content of another system, a script uses the import calls of [core/import.md](../core/import.md).

### Templates

A template says what an entry holds: its fields and the blocks at its top. A template is a `<name>.schema.json` or `<name>.schema.ts` file in the folder of the option `templates`. It needs no component.

A root can also declare `start`: the blocks that a new entry of the template holds at first, such as a heading, a text, and a form for a contact page. The editor can change or remove them. The form block in render.md uses `start` on its slot `fields`, so that a new form comes with its questions. See [core/content-model.md](../core/content-model.md#starting-blocks).

| `kind` | Entry | Has a page address |
| --- | --- | --- |
| `page` | A page of the site | Yes |
| `data` | Content that lists use, such as an article | With `ownPage: true` |
| `menu` | A menu | No |
| `settings` | The settings of the site per language | No |
| `file` | A file with its own address (`FILE_KIND`) | Yes |

All options are in [Templates](../core/content-model.md#templates).

A template field is never typed on the page. The editor changes the title, the description, a date, and every other template field in the panel at the right side, while no block is selected. For a headline and a date on an article page, choose one way:

- The editor writes them once, in the panel: draw them from `context.entry.properties` in a block, which holds the draft values on the edit page. Give that template no block with a headline of its own.
- The editor types the headline on the page: use an inline field of a block, and require the block with `root.require`. The page title is then a second value for the browser tab, search results, and lists.

A page template:

```json file=src/app/templates/landing.schema.json
{
  "$schema": "../../../.vitrant/json-schema/template-schema.json",
  "name": "landing",
  "label": "Landing page",
  "description": "A page of the site with a hero at the top and blocks under it.",
  "schemaVersion": 1,
  "kind": "page",
  "titleField": "title",
  "fields": {
    "title": {
      "type": "text",
      "label": "Page title",
      "description": "Shown in the browser tab and as the link text in search results.",
      "example": "Mugs and bowls",
      "required": true,
      "max": 70,
      "semantics": {
        "role": "none"
      }
    },
    "description": {
      "type": "text",
      "label": "Summary",
      "description": "One or two sentences for search results and for the cards that link to this page.",
      "example": "Hand-thrown mugs and bowls from a small studio in Moosbach.",
      "multiline": true,
      "max": 160,
      "semantics": {
        "role": "summary"
      }
    },
    "ogTitle": {
      "type": "text",
      "label": "Title when shared",
      "description": "The title on a card when someone shares the page. Without it the page title applies.",
      "example": "Moosbach Pottery",
      "max": 70,
      "semantics": {
        "role": "none"
      }
    },
    "ogDescription": {
      "type": "text",
      "label": "Summary when shared",
      "description": "The text on a card when someone shares the page. Without it the summary applies.",
      "example": "Mugs, bowls, and courses.",
      "multiline": true,
      "max": 200,
      "semantics": {
        "role": "none"
      }
    },
    "ogImage": {
      "type": "asset",
      "label": "Picture when shared",
      "description": "The picture on a card when someone shares the page.",
      "accept": ["image"],
      "semantics": {
        "role": "media"
      }
    },
    "canonical": {
      "type": "text",
      "label": "Main address",
      "description": "The full address that search engines should treat as the main one. Leave it empty in most cases.",
      "example": "https://www.moosbach-pottery.example/mugs",
      "max": 300
    },
    "robots": {
      "type": "enum",
      "label": "Search engines",
      "description": "Whether search engines list the page and follow its links.",
      "options": ["index,follow", "noindex,follow", "index,nofollow", "noindex,nofollow"],
      "labels": {
        "index,follow": "List the page and follow its links",
        "noindex,follow": "Do not list the page",
        "index,nofollow": "List the page, do not follow its links",
        "noindex,nofollow": "Do not list the page, do not follow its links"
      },
      "default": "index,follow"
    },
    "structuredData": {
      "type": "text",
      "label": "Structured data",
      "description": "JSON-LD for search engines. Leave it empty unless a developer gave you a text to paste.",
      "example": "{\"@context\":\"https://schema.org\",\"@type\":\"LocalBusiness\"}",
      "multiline": true,
      "max": 4000
    }
  },
  "sections": [
    {
      "key": "page",
      "label": "Page",
      "fields": ["title", "description"]
    },
    {
      "key": "sharing",
      "label": "Sharing",
      "fields": ["ogTitle", "ogDescription", "ogImage"]
    },
    {
      "key": "search-engines",
      "label": "Search engines",
      "fields": ["canonical", "robots", "structuredData"],
      "advanced": true
    }
  ],
  "root": {
    "allow": [
      "hero",
// ... the table of contents block
      "heading",
      "text",
// ... the table block
      "article-list",
// ... the product and product row blocks
      "promo-tile",
      "form",
      "embed",
// ... the quarantine and boom blocks
    ],
    "require": [
      {
        "type": "hero",
        "min": 1,
        "max": 1
      }
    ]
  },
  "translations": {
    "de": {
      "label": "Landingpage",
      "description": "Eine Seite mit einem Aufmacher oben und Blöcken darunter."
    }
  }
}
```

The gap lines in `root.allow` stand for other blocks of the example project.

The names `title`, `description`, `ogTitle`, `ogDescription`, `ogImage`, `canonical`, `robots`, and `structuredData` are the head fields that the adapter reads. Add them to every template with a page. The `semantics.role` of a field tells the quality checks what the field means.

A data template with its own page:

```json file=src/app/templates/article.schema.json
{
  "$schema": "../../../.vitrant/json-schema/template-schema.json",
  "name": "article",
  "label": "Article",
  "description": "A note from the studio. The article list shows it with its date.",
  "schemaVersion": 1,
  "kind": "data",
  "ownPage": true,
  "titleField": "title",
  "fields": {
    "title": {
      "type": "text",
      "label": "Page title",
      "description": "Shown above the article and in lists.",
      "example": "Why we fire twice",
      "required": true,
      "max": 70,
      "semantics": {
        "role": "none"
      }
    },
    "publishedAt": {
      "type": "date",
      "label": "Date",
      "description": "The day the article is about. Lists sort by it.",
      "withTime": false,
      "required": true,
      "example": "2026-03-14"
    },
    "description": {
// ... the rest of the summary field and the other fields
```

A file template, for downloads with their own address:

```ts file=src/app/templates/document.schema.ts
import { FILE_KIND, FILE_TEMPLATE_FIELDS, type TemplateSchema } from '@vitrant/angular/server'

const schema: TemplateSchema = {
  name: 'document',
  label: 'Document',
  description: 'A file with an address of its own, such as a price list. A visitor opens or saves it.',
  schemaVersion: 1,
  kind: FILE_KIND,
  titleField: 'title',
  fields: {
    title: {
      type: 'text',
      label: 'Document name',
      description: 'The name that editors see in the list of documents.',
      example: 'Glaze chart',
      required: true,
      max: 80,
      semantics: { role: 'none' },
    },
    ...FILE_TEMPLATE_FIELDS,
  },
  root: { allow: [] },
}

export default schema
```

Your page component draws every template with `*vitrantSnapshotView`. To draw a template differently, switch on `page().snapshot.properties` or the path in your page component, or put a block into the template for the part that differs.

### Menus

A menu is an entry of a `menu` template with a `key`. Your layout reads the menus by key. The menu template names the key values that your layout draws.

**Example only.** The key `primary`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

```json file=src/app/templates/site-header.schema.json
{
  "$schema": "../../../.vitrant/json-schema/template-schema.json",
  "name": "site-header",
  "label": "Header menu",
  "description": "The menu bar at the top of the site, with links, panels, a search field, and switches for language and country.",
  "schemaVersion": 1,
  "kind": "menu",
  "titleField": "title",
  "fields": {
    "title": {
      "type": "text",
      "label": "Menu name",
      "description": "The name that editors see in the list of menus.",
      "example": "Header",
      "required": true,
      "max": 60,
      "semantics": {
        "role": "none"
      }
    },
    "key": {
      "type": "text",
      "label": "Place",
      "description": "The place on the site that shows this menu, in lowercase letters. The site reads \"primary\".",
      "example": "primary",
      "required": true,
      "pattern": "^[a-z][a-z0-9-]*$",
      "patternMessage": "Use lowercase letters, digits, and dashes. Start with a letter."
    }
  },
  "root": {
    "allow": ["menu-panel", "search-field", "locale-switch", "country-switch"],
    "itemType": "menu-item",
    "min": 1,
    "max": 12,
    "addLabel": "Add to header"
  }
}
```

`injectVitrantMenus(locale?)` returns a signal of a record from key to menu snapshot. `locale` is a string or a signal. Without it the language of the page is used.

```ts
protected readonly menus = injectVitrantMenus(this.locale)
```

Draw a menu with the same view as a page: `<ng-container *vitrantSnapshotView="menu; route: route()" />`. The [layout sample](page.md#the-layout) draws the keys `primary` and `footer`. `primary` and `footer` are examples. First read the menus that the site has and use their keys. Write the key into the description of the template.

| Case | Result |
| --- | --- |
| No menu with that key | `menus()['primary']` is `undefined`. Draw nothing. |
| A menu with no items | `menu.root` is empty. Hide the region. |
| The read fails | `{}` and one warning in the log. The page still draws. |
| On the site preview | The menus of the launch |
| On the edit page | The draft menu that the editor edits is drawn by the edit view, not by `injectVitrantMenus()` |

The server puts the menus into the transfer state, so the browser asks nothing on the first load. Later it reads `GET /_vitrant/menus`. See [Menus](../core/content-model.md#menus).

A menu block such as the panel of a header must show its children in edit mode:

```ts file=src/app/blocks/menu-panel.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'menu-panel',
  label: 'Menu panel',
  schemaVersion: 1,
  category: 'navigation',
  description: 'A button in the header that opens a panel with columns of links and promo tiles.',
  useWhen: 'Use it for a part of the site with many pages. For a single link use a menu item.',
  synonyms: ['mega menu', 'dropdown', 'flyout'],
  placeholder: 'Add columns to this panel.',
  fields: {
    label: {
      type: 'text',
      label: 'Button text',
      description: 'The words on the button that opens the panel.',
      example: 'Shop',
      inline: true,
      required: true,
      max: 30,
    },
  },
  slots: {
    content: { label: 'Panel content', allow: ['menu-column', 'promo-tile'], min: 1, max: 6, addLabel: 'Add to panel' },
  },
  titleField: 'label',
}

export default schema
```

File `src/app/blocks/menu-panel.ts`:

```ts file=src/app/blocks/menu-panel.ts
import { Component, computed, ElementRef, type InputSignal, inject, input, type Signal } from '@angular/core'
import { type BlockContext, type BlockInputs, type ProjectedNode, VitrantField, VitrantSlotContainer } from '@vitrant/angular'
import { AppSlot } from './lib/app-slot.ts'
import { MenuBar } from './lib/menu-bar.ts'
import { isEditing, textProp } from './lib/props.ts'

@Component({
  selector: 'div[appMenuPanel]',
  imports: [AppSlot, VitrantField, VitrantSlotContainer],
  host: {
    '(keydown.escape)': 'close(true)',
    '(focusout)': 'leave($event)',
    '(document:click)': 'outside($event)',
  },
  template: `
    @if (editing()) {
      <span class="opener"><span [vitrantField]="'label'">{{ label() }}</span></span>
    } @else {
      <button class="opener" type="button" [attr.aria-expanded]="shown()" [attr.aria-controls]="panelId()" (click)="bar.toggle(id())">
        {{ label() }}
      </button>
    }
    <div class="panel" [id]="panelId()" [hidden]="!shown()">
      <div class="content" [vitrantSlotContainer]="'content'">
        <ng-container *appSlot="'content'; annotated: true" />
      </div>
    </div>
  `,
  styles: `
    /* ... the styles of the menu panel */
  `,
})
export class MenuPanel implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  protected readonly bar = inject(MenuBar)
  private readonly host = inject<ElementRef<HTMLElement>>(ElementRef)
  protected readonly label: Signal<string> = computed(() => textProp(this.node(), 'label'))
  protected readonly id: Signal<string> = computed(() => this.context().occurrenceId)
  protected readonly panelId: Signal<string> = computed(() => `panel-${this.context().occurrenceId}`)
  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly shown: Signal<boolean> = computed(() => this.editing() || this.bar.open() === this.id())

  protected close(returnFocus: boolean): void {
    this.bar.close(this.id())
    if (returnFocus) {
      this.host.nativeElement.querySelector('button')?.focus()
    }
  }

  protected leave(event: FocusEvent): void {
    const next = event.relatedTarget
    if (next instanceof Node && !this.host.nativeElement.contains(next)) {
      this.close(false)
    }
  }

  protected outside(event: Event): void {
    if (event.target instanceof Node && !this.host.nativeElement.contains(event.target)) {
      this.close(false)
    }
  }
}
```

The opener of a panel needs two markups, because its label is inline and a typed space presses a `<button>`. Style the class `opener` for both.

### Site settings

Settings are one entry per language of the template kind `settings`. Editors change it in the site settings, section **Name, logo and contact**, and choose **Publish settings**. Everything in it is public.

File `src/app/templates/site-settings.schema.json`:

```json file=src/app/templates/site-settings.schema.json
{
  "$schema": "../../../.vitrant/json-schema/template-schema.json",
  "name": "site-settings",
  "label": "Site settings",
  "description": "Values of the whole website. Everything here is public.",
  "schemaVersion": 1,
  "kind": "settings",
  "fields": {
    "siteName": {
      "type": "text",
      "max": 40,
      "label": "Name on your website",
      "description": "Shown in the header and in the title of the error pages."
    },
    "logo": {
      "type": "asset",
      "accept": ["image"],
      "label": "Logo",
      "description": "Shown in the header in place of the name."
    },
    "footerNote": {
      "type": "text",
      "max": 160,
      "label": "Footer note",
      "description": "One line at the end of every page."
    },
    "contact": {
      "type": "link",
      "kinds": ["internal", "external"],
      "label": "Contact link",
      "description": "The target of the contact link in the footer."
    },
    "contactLabel": {
      "type": "text",
      "max": 40,
      "label": "Contact link label",
      "description": "The words of the contact link. Without words, the footer shows no link."
    }
  },
  "root": {
    "allow": []
  }
}
```

`injectVitrantSettings(locale?)` returns a signal of the published values by field name. Skip keys that start with `_`: they hold the resolved links and files.

```ts
private readonly settings = injectVitrantSettings(this.locale)
protected readonly footerNote = computed(() => this.settings()['footerNote'])
```

| Need | Function of `@vitrant/angular/router` |
| --- | --- |
| The address of an asset field | `vitrantSettingsAssetUrl(settings(), settings()['logo'])`, `string` or `undefined` |
| The target of a link field | `vitrantSettingsLink(settings(), settings()['contact'])`, `{ href, external }` or `undefined` |

**Site Design** exists only on the theme library. Declare no `design` option and no `site-design` field: `ng build` stops for the option, and Vitrant refuses the field with 422. Your project owns the design.

A path from `vitrantSettingsLink()` is a path inside the site. Add the base path in a plain anchor. On a failed read the signal holds `{}`, so every setting needs a default. On the edit page the signal holds the draft values of the admin.

See [Frontend settings](../core/content-model.md#frontend-settings).

### Header and footer

Read this when you build the header or the footer of the site. [Header and footer](../core/content-model.md#header-and-footer) holds the parts and the rules that do not depend on the framework.

| Part | Where it is |
| --- | --- |
| The header, the main region, and the footer in one component | [The layout](page.md#the-layout) |
| The template of the header menu | [Menus](#menus) |
| Reading a menu by key, and drawing it | `injectVitrantMenus()` in [Menus](#menus) |
| The name, the logo, the contact link, and the footer line | [Site settings](#site-settings) |
| The header and the footer on the edit page | [The edit frame](page.md#the-edit-frame) |

The [layout sample](page.md#the-layout) draws both menus. It reads the header menu and the footer menu with `injectVitrantMenus()` and draws each with `*vitrantSnapshotView`, in a `nav` inside the `header` element and the `footer` element. It hides a region when its menu has no items. On the edit page the edit frame passes the draft menu to the region of its key, so the editor edits the footer menu as the footer.

The footer menu uses the generic menu template. Its key is `footer`. The same template serves any key that the layout draws.

**Example only.** The key `footer`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

```json file=src/app/templates/menu.schema.json
{
  "$schema": "../../../.vitrant/json-schema/template-schema.json",
  "name": "menu",
  "label": "Menu",
  "description": "A list of links, such as the footer.",
  "schemaVersion": 1,
  "kind": "menu",
  "titleField": "title",
  "fields": {
    "title": {
      "type": "text",
      "label": "Menu name",
      "description": "The name that editors see in the list of menus.",
      "example": "Footer",
      "required": true,
      "max": 60,
      "semantics": {
        "role": "none"
      }
    },
    "key": {
      "type": "text",
      "label": "Place",
      "description": "The place on the site that shows this menu, in lowercase letters. The site reads \"footer\".",
      "example": "footer",
      "required": true,
      "pattern": "^[a-z][a-z0-9-]*$",
      "patternMessage": "Use lowercase letters, digits, and dashes. Start with a letter."
    }
  },
  "root": {
    "itemType": "menu-item",
    "min": 1,
    "max": 40,
    "addLabel": "Add link"
  }
}
```

- Always read the keys of the menus that the site has. When the site names a footer menu otherwise, change the key in the layout and in `MENU_KEYS` of [the edit frame](page.md#the-edit-frame).
- A menu whose key is not in `MENU_KEYS` is edited in the main region.
- Never write a name, a link, or a footer line into the component. Read them from the [site settings](#site-settings).

### Collections and listings

A `query` field asks for a list of entries. Publish runs the query and stores the items in the page, so a visitor's request runs no query.

```ts file=src/app/blocks/article-list.schema.ts
import type { BlockSchema } from '@vitrant/angular'

const schema: BlockSchema = {
  type: 'article-list',
  label: 'Article list',
  schemaVersion: 1,
  category: 'listing',
  description: 'A list of the newest articles. The editor picks how many to show and can pin articles to the top.',
  useWhen: 'Use it on a page that leads to the articles, such as the home page.',
  synonyms: ['news', 'blog list', 'latest posts'],
  placeholder: 'Choose which articles this list shows.',
  fields: {
    title: {
      type: 'text',
      label: 'List title',
      description: 'A short line above the list.',
      example: 'Notes from the studio',
      inline: true,
      max: 80,
      semantics: { role: 'caption' },
    },
    emptyText: {
      type: 'text',
      label: 'Text for an empty list',
      description: 'Shown when no article matches. Without it the block shows only its title.',
      example: 'No articles yet.',
      max: 120,
    },
    query: {
      type: 'query',
      label: 'Articles',
      description: 'Which articles the list shows, in which order, and how many.',
      maxLimit: 20,
      fixed: { filters: { templates: ['article'] } },
      required: true,
    },
  },
}

export default schema
```

The value in `props` after publish is `{ query, items }`. Each item is `{ entryId, locale, kind, template, path?, version, properties, draft? }`. A query that publish did not run yet has no `items`, so read it with a check.

```ts file=src/app/blocks/lib/listing.ts
import type { ListingItem } from '@vitrant/angular'

/**
 * Reads the items of a listing field. A query that publish has not run yet, a missing value, and anything else read as no items.
 */
export function listingItemsOf(value: unknown): readonly ListingItem[] {
  if (typeof value !== 'object' || value === null || !Array.isArray((value as { items?: unknown }).items)) {
    return []
  }
  return (value as { items: readonly unknown[] }).items.filter(
    (item): item is ListingItem =>
      typeof item === 'object' &&
      item !== null &&
      typeof (item as ListingItem).entryId === 'string' &&
      typeof (item as ListingItem).properties === 'object',
  )
}

/**
 * Reads a property of a listed entry as text.
 */
export function itemText(item: ListingItem, key: string): string {
  const value = item.properties[key]
  return typeof value === 'string' ? value : ''
}
```

```ts file=src/app/blocks/article-list.ts
import { Component, computed, type InputSignal, input, type Signal } from '@angular/core'
import type { ListingItem, ResolvedLink } from '@vitrant/angular'
import { type BlockContext, type BlockInputs, type ProjectedNode, VitrantField } from '@vitrant/angular'
import { injectDefaultLanguage } from '../copy/default-language.ts'
import { blockCopy } from './lib/copy.ts'
import { itemText, listingItemsOf } from './lib/listing.ts'
import { isEditing, showsDraft, textProp } from './lib/props.ts'
import { dateTagOf, type PublishedDate, publishedDateOf } from './lib/published-date.ts'
import { injectSiteCountry, SiteLink } from './lib/site-link.ts'

interface Card {
  readonly id: string
  readonly title: string
  readonly summary: string
  readonly date: PublishedDate | undefined
  readonly link: ResolvedLink | undefined
  readonly draft: boolean
}

/**
 * Reads the address a listing item carries. An item holds its address in `path`, so a card links to an entry that no link of the page names.
 */
function addressOf(item: ListingItem): ResolvedLink | undefined {
  return item.path === undefined ? undefined : { href: item.path, external: false }
}

@Component({
  selector: 'section[appArticleList]',
  imports: [VitrantField, SiteLink],
  template: `
    @if (title() || editing()) {
      <h2 [vitrantField]="'title'">{{ title() }}</h2>
    }
    @if (cards().length > 0) {
      <ul>
        @for (card of cards(); track card.id) {
          <li>
            <article>
              @if (card.date; as date) {
                <time [attr.datetime]="date.iso">{{ date.text }}</time>
              }
              <h3>
                @if (card.link; as link) {
                  <app-site-link [href]="link.href" [external]="link.external" variant="tile">{{ card.title }}</app-site-link>
                } @else {
                  {{ card.title }}
                }
                @if (card.draft) {
                  <span class="draft">{{ copy().draft }}</span>
                }
              </h3>
              @if (card.summary) {
                <p>{{ card.summary }}</p>
              }
            </article>
          </li>
        }
      </ul>
    } @else if (emptyText()) {
      <p class="empty">{{ emptyText() }}</p>
    }
  `,
  // ... the styles of the article list
})
export class ArticleList implements BlockInputs {
  readonly node: InputSignal<ProjectedNode> = input.required<ProjectedNode>()
  readonly context: InputSignal<BlockContext> = input.required<BlockContext>()

  private readonly country = injectSiteCountry()
  private readonly defaultLanguage = injectDefaultLanguage()
  protected readonly copy = computed(() => blockCopy(this.context().locale, this.defaultLanguage))
  protected readonly editing: Signal<boolean> = computed(() => isEditing(this.context()))
  protected readonly title: Signal<string> = computed(() => textProp(this.node(), 'title'))
  protected readonly emptyText: Signal<string> = computed(() => textProp(this.node(), 'emptyText'))
  protected readonly cards: Signal<readonly Card[]> = computed(() => {
    const context = this.context()
    return listingItemsOf(this.node().props['query']).map((item) => this.cardOf(item, context))
  })

  private cardOf(item: ListingItem, context: BlockContext): Card {
    return {
      id: item.entryId,
      title: itemText(item, 'title'),
      summary: itemText(item, 'description'),
      date: publishedDateOf(item.properties['publishedAt'], dateTagOf(this.country, context.locale)),
      link: context.resolveLink({ kind: 'internal', entryId: item.entryId }) ?? addressOf(item),
      draft: item.draft === true && showsDraft(context),
    }
  }
}
```

In your project, make `emptyText` inline: add `inline: true` and `[vitrantField]="'emptyText'"` on the paragraph, and in edit mode draw the paragraph also while the list has items.

| Case | Result |
| --- | --- |
| No match | `items` is empty. Show your empty text. |
| An item without a page | No `path`. Draw no link. |
| A preview with a draft item | `draft: true`. Mark it only outside production. |
| A new article is published | Vitrant refreshes the pages whose lists show it. A prerendered page shows the change after the next build. See [Collections, listings, and references](../core/content-model.md#collections-listings-and-references). |

To let editors browse and sort entries in the admin, declare `collections` in the vitrant options. Each collection names `key`, `label`, `templates`, and optionally `defaultSort` and `columns`.

### References

A reference node places a shared piece of content on a page. The adapter draws its content itself: you write no component for it. In edit mode it sits in `<vitrant-edit-box>`, and an unresolved reference shows a placeholder.

A `reference` field of your own block points to one entry. On a published page its value is a listing item (`properties`, `path`), or `null` when the target is not published or not shown for the country. In edit mode the value can still be `{ entryId }`. Always test it:

```ts
import { isListingItem, type ListingItem } from '@vitrant/angular'

export function referencedItem(value: unknown): ListingItem | undefined {
  return isListingItem(value) ? value : undefined
}
```

Link to the entry with its `path`. Draw no link without one.

To verify templates and menus: push the manifest (`ng serve` does it), create an entry of the template in the admin, publish it, and open its address.
