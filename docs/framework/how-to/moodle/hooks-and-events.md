---
title: 'moodle adapter — Hooks, Callbacks and Events'
---

# Connect to Moodle hooks, callbacks and events

**Goal:** answer Moodle's `lib.php` callbacks, event observers and hook callbacks with your plugin's kernel without breaking a page when the boot fails, and dispatch and listen to your plugin's own events inside its container.

**Prerequisites:**

- A plugin with a kernel and a composition root ([Getting started](/framework/tutorials/moodle/getting-started)). This guide calls it **Acme Notes**, component `local_acmenotes`, kernel `local_acmenotes\app\Kernel`, composition root `local_acmenotes\app\Bootstrap`.

Moodle calls a plugin in several ways, and each reaches the kernel through a static method of your `Kernel`:

| Moodle calls | Declared in | Reaches the kernel with |
| --- | --- | --- |
| an interface callback (navigation, `pluginfile`) | `lib.php` | `HostCallback::forInterfaceCallback()` |
| an event observer | `db/events.php` | `HostCallback::forObserver()` |
| a hook callback | `db/hooks.php` | the callback's own code; `DiBridgeSupport` for `di_configuration` |
| the plugin's own events | your code | `Kernel::dispatch()` and `#[AsEventListener]` |

## 1. Answer an interface callback

Moodle does not catch an exception from an interface callback, so a plugin whose boot fails would break every page that runs the callback. Wrap the callback in `Runtime\HostCallback::forInterfaceCallback()`: a boot failure writes one `critical` line per process to the PHP error log and the callback returns its neutral value. In `lib.php`:

```php
use local_acmenotes\app\Kernel;
use local_acmenotes\http\NoteController;
use Middag\Framework\Http\Security\AccessOutcome;
use Middag\Moodle\Runtime\HostCallback;

function local_acmenotes_extend_navigation(global_navigation $navigation): void
{
    HostCallback::forInterfaceCallback(static function () use ($navigation): void {
        if (Kernel::decideForAction(NoteController::class, 'index') !== AccessOutcome::Granted) {
            return;
        }

        $navigation->add(
            get_string('pluginname', 'local_acmenotes'),
            new moodle_url('/local/acmenotes/index.php'),
            navigation_node::TYPE_CUSTOM,
            null,
            'local_acmenotes_notes',
        );
    });
}
```

- `Kernel::decideForAction()` asks the plugin's access gate for the `#[Auth]` of `NoteController::index()` without calling it, so the link shows only to users who may open the page.
- The second argument of `forInterfaceCallback()` is the neutral value, `null` by default. A `pluginfile` callback passes `false`.
- Only a boot failure is caught. Any other exception of the callback propagates.

## 2. Observe a Moodle event

Moodle catches only `\Exception` around an observer and does not deliver the event again. Wrap the observer in `HostCallback::forObserver()`: a boot failure is logged once and the observer returns. Declare the observer in `db/events.php`:

```php
<?php

defined('MOODLE_INTERNAL') || die();

$observers = [
    [
        'eventname' => '\core\event\user_deleted',
        'callback' => '\local_acmenotes\observer::user_deleted',
    ],
];
```

Create `classes/observer.php`. It turns the Moodle event into an event of your plugin ([step 4](#_4-dispatch-and-listen-to-your-plugin-s-own-events)):

```php
<?php

declare(strict_types=1);

namespace local_acmenotes;

use core\event\user_deleted;
use local_acmenotes\app\Kernel;
use local_acmenotes\domain\event\UserRemoved;
use Middag\Moodle\Runtime\HostCallback;

// Moodle may load this class without lib.php: register the autoloader first.
require_once __DIR__ . '/../vendor/autoload.php';

final class observer
{
    public static function user_deleted(user_deleted $event): void
    {
        HostCallback::forObserver(static function () use ($event): void {
            Kernel::dispatch(new UserRemoved((int) $event->objectid));
        });
    }
}
```

Keep `db/*.php` free of the kernel: Moodle includes them on install, on upgrade and on admin pages. Name the observer class there, and let the observer call the kernel. Exclude the observer from discovery (`'observer.php'` in the exclusions of `ServiceDiscovery::register()`): Moodle calls it statically.

## 3. Export a service to Moodle's DI container

Moodle 4.4 and later build a DI container of their own, `\core\di`. To let native Moodle code or another plugin resolve one of your services through it, register a callback for the `di_configuration` hook in `db/hooks.php`:

```php
<?php

defined('MOODLE_INTERNAL') || die();

$callbacks = [
    [
        'hook' => \core\hook\di_configuration::class,
        'callback' => [\local_acmenotes\app\Bootstrap::class, 'exportToMoodleDi'],
    ],
];
```

```php
use core\hook\di_configuration;
use local_acmenotes\domain\NoteService;
use Middag\Moodle\Support\DiBridgeSupport;

// In Bootstrap:
public static function exportToMoodleDi(di_configuration $hook): void
{
    DiBridgeSupport::registerExport(Kernel::COMPONENT, NoteService::class, static fn (): object => Kernel::get(NoteService::class));
    DiBridgeSupport::configure($hook, Kernel::COMPONENT);
}
```

Registering boots nothing: the factory builds the plugin's kernel when Moodle first resolves the id. `Kernel::get()` reads only public services, so tag every exported id with `HostVisibilityPass::HOST_ENTRY_TAG` in the composition root. [DI Bridge](/framework/reference/adapters/moodle/di-bridge-mechanics) has the exposure rules and the error isolation.

## 4. Dispatch and listen to your plugin's own events

Events that stay inside the plugin go through its own Symfony event dispatcher. They never reach Moodle's events or hooks, and another plugin's listeners never see them.

The event is a plain class:

```php
<?php

declare(strict_types=1);

namespace local_acmenotes\domain\event;

final readonly class UserRemoved
{
    public function __construct(
        public int $userId,
    ) {}
}
```

A listener is a service with `#[AsEventListener]`; the event comes from the type of `__invoke()`:

```php
<?php

declare(strict_types=1);

namespace local_acmenotes\domain\listener;

use local_acmenotes\domain\event\UserRemoved;
use local_acmenotes\domain\NoteStore;
use Symfony\Component\EventDispatcher\Attribute\AsEventListener;

#[AsEventListener]
final readonly class DeleteNotesOfRemovedUser
{
    public function __construct(
        private NoteStore $notes,
    ) {}

    public function __invoke(UserRemoved $event): void
    {
        $this->notes->deleteFor($event->userId);
    }
}
```

Dispatch with `Kernel::dispatch($event)` from code outside the container, as the observer does, or with an injected `Psr\EventDispatcher\EventDispatcherInterface` inside it. A listener's exception is not wrapped.

Keep event classes out of discovery: they are data, not services. Add their folder to the exclusions of `ServiceDiscovery::register()` (`'domain/event'`). The list you pass replaces the default one, so keep `...ServiceDiscovery::DEFAULT_EXCLUDE` in it.

### Name-based events

For events named by a string, bind the framework's `HostEventBridgeInterface` to the adapter's `Bus\MoodleHostEventBridge` in the composition root:

```php
use Middag\Framework\Kernel\Contract\HostEventBridgeInterface;
use Middag\Moodle\Bus\MoodleHostEventBridge;

$builder->register(HostEventBridgeInterface::class, MoodleHostEventBridge::class)->setAutowired(true);
```

`dispatch($eventName, $payload)` calls every listener added with `listen($eventName, $listener, $priority)`, synchronously and in the same process, with the elements of a list payload as arguments. Like the dispatcher above, it stays inside the plugin's hook manager and never reaches Moodle's events or hooks. For those, use Moodle's Events and Hooks APIs directly.

## What can go wrong

- **Every page breaks after a change to the plugin.** A `lib.php` callback calls the kernel without `HostCallback::forInterfaceCallback()`, and the boot fails. Wrap the callback; the cause is in the PHP error log.
- **An observer never runs.** Moodle reads `db/events.php` on upgrade and caches it. Raise the version and run the upgrade, or purge the caches.
- **`The service "..." is not a public service of local_acmenotes\app\Kernel`.** A callback or a DI export reads a service that is not tagged `middag.host_entry`. Tag it in the composition root, or call a method of the kernel that needs no service, such as `Kernel::decideForAction()`.
- **`The kernel of local_acmenotes\app\Kernel is still booting`.** A callback reached the kernel from inside its own boot, for example a DI export resolved while the container was built. Resolve it later.
- **A listener never runs.** The listener is excluded from discovery, or the event class is a service. Check the exclusions.

## Reference

- [Event Observation](/framework/reference/adapters/moodle/event-observation-detail): the inbound and outbound event paths and `#[MoodleEvent]`.
- [DI Bridge](/framework/reference/adapters/moodle/di-bridge-mechanics): exports to `\core\di`.
- [Events, Hooks & Host Bridge](/framework/reference/events-hooks-host-bridge): the framework's dispatcher, hook manager and host event bridge.
