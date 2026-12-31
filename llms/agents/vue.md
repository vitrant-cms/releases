# AGENTS.md

This project is a website frontend for Vitrant. It uses Vue 3 and Vite without Nuxt, and `@vitrant/vue`. Editors change the content in the Vitrant admin, and this code draws it. The documentation of the installed version is in `node_modules/@vitrant/vue/llms/`. Read the section of your task before you work on Vitrant code, and do not rely on what you know about other CMS products. The package code is minified. The documentation and the `.d.ts` types are the sources.

In the index, `#name` is a heading of the file. Search for it and read that section.

Read the Docker setup in `llms/core/overview.md` of the installed adapter before you start the local CMS.

## Where to read

- Start, words: `node_modules/@vitrant/vue/llms/vue.md#what-you-build`, `node_modules/@vitrant/vue/llms/core/overview.md#words`
- Setup, environment variables: `node_modules/@vitrant/vue/llms/vue.md#set-up-the-project`, `node_modules/@vitrant/vue/llms/vue.md#environment-variables`
- The server, pages, edit view, preview notice: `node_modules/@vitrant/vue/llms/vue.md#the-page-and-the-edit-frame`, `node_modules/@vitrant/vue/llms/vue.md#what-you-build-yourself`
- A new block: `node_modules/@vitrant/vue/llms/vue.md#write-a-block`, `node_modules/@vitrant/vue/llms/core/content-model.md#block-schemas`
- Each field type: `node_modules/@vitrant/vue/llms/core/content-model.md#field-types`
- Slots, inline fields: `node_modules/@vitrant/vue/llms/vue.md#a-block-with-a-slot`, `node_modules/@vitrant/vue/llms/core/editing.md#inline-editing`, `node_modules/@vitrant/vue/llms/core/editing.md#slots-in-edit-mode`
- Rich text, images, links: `node_modules/@vitrant/vue/llms/vue.md#a-block-with-rich-text`, `node_modules/@vitrant/vue/llms/vue.md#a-block-with-text-an-image-and-a-link`, `node_modules/@vitrant/vue/llms/core/delivery/rendering.md#rendering-helpers`
- Tables, embeds, forms: `node_modules/@vitrant/vue/llms/vue.md#tables`, `node_modules/@vitrant/vue/llms/vue.md#embeds`, `node_modules/@vitrant/vue/llms/vue.md#forms`
- Templates, collections, lists: `node_modules/@vitrant/vue/llms/vue.md#templates-menus-settings-and-collections`, `node_modules/@vitrant/vue/llms/core/content-model.md#templates`
- Menus, settings, header, footer: `node_modules/@vitrant/vue/llms/vue.md#menus`, `node_modules/@vitrant/vue/llms/vue.md#settings`, `node_modules/@vitrant/vue/llms/vue.md#header-and-footer`
- Layouts, section styles: `node_modules/@vitrant/vue/llms/core/content-model.md#layouts-and-section-styles`
- Languages, countries: `node_modules/@vitrant/vue/llms/vue.md#languages-and-countries`
- Previews, View as: `node_modules/@vitrant/vue/llms/vue.md#previews`, `node_modules/@vitrant/vue/llms/core/editing.md#view-as`
- Search, files, redirects, head, sitemap: `node_modules/@vitrant/vue/llms/vue.md#search-files-redirects-and-the-head`
- Record sources, form destinations: `node_modules/@vitrant/vue/llms/vue.md#record-sources`, `node_modules/@vitrant/vue/llms/vue.md#form-destinations`
- Build a standalone extension in any language: `node_modules/@vitrant/vue/llms/core/extensions.md`
- Delivery modes, cache, webhook: `node_modules/@vitrant/vue/llms/vue.md#delivery-modes-and-caching`
- Audiences, experiments: `node_modules/@vitrant/vue/llms/vue.md#rules-about-the-visitor`
- Several sites: `node_modules/@vitrant/vue/llms/vue.md#several-sites`
- Build, manifest push, CI: `node_modules/@vitrant/vue/llms/vue.md#build-manifest-and-ci-checks`
- Change a schema that has content: `node_modules/@vitrant/vue/llms/core/content-model.md#schema-changes`, `node_modules/@vitrant/vue/llms/core/content-model.md#the-promotion-gate`
- Deploy: `node_modules/@vitrant/vue/llms/vue.md#deploy`
- Verify, troubleshooting: `node_modules/@vitrant/vue/llms/vue.md#verify-your-frontend`, `node_modules/@vitrant/vue/llms/vue.md#troubleshooting`
- Look and layout: `node_modules/@vitrant/vue/llms/core/editing.md#look-and-layout`
- Signature of a name: `node_modules/@vitrant/vue/llms/vue.md#api-reference`

## Rules

- Always make each visible text, image, and link a field of a block, a template, the settings, or a menu, because an editor cannot change a value in code. Only your own interface words, such as `Leave preview`, stay in your words module.
- Never write the name, logo, phone, address, email, opening hours, social links, or footer line of the business into code. Read them from the settings or a menu, because the editor changes them there.
- Never write styles without a design from the user, because the documentation gives no default style. Ask for the colours, fonts, spacing, and look first, and for the facts you do not have. Never copy a name, text, colour, font, width, menu key, cookie name, or address from a sample or an example extension.
- Always read the site in the admin before you write the configuration: **Site id**, **Frontend id**, **Site address**, **Path of the not-found page**, **Site search**, **Embeds**, the menus, and the settings. Use those values, and ask when you cannot see them.
- Never override in code or environment what the admin sets, such as `VITRANT_SITE_URL` or `requires.embedProviders`, unless the owner asks, because the admin setting then stops working.
- Always write `label`, `description`, `example`, and `default` for this customer's business, because editors read them. Give no `default` to a settings field that holds a fact.
- Never decide consent yourself, and run no experiment without it. Connect the banner or consent tool of the site as `node_modules/@vitrant/vue/llms/vue.md#consent-for-experiments` says.
- Never import `@vitrant/vue/nuxt`, because this project has its own server.
- Always spread `annotate()` on the root element of a block, because the editor cannot select the block without it.
- Never add markup that exists only in edit mode, because the editor must show what visitors see.
- Always check each value of `node.props`, because a draft can be incomplete.
- Never use `v-html` for a Vitrant value. Use `{{ }}`, `VitrantRichText`, and `VitrantTable`, which escape text.
- Always keep `VITRANT_MANIFEST_TOKEN`, `VITRANT_WEBHOOK_SECRET`, and `VITRANT_ASSIGNMENT_SECRET` on the server, because they are secrets.
- Never put a secret into the boot data, a schema, a settings field, or a `VITE_` variable, because all reach the browser.
- Always escape `<` in the boot JSON, because a text of an editor can close the script element.
- Always send the headers of the request decision, because they carry the cache rules and `frame-ancestors`.
- Always keep the query of an asset address, because it holds the signature.
- Always keep the site header a `<header>` outside the blocks and the content in one `<main>`, because the editor finds the menus there.
- Never retype a field that has content. Rename one only with `formerName: "<old key>"` and the next `schemaVersion`.
- Never hard-code languages, countries, formats, or currencies, because the site settings decide them. Read them from Vitrant. Every language or country in the documentation is an example.

## Before you say that it is done

1. Read `node_modules/@vitrant/vue/llms/core/editing.md#every-vitrant-control-and-what-your-frontend-does-for-it` and check each control your frontend touches.
2. Run `npm run manifest`, `npm run typecheck`, and `npm run build`. Read each lint warning.
3. Start the server. `curl -s http://127.0.0.1:3000/ | grep -c data-vitrant-` prints `0`.
4. After a schema change, run `npm run manifest:push`.
5. Do the checks of `node_modules/@vitrant/vue/llms/vue.md#verify-your-frontend`, with each new block in the editor.
6. Open the site in each of its languages, and check that a language without words of your own shows those of the default language.
7. Check every slot from empty to its maximum, every table at 390 px, and the 404 page, as `node_modules/@vitrant/vue/llms/core/editing.md#look-and-layout` says.
