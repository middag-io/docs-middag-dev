---
title: 'Standalone Runtime'
---

# Standalone Runtime

Reference for running `middag-io/framework` on a plain PHP host, with no Moodle and no WordPress. The standalone target is one class, `Middag\Framework\Runtime\StandaloneApp` ([FW-025](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-025-standalone-default-composition.md)). Hosts are adapters of the framework's ports ([FW-015](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-015-hosts-are-adapters-of-framework-ports.md)), and standalone is the composition that binds each port's default, so "no host" is a supported configuration and not a test fixture. The step-by-step guide is the [standalone tutorial](../tutorials/getting-started).

The framework has no `StandaloneRuntime` and no `ServiceMap`. The bus, the database connection and the worker are services of the composition, and the worker is `messenger:consume`.

## One call

```php
StandaloneApp::create(
    projectDir: dirname(__DIR__),                 // absolute; holds src/, composer.json, optional config/services.php, var/
    debug: false,                                 // required, no default
    authenticator: SessionAuthenticator::class,   // an instance, a class, or NoAuthenticator::None written out
    accessDefault: AccessDefault::RequireLogin,   // Public with NoAuthenticator::None
    trustedHosts: ['^app\.example\.com$'],        // required when debug is false
)->run(Request::createFromGlobals());
```

The options are typed named parameters and nothing else: no options array, no builder and no setter, so an unknown option is a PHP `Error` at the call. `debug`, `authenticator` and `accessDefault` have no default, and `NoAuthenticator::None` is the only way to run without login. `run()` takes the request, so no class of the framework reads the PHP globals.

| Option | Default | Rule |
| --- | --- | --- |
| `projectDir` | required | An absolute, existing directory with `src/` and a `composer.json` that maps it (PSR-4). |
| `debug` | required | Error detail is on only with `true`. |
| `authenticator` | required | An `AuthenticatorInterface` instance, the class-string of a concrete one, or `NoAuthenticator::None`. |
| `accessDefault` | required | `RequireLogin` with an authenticator, `Public` with `NoAuthenticator::None`; any other pair fails. |
| `environment` | `dev` with debug, else `prod` | `dev`, `test`, `prod` or an alias. |
| `cookie` | `new SessionCookieOptions()` | Session cookie name, lifetime, path, domain, `secure`, `sameSite`. Always `HttpOnly`. |
| `flashBag` | `new FlashBag()` | The session flash bag; pass `new AutoExpireFlashBag()` for messages that last one request. |
| `trustedProxies` | none | IPs, CIDR ranges or `PRIVATE_SUBNETS`; a wildcard, `REMOTE_ADDR` or any `/0` fails. |
| `trustedHeaders` | `X-Forwarded-For` \| `X-Forwarded-Port` \| `X-Forwarded-Proto` (`DEFAULT_TRUSTED_HEADERS`) | A `Request::HEADER_*` bit set. |
| `trustedHosts` | none | Host regexes; required when `debug` is false. |
| `renderer`, `logger` | framework defaults | The logger is always wrapped in `RedactingLogger`. |
| `modules` | `[]` | A closed list of `AbstractModule` classes. |
| `transports`, `failureTransport` | sync | Name to Messenger DSN; a durable transport needs a failure transport; `in-memory://` fails in `prod`. |
| `databaseUrl` | none | The DBAL URL of the one connection. |
| `mailerDsn` | `null://null` | A Symfony Mailer DSN. |
| `cors` | none | A global CORS policy for routes without `#[Cors]`; never answers a preflight. |
| `rateLimit` | 120 per minute per client IP | `null` turns it off. |
| `securityHeaders` | `new SecurityHeaders()` | `frame-ancestors`, `Referrer-Policy`, HSTS max age. |
| `inertia` | none | The Inertia settings; without them the Inertia request listener is not registered. |
| `storageDirectory` | `<projectDir>/var/storage` | The absolute root of the default filesystem. |

The rules of every option and the closed list of options are in the repository's `API-STABILITY.md`, section "Standalone composition".

## What the composition builds

- **Discovery.** `ServiceDiscovery` registers every class of `src/` and of each listed module directory as an autowired service, except `Entity`, `Dto` and `Domain/Model` directories. Controllers get their tags from `#[Route]`, and the routes come from those controller services. Nothing scans a route directory.
- **The listeners, in a fixed order.** Trusted hosts, rate limit, CORS preflight, session, flash, router, then the access gate with CSRF, route middleware, and on the way out CORS headers, the `XSRF-TOKEN` cookie, security headers and the session save. No step is replaceable.
- **Defaults of the ports.** `EnvConfigResolver`, `NullMaintenanceGate`, `LocalFilesystem` under `storageDirectory`, `HmacSignatureVerifier`, `HookManager` and the others of [Adapter Port Catalog](./bridge-contracts), each bound only when the project or a module has not bound it.
- **Project configuration wins.** The composition registers its replaceable defaults after discovery and the project's `config/services.php`, and only for an id the project has not defined, as an application's configuration wins over a bundle's in Symfony.
- **The console.** `console()` returns Symfony's Messenger and Scheduler commands, the framework's commands and every `#[AsCommand]` service.
- **The compiled container** is dumped under `<projectDir>/var/cache/<environment>/container/`. Clear `var/cache/prod` on every deploy.

## Ports with no standalone default

`HostComponentContextInterface` and `EntitySourceRegistry` have no default. When a service that stays in the container needs one, the compile fails with a message that names the port and says to bind it in `config/services.php` or in a module, or to disable the service. When nothing needs it, nothing fails. A controller argument typed on such a port fails the same way when the action is resolved.

## Modules

`ModuleLoader` validates the closed list: a class that exists, is concrete and extends `AbstractModule`, with no duplicate, every dependency listed and no cycle. It orders the list by dependencies, and for each enabled module registers `getContainerExtension()` and calls `build()` on the same builder. `register()` and `boot()` run after the compile, and a module that fails to boot stops the application. A module is not a place to scan from; see [Kernel Boot Lifecycle](./kernel-boot-lifecycle).

## Durable async

For cross-process queues, set `databaseUrl` and a `doctrine://` transport with a failure transport. This needs the suggested packages `doctrine/dbal` and `symfony/doctrine-messenger`. Create the tables with `bin/console messenger:setup-transports` and run `bin/console messenger:consume async`. The durable transport is for standalone hosts only; see [Command bus](./command-bus) for why it is the wrong choice under Moodle or WordPress.

## What stays out

- The composition is not a kernel to extend: extension goes through `modules` and `config/services.php`.
- There is no allow-list for the SSRF guard, no wildcard trusted proxy and one global rate limit.
- The composition does not read `APP_DEBUG` or any environment variable for debug; the entry script decides.
