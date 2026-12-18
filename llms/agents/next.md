# AGENTS.md

This project is a website frontend for Vitrant. It uses Next and `@vitrant/react`. Editors change the content in the Vitrant admin, and this code draws it. The documentation of the installed version is in `node_modules/@vitrant/react/llms/`. Read the section of your task before you work on Vitrant code, and do not rely on what you know about other CMS products. The package code is minified. The documentation and the `.d.ts` types are the sources.

In the index, each path is in `node_modules/@vitrant/react/llms/`, and `#name` is a heading of the file. Search for it and read that section.

Read the Docker setup in `llms/core/overview.md` of the installed adapter before you start the local CMS.

## Where to read

- Start, words: `next/setup.md#what-you-build`, `core/overview.md#words`
- Setup, environment variables: `next/setup.md#set-up-the-project`, `next/setup.md#environment-variables`
- Pages, layout, edit frame, preview notice: `next/page.md#the-page-and-the-edit-frame`
- A new block: `next/blocks.md#write-a-block`, `core/content-model.md#block-schemas`
- Each field type: `core/content-model.md#field-types`, `next/blocks.md#field-types-and-their-values`
- Slots, inline fields, client blocks: `next/blocks.md#slots`, `next/blocks.md#inline-fields-and-annotations`, `next/blocks.md#server-blocks-and-client-blocks`
- Rich text, images, links, tables: `next/render.md#rich-text`, `next/render.md#images`, `next/render.md#links`, `next/render.md#tables`
- Embeds, forms: `next/render.md#embeds-and-consent`, `next/render.md#forms`
- Templates, lists, references: `next/templates.md#page-templates`, `next/templates.md#listings-and-references`
- Menus, settings, header, footer: `next/templates.md#menus`, `next/templates.md#settings`, `next/templates.md#header-and-footer`
- Layouts, section styles: `core/content-model.md#layouts-and-section-styles`
- Languages, countries: `next/site.md#languages-and-countries`
- Previews, View as: `next/site.md#previews`
- Search, files, redirects, head, sitemap: `next/site.md#search-files-redirects-and-the-head`
- Record sources, form destinations: `next/site.md#record-sources`, `next/site.md#form-destinations`
- Build a standalone extension in any language: `core/extensions.md`
- Delivery modes, cache, webhook, static export: `next/site.md#delivery-modes-and-caching`
- Audiences, experiments: `next/site.md#rules-about-the-visitor`
- Several sites: `next/site.md#several-sites`
- Build, manifest push, CI: `next/ship.md#build-manifest-and-ci-checks`
- Change a schema that has content: `core/content-model.md#schema-changes`, `core/content-model.md#the-promotion-gate`
- Deploy: `next/ship.md#deploy`
- Verify, troubleshooting: `next/ship.md#verify-your-frontend`, `next/ship.md#troubleshooting`
- Look and layout: `core/editing.md#look-and-layout`
- Signature of a name: `next/api-reference.md#api-reference`

## Rules

- Always make each visible text, image, and link a field of a block, a template, the settings, or a menu, because an editor cannot change a value in code. Only your own interface words, such as `Leave preview`, stay in your words module.
- Never write the name, logo, phone, address, email, opening hours, social links, or footer line of the business into code. Read them from the settings or a menu, because the editor changes them there.
- Never write styles without a design from the user, because the documentation gives no default style. Ask for the colours, fonts, spacing, and look first, and for the facts you do not have. Never copy a name, text, colour, font, width, menu key, cookie name, or address from a sample or an example extension.
- Always read the site in the admin before you write the configuration: **Site id**, **Frontend id**, **Site address**, **Path of the not-found page**, **Site search**, **Embeds**, the menus, and the settings. Use those values, and ask when you cannot see them.
- Never override in code or environment what the admin sets, such as `VITRANT_SITE_URL` or `requires.embedProviders`, unless the owner asks, because the admin setting then stops working.
- Always write `label`, `description`, `example`, and `default` for this customer's business, because editors read them. Give no `default` to a settings field that holds a fact.
- Never decide consent yourself, and run no experiment without it. Connect the banner or consent tool of the site as `node_modules/@vitrant/react/llms/next/site.md#consent-for-experiments` says.
- Keep `basePath` equal to **Path after the domain** of the site, because the build stops on a difference.
- Always draw nothing for a visitor when a block is empty, and draw the element in edit mode, because the editor clicks into it.
- Always put the annotation attributes on your own elements, because the adapter adds no element in production.
- Always resolve a link with `context.resolveLink()`, because a link field holds an entry id.
- Always use a plain `img`, not `next/image`, because a changed asset address answers 401.
- Never use `next/link` directly in a block, because a link in a preview then leaves the draft.
- Never read `cookies()` or `headers()` in `EntryPage` or `RootLayout`, because each page then renders for each request.
- Never import `node:` modules, `next/headers`, `next/cache`, or `server-only` in a block, because the edit page runs blocks in the browser.
- Never put a secret into a `NEXT_PUBLIC_` variable, a client component, or a settings field, because the browser gets them.
- Never add a root `layout.tsx` or `page.tsx` below `app/`, because the integration owns them.
- Never edit `src/vitrant/generated/`, because each build writes it again.
- Never reorder or filter the children of a slot, because the editor then shows a false order.
- Never retype a field that has content. Rename one only with `formerName: "<old key>"` and the next `schemaVersion`.
- Never hard-code languages, countries, formats, or currencies, because the site settings decide them. Read them from Vitrant. Every language or country in the documentation is an example.

## Before you say that it is done

1. Read `node_modules/@vitrant/react/llms/core/editing.md#every-vitrant-control-and-what-your-frontend-does-for-it` and check each control your frontend touches.
2. Run `pnpm exec next build` and `pnpm exec tsc --noEmit`.
3. Run `node scripts/lint-manifest.ts`, when the project has it (see `node_modules/@vitrant/react/llms/next/ship.md#checks-in-ci`).
4. Start with `pnpm exec next start`. `curl -s <page> | grep -c data-vitrant` prints `0`.
5. Do the checks of `node_modules/@vitrant/react/llms/next/ship.md#verify-your-frontend`, with each new block in the editor.
6. Open the site in each of its languages, and check that a language without words of your own shows those of the default language.
7. Check every slot from empty to its maximum, every table at 390 px, and the 404 page, as `node_modules/@vitrant/react/llms/core/editing.md#look-and-layout` says.
