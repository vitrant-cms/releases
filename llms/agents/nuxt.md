# AGENTS.md

This project is a website frontend for Vitrant. It uses Nuxt and `@vitrant/vue`. Editors change the content in the Vitrant admin, and this code draws it. The documentation of the installed version is in `node_modules/@vitrant/vue/llms/`. Read the section of your task before you work on Vitrant code, and do not rely on what you know about other CMS products. The package code is minified. The documentation and the `.d.ts` types are the sources.

In the index, each path is in `node_modules/@vitrant/vue/llms/`, and `#name` is a heading of the file. Search for it and read that section.

Read the Docker setup in `llms/core/overview.md` of the installed adapter before you start the local CMS.

## Where to read

- Start, words: `nuxt/setup.md#what-you-build`, `core/overview.md#words`
- Setup, environment variables: `nuxt/setup.md#set-up-the-project`, `nuxt/setup.md#environment-variables`
- Pages, layout, edit frame, preview notice: `nuxt/page.md#the-page-and-the-edit-frame`
- A new block: `nuxt/blocks.md#write-a-block`, `core/content-model.md#block-schemas`
- Each field type: `core/content-model.md#field-types`, `nuxt/blocks.md#field-types-in-a-component`
- Slots, inline fields: `nuxt/blocks.md#slots`, `nuxt/blocks.md#inline-fields`, `core/editing.md#inline-editing`
- Rich text, images, links, tables: `nuxt/render.md#rich-text`, `nuxt/render.md#images`, `nuxt/render.md#links`, `nuxt/render.md#tables`
- Embeds, forms: `nuxt/render.md#embeds-and-consent`, `nuxt/render.md#forms`
- Templates, collections, lists, references: `nuxt/templates.md#templates`, `nuxt/templates.md#lists`, `nuxt/templates.md#references`
- Menus, settings, header, footer: `nuxt/templates.md#menus`, `nuxt/templates.md#settings`, `nuxt/templates.md#header-and-footer`
- Layouts, section styles, **Site Design**: `nuxt/templates.md#section-styles`, `nuxt/templates.md#site-design`
- Languages, countries: `nuxt/site.md#languages-and-countries`
- Previews, View as: `nuxt/site.md#previews`
- Search, files, redirects, head, sitemap: `nuxt/site.md#search-files-redirects-and-the-head`
- Record sources, form destinations: `nuxt/site.md#record-sources`, `nuxt/site.md#form-destinations`
- Build a standalone extension in any language: `core/extensions.md`
- Delivery modes, cache, webhook: `nuxt/site.md#delivery-modes-and-caching`
- Audiences, experiments: `nuxt/site.md#rules-about-the-visitor`
- Several sites: `nuxt/site.md#several-sites`
- Build, manifest push, CI: `nuxt/ship.md#build-manifest-and-ci-checks`
- Change a schema that has content: `core/content-model.md#schema-changes`, `core/content-model.md#the-promotion-gate`
- Deploy: `nuxt/ship.md#deploy`
- Verify, troubleshooting: `nuxt/ship.md#verify-your-frontend`, `nuxt/ship.md#troubleshooting`
- Look and layout: `core/editing.md#look-and-layout`
- Signature of a name: `nuxt/api-reference.md#api-reference`

## Rules

- Always make each visible text, image, and link a field of a block, a template, the settings, or a menu, because an editor cannot change a value in code. Only your own interface words, such as `Leave preview`, stay in your words module.
- Never write the name, logo, phone, address, email, opening hours, social links, or footer line of the business into code. Read them from the settings or a menu, because the editor changes them there.
- Never write styles without a design from the user, because the documentation gives no default style. Ask for the colours, fonts, spacing, and look first, and for the facts you do not have. Never copy a name, text, colour, font, width, menu key, cookie name, or address from a sample or an example extension.
- Always read the site in the admin before you write the configuration: **Site id**, **Frontend id**, **Site address**, **Path of the not-found page**, **Site search**, **Embeds**, the menus, and the settings. Use those values, and ask when you cannot see them.
- Never override in code or environment what the admin sets, such as `VITRANT_SITE_URL` or `requires.embedProviders`, unless the owner asks, because the admin setting then stops working.
- Always write `label`, `description`, `example`, and `default` for this customer's business, because editors read them. Give no `default` to a settings field that holds a fact.
- Never decide consent yourself, and run no experiment without it. Connect the banner or consent tool of the site as `node_modules/@vitrant/vue/llms/nuxt/site.md#consent-for-experiments` says.
- Keep `app.baseURL` equal to **Path after the domain** of the site, because the build stops on a difference.
- Always spread `annotate()` on the outer element of a block, because the editor cannot select the block without it.
- Always render a block and an empty slot container in edit mode, because the editor needs something to click.
- Always check the type of each value in `node.props`, because a draft can be empty or wrong.
- Always resolve a link with `context.resolveLink()` and an image with `useVitrantImage()` or `vitrantImageOf()`, because your own address has no signature.
- Always declare the image widths in `breakpoints`, because another width answers 400.
- Always call `useHead(page.head)` in `EntryPage.vue`, and show the preview notice with its leave link.
- Never add `app/pages/index.vue`, because it takes the root address from Vitrant.
- Never fetch content or read the router in a block, except where the documentation shows it, because the same block runs on the edit page.
- Never use a class that starts with `vitrant-` or an attribute that starts with `data-vitrant-`, because the adapter owns these prefixes.
- Never put a secret into a settings field, `runtimeConfig.public`, or a block, because the browser gets them.
- Never retype a field that has content. Rename one only with `formerName: "<old key>"` and the next `schemaVersion`.
- Never hard-code languages, countries, formats, or currencies, because the site settings decide them. Read them from Vitrant. Every language or country in the documentation is an example.

## Before you say that it is done

1. Read `node_modules/@vitrant/vue/llms/core/editing.md#every-vitrant-control-and-what-your-frontend-does-for-it` and check each control your frontend touches.
2. Run `npm run typecheck` and `npm run build`. Read each lint warning.
3. Start the frontend. `curl -s http://127.0.0.1:3000/ | grep -c "data-vitrant-"` prints `0`.
4. `curl -sI http://127.0.0.1:3000/_vitrant/edit` shows `frame-ancestors` with the admin origin.
5. Do the checks of `node_modules/@vitrant/vue/llms/nuxt/ship.md#verify-your-frontend`, with each new block in the editor.
6. Open the site in each of its languages, and check that a language without words of your own shows those of the default language.
7. Check every slot from empty to its maximum, every table at 390 px, and the 404 page, as `node_modules/@vitrant/vue/llms/core/editing.md#look-and-layout` says.
