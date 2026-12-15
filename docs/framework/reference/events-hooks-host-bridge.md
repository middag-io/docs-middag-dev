---
title: 'Events × Hooks × Host Bridge'
---

# Events × Hooks × Host Bridge

Three mechanisms let code react to something that already happened. They answer different needs, and a product picks by need. Backs [FW-007](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-007-signal-hook-reactive-model.md).

| Need                                                                          | Shape                                    | Tool                         |
| ----------------------------------------------------------------------------- | ---------------------------------------- | ---------------------------- |
| A typed event that domain code publishes and other code subscribes to         | an object of any class                   | the Symfony event dispatcher |
| An extension point a third party reaches by name, or a value listeners change | a string tag, positional arguments       | `HookManager`                |
| A broadcast that code outside the framework can hear                          | a dot-separated name, positional payload | a host event bridge          |

## Symfony events

Typed events run on `symfony/event-dispatcher`. The framework has no dispatcher class of its own. `EventDispatcherRegistrar::register()` wires the `event_dispatcher` service on any `ContainerBuilder`, as Symfony's own bundles do:

- the service has three aliases: Symfony's Component and Contracts `EventDispatcherInterface`, and PSR-14's;
- `RegisterListenersPass` and the autoconfiguration of `#[AsEventListener]` and `EventSubscriberInterface` work as in Symfony;
- the kernel event aliases apply, so a listener typed on `ControllerEvent` listens to `kernel.controller`.

`KernelPasses::register()` calls the registrar, so `ContainerFactory::build()` does it for you. A host that builds its own builder (a hand-built boilerplate) makes the call once, before the compile. Registering a second dispatcher fails, so publishers and listeners always share one instance.

```php
use Symfony\Component\EventDispatcher\Attribute\AsEventListener;

final class SendWelcomeMail
{
    #[AsEventListener]
    public function __invoke(UserRegistered $event): void { /* ... */ }
}

// Publish: inject Symfony\Contracts\EventDispatcher\EventDispatcherInterface.
$dispatcher->dispatch(new UserRegistered($userId));
```

A host kernel's `HostKernelInterface::dispatch(object $event, ?string $eventName = null): object` has the signature of Symfony's `dispatch()`, delegates to `EventDispatcherRegistrar::resolve($container)`, and lets a listener exception reach the caller unwrapped. If the dispatcher is missing it fails with a message that names the registrar.

Use events for domain facts inside one product: an order was placed, a user was enrolled.

## Hooks

`HookManagerInterface` (default `HookManager`, static proxy `HookFacade`) keeps WordPress's grammar on purpose: adopting Symfony's order would break every WordPress extension author, and filters have no Symfony equivalent. The registry is per instance, so each container has its own. A hook tag is a free string; use the `vendor.component.thing` convention, since nothing validates it. Names, members and ordering are in [Hooks — Public Surface & Naming](./hooks-public-surface).

| | `HookManager` | Symfony event dispatcher |
| --- | --- | --- |
| Priority order | lower runs first | higher runs first |
| Default priority | 10 | 0 |
| Stop the chain | not possible: every callback runs | `stopPropagation()` on a `StoppableEventInterface` |
| Same callable registered twice | runs twice | runs twice |
| Filters | `applyFilters()` threads a value | no value threading |
| Callback arguments | positional | one event object |
| Callback exceptions | propagate, never swallowed | propagate |

`HookManager` does not use the event dispatcher and the dispatcher does not use `HookManager`. A filter is not an event: when listeners transform a value, use a filter; when they only react to an object, use an event.

A module's hooks are the `HookRegisterInterface` services it lists in its `HOOKS` constant. A register is a private, autowired service whose `register(HookManagerInterface $hooks)` method adds the callbacks, so it needs no facade.

Use hooks where a third party must extend a product by name, with no class to subscribe to.

## Host bridges

`HostEventBridgeInterface` is the contract for a named broadcast that code outside the framework can hear. The framework implements none: each host adapter does. It is deliberately not a dispatcher. It takes a name instead of an event object, a positional payload and void listeners, and it has no `stopPropagation()`.

| Host      | What the bridge reaches                                                                                                                                                                                       |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Moodle    | `MoodleHostEventBridge` runs over the product's `HookManager`, in memory and in process. Moodle's own hooks and events are separate; see [Event Observation](./adapters/moodle/event-observation-detail). |
| WordPress | `WpHostEventBridge` maps the name onto native actions and filters, so WordPress code hears it. See [Hooks](../how-to/wordpress/hooks).                                                                        |

The Symfony dispatcher is never visible to the host: WordPress code does not hear it, and Moodle's native mechanisms are typed. The bridge is the common denominator of the two hosts.

## Who dispatches what

| Source                                     | Dispatched on                | Heard by                                             |
| ------------------------------------------ | ---------------------------- | ---------------------------------------------------- |
| `HostKernelInterface::dispatch($event)`    | the Symfony event dispatcher | listeners and subscribers of the product's container |
| `HookFacade::doAction()`, `applyFilters()` | the product's `HookManager`  | callbacks added with `addAction()` and `addFilter()` |
| `HostEventBridgeInterface::dispatch()`     | the adapter's bridge         | bridge listeners and, on WordPress, native hooks     |
| Messenger and worker events                | the Symfony dispatcher       | transport and worker listeners, not domain signals   |

Symfony's `Worker` and `SendMessageMiddleware` dispatch infrastructure events through the same dispatcher (`WorkerMessageHandledEvent`, `WorkerMessageFailedEvent`, `SendMessageToTransportsEvent` and others). They describe how messages move, not what happened in the domain. Use them for operations such as logs, metrics or stopping an idle worker, and never put a domain rule on them.

## Bridge versus dispatcher

`HostEventBridgeInterface` differs from Symfony's dispatcher and from PSR-14: it takes a name instead of an event object, the payload is positional, listeners return nothing, there is no `stopPropagation()`, a lower priority runs first with a default of 10, and an identical callable is not deduplicated. An implementation over native WordPress hooks inherits WordPress's deduplication.

On Moodle the bridge runs in memory and in process, so only listeners registered through it hear a dispatch, and native Moodle code does not. To reach native code an adapter uses the Moodle Hooks API (4.3 and later) with a typed hook class and callbacks in `db/hooks.php`, or the Events API with observers in `db/events.php`. The PSR-14 alias of the framework container always points to the product's Symfony dispatcher, never to Moodle's `\core\hook\manager`.

## One hook facade per product

On a host, several products can share one request, and each boots its own kernel. A facade slot that two products share would let the last write win. Each host product therefore declares its own facade base and a `ProductHookFacade` in that slot:

```php
final class ProductHookFacade extends HookFacade
{
    protected static function facadeSlot(): string
    {
        return ProductFacade::class;
    }
}
```

The facade is required only when the product binds `HookManagerInterface` itself; the framework's default binding never forces one. A `HookFacade` left on the default slot is refused at the first boot with a `LogicException` that names the product and the class. The default slot belongs to the standalone runtime, which runs one application per process. See [FW-022](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-022-container-discovery-and-facades.md) and [Writing a Host Adapter](../how-to/write-a-host-adapter).
