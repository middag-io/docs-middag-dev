---
title: 'Works like Symfony'
---

# Works like Symfony

Where each library follows Symfony conventions, so a Symfony developer can predict its behavior. Each library fills only its own section. Related: [Documentation minimum](./documentation-minimum), [PHP Libraries](../).

## ui

`middag-io/ui`: pending — filled by the ui docs batch.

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

## Moodle adapter

`middag-io/moodle`: pending — filled by the Moodle adapter docs batch.

## WordPress adapter

`middag-io/wordpress`: pending — filled by the WordPress adapter docs batch.

## Demo application

`middag-io/demo-standalone`: pending — filled by the demo docs batch.
