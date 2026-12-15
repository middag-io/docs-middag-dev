---
title: 'framework — Inertia Protocol: Shared Props, SPA-Safe Redirects & Partial Reloads'
---

# Inertia Protocol: Shared Props, SPA-Safe Redirects & Partial Reloads

Reference for `middag-io/middag-php-framework`'s Inertia bridge (`Http/Inertia/`): shared props, SPA-safe redirects, asset versioning, the partial-reload wire format. Backs [FW-006](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-006-inertia-spa-bridge.md).

## Server-side placement

The server half of Inertia lives in this framework (`Http/Inertia/`), not in `middag-io/ui`: `ui` describes pages and never knows the transport. The bridge does not depend on any frontend framework. It was designed while the product frontend used Vue, and the later move to React (`@middag-io/react`) needed no change here.

## Rendering a response

```php
use Middag\Framework\Http\Inertia\InertiaAdapter;

return InertiaAdapter::render('Dashboard', ['items' => $items]);   // component + props
return InertiaAdapter::page($pageContract);                        // a middag-io/ui PageContract or Fragment
```

`render()` and `page()` return the `InertiaResponse` unconverted: the controller returns it, and `InertiaRequestListener` turns it into the HTTP response on `kernel.view`, for the main request it serves. A sub-request, or a guest product inside another product's request, gets a `LogicException` instead of a page built with the serving product's props. `InertiaResponse` reads the `X-Inertia` request header: an Inertia visit gets the JSON page object (`X-Inertia: true`, `Vary: X-Inertia`); a first visit gets the HTML bootstrap shell. Host-page and JSON responses come from the controller bases instead; see [Rendering Mode Selection](./rendering-mode-selection).

## Shared props

Shared props come only from services that implement `SharedPropsProviderInterface::provide(Request $request): array`. The interface autoconfigures the tag `middag.inertia.shared_props`. A provider is a private service that `InertiaRequestListener` reaches through the tagged iterator of its own container, in the order of the tag's `priority` (highest first). The listener calls the providers once, on the main request, and shares each returned key. A value that costs anything is returned as a `Closure`, resolved when the page is built, and skipped by a partial reload that did not request its key. Two providers that return the same key throw a `LogicException` naming both services. `InertiaConfiguration` has no shared-props argument any more.

The framework itself shares only these keys, and a provider that returns one of them throws:

| Prop | Registered by |
| --- | --- |
| `flash`, `errors` | `FlashShareListener` (one-shot session flash and validation errors) |
| `csrfToken` | `CsrfTokenShareListener` |

Everything else is host composition: an adapter registers its own shared props (identity, navigation, locale) as provider services of the product's container, building them from the `middag-io/ui` value objects ([Shared props](./ui/wire-contract#shared-props)). `errors` comes from `FlashedErrors::pull()`: a `FormErrors`, or a `FormErrorBags` when the request named an error bag, always a JSON object. A shared prop whose value or closure resolves to `null` is left off the wire; a local prop keeps its `null`.

## Redirects

| Call | Inertia visit | Plain visit | Use for |
| --- | --- | --- | --- |
| `InertiaAdapter::redirect($route, $params)` | `303 See Other` | `303` | Another Inertia page after `POST`/`PUT`/`DELETE`; the client re-GETs in place. |
| `InertiaAdapter::location($route, $params)` | `409` + `X-Inertia-Location` | `302` | A destination outside the SPA; the client does a full browser visit. |

On an Inertia request, the kernel also upgrades a `301` or `302` returned from a `PUT`, `PATCH` or `DELETE` to `303`, because the stock Inertia client mishandles them there; a redirect after a `POST` keeps its status. A plain redirect to a non-Inertia page from an SPA-served route is the anti-pattern `location()` exists for: the client would otherwise ignore it. Both calls need a URL generator, which the adapter sets at boot with `InertiaAdapter::setUrlGenerator()` or `useUrlGenerator()`; without one they throw.

## Asset versioning

`InertiaVersionManager::getVersion()` returns `{contract}.{build}`: the `middag-io/ui` page contract version (`ContractEnvelopeInterface::VERSION`), a dot, then the build part. The build part is a manual version when one was set (`setVersion()`), otherwise the MD5 of the configured bundle file (`setBundlePath()`), otherwise `dev` (for example `2.dev`). When an Inertia `GET` carries an `X-Inertia-Version` that differs from the server's, because either part changed, the response is `409` + `X-Inertia-Location` so the client reloads the whole page.

## Partial reloads

The client sends `X-Inertia-Partial-Component` together with `X-Inertia-Partial-Data` (keys to include) or `X-Inertia-Partial-Except` (keys to drop). The response honours them only when the partial component matches the rendered component, and filters shared and page props server-side. `X-Inertia-Reset` lists merge props the client should replace rather than merge. This is the mechanism `middag-io/ui`'s `Table` block relies on for server-side sort, filter and pagination without a full reload.

## Protocol version 3

Beyond the partial reloads and asset versioning above, the framework implements these parts of the Inertia v3 protocol: lazy props (`optional`), deferred props (`defer`), and prop merging (`merge`/`deepMerge`) — in `Http/Inertia/{DeferProp,MergeProp,OptionalProp}.php`. The page object it emits carries `component`, `props`, `url` and `version`, and, when present, `deferredProps`, `rescuedProps`, `mergeProps`, `deepMergeProps` and `matchPropsOn`. The other page-level keys of `@inertiajs/core` 3.x (`flash`, `encryptHistory`, `clearHistory`, `prependProps`, `scrollProps`, `onceProps` and `sharedProps`) are not emitted; flash messages travel as a shared prop.

## Known gaps

- **No SSR.** The bridge is SPA-only; `Http/Inertia/` contains no server-side rendering code.
- **A built frontend is required.** Inertia is a runtime dependency: an unbuilt frontend fails as an error, not a silent fallback.
- **Shared props need discipline.** Every extension can register shared props, and nothing guards against the map growing into a global data dump.
- **Process-wide state.** The shared-prop map, the URL generator and the version are static, one per PHP process; this is one of the bounded static exceptions listed in [Architecture](../explanation/architecture).

## Protocol-version disambiguation

"Inertia v3" here refers to the Inertia.js **wire protocol** version (lazy/`optional`, deferred/`defer`, `merge`/`deepMerge`, partial reloads, asset versioning) — the transport this reference describes. `middag-io/ui` versions its page contract on a **different axis**: the `version` that every page and fragment carries (see [UI wire contract](./ui/wire-contract#envelopes-and-version)). Its optional capabilities (polling, confirmation dialogs, notifications, column cell variants — see [Page composition contract](./ui/composition-levels-and-capabilities#optional-capabilities-in-the-php-contract)) are data in that contract, layered on top of whatever Inertia protocol version ships underneath. The `ui` contract version is the first part of the Inertia asset version (see [Asset versioning](#asset-versioning)), so a contract change forces a full reload; the Inertia wire-protocol version is independent of both.

Verified against `middag-php-framework/main@c9daec5` on 2026-11-04.
