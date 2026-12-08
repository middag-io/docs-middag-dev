---
title: 'wordpress adapter — Hooks'
---

# Register WordPress hooks and host events

**Goal:** keep your `add_action()` and `add_filter()` calls in small hook classes that the kernel finds and registers, add the plugin's entry hooks in the kernel, and publish your plugin's events as WordPress actions other plugins and themes can hear.

**Prerequisites:**

- A plugin with a kernel ([Getting started](../../tutorials/wordpress/getting-started)). This guide calls it **Acme Notes**, component `acme-notes`, kernel `Acme\Notes\Core\Kernel`.

Three places hold WordPress hooks, each for one job:

| Where | For |
| --- | --- |
| a hook class (`HookRegisterInterface`) | the plugin's WordPress integration: filters and actions whose callbacks use the plugin's services |
| `wire()` in the kernel, through `$this->on()` | the entry hooks: REST, admin and front routes, WP-CLI commands, assets |
| `HostEventBridgeInterface` | the plugin's own events, published as WordPress actions |

## 1. Write a hook class

A hook class implements the framework's `HookRegisterInterface`. Its `register()` adds the WordPress hooks it owns. Its constructor takes the services it needs:

```php
<?php

declare(strict_types=1);

namespace Acme\Notes\WordPress\Hook;

use Acme\Notes\Domain\NoteService;
use Acme\Notes\WordPress\Controller\NoteActions;
use Middag\Framework\Kernel\Contract\HookManagerInterface;
use Middag\Framework\Kernel\Contract\HookRegisterInterface;
use Middag\WordPress\Http\WpSurface;
use Middag\WordPress\Security\WpCallbackGate;

final readonly class NoteHooks implements HookRegisterInterface
{
    public function __construct(
        private NoteService $notes,
        private WpCallbackGate $gate,
    ) {}

    public function register(HookManagerInterface $hooks): void
    {
        add_filter('body_class', [$this, 'bodyClass']);
        add_filter('acme-notes/open_count', [$this, 'openCount']);
    }

    /**
     * @param list<string> $classes
     *
     * @return list<string>
     */
    public function bodyClass(array $classes): array
    {
        $classes[] = 'acme-notes';

        return $classes;
    }

    /**
     * Domain data leaves the plugin only when the gate grants the domain
     * action that carries its #[Auth]; otherwise the filter returns its input.
     */
    public function openCount(mixed $value = 0): mixed
    {
        if (!$this->gate->isGranted(NoteActions::class, 'list', WpSurface::Front)) {
            return $value;
        }

        return \count($this->notes->open());
    }
}
```

`NoteActions` is a class of your plugin that only declares access. The gate reads the `#[Auth]` of the method it names and never calls it, so the class needs no route and its method no body:

```php
namespace Acme\Notes\WordPress\Controller;

use Middag\Framework\Http\Attribute\Auth;

final class NoteActions
{
    #[Auth(capabilities: ['notes.view'])]
    public function list(): void {}
}
```

Name the same class and method in every callback that hands out the same data, so they share one declaration.

You register nothing by hand. Discovery makes every class under your module directories a service, except the ones `exclude` leaves out. Once per boot, after the modules ran `register()` and `boot()`, the kernel calls `register()` on every discovered class that implements `HookRegisterInterface` and that no module lists in its `HOOKS` constant; then it adds the library's own hooks and runs `wire()`. `body_class` returns no domain data, so it needs no gate; `openCount` returns the plugin's data, so it asks `WpCallbackGate` first ([step 5](#_5-gate-a-callback-that-returns-domain-data)).

- The boot runs on `plugins_loaded`, so a hook class can add callbacks to `init`, `admin_init`, `the_content` and every later action. A callback on `plugins_loaded` itself or on an earlier action is too late; add it in the main plugin file.
- `$hooks` is the plugin's framework hook manager (`HookManager`), the string-hook registry behind its hook facade. It adds nothing to WordPress: add WordPress hooks with `add_action()` and `add_filter()`.
- When a later step of the boot fails, the kernel takes back every action, filter and shortcode the plugin's files added since the boot began, the ones of hook classes included.
- A hook class that a module lists in `HOOKS` is registered by that module's `boot()` instead, so it stays off with the module. See [Module Layout](../../reference/module-layout-convention).

## 2. Add the entry hooks in the kernel

The kernel's `wire()` runs once after a good boot. Add the hooks that connect WordPress to the plugin's entries there, through `$this->on($hook, $callback, $priority = 10, $acceptedArgs = 1)` and `$this->shortcode($tag, $callback)`:

```php
protected function wire(): void
{
    $this->on('rest_api_init', static function (): void {
        $rest = static::get(RestRouteRegistrar::class);
        $rest->addController(NoteController::class);
        $rest->register();
    });

    $this->on('admin_init', static fn () => static::handle());
}
```

Hooks added through `on()` are removed again when the boot fails, so a broken plugin leaves no callback behind. A callback in `wire()` reads services with `static::get()`: the adapter's registrars, and the ids you list in `hostEntries()`. A hook class gets its services by injection instead.

## 3. Publish your plugin's events

The adapter binds the framework's `HostEventBridgeInterface` to `WpHostEventBridge`, which turns each event into a native WordPress action under the hook prefix `{component}/`. Inject it:

```php
use Middag\Framework\Kernel\Contract\HostEventBridgeInterface;

final readonly class NotePublisher
{
    public function __construct(
        private HostEventBridgeInterface $events,
    ) {}

    public function published(int $noteId): void
    {
        // do_action('acme-notes/note.published', $noteId)
        $this->events->dispatch('note.published', [$noteId]);
    }
}
```

Another plugin or a theme listens with plain WordPress code:

```php
add_action('acme-notes/note.published', static function (int $noteId): void {
    // ...
});
```

- `dispatch($event, $payload)` passes each element of the payload as a separate action argument, in order. The keys of an associative payload are dropped.
- `listen($event, $listener, $priority = 10)` adds a WordPress action that receives every argument.
- An action cannot stop propagation or return a value to the dispatcher. For a value, apply a filter yourself.
- Two plugins have two prefixes, so they never hear each other's events.

## 4. React to events inside the plugin

For events that stay inside the plugin, use the plugin's Symfony event dispatcher. A listener is a service with `#[AsEventListener]`:

```php
<?php

declare(strict_types=1);

namespace Acme\Notes\WordPress\Listener;

use Acme\Notes\Domain\Event\NoteCreated;
use Symfony\Component\EventDispatcher\Attribute\AsEventListener;

final readonly class AnnounceNoteCreated
{
    #[AsEventListener]
    public function __invoke(NoteCreated $event): void
    {
        do_action('acme-notes/note_created', $event->noteId);
    }
}
```

Dispatch with an injected `Psr\EventDispatcher\EventDispatcherInterface`, or with `Kernel::dispatch($event)` from code outside the container. Keep event classes out of discovery: they are data, not services. A row's `exclude` in `moduleDirectories()` replaces the default globs, so keep them: `'exclude' => [...ServiceDiscovery::DEFAULT_EXCLUDE, '**/Event']`.

## 5. Gate a callback that returns domain data

A shortcode, an `admin_post_*` or `wp_ajax_*` handler, or a filter that returns the plugin's data runs outside the kernel, so no route protects it. Name a domain action that carries `#[Auth]` and ask `WpCallbackGate`, as shown in [Callbacks outside the kernel](../../reference/adapters/wordpress/routing-surfaces#callbacks-outside-the-kernel).

## What can go wrong

- **A hook class never runs.** It is outside the module directories, excluded from discovery, or listed by a module that is off. Check `moduleDirectories()`.
- **The plugin is inert after you add a hook class.** The container cannot build it: a constructor argument has no service. The PHP error log names the class.
- **A callback never fires.** It was added to an action that already ran. Hook classes and `wire()` run during `plugins_loaded`.
- **`The service "..." cannot be read through ...\Kernel::get(): it reads only facade accessors and ids tagged ...`.** A callback in `wire()` reads one of your services by id. Inject it into a hook class instead, or list the id in `hostEntries()`.
- **Another plugin does not hear your event.** It listens under the wrong prefix. The prefix is your component name and a slash: `acme-notes/`.

## Reference

- [Bridges are native first](../../reference/adapters/wordpress/#bridges-are-native-first): the event bridge and the hookfile loader.
- [Configuration & Identity](../../reference/adapters/wordpress/configuration#boot): when the kernel registers hook classes and runs `wire()`.
- [Hooks — Public Surface & Naming](../../reference/hooks-public-surface): the framework's hook model.
