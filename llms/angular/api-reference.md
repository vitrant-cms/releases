# Angular: API reference

This file is one of the topic files of the Angular docs. Read [setup.md](setup.md) first. [llms.txt](../llms.txt) says when to read each file.

## Contents

- [API reference](#api-reference)

## API reference

Read this when you need the exact signature of an export.

The entries of `@vitrant/angular`:

| Import path | Use it in | Contents |
| --- | --- | --- |
| `@vitrant/angular` | Browser and server code | Blocks, rendering, page state, head, images, forms, and every name of `@vitrant/core` |
| `@vitrant/angular/router` | Application code | Routes, edit and preview, menus, settings, search, providers |
| `@vitrant/angular/server` | `server.ts`, server configuration, and schema files | Server, request handler, and every name of `@vitrant/core/server` |
| `@vitrant/angular/build` | Node tools only | Build step and command line |
| `@vitrant/angular/conformance` | Tests only | The adapter under the shared conformance tests |

Never import `/server` or `/build` from code that runs in the browser. A schema file is no browser code: only Node loads it.

### Entry @vitrant/angular

#### Directives and components

All are standalone. Add each one that your template uses to `imports`.

| Export | Selector | Inputs |
| --- | --- | --- |
| `VitrantSnapshotView` | `[vitrantSnapshotView]` (structural) | `vitrantSnapshotView: SnapshotViewData`, `renderMode` (default `production`), `route`, `assetBaseUrl`, `experiments` |
| `VitrantEditView` | `[vitrantEditView]` (structural) | `vitrantEditView: EditSession`, `site: EditViewSite` |
| `VitrantSlot` | `[vitrantSlot]` (structural) | `vitrantSlot: string`, `annotated: boolean` (default `false`) |
| `VitrantSlotContainer` | `[vitrantSlotContainer]` | `vitrantSlotContainer: string` |
| `VitrantField` | `[vitrantField]` | `vitrantField: string` |
| `VitrantNodeList` | `[vitrantNodeList]` (structural, inside a block) | `vitrantNodeList: readonly ProjectedNode[]` |
| `VitrantRichText` | `[vitrantRichText]` (structural) | `vitrantRichText: unknown`, `components?: RichTextComponents` |
| `VitrantTable` | `[vitrantTable]` (structural) | `vitrantTable: unknown`, `components?: TableComponents` |
| `VitrantChildren` | `[vitrantChildren]` (structural) | None |
| `VitrantImageElement` | `img[vitrantImage]` | `vitrantImage: unknown`, `vitrantImageOptions?: VitrantImageOptions` |
| `VitrantEmbedFrameElement` | `iframe[vitrantEmbedFrame]` | `vitrantEmbedFrame: VitrantEmbedFrame \| undefined` |
| `VitrantEditBox` | `vitrant-edit-box` | `nodes: readonly ProjectedNode[]`. Used by the adapter. |
| `VitrantPlaceholder` | `vitrant-placeholder` | `text: string`. Used by the adapter. |

#### Functions

```text
injectVitrantPage(): Signal<VitrantPageState>
injectVitrantExperiments(): Signal<VitrantExperiments>
injectVitrantLanguageVersions(): Signal<readonly VitrantLanguageVersion[]>
injectVitrantCountryVersions(): Signal<readonly VitrantCountryVersion[]>
injectBlockContext(): BlockContext
injectBlockNode(): Signal<ProjectedNode>
injectRenderEnvironment()                 the environment of the view, for vitrantImageAttributes()
provideVitrantBlocks(registry: BlockRegistry): EnvironmentProviders
createBlockRegistry(components: Readonly<Record<string, BlockComponent>>): BlockRegistry
mergeBlockRegistries(...registries: readonly BlockRegistry[]): BlockRegistry
injectVitrantImage(reference: Signal<unknown>, options?: MaybeSignal<VitrantImageOptions | undefined>): Signal<VitrantImage | undefined>
vitrantImageAttributes(environment, reference: unknown, options?: VitrantImageOptions, blockType?: string): VitrantImage | undefined
provideVitrantImageWidths(table: ImageWidthTable, warn?: (message: string) => void): EnvironmentProviders
injectVitrantEmbed(address: Signal<string | undefined>, options?: MaybeSignal<VitrantEmbedOptions>): Signal<VitrantEmbed>
provideVitrantConsent(hook: VitrantConsentHook): EnvironmentProviders
provideVitrantEmbedProviders(registry: Registry<EmbedProvider>): EnvironmentProviders
injectVitrantFormSubmit(endpoint?: string, options?: { fetch?: typeof fetch }): VitrantFormSubmit
injectVitrantFormInput(key: string): Signal<FormInputValue | undefined>   the form-input field key of the current block
vitrantHeadEntries(head: VitrantHead): VitrantHeadEntries
describeDraftIssues(issues: readonly VitrantDraftIssue[]): string
hasText(value: unknown): value is string
```

The form input helpers `formInputAttributes`, `formInputProblems`, `formDefinitionOf`, `readFormValues`, and the types `FormInputValue`, `FormInputProblem`, and `FormInputSetting` come from `@vitrant/core`. This entry exports them too.

`VitrantHeadService` is an injectable with `apply(head: VitrantHead): void` and `clear(): void`.

`vitrantHeadEntries()` returns `{ title, lang, meta, links, scripts }`, for a head that you write yourself, for example into a feed. A `links` item is `{ rel: 'canonical' | 'alternate', href, hreflang? }`. A `meta` item is `{ name?, property?, content }`. A `scripts` item is `{ type: 'application/ld+json', text }`.

`vitrantImageAttributes()` builds image data outside a signal, for example in a method of a child component of a block:

```ts
import { Component, computed, input } from '@angular/core'
import { vitrantImageAttributes, injectRenderEnvironment } from '@vitrant/angular'

@Component({
  selector: 'app-thumbnails',
  template: `
    @for (image of thumbnails(); track $index) {
      <img [src]="image.attributes.src" [alt]="image.attributes.alt" loading="lazy" />
    }
  `,
})
export class Thumbnails {
  private readonly environment = injectRenderEnvironment()
  readonly images = input.required<readonly unknown[]>()
  protected readonly thumbnails = computed(() =>
    this.images().flatMap((reference) => vitrantImageAttributes(this.environment, reference, { widths: [320] }) ?? []),
  )
}
```

#### Values and tokens

| Export | Type | Meaning |
| --- | --- | --- |
| `VITRANT_TAGS` | tuple of tag names | The tags that a rich text or table map can name |
| `DEFAULT_RICH_TEXT_COMPONENTS` | `RichTextComponents` | The default map |
| `DEFAULT_TABLE_COMPONENTS` | `TableComponents` | The default map |
| `VITRANT_FORMS_ENDPOINT` | `'/_vitrant/forms'` | The default form endpoint |
| `VITRANT_PAGE_STATE` | `InjectionToken<WritableSignal<VitrantPageState \| undefined>>` | The state of the page. Read it, never set it. |
| `VITRANT_PAGE_EXPERIMENTS` | `InjectionToken<WritableSignal<VitrantExperiments>>` | The parts of the page |
| `VITRANT_BLOCK_CONTEXT`, `VITRANT_BLOCK_NODE` | `InjectionToken` | The values of the current block |
| `VITRANT_BLOCK_REGISTRY` | `InjectionToken<BlockRegistry>` | The registry |
| `VITRANT_IMAGE_WIDTHS` | `InjectionToken` | The width policy |
| `VITRANT_CONSENT` | `InjectionToken<VitrantConsentHook>` | The consent hook |
| `VITRANT_EMBED_PROVIDERS` | `InjectionToken<Registry<EmbedProvider>>` | The provider registry |
| `VITRANT_RENDER_ENVIRONMENT` | `InjectionToken` | The environment of the view |
| `VITRANT_RENDER_REPORTER` | `InjectionToken<RenderReporter>` | Provide it to observe failed and unknown blocks |

Provide a reporter to count render failures:

```ts
import type { Provider } from '@angular/core'
import { VITRANT_RENDER_REPORTER, type RenderReporter } from '@vitrant/angular'

const reporter: RenderReporter = {
  error: (error, node) => console.error(`block ${node.type} failed`, error),
  unknown: (node) => console.warn(`block ${node.type} has no component`),
}

export const renderReporterProvider: Provider = { provide: VITRANT_RENDER_REPORTER, useValue: reporter }
```

#### Types

`BlockComponent`, `BlockInputs`, `BlockRegistry`, `BlockContext`, `ProjectedNode`, `EditViewSite` (`{ siteId, locale, route, assetBaseUrl?, headings? }`), `SnapshotViewData` (`siteId`, `locale`, `path`, `root`, `links`, `headings`, `properties`, `assets` of a snapshot), `VitrantExperiments`, `VitrantPageState`, `VitrantHead`, `VitrantDraftIssue`, `VitrantPreviewLaunch`, `VitrantLanguageVersion`, `VitrantCountryVersion`, `VitrantImage`, `VitrantImageAttributes`, `VitrantImageOptions`, `MaybeSignal<T>` (`T` or `Signal<T>`), `VitrantEmbed`, `VitrantEmbedState`, `VitrantEmbedFrame`, `VitrantEmbedOptions`, `VitrantConsentHook`, `VitrantFormSubmit`, `VitrantFormSubmitInput`, `VitrantFormSubmitOptions`, `FormSubmitPayload`, `FormSubmitResult`, `VitrantHeadEntries`, `VitrantLinkEntry`, `VitrantMetaEntry`, `VitrantScriptEntry`, `RenderReporter`, `RichTextComponents`, `TableComponents`, `VitrantRendering` (`VitrantTag` or a component type), `VitrantTag`.

### Entry @vitrant/angular/router

```text
vitrantRoutes(options: VitrantRoutesOptions): Routes
vitrantServerRouteTable(specs: readonly VitrantServerRouteSpec[]): ServerRoute[]
vitrantPrerenderParams(route: VitrantServerRouteSpec, specs: readonly VitrantServerRouteSpec[]): () => Promise<Record<string, string>[]>
provideVitrant(): EnvironmentProviders
provideVitrantServer(server: VitrantServer): EnvironmentProviders
provideVitrantSiteServer(fallback: VitrantServer): EnvironmentProviders
injectVitrantConfig(): VitrantPublicConfig
injectVitrantMenus(locale?: MaybeSignal<string>): Signal<VitrantMenus>
injectVitrantSettings(locale?: MaybeSignal<string>): Signal<SiteSettings>
injectVitrantSearch(locale?: MaybeSignal<string>): VitrantSearch
injectVitrantEditing(): VitrantEditing
injectVitrantPreviewState(): Signal<{ isPreview, leaveUrl, issues, viewedAs?, launch?, sitePreview }>
injectVitrantPreviewEnd(): Signal<'launch-closed' | 'preview-ended' | undefined>
injectVitrantAddress(): (address: string) => string
vitrantSettingsAssetUrl(settings, reference): string | undefined
vitrantSettingsLink(settings, reference): ResolvedLink | undefined
```

| Export | Kind | Meaning |
| --- | --- | --- |
| `VitrantRoutesOptions` | type | See [The routes](setup.md#the-routes) |
| `VitrantRouteHost` | component | The route component that draws your page, not-found, or ended component |
| `VitrantRouteResult` | type | `page`, `not-found` (with `NotFoundInputs`), `ended` (with `code`), `unavailable`, `redirect`. In the route data key `vitrant`. |
| `NotFoundInputs`, `NotFoundPlace` | types | The inputs of your not-found component |
| `vitrantPageResolver`, `vitrantNotFoundResolver`, `vitrantEntryPreviewResolver`, `vitrantSitePreviewResolver` | `ResolveFn<VitrantRouteResult>` | The resolvers of the Vitrant routes. `vitrantRoutes()` uses them. |
| `VitrantEditPage` | component | The default edit page |
| `VitrantEditing` | class | `session`, `site`, `status` signals |
| `VitrantHarnessPage` | component | The harness |
| `VitrantMenus`, `VitrantSearch` | types | See [Menus](templates.md#menus) and [Search](site.md#search) |
| `VITRANT_SERVER` | `InjectionToken` | The server of a server render, `null` in the browser |
| `VitrantPublicConfig`, `VitrantRenderMode` (`prerender`, `server`, `client`), `VitrantServerRouteSpec` (`{ path, renderMode, headers }`) | types | |

`injectVitrantConfig()` gives the public settings in a component:

```ts
import { Component, computed } from '@angular/core'
import { injectVitrantConfig } from '@vitrant/angular/router'

@Component({ selector: 'app-build-id', template: `<small>{{ id() }}</small>` })
export class BuildId {
  private readonly config = injectVitrantConfig()
  protected readonly id = computed(() => this.config.deploymentId)
}
```

### Entry @vitrant/angular/server

```text
sharedVitrantServer(config: VitrantBuildConfig, env, options?: SharedServerOptions): VitrantServer
createVitrantServer(config: VitrantBuildConfig, env, dependencies?: VitrantServerDependencies): VitrantServer
createVitrantRequestHandler(options: VitrantRequestHandlerOptions): VitrantRequestHandler
createVitrantSites(config: VitrantBuildConfig, env, dependencies?: VitrantSitesDependencies): VitrantSites
createVitrantSiteHandler(options: VitrantSiteHandlerOptions): VitrantSiteHandler
webRequestOf(build: () => Request): Request | Response
vitrantServerSettingsOf(config: VitrantBuildConfig, env): VitrantServerSettings
publicConfigOf(settings: VitrantServerSettings): VitrantPublicConfig
sitemapXmlOf(entries): string
robotsTextOf(origin: string | undefined, basePath: string): string
NO_SITE_MESSAGE = 'No site answers at this address.'
```

`env` is a record of variables, normally `process.env`.

| Export | Meaning |
| --- | --- |
| `sharedVitrantServer()` | One server per deployment id in a process. Use it in `server.ts` and in the server configuration. `SharedServerOptions`: `exitCodeOnError` (default `false`: it throws), `visitors`, `sources`, `extensionName`, `recordDeadlineMs`. |
| `createVitrantServer()` | A new server each call. `VitrantServerDependencies`: `source`, `send` (fetch), `now`, `visitors`, `randomBytes`, `revalidated(event)`, `sources`, `extensionName`, `recordDeadlineMs`. For tests and special servers. |
| `createVitrantRequestHandler()` | `VitrantRequestHandlerOptions`: `server`, `render(request)`, `purge?`. The result is `(request, reach?) => Promise<Response \| null>`. `reach` is the servers of the other addresses of a site. |
| `createVitrantSites()` | `VitrantSites`: `settings`, `resolve(request)`, `step(request)`, `clear()`. `VitrantSitesDependencies`: `addresses`, `descriptions`, `send`, `now`, `visitors`, `sourceOf`, `warn`. |
| `createVitrantSiteHandler()` | `VitrantSiteHandlerOptions`: `render(request, context)`, `purge?`. The result is `(request, site) => Promise<Response \| null>`. |
| `webRequestOf()` | Returns the request, or a 404 response when the platform cannot build it |
| `vitrantServerSettingsOf()` | The settings that a server runs with |
| `sitemapXmlOf()`, `robotsTextOf()` | The texts of the two files, for a server of your own |

| Type | Meaning |
| --- | --- |
| `VitrantServer` | `settings`, `source` (the content source), `site`, `lookups`, `tables`, `files`, `publicConfig`, `send`, `now`, `revalidated?` |
| `VitrantBuildConfig` | The generated `vitrantBuild` |
| `VitrantServerSettings` | `VitrantBuildConfig` with the variables applied: also `webhookSecret`, `extensionSecret`, `trustProxy`, `tableTtlMs`, `assignmentSecrets`, `countryHeader`, `segmentsHeader`, `fileBaseUrl`, `siteKey` |
| `VitrantSite` | `{ key, resolution, server, reach? }` |
| `VitrantSiteStep` | `{ kind: 'answer', response }`, `{ kind: 'site', site, address, request? }`, or `{ kind: 'free' }` |
| `VitrantRequestContext` | The context that `angularApp.handle()` gets for a site |
| `PurgeHook`, `PurgeSite` | `(paths, site?, languages?) => void \| Promise<void>`, `{ siteId, prefix, origin? }`. `languages` holds the languages whose pages are all wrong. |
| `VitrantVisitorOptions` | See [Rules about the visitor](site.md#rules-about-the-visitor) |
| `VitrantRequestHandler`, `VitrantRequestHandlerOptions`, `VitrantSiteHandler`, `VitrantSiteHandlerOptions`, `VitrantServerDependencies`, `VitrantSitesDependencies`, `SharedServerOptions`, `VitrantPublicConfig` | As above |

Routes that the handler answers:

| Route | Answers | Cache | Called by |
| --- | --- | --- | --- |
| `GET /sitemap.xml`, `GET /robots.txt` | Sitemap and robots | `max-age=0, must-revalidate` | Crawlers |
| `GET /_vitrant/preview?token=&to=` | Sets the preview cookie, redirects with 303 | `no-store` | Admin, shared links |
| `GET /_vitrant/leave-preview?to=` | Removes the cookie, redirects | `no-store` | Preview notice |
| `POST /_vitrant/revalidate` | `{ ok, event, paths, locales }` | `no-store` | Vitrant webhook |
| `GET /_vitrant/extension`, `POST /_vitrant/extension/record-source/search`, `POST /_vitrant/extension/record-source/get`, `POST /_vitrant/extension/form-destination/submit` | The description of the record sources and form destinations, or their answers. 401 for every refused call | `no-store` | The Vitrant API |
| `GET /_vitrant/menus?locale=` | The menus | `no-store`, or the visitor headers | Browser |
| `GET /_vitrant/settings?locale=` | `{ settings }` | `no-store` | Browser |
| `GET /_vitrant/files` | The file table | `no-store` | Adapter |
| `GET /_vitrant/search?q=&locale=&limit=` | Search hits | `no-store` | Browser |
| `POST /_vitrant/forms` | Relays a submission to the API | `no-store` | Form blocks |
| `GET /_vitrant/assets/**` | A proxied asset, with range requests | The `cache-control` of the API | Browser |
| `GET /_vitrant/config` | The public settings | `no-store` | Browser |
| `GET /_vitrant/resolve?address=` | The decision of a page for a client navigation | The mode of the page | Router |

`OPTIONS` answers 204.

### Entry @vitrant/angular/build

```text
runVitrantBuildStep(run: VitrantBuildRun): Promise<VitrantBuildResult>
pushBuildManifest(result: VitrantBuildResult, options: VitrantBuildOptions, log?: BuildLog): Promise<void>
startVitrantWatch(run): Promise<VitrantWatch>          run: { projectRoot, options, env, log, onSynced? }
syncsManifest(env, apiUrl: string): boolean
vitrantBuildOptionsOf(given: VitrantProjectOptions, env, application: { staticOutput: boolean; baseHref?: string }): VitrantBuildOptions
workspaceProjectOf(directory: string, requested?: string): Promise<WorkspaceProject>
vitrantServerRoutes(delivery, site: ServerRouteSite, options?: { staticOutput?: boolean; sites?: boolean }): readonly VitrantServerRouteSpec[]
vitrantDeliverySupport(options?: { staticOutput?: boolean; sites?: boolean })
registrySourceOf(registryFile: string, entries: readonly BlockComponentEntry[]): string
componentClassOf(source: string): string | undefined
runCli(args: readonly string[], env?): Promise<number>
COMMANDS: readonly string[]
```

Types: `BuildLog` (`(level, text) => void`), `VitrantBuildRun` (`projectRoot`, `options`, `env`, `mode`, `log`, `deploymentId?`, `fetch?`), `VitrantBuildResult` (`manifest`, `config`, `routes`, `written`), `VitrantBuildOptions`, `VitrantProjectOptions` (the `vitrant` options of `angular.json`), `BlockComponentEntry`, `ServerRouteSite`, `VitrantServerRouteSpec`, `VitrantWatch` (`close()`, `settled()`), `WorkspaceProject` (`name`, `root`, `vitrant`, `staticOutput`, `baseHref`).

### Entry @vitrant/angular/conformance

For a project that tests the Angular binding with `@vitrant/devkit/conformance`. A site project does not need it.

| Export | Meaning |
| --- | --- |
| `createAngularAdapter(options)` | The binding as an adapter under test. `options`: `registry`, `entryId`, `zone?`, `incrementalHydration?`. It adds `errors()` and `clearErrors()`. |
| `applyPatch(roots, patch, entryId)` | Applies a tree patch to projected nodes |
| `conformanceBlockRegistry` | The fixture blocks of the conformance cases |
| `FRAMEWORK_ATTRIBUTES` | Attributes that Angular itself writes |
| `ANGULAR_ADAPTER_NAME` | `'adapter-angular'` |
| `AngularAdapter`, `AngularAdapterOptions` | Types |

### Builders

| Builder | Options |
| --- | --- |
| `@vitrant/angular:application` | Every option of `@angular/build:application`, plus `vitrant` |
| `@vitrant/angular:dev-server` | The options below, plus `vitrant` |

| Dev server option | Default | Effect |
| --- | --- | --- |
| `buildTarget` | Required | The build target |
| `port` | `4200` | Port |
| `host` | `localhost` | Host |
| `proxyConfig`, `ssl`, `sslKey`, `sslCert`, `define`, `headers`, `open`, `verbose`, `servePath`, `hmr`, `poll`, `inspect` | As Angular | As Angular |
| `allowedHosts` | `[]` | As Angular |
| `liveReload`, `watch` | `true` | As Angular |
| `prebundle` | `true` | `true` or `{ exclude }`. The `@vitrant` packages, `cookie`, and `zod` are always excluded. |

The `vitrant` options of the two builders are the [table above](setup.md#the-vitrant-options). The dev server takes the `vitrant` options of the build target. A key in the `vitrant` options of the dev server replaces the same key.
