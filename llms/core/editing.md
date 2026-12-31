# Visual editing

This file tells you what an editor does in the admin and what your frontend must do, so that every control works. Read [overview.md](overview.md) and [content-model.md](content-model.md) before this file. The files of your stack name the helpers that this file describes.

## Contents

- [How edit mode works](#how-edit-mode-works)
- [Annotations](#annotations)
- [Inline editing](#inline-editing)
- [Slots in edit mode](#slots-in-edit-mode)
- [Drag and drop](#drag-and-drop)
- [Context menu, keys, and paste](#context-menu-keys-and-paste)
- [Previews and the preview notice](#previews-and-the-preview-notice)
- [The site preview](#the-site-preview)
- [View as](#view-as)
- [Every Vitrant control and what your frontend does for it](#every-vitrant-control-and-what-your-frontend-does-for-it)
- [Look and layout](#look-and-layout)
- [Quality rules that editors see](#quality-rules-that-editors-see)
- [Verify your frontend](#verify-your-frontend)

## How edit mode works

Read this when you build the edit page, or when the editor shows no page.

### What the editor does

The editor opens a page in the admin. The middle of the screen is the canvas. The canvas shows the page as your frontend renders it, with the draft content. A switch holds two modes:

| Mode | What the canvas shows | What a click does |
| --- | --- | --- |
| **Edit** | The edit page of your frontend | It selects a block or a text. No link opens. |
| **Preview** | The real page of your frontend, with the saved draft | It acts as on the live site |

The editor selects blocks, types into texts, adds and moves blocks, and sees each change at once. Save is not necessary to see a change in **Edit**.

### How the parts work together

1. The editor sets the **Frontend URL** of the site in the site settings under **Preview**.
2. The admin loads `<Frontend URL>/_vitrant/edit` in an iframe. The query holds `route`, `locale`, `kind`, and `template`.
3. Your edit page sends a handshake to the admin until the admin answers.
4. The admin sends the content tree, with the links, the assets, the page properties, and the frontend settings.
5. Your adapter renders the tree. It then tells the admin that the page is ready.
6. The page sends the position of each annotated element. The admin draws its outlines and buttons at these positions.
7. Each change of the editor arrives as a patch. Your page applies it and confirms it after the DOM changed.

The adapter does steps 3 to 7. Your part is the edit page, the edit frame, and your blocks. See [integration.md](integration.md#the-edit-page). To write your own adapter, read the file `custom-adapter.md` of the package `@vitrant/devkit`.

The edit page does not read the content of the page from Vitrant. The whole tree comes from the admin.

The admin renders the draft after the load and after each save. This render supplies the links, the listings, and the placed variants.

### The frame

The admin frames your page with `sandbox="allow-scripts allow-same-origin allow-forms"`. In the frame, `alert()`, `confirm()`, popups, and navigation of the top window do not work.

- Always serve the frontend from another origin than the admin, because the admin refuses to sandbox its own origin.
- Always allow the admin origin to frame the edit page and the pages, because **Preview** and **Compare with live** frame the real pages.
- Never send an `X-Frame-Options` header, because it stops the canvas. A proxy or a security plugin often adds it.
- Never send a `frame-ancestors` policy without the admin origin on a page, for the same reason.
- Never redirect from the edit page, because the admin then loses the connection.
- Never show a login wall, a consent wall, or an age gate on the edit page, because the editor cannot pass it.

The adapter reads the admin origins from the option `adminOrigins`, then from `VITRANT_ADMIN_ORIGINS`, a comma list. It has local defaults for development. See [delivery/production.md](./delivery/production.md#environment-variables-and-runtime-options). The edit page answers with `content-security-policy: frame-ancestors <admin origins>` and `cache-control: no-store`.

| Message | Cause | Fix |
| --- | --- | --- |
| `The Vitrant module needs at least one admin origin. Set "adminOrigins" or VITRANT_ADMIN_ORIGINS.` | The list of admin origins is empty | Set one of the two |
| `"<entry>" is not a usable origin allowlist entry. Use the form "https://host[:port]".` | An entry has a path, a wildcard, or no scheme | Write the origin only |

### What differs from the production render

| Case | Production | Edit mode |
| --- | --- | --- |
| A block that a visibility rule hides | Not rendered | Rendered, faded |
| An empty inline field | An empty element | The field name in grey |
| An empty slot | No element | An area at least 40 px high that takes blocks. The editor sets no width. |
| An unknown block type | Nothing | `Unknown block type "<type>"` |
| A block that throws an error | Nothing | `Block "<type>" failed to render.` |
| A placed variant that cannot be shown | Nothing | One sentence that says what to do, see below |
| A placed variant | Its blocks | Its blocks inside one more `div` |

The sentence of a placed variant that cannot be shown depends on the reason. `unresolvedSentence(reason)` of `@vitrant/core` answers it, and `data-vitrant-unresolved` keeps the reason.

| Reason | The editor reads |
| --- | --- |
| `missing-entry` | `The variant placed here cannot be found: restore it from the trash, or delete this placement.` |
| `cycle` | `This variant contains itself: open it and delete the placement that leads back to it.` |
| `chain-too-long` | `More than 4 variants are placed inside each other here: open one and delete the placement inside it.` |

A patch clears a failed block. The block renders again with the new values.

To ask for the mode in a block, read `renderMode` of the block context. It is `production`, `preview`, or `edit`. `isEditMode(context)` from `@vitrant/core` returns `true` for `edit`.

Change as little as possible in edit mode. The editor must see the page that the visitor sees. These changes are correct:

- Show content that a click opens, such as tab panels, accordion answers, carousel slides, and menu panels. A click in the canvas selects and does not open them.
- Do not show cookie banners, modal windows, intro animations, or overlays that cover the page.
- Do not start analytics, autoplay, or timers that move content.
- Keep a hidden element visible when the editor must select it, such as a success message of a form.

### The edit frame

The edit frame is the part of your project that draws what surrounds the blocks on the edit page. It receives `kind`, `template`, `locale`, `route`, and `properties`. `route` is the address of the page. When another person moves or renames the page, `route` gets the new address, and the page does not load again. Render your site header and footer in it, and render a menu entry inside the header or the footer where it lives. Without an edit frame, the editor sees the blocks only, without the site styles around them.

The frame has no annotation, so the editor cannot select it. Read the frontend settings and the menus in a reactive way, because the editor changes the draft settings while the page is open. The admin also sends draft menus (`menus` of `vitrant.tree.replace`): a menu that was never published, and in Site Design every draft menu. A frontend that does not read them draws its published menus.

An entry without blocks gives the frame an empty main area. The admin draws the box `This page has no blocks yet.` over your page. The box is 180 px high. It starts 24 px below your site header, which is the first `header` or `[role="banner"]` element of the page outside every block. A page without such an element gets the box at the top.

- Always give the element that holds the blocks a minimum height of at least 240 px on the edit page, because the box otherwise covers your footer.

### When the page does not load

The admin shows one of these notices and loads the page again every 15 seconds. The editor can still edit fields from **Outline**.

| Message | Cause | Fix |
| --- | --- | --- |
| `The page preview did not load, so you cannot edit on the page.` | The edit page did not answer | Start the frontend. Check that `/_vitrant/edit` exists. Add the admin origin to `VITRANT_ADMIN_ORIGINS`. Then restart the server or build again, as the files of your stack say. |
| `The page preview cannot load, because the website and this admin are of different versions.` | The protocol versions do not match | Follow the details: update the admin, or deploy a newer frontend build |
| `The page preview cannot load on this installation.` | The frontend and the admin have one origin | Serve the frontend from its own origin |
| `The page preview cannot load, because this address of the site is newer than this admin page.` | The admin tab is old | **Load the admin page again** |
| `The page preview stopped with an error.` | The edit page threw an error | Read the browser console of the frame |
| `This site has no preview address yet. Set one in the settings of the site.` | No **Frontend URL** | **Open preview settings** |

The edit page itself shows a status line when you open it without the admin: `This page is the editing surface. Open it from the admin.` Other states are `Waiting for the admin. Open this page from the editor.`, `No admin answered. Open this page from the editor.`, `Connected. Waiting for the page.`, and `The admin refused this frontend: <reason>.` The reason is `no-common-version`, `origin-not-allowed`, or `deployment-mismatch`.

## Annotations

Read this when you write or change a block.

An annotation is a `data-vitrant-*` attribute that tells the admin which element shows which block, field, or slot. Annotations exist in edit mode only.

Always use the annotate helper and the slot helper of your adapter, because they return nothing outside edit mode. Never write a `data-vitrant-*` attribute by hand. Without an adapter, `annotationAttributes(node, renderMode, field?)` and `slotAttributes(node, renderMode, slot)` from `@vitrant/core` return the same attributes.

Put the annotations on these elements:

| Annotation | Element | When |
| --- | --- | --- |
| Block | The one outermost element of the block | Always |
| Field | The element that holds the value of the field and nothing else | Each field with `inline: true` |
| Field | The element that shows the picture or video: the `img`, the `picture`, or the `video` | Each image or video field of the block |
| Slot | The element that directly holds the child blocks | Each slot |

| Attribute | On | Meaning |
| --- | --- | --- |
| `data-vitrant-node` | Block, field, and slot elements | The node id |
| `data-vitrant-occurrence` | Block, field, and slot elements | The id of this one placement of the node |
| `data-vitrant-field` | A field element | The field key |
| `data-vitrant-slot` | A slot element | The slot key |
| `data-vitrant-editable` | A locked element | `false`: the editor cannot change it here, as inside a placed variant |
| `data-vitrant-hidden` | A block element | The rule types that hide the block |
| `data-vitrant-provisional` | A block element | The block under a drag |
| `data-vitrant-inline-editing` | A field element | The editor types here now |
| `data-vitrant-unknown-block`, `data-vitrant-block-error`, `data-vitrant-unresolved` | A placeholder element | The reason that the block does not show |

A block in edit mode renders like this:

```html
<section data-vitrant-node="n1" data-vitrant-occurrence="o1">
  <h2 data-vitrant-node="n1" data-vitrant-occurrence="o1" data-vitrant-field="title">Our work</h2>
  <ul data-vitrant-node="n1" data-vitrant-occurrence="o1" data-vitrant-slot="items"></ul>
</section>
```

| Mistake | What the editor sees |
| --- | --- |
| No block annotation | No outline, no selection, no drag, no right-click menu, no badge, no comment mark. A click there removes the selection. |
| The block annotation on an inner element | The outline covers a part of the block only |
| The block annotation on an element with `display: contents` | The element has no box, so the outline has no size |
| A conditional root element that is absent for an empty block | The block disappears from the canvas and cannot be selected |
| No field annotation | No typing in place, no grey field name, no caret of a colleague |
| No field annotation on the element of an image field | **Edit photo** cannot show the picture in the frame of the page. It says `The page does not mark this picture. This view cannot show where the picture sits on the page. Ask your developer to mark it.` |
| A field annotation on a wrapper with a label or an icon | Typing changes the wrong text, and the page reloads its content |
| No slot annotation | An empty slot shows nothing and takes no block |

Always render the root element of a block in edit mode, also when the block has nothing to show. If a block shows no text and no media, the admin draws a placeholder over it after a short time. The text is the `placeholder` of the block schema, or `<Label>: nothing to show yet. Select it and fill its fields.`

A field annotation is not only for inline text. Put it on the element that shows an image or a video field, with the field key. A click on it selects the block. It also lets **Edit photo** show the picture in the frame that the page draws it in: the page reports the box of the element, and for an `img`, a `picture`, or a `video` also its `object-fit` and `object-position`. For a CSS background, annotate the element that paints it. **Edit photo** then assumes `cover` and uses the focal point. The annotation exists only in edit mode, so the production markup stays clean.

When a block draws a placeholder for an image field that is empty, annotate the placeholder, so the editor can still select the field. Annotate only an element that always has content, because an empty annotated element, except an `img` or a `video`, shows the field name.

The admin measures every annotated element again after a resize, a scroll, a DOM change, a media load, a font load, and an animation.

## Inline editing

Read this when a block shows text that the editor must change on the page.

### Which fields edit in place

Only `text` and `richtext` fields with `inline: true` edit in place. A `text` field can also have `multiline: true`. Every other field changes in the panel at the right side. See [content-model.md](content-model.md#inline-fields).

| Field | In the canvas |
| --- | --- |
| `text`, `inline: true` | The editor types in place. Enter finishes. |
| `text`, `inline: true`, `multiline: true` | Enter adds a line. A click outside finishes. |
| `richtext`, `inline: true`, one line without formatting | The editor types in place |
| `richtext`, `inline: true`, with formatting or more lines | A click opens the field in the panel. While the block is selected, the pointer also shows **Edit in the panel**. |
| `text` without `inline` | The first click selects the block. The next click opens the field in the panel, and so does the first click on an empty one. |
| Any other field | The editor selects the block and uses the panel |

Give every heading, small line, button text, and short paragraph `inline: true`. Editors expect to change visible text where they see it.

Leave a field in the panel when the page does not show its value as the text of an element: a value in an attribute (alt text, input placeholder, frame title), a text that only a screen reader reads, and a value that code reads (an address, a form field name, a language tag). A field of a template or of the settings is never inline.

### What the editor sees

- The first click selects the block. The second click on a text starts to type, with the caret where the editor clicked. A double click also marks the word.
- A click on an empty inline field selects the block and starts to type at once.
- A chip shows the field label and the hint `Enter finishes, Esc cancels` or `Click outside to finish, Esc cancels`.
- A `/` typed into an empty text opens the quick add list of blocks.
- Escape cancels and takes back what this person typed. What another person typed stays.
- Two people can type in one text. Each sees the letters of the other, and the caret stays at its place.
- A text that is open stays open when your project loads the page again, such as a development server after a saved file.
- A single-line field takes no line break. Pasted line breaks become spaces.

### The element of an inline field

While the editor types, the page reads the whole text content of the field element. It compares this text with the stored value. Obey these rules:

- Always put only the value inside the element, because each other character counts as typed text.
- Never add white space or line breaks around the value in your template, if the template keeps them.
- Never show a fallback text for an empty value in edit mode, because the stored value is empty. The page already shows the field name.
- Never cut, format, or change the value in code, such as a shortened text or an added colon. CSS such as `text-transform` is safe.
- Always keep the same element for the field across renders, because a replaced element ends the edit.
- Never write into the element again while the editor types, for example with a new `innerHTML`. The edit session writes what another person types into it.
- Always give a multiline field `white-space: pre-line` or `white-space: pre-wrap`. Without it, a typed line break does not show.

Correct and wrong:

| Markup | Result |
| --- | --- |
| `<h2>` annotated, content is the title | Correct |
| `<a>` annotated, content is the button text, the icon is a sibling | Correct |
| `<a>` annotated, content is the button text and an arrow character | Wrong: the arrow becomes part of the typed text |
| `<h2>` annotated, content is `title` or a default such as `Heading` | Wrong: the default text does not match the empty value |
| Edit mode: a `<span>` with the style of the button, and the annotated `<span>` inside it. Else: the `<button>` | Correct |
| `<button>` around the annotated element, in edit mode | Wrong: in Chrome and Edge, a typed space presses the button and ends the typing |
| `<button>` that carries the annotation itself | Wrong: a typed space presses the button and does not reach the text |
| `<summary>` that carries the annotation or holds the annotated element, in edit mode | Wrong: a typed space presses it as it presses a button |

A button label thus needs two markups:

| Render mode | Draw |
| --- | --- |
| Edit | `<span class="button">`, with the annotated `<span>` inside. No `<button>` around it. |
| Production and preview | `<button type="submit" class="button">` with the label as its text |

`button` is an example of a class. Style both elements by one class, not by the element name `button`, so they look the same. In edit mode, a form then has no submit button, and your submit handler must also return at once. For a `<details>`, draw the label and the content without `<details>` and `<summary>` in edit mode. A link (`<a>`) is safe.

### Empty fields

An empty inline field shows its label in grey, in edit mode only. The style uses the CSS selector `:empty`. The element must therefore have no child element and no white space when the value is empty. Render the element in edit mode also when the value is empty. In production, you can leave it out.

The editor also sets `display: inline-block` on an empty field. An empty heading then stands beside the next text, and empty table cells move out of their columns. Put these rules into your global stylesheet. They match in edit mode only:

```css
:is(h1, h2, h3, h4, h5, h6, p, blockquote, div)[data-vitrant-field]:empty {
  display: block;
}

:is(td, th)[data-vitrant-field]:empty {
  display: table-cell;
}

caption[data-vitrant-field]:empty {
  display: table-caption;
}

li[data-vitrant-field]:empty {
  display: list-item;
}
```

```ts
import { hasText, isEditMode, type RenderMode } from '@vitrant/core'

export function showsField(value: unknown, renderMode: RenderMode): boolean {
  return hasText(value) || isEditMode({ renderMode })
}
```

### Rich text in place

The rich text component of your adapter draws no element of its own. Put the field annotation on your wrapper around it.

An empty rich text value can still hold an empty paragraph. Then the wrapper is not empty and shows no field name. Ask `textFromDocument(value)` from `@vitrant/core`. If the result is empty after `trim()`, render the wrapper without content.

Stored content holds a rich text document. The block harness holds a plain string: it passes the `default` of the field, else its `example`, else `Sample <field key>`. `textFromDocument()` and the rich text component of your adapter take both. A string draws as paragraphs.

- Never test a rich text value with `isRichTextDocument()` alone, because the block then draws nothing in the harness and in its example image.

| Message | Cause | Fix |
| --- | --- | --- |
| `Field "<field>" of occurrence "<id>" is not an editable inline element.` | The admin found no element for an inline field, or it is locked | Add the field annotation to the element of that field |
| `Block "<type>" failed to render: <message>` | The block threw an error | Fix the block. Make it render with each value empty. |

## Slots in edit mode

Read this when a block holds other blocks.

### What the editor does

The editor sees an empty slot as an area with the text `<slot label> of <block label>`. The area takes a click while its block is selected. The empty page shows `This page has no blocks yet.` and the button **Add the first block**. An empty variant shows `This variant has no block yet.`

The editor adds a block from **Blocks**, from the quick add list, or from a drag. A place accepts only the blocks that fit there.

### The slot element

Use the slot component of your adapter for each slot. It renders no element in production. In edit mode it adds a wrapper `div`, or the tag that you give it.

A wrapper element breaks lists, flex rows, and grids. In such a layout, put the slot annotation on your own container, and tell the slot component that the container is annotated. The files of your stack show the option.

- Always render the container in edit mode when the slot is empty, because the empty area is the drop target.
- Always give an empty container a width of your own where its width comes from its content, because the editor sizes only its height.
- Always keep the visual order equal to the order of the blocks, because the drop position follows the order. Never reverse a slot with CSS.
- Always render each child that the tree holds in edit mode, because the drop position counts every child.
- Never put an element of your own between the container and the child blocks of a grid, because the layout then differs between modes.
- Never clip a slot with a fixed height in edit mode, because new blocks disappear.

The edit page gives an empty slot element `display: block` and `min-block-size: 40px`, and nothing else. In a flex row, an inline box, a floated or absolutely placed box, or a grid column that fits its content, the element has the width zero. The admin then draws no area for the slot, and the slot takes no click and no drop. Set the width on your own class, such as `.language-list:empty { min-inline-size: 8rem; }`. Render an empty container on the edit page only, so the rule does not reach a visitor.

### Slot rules in the schema

A slot definition holds `label`, `allow`, `itemType`, `min`, `max`, `require`, `addLabel`, `defaultItem`, and `start`. See [content-model.md](content-model.md#slots).

| Property | Effect in the editor | Your duty |
| --- | --- | --- |
| `label` | The text of the empty area | Write words that an editor knows |
| `allow` | The blocks that fit. A drag shows where a block goes and where it cannot. | Allow only blocks that look correct there |
| `itemType` | A repeatable list with one add button and no type choice | Draw each count from zero, with no item alone on a row, see [Look and layout](#look-and-layout) |
| `max` | A full slot takes no more blocks | Check the layout with each count from zero to `max`, not with `max` items only |
| `min`, `require` | The editor sees what is missing | Render without an error below the minimum |
| `addLabel` | The text of the add button | Name the item, such as `Add question` |
| `defaultItem` | The values of a new item | Give values that show the shape of the item |
| `start` | The blocks a new entry or a new block holds at first. The editor can change or remove them. | Render the start as a complete page or block, also with its required fields still empty |

Blocks inside a placed variant take no drop. The editor changes them in the variant.

A section style can draw fewer items than the slot holds. In edit mode, render the other items too, with the visible label **Not placed**. In production, leave them out.

## Drag and drop

Read this when your page uses pointer events, drag behaviour, or its own scroll container.

### What the editor does

- The editor drags a block on the canvas, or from **Blocks**, or from **Outline**.
- The page shows the block faded at the drop position. A line shows the position when the page cannot show the block.
- Escape, or a release outside, returns the block.
- Alt with the arrow keys Up and Down moves the selected block.
- A new block starts with the default values of its fields.

### What your frontend must do

The adapter handles the drag. In edit mode it takes the primary pointer press on a block, and it cancels each click on the page. Your handlers still run, and the event has `defaultPrevented: true`.

- Never navigate from code after a click in edit mode, because a cancelled click does not stop `location` or router calls.
- Never submit a form from a click handler in edit mode, for the same reason.
- Never stop the propagation of pointer or click events in a capture listener on the window, because the editor then gets no click.
- Never depend on a native control in edit mode, such as `details`, a checkbox, or a native drag, because the page cancels it.
- Always scroll the document, never an inner container, because the editor scrolls the window to show a new block.
- Always make a block render with only its default values, because a new block has nothing else.

A swipe carousel or a draggable map must not move in edit mode. Show its content as a list or a still image there.

## Context menu, keys, and paste

Read this when your page listens to the keyboard, the clipboard, or the right mouse button.

### Right-click menu

A right-click, the Menu key, or Shift F10 on the canvas opens the menu of the admin.

| Target | Menu |
| --- | --- |
| A block | **Open the variant** (variants only), **Insert before**, **Insert after**, **Duplicate**, **Select the parent**, **Cut**, **Copy**, **Paste after**, **Comment on this block**, **Save as variant**, **Detach** or **Detach the placement**, **Delete** or **Delete the placement** |
| An empty slot | **Add a block**, **Paste here** |
| The site header or footer | **Edit** with the name of the menu, or **Edit a menu** |

The page finds the header and the footer by `header`, `footer`, `[role=banner]`, and `[role=contentinfo]`. A `header` or `footer` inside `article`, `aside`, `main`, `nav`, `section`, or `dialog` does not count. Use these elements for the site header and footer. The admin also keeps its toolbar below the first site header.

The browser keeps its own menu in a text control and on all other areas.

### Keys and paste

The keyboard focus is often inside your page. The page then sends these keys to the admin:

| Keys | Action in the admin |
| --- | --- |
| Escape, Shift Escape | Close, or select the parent |
| Delete, Backspace | Delete the selected block |
| Ctrl S, Ctrl Z, Ctrl Shift Z, Ctrl Y | Save, undo, redo |
| Ctrl C, Ctrl X, Ctrl D | Copy, cut, duplicate |
| Ctrl K | Search, or add a link |
| Alt 1 to Alt 7 | Open a panel of the left side |

On macOS, Cmd replaces Ctrl. A paste goes to the admin too.

The page sends no key and no paste while the focus is in a text control, a `select`, a `contenteditable` element, or an inline edit. The exception is Ctrl S: it saves from there too, and an edit in progress is sent first. Ctrl Z, Ctrl Shift Z, and Ctrl Y also go to the admin from an inline edit, so undo takes back only what this person typed. The page keeps Ctrl C and Ctrl X while text is selected, so the browser copies the text. It sends no key while an input method composes, and none when your handler already called `preventDefault()`.

- Never call `preventDefault()` on these keys or on `paste` in edit mode, because the shortcut of the editor then does nothing.
- Always switch off keyboard shortcuts of your page in edit mode.

### What a paste creates

The editor copies text from a word processor or a web page, selects a block, and pastes. Headings, lists, bold, italic, links, and images come. Fonts and colours do not. More than 8 blocks or more than 3 images shows **Paste**, **Paste as plain text**, and **Cancel**.

The paste can create only blocks that your schemas can hold:

- Give pages a block with a `richtext` field that allows headings, lists, and links.
- Give pages a block with an image field, and a caption field whose key or label says that it is the caption.
- Give each other required field of these blocks a default, because the paste cannot create an invalid block.

Content that fits no block becomes a quarantine block. A quarantine block stops publishing until a person rebuilds it.

## Previews and the preview notice

Read this when you build the preview pages, the layout, or the error page.

### Preview in the editor

The editor selects **Preview**. The admin saves, and loads your real page with the draft in the canvas. The editor can click links and open menus there. The viewports **Desktop**, **Tablet**, and **Mobile** work in both modes.

The admin loads `/_vitrant/preview?token=<token>&to=<address>`. Your integration stores the token in the cookie `vitrant_preview` for 15 minutes and redirects to the address. A request shows the draft only with the cookie, and only in one of these cases:

- The request is inside a frame.
- The address is `/_vitrant/preview/<entry id>`.
- The address is in the site preview of a launch.

A normal browser tab on a live address shows the published page. A page without an address shows at `/_vitrant/preview/<entry id>`. In development, use the same host name for the admin and the frontend. `localhost` and `127.0.0.1` count as two sites for cookies.

A preview answers with `no-store` and tells robots not to index it. Never cache a preview in a proxy or a CDN, because another visitor then reads a draft. See [integration.md](integration.md#the-preview-pages).

### Share a preview link

The editor selects **More actions**, then **Share a preview link**. The editor sets **Label** and **Expires after**, from 1 day to 3 months, and selects **Create link** and **Copy link**. The link shows one time. It shows the latest draft of one page, read only. Other pages that the page lists or links show their draft only when the editor may open them, and their published version otherwise. The editor can revoke it in the site settings under **Preview**.

The person who opens it has no admin. This person sees your page only, so your page must say that it is a draft.

### The preview notice

Your layout must show a notice on every preview outside a frame. Without it, a reader takes the draft for the live site. The notice needs a link that ends the preview.

`previewStateOf(page, { baseUrl, path, insideFrame })` from `@vitrant/core` gives the data. The preview helper of your adapter calls it for you.

| Value | Type | Content |
| --- | --- | --- |
| `isPreview` | `boolean` | `true` for a preview that is not inside a frame. Show the notice then. |
| `leaveUrl` | `string` | `/_vitrant/leave-preview?to=<live address>`, below your base path |
| `issues` | list | Why the draft cannot render. The published page shows instead. |
| `viewedAs` | `string`, optional | The visitor that the editor chose with **View as** |
| `launch` | `{ name, changes }`, optional | The launch of the preview, and whether it changes this page |
| `sitePreview` | `boolean` | `true` in the site preview |

The notice must hold:

1. Text that says that this is a draft.
2. A normal link with `href` equal to `leaveUrl`, such as `Leave the preview`.
3. The text of `describeDraftIssues(issues)` from `@vitrant/core`, if `issues` is not empty.
4. The `viewedAs` text, if it exists.
5. The launch name, and whether the launch changes this page, if `launch` exists.

Use a full page load for the leave link, because the server removes the cookie. Give the notice `role="status"`. Do not let it cover the page header or page controls. Escape the issue messages and the names as text, never as HTML.

Put the notice text in the same column as the page content, with the maximum width and the side padding of your page container. Only the background uses the full width. Without this, the text starts at the screen edge and the page content starts further in.

### How a preview ends

| Cause | Answer | Code |
| --- | --- | --- |
| The reader follows the leave link | Redirect to the live page | None |
| The token expired or the editor revoked it | 403, and the cookie is removed | `preview-ended` |
| The launch ended | 410 | `launch-closed` |
| No cookie or an unknown page | 404 | None |

`vitrantPreviewEndOf(error)` from `@vitrant/core` returns the code. Read it in your error page, and write words for both cases, such as `This preview link has ended. Ask for a new one.`

### Compare with live and history

**Compare with live** puts the live page and the draft on top of each other, with a swipe or **Fade**. It frames your real pages, so framing must be allowed. It works in **Edit**. A page without a live version shows `This page has no live version yet.` In **History**, **Show on the page** renders an old version and **Restore as a new version** brings it back. Your frontend needs nothing more, but each block must still render old content.

## The site preview

Read this when your project builds links or form addresses by hand.

### What the editor does

A launch is a set of changes that goes live together. The editor selects **Preview the site**. A new tab opens the whole site with the changes of the launch. **More actions**, then **Share the preview**, creates a link with **Label**, **Expires after**, and **Opens on** for country domains. A person without the right to read every item gets **Preview** for one item.

The search in a site preview finds the live pages. A link that a person typed into text by hand leaves the preview. A link to a country on its own domain also leaves it. A launch that is live or ended has no preview.

### What your frontend must do

All pages of the site preview are below `/_vitrant/site-preview/`. They answer with `no-store`, `noindex`, and `frame-ancestors 'none'`. Your integration serves them, see [integration.md](integration.md#the-site-preview-page).

- Always resolve links with the link helpers of your adapter, because they keep the address inside the preview.
- If you build an address of your site by hand, pass it through `sitePreviewHrefOf(appBase, href)` from `@vitrant/core` while `sitePreview` is `true`.
- Apply the same rule to the `action` of each form.
- Show the preview notice on every page, also on the not-found page.
- Show the menus and the settings that the page state gives, because they are those of the launch.

| Message | Cause | Fix |
| --- | --- | --- |
| `A link names "<address>", which leaves the site preview. It must name "<address>".` | A link built by hand | Use the link helper, or `sitePreviewHrefOf` |
| `A form posts to "<address>", which leaves the site preview. It must name "<address>".` | A form action built by hand | The same fix |
| `The page <url> was not served below /_vitrant/site-preview.` | You checked a normal page | Check a site preview address |

## View as

Read this when your blocks depend on the visitor, the date, the language, or the country.

### What the editor does

**View as** shows the page as another visitor sees it:

| Control | Effect |
| --- | --- |
| **Date and time** | The moment, in the time zone of the site |
| **Language** | The language of the visitor |
| **Country** | A country, or **Global** |
| **Visitor**, **Show the page to a visitor** | Audiences and parts of experiments take effect |
| **Audience** | The visitor is in an audience |
| **Back to now** | The editor sees the page of this moment again |

The editor adds rules to a block in **Visibility** with **Add rule**: **Between two dates**, **Only in some languages**, **Only in some countries**, **Switched off by hand**, **Only for an audience**, and **Part of an experiment**. A rule decides what a visitor is shown, not what a visitor may read.

In **Edit**, a hidden block shows faded with the badge **Hidden**. **Preview** applies the audiences and experiments of the chosen visitor. It does not apply the date, the language, or the country. The notice shows the `viewedAs` text.

### What your frontend must do

- Never filter blocks by rule in your own code, because the adapter does it and edit mode must show hidden blocks.
- Always read experiment values from the block context, because the editor selects them there.
- Never read the visitor, the date, or a cookie in a block to decide content, because **View as** then cannot show it.
- If a block counts or arranges its children, count hidden children in edit mode only. A child has `hiddenBy` when a rule hides it.

See [delivery/visitor-rules.md](./delivery/visitor-rules.md#rules-about-the-visitor).

## Every Vitrant control and what your frontend does for it

Read this when you plan the blocks, and again before you say that the frontend is complete.

In the admin, the left side holds **Outline**, **Blocks**, **Checks**, **People**, **Comments**, **History**, and **Localization**. The right side shows the fields of the selected block. With nothing selected, it shows the fields of the page.

### Select and write

| Control | What the editor does | What the frontend must do | How to check it |
| --- | --- | --- | --- |
| **Edit** and **Preview** | Switches between the edit page and the real page | Allow the admin to frame both | Both modes show the page |
| **Outline** | Selects and moves blocks in a tree | Annotate each block, and scroll the document | A click in the tree scrolls to the block |
| Selection and **Select the parent** | Clicks a block, then goes to the block around it | Annotate the outer element of each block | Nested blocks show their own outlines |
| Toolbar **Configure**, **Duplicate**, **Delete**, **More actions**, drag handle | Acts on the selected block | Keep the block root with a size, and give a short block room, see [The toolbar of a short block](#the-toolbar-of-a-short-block) | The toolbar sits at the block and covers no text |
| Typing in place | Changes text on the page | Annotate each inline field element | Type, finish, and see no jump |
| Rich text **Link** and formatting | Formats text in the panel | Render all node types with the rich text component, and style them | Add a heading, a list, a quote, and a link |
| Undo and redo | Takes a change back | Render only from the given values, never from a stored copy | Undo shows the old content |

#### The toolbar of a short block

The toolbar of the selected block is about 40 px high. The admin puts it above the block when that space holds no other block, no inline field of the selected block, and no empty slot. Else it puts it below the block on the same terms. Else it draws the toolbar inside the block, at its top right corner.

A short block between other blocks, such as a table row or a link in a menu, gets the toolbar inside. The toolbar then covers the text of the block, and a click on that text can press **Delete**.

- Always check the second click on every short, tightly packed block, because this is where the toolbar lies.
- Give such a block at least 48 px of space above its text on the edit page only, with a class of your own that your component sets in edit mode.
- The editor can also select the block in **Outline** and change its fields in the panel.

### Blocks and layout

| Control | What the editor does | What the frontend must do | How to check it |
| --- | --- | --- | --- |
| **Blocks** | Adds a block from a list in categories | Give each block a label, a category, and guidance. Mark helper blocks as `internal`. | Each block has a clear name |
| **About** and example images | Reads when to use a block | Serve each example image below the frontend origin, or by `https` | The image loads in the admin |
| **Insert before**, **Insert after**, quick add | Adds a block at a position | Render a new block from its defaults | Add each block one time |
| Drag and drop | Moves blocks | Keep the visual order equal to the block order | Move a block in each slot |
| **Cut**, **Copy**, **Paste after**, **Paste here** | Moves content between places and pages | Render each block in each slot that allows it | Paste a block into another slot |
| **Save as variant**, **Open the variant**, **Detach**, **Delete the placement**, **Variants** | Reuses one piece of content on many pages | Declare nothing. Do not depend on the parent element of a block. | A placed variant looks like the original |
| **Visibility**, **Add rule** | Hides a block by rule | Never filter in your own code | The block is faded with **Hidden** |
| **Hide on** (a `visibility` field) | Hides a block on **Desktop**, **Tablet**, or **Mobile** | Hide with CSS media queries in production only | The canvas marks the block, the live page hides it |
| **Section style**, **Arrange my items**, **Not placed** | Selects how a section arranges its items | Declare the styles in the manifest and draw each one, see `sectionStylePlan` from `@vitrant/core` | Try each style with few and many items |
| Layout and design fields, **Design** section | Selects columns, spacing, and colour scheme | Offer fixed choices as `enum` fields, and render each value | Each choice changes the page |
| Collection fields **What to list**, **Order**, **How many to show**, pinned items, **Period**, **Leave out this page** | Fills a list block from a collection | Draw zero, one, and many items, and items without an image | Select a query with no result |
| Reference field | Selects one entry to show in a block | Draw the resolved entry, and draw correctly when it is empty or not published, see [content-model.md](content-model.md#collections-listings-and-references) | Clear the field, then select an entry |
| **New page**, its arrow **More to create**, and the template choice | Creates a page, or a menu, a file download, or other content, from a template | Render each template, also without blocks | Create one page of each template |
| **Desktop**, **Tablet**, **Mobile** | Sets the canvas width to 1280, 820, or 390 px | Use responsive CSS. Set `canvasWidth` in the manifest if the design needs it. | No horizontal scroll at any width |

The `canvasWidth` default is 1280, and the range is 320 to 3840. The canvas frame has this real width, and the admin only scales it down.

A `visibility` field holds a list of `desktop`, `tablet`, and `phone`. A common form, with example breakpoints:

```html
<style>
  @media (max-width: 39.99rem) { [data-hide-on~='phone'] { display: none; } }
  @media (min-width: 40rem) and (max-width: 63.99rem) { [data-hide-on~='tablet'] { display: none; } }
  @media (min-width: 64rem) { [data-hide-on~='desktop'] { display: none; } }
</style>
<section data-hide-on="phone tablet">Offer</section>
```

In edit mode, do not set the attribute that hides, because the editor must still select the block.

### Pictures, media, tables, embeds, and forms

| Control | What the editor does | What the frontend must do | How to check it |
| --- | --- | --- | --- |
| Image field, **Replace file** | Selects or replaces a picture | Use the image helper of your adapter. Never build an asset address. | The picture shows in **Edit** and live |
| **Focal point and crops**, **Focal** | Marks the important part | Apply `focal` with `object-position` through a custom property | Move the point and see the crop follow |
| **Edit photo** | Crops or turns a picture. The canvas shows the unsaved photo while the dialog is open, and **Cancel** puts the saved photo back. | Keep no copy of the old address. Put the field annotation of the image field on the element that shows the picture, see [Annotations](#annotations). | In the dialog, **On the page** shows the picture in its frame and not the message `The page does not mark this picture.` A visitor sees the change after publish. |
| **Alt text**, **Decorative**, **Suggest alt text** | Describes a picture | Render the `alt` that the helper gives, also when it is empty | Read the `alt` in the page source |
| **Use the <language> picture**, for example **Use the German picture** | In a translation, takes the picture of the page that it was translated from. The label names the language of that page. | Render the reference that the content holds | Change the language and look |
| File field | Offers a download | Use the link helper, and show the file name | The file downloads |
| Table field, spreadsheet paste | Writes a table | Use the table component of your adapter. Let columns wrap, then scroll inside a box, with the caption outside it, see [Wide tables](#wide-tables). | Paste cells from a spreadsheet, and look at 390 px |
| Embed field, **Settings**, **Embeds**, **Only these** | Adds a video, map, or player | Use the embed helper. Show the consent button, and add the frame only after consent. | No request to the provider before consent |
| A block of type `form` with input blocks inside it, or a block of type `newsletter` | Builds a form from inputs, also inside layout blocks, and selects where messages go | Draw each input from its value, send with `submitVitrantForm`, do not send in edit mode, show the message in edit mode | Publish, send one message, and receive it |
| Chart, table summary | Writes a text for the data | Show the summary near the chart | The summary shows |

The image helper returns `attributes` (`src`, `srcset`, `sizes`, `alt`, `width`, `height`, `loading`, `decoding`), and optionally `placeholder` and `focal`. The `focal` values `x` and `y` go from 0 to 1. A width outside the allowed widths gets the answer 400 `width-not-allowed`. See [delivery/rendering.md](./delivery/rendering.md#rendering-helpers). Draw something correct for a missing image too: the editor often adds the block before the picture.

The embed helper returns a `state` of `unknown`, `consent`, or `granted`, a `label`, an `aspect`, and `grant()`. Use its `frame` attributes only when the state is `granted`. The providers are YouTube, Vimeo, Google Maps, OpenStreetMap, CodePen, and Spotify.

A form block sends with `submitVitrantForm` and reads the values with `readFormValues`, both from `@vitrant/core`. `readFormValues` includes the hidden field against spam. A form without a destination blocks publishing. A block with a `form-input` field outside a form blocks it too, and so does a form inside another form. The editor adds destinations under **Settings**, the site, **Forms**, and tests them with **Send test**. See [delivery/forms.md](./delivery/forms.md#forms).

In edit mode, an input without a name, and an input that repeats the name of an earlier input, draw a notice for the editor. Outside edit mode they draw nothing. The editor edits the label and the field name of an input in the props panel. Keep field names and choice values stable when you translate a form.

### Links, headings, menus, and site settings

| Control | What the editor does | What the frontend must do | How to check it |
| --- | --- | --- | --- |
| Link field: **Page**, **File**, **Web address** | Selects a target | Render the `href`, `external`, and `rel` of `context.resolveLink`. Render no link when it returns nothing. | Follow each link in **Preview** |
| **Heading** and **Top of the page** in a link | Links to one heading | Set `id` on each heading from `context.headings` | The link scrolls to the heading |
| Heading level and the outline | Selects a level | Render the heading element of that level | **Checks** has no heading warning |
| **Menus**, **New menu** in the arrow beside **New page** | Edits the header and footer navigation | Read menus with the menu helper, offer a **Menu** button on phones, draw empty and nested menus | Right-click the header, edit, and publish |
| **Settings**, **Name, logo and contact**, **Page shown**, **Publish settings**, **Put back the live settings** | Changes the site name, logo, contact data, and other site values | Declare a template of kind `settings`, read it everywhere, and write no such value in code | The settings preview shows each change |
| Page fields and search fields, **Draft search metadata** | Writes the title, description, and robots value | Render the head from the page, see [delivery/head-and-search.md](./delivery/head-and-search.md#the-head-of-a-page) | Read the head in the page source |
| **Site search** settings: **Off**, **Published index**, **Server index** | Selects how visitors search | Serve a results page and a search box, see [delivery/head-and-search.md](./delivery/head-and-search.md#site-search) | A published page is found, a `noindex` page is not |

For a heading anchor, find the entry of `context.headings` with the same `occurrenceId` as your block, or else the same `nodeId`. Each entry holds `nodeId`, `occurrenceId`, `anchor`, `level`, and `text`. The address of an anchor is set when the page is published and stays when the editor changes the heading.

A site without a settings template shows `The website of this site declares no settings. A developer adds a template of kind settings to its manifest.` Before the first release with the template, it shows `These settings are not ready yet. They appear after your developer's next release.` All settings are public, so never declare a secret there. See [content-model.md](content-model.md#frontend-settings) and [content-model.md](content-model.md#menus).

Vitrant does not offer **Site Design** for a site with its own frontend. Your code holds the design.

### Languages and countries

| Control | What the editor does | What the frontend must do | How to check it |
| --- | --- | --- | --- |
| **Localization**, **Add translation**, **Start with**, **Create translation**, **Draft with AI** | Creates a page in another language | Take all visible words from content or settings, never from fixed text in one language | Open the translation in the canvas |
| **Up to date**, **Out of date**, **Not translated**, **Mark as up to date**, **To check** | Follows the state of translations | Nothing more | The states show in **Localization** |
| **Join the blocks**, **Leave out of <language>**, **Show in <language>** | Keeps the blocks the same in every language of a page, and hides a block in some languages | Nothing more | The page of each language shows its own blocks |
| **Translate automatically** | Translates a changed text into the other languages | Nothing more | A language page shows the new text |
| **Heading anchors**, **Rename** | Changes an anchor address | Set `id` from `context.headings` | A link to the anchor works |
| Language and country switch on the site | Lets visitors change | Build it from `languageVersions` and `countryVersions` of the page, not from guessed addresses | A page without a translation has no dead link |
| **Create a version for**, **Not in**, **Only some countries**, **Use the Global page again** | Varies or limits a page per country | Never build country addresses by hand | Open the page with a country in **View as** |

Format dates, numbers, and prices with the `locale` of the page. See [delivery/languages-countries.md](./delivery/languages-countries.md#languages) and [delivery/languages-countries.md](./delivery/languages-countries.md#countries).

### Publishing and addresses

| Control | What the editor does | What the frontend must do | How to check it |
| --- | --- | --- | --- |
| **Publish**, **Approve and publish**, **What will change**, **Shows on**, **Also goes live** | Makes the draft live | Revalidate cached pages, see [delivery/modes-and-caching.md](./delivery/modes-and-caching.md#cache-headers-and-revalidation) | The live page changes |
| **Publish later** | Sets a time to publish or unpublish | The same as above | The page changes at the time |
| **Unpublish**, **Not-found page** | Takes a page off the site | Answer 404 with the not-found page of the site | Open the old address |
| **Change path**, **Set path**, **Redirects**, **Add a redirect**, **Import CSV** | Moves a page | Serve redirects, see [delivery/pages.md](./delivery/pages.md#redirects) | The old address redirects |
| Files at their own address: **Download name**, **Open in the browser**, **Download**, **Delivery** | Publishes a file at a path | Serve file routes, see [integration.md](integration.md#file-routes-and-the-file-base) | The file opens at its path |
| **Change frontend**, **Frontend and delivery** | Connects a build and selects the delivery mode | Push the manifest from your build. A prerendered page changes after the next build. | The site shows the new blocks |

A prerendered site does not show a publish until the next build. Tell the project owner this when you select static output. See [delivery/modes-and-caching.md](./delivery/modes-and-caching.md#static-generation).

### Checks and work with other people

| Control | What the editor does | What the frontend must do | How to check it |
| --- | --- | --- | --- |
| **Checks**, margin notes, **Show the link**, **Add alt text**, **Publish anyway** | Reads and fixes problems | Declare the semantics of fields, see the next section | Each finding is true |
| **Link checks**, **Check against the brand guide** | Reviews links and words | Keep links as link fields, not as text | A broken link is reported |
| **People** and presence | Sees colleagues, their selections, and their carets | Do not remove elements with `data-vitrant-cursor` or `data-vitrant-frame-layer` attributes | Open the page in two sessions |
| **Comments**, **Comment on this block**, **Reply**, **Resolve**, **Go to the field** | Discusses a block or a field | Annotate blocks and fields | A comment mark sits at the block |
| **History**, **Show on the page**, **Restore as a new version** | Looks at old versions | Render old content without errors, also with fields that are missing | Show an old version |
| Block budgets (no control in the admin) | Nothing | Declare `budget` with `justification` in the schema | The build check passes |

### Previews, launches, and audiences

| Control | What the editor does | What the frontend must do | How to check it |
| --- | --- | --- | --- |
| **Share a preview link** | Shows a draft to a person without an account | Show the preview notice with the leave link | Open the link in a private window |
| **Compare with live** | Compares draft and live | Allow framing of pages | Both versions show |
| **Edit launch version**, **Leave launch**, **Rebase** | Changes pages inside a launch | Nothing more | The canvas shows the launch version |
| **Preview the site**, **Share the preview** | Walks through the whole site of a launch | Resolve all links with the helpers | No link leaves the preview |
| **View as** | Looks as another visitor | Read experiments from the block context | Each audience shows its content |
| **Audiences and experiments** | Defines visitor groups. An experiment splits only the visitors who give consent | Use the decisions of the page, see [delivery/pages.md](./delivery/pages.md#the-decisions-of-a-page). Show your own cookie banner and give the answer to your server, see [delivery/visitor-rules.md](./delivery/visitor-rules.md#consent) | With consent, the experiment part changes the page. Without it, the first part shows |

Badges on the canvas tell the editor about a block: **Variant**, **Conditional**, **Hidden**, **Hidden on** a device, **Unknown block**, and **Failed**. **Unknown block** means that the content has a block that your build does not have. Never remove a block type while content uses it, see [content-model.md](content-model.md#schema-changes).

## Look and layout

Read this when you write the styles of your blocks and pages, and before you say that the frontend is complete.

### Who decides the look

This documentation gives no default style. The design of the user decides the colours, the fonts, the spacing, and the look.

- When the user gave no design, ask the user before you write any styling. Never invent a design, because it can conflict with the design that the user has.
- Never copy a colour, a font, a width, or a layout from a sample. The CSS of a sample holds what a function needs. A name that starts with `--your-` stands for a value of the design, and a comment `your styles here` marks the place of your styles. Each other size and class name is an example.
- Never use **Site Design** or its design tokens, because they are for the theme library only. Your code holds the design.
- Let the editor choose between arrangements that you draw: layouts, section styles, and design field types, see [content-model.md](content-model.md#layouts-and-section-styles) and [content-model.md](content-model.md#design-field-types).

### What Vitrant needs from your layout

| Rule | Reason | Detail |
| --- | --- | --- |
| Draw the site header in a `header` element and the site footer in a `footer` element, outside the blocks | The admin finds them by these elements | [Right-click menu](#right-click-menu) |
| Give the element that holds the blocks at least 240 px, on the edit page only | The box of an empty page covers the footer. On a live page, the height leaves an empty band. | [The edit frame](#the-edit-frame) |
| Give a short, tightly packed block 48 px above its text, on the edit page only | The toolbar covers the text | [The toolbar of a short block](#the-toolbar-of-a-short-block) |
| Keep the visual order of a slot equal to the order of its blocks, and give an empty slot a width | The drop position follows the order, and a slot without a width takes no block | [The slot element](#the-slot-element) |
| Never make the look of a block depend on its parent element | The editor puts the block into other slots and into variants | [Blocks and layout](#blocks-and-layout) |
| Apply **Hide on** with media queries, in production only | The editor must select the block | [Blocks and layout](#blocks-and-layout) |
| Draw no overlay, intro animation, or moving content in edit mode | It covers or moves what the editor selects | [What differs from the production render](#what-differs-from-the-production-render) |
| Draw a button label with two markups | A typed space presses a button | [The element of an inline field](#the-element-of-an-inline-field) |

### Layouts that fit any content

The editor changes the content after you finish. Check each case of this table, not the sample content only.

| Case | What your frontend does | Reason |
| --- | --- | --- |
| A slot with each count from zero to `max`, or to many without `max` | No item stands alone on a row beside empty space. A grid that fits 3 and 6 items must also look correct with 4 and 5. | The editor adds and removes one item at a time |
| A slot with no item, on a live page | Leave out the container, and leave out a section with nothing to show | An empty container with a margin leaves a gap |
| Each section style and each layout, with few and with many items | Draw the style that `sectionStylePlan` returns. It returns the `fallback` style for fewer items than `min`, and puts items above `max` in `notPlaced`. | The editor can select a style before the items exist |
| An optional field that is empty, on a live page | Draw no element for it, so that no gap and no empty band stays | A margin or a padding of an empty element still takes space |
| A long word, or a longer translation, such as a German compound word | Let text wrap between words. Never break a word in a heading, button, label, or link. Select a type size at which a long word fits at 360 px. | Translated words are often longer than the sample words |
| A picture of any aspect ratio | Give the picture a box of your ratio with `object-fit: cover`, and set `object-position` from the `focal` point of the image helper | The editor selects any picture and marks the important part |
| A table of any width | See [Wide tables](#wide-tables) | The editor adds columns |
| A window of 360, 390, 768, 1024, 1280, 1440, and 1920 px | The page does not scroll horizontally | Phones, tablets, and desktops use these widths |
| The server HTML and the hydrated page | Both have the same layout. Select it with CSS, never with the window size in code. | A layout shift moves what the visitor reads |
| A visitor who sets `prefers-reduced-motion` | Stop the motion. For each visitor, the final state of an animation is always visible. | Content that waits for an animation can stay hidden |
| The not-found page and the error page | Give a way on: a link to the home page, and a link to the search results page when the site has search | A text such as `search the site` without a link is a dead end |

The site has search when `search.mode` of the public configuration is not `off` and `search.resultsPath` has a value. Build both addresses with the helpers of your adapter, not as fixed text.

A published 404 entry draws with your page layout, and the editor writes its content. So keep the link to the home page, and the way to the search, in your header too.

### Wide tables

The editor decides the number of columns and rows and the length of each cell. A table has no maximum, so one table can hold thousands of rows.

1. Let the columns wrap first. Set no `min-width` on the table and no `white-space: nowrap` on its cells.
2. Put the table into its own box with `overflow: auto` and a maximum height. The box scrolls only when the table cannot fit, and the page does not scroll sideways.
3. Draw the caption outside that box, because a caption inside it scrolls away. The table component of your adapter draws the caption inside the table. So draw the caption yourself, and give the component the value without it: `{ columns: table.columns, rows: table.rows }`.
4. Show that the box scrolls, for example with a mark at the side that hides more columns. The design of the user decides how this sign looks.

```html
<figure class="table-figure">
  <figcaption>Prices</figcaption>
  <div class="table-scroll" tabindex="0">
    <table>...</table>
  </div>
</figure>
```

```css
.table-scroll {
  max-height: min(40rem, 80vh);
  overflow: auto;
  scroll-padding: 7rem 0.5rem 0.5rem;
  /* your styles here: the sign that more columns follow */
}

.table-scroll th,
.table-scroll td {
  vertical-align: top;
}

.table-scroll th {
  position: sticky;
  top: 0;
  background: Canvas;
}
```

The `th` rule keeps the column names in view while a long table scrolls, and `vertical-align` keeps the name of a tall row at its top. `scroll-padding` keeps a focused link below the column names: make its first value at least as large as they are high. `7rem` covers two or three lines.

A browser gives `figure` a margin at each side. Set that margin from your design, so that the table keeps its width at 390 px.

In the editor, a table with more than 200 rows arrives in parts: the first rows at once, then the rest. The table components of the adapters do this, and a table that your own markup draws arrives in one piece. The live site and the previews draw the whole table.

- Always count from the value, for example `table.rows.length`, because the elements on the canvas are not all there at first.
- Never measure or change the rows of such a table with your own script in edit mode, because more rows follow.
- Never set `display` on `table`, `thead`, `tbody`, or `tr` with `!important`, because the editor lays out each part of a long table alone.

Verify: at 390 px, a table with three short columns does not scroll. A table with eight columns scrolls inside its box, shows your sign, and keeps its caption in place. A table with 200 rows scrolls inside its box and keeps its column names in view.

## Quality rules that editors see

Read this when you write block schemas, or when **Checks** shows a warning that you think is false.

The editor sees findings in **Checks**, beside blocks, as a count on a block, in the publish window, and as a mark beside the page in **Pages** and in **Lists**. A site sets each rule to error, warning, or off. In strict mode an error stops publishing with `Publish stopped` and `Nothing was published`. **Publish anyway** needs a reason, and it never passes a render error.

The rules read the content and the declarations of your manifest. They do not read your HTML. If your HTML differs from the declarations, the findings are false. Declare `semantics` roles on fields: `heading`, `summary`, `caption`, `alt`, `decorative`, `media`, `primaryLink`, `body`, and `none`. For a heading, also declare `level` or `levelField`.

| Rule | What causes it | Fix, or how to avoid a false warning |
| --- | --- | --- |
| `heading-level-skipped` | A level jumps, as from 2 to 4 | Declare the real level that you render. Let the editor select a level only where the choice is useful. |
| `image-missing-alt` | An image without alt text and not **Decorative** | The editor adds text. Render decorative images with an empty `alt`. |
| `decorative-image-described` | A decorative image with a caption that describes it | The editor clears one of the two |
| `link-text-not-descriptive`, `link-text-ambiguous` | Link text such as `read more`, or one text for two targets | Give link text its own field. Do not default it to `Read more`. |
| `embed-missing-title` | An embed without a title | Offer a title field |
| `table-missing-header` | A table without a header row | Give new tables a header |
| `table-too-long-for-website` | A table over 500 rows, over 50 columns, or with over 2000 characters in a cell or a column name, when the manifest does not declare `frontend.longTables` | Update the Vitrant packages and build the frontend again |
| `chart-summary-missing` | A block with a table field and an empty text field `summary` | Show the summary near the chart |
| `seo-title-missing`, `seo-title-too-long`, `seo-description-missing`, `seo-description-too-long`, `seo-duplicate-*` | Search fields: the limits are 60 and 155 characters | The editor writes them |
| `canonical-conflict` | Two pages claim one canonical address | The editor changes one |
| `internal-link-unpublished`, `internal-link-unavailable`, `outbound-link-failing` | A link to a page that visitors cannot open | The editor fixes the link |
| `entry-unreachable` | No menu and no page links to the page | Use link fields and menus, not addresses in code |
| `form-field-name-duplicate` | Two fields of one form with one name | The editor renames one |
| `hero-not-first` | A block with `purpose: 'hero'` is not first | Set `purpose` on hero blocks, and `notice` on bars above them |
| `block-hidden-everywhere` | A `visibility` field hides on all devices | The editor changes it |
| `space-next-to-colour`, `column-too-narrow` | Spacing and column choices that look wrong | Use the field names that the rules read, see [content-model.md](content-model.md#layouts-and-section-styles) |
| `section-style-under-count`, `section-style-over-count`, `section-style-tiles-same-weight` | The items do not fit the section style | Declare correct counts for each style |
| `page-content-missing`, `document-accessibility-unknown` | A page without its main content, or a document without a statement | The editor adds it |

The render of a draft also reports problems. Examples are `unknown-block-type`, `unresolved-reference`, `asset-missing`, `link-target-missing`, `link-target-unpublished`, `form-destination-missing`, `input-outside-form`, `nested-form`, `quarantine-block`, and `migration-failed`. Each message names the cause. `heading-anchor-unpinned` is a warning that tells the editor which anchor address a heading gets. `record-missing` is a warning when the source of a record no longer has it, and `record-source-unanswered` is a warning when the source does not answer in time or no extension offers it. Neither one stops a publish.

Block budgets are limits that you declare in the schema with `budget` and `justification`. The admin does not show them. See [content-model.md](content-model.md#lint-budgets-and-ci-checks).

## Verify your frontend

Read this when you think that the frontend is complete.

### Step 1: check the manifest

Save this file as `lint-manifest.ts` in your project:

```ts
import { readFileSync } from 'node:fs'
import { formatLintReport, lintBlocks, lintManifest } from '@vitrant/devkit'

const file = process.argv[2]
if (file === undefined) {
  throw new Error('Give the path of the manifest JSON file.')
}
const report = lintManifest(JSON.parse(readFileSync(file, 'utf8')))
console.log(formatLintReport(report))
process.exitCode = lintBlocks(report) ? 1 : 0
```

```bash
node lint-manifest.ts path/to/manifest.json
```

Expected result: exit code 0, so no errors. Fix each warning too, or write down why you keep it. See [content-model.md](content-model.md#the-manifest) for the manifest file.

### Step 2: check the rendered pages

Save this file as `check-page.ts`:

```ts
import { adapterMarkupProblems, previewNoticeProblems, sitePreviewProblems } from '@vitrant/devkit/conformance'

const [mode, address] = process.argv.slice(2)
if (address === undefined || !['live', 'preview', 'site-preview'].includes(mode ?? '')) {
  throw new Error('Use: node check-page.ts <live|preview|site-preview> <address>')
}

let url = new URL(address)
let response = await fetch(url, { redirect: 'manual' })
const cookies = new Map<string, string>()
for (let hop = 0; hop < 5 && response.status >= 300 && response.status < 400; hop += 1) {
  for (const cookie of response.headers.getSetCookie()) {
    const [pair = ''] = cookie.split(';')
    cookies.set(pair.slice(0, pair.indexOf('=')), pair)
  }
  url = new URL(response.headers.get('location') ?? '/', url)
  response = await fetch(url, { redirect: 'manual', headers: { cookie: [...cookies.values()].join('; ') } })
}
const html = await response.text()

const problems =
  mode === 'live'
    ? adapterMarkupProblems(html)
    : mode === 'preview'
      ? previewNoticeProblems(html, url.href)
      : sitePreviewProblems(html, url.href)

if (!response.ok) {
  console.log(`${url.href} answered ${response.status}.`)
}
for (const problem of problems) {
  console.log(problem)
}
process.exitCode = response.ok && problems.length === 0 ? 0 : 1
```

| Command | Address | Expected result |
| --- | --- | --- |
| `node check-page.ts live <address>` | Each kind of live page | No output |
| `node check-page.ts preview <link>` | A link from **Share a preview link** | No output |
| `node check-page.ts site-preview <link>` | A link from **Share the preview** of a launch | No output |

A preview link holds a token. Do not write it into a file, a commit, or a log.

| Message | Cause | Fix |
| --- | --- | --- |
| `<tag> carries the attribute "data-vitrant-...".` | An annotation in production | Use the annotate helpers |
| `<tag> carries the class "vitrant-...".` | A class with the prefix `vitrant-` | Rename the class |
| `<tag> carries the inline style "...".` | An inline style that is not a custom property | Move it to CSS. For an element of your own that needs it, pass `{ styleAllowedOn: ['<class>'] }`. |
| `The preview render has no link to /_vitrant/leave-preview?to=<path> on the origin of the page, so a reader takes the draft for the live site.` | No preview notice | Add the notice to the layout |

Check the language attributes of pages with `pageLanguageProblems(html, { locale, canonical, hreflang?, alternates? })` from `@vitrant/devkit/conformance`. `canonical` is the absolute address of the canonical link. `hreflang` is the tag of the page's own alternate link when it differs from `locale`, such as for a country. `alternates` is a list, `{ hreflang: string; href: string }[]`, with one item for each alternate link that the page must have.

### Step 3: check each block alone

Open `/_vitrant/harness?block=<type>` on the development server. The harness is a development page. The files of your stack say when a production build serves `/_vitrant/harness` too. It renders one block with sample values and the full editing behaviour, without Vitrant. A `text` or `richtext` field gets a plain string, see [Rich text in place](#rich-text-in-place). A repeatable slot gets three items (fewer when its `max` is lower, more when its `min` is higher), a query gets three entries, and a required reference gets one entry. An optional reference stays empty. Internal blocks are not in the list.

Expected result for each block: it renders, it has no console error, and each inline text accepts typing.

### Step 4: check in the admin

Do these steps in a browser at 1440 by 900. Use a development site and a test page, and delete the page at the end. Steps 17 and 18 change a live site, so ask the owner of the site before you do them there. Do not publish test changes of settings or menus.

| Step | Action | Expected result |
| --- | --- | --- |
| 1 | Open the page in the admin | The canvas shows the page with header and footer. No notice shows. |
| 2 | Add each block from **Blocks** | Each block appears, and each is visible or has a placeholder |
| 3 | Click each block | The outline matches the block |
| 4 | Click each visible text | It accepts typing, or its field opens in the panel |
| 5 | Clear each text | The field name shows in grey |
| 6 | Type two lines into each multiline text | Both lines show |
| 7 | Add, move, and delete items in each slot, down to zero | The empty slot stays a drop target |
| 8 | Drag a block to another position | The faded block shows at the target |
| 9 | Click links, buttons, tabs, and forms in **Edit** | Nothing navigates or sends. Hidden panels are visible. |
| 10 | Right-click a block, an empty slot, and the header | The admin menu shows |
| 11 | Press Ctrl Z with the focus in the canvas | The last change goes back |
| 12 | Switch to **Tablet** and **Mobile** | No horizontal scroll, and no cut words |
| 13 | Switch to **Preview** and click links | The pages work with the draft |
| 14 | Change a frontend setting under **Name, logo and contact**, and change a menu in the menu editor | The preview of the settings shows the setting, and the menu editor shows the menu. A page shows the published menu until you publish the menu. |
| 15 | Add a picture, move its focal point, and write alt text | The crop and the `alt` follow |
| 16 | Open **Checks** | Each finding is true |
| 17 | Select **Publish**, and open the live page | The live page equals the preview, without annotations |
| 18 | Change the path of the page, and publish | The old address redirects |
| 19 | Open the site in every language and every country of the site, as the site settings list them | Content, menus, switches, dates, numbers, and currencies are correct. A language without words of your own shows the words of the default language. |
| 20 | Read each heading, button, label, and menu link at 360, 390, 768, 1024, 1280, 1440, and 1920 px, and search your CSS for `break-all` and `anywhere` | No word breaks inside them at any width from 360 px to 1920 px. They have no `word-break: break-all` and no `overflow-wrap: anywhere`. Set `hyphens: auto` only on body text in a language that needs it, with a `:lang()` selector such as `:lang(de)`. Never set it on a heading, button, label, or link. |
| 21 | Fill each slot with each count up to its maximum, clear each optional field, look at each table at 390 px, and open an unknown address | Each case is correct as [Look and layout](#look-and-layout) says |

Then open the browser console on the edit page and the live page. Expected result: no errors and no hydration warnings.
