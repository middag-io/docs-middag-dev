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

`middag-io/moodle` puts the framework's access gate in front of Moodle's own login, capability and sesskey checks. Each guarantee below names the test in the adapter's `tests/` that fixes it; the normative list is the [security guarantees](https://github.com/middag-io/middag-php-moodle/blob/main/API-STABILITY.md#security-guarantees).

| Default | What the Moodle adapter does | What stays with Moodle and the product |
| ------- | ---------------------------- | -------------------------------------- |
| Auth by default | A route with no `#[Auth]` requires login, on a page and on an API controller; the guest is not authenticated. `#[Auth(login: false)]` in the concrete controller is the only opt-out. Proven by `tests/Http/Security/AccessThroughKernelTest::anUndeclaredRouteRequiresLoginOnPageAndApi`. | Moodle's login, the forced password change, the site policy and `tool_mfa`. |
| Boot failure | A composition without the authenticator fails the boot. Proven by `tests/Runtime/MoodleBootstrapAccessWiringTest::aCompositionWithoutTheAuthenticatorFailsTheBoot`. | Fixing the composition. |
| CSRF | The gate verifies the Moodle sesskey on every request whose method is not `GET`, `HEAD` or `OPTIONS` on a logged-in session; a missing or wrong token is a 403 `csrf_token_mismatch`. A web service token request is exempt. Proven by `tests/Http/Security/AccessThroughKernelTest::aRefusedSesskeyIs403CsrfTokenMismatch`. | The sesskey itself, one value per session. |
| Errors without detail | A 5xx body is the status text unless Moodle shows developer debugging (`debugdisplay` on, `DEBUG_DEVELOPER`). Proven by `tests/Http/KernelDebugErrorBodyTest::withoutDebugDisplayTheBodyIsTheStatusTextOnly`. | Moodle's debug settings. |
| Inertia mount | The app id is escaped in both attributes it lands in; the page object is the framework's hex-escaped JSON. Proven by `tests/Http/Inertia/MoodleInertiaBootstrapAppIdTest::aHostileIdIsEscapedInBothAttributes`. | The theme and the templates around the mount. |
| XSRF cookie | `XSRF-TOKEN` is `Secure` when `$CFG->wwwroot` is HTTPS or `$CFG->sslproxy` is on. Proven by `tests/Http/Security/XsrfCookieTest::secureFollowsWwwrootAndSslproxy`. | Moodle's own session cookie. |
| Queue rows | A row that is not JSON, names a class that is not a command or has no transport is logged without its payload and completed; nothing is unserialized. Proven by `tests/Bus/AbstractMessengerAdhocTaskDecodeFailureTest::anUndecodableRowIsLoggedWithoutPayloadAndTheTaskDoesNotRethrow`. | What a command carries. |
| SSRF | The HTTP client is the framework's `GuardedHttpClient` with a guard that asks Moodle's `curl_security_helper` (and every plugin helper) on the first request and every redirect hop. Proven by `tests/Http/Client/MoodleDestinationGuardTest::aUrlBlockedByMoodleIsRefusedOnEveryRedirectHop`. A product that needs another policy binds its own guard. | `$CFG->curlsecurityblockedhosts`, `curlsecurityallowedports` and the proxy settings. |
| Unknown capability | A capability Moodle does not know, a checker that throws and a scope from mixed sources are denied. Proven by `tests/Http/Security/UnknownCapabilityDeniesTest` (`aCapabilityTheHostDoesNotKnowIsDenied`). | The product's `db/access.php`. |
| Log | A logged server error carries no argument values and no context value that is not a placeholder of the message. Proven by `tests/Logging/ErrorLogLoggerTraceTest::theTraceHasNoArgumentValuesAndNothingIsEchoedToThePage`. | Anything a product logs outside the kernel. |
| Path traversal | The `moodledata` filesystem refuses `..` and a NUL byte and stays in its root. Proven by `tests/Filesystem/MoodledataFilesystemTest::rejectsParentDirectoryTraversalInTheSubdirectory`. | The files the product serves. |
| Order | No middleware, argument resolver or action runs before login, capability and CSRF are decided. Proven by `tests/Http/KernelListenerOrderTest::noStepRunsBeforeTheGate`. | — |

Not included: rate limiting, trusted proxies, clickjacking, CSP and `nosniff` headers, upload validation, the password policy and session rotation at login, which belong to Moodle.

## WordPress adapter

`middag-io/wordpress` puts the framework's access gate in front of WordPress's login, capabilities and nonces. The normative list is the access and CSRF guarantees of [`API-STABILITY.md`](https://github.com/middag-io/middag-php-wordpress/blob/main/API-STABILITY.md#access-and-csrf-guarantees).

| Default | What the WordPress adapter does | What stays with WordPress and the plugin |
| ------- | ------------------------------- | ---------------------------------------- |
| Auth by default | A REST, admin or front route with no `#[Auth]` requires login. `#[Auth(login: false)]` in the concrete controller is the only opt-out. | WordPress's login and auth cookie. |
| Capability declared | A REST or front route that requires login and names no capability fails the container build; a capability is a domain key of the plugin's `WpCapabilityMap`, which maps only to the plugin's own capabilities, never a core or WooCommerce one. An unmapped key is denied. | Granting the plugin's capabilities to roles (`CapabilityRegistrar`). |
| CSRF | The `wp_rest` nonce on REST, the route's token on pages; a write with a cookie credential and no valid token is refused (`403 csrf_token_mismatch`). A stateless REST request is exempt: one WordPress authenticated with an application password, or with a bearer token the plugin's `bearerTokenCheck` confirms, and that carries no login cookie. A request that also carries the login cookie is a cookie request and needs the nonce. | Token plugins and their `determine_current_user` filter. |
| Callbacks outside the kernel | `WpCallbackGate` gates `admin_post_*`, `wp_ajax_*`, menu callbacks, shortcodes and filters on a domain action's `#[Auth]`; the library's own privacy and settings callbacks are gated the same way. | Block render callbacks, `register_rest_field()` callbacks, meta `auth_callback` and heartbeat handlers the plugin registers itself. |
| CORS | Headers only from the route's `#[Cors]`, never WordPress's echo of any origin. | — |
| Shortcode output | Filtered with `wp_kses_post()` unless the handler carries `#[TrustedOutput]`. | Escaping in a trusted handler. |
| SSRF | The HTTP client is the framework's guarded client with a WordPress destination guard: WordPress's URL validation and host filters, every DNS answer judged, link-local and cloud metadata addresses always refused, `proxy`, `no_proxy` and `bindto` refused in a request. | Allowing an internal host through `http_request_host_is_external`. |
| Mail | `wp_mail()` is called only after addresses, headers and attachments that it would split or reparse are refused. | The site's mail configuration. |
| Protected store and container dump | Under uploads with deny files for Apache and IIS, `0750`/`0640`, symbolic links and foreign owners refused; the store keeps only inert extensions. | An nginx `location` rule, or directories outside the web root. |
| Queue | Messages are JSON, never PHP serialization; a message whose user stamp is not a WordPress user id goes to the failure table unhandled. | Idempotent handlers. |
| Errors | A response never carries a stack trace by default: the detail of a 5xx (class, file, message, and a trace with no argument values) is added only when `WP_DEBUG` is `true` and `WP_DEBUG_DISPLAY` is on, or unset with PHP's `display_errors` on; a 4xx never carries it. Every error response is `no-store`. | Turning display off on a production site. |
| Log redaction | The log context goes through the framework's redactor, with WordPress's key fragments added (`nonce`, `cookie`, `session`, `wordpress_logged_in`, `wordpress_sec`, `salt`, `logged_in_key`, `user_pass`, `pass1`, `pass2`, `activation_key`, `rp_key`, `postpass`) and the auth cookie of a site without SSL (`wordpress_<hash>`). A line escapes control characters, so a request value cannot forge a second line, and a trace carries no argument values. | What the plugin writes into the message itself. |

Not included: rate limiting, trusted proxies, clickjacking and CSP headers, upload validation and the password policy, which belong to WordPress and the site.

## Demo application

`middag-io/demo-standalone` keeps the defaults of the framework and of each adapter: no shell implements or decorates a security port, and `#[Csrf(disabled: true)]` and `#[Cors]` appear nowhere in `domain/` or `shells/`. The rules are in [DEMO-002](https://github.com/middag-io/middag-php-demo-standalone/blob/main/docs/decisions/DEMO-002-shell-boundary.md); how to run each target is in [Demo Application](/framework/reference/demo-standalone/).

| Point | Standalone | Moodle | WordPress |
| ----- | ---------- | ------ | --------- |
| Login | The shell's `LoginController` (`GET /login`, `POST /login`, `POST /logout`), over the framework's `SessionAuthenticator` and a password hash. Failed attempts are limited per email and client IP (5 per minute) and per client IP (20 per minute), with 429 and `Retry-After`. | Moodle's login; no shell file calls `require_login()`. | `wp-login.php`. |
| CSRF | The Symfony token, on every unsafe request of a session, the anonymous login POST included. | Moodle's `sesskey`. | The nonce of the page action `middag-helpdesk:middag`, which the ui sends as `X-CSRF-Token`; REST routes take `wp_rest`. |
| `helpdesk:access` (tickets, customers, attachments, dashboard, API) | The seeded `demo@middag.io` and `agent@middag.io` logins. | `local/middaghelpdesk:access`, archetype `manager`. | `middag_helpdesk_access`: `administrator` and the plugin role `middag_helpdesk_agent`. |
| `helpdesk:supervise` (agent panel, parity page) | The seeded `demo@middag.io` login. | `local/middaghelpdesk:supervise`, archetype `manager`. | `middag_helpdesk_supervise`: `administrator`. |

- **Public routes.** Every domain route names a capability, except the help page (`help.index`, GET). The standalone target adds only its login and logout routes. An access test on the compiled routes of each target fails on any other public route and on any CSRF-exempt route.
- **Refusals.** An unsafe request without a valid token is 403 `csrf_token_mismatch` on every target. A user without the capability is refused, and a host account with no help-desk capability gets 403 on `/tickets` on the three targets (the core E2E suite).
- **Capability maps.** Each host maps a domain key only onto the plugin's own capability, never a core one; a key the map does not know is denied.
- **Test users and secrets.** Seeders of test users are never shipped, and no password is a constant: it comes from `DEMO_USER_PASSWORD` or is generated and printed once. An installed artifact creates no demo data and no login.
