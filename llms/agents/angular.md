# AGENTS.md

This project is a website frontend for Vitrant. It uses Angular with server rendering and `@vitrant/angular`. Editors change the content in the Vitrant admin, and this code draws it. The documentation of the installed version is in `node_modules/@vitrant/angular/llms/`. Read the section of your task before you work on Vitrant code, and do not rely on what you know about other CMS products. The package code is minified. The documentation and the `.d.ts` types are the sources.

In the index, `#name` is a heading of the file. Search for it and read that section.

Read the Docker setup in `llms/core/overview.md` of the installed adapter before you start the local CMS.

## Where to read

- Start, words: `node_modules/@vitrant/angular/llms/angular.md#what-you-build`, `node_modules/@vitrant/angular/llms/core/overview.md#words`
- Setup, server, routes, options: `node_modules/@vitrant/angular/llms/angular.md#set-up-the-project`, `node_modules/@vitrant/angular/llms/angular.md#environment-variables`
- Pages, layout, edit frame: `node_modules/@vitrant/angular/llms/angular.md#the-page-and-the-edit-frame`
- A new block: `node_modules/@vitrant/angular/llms/angular.md#write-a-block`, `node_modules/@vitrant/angular/llms/core/content-model.md#block-schemas`
- Each field type: `node_modules/@vitrant/angular/llms/core/content-model.md#field-types`, `node_modules/@vitrant/angular/llms/angular.md#a-component-for-each-field-type`
- Slots, inline fields: `node_modules/@vitrant/angular/llms/angular.md#slots-and-children`, `node_modules/@vitrant/angular/llms/angular.md#inline-fields`
- Rich text, tables, images: `node_modules/@vitrant/angular/llms/angular.md#rich-text`, `node_modules/@vitrant/angular/llms/angular.md#tables`, `node_modules/@vitrant/angular/llms/angular.md#images`
- Links, embeds, forms: `node_modules/@vitrant/angular/llms/angular.md#links-of-your-site`, `node_modules/@vitrant/angular/llms/angular.md#embeds`, `node_modules/@vitrant/angular/llms/angular.md#forms`
- Templates, collections, references: `node_modules/@vitrant/angular/llms/angular.md#templates`, `node_modules/@vitrant/angular/llms/angular.md#collections-and-listings`, `node_modules/@vitrant/angular/llms/angular.md#references`
- Menus, settings, header, footer: `node_modules/@vitrant/angular/llms/angular.md#menus`, `node_modules/@vitrant/angular/llms/angular.md#site-settings`, `node_modules/@vitrant/angular/llms/angular.md#header-and-footer`
- Layouts, section styles: `node_modules/@vitrant/angular/llms/core/content-model.md#layouts-and-section-styles`
- Languages, countries: `node_modules/@vitrant/angular/llms/angular.md#languages-and-countries`
- Previews, View as: `node_modules/@vitrant/angular/llms/angular.md#previews`
- Search, files, redirects, head, sitemap: `node_modules/@vitrant/angular/llms/angular.md#search-files-redirects-and-the-head`
- Record sources, form destinations: `node_modules/@vitrant/angular/llms/angular.md#record-sources`, `node_modules/@vitrant/angular/llms/angular.md#form-destinations`
- Delivery modes, cache, webhook, static output: `node_modules/@vitrant/angular/llms/angular.md#delivery-modes-and-caching`
- Audiences, experiments, several sites: `node_modules/@vitrant/angular/llms/angular.md#rules-about-the-visitor`, `node_modules/@vitrant/angular/llms/angular.md#several-sites`
- Build, manifest push, CI: `node_modules/@vitrant/angular/llms/angular.md#build-manifest-and-ci-checks`
- Change a schema that has content: `node_modules/@vitrant/angular/llms/core/content-model.md#schema-changes`, `node_modules/@vitrant/angular/llms/core/content-model.md#the-promotion-gate`
- Deploy, upgrade: `node_modules/@vitrant/angular/llms/angular.md#deploy`, `node_modules/@vitrant/angular/llms/angular.md#upgrade-the-packages`
- Verify, troubleshooting: `node_modules/@vitrant/angular/llms/angular.md#verify-your-frontend`, `node_modules/@vitrant/angular/llms/angular.md#troubleshooting`
- Signature of a name: `node_modules/@vitrant/angular/llms/angular.md#api-reference`

## Rules

- Always make each visible text, image, and link a field of a block, a template, the settings, or a menu, because an editor cannot change a value in code. Only your own interface words, such as `Leave preview`, stay in your words module.
- Never write the name, logo, phone, address, email, opening hours, social links, or footer line of the business into code. Read them from the settings or a menu, because the editor changes them there.
- Never write styles without a design from the user, because the documentation gives no default style. Ask for the colours, fonts, spacing, and look first, and for the facts you do not have. Never copy a name, text, colour, font, width, menu key, cookie name, or address from a sample.
- Always read the site in the admin before you write the configuration: **Site id**, **Frontend id**, **Site address**, **Path of the not-found page**, **Site search**, **Embeds**, the menus, and the settings. Use those values, and ask when you cannot see them.
- Never override in code or environment what the admin sets, such as `VITRANT_SITE_URL` or `requires.embedProviders`, unless the owner asks, because the admin setting then stops working.
- Always write `label`, `description`, `example`, and `default` for this customer's business, because editors read them. Give no `default` to a settings field that holds a fact.
- Never decide consent yourself, and run no experiment without it. Connect the banner or consent tool of the site as `node_modules/@vitrant/angular/llms/angular.md#consent-for-experiments` says.
- Keep the base href equal to **Path after the domain** of the site, because the build stops on a difference.
- Always list every host of the site in `NG_ALLOWED_HOSTS` as a bare name, at server start. Never pass `allowedHosts` to `AngularNodeAppEngine`, because it replaces the variable.
- Always mount the static files first, then the Vitrant request handler, then the Angular handler, because another order answers redirects and previews wrongly.
- Always keep each block renderable on the server, because a browser global in a constructor stops the render.
- Always draw an element for an empty block, field, or slot in edit mode, because the editor needs something to click.
- Always check each input value of a block, because a draft can be incomplete.
- Always resolve links and images with the helpers of the adapter, because a link field holds an entry id and an image address holds a signature.
- Never put the API address, a secret, or the manifest token into browser code or a settings field, because all settings are public.
- Never send `X-Frame-Options`, or a `frame-ancestors` policy without the admin origin, because the admin frames your pages.
- Never redirect from the edit page, put a login or consent wall on it, or put a fixed overlay over the edited area, because the editor loses the page or its clicks.
- Never edit `src/generated/`, because each build writes it again.
- Never rename or retype a field that has content, because the old value stays under the old key or Vitrant refuses the manifest.
- Never hard-code languages, countries, formats, or currencies, because the site settings decide them. Read them from Vitrant. Every language or country in the documentation is an example.

## Before you say that it is done

1. Read `node_modules/@vitrant/angular/llms/core/editing.md#every-vitrant-control-and-what-your-frontend-does-for-it` and check each control your frontend touches.
2. Run `ng build`. Read each lint warning.
3. Start the built server: `NG_ALLOWED_HOSTS=localhost node dist/<project>/server/server.mjs`. Do not check with `ng serve`.
4. A published page holds no `data-vitrant-` attribute and no hydration error shows in the console.
5. Do the checks of `node_modules/@vitrant/angular/llms/angular.md#verify-your-frontend`, with each new block in the editor.
6. Open the site in each language. A language without words of your own shows those of the default language.
7. Check every slot from empty to its maximum, every table at 390 px, and the 404 page, as `node_modules/@vitrant/angular/llms/core/editing.md#look-and-layout` says.
