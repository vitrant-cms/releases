# AGENTS.md

This project is an adapter, or a website frontend with its own adapter, for Vitrant. It checks the adapter with `@vitrant/devkit/conformance`. Editors change the content in the Vitrant admin, and this code draws it. The documentation of the installed version is in `node_modules/@vitrant/devkit/llms/`. Read the section of your task before you work on Vitrant code, and do not rely on what you know about other CMS products. The package code is minified. The documentation and the `.d.ts` types are the sources.

In the index, `#name` is a heading of the file. Search for it and read that section.

Read the Docker setup in `llms/core/overview.md` of the installed adapter before you start the local CMS.

## Where to read

- Start, words: `node_modules/@vitrant/devkit/llms/custom-adapter.md#what-an-adapter-is`, `node_modules/@vitrant/devkit/llms/core/overview.md#words`
- Setup, order of work: `node_modules/@vitrant/devkit/llms/custom-adapter.md#the-packages-you-build-on`, `node_modules/@vitrant/devkit/llms/custom-adapter.md#build-your-adapter-step-by-step`
- Render pages, blocks, registry: `node_modules/@vitrant/devkit/llms/custom-adapter.md#render-a-snapshot`, `node_modules/@vitrant/devkit/llms/custom-adapter.md#the-block-contract`, `node_modules/@vitrant/devkit/llms/custom-adapter.md#the-block-registry`
- Schemas and each field type: `node_modules/@vitrant/devkit/llms/core/content-model.md#block-schemas`, `node_modules/@vitrant/devkit/llms/core/content-model.md#field-types`
- Slots, unknown and failed blocks: `node_modules/@vitrant/devkit/llms/custom-adapter.md#slots`, `node_modules/@vitrant/devkit/llms/custom-adapter.md#error-isolation-and-unknown-blocks`
- Rich text, images, links, tables, embeds, forms: `node_modules/@vitrant/devkit/llms/custom-adapter.md#render-helpers`, `node_modules/@vitrant/devkit/llms/core/delivery/forms.md#forms`
- Edit mode, annotations, inline fields: `node_modules/@vitrant/devkit/llms/custom-adapter.md#edit-mode-on-the-edit-session`, `node_modules/@vitrant/devkit/llms/custom-adapter.md#annotations-in-edit-mode`
- Hydration, parity, keys, paste, carets: `node_modules/@vitrant/devkit/llms/custom-adapter.md#hydration`, `node_modules/@vitrant/devkit/llms/custom-adapter.md#server-and-client-parity`, `node_modules/@vitrant/devkit/llms/custom-adapter.md#context-menu-keys-and-paste`
- Server, pages, routes, previews: `node_modules/@vitrant/devkit/llms/custom-adapter.md#build-the-integration`, `node_modules/@vitrant/devkit/llms/core/integration.md#the-routes-of-an-integration`, `node_modules/@vitrant/devkit/llms/core/integration.md#the-preview-pages`
- Templates, menus, settings, header, footer, collections: `node_modules/@vitrant/devkit/llms/core/content-model.md#templates`, `node_modules/@vitrant/devkit/llms/core/content-model.md#menus`, `node_modules/@vitrant/devkit/llms/core/content-model.md#frontend-settings`, `node_modules/@vitrant/devkit/llms/core/content-model.md#header-and-footer`, `node_modules/@vitrant/devkit/llms/custom-adapter.md#header-and-footer`
- Languages, countries, addresses: `node_modules/@vitrant/devkit/llms/core/delivery/languages-countries.md#languages`, `node_modules/@vitrant/devkit/llms/core/delivery/languages-countries.md#countries`, `node_modules/@vitrant/devkit/llms/core/delivery/addresses.md#addresses-and-route-resolution`
- Search, files, redirects, head: `node_modules/@vitrant/devkit/llms/core/delivery/head-and-search.md#site-search`, `node_modules/@vitrant/devkit/llms/core/delivery/pages.md#file-routes`, `node_modules/@vitrant/devkit/llms/core/delivery/pages.md#redirects`, `node_modules/@vitrant/devkit/llms/core/delivery/head-and-search.md#the-head-of-a-page`
- Delivery modes, cache, static output: `node_modules/@vitrant/devkit/llms/core/delivery/modes-and-caching.md#delivery-modes`, `node_modules/@vitrant/devkit/llms/core/integration.md#cache-rules-per-delivery-mode`, `node_modules/@vitrant/devkit/llms/core/integration.md#static-output`
- Visitor rules, several sites: `node_modules/@vitrant/devkit/llms/core/delivery/visitor-rules.md#rules-about-the-visitor`, `node_modules/@vitrant/devkit/llms/core/integration.md#several-sites-in-one-deployment`
- Build and manifest push: `node_modules/@vitrant/devkit/llms/core/integration.md#the-build-discover-collect-and-push`, `node_modules/@vitrant/devkit/llms/core/content-model.md#the-manifest`
- Environment variables, production: `node_modules/@vitrant/devkit/llms/core/delivery/production.md#environment-variables-and-runtime-options`, `node_modules/@vitrant/devkit/llms/core/delivery/production.md#running-in-production`
- Record sources, form destinations, `vitrant-extension dev` and `check`: `node_modules/@vitrant/devkit/llms/custom-adapter.md#record-sources`, `node_modules/@vitrant/devkit/llms/custom-adapter.md#the-devkit-commands`
- Build a standalone extension in any language: `node_modules/@vitrant/devkit/llms/core/extensions.md`
- Harness, types, budgets, release: `node_modules/@vitrant/devkit/llms/custom-adapter.md#the-block-harness`, `node_modules/@vitrant/devkit/llms/custom-adapter.md#generated-types-for-your-framework`, `node_modules/@vitrant/devkit/llms/custom-adapter.md#ship-your-adapter`
- Verify, troubleshooting: `node_modules/@vitrant/devkit/llms/custom-adapter.md#the-conformance-suite`, `node_modules/@vitrant/devkit/llms/custom-adapter.md#troubleshooting`
- Look and layout: `node_modules/@vitrant/devkit/llms/core/editing.md#look-and-layout`
- Signature of a name: `node_modules/@vitrant/devkit/llms/custom-adapter.md#api-reference`

## Rules

- Never write styles without a design from the user, because the documentation gives no default style. Ask for the colours, fonts, spacing, and look first, and for the facts you do not have. Never copy a name, text, colour, font, width, menu key, cookie name, or address from a sample or an example extension.
- Never add an element, a class, or a style of your own to a production page, because the project owns the look.
- Never write a `data-vitrant-*` attribute outside edit mode, because visitors must get clean markup.
- Never filter the node tree yourself. Ask `nodeListDecisionOf()`, because it knows hidden, unknown, and imported nodes.
- Always escape each Vitrant value before you write it into HTML, because editors type these values.
- Always pass links and rich text through the helpers, because they refuse addresses that run code.
- Always keep the element of a node across renders in edit mode, because a new element ends the typing of the editor.
- Always render with each field missing, because a draft can be incomplete.
- Always render from the node and the context only, because other inputs differ between server and browser.
- Never call `preventDefault()` on `keydown`, `paste`, or `contextmenu` in edit mode, because the admin then gets nothing.
- Never send a token or a secret to code in the browser.
- Never send `X-Frame-Options` with the edit page, and never redirect from it, because the canvas then fails.
- Never load the edit bundle on a production page, because visitors must not pay for it.
- Never hard-code languages, countries, formats, or currencies, because the site settings decide them. Read them from Vitrant. Every language or country in the documentation is an example.

## Before you say that it is done

1. Read `node_modules/@vitrant/devkit/llms/core/editing.md#every-vitrant-control-and-what-your-frontend-does-for-it` and check each control your frontend touches.
2. Run `npx tsc -p tsconfig.json` and `npx vitest run --maxWorkers=1`. Each conformance case passes.
3. Check served pages with `node_modules/@vitrant/devkit/llms/core/integration.md#markup-rules-and-how-to-check-them`.
4. Open a page in the admin editor, select a block, type into it, and add a block to a slot.
5. Open the site in each of its languages, and check that a language without words of your own shows those of the default language.
6. Check every slot from empty to its maximum, every table at 390 px, and the 404 page, as `node_modules/@vitrant/devkit/llms/core/editing.md#look-and-layout` says.
