---
title: 'Moodle Adapter — Navigation Delegation & Rendering Paths'
---

# Navigation Delegation & Rendering Paths

Reference for how a consumer plugin's Moodle navigation callbacks delegate to the adapter, how extensions register navigation items, and which rendering technology each navigation surface uses. Verified against `middag-php-moodle` `v2.0.0-rc.23` on 2026-12-15.

## The callbacks are the consumer's, and stay thin

Moodle exposes navigation extension points only as procedural callbacks in the consumer plugin's `lib.php`:

| Callback                                   | Moodle hook point  | Typical use                    |
| ------------------------------------------ | ------------------ | ------------------------------ |
| `{component}_extend_navigation()`          | Global navigation  | Main menu entry                |
| `{component}_extend_navigation_course()`   | Course navigation  | Per-course items               |
| `{component}_myprofile_navigation()`       | User profile       | A section on the profile page  |
| `{component}_render_navbar_output()`       | Navbar             | A dropdown on the top bar      |

Moodle offers no hook-based alternative for these four surfaces, so the callbacks are permanent scaffolding. They are not phased out as registry-based registration grows. Each follows the same delegation pattern and never carries business logic:

| Step | Responsibility                                                                                                                                         |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1    | Check capability or authentication first: through the framework's `CapabilityCheckerInterface` / `AuthenticatorInterface` (bound to `Security\MoodleCapabilityChecker` and `Http\Security\MoodleAuthenticator`) where DI is available, or the static `CapabilitySupport` / `AuthSupport` fallback in procedural code. No callback skips this step, so a navigation entry can never bypass authorization |
| 2    | Resolve the items through an extension or a service                                                                                                   |
| 3    | Render through Moodle's navigation API (`navigation_node`, `pix_icon`, …) or an adapter renderer                                                       |

A product may add further hooks of its own around these callbacks; the MIDDAG product, for example, lets extensions contribute content to its block through `local_middag_extend_block_middag_content()`.

## Adapter pieces

| Piece                                                 | Role                                                                                                                                                                                                                                                                         |
| ----------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Output\NavbarService::render(string $component, array $items, array $templateContext = [], string $ariaLabel = self::DEFAULT_ARIA_LABEL, string $toggleId = self::DEFAULT_TOGGLE_ID, string $menuId = self::DEFAULT_MENU_ID, string $capability = 'moodle/site:config')` (`@api`, called from the consumer's `render_navbar_output` callback) | Returns `''` unless the user holds `$capability` in the system context, or when no valid item is left; renders only the caller's items, with no defaults of its own (items support `icon`, `separator`, `badge`, `badge_color`); drops invalid items; renders the `{component}/navbar-usernavigation` Mustache template with Bootstrap 5 attributes on Moodle 5.0+ and Bootstrap 4 attributes below |
| `Http\Inertia\InertiaSharedProps::navigation(Request $request): NavigationTree` | Builds the three-level navigation tree for SPA pages from the `NavigationRegistryInterface` service (from `middag-io/ui`) bound in the container, marking the current route as active; returns the registry's [`NavigationTree`](../../ui/wire-contract#navigation-tree) value object (`tree`, `activeKey`, `footer`), which the `navigation` shared prop serializes |

`NavbarService` uses only wrappers from `Support/`; extensibility through hooks stays with its caller in `lib.php`, which sits outside the adapter.

## Registering navigation items

| Mechanism                                       | Role                                                                                         | Status                       |
| ----------------------------------------------- | -------------------------------------------------------------------------------------------- | ---------------------------- |
| A quick-access-links method on the extension (legacy plugin `get_quick_access_links()`) | Legacy registration path                                                                     | Being replaced progressively |
| `NavigationRegistryInterface` (`middag-io/ui`)  | Extensions register items during `boot()`; the adapter reads the registry for SPA navigation | Primary path going forward   |

The four `lib.php` callbacks are independent of this migration.

## Rendering paths

| Surface                                   | Technology                                     | Code                                                                                               |
| ----------------------------------------- | ---------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| Navbar dropdown (institutional navigation) | Mustache, native Moodle output                 | `src/Output/NavbarService.php`                                                                     |
| SPA product pages                         | Inertia                                        | `src/Http/Inertia/InertiaSharedProps.php`, `src/Http/Inertia/MoodleInertiaBootstrap.php`           |

The two paths coexist by design. The delegation pattern above is generic Moodle boundary behavior and does not depend on which technology a page uses.

## Enforcement state

| Clause                                                       | State                                       |
| ------------------------------------------------------------ | ------------------------------------------- |

Not in the table: the navigation callbacks live in the consumer plugin, so checking their capability test and their delegation is consumer code this package cannot check (MDL-001); keeping the four callbacks is a review judgment.

## Related

- [Boundary & Whitelist](./boundary-whitelist)
- [Routing Bridge](./routing-bridge-maturity): a similar coexistence of a framework-owned primary mechanism with Moodle-mandated entry points.
- [Frontend Build & Theme Bridge](./frontend-build-detail)

---

Decision record: MDL-001 in [`middag-php-moodle/docs/decisions`](https://github.com/middag-io/middag-php-moodle/tree/main/docs/decisions).
