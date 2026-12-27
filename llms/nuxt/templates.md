# Nuxt: templates, menus, settings, and collections

This file is one of the topic files of the Nuxt docs. Read [setup.md](setup.md) first. [llms.txt](../llms.txt) says when to read each file.

## Contents

- [Templates, menus, settings, and collections](#templates-menus-settings-and-collections)

## Templates, menus, settings, and collections

Read this when you define page types, the header and footer, site settings, lists of entries, or arrangements.

To fill a template with content of another system, a script uses the import calls of [core/import.md](../core/import.md).

### Templates

A template is a schema file in `app/templates`. It declares the properties of an entry and the blocks of its root. See [core/content-model.md](../core/content-model.md#templates) for every key.

A root can also declare `start`: the blocks that a new entry of the template holds at first, such as a heading, a text, and a form for a contact page. The editor can change or remove them. The form block in render.md uses `start` on its slot `fields`, so that a new form comes with its questions. See [core/content-model.md](../core/content-model.md#starting-blocks).

A template field is never typed on the page, also not with `inline: true`. The editor changes the title, the description, a date, and every other template field in the panel at the right side, while no block is selected.

#### A headline and a date for an article

Choose where the editor writes them:

| The editor | Build |
| --- | --- |
| Writes the headline once, in the panel | Draw the `title` and the date from the properties of the entry, as below. The canvas follows each change |
| Types the headline on the page | An inline field of a block, such as the headline of a hero, required by `root.require`. The page title is then a second value for the browser tab, search results, and lists |

For the first row, add this component and leave every block with a headline of its own out of the article template. File `app/components/ArticleHead.vue`:

```vue file=app/components/ArticleHead.vue
<template>
  <header class="article-head">
    <h1>{{ properties?.['title'] }}</h1>
    <time v-if="date !== undefined" :datetime="date.day">{{ date.text }}</time>
  </header>
</template>

<script setup lang="ts">
import { formatTagOf, type VitrantPublicConfig } from '@vitrant/vue'
import { computed } from 'vue'

const props = defineProps<{ properties?: Readonly<Record<string, unknown>> | undefined; locale: string }>()
const site = useRuntimeConfig().public['vitrant'] as VitrantPublicConfig
const date = computed(() => {
  const value = props.properties?.['publishedAt']
  const day = typeof value === 'string' ? value.slice(0, 10) : ''
  const at = new Date(`${day}T00:00:00Z`)
  if (Number.isNaN(at.getTime()) || at.toISOString().slice(0, 10) !== day) {
    return undefined
  }
  const tag = formatTagOf({ country: site.siteCountry }, props.locale)
  return { day, text: new Intl.DateTimeFormat(tag, { dateStyle: 'long', timeZone: 'UTC' }).format(at) }
})
</script>
```

Draw it above the blocks, inside `main`, in both files, so the canvas matches the page:

```html file=app/vitrant/EntryPage.vue step
<ArticleHead v-if="snapshot.template === 'article'" :properties="snapshot.properties" :locale="snapshot.locale" />
```

```html file=app/vitrant/EditFrame.vue step
<ArticleHead v-if="template === 'article'" :properties="properties" :locale="locale" />
```

The first line goes into `EntryPage.vue`, the second into `EditFrame.vue`. A block reads the same values from `context.entry.properties`, see [Entry properties in a block](blocks.md#entry-properties-in-a-block).

File `app/templates/landing.schema.json`:

```json file=app/templates/landing.schema.json
{
  "$schema": "../../.nuxt/vitrant-json-schema/template-schema.json",
  "name": "landing",
  "label": "Landing page",
  "description": "A page with one hero at the top and blocks below it.",
  "schemaVersion": 1,
  "kind": "page",
  "fields": {
    "title": {
      "type": "text",
      "required": true,
      "max": 70,
      "description": "Shown in the browser tab and as the link text in search results.",
      "example": "Opening hours and directions",
      "semantics": {
        "role": "heading",
        "level": 1
      }
    },
    "description": {
      "type": "text",
      "max": 160,
      "description": "Shown under the title in search results. About 150 characters.",
      "example": "Plans, seeds, and tools for vegetables in small spaces.",
      "semantics": {
        "role": "summary"
      }
    },
    "canonical": {
      "type": "text",
      "max": 2000,
      "label": "Canonical URL",
      "description": "The address search engines treat as the original. Leave empty to use this page's own address.",
      "searchable": false
    },
    "robots": {
      "type": "enum",
      "options": ["index,follow", "noindex,follow", "index,nofollow", "noindex,nofollow"],
      "label": "Robots",
      "searchable": false
    },
    "ogTitle": {
      "type": "text",
      "max": 95,
      "label": "Share title",
      "description": "Shown when the page is shared. Falls back to the title.",
      "searchable": false
    },
    "ogDescription": {
      "type": "text",
      "max": 200,
      "multiline": true,
      "label": "Share description",
      "description": "Falls back to the description.",
      "searchable": false
    },
    "ogImage": {
      "type": "asset",
      "accept": ["image"],
      "label": "Share image",
      "semantics": {
        "role": "media"
      }
    },
    "structuredData": {
      "type": "text",
      "multiline": true,
      "max": 20000,
      "label": "Structured data",
      "description": "JSON-LD as search engines read it. Invalid JSON is not shipped.",
      "searchable": false
    }
  },
  "titleField": "title",
  "sections": [
    {
      "key": "page",
      "label": "Page",
      "fields": ["title", "description"]
    },
    {
      "key": "seo",
      "label": "SEO",
      "fields": ["canonical", "robots", "ogTitle", "ogDescription", "ogImage", "structuredData"],
      "advanced": true
    }
  ],
  "root": {
    "allow": [
      "hero",
      // ... the block type of the table of contents
      "heading",
      "text",
      "quote",
      "card-grid",
      "featured-entry",
      "table",
      "article-list",
      // ... the product and the product row block types
      "form",
      "embed",
    // ... the arranged, ticker, and quarantine block types
    ],
    "require": [
      {
        "type": "hero",
        "min": 1,
        "max": 1
      }
    ]
  }
}
```

In the `allow` lists of these samples, a gap comment stands for block types that this example does not teach. In the samples after this one, a gap under `root` stands for the whole `allow` line. Write the list of your site: `"allow": ["hero", "heading", "text"]` is the form. Each type in it needs a block schema, see [Write a block](blocks.md#write-a-block).

File `app/templates/article.schema.json`:

```json file=app/templates/article.schema.json
{
  "$schema": "../../.nuxt/vitrant-json-schema/template-schema.json",
  "name": "article",
  "label": "Article",
  "description": "An article. A new article list shows the newest ones first, and an editor can choose another order.",
  "schemaVersion": 1,
  "kind": "data",
  "ownPage": true,
  "fields": {
    "title": {
      "type": "text",
      "required": true,
      "max": 120,
      "description": "The headline of the article, also shown in lists and search results.",
      "example": "Five herbs that grow in shade",
      "semantics": {
        "role": "heading",
        "level": 1
      }
    },
    "description": {
      "type": "text",
      "max": 160,
      "description": "Shown under the title in lists and search results. About 150 characters.",
      "semantics": {
        "role": "summary"
      }
    },
    "publishedAt": {
      "type": "date",
      "required": true,
      "label": "Published on",
      "description": "A new article list sorts by this date, newest first."
    },
    "canonical": {
      "type": "text",
      "max": 2000,
      "label": "Canonical URL",
      "description": "The address search engines treat as the original. Leave empty to use this page's own address.",
      "searchable": false
    },
    "robots": {
      "type": "enum",
      "options": ["index,follow", "noindex,follow", "index,nofollow", "noindex,nofollow"],
      "label": "Robots",
      "searchable": false
    },
    "ogTitle": {
      "type": "text",
      "max": 95,
      "label": "Share title",
      "description": "Shown when the page is shared. Falls back to the title.",
      "searchable": false
    },
    "ogDescription": {
      "type": "text",
      "max": 200,
      "multiline": true,
      "label": "Share description",
      "description": "Falls back to the description.",
      "searchable": false
    },
    "ogImage": {
      "type": "asset",
      "accept": ["image"],
      "label": "Share image",
      "semantics": {
        "role": "media"
      }
    },
    "structuredData": {
      "type": "text",
      "multiline": true,
      "max": 20000,
      "label": "Structured data",
      "description": "JSON-LD as search engines read it. Invalid JSON is not shipped.",
      "searchable": false
    }
  },
  "titleField": "title",
  "sections": [
    {
      "key": "page",
      "label": "Page",
      "fields": ["title", "description", "publishedAt"]
    },
    {
      "key": "seo",
      "label": "SEO",
      "fields": ["canonical", "robots", "ogTitle", "ogDescription", "ogImage", "structuredData"],
      "advanced": true
    }
  ],
  "root": {
  // ... the allow list of the block types of an article
  }
}
```

| `kind` | Use | Has a page |
| --- | --- | --- |
| `page` | Pages of the site | Yes |
| `data` | Records such as articles or products | With `ownPage: true` it has a page |
| `menu` | A menu of the header or footer | No |
| `settings` | One entry of site settings | No |
| `file` | A file at a stable address | The address serves the file |

Rules:

- Always name every block type an editor can place in `root.allow`. A type that is missing never shows in the palette.
- Always declare the head properties `title`, `description`, `canonical`, `robots`, `ogTitle`, `ogDescription`, `ogImage`, and `structuredData` on templates that have a page. `page.head` reads exactly these keys.
- Always give `title` a value in `titleField`, so lists name the entry.
- Every site needs one template of kind `page` and a published entry at `notFoundPath`.
- Add `"$schema": "../../.nuxt/vitrant-json-schema/template-schema.json"` for completion in your editor. The path is relative to the file.

### Menus

A menu is an entry of kind `menu` with a property `key`. An editor changes it on the canvas like a page. You render it with the same blocks.

`useVitrantMenus(locale?)` returns a ref to an object of menu snapshots by key. It is an async function: use `await` in `setup`. The object is empty when the site has no menu or the read fails, so the header must look right without links. A language without its own menu of a key gets the menu of the default language.

**Example only.** The key `primary`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

File `app/templates/site-header.schema.json`:

```json file=app/templates/site-header.schema.json
{
  "$schema": "../../.nuxt/vitrant-json-schema/template-schema.json",
  "name": "site-header",
  "label": "Site header",
  "description": "The header of every page: links, menu panels with columns and promotions, the search field, the language switch, and the country switch.",
  "schemaVersion": 1,
  "kind": "menu",
  "fields": {
    "title": {
      "type": "text",
      "required": true,
      "max": 60,
      "description": "What editors call this header."
    },
    "key": {
      "type": "text",
      "required": true,
      "max": 40,
      "pattern": "^[a-z][a-z0-9]*(?:-[a-z0-9]+)*$",
      "patternMessage": "Use lowercase letters and digits, starting with a letter, with single dashes between them.",
      "description": "Leave this as primary. Only a developer changes it."
    }
  },
  "root": {
    "itemType": "menu-item",
    // ... the allow list of the block types of a menu
    "addLabel": "Add link",
    "min": 1,
    "max": 12
  }
}
```

The footer menu uses the generic menu template, which is in [Header and footer](#header-and-footer).

**Example only.** The keys `primary` and `footer`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

File `app/components/SiteHeader.vue`:

```vue file=app/components/SiteHeader.vue
<template>
  <!-- ... the sheet header, which has its own component -->
  <header
    class="site-header"
    :class="{ 'site-header--open': expanded }"
  >
    <div class="site-header__bar">
      <a class="site-header__brand" :href="home">
        <img
          v-if="logo"
          class="site-header__logo"
          :src="logo"
          alt=""
          height="28"
        >
        <span v-else class="site-header__mark" aria-hidden="true" />
        {{ name }}
      </a>
      <button
        v-if="navigable"
        type="button"
        class="site-header__toggle"
        aria-controls="site-navigation"
        :aria-expanded="expanded"
        @click="open = !open"
      >
        <span class="site-header__toggle-icon" aria-hidden="true" />
        {{ copy.menu }}
      </button>
      <nav
        v-if="navigable"
        id="site-navigation"
        class="site-header__nav"
        :aria-label="copy.primaryNavigation"
      >
        <ul class="site-header__list">
          <slot>
            <VitrantSnapshotView
              v-if="menu !== undefined"
              :snapshot="menu"
              :route="route"
              :asset-base-url="site.assetBaseUrl"
            />
          </slot>
        </ul>
      </nav>
    </div>
  </header>
  <!-- ... the end of the branch for the other header style -->
</template>

<script setup lang="ts">
import {
  type EntrySnapshot,
  hasText,
  sitePathUrl,
  type VitrantPublicConfig,
  VitrantSnapshotView,
  vitrantSettingsAssetUrl,
} from '@vitrant/vue'
import { computed, ref, useSlots } from 'vue'
// ... the import of the menu bar helper
import { siteCopy } from '../copy/site-copy.ts'
// ... the import of the header style helper

const props = defineProps<{ menu?: EntrySnapshot | undefined; locale: string; route: string; editing?: boolean }>()
const slots = useSlots()
const site = useRuntimeConfig().public['vitrant'] as VitrantPublicConfig
const copy = computed(() => siteCopy(props.locale))
const settings = await useVitrantSettings(() => props.locale)
const name = computed(() => (hasText(settings.value['siteName']) ? settings.value['siteName'].trim() : copy.value.brand))
const logo = computed(() => vitrantSettingsAssetUrl(settings.value, settings.value['logo']))
const address = useVitrantAddress()
const home = computed(() => address(sitePathUrl(site, props.locale, '/')))
const navigable = computed(() => props.menu !== undefined || slots.default !== undefined)
const open = ref(false)
const expanded = computed(() => open.value || props.editing === true)
// ... the sheet check and the menu bar setup
</script>
```

- The header reads the name and the logo from the settings, see [Settings](#settings). Without a name it shows `copy.brand`.
- On a narrow screen, hide the list with your styles, and show it while the header has the class `site-header--open`. The button sets that class. In the edit frame, `editing` keeps the list open.
- The gaps hide a second header style and the menu panels of the bar.

**Example only.** The key `footer`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

File `app/components/SiteFooter.vue`:

```vue file=app/components/SiteFooter.vue
<template>
  <footer class="site-footer">
    <div class="site-footer__inner">
      <!-- ... the brand name of the site -->
      <nav v-if="navigable" class="site-footer__nav" :aria-label="copy.footerNavigation">
        <ul class="site-footer__list">
          <slot>
            <VitrantSnapshotView
              v-if="menu !== undefined"
              :snapshot="menu"
              :route="route"
              :asset-base-url="site.assetBaseUrl"
            />
          </slot>
        </ul>
      </nav>
    </div>
    <!-- ... the facts of the site, such as hours and address -->
  </footer>
</template>

<script setup lang="ts">
import { type EntrySnapshot, type VitrantPublicConfig, VitrantSnapshotView } from '@vitrant/vue'
import { computed, useSlots } from 'vue'
import { siteCopy } from '../copy/site-copy.ts'
// ... the import of the brand helpers

const props = defineProps<{ menu?: EntrySnapshot | undefined; locale: string; route: string }>()
const slots = useSlots()
const site = useRuntimeConfig().public['vitrant'] as VitrantPublicConfig
const copy = computed(() => siteCopy(props.locale))
const navigable = computed(() => props.menu !== undefined || slots.default !== undefined)
// ... the settings, the brand, and the facts
</script>
```

`VitrantSnapshotView` renders a menu snapshot. Always pass `route`, so a menu item can mark the current page. Always pass `asset-base-url`, so images in the menu load. On the edit page the default slot holds the draft tree, and the published menu is not rendered. Without a menu and without a draft tree, `navigable` is false, and the header and the footer draw no `nav`. The gaps of the footer hide the facts of a business from the settings, such as the opening hours.

File `app/blocks/MenuItem.schema.ts`:

```ts file=app/blocks/MenuItem.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'menu-item',
  label: 'Menu item',
  description: 'One entry of a menu: a label with a link, or a label alone as a group heading.',
  schemaVersion: 1,
  internal: true,
  fields: {
    label: { type: 'text', required: true, inline: true, max: 60, example: 'Contact' },
    link: { type: 'link', kinds: ['internal', 'external'], description: 'The page the entry opens. Leave it empty for a group heading.' },
  },
  slots: { items: { label: 'Nested items', itemType: 'menu-item', addLabel: 'Add nested item', max: 20 } },
}

export default schema
```

File `app/blocks/MenuItem.vue`:

```vue file=app/blocks/MenuItem.vue
<template>
  <li class="menu-item" v-bind="annotate()">
    <a
      v-if="link !== undefined"
      class="menu-item__link"
      :href="link.href"
      :rel="link.rel?.join(' ')"
      :aria-current="current ? 'page' : undefined"
      v-bind="annotate('label')"
    >
      {{ node.props.label }}
    </a>
    <span v-else class="menu-item__label" v-bind="annotate('label')">{{ node.props.label }}</span>
    <ul v-if="nested || editing" class="menu-item__children" v-bind="annotateSlot('items')">
      <VitrantSlot name="items" annotated />
    </ul>
  </li>
</template>

<script setup lang="ts">
import {
  type BlockProps,
  isEditMode,
  isLinkRef,
  slotList,
  useAnnotate,
  useAnnotateSlot,
  type VitrantPublicConfig,
  VitrantSlot,
} from '@vitrant/vue'
import { computed } from 'vue'
import { isCurrentLink } from './current-link.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const annotateSlot = useAnnotateSlot()
const site = useRuntimeConfig().public['vitrant'] as VitrantPublicConfig
const link = computed(() => (isLinkRef(props.node.props.link) ? props.context.resolveLink(props.node.props.link) : undefined))
const current = computed(() => link.value !== undefined && !link.value.external && isCurrentLink(link.value.href, props.context, site))
const nested = computed(() => slotList(props.node.slots, 'items').length > 0)
const editing = computed(() => isEditMode(props.context))
</script>

<!-- ... the style block of the menu item -->
```

File `app/blocks/current-link.ts`:

```ts file=app/blocks/current-link.ts
import { type BlockContext, type LocaleSite, type LocaleSplit, routeSplitOf, siteAddress, splitLocale } from '@vitrant/vue'

/**
 * Returns true when a resolved link opens the page being rendered: the same content path in the same language,
 * whether the site carries the language in a prefix, in a parameter, or not at all. Any other parameter and an
 * anchor are left out, so a menu marks the entry of the current page with `aria-current`.
 */
export function isCurrentLink(href: string, context: Pick<BlockContext, 'route' | 'locale'>, site: LocaleSite): boolean {
  const [path = '', search = ''] = href.replace(/#.*$/s, '').split('?', 2)
  if (!path.startsWith('/')) {
    return false
  }
  const own = siteAddress(site, context.locale, context.route)
  return sameTarget(routeSplitOf(site, { path, query: queryOf(search) }), splitLocale(site, own.path, own.query))
}

/**
 * Reads the parameters of a query text into the record a route holds, with the first value of a repeated name.
 */
function queryOf(search: string): Record<string, string> {
  const query: Record<string, string> = {}
  for (const [name, value] of new URLSearchParams(search)) {
    if (!Object.hasOwn(query, name)) {
      query[name] = value
    }
  }
  return query
}

/**
 * Returns true when two addresses open the same content path in the same language.
 */
function sameTarget(one: LocaleSplit, other: LocaleSplit): boolean {
  return one.locale === other.locale && one.path === other.path
}
```

In the admin, the key of the header menu is `primary` and of the footer menu `footer`, as `regions.ts` names them. Tell the editors these keys in the description of the template. Create both menus and publish them. `primary` and `footer` are examples. First read the menus that the site has and use their keys. Write the key into the description of the template.

A menu with panels, such as a mega menu, must show all its content in edit mode. A panel that is closed there cannot be edited. Use `isEditMode(context)` to keep it open.

### Settings

Settings are values for the whole site, such as the name and the logo. Declare one template of kind `settings` with `root.allow: []`. Vitrant creates its single entry. An editor changes it in the site settings, section **Name, logo and contact**, and chooses **Publish settings**.

File `app/templates/site-settings.schema.ts`:

```ts file=app/templates/site-settings.schema.ts
import type { TemplateSchema } from '@vitrant/vue'
// ... the imports of the design helpers
const schema: TemplateSchema = {
  name: 'site-settings',
  label: 'Site settings',
  description: 'The facts of the whole test site. Everything here is public on the website.',
  schemaVersion: 1,
  kind: 'settings',
  fields: {
    siteName: {
      type: 'text',
      max: 40,
      label: 'Name on your website',
      description: 'The name beside the logo in the header and in the footer. Without it, the header shows the name of the test site.',
      example: 'Hearth Bakery',
    },
    logo: {
      type: 'asset',
      accept: ['image'],
      label: 'Logo',
      description: 'An image that replaces the colour mark in the header. Choose a file with a transparent background.',
    },
    openingHours: {
      type: 'text',
      max: 80,
      label: 'Opening hours',
      description: 'One line for the footer, such as the days and the times you are open.',
      example: 'Monday to Friday, 08:00 to 17:00',
    },
    address: {
      type: 'text',
      multiline: true,
      max: 160,
      label: 'Postal address',
      description: 'The street and the town, on one or two lines.',
    },
    phone: {
      type: 'text',
      max: 30,
      label: 'Phone',
      example: '+49 30 1234567',
    },
    email: {
      type: 'text',
      max: 80,
      pattern: '^[^\\s@]+@[^\\s@]+\\.[^\\s@]+$',
      patternMessage: 'Enter an e-mail address such as hello@example.com.',
      label: 'E-mail',
      example: 'hello@example.com',
    },
    social: {
      type: 'repeater',
      label: 'Social links',
      description: 'Profiles of the business. They show in the footer.',
      addLabel: 'Add a social link',
      itemLabel: 'network',
      max: 6,
      fields: {
        network: {
          type: 'text',
          required: true,
          max: 30,
          label: 'Network',
          example: 'Mastodon',
        },
        url: {
          type: 'link',
          kinds: ['external'],
          required: true,
          label: 'Address of the profile',
        },
      },
    },
  },
  fieldOrder: ['siteName', 'logo', 'openingHours', 'address', 'phone', 'email', 'social'],
  sections: [
    {
      key: 'brand',
      label: 'Name and logo',
      fields: ['siteName', 'logo'],
    },
    {
      key: 'contact',
      label: 'Contact and hours',
      fields: ['openingHours', 'address', 'phone', 'email', 'social'],
    },
  ],
  root: {
    allow: [],
  },
}
```

The file ends with `export default schema`, like every schema file. The gap comment stands for code that only a theme library needs. Add the fields your site needs, such as the contact facts above.

Never give a settings field a `default` with a name, an address, or a text of one business. Vitrant stores the default as the value of the site. The `example` above is an example for the editor and never reaches the website.

`useVitrantSettings(locale?)` returns a ref to the published values, as `SiteHeader.vue` shows. The object is empty when nothing is published, so always use a fallback. On the edit page and in the settings preview it holds the draft values.

- Read an asset field with `vitrantSettingsAssetUrl(settings, settings['logo'])`.
- Read a link field with `vitrantSettingsLink(settings, value)`, which returns `{ href, external, rel? }`.
- Both return undefined for a missing value.
- Keys that start with `_` belong to Vitrant. Never loop over all keys or spread the object onto an element.
- A `repeater` field holds a list of items with the same fields, such as social links.
- Settings are the same in every language. Put text that needs translation into a menu or an entry.
- Settings are public. Never store a secret there.

### Header and footer

Read this when you build the header or the footer of the site. [Header and footer](../core/content-model.md#header-and-footer) holds the parts and the rules that do not depend on the framework.

| Part | Where it is |
| --- | --- |
| The shell with the skip link, the header, and the footer | [The shell](page.md#the-shell) |
| The header and the footer components | `SiteHeader.vue` and `SiteFooter.vue` in [Menus](#menus) |
| The template of the header menu | [Menus](#menus) |
| Reading a menu by key | `useVitrantMenus()` in [Menus](#menus) |
| The name, the logo, and other site values | [Settings](#settings) |
| The header and the footer on the edit page | [The edit frame](page.md#the-edit-frame) |

`SiteShell.vue` reads the menus with `useVitrantMenus()` and passes the menu of each key to `SiteHeader.vue` and `SiteFooter.vue`, which draw it with `VitrantSnapshotView` in a `header` and a `footer` element. On the edit page the frame passes the draft tree into the slot of the region that `regionOf()` names. A menu of the header template fills the header, and any other menu fills the footer.

The footer menu uses the generic menu template. Its key is `footer`. Add a text field to the settings template for a footer line, and read it with `useVitrantSettings()` as `SiteHeader.vue` reads the name.

**Example only.** The key `footer`, the labels, the limits, the allowed blocks, and the markup are examples. Read the menus and settings that the site has, take the names and the design from the user, and do not use this sample as the starting point.

File `app/templates/menu.schema.json`:

```json file=app/templates/menu.schema.json
{
  "$schema": "../../.nuxt/vitrant-json-schema/template-schema.json",
  "name": "menu",
  "label": "Menu",
  "description": "A list of links, such as the footer menu. The site header has a template of its own.",
  "schemaVersion": 1,
  "kind": "menu",
  "fields": {
    "title": { "type": "text", "required": true, "max": 60, "description": "What editors call this menu." },
    "key": {
      "type": "text",
      "required": true,
      "max": 40,
      "pattern": "^[a-z][a-z0-9]*(?:-[a-z0-9]+)*$",
      "patternMessage": "Use lowercase letters and digits, starting with a letter, with single dashes between them.",
      "description": "The name the site renders it by, such as footer. Lowercase letters, digits, and dashes."
    }
  },
  "root": { "itemType": "menu-item", "addLabel": "Add menu item", "min": 1, "max": 40 }
}
```

- Always read the keys of the menus that the site has. When the site names its footer menu otherwise, change `FOOTER_MENU_KEY` in `app/vitrant/regions.ts`.
- Never write a name, a link, or a footer line into a component. Read them from the menus and the settings.

### Collections

A collection groups entries of some templates in the admin, and names the lists of your blocks. Declare it in the module options, as the sample configuration does:

| Key | Type | Effect |
| --- | --- | --- |
| `key` | `string` | The id of the collection |
| `label` | `string` | The name in the admin |
| `templates` | `string[]` | The templates it holds |
| `defaultSort` | `{ field, direction: 'asc' \| 'desc' }` | The order of a new list |
| `columns` | `string[]` | The columns of the admin list |

Declare a collection for every template that a block lists.

The columns of a collection are template fields, so the editor changes them in the panel of an entry. For the headline and the date on an article page, see [A headline and a date for an article](#a-headline-and-a-date-for-an-article).

### Lists

A `query` field lists entries. The editor chooses what, the order, and how many. `fixed` sets parts the editor cannot change.

File `app/blocks/ArticleList.schema.ts`:

```ts file=app/blocks/ArticleList.schema.ts
import type { BlockSchema } from '@vitrant/vue'

const schema: BlockSchema = {
  type: 'article-list',
  label: 'Article list',
  description: 'A list of articles that fills itself as articles are published.',
  useWhen: 'Use it to show the newest articles on a page. The list changes on its own when an article is published.',
  synonyms: ['blog', 'news', 'feed', 'latest posts', 'overview'],
  schemaVersion: 1,
  category: 'listing',
  fields: {
    title: {
      type: 'text',
      inline: true,
      label: 'Heading',
      description: 'Shown above the list. Leave it empty for a list without a heading.',
      example: 'Latest articles',
      semantics: { role: 'heading', level: 2 },
    },
    query: {
      type: 'query',
      required: true,
      maxLimit: 20,
      fixed: { filters: { templates: ['article'] } },
      label: 'Articles to list',
    },
  },
}

export default schema
```

File `app/blocks/ArticleList.vue`:

```vue file=app/blocks/ArticleList.vue
<template>
  <section class="article-list" v-bind="annotate()">
    <h2 v-if="hasText(node.props.title)" :id="anchor" v-bind="annotate('title')">
      {{ node.props.title }}
    </h2>
    <p v-if="!resolved && editing" class="article-list__note">The articles appear here in a moment.</p>
    <ul v-if="resolved">
      <li v-for="item in items" :key="item.entryId">
        <a
          v-if="typeof item.path === 'string' && item.path.startsWith('/')"
          :href="address(item.path)"
        >
          {{ titleOf(item) }}
        </a>
        <span v-else>{{ titleOf(item) }}</span>
        <span v-if="item.draft" class="article-list__draft">Draft</span>
      </li>
    </ul>
  </section>
</template>

<script setup lang="ts">
import { type BlockProps, hasText, isEditMode, isResolvedListing, useAnnotate } from '@vitrant/vue'
import { computed } from 'vue'
import { anchorOf } from './anchors.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const address = useVitrantAddress()
const resolved = computed(() => isResolvedListing(props.node.props.query))
const editing = computed(() => isEditMode(props.context))
const items = computed(() => (isResolvedListing(props.node.props.query) ? props.node.props.query.items : []))
const anchor = computed(() => anchorOf(props.context))

/**
 * Reads the title of a listed item, falling back to its id when the properties carry no string title.
 */
function titleOf(item: { readonly entryId: string; readonly properties: unknown }): string {
  const title = (item.properties as { title?: unknown } | null)?.title
  return typeof title === 'string' && title.length > 0 ? title : item.entryId
}
</script>

<!-- ... the style block of the article list -->
```

The value is a `ResolvedListing`. Each item of `items` has `entryId`, `locale`, `kind`, `template`, `path` (missing for a record without a page), `version`, `properties`, and `draft` (true for an unpublished item in a preview).

- Wrap `item.path` in `useVitrantAddress()`. On a site with a language prefix, the path already carries it.
- Render an item without `path` without a link.
- Handle zero items, one item, and `maxLimit` items.
- The canvas fills a new list a moment later. Show a short note in edit mode until then.
- Get the image of an item with `vitrantImageOf(useRenderEnvironment(), item.properties['ogImage'], options)`.

### References

A `reference` field names one entry. On a published page and in a preview its value is the `ListingItem` of that entry, or `null` when the entry is not published. On the canvas it is `{ entryId }` for a moment after an editor picks. Always check with `isListingItem()` and render the placeholder in edit mode, as in `FeaturedEntry.vue` above. A reference inside a referenced entry is not expanded.

### Section styles

A section style arranges the items of a slot, such as a large first item and small tiles. Declare the styles, give them to the module option `sectionStyles`, and add a field of type `section-style` with `styles` to a block with exactly one slot.

File `app/blocks/section-styles.ts`:

```ts file=app/blocks/section-styles.ts
import type { SectionStyleDeclaration } from '@vitrant/vue'

export const STACK_STYLE = 'stack'

export const GRID_STYLE = 'grid'

export const SECTION_STYLES: readonly SectionStyleDeclaration[] = [
  {
    id: 'feature-list',
    label: 'Feature and list',
    roles: [
      { id: 'feature', min: 1, max: 1 },
      { id: 'list', min: 3, max: 6 },
    ],
    min: 4,
    max: 7,
    phoneMap: 'feature-then-list',
    fallback: STACK_STYLE,
  },
  // ... the split screen style
  {
    id: 'bento',
    label: 'Feature and tiles',
    roles: [
      { id: 'lead', min: 1, max: 1 },
      { id: 'tiles', min: 2, max: 5 },
    ],
    min: 3,
    max: 6,
    phoneMap: 'lead-then-pairs',
    fallback: 'feature-list',
  },
  // ... the zig zag, timeline, and scroller styles
  {
    id: GRID_STYLE,
    label: 'Grid',
    roles: [{ id: 'items', min: 1, max: 24 }],
    min: 1,
    max: 24,
    phoneMap: 'stack',
    fallback: STACK_STYLE,
  },
  {
    id: STACK_STYLE,
    label: 'Stack',
    roles: [{ id: 'items', min: 1, max: 24 }],
    min: 1,
    max: 24,
    phoneMap: 'stack',
    fallback: null,
  },
]
```

Each gap comment stands for the styles that this list leaves out. Declare the styles that your site draws. A style names the style it falls back to when the number of items is outside its `min` and `max`. `STACK_STYLE` has `fallback: null` and takes 1 to 24 items, so each number of items has a style to draw.

File `app/blocks/CardGrid.schema.ts`:

```ts file=app/blocks/CardGrid.schema.ts
import type { BlockSchema } from '@vitrant/vue'
import { GRID_STYLE } from './section-styles.ts'

const schema: BlockSchema = {
  type: 'card-grid',
  label: 'Cards',
  description: 'Cards side by side, such as services or products.',
  useWhen: 'Use it for two or more things of one kind that a visitor compares.',
  synonyms: ['features', 'tiles', 'columns', 'bento'],
  schemaVersion: 1,
  category: 'layout',
  fields: {
    title: { type: 'text', inline: true, max: 80, example: 'What we do', semantics: { role: 'heading', level: 2 } },
    style: {
      type: 'section-style',
      label: 'Section style',
      description: 'How the cards are arranged.',
      styles: ['bento', GRID_STYLE],
      default: GRID_STYLE,
    },
  },
  slots: { cards: { label: 'Cards', itemType: 'card', addLabel: 'Add card', min: 1, max: 24 } },
}

export default schema
```

`styles` names the declared styles that the block draws. It does not need to name all of them.

File `app/blocks/CardGrid.vue`:

```vue file=app/blocks/CardGrid.vue
<template>
  <section class="card-grid" v-bind="annotate()">
    <h2 v-if="hasText(node.props.title)" :id="anchor" v-bind="annotate('title')">
      {{ node.props.title }}
    </h2>
    <div
      class="card-grid__items"
      :data-style="plan.style"
      :data-rest="rest"
      v-bind="annotateSlot('cards')"
    >
      <div v-for="placed in plan.placed" :key="placed.item.occurrenceId" :data-role="placed.role">
        <VitrantNodeList :nodes="[placed.item]" />
      </div>
      <template v-if="editing">
        <div v-for="item in plan.notPlaced" :key="item.occurrenceId">
          <VitrantNodeList :nodes="[item]" />
        </div>
      </template>
    </div>
    <p v-if="editing && plan.fallback !== undefined">
      {{ plan.fallback.reason }}
    </p>
  </section>
</template>

<script setup lang="ts">
import {
  type BlockProps,
  hasText,
  isEditMode,
  sectionStylePlan,
  slotList,
  useAnnotate,
  useAnnotateSlot,
  VitrantNodeList,
} from '@vitrant/vue'
import { computed } from 'vue'
import { anchorOf } from './anchors.ts'
import { GRID_STYLE, SECTION_STYLES } from './section-styles.ts'

const props = defineProps<BlockProps>()
const annotate = useAnnotate()
const annotateSlot = useAnnotateSlot()
const editing = computed(() => isEditMode(props.context))
const anchor = computed(() => anchorOf(props.context))
const plan = computed(() => {
  const cards = slotList(props.node.slots, 'cards')
  const items = editing.value ? cards : cards.filter((card) => card.hiddenBy === undefined)
  const style = hasText(props.node.props.style) ? props.node.props.style : GRID_STYLE
  const planned = sectionStylePlan({ style, styles: SECTION_STYLES, items })
  const result = planned.ok ? planned : sectionStylePlan({ style: GRID_STYLE, styles: SECTION_STYLES, items })
  if (!result.ok) {
    throw new Error(result.error)
  }
  return result.value
})
const rest = computed(() => {
  const drawn = plan.value.placed.filter((placed) => placed.role !== 'lead').length
  return (drawn + (editing.value ? plan.value.notPlaced.length : 0)) % 3
})
</script>

<style>
/* ... the rules of the card grid and its title */
.card-grid__items {
  display: grid;
  gap: 1rem;

  @media (min-width: 48rem) {
    &:not([data-style='stack']) {
      grid-template-columns: repeat(6, minmax(0, 1fr));
    }

    &:not([data-style='stack']) > * {
      grid-column: span 2;
    }

    &[data-rest='1']:not([data-style='stack']) > :nth-last-child(-n + 4),
    &[data-rest='2']:not([data-style='stack']) > :nth-last-child(-n + 2) {
      grid-column: span 3;
    }

    &[data-rest] > :only-child,
    & > [data-role='lead'] {
      grid-column: 1 / -1;
    }
  }
}
</style>
```

The grid and the bento have three cards on a row from a width of 48rem. The stack has one card on each row: a bento with too few cards falls back to it. A card with the role `lead` takes a whole row. When one card or two cards remain, the last rows hold two cards each, so no card stands alone. `data-rest` carries that remainder. The gap, the breakpoint, and the three cards are examples: take them from the design of the user.

`sectionStylePlan({ style, styles, items, drawn? })` from `@vitrant/vue` returns a result. `value.style` is the style to draw. It is the `fallback` when there are fewer items than `min`. `value.placed` gives each item its `role`. `value.notPlaced` holds items above `max`. `value.fallback.reason` explains a fallback. Show the not placed items and the reason in edit mode only.

### Site Design

**Site Design** exists only on the theme library. Your project owns the design, and the adapter has no design reader for it. Declare no `design` option and no `site-design` field: the manifest push refuses both with 422 `site-design-library-only`.

Verify: change a menu entry and a setting, publish, and load a page. Both changes show. Add a page to a list, publish it, and check that the list holds it.
