---
title: 'wordpress adapter — Boot Diagnostics'
---

# Check that your plugin booted with `wp <root> doctor`

**Goal:** give your plugin a WP-CLI command that proves it loaded and booted, with checks of your own, so a deploy pipeline or a health check fails on a broken boot instead of on a page that still answers `200`.

**Prerequisites:**

- A plugin with a kernel ([Getting started](../../tutorials/wordpress/getting-started)). This guide calls it **Acme Notes**, kernel `Acme\Notes\Core\Kernel`.
- [WP-CLI](https://wp-cli.org/) on the server or in the pipeline.

The pieces, all in `Middag\WordPress\Diagnostics`:

| Class | Role |
| --- | --- |
| `DiagnosticsRegistry` | collects probes on a WordPress filter that you name |
| `PackageProbe` | describes one package: name, version, kernel class, extra checks |
| `CallbackCheck`, `Contract\DiagnosticCheckInterface` | a check of your own, with a `CheckScope` of `Boot` or `Render` |
| `CheckResult`, `Enum\CheckStatus` | a check's outcome: `Pass`, `Warn` or `Fail` |
| `DoctorCommand`, `DoctorCommandRegistrar` | the WP-CLI command and its registration |
| `BootReport`, `PackageReport` | the report the command prints |

## 1. Declare the probe in the main plugin file

Declare the probe and the command in the main plugin file, right after the autoloader and **before** the kernel boots. If the boot then fails, the report shows a failed check instead of a missing package:

```php
<?php
/**
 * Plugin Name: Acme Notes
 * Version:     0.1.0
 */

declare(strict_types=1);

use Acme\Notes\Core\Kernel;
use Middag\WordPress\Diagnostics\CallbackCheck;
use Middag\WordPress\Diagnostics\DiagnosticsRegistry;
use Middag\WordPress\Diagnostics\DoctorCommand;
use Middag\WordPress\Diagnostics\DoctorCommandRegistrar;
use Middag\WordPress\Diagnostics\Enum\CheckScope;
use Middag\WordPress\Diagnostics\PackageProbe;

defined('ABSPATH') || exit;

$acmeNotesAutoload = __DIR__ . '/vendor/autoload.php';
require $acmeNotesAutoload;

const ACME_NOTES_VERSION = '0.1.0';

// Diagnostics first: they must exist even when the kernel fails to boot.
$acmeDiagnostics = new DiagnosticsRegistry('acme_diagnostics');
$acmeDiagnostics->register(new PackageProbe(
    name: 'acme-notes',
    version: ACME_NOTES_VERSION,
    kernelClass: Kernel::class,
    checks: [
        new CallbackCheck('digest recipient', CheckScope::Boot, static fn (): bool|string =>
            get_option('acme_notes_digest_to', '') !== '' ?: 'acme_notes_digest_to is empty'),
    ],
    autoloaderPath: $acmeNotesAutoload,
));
(new DoctorCommandRegistrar(new DoctorCommand($acmeDiagnostics, ['acme-notes']), 'acme'))->register();

register_activation_hook(__FILE__, [Kernel::class, 'activate']);
register_deactivation_hook(__FILE__, [Kernel::class, 'deactivate']);
add_action('plugins_loaded', [Kernel::class, 'init']);
```

- **The filter name** (`acme_diagnostics`) is where probes meet. Every plugin that uses the same filter name appears in one report, although each boots its own kernel. Do not keep the neutral default `middaglib_diagnostics`.
- **The command root** (`acme`) gives the command `wp acme doctor`. It is lowercase letters, digits and dashes. It can be the root of your queue commands too ([Queue work](./queue#_5-add-the-operator-commands)).
- **`register()`** does nothing outside WP-CLI, so this code is safe on web requests.
- **A `CallbackCheck`** passes when the closure returns `true`, fails with the default message on `false` or with the returned string, or returns a `CheckResult` for a warning.
- **`autoloaderPath`** is the `autoload.php` your file required. Pass it when your bootstrap chooses between autoloaders; the `autoload` check reports it.

For each package, the report checks the autoloader, the kernel (it reads whether the kernel booted and never boots it) and the version, then runs your checks, then the checks your kernel's options imply: `failure-table` when the plugin has a failure table, and `permalink-structure`.

## 2. Run the command

```bash
wp acme doctor
```

```text
acme-notes 0.1.0: PASS
  [pass] autoload (boot): Acme\Notes\Core\Kernel resolved from /var/www/html/wp-content/plugins/acme-notes/src/Core/Kernel.php via autoloader /var/www/html/wp-content/plugins/acme-notes/vendor/autoload.php
  [pass] kernel (boot): Acme\Notes\Core\Kernel booted
  [pass] version (boot): 0.1.0
  [pass] digest recipient (boot): ok
  [pass] failure-table (boot): The failure table wp_acme_notes_messenger_failures exists.
  [pass] permalink-structure (boot): The plugin has no front route; the permalink structure does not matter to it.
Scope: boot only. No render check is registered, so a green report does not prove that pages render.
Status: PASS (1 package(s))
```

| Option | Effect |
| --- | --- |
| `--expect=a,b` | also fail when one of these packages never registered |
| `--strict` | fail on warnings too |
| `--format=json` | print one JSON document |

The command exits `0` when the report passes, `1` when it fails, and `2` on an invalid `--format`.

## 3. Gate a pipeline on it

Pass the full list of packages the site must run with `--expect`. The list given to `DoctorCommand` in the plugin applies only when that plugin loaded, so it cannot report the plugin's own absence:

```bash
wp acme doctor --expect=acme-notes,acme-shop --strict
```

When `acme-shop` is not active, the report fails. After the lines of `acme-notes`, the output ends with:

```text
Issues:
  [fail] expected package "acme-shop" is not registered (did it load?)
Scope: boot only. No render check is registered, so a green report does not prove that pages render.
Status: FAIL (1 package(s))
```

## 4. Add a render check

The built-in checks prove boot, not that your pages render. A check with `CheckScope::Render` covers what boot cannot see, for example that the frontend build is deployed:

```php
<?php

declare(strict_types=1);

namespace Acme\Notes\Diagnostics;

use Middag\WordPress\Diagnostics\CheckResult;
use Middag\WordPress\Diagnostics\Contract\DiagnosticCheckInterface;
use Middag\WordPress\Diagnostics\Enum\CheckScope;

final class AdminBundleCheck implements DiagnosticCheckInterface
{
    public function name(): string
    {
        return 'admin bundle';
    }

    public function scope(): CheckScope
    {
        return CheckScope::Render;
    }

    public function run(): CheckResult
    {
        if (!is_readable(\dirname(__DIR__, 2) . '/assets/dist/app.js')) {
            return CheckResult::fail($this->name(), 'assets/dist/app.js is missing; run the frontend build', $this->scope());
        }

        return CheckResult::pass($this->name(), 'app bundle present', $this->scope());
    }
}
```

Add `new AdminBundleCheck()` to the probe's `checks`. Once a render check runs, the report says `Scope: boot and the registered render checks.`

## What can go wrong

- **`Error: 'acme' is not a registered wp command.`** The registration did not run, usually because it sits in code that runs only after a successful boot, such as `wire()`. Keep it in the main plugin file.
- **`no package registered for diagnostics`.** No probe reached the filter. Check that the command and the probes use the same filter name.
- **`[fail] kernel (boot): ... failed to boot (...)`.** The boot threw; the report names the exception class, and the PHP error log has the message.
- **`[fail] kernel (boot): ... is not booted`.** `Kernel::init()` never ran. Check the `plugins_loaded` action in the main plugin file.
- **`[fail] failure-table (boot): The failure table ... is missing`.** The schema step did not run on this site. Deactivate and activate the plugin.
- **`[warn] permalink-structure (boot): Plain permalinks ...`.** The plugin has front routes and the site uses plain permalinks, so they answer `404`. Choose a permalink structure.
- **`package "acme-notes" registered 2 times`.** Two copies of the plugin, or the probe declared twice, register the same name.
- **A green report and a blank admin page.** Without a render check, the report covers boot only. Add one.

## Reference

- [Boot diagnostics](../../reference/adapters/wordpress/#boot-diagnostics): the registry, the probe, the report and the WP-CLI command.
- [Neutral defaults](../../reference/adapters/wordpress/configuration#neutral-defaults): the default filter name and command root.
