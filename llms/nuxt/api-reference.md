# Nuxt: API reference

This file is one of the topic files of the Nuxt docs. Read [setup.md](setup.md) first. [llms.txt](../llms.txt) says when to read each file.

## Contents

- [API reference](#api-reference)

## API reference

Read this when you need a signature. Import everything of this section from `@vitrant/vue`, except [the Nuxt entry](#the-nuxt-entry).

### Components

| Component | Props | Does |
| --- | --- | --- |
| `VitrantSnapshotView` | `snapshot: Snapshot \| EntrySnapshot` (required), `renderMode` (`'production'`), `assetBaseUrl` (`DEFAULT_ASSET_BASE_URL`, `'/assets'`), `route` (the snapshot path, else `'/'`) | Renders the blocks of a snapshot |
| `VitrantNodeList` | `nodes: ProjectedNode[]` | Renders nodes with a boundary each |
| `VitrantBlockBoundary` | `node: ProjectedNode` | Gives a block its context and catches errors. `VitrantNodeList` uses it |
| `VitrantSlot` | `name`, `annotated` (`false`), `tag` (`'div'`) | Renders a slot of the current block |
| `VitrantRichText` | `value`, `components` | Rich text |
| `VitrantTable` | `value`, `components` | Tables |
| `VitrantPageHost` | `state: VitrantPageState`, `page: Component`, `experiments` | Provides the page state. The module uses it |
| `VitrantEditView` | `session` (an edit session of `@vitrant/vue`), `site: EditViewSite` (`siteId`, `locale`, `route`, `assetBaseUrl?`, `headings?`, `manifest?`) | Renders the edited tree. The module uses it |

### Composables and functions for blocks and pages

```ts
useAnnotate(): (field?: string) => Readonly<Record<string, string>>
useAnnotateSlot(): (slot: string) => Readonly<Record<string, string>>
useBlockContext(): BlockContext
useRenderEnvironment(): RenderEnvironment
provideRenderEnvironment(environment: RenderEnvironment): void
createBlockContext(node: ProjectedNode, environment: RenderEnvironment): BlockContext
useVitrantImage(reference: MaybeRefOrGetter<unknown>, options?: MaybeRefOrGetter<VitrantImageOptions>): ComputedRef<VitrantImage | undefined>
vitrantImageOf(environment: RenderEnvironment, reference: unknown, options?: VitrantImageOptions, blockType?: string): VitrantImage | undefined
provideImageWidths(policy: ImageWidthPolicy): void
createImageWidthPolicy(table: ImageWidthTable, warn?: (message: string) => void): ImageWidthPolicy
requestedImageWidths(options: VitrantImageOptions, blockType: string | undefined, policy: ImageWidthPolicy | undefined): number[] | undefined
intrinsicSize(width: number, height: number, ref: AssetRef): { width: number; height: number }
assetUrl(baseUrl: string, ref: AssetRef, options?: AssetUrlOptions, tables?: AssetTables): string
assetResolutionOf(tables: AssetTables, ref: AssetRef): AssetResolution | undefined
resolveLink(environment, ref: LinkRef): ResolvedLink | undefined
hasText(value: unknown): value is string
renderRichText(value: unknown, components?: RichTextComponents): VNodeArrayChildren
useVitrantEmbed(address: MaybeRefOrGetter<unknown>, options?: MaybeRefOrGetter<VitrantEmbedOptions>): ComputedRef<VitrantEmbed>
embedOf(target: EmbedTarget | undefined, granted: boolean, options: VitrantEmbedOptions, grant: () => Promise<void>): VitrantEmbed
provideVitrantConsent(hook: VitrantConsentHook): void
createSessionConsent(): VitrantConsentHook
provideEmbedProviders(registry: Registry<EmbedProvider>): void
readFormValues(form: HTMLFormElement): Readonly<Record<string, string | boolean>>
submitVitrantForm(endpoint: string, payload: FormSubmitPayload, fetchImpl?: typeof fetch): Promise<FormSubmitResult>
useVitrantFormInput(key: string): ComputedRef<FormInputValue | undefined>
formInputAttributes(input: FormInputValue, id: string, invalid?: boolean): { id, name, required, type?, autocomplete?, 'aria-invalid'?, 'aria-describedby'? }
formInputProblems(value: unknown, field?: FieldDefinition): FormInputProblem[]
formDefinitionOf(node: FormTreeNode): FormDefinition | undefined
vitrantSettingsAssetUrl(settings: SiteSettings, reference: unknown): string | undefined
vitrantSettingsLink(settings: SiteSettings, reference: unknown): ResolvedLink | undefined
useVitrantPage(): VitrantPageState
useVitrantLanguageVersions(): VitrantLanguageVersion[]
useVitrantCountryVersions(): VitrantCountryVersion[]
vitrantPreviewEndOf(error: unknown): 'launch-closed' | 'preview-ended' | undefined
provideVitrantOwnPages(pages: { owns: (address: { locale, path }) => boolean; page: Component }): void
useVitrantOwnPages(): VitrantOwnPages | undefined
ownPageOf(pages: VitrantOwnPages | undefined, address: VitrantOwnAddress, found: boolean): Component | undefined
seoHead(snapshot: Pick<Snapshot, 'properties' | 'assets'>, input?: SeoHeadInput): SeoHead
vitrantHeadOf(snapshot: Pick<Snapshot, 'locale' | 'properties' | 'assets'>, input: SeoHeadInput): VitrantHead
structuredDataScript(value: unknown): string | undefined
describeDraftIssues(issues: VitrantDraftIssue[]): string
experimentsOf(resolution: object | null | undefined): Readonly<Record<string, string>> | undefined
routeSplitOf(site: LocaleSite, route: { path, query }): LocaleSplit
splitLocale(site: LocaleSite, urlPath: string, search?: string): LocaleSplit
localeSearchOf(site: { localeParameter? }, query: Record<string, unknown>): string
```

### Auto-imports

The module imports these. Their signatures:

```ts
useVitrantPreviewState(): VitrantPreviewState
useVitrantAddress(options?: { live?: boolean }): (address: string) => string
useVitrantMenus(locale?: MaybeRefOrGetter<string>): Promise<Ref<Readonly<Record<string, EntrySnapshot>>>>
useVitrantSettings(locale?: MaybeRefOrGetter<string>): Promise<Ref<SiteSettings>>
useVitrantSearch(locale?: MaybeRefOrGetter<string>): VitrantSearch
useVitrantFormSubmit(): { submit(input: Omit<FormSubmitPayload, 'site'>): Promise<FormSubmitResult> }
vitrantSitemapEntries(event: H3Event): Promise<readonly VitrantSitemapEntry[]>
vitrantSiteOrigin(event: H3Event): string | undefined
```

`useVitrantPage`, `useVitrantLanguageVersions`, `useVitrantCountryVersions`, and `vitrantPreviewEndOf` are in the list above. The server hook `vitrant:visitor-consent` gets `{ event: H3Event, allowed: boolean }`.

### Registry, annotation, and test helpers

You rarely need these.

```ts
createBlockRegistry(components: Readonly<Record<string, BlockComponent>>): BlockRegistry
mergeBlockRegistries(...registries: BlockRegistry[]): BlockRegistry
provideBlockRegistry(registry: BlockRegistry): void
useBlockRegistry(): BlockRegistry
annotationAttributes(node: ProjectedNode, renderMode: RenderMode, field?: string): AnnotationAttributes
slotAttributes(node: ProjectedNode, renderMode: RenderMode, slot: string): AnnotationAttributes
unknownBlockAttributes(node: ProjectedNode, renderMode: RenderMode): AnnotationAttributes
unresolvedAttributes(node: ProjectedNode, renderMode: RenderMode): AnnotationAttributes
blockErrorAttributes(node: ProjectedNode, renderMode: RenderMode, error: unknown): AnnotationAttributes
isHiddenNode(node: ProjectedNode): boolean
createVueAdapter(options: VueAdapterOptions): AdapterUnderTest
applyPatch(roots: ProjectedNode[], patch: TreePatch, entryId: EntryId): ProjectedNode[]
reportRects(container: Element): RectReport[]
```

`VueAdapterOptions` is `{ registry, entryId, document?, links?, assets? }`. `createVueAdapter()` is for adapter tests with `@vitrant/devkit/conformance`. `applyPatch()` throws for a patch that does not fit the tree. The entry `@vitrant/vue/conformance` exports `conformanceBlockRegistry`, the blocks of that test suite.

### Content sources

The module creates its own. Use these only in a script or a server route of yours.

```ts
createApiContentSource(options: { baseUrl: string; siteId: string; fetch?: typeof fetch }): ContentSource
createSnapshotContentSource(options: { store: SnapshotStore; site: SiteDescription }): ContentSource
resolveServed(source, site, path: string, locale: string): Promise<ContentResolution>
parseResolution(body: unknown): ContentResolution
parseSearchAnswer(body: unknown, text: string): SiteSearchAnswer
parseSiteDescription(body: unknown): SiteDescription
siteNotFoundMessage(siteId: string, apiUrl: string): string
```

A `ContentSource` has `name`, `resolve(path, locale)`, `menus(locale)`, `settings?(locale)`, `files(locale)`, `redirects(locale)`, `listRoutes(locale?)`, `describeSite()`, and `search(request)`. A `ContentResolution` has the `kind` `page`, `file`, `redirect`, `not-found`, or `site-not-found`.

### Constants and injection keys

| Name | Value or use |
| --- | --- |
| `DEFAULT_ASSET_BASE_URL` | `'/assets'` |
| `DEFAULT_IMAGE_SIZES` | `'100vw'` |
| `DEFAULT_RICH_TEXT_COMPONENTS`, `DEFAULT_TABLE_COMPONENTS` | The plain element maps |
| `EMBED_SANDBOX` | `'allow-scripts allow-same-origin allow-popups'` |
| `EMBED_REFERRER_POLICY` | `'strict-origin-when-cross-origin'` |
| `SEO_PROPERTIES`, `ROBOTS_OPTIONS`, `PREVIEW_ROBOTS` | See [The head](site.md#the-head) |
| `VITRANT_NO_SITE_YET_MESSAGE` | `'No site exists yet.'` |
| `VUE_ADAPTER_NAME` | `'adapter-vue'` |
| `VITRANT_PAGE_KEY` | The page state |
| `EXPERIMENTS_KEY` | The experiment parts of the visitor, `Record<string, string>` |
| `RENDER_ENVIRONMENT_KEY`, `BLOCK_CONTEXT_KEY`, `BLOCK_NODE_KEY`, `BLOCK_REGISTRY_KEY` | What a block renders with |
| `RENDER_ERROR_KEY`, `UNKNOWN_BLOCK_KEY` | Provide a function to hear about failed or unknown blocks |
| `VITRANT_CONSENT_KEY`, `VITRANT_EMBED_PROVIDERS_KEY`, `IMAGE_WIDTHS_KEY`, `VITRANT_OWN_PAGES_KEY` | The keys behind the `provide` functions |

### Types

| Type | Shape |
| --- | --- |
| `BlockProps` | `{ node: ProjectedNode, context: BlockContext }` |
| `BlockComponent`, `BlockRegistry` | A component with `BlockProps`, and the map by type |
| `AnnotationAttributes` | `Record<string, string>` |
| `VitrantPageState`, `VitrantHead`, `VitrantDraftIssue` | See [The page state](page.md#the-page-state) |
| `VitrantPreviewLaunch`, `VitrantPreviewEnd` | See [Previews](site.md#previews) |
| `VitrantLanguageVersion`, `VitrantCountryVersion`, `AlternateLink` | `{ locale, href }`, `{ country, locale, href }`, `{ hreflang, href }` |
| `VitrantImage`, `VitrantImageAttributes`, `VitrantImageOptions`, `ImageWidthPolicy`, `AssetTables` | See [Images](render.md#images). `AssetTables` is `{ assets?, assetToken? }` |
| `VitrantEmbed`, `VitrantEmbedFrame`, `VitrantEmbedOptions`, `VitrantEmbedState`, `VitrantConsentHook` | See [Embeds and consent](render.md#embeds-and-consent) |
| `FormSubmitPayload`, `FormSubmitResult` | See [Forms](render.md#forms) |
| `RichTextComponents`, `RichTextElement`, `RichTextElementType`, `TableComponents` | See [Rich text](render.md#rich-text) and [Tables](render.md#tables) |
| `SeoHead`, `SeoHeadInput`, `SeoLink` | See [The head](site.md#the-head) |
| `RenderEnvironment` | `siteId`, `locale`, `route`, `renderMode`, `links`, `assetBaseUrl`, `assets?`, `assetToken?`, `headings?`, `properties?`, `experiments?`, `imageWidths?` |
| `EditViewSite`, `VueAdapterOptions` | See above |
| `ContentSource`, `ContentSourceKind`, `ContentResolution`, `PublishedRoute`, `ApiContentSourceOptions`, `SnapshotContentSourceOptions` | `PublishedRoute` is `{ path, locale, publishedAt?, translationKey? }` |
| `SiteDescription` | `id`, `locales`, `defaultLocale`, `localePrefix`, `localeParameter?`, `url?`, `pathPrefix?`, `timeZone?`, `countries?`, `notFoundPath`, `delivery`, `search` |
| `SiteSearchRequest`, `SiteSearchAnswer`, `LocaleSite`, `LocaleSplit` | Search and language values |
| `SiteSettings` | The settings object |
| `VitrantBoardParts`, `VitrantBoardPart`, `VitrantBoardSection` | The style board of the theme library. Your frontend does not use them |
| `VitrantModuleOptions`, `VitrantBuildOptions`, `VitrantPublicConfig`, `VitrantRuntimeConfig`, `PublicConfigInput` | Also exported by the Nuxt entry |

### The Nuxt entry

`@vitrant/vue/nuxt` exports the module as its default export. Put its name into `modules`. The other exports are for tools that need the same rules as the module.

Types: `VitrantModuleOptions` (the options of [Module options](setup.md#module-options)), `VitrantBuildOptions` (the options plus `defaultLocale`, `localePrefix`, `url`, `timeZone`), `VitrantRuntimeConfig` (the server configuration at `useRuntimeConfig().vitrant`), `VitrantPublicConfig` (at `useRuntimeConfig().public.vitrant`), `PublicConfigInput`, `ContentSourceKind`.

`VitrantPublicConfig` has `siteId`, `frontendId`, `deploymentId`, `defaultLocale`, `locales`, `localePrefix`, `localeParameter?`, `formerLocaleParameter?`, `countries?`, `country?`, `timeZone?`, `url?`, `adminOrigins`, `adminOriginsDefault?`, `assetBaseUrl`, `assetBaseUrlDefault?`, `fileBaseUrl?`, `siteUrl?`, `search`, `sites?`.

| Name | Value |
| --- | --- |
| `CONTENT_SOURCES` | `['api', 'snapshot']` |
| `DEFAULT_API_URL` | `'http://127.0.0.1:4400'` |
| `DEFAULT_ADMIN_ORIGINS` | `http://127.0.0.1:5173`, `http://localhost:5173`, `http://127.0.0.1:4400`, `http://localhost:4400` |
| `DEFAULT_EXAMPLES_DIR` | `'_vitrant/examples'` |
| `LANGUAGE_PARAMETER_REFUSALS` | `{ noLanguage, prerendered, formerInUse }`, the sentences of the build |
| `SERVER_IMPORTS` | `['vitrantSitemapEntries', 'vitrantSiteOrigin']` |
| `BLOCKS_ALIAS`, `MANIFEST_ALIAS`, `PAGE_ALIAS`, `EDIT_FRAME_ALIAS`, `GENERATION_ALIAS`, `BOARD_ALIAS`, `MULTI_SITE_ALIAS`, `NUXT_RENDERER_MODULE`, `SERVER_ROUTES_MODULE` | The `#vitrant/` import names |
| `RESOLVE_ROUTE`, `MENUS_ROUTE`, `SETTINGS_ROUTE`, `FILES_ROUTE`, `SEARCH_ROUTE`, `FORMS_ROUTE`, `EDIT_ROUTE`, `PREVIEW_ROUTE`, `LEAVE_PREVIEW_ROUTE`, `HARNESS_ROUTE`, `BOARD_ROUTE`, `ASSET_FILES_ROUTE` | The paths of the module routes |

```ts
runtimeConfigOf(options: VitrantBuildOptions, rootDir: string, env): VitrantRuntimeConfig
publicConfigOf(options: VitrantBuildOptions, runtime: VitrantRuntimeConfig, input: PublicConfigInput, env): VitrantPublicConfig
withSiteLanguages(options: VitrantModuleOptions, run: { dev?: boolean; _prepare?: boolean }, env, say, fetcher?): Promise<VitrantBuildOptions>
adminOriginsOf(options: { adminOrigins?: string[] }, env, apiUrl?: string): string[]
assetBaseUrlOf(options, apiUrl: string, env): string
fileRedirectBaseOf(options, env): string
siteUrlOf(options, env): string | undefined
declaredSiteUrlOf(options, env): { siteUrl?: string; followsSite: boolean }
webhookSecretOf(options, env): string | undefined
webhookSecretBuildWarning(run: { dev?: boolean; _prepare?: boolean; _generate?: boolean }, env): string | undefined
searchSettingsOf(value: unknown): SiteSearchSettings
localesOf(options: { locales?, defaultLocale }): string[]
localeParameterOf(options: { localeParameter?, localePrefix?, delivery? }): string | undefined
formerLocaleParameterOf(options: { formerLocaleParameter?, localeParameter? }): string | undefined
frontendDeclarationOf(options, env?): FrontendDeclaration
examplesLocation(options: { examplesDir? }, nuxt): { directory: string; base: string }
nonEmpty(value: string | undefined): string | undefined
```
