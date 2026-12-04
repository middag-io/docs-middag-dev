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

Typed events run on `symfony/event-dispatcher`. The framework has no dispatcher class of its own. `EventDispatcherRegistrar` wires the `event_dispatcher` service on any `ContainerBuilder`, so a host that builds its own container gets the same dispatcher. `#[AsEventListener]` and `EventSubscriberInterface` work as in Symfony. The static entry point `Kernel::dispatch()` of an adapter has the Symfony signature and lets listener exceptions propagate.

Use events for domain facts inside one product: an order was placed, a user was enrolled.

## Hooks

`HookManager` keeps string hooks with WordPress grammar: filters transform a value and return it, actions run for side effects. Lower priority runs first, and the default is `10`. The registry is per instance, so each container has its own. `HookFacade` is the static proxy over it. A listener failure is not swallowed. Names, members and ordering are in [Hooks — Public Surface & Naming](./hooks-public-surface).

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
| `Kernel::dispatch($event)`                 | the Symfony event dispatcher | listeners and subscribers of the product's container |
| `HookFacade::doAction()`, `applyFilters()` | the product's `HookManager`  | callbacks added with `addAction()` and `addFilter()` |
| `HostEventBridgeInterface::dispatch()`     | the adapter's bridge         | bridge listeners and, on WordPress, native hooks     |
| Messenger and worker events                | the Symfony dispatcher       | transport and worker listeners, not domain signals   |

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

The facade is required when the product's container binds `HookManagerInterface`. A `HookFacade` left on the default slot is refused at the first boot with a `LogicException` that names the product and the class. The default slot belongs to the standalone runtime, which runs one application per process. See [FW-022](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-022-container-discovery-and-facades.md) and [Writing a Host Adapter](../how-to/write-a-host-adapter).
