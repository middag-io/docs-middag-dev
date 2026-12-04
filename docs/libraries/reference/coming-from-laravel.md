---
title: 'Coming from Laravel'
---

# Coming from Laravel

How the concepts a Laravel developer knows map to each library. Each library fills only its own section. Related: [Documentation minimum](./documentation-minimum), [PHP Libraries](../).

## ui

`middag-io/ui`: pending — filled by the ui docs batch.

## framework

The rule: a Laravel name in `middag-io/framework` means the Laravel behaviour, or the difference is listed here. Where a record lists no difference, the behaviour is Laravel's.

| API | What is the same | What differs | Record |
| --- | ---------------- | ------------ | ------ |
| Facade | `swap()`, `getFacadeAccessor()`, the per-class `$cached` switch; a swapped instance is what later resolutions return. | Only facade accessors can be swapped, and `swap()` checks the type. `getFacadeAccessor()` is `public static`. No Mockery helpers. Clearing a swap restores the accessor. A slot that already holds another container is cleared and rebound, with a warning. | [FW-022](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-022-container-discovery-and-facades.md) |
| `FormRequest` | `AbstractFormRequest::input()` merges query and body, the body wins; trim then `''` to `null`, except password fields. | Rules are Symfony constraints. Authorization is `#[Auth]` on the action, with no `authorize()`. A failure is a 422 body or an Inertia flash and a 303 back, with no `$redirect` properties. Files are not part of the input. Normalization is scoped to `input()`, not global middleware. | [FW-019](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-019-argument-resolution-and-input.md) |
| `validated()` | Returns only the declared fields. | A failure throws `MiddagValidationException`. | [FW-019](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-019-argument-resolution-and-input.md) |
| Flash with redirect | A message is one-shot: read once, then gone. | The flash is Symfony's `FlashBag`: `add()` appends. `AbstractController::flash()` writes it. Validation errors live in a separate store that survives one redirect. After PUT, PATCH and DELETE on an Inertia request the redirect is a 303. | [FW-021](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-021-session-flash-and-csrf.md), [FW-006](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-006-inertia-spa-bridge.md) |
| Model | Events, global and local scopes, casts, `newCollection()`. | Events fire in `save()` and `delete()`, and `updating` fires on every update (no dirty tracking). Soft delete and after-commit dispatch are not shipped. Casts have no object cache, and date casts return `DateTimeImmutable`. `addGlobalScope()` applies to subclasses, and a closure scope needs a string id. | [FW-013](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-013-repository-persistence-boundary.md) |
| `Collection` | `map()` and `filter()` keep keys, `each()` stops on `false`, `contains()` forms, `pluck()`. | Immutable, and a closed subset of Laravel's methods. The raw builder returns a list of arrays, not a collection of `stdClass`. | [FW-013](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-013-repository-persistence-boundary.md) |
| Route middleware | A class that acts before and after the action. | `#[Middleware]` takes class-strings, has no `$next`, no `only` or `except`, and runs in two phases around argument resolution. | [FW-001](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-001-psr15-http-kernel-boundary.md) |

**Static points**

State is per instance. Static mutable state exists only on a closed list, and each point has a reset or override seam:

- the Inertia configuration and its request-scoped shared props;
- the Model slot: the connection resolver, the cast container, the event dispatcher, the scopes and the listeners;
- the facade slot: the container, its resolved instances and its swaps;
- the host identity, the environment hint, the debug tracer and two caches derived from code.

An architecture test fails on any new static point, on a listed point that has left `src/`, and on a listed seam that is not a public static method. Each host product boots its own kernel and scopes the Model and facade slots with its own, so two products in one process never share them. See [FW-016](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-016-statics-as-a-bounded-exception.md).

## Moodle adapter

`middag-io/moodle`: pending — filled by the Moodle adapter docs batch.

## WordPress adapter

`middag-io/wordpress`: pending — filled by the WordPress adapter docs batch.

## Demo application

`middag-io/demo-standalone`: pending — filled by the demo docs batch.
