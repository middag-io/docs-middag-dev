---
title: 'Demo Application — demo-standalone'
---

# Demo Application — demo-standalone

`middag-io/demo-standalone` ([middag-php-demo-standalone](https://github.com/middag-io/middag-php-demo-standalone)) is a runnable help-desk application built on `middag-io/framework` and `middag-io/ui`, with no proprietary code. One host-free application in `domain/` runs on three targets: a standalone web app and console worker, a Moodle plugin and a WordPress plugin. It is a demonstration, not a library: read it to see how the published packages and the host adapters wire together in a real application. Its coverage ledger lists every `@api` symbol of `ui` and `framework` and how a test proves it.

::: info Status
This page states the `2.x` line of the library family. The demo joins the family at `2.0.0`, and support starts there; its `0.x` releases are pre-stable and unsupported ([Versioning and compatibility](/libraries/reference/versioning-and-compatibility#lifecycle)).
:::

## Who it is for

- Developers evaluating the framework, who want a complete application instead of isolated snippets.
- Developers who build a product for Moodle or WordPress on the adapters, who want to see one application code base served by both hosts and by the standalone runtime.
- Developers of `framework`, `ui` and the adapters, who use the demo and its tests as proof that the OSS stack runs on its own and inside each host.

Its place in the architecture is in [OSS and internal libraries](../../explanation/architecture#oss-and-internal-libraries): the demo sits with Pillar 1, outside the dependency rings. It consumes the Moodle and WordPress adapters as a product does; it does not document them ([Moodle adapter](/framework/reference/adapters/moodle/), [WordPress adapter](/framework/reference/adapters/wordpress/)).

## One app, three targets

The layout is fixed by two decision records of the demo: [DEMO-001](https://github.com/middag-io/middag-php-demo-standalone/blob/main/docs/decisions/DEMO-001-same-app-three-targets.md) (same app, three targets) and [DEMO-002](https://github.com/middag-io/middag-php-demo-standalone/blob/main/docs/decisions/DEMO-002-shell-boundary.md) (shell boundary).

| Folder              | What it holds                                                                                                                     |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `domain/`           | The application, namespace `Middag\Demo\Helpdesk\`: entities, repositories, commands, controllers, forms, pages and capabilities. |
| `shells/standalone` | The standalone shell: `app.php` with the one `StandaloneApp::create()` call, the login, SQLite and the console.                   |
| `shells/moodle`     | The Moodle plugin `local_middaghelpdesk`, through `middag-io/moodle`.                                                             |
| `shells/wordpress`  | The WordPress plugin `middag-helpdesk`, through `middag-io/wordpress`.                                                            |
| `ui/`               | One React build for the three targets.                                                                                            |
| `e2e/`              | One Playwright suite; `E2E_TARGET` picks the target of a run.                                                                     |
| `bin/build-target`  | Builds the installable artifact of one target.                                                                                    |

- **`domain/` is host-free.** It depends only on `framework` and `ui`, reaches storage only through the repositories of `domain/Persistence/`, and uses no facade. `DomainIsHostFreeTest` fails on any host function, host constant, process function or standalone-only class in `domain/`.
- **A shell stays thin.** A shell class binds a port, mounts a route prefix, maps a capability, projects a schedule, writes a boot slot or configures the ui mount; it holds no business logic. Every shell class is a row of a closed table in DEMO-002, and `ShellClassesDeclaredTest` fails on a class without a row.
- **No copy of the domain.** `bin/build-target <standalone|moodle|wordpress>` copies the shell folder, `domain/` without `domain/Seed/`, the ui build and a `vendor/` installed with `--no-dev` from the shell's committed `composer.lock`, then zips the result. The zip holds no sample data and no login.
- **One ui build.** `npm run build:dist` builds `ui/dist/` once, with a relative base, and `bin/build-target` copies it into each artifact; each shell supplies the mount through its `InertiaConfiguration`. `BuildTargetArtifactTest` checks that the three artifacts carry the same bundle.

## What it shows

These hold on every target unless the item says otherwise: the controllers, handlers and pages are the same classes in the three shells.

- **Kernel and DI:** the boot through `StandaloneApp::create()` ([Standalone Runtime](../standalone-runtime)) on the standalone target and through the plugin `Kernel` of each host shell, `ServiceDiscovery` over `domain/`, the module lifecycle and hooks received by injection of `HookManagerInterface`.
- **Command bus:** sync handlers, async commands routed to the `async` transport, and declarative scheduling with `#[RecurringCommand]` ([Dispatch, Handlers & Scheduling](../command-bus)). The transport is the target's own: a durable Doctrine transport drained by a console worker, Moodle adhoc tasks, or Action Scheduler.
- **HTTP and Inertia:** the Symfony kernel, controllers, the `#[Auth]` gate, the middleware pipeline, CSRF, flash and Inertia responses ([Inertia Protocol](../inertia-protocol)).
- **Request validation, two ways.** The same create path is shown with a declarative `rules()`-array `AbstractFormRequest` (`POST /api/tickets`) and with a typed DTO bound by Symfony's `#[MapRequestPayload]` (`POST /api/tickets/dto`): the two equivalent validation styles of [Form Lifecycle & Validation](../form-lifecycle-and-validation), side by side.
- **Two persistence paradigms, one engine.** Active Record and Data Mapper over the same connection, behind the same repository API; the `/parity` page runs them side by side ([Active Record (Eloquent Compatibility)](../active-record-eloquent-compatibility)).
- **Forms, schema and logging:** a multi-step form wizard, and descriptor-driven schema: the `#[Table]` classes of `domain/Schema/` are installed by forward-only migrations on SQLite, checked against Moodle's `db/install.xml`, and installed on WordPress by the adapter's schema upgrader.
- **ui contracts:** the full page contract and a partial fragment as JSON, the payload a React client consumes, both on envelope version `'2'` ([UI Wire Contract](../ui/wire-contract)).
- **Shared props:** on the standalone target every Inertia response carries the `ui` shared props as typed value objects ([Shared props](../ui/wire-contract#shared-props)): `auth` is a `SharedAuth` (dropped for a guest), `navigation` is the `NavigationTree` that the demo's own `NavigationRegistryInterface` implementation builds (empty for a guest), `theme` is a `SharedTheme`, and `locale` is a string. The framework's `FlashShareListener` shares `flash` and `errors`, and its `CsrfTokenShareListener` shares `csrfToken`. On Moodle the adapter's shared props provider owns `auth`, `navigation`, `theme`, `scope` and `locale`, so the Moodle shell removes the demo's provider and binds only the navigation registry.
- **ui builders in a real page:** the agents index is built with `CrudBuilder` (variant columns, row link, a metrics region, a panel row action, server search, sort and paging), and an agent is edited in the editable side panel. The ticket form is laid out in sections and groups, one section per wizard step.
- **Capabilities and uploads:** two domain capabilities, `helpdesk:access` and `helpdesk:supervise`, each mapped onto a capability of the host plugin. The standalone target seeds three logins: a supervisor holding both, an agent holding `helpdesk:access` only and a plain login holding neither, which prove the allowed and the denied paths. Ticket attachments make the `uploadToken` round trip and download as an attachment.

The demo ships a React bundle built from `ui/`:

- **What builds it:** Vite with `@vitejs/plugin-react`. `npm ci && npm run build:host` (`vite.config.custom.ts`) writes the app entry (`app.js`, `style.css` and hashed chunks) to `shells/standalone/public/build`. `npm run build:dist` (`vite.config.dist.ts`) writes the host-neutral build to `ui/dist/`, with `base: './'` and a Vite manifest, which `bin/build-target` copies into each artifact.
- **What it uses:** React 19, the Inertia React client and the OSS renderer `@middag-io/react` (`^0.59.0`, installed from the public npm registry with no token); `ui/src/app/register.ts` registers its shells, layouts and blocks plus the demo's own extensions.
- **From source:** `composer serve` runs the PHP built-in server on `shells/standalone/public/`, so it serves `/build/app.js` and `/build/style.css` once the bundle is built.
- **The Docker image** builds the bundle in a Node stage and copies it into `shells/standalone/public/build`, so a bare `docker run` serves the complete, styled application.

## Requirements

| Item              | Standalone                                                                                 | Moodle plugin                                                                        | WordPress plugin                                                                              |
| ----------------- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------- |
| PHP               | `^8.3`: 8.3, 8.4, 8.5 and 8.6, with the `pdo` and `pdo_sqlite` extensions                  | `^8.3`, within the PHP range of the Moodle release                                   | `^8.3` (`Requires PHP: 8.3`)                                                                  |
| Host              | none                                                                                       | Moodle 4.5 to 5.3 (`version.php`: `requires` `2024100700`, `supported` `[405, 503]`) | WordPress 7.0 to 7.1, with the Action Scheduler plugin active before the help desk            |
| Adapter           | none                                                                                       | `middag-io/moodle` `^2.0.0-rc.21`                                                    | `middag-io/wordpress` `^2.0.0-rc.13`                                                          |
| Sibling libraries | `middag-io/framework` `^2.0.0-rc.23` and `middag-io/ui` `^2.0.0-rc.9`                      | the same                                                                             | the same                                                                                      |
| Symfony | `^7.4 \|\| ^8.1` for every Symfony component it requires; its lock and the Docker image resolve 7.4 | what the framework and the adapter require; the shell's lock resolves 7.4 | what the framework and the adapter require; the shell's lock resolves 7.4 |
| Database          | SQLite, in a file or in memory                                                             | the site's database                                                                  | the site's database                                                                           |
| CI cells          | PHP 8.3 to 8.6                                                                             | Moodle 4.5 on PHP 8.3 and Moodle 5.3 on PHP 8.4, PostgreSQL 17                        | WordPress 7.0 on PHP 8.3 and WordPress 7.1 on PHP 8.4, MySQL 8.4                              |

The renderer of every target is `@middag-io/react` `^0.59.0` (`ui/package.json`), from the public npm registry. The package constraints are those of each shell's `composer.json`; the Moodle and WordPress shells pin `config.platform.php` to `8.3.0`, so their `vendor/` runs on the lowest PHP of the host range. The platform rules behind these values are in [Platform](/libraries/reference/platform), which also gives the demo's CI recipe.

## Install and run

The demo is an application, so it is cloned, built or run as an image, never required as a dependency. Each target is installed from the repository; there is no published plugin zip.

### Standalone

`shells/standalone` is a PSR-15 web app and a console worker over SQLite, composed by `StandaloneApp`.

From source, the quick start of the repository README, which CI runs as written:

```bash
git clone https://github.com/middag-io/middag-php-demo-standalone
cd middag-php-demo-standalone
composer install
(cd ui && npm ci && npm run build:host)   # the React bundle, into shells/standalone/public/build
APP_DEBUG=1 composer install:db           # create and seed the SQLite schema (seed:demo runs only with debug on)
composer serve                            # http://localhost:8080
composer test                             # PHPUnit against the real stack, in-memory SQLite
```

- **Logins.** `seed:demo` creates `demo@middag.io` (supervisor), `agent@middag.io` (agent) and `plain@middag.io` (no capability). The password is `DEMO_USER_PASSWORD`, or one that `seed:demo` generates and prints once.
- **Worker.** `composer serve` runs the web app only. Async work (the SLA escalation and the new-ticket mail) waits on the durable `async` transport until a worker runs: `composer worker:consume`, which is `messenger:consume async scheduler_default`.
- **Routes.** The domain routes have no prefix: `/` (dashboard), `/tickets`, `/agents`, `/customers`, `/parity`, `/help` and the JSON routes under `/api/`. The shell adds `/login`, `/logout` and `/coverage`.
- **Artifact.** `bin/build-target standalone` writes `var/build/standalone.zip`. An installed artifact has no `seed:demo` and no demo login: `bin/console user:create` creates a login with a prompted password.

From the published image: each release from `2.0.0` publishes `middagtec/middag-demo-standalone` on Docker Hub for `linux/amd64` and `linux/arm64`, tagged with the release version and `latest`. The image runs PHP 8.4. Each container either serves the application or runs the worker. The `serve` container creates and seeds a SQLite file under `/app/shells/standalone/var` on first boot; the `worker` container waits for that file and never creates it, so run both with the same `/app/shells/standalone/var` volume.

```bash
docker run --rm -p 8080:8080 -v "$PWD/var:/app/shells/standalone/var" middagtec/middag-demo-standalone:latest          # serve
docker run --rm -v "$PWD/var:/app/shells/standalone/var" middagtec/middag-demo-standalone:latest worker                 # worker
```

The repository [README](https://github.com/middag-io/middag-php-demo-standalone/blob/main/README.md) lists the full route map and the console commands. [`DOCKER.md`](https://github.com/middag-io/middag-php-demo-standalone/blob/main/DOCKER.md) builds the image locally and runs it with Docker Compose (`docker compose up --build` starts the web app and the worker).

**What it demonstrates:** the framework with no host. The shell owns what a host would own: the login with a password hash and login throttling, the SQLite schema and its migration runner, the console, the log directory, a capture mail transport and the maintenance gate. It also carries the harness proofs that only the owned process can run: the `@api` coverage page, the fault routes and the worker probe.

### Moodle

`shells/moodle` is the Moodle plugin `local_middaghelpdesk`. Its `Kernel` extends the adapter's `Middag\Moodle\Runtime\Kernel`, and its `Bootstrap` is the composition root.

```bash
(cd ui && npm ci && npm run build:dist)   # the host-neutral bundle, into ui/dist
bin/build-target moodle                   # var/build/moodle/middaghelpdesk.zip
```

1. Unzip the zip into `local/` of the Moodle code (its top folder is `middaghelpdesk`) and run `php admin/cli/upgrade.php --non-interactive`, or upload it through _Site administration > Plugins > Install plugins_.
2. Grant `local/middaghelpdesk:access` and `local/middaghelpdesk:supervise` to the roles that work the help desk. By default only the `manager` archetype holds them.
3. Let Moodle's cron run the queue and the scheduled tasks. To run them now: `php admin/cli/adhoc_task.php --execute`, and `php admin/cli/scheduled_task.php --execute='\local_middaghelpdesk\task\sweep_sla_task'`.

- **Entry.** One script, `/local/middaghelpdesk/index.php`; every domain route is a path under it, for example `/local/middaghelpdesk/index.php/tickets`. The help page is public unless `$CFG->forcelogin` is on.
- **Compiled container.** Written under `$CFG->localcachedir`, never in the plugin folder. After a code change without a version change, run `php admin/cli/purge_caches.php`.
- **Test users.** `cli/seed.php` creates a supervisor, an agent and a plain user for a test site. It is not shipped.

**What it demonstrates:** the same controllers behind Moodle's login, capabilities and `sesskey`; the `async` transport as adhoc tasks (`moodle-adhoc://async`) with the failure table `local_middaghelpdesk_failed`; each `#[RecurringCommand]` as a scheduled task class with its row in `db/tasks.php`; tables named `local_middaghelpdesk_<name>`; `cache.app` over a MUC area declared in `db/caches.php`; attachments in `moodledata`; Moodle's privacy API through the adapter's provider; and a navigation node added by a `lib.php` callback that asks the access gate first. The plugin's [README](https://github.com/middag-io/middag-php-demo-standalone/blob/main/shells/moodle/README.md) has the detail.

### WordPress

`shells/wordpress` is the WordPress plugin `middag-helpdesk`. Its `Kernel` extends the adapter's `Middag\WordPress\Runtime\WpKernel`.

```bash
wp plugin install action-scheduler --activate   # first: the help desk does not ship it
(cd ui && npm ci && npm run build:dist)         # the host-neutral bundle, into ui/dist
bin/build-target wordpress                      # var/build/wordpress/middag-helpdesk.zip
wp plugin install var/build/wordpress/middag-helpdesk.zip --activate
```

Activation creates the tables, the failure table of the queue, the role `middag_helpdesk_agent` and the capabilities. Without Action Scheduler, activation stops with a message that names the command that needs it. Use pretty permalinks for the public page.

- **Entry.** The pages live in wp-admin under _Help desk_: `wp-admin/admin.php?page=middag-helpdesk&route=%2Ftickets`. The help page is the one front route, `/middag-helpdesk/help`. The JSON API of the tickets is also served over REST under `wp-json/middag-helpdesk/v1/api/`.
- **Queue and schedule.** Action Scheduler runs the queue (`wp action-scheduler run --group=middag-helpdesk`). A message that fails for good lands in `<site prefix>middag_helpdesk_messenger_failures`, which `wp middag-helpdesk failed show|retry|remove` works on. `wp middag-helpdesk recurring run SweepSlaCommand` runs a recurring command now.
- **nginx.** The compiled container and the attachment store sit under uploads with deny files for Apache and IIS; on nginx add the two rules of [`docs/wordpress-nginx.conf`](https://github.com/middag-io/middag-php-demo-standalone/blob/main/docs/wordpress-nginx.conf).
- **Test users.** `dev/seed-users.php` (run with `wp eval-file`) creates an administrator, an agent and a subscriber for a test site. It is not shipped.

**What it demonstrates:** the same controllers behind WordPress's login, capabilities and nonces, on an admin page, a front route and REST routes at once; the `async` transport on Action Scheduler (`wp-action-scheduler://default`); the SLA sweep's cron expression on Action Scheduler and the daily reminder on WP-Cron; tables named `<site prefix>middag_helpdesk_<name>`; the adapter's protected store for attachments; WordPress's personal data exporter and eraser; and the uninstall of tables, files, session rows, the role and the capabilities. CI also activates a second framework-based fixture plugin on the same site and proves that the two never share a kernel, a gate or a nonce. The plugin's [README](https://github.com/middag-io/middag-php-demo-standalone/blob/main/shells/wordpress/README.md) has the detail.

## The targets compared

| Concern          | Standalone                                   | Moodle                                          | WordPress                                                 |
| ---------------- | -------------------------------------------- | ----------------------------------------------- | --------------------------------------------------------- |
| Composition root | `app.php`, one `StandaloneApp::create()`     | the plugin `Kernel` and its `Bootstrap`         | the plugin `Kernel` (`WpKernel`)                          |
| Login            | the shell's `LoginController`                | Moodle's login                                  | `wp-login.php`                                            |
| Capabilities     | domain keys stored in the session            | `local/middaghelpdesk:access`, `:supervise`     | `middag_helpdesk_access`, `middag_helpdesk_supervise`     |
| CSRF token       | Symfony CSRF token                           | `sesskey`                                       | nonce of `middag-helpdesk:middag`; `wp_rest` on REST      |
| `async` queue    | Doctrine transport, `messenger:consume`      | adhoc tasks                                     | Action Scheduler                                          |
| Recurring        | `scheduler_default` transport                | scheduled task classes                          | Action Scheduler and WP-Cron                              |
| Schema           | `DemoMigrationRunner` on SQLite              | `db/install.xml` and `db/upgrade.php`           | the adapter's `WpSchemaUpgrader`                          |
| Table name       | `tickets`                                    | `local_middaghelpdesk_tickets`                  | `wp_middag_helpdesk_tickets` on a default site            |
| Attachments      | `var/`                                       | `moodledata`                                    | the adapter's protected store under uploads               |
| Mount id         | `middag-app`                                 | `local-middaghelpdesk-app`                      | `middag-helpdesk-app`                                     |

The same core E2E suite (`e2e/core/`) runs against the standalone, Moodle and WordPress artifacts, and a host account with no help-desk capability gets 403 on `/tickets` on the three. A difference between targets is an entry of `e2e/targets/differences.ts` with its reason, never a skipped test.

## Public surface

The demo is an example application, not a library, and has no public surface ([Supported surface](/libraries/reference/versioning-and-compatibility#supported-surface)). Nothing in it is meant to be imported by another package, it keeps no `API-STABILITY.md` and no reference is generated for it. What it documents is coverage, not API:

- [`COVERAGE.md`](https://github.com/middag-io/middag-php-demo-standalone/blob/main/COVERAGE.md) lists every `@api` symbol of the installed `framework` and `ui` as covered by a demo test or E2E spec, proved by the host adapters, or a gap with its reason, and states the boundary with the internal libraries.
- The surface the demo exercises is the public surface of its siblings: the [`API-STABILITY.md` of `framework`](https://github.com/middag-io/middag-php-framework/blob/main/API-STABILITY.md), the [`API-STABILITY.md` of `ui`](https://github.com/middag-io/middag-php-ui/blob/main/API-STABILITY.md), those of the [Moodle](https://github.com/middag-io/middag-php-moodle/blob/main/API-STABILITY.md) and [WordPress](https://github.com/middag-io/middag-php-wordpress/blob/main/API-STABILITY.md) adapters, and the reference pages of this section.

## Changelog and help

- [`CHANGELOG.md`](https://github.com/middag-io/middag-php-demo-standalone/blob/main/CHANGELOG.md) records every release and continues across the `2.0.0` cut; [Releases](https://github.com/middag-io/middag-php-demo-standalone/releases) carry the tags. The release version is also the tag of the Docker image.
- Questions and bugs: [issues of `middag-php-demo-standalone`](https://github.com/middag-io/middag-php-demo-standalone/issues). Security reports: [`SECURITY.md`](https://github.com/middag-io/middag-php-demo-standalone/blob/main/SECURITY.md); do not open a public issue for a vulnerability.
- Contributions: [`CONTRIBUTING.md`](https://github.com/middag-io/middag-php-demo-standalone/blob/main/CONTRIBUTING.md).
