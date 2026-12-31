# AGENTS.md

This project is a website frontend for Vitrant. It uses React 19, React Router, and Vite without Next, and `@vitrant/react`. Editors change the content in the Vitrant admin, and this code draws it. The documentation of the installed version is in `node_modules/@vitrant/react/llms/`. Read the section of your task before you work on Vitrant code, and do not rely on what you know about other CMS products. The package code is minified. The documentation and the `.d.ts` types are the sources.

In the index, `#name` is a heading of the file. Search for it and read that section.

Read the Docker setup in `llms/core/overview.md` of the installed adapter before you start the local CMS.

## Where to read

- Start, words: `node_modules/@vitrant/react/llms/react.md#what-you-build`, `node_modules/@vitrant/react/llms/core/overview.md#words`
- Setup, environment variables: `node_modules/@vitrant/react/llms/react.md#set-up-the-project`, `node_modules/@vitrant/react/llms/react.md#environment-variables`
- The server and its routes: `node_modules/@vitrant/react/llms/react.md#the-server-and-its-routes`, `node_modules/@vitrant/react/llms/react.md#what-you-build-yourself`
- Pages, edit page, preview notice: `node_modules/@vitrant/react/llms/react.md#the-page-and-the-edit-frame`
- A new block: `node_modules/@vitrant/react/llms/react.md#write-a-block`, `node_modules/@vitrant/react/llms/core/content-model.md#block-schemas`
- Each field type: `node_modules/@vitrant/react/llms/core/content-model.md#field-types`
- Slots, inline fields: `node_modules/@vitrant/react/llms/react.md#a-block-with-a-slot`, `node_modules/@vitrant/react/llms/react.md#mark-the-elements`, `node_modules/@vitrant/react/llms/core/editing.md#inline-editing`
- Rich text, images, links: `node_modules/@vitrant/react/llms/react.md#a-rich-text-block`, `node_modules/@vitrant/react/llms/react.md#an-image-block`, `node_modules/@vitrant/react/llms/core/delivery/rendering.md#rendering-helpers`
- Tables, embeds, forms: `node_modules/@vitrant/react/llms/react.md#render-content`, `node_modules/@vitrant/react/llms/core/delivery/forms.md#forms`
- Templates, collections, lists: `node_modules/@vitrant/react/llms/react.md#a-page-template`, `node_modules/@vitrant/react/llms/react.md#a-collection-and-its-list-block`
- Menus, settings, header, footer: `node_modules/@vitrant/react/llms/react.md#menus`, `node_modules/@vitrant/react/llms/react.md#settings`, `node_modules/@vitrant/react/llms/react.md#header-and-footer`
- Layouts, section styles: `node_modules/@vitrant/react/llms/core/content-model.md#layouts-and-section-styles`
- Languages, countries: `node_modules/@vitrant/react/llms/react.md#languages-and-countries`
- Previews, View as: `node_modules/@vitrant/react/llms/react.md#previews`, `node_modules/@vitrant/react/llms/core/editing.md#view-as`
- Search, files, redirects, head, sitemap: `node_modules/@vitrant/react/llms/react.md#search-files-redirects-and-the-head`
- Record sources, form destinations: `node_modules/@vitrant/react/llms/react.md#record-sources`, `node_modules/@vitrant/react/llms/react.md#form-destinations`
- Build a standalone extension in any language: `node_modules/@vitrant/react/llms/core/extensions.md`
- Delivery modes, cache, webhook: `node_modules/@vitrant/react/llms/react.md#delivery-modes-and-caching`
- Audiences, experiments: `node_modules/@vitrant/react/llms/react.md#rules-about-the-visitor`
- Several sites: `node_modules/@vitrant/react/llms/react.md#several-sites`
- Build, manifest push, CI: `node_modules/@vitrant/react/llms/react.md#build-manifest-and-ci-checks`
- Change a schema that has content: `node_modules/@vitrant/react/llms/core/content-model.md#schema-changes`, `node_modules/@vitrant/react/llms/core/content-model.md#the-promotion-gate`
- Deploy: `node_modules/@vitrant/react/llms/react.md#deploy`
- Verify, troubleshooting: `node_modules/@vitrant/react/llms/react.md#verify-your-frontend`, `node_modules/@vitrant/react/llms/react.md#troubleshooting`
- Look and layout: `node_modules/@vitrant/react/llms/core/editing.md#look-and-layout`
- Signature of a name: `node_modules/@vitrant/react/llms/react.md#api-reference`

## Rules

- Always make each visible text, image, and link a field of a block, a template, the settings, or a menu, because an editor cannot change a value in code. Only your own interface words, such as `Leave preview`, stay in your words module.
- Never write the name, logo, phone, address, email, opening hours, social links, or footer line of the business into code. Read them from the settings or a menu, because the editor changes them there.
- Never write styles without a design from the user, because the documentation gives no default style. Ask for the colours, fonts, spacing, and look first, and for the facts you do not have. Never copy a name, text, colour, font, width, menu key, cookie name, or address from a sample or an example extension.
- Always read the site in the admin before you write the configuration: **Site id**, **Frontend id**, **Site address**, **Path of the not-found page**, **Site search**, **Embeds**, the menus, and the settings. Use those values, and ask when you cannot see them.
- Never override in code or environment what the admin sets, such as `VITRANT_SITE_URL` or `requires.embedProviders`, unless the owner asks, because the admin setting then stops working.
- Always write `label`, `description`, `example`, and `default` for this customer's business, because editors read them. Give no `default` to a settings field that holds a fact.
- Never decide consent yourself, and run no experiment without it. Connect the banner or consent tool of the site as `node_modules/@vitrant/react/llms/react.md#consent-for-experiments` says.
- Never import `@vitrant/react/next`, because this project has its own server.
- Always import `@vitrant/react/server` only in server code, because it holds Node modules. The browser imports `@vitrant/react`.
- Always name a server-only file `<name>.server.ts`, so the build stops when browser code uses it.
- Always spread `annotate()` on the root element of a block, because a click selects the block there.
- Always keep the element of an inline field in edit mode, also when empty, and put nothing else inside it.
- Always check each value of `node.props`, because a draft can be incomplete.
- Always link content with a plain `a`, not the `Link` of React Router, because the server decides redirects and previews.
- Never put a secret into loader data or a settings field, because each visitor can read them.
- Never use an image component that rewrites the address, because the changed address answers 401.
- Never let a cache keep a request with the cookie `vitrant_preview` or a path below `/_vitrant/`, because another visitor then reads a draft.
- Never edit `app/vitrant/generated/`, because each generate writes it again.
- Never retype a field that has content. Rename one only with `formerName: "<old key>"` and the next `schemaVersion`.
- Never hard-code languages, countries, formats, or currencies, because the site settings decide them. Read them from Vitrant. Every language or country in the documentation is an example.

## Before you say that it is done

1. Read `node_modules/@vitrant/react/llms/core/editing.md#every-vitrant-control-and-what-your-frontend-does-for-it` and check each control your frontend touches.
2. Run `npm run typecheck` and `npm run build`. Read each lint warning.
3. After a schema change, run `npm run vitrant:push` with the same variables as the build.
4. Start the server and run `npm run check:pages`.
5. Do the checks of `node_modules/@vitrant/react/llms/react.md#verify-your-frontend`, with each new block in the editor.
6. Open the site in each of its languages, and check that a language without words of your own shows those of the default language.
7. Check every slot from empty to its maximum, every table at 390 px, and the 404 page, as `node_modules/@vitrant/react/llms/core/editing.md#look-and-layout` says.
