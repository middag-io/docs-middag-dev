---
title: 'Works like Symfony'
---

# Works like Symfony

Where each library follows Symfony conventions, so a Symfony developer can predict its behavior. Each library fills only its own section. Related: [Documentation minimum](./documentation-minimum), [PHP Libraries](../).

## The rule

1. **A Symfony name means Symfony behaviour.** A Symfony attribute, interface, service id or event that a library accepts behaves as it does in Symfony, call by call. Where a library cannot or will not do so, the difference is in its section below. **A difference that is not written down is a bug** — report it on the library's repository.
2. **A difference exists only for a reason that is written down.** Every exception below names what it buys: a host that is not a Symfony application, a failure that would otherwise be silent, or a security default.
3. **This page is the map; each library's own page is the detail.** The normative text is the `API-STABILITY.md` of each repository.

| Library | Its own page |
| ------- | ------------ |
| `middag-io/framework` | [Works like Symfony](https://github.com/middag-io/middag-php-framework/blob/main/docs/works-like-symfony.md) |
| `middag-io/demo-standalone` | [Works like Symfony](https://github.com/middag-io/middag-php-demo-standalone/blob/main/docs/works-like-symfony.md) — every Symfony API the demo uses, with the file that uses it |
| `middag-io/moodle` | [API-STABILITY, Works like Symfony](https://github.com/middag-io/middag-php-moodle/blob/main/API-STABILITY.md#works-like-symfony) |
| `middag-io/wordpress` | [API-STABILITY](https://github.com/middag-io/middag-php-wordpress/blob/main/API-STABILITY.md) |
| `middag-io/ui` | [Relation to Symfony](https://github.com/middag-io/middag-php-ui/blob/main/API-STABILITY.md#relation-to-symfony) |

## ui

`middag-io/ui` uses no Symfony component: its only runtime requirement is PHP, and a test fails on any other `require` entry and on a Symfony class named in `src/`. Where a shape follows a Symfony one, the library copies the shape, not the code: `FlashMessages` takes the array a session flash bag returns. The normative text is [Relation to Symfony](https://github.com/middag-io/middag-php-ui/blob/main/API-STABILITY.md#relation-to-symfony).

**Deliberate exceptions**

These are the places where a Symfony reader would assume something that does not hold.

| Where | What differs from Symfony | Why |
| ----- | ------------------------- | --- |
| `Form\FieldConstraints` | HTML5-style hints for the client (`required`, `min`, `max`, `minLength`, `maxLength`, `pattern`, `step`), not Validator constraints, and they do not map to `Assert\*` classes. The date hints of `date` and `datetime` fields are hints too. | `ui` validates nothing; the server validates the submission. [UI-001](https://github.com/middag-io/middag-php-ui/blob/main/docs/decisions/UI-001-zero-dependency-contracts-package.md) |
| `params` of `Shared\ValueObject\Translatable` and `Form\FieldMessage` | Keyed by the bare placeholder name (`count`), not `%count%` and not `{{ count }}`; `domain` is required, so a translation intent is `{key, domain, params?}`. | `ui` resolves no translation; the host translator does, on its own placeholder syntax. |
| `Form\FieldMessage` | It has the shape of a `ConstraintViolation` (a message, a translation key and placeholder values) without implementing `ConstraintViolationInterface`; it serializes to `{message, key, domain, params?}`. | A plain value object keeps the package free of the Validator. |

Every type carries `@api` or `@internal`; an untagged type is outside the promise. The renderers that put these contracts on the wire are Symfony code in `middag-io/framework`; see its section below.

## framework

`middag-io/framework` is Symfony underneath, so a Symfony developer can predict most of it. Where it differs, the difference is on purpose and a record states it.

**Follows Symfony**

| Area | What it is |
| ---- | ---------- |
| HTTP kernel | Symfony's own `HttpKernel` with the `kernel.*` events; PSR-15 is an optional edge. [FW-001](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-001-psr15-http-kernel-boundary.md) |
| Routing and arguments | `#[Route]` read by Symfony's attribute loader, the argument resolvers, `#[MapRequestPayload]`, `#[MapQueryString]`. [FW-019](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-019-argument-resolution-and-input.md) |
| Container | A compiled Symfony container, private services, autowiring and compiler passes. [FW-012](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-012-kernel-boot-lifecycle.md), [FW-022](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-022-container-discovery-and-facades.md) |
| Events | The Symfony event dispatcher for the kernel and for application events. [FW-007](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-007-signal-hook-reactive-model.md) |
| Messenger | Symfony Messenger for the command bus, its transports, retry and failure transport. [FW-008](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-008-command-bus-async-job-model.md) |
| Session, flash, CSRF | The Symfony `Session` and `FlashBag`, and the `symfony/security-csrf` token manager. [FW-021](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-021-session-flash-and-csrf.md) |
| Validation, errors | The Symfony Validator and serializer; the error envelope follows Symfony's problem body. [FW-010](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-010-typed-exception-hierarchy.md), [FW-019](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-019-argument-resolution-and-input.md) |
| Infrastructure | Password hasher, mailer, HTTP client, cache and translation contracts. [FW-023](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-023-infrastructure-services-on-symfony-contracts.md) |
| Validation constraints | `Assert\*` are Symfony constraints, validated by the Symfony Validator, including in forms. [FW-003](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-003-schema-first-forms-form-request-escalation.md) |
| Password hashing | `symfony/password-hasher`, with `NativePasswordHasher` as the default. [FW-023](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-023-infrastructure-services-on-symfony-contracts.md) |

**Deliberate exceptions**

| Exception | What differs | Record |
| --------- | ------------ | ------ |
| PSR-15 edge | The kernel is never PSR-15. `Psr15RequestHandler` wraps it only for a product that composes PSR-15 middleware, and a PSR-7 response cannot stream. | [FW-001](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-001-psr15-http-kernel-boundary.md) |
| `#[Auth]` | Not `#[IsGranted]`: no voters, no expression, no subject. It declares a `CapabilityRequirement` that the host checks, and an undeclared route requires login. | [FW-002](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-002-attribute-routing-controller-auth-model.md), [FW-020](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-020-access-and-security-invariant.md) |
| Route middleware in two phases | `#[Middleware]` runs on `kernel.controller` and `kernel.response`, takes class-strings and has no `$next`. | [FW-001](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-001-psr15-http-kernel-boundary.md) |
| Inertia | The framework chooses 303 after PUT, PATCH and DELETE, and 409 with `X-Inertia-Location` for a hard redirect. | [FW-006](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-006-inertia-spa-bridge.md) |
| `CommandSerializer` | Replaces Symfony's serializers as the Messenger default, so a queue row cannot name a class or a stamp. | [FW-008](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-008-command-bus-async-job-model.md) |
| `#[RecurringCommand]` | Schedules a command object; `#[AsCronTask]` calls a service. | [FW-008](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-008-command-bus-async-job-model.md) |
| Idle listener | `StopWorkerWhenIdleListener` stops a worker on an empty queue, which Symfony does not do. | [FW-008](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-008-command-bus-async-job-model.md) |
| `HookManager` | WordPress grammar: priority 10 by default, lower first, no `stopPropagation()`, and filters. It is not built on the dispatcher. | [FW-007](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-007-signal-hook-reactive-model.md) |
| The `has()` interface | `TranslationProbeInterface` answers `has()` because a host catalogue cannot be enumerated. | [FW-023](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-023-infrastructure-services-on-symfony-contracts.md) |
| `ViolationKeyMap` | Short dotted keys in the `validators` domain, because a Moodle string id accepts only identifier characters. | [FW-023](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-023-infrastructure-services-on-symfony-contracts.md) |
| HMAC | `HmacSignatureVerifier` is an own primitive over a string; `symfony/webhook` is not used. | [FW-023](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-023-infrastructure-services-on-symfony-contracts.md) |
| Access and CSRF in the gate | One listener decides login, capability and CSRF before route middleware and argument resolution, and CSRF applies to every route of a composition that has a session. | [FW-020](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-020-access-and-security-invariant.md), [FW-021](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-021-session-flash-and-csrf.md) |
| Errors | `HttpKernel` is built with `handleAllThrowables: true`, so a `\Error` reaches the renderer and the log. | [FW-001](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-001-psr15-http-kernel-boundary.md) |
| Forms | The form engine is not Symfony Form: fields are declared as data and rendered by `middag-io/ui`. There is no `FormType`, no `FormBuilderInterface`, no form theme and no `handleRequest()`. | [FW-003](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-003-schema-first-forms-form-request-escalation.md) |
| Extra fields | An undeclared field in the post is dropped in silence; Symfony Form with `allow_extra_fields: false` raises `ExtraFieldsException`, and there is no option here that turns it into an error. | [FW-003](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-003-schema-first-forms-form-request-escalation.md) |
| Password length | A password over the hasher's 4096-byte limit is a 422 on the field, counted in bytes, instead of the exception Symfony's hasher throws. | [FW-023](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-023-infrastructure-services-on-symfony-contracts.md) |

## Moodle adapter

`middag-io/moodle` runs the framework's Symfony kernel inside Moodle. Where Symfony's grammar and Moodle's collide, a Symfony piece behaves as in Symfony and a Moodle API behaves as in Moodle. The differences below are host exceptions, each with its reason; the normative text is [Works like Symfony](https://github.com/middag-io/middag-php-moodle/blob/main/API-STABILITY.md#works-like-symfony).

| Exception | What differs | Why |
| --------- | ------------ | --- |
| Response emitter | `MoodleResponseEmitter` sends the first value of each header with replace and the rest appended, keeps `no-store` and the protective headers Moodle queued, and never calls `send()`, `fastcgi_finish_request()` or `flush()`. | Moodle has already queued headers and owns the end of the request. [MDL-023](https://github.com/middag-io/middag-php-moodle/blob/main/docs/decisions/MDL-023-httpfoundation-entry-and-host-emitter.md) |
| Native router bridge | A request through Moodle's `r.php` is converted with the PSR-7 bridge and does not stream: a `StreamedResponse` is buffered. | Moodle's router needs a PSR-7 response; serve a stream from the plugin entry. |
| Session | The Symfony `Session` and `FlashBag` over Moodle's session: no save, no regenerate, no id change. `regenerate()`, `setId()` and `setName()` throw. | The id and the write belong to Moodle's session manager. [MDL-025](https://github.com/middag-io/middag-php-moodle/blob/main/docs/decisions/MDL-025-session-storage-and-flash.md) |
| Cache | `cache.app` is a Symfony cache adapter over a MUC area the plugin declares in `db/caches.php`; without the area it throws, never falls back to memory. | Moodle's cache stores are configured by the site. |
| Mail transport | A Symfony mailer transport over `email_to_user()` that refuses Cc, Bcc, more than one attachment and `cid:` parts before anything is sent. | `email_to_user()` cannot express them. |
| `_plugin_base` | A route of a controller in another plugin carries that plugin's entry point (`ajax.php` or `index.php`), and its URLs are generated under it. | Moodle serves each plugin from its own scripts. |
| Facade slot | A product's facade base declares its own slot with `facadeSlot()`; the default slot is refused at boot. | Several products share one PHP process. |
| Recurring commands | `#[RecurringCommand]` is projected to `db/tasks.php`; `every:`, time zones, jitter, `transports`, seconds and macros are refused. | Moodle's cron has five fields, one time zone and one schedule per task class. [MDL-027](https://github.com/middag-io/middag-php-moodle/blob/main/docs/decisions/MDL-027-messenger-host-receiver-and-scheduled-projection.md) |

A type with no stability tag is `@internal`. The capability answers of each port are in [Adapter capabilities](./adapter-capabilities#moodle-adapter).

## WordPress adapter

`middag-io/wordpress` runs the framework's Symfony kernel inside WordPress. Where Symfony's grammar and WordPress's collide, a Symfony piece behaves as in Symfony and a WordPress API behaves as in WordPress. The differences below are host exceptions, each with its reason.

| Exception | What differs | Why |
| --------- | ------------ | --- |
| REST entry | A REST route is registered with `register_rest_route()` through `WpRestKernel`; its permission callback is the framework gate and its response goes back to WordPress as a `WP_REST_Response`. `#[Route]` fields WordPress cannot honour (`host`, `schemes`, `condition`, `options`, `locale`, `format`, `stateless`, `alias`) are refused. | WordPress matches and serves REST routes itself. |
| Admin entry | The admin page is matched and emitted on `admin_init`; a `200` HTML page is printed inside the admin shell. | WordPress owns the admin shell. |
| Front entry | A front route runs only when WordPress matched its rewrite rule; front routes need pretty permalinks. | WordPress parses the front request. |
| Session | The Symfony `Session` over a record tied to WordPress's session token: no regenerate. | WordPress rotates its own token at login and logout. |
| Cache | `cache.app` is a Symfony cache adapter over the object cache, or transients without a persistent one, in the plugin's own group. | The site configures the object cache. |
| Mail transport | A Symfony mailer transport over `wp_mail()` that refuses inline parts, unsafe addresses and headers, and `Return-Path`/`Resent-*`, before anything is sent. | `wp_mail()` cannot express them on every supported WordPress version. |
| Messenger | Transports over Action Scheduler (WP-Cron single events without it) and a failure table; the action's whole argument, the encoded message body and headers (stamps included) with the envelope fields, is at most 7936 characters of JSON. | Action Scheduler stores 8000 characters per action. |
| Recurring commands | `#[RecurringCommand]` with a fixed frequency of 60 seconds or more runs on WP-Cron; a cron expression or a calendar frequency needs Action Scheduler; anything else fails the boot. | WP-Cron runs intervals only. |
| Facade slot | A plugin's facade base declares its own slot with `facadeSlot()`; the default slot is refused at boot. | Several plugins share one PHP process. |
| Container | Every service is private; `Kernel::get()` reads only facade accessors and the ids the plugin lists in `hostEntries()`. The compiled container is dumped under uploads, keyed by the site's salt. | WordPress callbacks reach the container by id; several plugins share one process. |

A type with no stability tag is `@internal`. The capability answers of each port are in [Adapter capabilities](./adapter-capabilities#wordpress-adapter).

## Demo application

`middag-io/demo-standalone` uses the framework the Symfony way, and the same classes run on the three targets. See [Demo Application](/framework/reference/demo-standalone/).

| Pattern | Where the demo uses it |
| ------- | ---------------------- |
| `#[Route]` | On the controllers of `domain/Http/`, with paths relative to a prefix the shell owns (`/tickets`, never `/local/middaghelpdesk/tickets`). |
| `#[MapRequestPayload]`, `#[MapQueryString]`, `#[MapUploadedFile]` | `POST /api/tickets/dto` binds the typed `TicketDto`; the ticket queue maps its query string to `TicketQueueParams`; the attachment upload receives an `UploadedFile`. |
| Messenger | Handlers carry `#[AsMessageHandler]`; `EscalateSlaCommand` and `MailNewTicketCommand` carry `#[AsMessage(transport: 'async')]`. The standalone worker is `messenger:consume async scheduler_default`, with `messenger:failed:show` and `debug:scheduler` beside it. On Moodle and WordPress the same messages run on adhoc tasks or Action Scheduler. |
| Event listeners | `#[AsEventListener]`, for example the listener of `TicketCreated` that sends the new-ticket mail through the bus. |
| Login throttling | The standalone login limits failed attempts with `symfony/rate-limiter` on two keys, email plus client IP and client IP alone, as Symfony's login throttling does. |
| Bundle | `domain/` plays the part of a bundle: one module class, `HelpdeskModule`, registers it, and each shell plays the part of the application that owns the kernel and the entry point. |

Where the demo departs from Symfony, the framework does: access is `#[Auth]` with a capability key, not `#[IsGranted]`, and the schedule is `#[RecurringCommand]` on a command object (`cron: '*/5 * * * *'` and `every: '1 day'`), not `#[AsCronTask]`.
