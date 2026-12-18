# Next: API reference

This file is one of the topic files of the Next docs. Read [setup.md](setup.md) first. [llms.txt](../llms.txt) says when to read each file.

## Contents

- [API reference](#api-reference)

## API reference

Read this when you need the exact name or signature of an export.

### The command vitrant-next

```bash
vitrant-next init [--static] [--dir <project folder>]
vitrant-next after-build --project <folder> [--out <folder>]
```

| Command or flag | Effect |
| --- | --- |
| `init` | Writes the integration files. It never overwrites or deletes |
| `--static` | Writes the files of a static export |
| `--dir` | The project folder. Default: the working directory |
| `after-build` | Runs the step after a build: the export clean-up and the manifest push. `next build` runs it itself |
| `--project` | Required. The project folder |
| `--out` | The export folder. Default `out` |
| `--help`, or no command | Prints the usage, exit code 0 |

| Exit code | Meaning |
| --- | --- |
| 0 | Done |
| 1 | A file has other content, is old, or is in the way. The output says what to do. For `after-build`: the step failed |
| 2 | Wrong usage |

### @vitrant/react

The tables list the names of the React binding. The entry also exports every name of `@vitrant/core`, such as the schema types, the value guards, and `DEFAULT_ASSET_BASE_URL`. `@vitrant/react/server` exports every name of `@vitrant/core/server`. Import it in server code only. The files of [core/](../core/overview.md) describe those names.

Components:

| Name | Props or signature | Note |
| --- | --- | --- |
| `VitrantSnapshotView` | `{ snapshot, registry, renderMode? = 'production', assetBaseUrl? = '/assets', route? = snapshot.path ?? '/', imageWidths?, page?, experiments? }` | Draws an entry with no element around it |
| `VitrantNodeList` | `{ nodes, environment }` | Draws projected nodes |
| `VitrantSlot` | `BlockProps & { name: string; annotated?: boolean }` | Draws a slot |
| `VitrantRichText` | `{ value, components? }` | Rich text |
| `VitrantTable` | `{ value, components? }` | A table |
| `VitrantSiteConfigProvider` | A React provider of `VitrantPublicConfig` | Client. The integration sets it. It also gives the base path to `formSubmitterOf()`. Use it in tests |
| `VitrantConsentContext` | `Context<VitrantConsentHook \| undefined>` | Client |
| `VitrantEmbedProvidersContext` | `Context<Registry<EmbedProvider> \| undefined>` | Client |

Hooks (client components only):

| Name | Signature |
| --- | --- |
| `useVitrantEmbed` | `(address: unknown, options?: VitrantEmbedOptions) => VitrantEmbed` |
| `useVitrantSearch` | `(locale?: string, write?: (address: string) => string) => VitrantSearch` |
| `useVitrantPublicConfig` | `() => VitrantPublicConfig`. The config of the site of the page |
| `useVitrantSiteConfig` | `() => VitrantPublicConfig \| undefined`. Only the provided value |

Page and context:

| Name | Signature |
| --- | --- |
| `vitrantPublicConfig` | `() => VitrantPublicConfig`. Throws without a build configuration |
| `vitrantPageOf` | `(context: BlockContext) => VitrantPageFacts \| undefined` |
| `vitrantPageFactsOf` | `(state: VitrantPageState, experiments?, site?: Pick<VitrantPublicConfig, 'basePath'>) => VitrantPageFacts` |
| `vitrantPreviewStateOf` | `(state: VitrantPageState, place: { path: string; basePath?: string }) => VitrantPreviewState` |
| `vitrantAddressOf` | `(page: Pick<VitrantPageFacts, 'sitePreview'> \| undefined) => (address: string) => string` |
| `vitrantLanguageVersionsOf` | `(context: BlockContext) => readonly { locale, href }[]` |
| `vitrantCountryVersionsOf` | `(context: BlockContext) => readonly { country, locale, href }[]` |
| `snapshotEnvironmentOf` | `(snapshot: EntrySnapshot, options) => VitrantEnvironment` |
| `describeDraftIssues` | `(issues: readonly VitrantDraftIssue[]) => string` |

`vitrantAddressOf()` is for addresses that you build by hand. Links of `resolveLink()` and paths in listings are already right inside a launch preview.

`VitrantPreviewState` is `{ isPreview, leaveUrl, issues, viewedAs?, launch?, sitePreview }`. `isPreview` is true for a draft outside the admin frame.

`VitrantPublicConfig` is `{ siteId, frontendId, deploymentId, defaultLocale, locales, localePrefix, localeParameter?, formerLocaleParameter?, countries?, country?, url?, adminOrigins, assetBaseUrl, fileBaseUrl?, siteUrl?, basePath?, search }`. It reaches the browser and holds no secret.

Blocks, annotations, and registry:

| Name | Signature or content |
| --- | --- |
| `annotatorOf` | `(props: BlockProps) => (field?: string) => AnnotationAttributes` |
| `slotAnnotatorOf` | `(props: BlockProps) => (slot: string) => AnnotationAttributes` |
| `annotationAttributes`, `slotAttributes` | The attribute builders below the two functions above. Use the functions above in blocks |
| `blockErrorAttributes`, `unknownBlockAttributes`, `unresolvedAttributes` | The attributes of the editor placeholders. The adapter uses them |
| `isHiddenNode` | Says if an editor hid a node. `VitrantNodeList` already skips it |
| `createBlockRegistry` | `(registrations: Record<string, { component, client? }>) => BlockRegistry` |
| `mergeBlockRegistries` | `(...registries: BlockRegistry[]) => BlockRegistry` |
| `createImageWidthPolicy` | `(table, warn?) => ImageWidthPolicy`. `vitrant-blocks` already exports one |

You need `createBlockRegistry()` only for a test or a tool of your own. The build writes the registry of your app.

```tsx
import { type BlockProps, createBlockRegistry } from '@vitrant/react'

function Plain({ node }: BlockProps) {
  return <p>{String(node.props['text'] ?? '')}</p>
}

export const testRegistry = createBlockRegistry({ note: { component: Plain } })
```

Values and helpers:

| Name | Signature |
| --- | --- |
| `blockImageOf` | `(props, reference, options?) => VitrantImage \| undefined` |
| `vitrantImageOf` | `(environment, reference, options?, blockType?) => VitrantImage \| undefined` |
| `embedOf` | `(target, granted: boolean, options, grant) => VitrantEmbed`. The pure part of `useVitrantEmbed` |
| `createSessionConsent` | `() => VitrantConsentHook`. Consent for the browser session |
| `formSubmitterOf` | `(context, endpoint?) => (input) => Promise<FormSubmitResult>`. Sends the content path of the entry. The default endpoint is `FORMS_ENDPOINT` below the base path |
| `FORMS_ENDPOINT` | `'/_vitrant/forms'`, below the base path |
| `readFormValues` | `(form) => Record<string, string \| boolean>` |
| `hasText` | `(value: unknown) => value is string` |
| `vitrantSettingsAssetUrl` | `(settings, reference) => string \| undefined` |
| `vitrantSettingsLink` | `(settings, reference) => ResolvedLink \| undefined` |
| `DEFAULT_RICH_TEXT_COMPONENTS`, `DEFAULT_TABLE_COMPONENTS` | The default maps |

Types: `AlternateLink`, `AnnotationAttributes`, `BlockComponent`, `BlockProps`, `BlockRegistration`, `BlockRegistry`, `VitrantConsentHook`, `VitrantCountryVersion`, `VitrantDraftIssue`, `VitrantEmbed`, `VitrantEmbedFrame`, `VitrantEmbedOptions`, `VitrantEmbedState`, `VitrantEnvironment`, `VitrantHead`, `VitrantImage`, `VitrantImageAttributes`, `VitrantImageOptions`, `VitrantLanguageVersion`, `VitrantNodeListProps`, `VitrantPageFacts`, `VitrantPageProps`, `VitrantPageState`, `VitrantPreviewLaunch`, `VitrantPreviewPlace`, `VitrantPreviewState`, `VitrantPublicConfig`, `VitrantRichTextProps`, `VitrantSearch`, `VitrantSlotProps`, `VitrantSnapshotViewProps`, `VitrantTableProps`, `FormElements`, `FormSubmitInput`, `FormSubmitPayload`, `FormSubmitResult`, `ImageWidthPolicy`, `RenderEnvironment`, `RichTextComponents`, `RichTextElement`, `RichTextElementProps`, `SeoHead`, `SeoHeadInput`, `SeoLink`, `SnapshotEnvironmentOptions`, `TableCellProps`, `TableComponents`, `TableHeaderCellProps`, `TablePartProps`.

The binding is the same for a React app without Next. [react.md](../react.md) describes it.

### @vitrant/react/edit

Client only. The integration uses it on the edit page. In a Next project you need only `useVitrantMenus` and `useVitrantSettings`.

| Name | Signature or content |
| --- | --- |
| `useVitrantMenus` | `(locale: string) => VitrantMenus \| undefined` |
| `useVitrantSettings` | `(locale: string) => SiteSettings \| undefined` |
| `VitrantEditView` | `{ session: EditSession, site: EditViewSite, registry }`. Draws the tree of an edit session |
| `sessionViewStoreOf` | `(session) => SessionViewStore` |
| `VitrantMenus` | `Record<string, EntrySnapshot>` |
| `EditViewProps` | The props of `VitrantEditView` |
| `EditViewSite` | `{ siteId, locale, route, assetBaseUrl?, headings?, manifest?, imageWidths? }` |
| `SessionView` | `{ roots, properties, experiments, links, assets, assetToken }` |
| `SessionViewStore` | `{ subscribe, getSnapshot }` |

### @vitrant/react/next

For `next.config.ts` and server code.

| Name | Signature |
| --- | --- |
| `withVitrant` | `(nextConfig, options: VitrantNextOptions) => (phase: string) => Promise<NextConfig>` |
| `vitrantMenusOf` | `(locale, options?: { sitePreview?: boolean }) => Promise<VitrantMenus>` |
| `vitrantSettingsOf` | `(locale) => Promise<SiteSettings>` |
| `vitrantSitemapEntries` | `(request?) => Promise<VitrantSitemapEntry[]>` |
| `vitrantSiteOrigin` | `(request) => string \| undefined`. One site only |
| `vitrantSiteOriginOf` | `(request) => Promise<string \| undefined>` |
| `vitrantMetadataOf` | `(head: VitrantHead) => VitrantMetadata`. The Next metadata of a page head, for a page that you build yourself |
| `runVitrantBuild` | `(input: VitrantBuildInput) => Promise<VitrantBuildOutput>`. The build step, for your own tools |
| `VitrantNextOptions` | See [withVitrant](setup.md#withvitrant) |
| `VitrantMetadata` | `{ title?, description?, robots?, alternates?: { canonical?, languages? }, openGraph?, other? }` |
| `VitrantOpenGraph` | `{ title?, description?, url?, images?: { url }[] }` |
| `VitrantBuildInput` | `{ settings, deploymentId, env, basePath, log: { info, warn }, deliverySupport?, exported? }` |
| `VitrantBuildOutput` | `{ manifest, discovered, blocks, generatedDirectory, registryPath, manifestPath, written }` |

### @vitrant/react/next/*

You use these only in the one-line route files. Never call them from your code.

| Entry | Exports | Used in |
| --- | --- | --- |
| `next/page` | `default`, `generateMetadata`, `generateStaticParams` | `[[...path]]/page.tsx`, `layout.tsx` |
| `next/site-layout` | `default` | `[[...path]]/layout.tsx` |
| `next/export-page` | `default`, `generateMetadata`, `generateStaticParams` | The export route files |
| `next/tools-layout` | `default` | `(tools)/layout.tsx` |
| `next/edit-page` | `default`, `metadata` | `/_vitrant/edit` |
| `next/harness-page` | `default`, `metadata` | `/_vitrant/harness` |
| `next/live-page` | `default`, `generateMetadata` | `/_vitrant/live` |
| `next/entry-preview-page` | `default`, `generateMetadata` | `/_vitrant/preview/<entry>` |
| `next/site-preview-page` | `default`, `generateMetadata` | `/_vitrant/site-preview` |
| `next/not-found-layout` | `default`, `generateStaticParams` | The 404 layout |
| `next/not-found-page` | `default`, `generateMetadata`, `generateStaticParams` | The 404 page |
| `next/handlers` | `GET`, `HEAD`, `OPTIONS`, `POST` | `%5Fvitrant/[...vitrant]/route.ts` |
| `next/proxy` | `proxy(request: NextRequest): Promise<NextResponse>` | `src/proxy.ts` |
| `next/instrumentation` | `register(): Promise<void>` | `src/instrumentation.ts` |
| `next/aliases` | Types of the eight aliases | `src/vitrant/aliases.d.ts` |
| `next/build-complete` | `default`, a Next adapter | Set by `withVitrant()` |
| `next/default-root-layout`, `next/default-edit-frame`, `next/default-not-found`, `next/default-preview-end`, `next/default-preview-pending` | `default` | Used when your file is missing |

The entry `@vitrant/react/conformance` is for tests of an adapter. A site does not need it.

### The routes

| Route | Answers | Cache | Called by |
| --- | --- | --- | --- |
| `GET /<path>` | A published page, a redirect, a file, or 404 | By delivery mode | Visitors |
| `GET /_vitrant/edit` | The edit page. Query `route`, `locale`, `kind`, `template` | `no-store` | The admin frame |
| `GET /_vitrant/harness?block=<type>[&capture]` | One block. Wherever the route file exists, also in production | `no-store` | You |
| `GET /_vitrant/preview?token=&to=` | 303 with the preview cookie | `no-store` | Preview links |
| `GET /_vitrant/preview/<entry>` | The draft of one entry | `no-store` | The admin and preview links |
| `GET /_vitrant/leave-preview?to=` | 303, removes the cookie | `no-store` | The leave link |
| `GET /_vitrant/site-preview/<address>` | A page of a launch | `no-store` | Launch preview links |
| `GET /_vitrant/live/<path>` | The live page in the admin frame during a preview session | `private, no-store` | The proxy |
| `GET /_vitrant/menus?locale=&edit=1` | `{ menus }` | `no-store` | The edit page |
| `GET /_vitrant/settings?locale=&edit=1` | `{ settings }` | `no-store` | The edit page |
| `GET /_vitrant/search?q=&locale=&limit=` | `{ available, mode, ... hits }` | `no-store` | `useVitrantSearch` |
| `GET /_vitrant/files?locale=` | The file addresses of a language | `no-store` | The integration |
| `GET /_vitrant/assets/<id>/file` | An original file. `HEAD` too | As the API sends it. `no-store` on a 404 or 502 | File addresses |
| `POST /_vitrant/forms` | The answer of the form API. At most 64 KB | `no-store` | `formSubmitterOf` |
| `POST /_vitrant/revalidate` | `{ ok, event, paths, tags }`. At most 256 KB | `no-store` | The webhook of Vitrant |
| `GET /_vitrant/extension`, `POST /_vitrant/extension/record-source/search`, `POST /_vitrant/extension/record-source/get`, `POST /_vitrant/extension/form-destination/submit` | The description of the record sources and form destinations, or their answers. 401 for every refused call | `no-store` | The Vitrant API |
| `GET /admin/vitrant-not-found/<language>` | The source of the 404 answer | Internal | The proxy |

A wrong method answers 405, and `OPTIONS` answers 204 with `Allow`.
