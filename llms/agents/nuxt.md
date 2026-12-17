# AGENTS.md

This project is a website frontend for Vitrant. It uses Nuxt and `@vitrant/vue`. Editors change the content in the Vitrant admin, and this code draws it. The documentation of the installed version is in `node_modules/@vitrant/vue/llms/`. Read the section of your task before you work on Vitrant code, and do not rely on what you know about other CMS products. The package code is minified. The documentation and the `.d.ts` types are the sources.

In the index, `#name` is a heading of the file. Search for it and read that section.

Read the Docker setup in `llms/core/overview.md` of the installed adapter before you start the local CMS.

## Where to read

- Start, words: `node_modules/@vitrant/vue/llms/nuxt.md#what-you-build`, `node_modules/@vitrant/vue/llms/core/overview.md#words`
- Setup, environment variables: `node_modules/@vitrant/vue/llms/nuxt.md#set-up-the-project`, `node_modules/@vitrant/vue/llms/nuxt.md#environment-variables`
- Pages, layout, edit frame, preview notice: `node_modules/@vitrant/vue/llms/nuxt.md#the-page-and-the-edit-frame`
- A new block: `node_modules/@vitrant/vue/llms/nuxt.md#write-a-block`, `node_modules/@vitrant/vue/llms/core/content-model.md#block-schemas`
- Each field type: `node_modules/@vitrant/vue/llms/core/content-model.md#field-types`, `node_modules/@vitrant/vue/llms/nuxt.md#field-types-in-a-component`
- Slots, inline fields: `node_modules/@vitrant/vue/llms/nuxt.md#slots`, `node_modules/@vitrant/vue/llms/nuxt.md#inline-fields`, `node_modules/@vitrant/vue/llms/core/editing.md#inline-editing`
- Rich text, images, links, tables: `node_modules/@vitrant/vue/llms/nuxt.md#rich-text`, `node_modules/@vitrant/vue/llms/nuxt.md#images`, `node_modules/@vitrant/vue/llms/nuxt.md#links`, `node_modules/@vitrant/vue/llms/nuxt.md#tables`
- Embeds, forms: `node_modules/@vitrant/vue/llms/nuxt.md#embeds-and-consent`, `node_modules/@vitrant/vue/llms/nuxt.md#forms`
- Templates, collections, lists, references: `node_modules/@vitrant/vue/llms/nuxt.md#templates`, `node_modules/@vitrant/vue/llms/nuxt.md#lists`, `node_modules/@vitrant/vue/llms/nuxt.md#references`
- Menus, settings, header, footer: `node_modules/@vitrant/vue/llms/nuxt.md#menus`, `node_modules/@vitrant/vue/llms/nuxt.md#settings`, `node_modules/@vitrant/vue/llms/nuxt.md#header-and-footer`
- Layouts, section styles, **Site Design**: `node_modules/@vitrant/vue/llms/nuxt.md#section-styles`, `node_modules/@vitrant/vue/llms/nuxt.md#site-design`
- Languages, countries: `node_modules/@vitrant/vue/llms/nuxt.md#languages-and-countries`
- Previews, View as: `node_modules/@vitrant/vue/llms/nuxt.md#previews`
- Search, files, redirects, head, sitemap: `node_modules/@vitrant/vue/llms/nuxt.md#search-files-redirects-and-the-head`
- Record sources, form destinations: `node_modules/@vitrant/vue/llms/nuxt.md#record-sources`, `node_modules/@vitrant/vue/llms/nuxt.md#form-destinations`
- Build a standalone extension in any language: `node_modules/@vitrant/vue/llms/core/extensions.md`
- Delivery modes, cache, webhook: `node_modules/@vitrant/vue/llms/nuxt.md#delivery-modes-and-caching`
- Audiences, experiments: `node_modules/@vitrant/vue/llms/nuxt.md#rules-about-the-visitor`
- Several sites: `node_modules/@vitrant/vue/llms/nuxt.md#several-sites`
- Build, manifest push, CI: `node_modules/@vitrant/vue/llms/nuxt.md#build-manifest-and-ci-checks`
- Change a schema that has content: `node_modules/@vitrant/vue/llms/core/content-model.md#schema-changes`, `node_modules/@vitrant/vue/llms/core/content-model.md#the-promotion-gate`
- Deploy: `node_modules/@vitrant/vue/llms/nuxt.md#deploy`
- Verify, troubleshooting: `node_modules/@vitrant/vue/llms/nuxt.md#verify-your-frontend`, `node_modules/@vitrant/vue/llms/nuxt.md#troubleshooting`
- Look and layout: `node_modules/@vitrant/vue/llms/core/editing.md#look-and-layout`
- Signature of a name: `node_modules/@vitrant/vue/llms/nuxt.md#api-reference`

## Rules

- Always make each visible text, image, and link a field of a block, a template, the settings, or a menu, because an editor cannot change a value in code. Only your own interface words, such as `Leave preview`, stay in your words module.
- Never write the name, logo, phone, address, email, opening hours, social links, or footer line of the business into code. Read them from the settings or a menu, because the editor changes them there.
- Never write styles without a design from the user, because the documentation gives no default style. Ask for the colours, fonts, spacing, and look first, and for the facts you do not have. Never copy a name, text, colour, font, width, menu key, cookie name, or address from a sample or an example extension.
- Always read the site in the admin before you write the configuration: **Site id**, **Frontend id**, **Site address**, **Path of the not-found page**, **Site search**, **Embeds**, the menus, and the settings. Use those values, and ask when you cannot see them.
- Never override in code or environment what the admin sets, such as `VITRANT_SITE_URL` or `requires.embedProviders`, unless the owner asks, because the admin setting then stops working.
- Always write `label`, `description`, `example`, and `default` for this customer's business, because editors read them. Give no `default` to a settings field that holds a fact.
- Never decide consent yourself, and run no experiment without it. Connect the banner or consent tool of the site as `node_modules/@vitrant/vue/llms/nuxt.md#consent-for-experiments` says.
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
- Never rename or retype a field that has content, because the old value stays under the old key or Vitrant refuses the manifest.
- Never hard-code languages, countries, formats, or currencies, because the site settings decide them. Read them from Vitrant. Every language or country in the documentation is an example.

## Before you say that it is done

1. Read `node_modules/@vitrant/vue/llms/core/editing.md#every-vitrant-control-and-what-your-frontend-does-for-it` and check each control your frontend touches.
2. Run `pnpm typecheck` and `pnpm build`. Read each lint warning.
3. Start the frontend. `curl -s http://127.0.0.1:3000/ | grep -c "data-vitrant-"` prints `0`.
4. `curl -sI http://127.0.0.1:3000/_vitrant/edit` shows `frame-ancestors` with the admin origin.
5. Do the checks of `node_modules/@vitrant/vue/llms/nuxt.md#verify-your-frontend`, with each new block in the editor.
6. Open the site in each of its languages, and check that a language without words of your own shows those of the default language.
7. Check every slot from empty to its maximum, every table at 390 px, and the 404 page, as `node_modules/@vitrant/vue/llms/core/editing.md#look-and-layout` says.
