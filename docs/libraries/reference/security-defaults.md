---
title: 'Security defaults'
---

# Security defaults

What each library does safely without configuration, and what stays the application's decision. Each library fills only its own section. Related: [Documentation minimum](./documentation-minimum), [PHP Libraries](../).

## ui

`middag-io/ui` builds data and renders nothing, so its defaults are about what reaches the wire. The normative text is the Security section of [`API-STABILITY.md`](https://github.com/middag-io/middag-php-ui/blob/main/API-STABILITY.md#security).

| Default | What `ui` does | What stays with the host and the client |
| ------- | -------------- | --------------------------------------- |
| Unsafe URL schemes | Every URL field of the contract refuses `javascript:`, `data:` and `vbscript:` with an `InvalidArgumentException`, ignoring case, whitespace and control characters. Loose block data is checked at any depth. Proven by `tests/Architecture/UrlSchemeGuardTest.php`, which fails when a URL key of the schema has no guard. | Which other schemes and hosts a link may point to. The guard refuses what is unsafe; it is not an allow-list. See [URL fields](/framework/reference/ui/wire-contract#url-fields). |
| Escaping | None: text, labels and flash messages are data, carried as given. | The client escapes every string when it renders it, and host templates escape what they print. |
| `markdown_panel` content | Carried unchanged; the client renders it as HTML. | The caller passes only trusted content, unless the client renderer sanitizes it. |
| Rich text values | Carried as an HTML string. | The host sanitizes it when it stores it and when it outputs it; the client never injects the received HTML. |
| Authorization | `capability` is an opaque token; `ui` checks nothing. | The host adapter maps the token to its permission check and filters what the user may see. |
| CSRF | `csrfToken` is a shared prop slot only. | The framework or the host adapter issues and verifies the token. |
| Validation | `FieldConstraints` and the `validation` prop are client hints; `ui` validates nothing. | The server validates every submission on its own terms. |

## framework

`middag-io/framework` ships a standalone composition and the contracts the host adapters implement, so its defaults are about access, the session, the response and what leaves the process. The normative text is the decision records ([FW-020](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-020-access-and-security-invariant.md), [FW-021](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-021-session-flash-and-csrf.md), [FW-023](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-023-infrastructure-services-on-symfony-contracts.md)) and [`API-STABILITY.md`](https://github.com/middag-io/middag-php-framework/blob/main/API-STABILITY.md). On a host, the adapter binds the ports and the host owns the session, the user and the capabilities.

| Default | What the framework does | What stays with the host and the app |
| ------- | ----------------------- | ------------------------------------ |
| Auth by default | A route with no `#[Auth]` requires login when an authenticator is bound. `#[Auth(login: false)]` is the only opt-out. The gate runs before argument resolution, so an anonymous caller gets 401, never a validation error. Proven by `tests/Http/Security/AccessDefaultMatrixTest.php`. | Binding the authenticator and the capability checker, and what each capability token means. |
| Boot failure | A declaration whose port is missing, or a `Public` default next to a bound authenticator, fails the boot. What the boot cannot see fails closed at runtime. Proven by `tests/Http/DependencyInjection/BootFailsOnUnverifiedAuthTest.php`. | Fixing the binding; the framework never falls back to open. |
| CSRF | Part of the access gate, active whenever an authenticator or a session is bound, on every unsafe method, with an Origin check next to the token. A missing verifier never opens the gate. Refusal is 403. See [FW-021](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-021-session-flash-and-csrf.md). | The host's own token (Moodle `sesskey`, WordPress nonce) behind the verifier port. |
| Cookie flags | The standalone session cookie is `HttpOnly`, `SameSite` at least `Lax` (a stricter ini value stays), `Secure` when the request is secure behind the trusted proxies, with strict session mode. The `XSRF-TOKEN` cookie is readable on purpose: the Inertia client reads it. | Trusted proxies and hosts, HTTPS, and the host's own session cookie. |
| Login and logout | The standalone authenticator rotates the session id on login (`tests/Http/Auth/SessionAuthenticatorTest.php`), clears the CSRF storage, and invalidates the session on logout. | A host rotates its own session and token; the adapter's session storage says whether the framework may regenerate (`supportsRegenerate()`). |
| Cache-Control | A response that used the session is `private`, `max-age=0`, `must-revalidate`, whatever it carried before. | Longer caching, by the documented opt-out header, only for responses with no session data. |
| Errors without detail | A 5xx never shows its message or trace; only a host `debug` of `true` adds a `debug` member, and a 4xx never has one. A 4xx shows its message only when the framework's own exception or an `HttpException` was thrown on purpose; any other 4xx shows the status text. Proven by `tests/Http/DefaultExceptionRendererTest.php`. | The host's debug decision, and the text of the exceptions it throws on purpose. |
| Inertia page object | The mount id must match a plain HTML id or `setAppId()` throws. The id and the `data-page` payload are escaped in every output path, and prop metacharacters are hex-escaped. Proven by `tests/Http/Inertia/InertiaAppIdEscapeTest.php` and `InertiaResponseTest.php`. | Which props are shared: they reach the client. Never share a secret. |
| Extra fields | `AbstractFormRequest::validated()` returns only the declared fields, and a DTO ignores undeclared keys unless the product sets `allow_extra_attributes: false`. See [FW-019](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-019-argument-resolution-and-input.md). | Declaring every field an action reads: URL data is part of the input. |
| Open redirect | `redirectBack()` accepts only the same host. The saved target path is a local path and query, never a full URL. Proven by `tests/Http/Security/TargetPathTest.php`. | Any redirect an action builds by hand. |
| SQL | Values are always bound, and every identifier is validated when the method is called. Proven by `tests/Database/SqlIdentifierTest.php`. See [FW-013](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-013-repository-persistence-boundary.md). | SQL strings the app writes itself, and the adapter's dialect. |
| Queue without `unserialize` | `CommandSerializer` never calls `unserialize()`, never builds a class named by a row and accepts a closed list of stamps. A row that cannot be decoded goes to the failure transport as an opaque string. Proven by `tests/Bus/CommandSerializerTest.php`. See [FW-008](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-008-command-bus-async-job-model.md). | What a command's `toPayload()` and `fromPayload()` carry. |
| Log redaction | The logger chain is the injected logger, then `RedactingLogger`, then `FailSafeLogger`; the kernel's error listener logs a 5xx redacted and without argument values. Proven by `tests/Http/EventListener/ErrorListenerRedactionTest.php` and `tests/Logging/RedactingLoggerTest.php`. | Anything an app writes to a logger outside that chain. |
| Path traversal | The filesystem port refuses a path with `..` or a NUL byte and touches nothing outside its root; the conformance kit holds every adapter to it. See [FW-024](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-024-ports-stability-and-conformance-kit.md). | The adapter's root, and the files the app serves. |
| SSRF | The standalone HTTP client refuses loopback, private, link-local and metadata addresses on the first request and on every redirect hop, pins the checked address, and drops `Authorization` and `Cookie` on a cross-origin redirect. The opt-out is an argument of `HttpClientFactory::create()`, not a configuration value. See [FW-023](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-023-infrastructure-services-on-symfony-contracts.md). | A host guard with the host's DNS lookup, and any deliberate call to an internal host. |
| HMAC replay | `verifyFresh()` checks the signature in constant time over a payload that carries the timestamp, then the freshness window. Proven by `tests/Security/HmacSignatureVerifierTest.php`. The check is best effort. | Exactly-once handling: a unique key in the product's database. |

## Moodle adapter

`middag-io/moodle`: pending — filled by the Moodle adapter docs batch.

## WordPress adapter

`middag-io/wordpress`: pending — filled by the WordPress adapter docs batch.

## Demo application

`middag-io/demo-standalone`: pending — filled by the demo docs batch.
