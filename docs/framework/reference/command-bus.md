---
title: 'Command bus, handlers and scheduling'
---

# Command bus, handlers and scheduling

The framework has one bus, and it is Symfony Messenger. A message is handled immediately when it has no route, or sent to a transport for a worker to handle later. The same `dispatch()` call does both: routing decides, never the caller. The scheduler is `symfony/scheduler`. [FW-008](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-008-command-bus-async-job-model.md) records the design; this page is the reference for what a product writes and what the framework adds.

## What the framework adds to Symfony

Outside FrameworkBundle nobody wires Messenger. The framework carries that wiring and a few pieces Symfony does not have.

| Piece | Role |
| --- | --- |
| `MessengerDefinitions` | Registers the service definitions and autoconfiguration that FrameworkBundle adds, with FrameworkBundle's service ids, so Symfony's documentation and console commands apply as written. |
| `MessengerConfigurator` and `MessengerOptions` | Turn transports, a failure transport, extra routes and buses into container definitions. `MessengerOptions` is a `final readonly` value object. |
| `CommandSerializer` | The default serializer of every transport. It keeps a queue row from naming a class or a stamp. |
| `WorkerFactory` and `WorkerRunOptions` | Build a Symfony `Worker` where a console command cannot run, such as a host tick. |
| `StopWorkerWhenIdleListener` | Stops a worker on the first empty round. Symfony has no such listener. |
| `#[RecurringCommand]` and `RecurringCommandCatalog` | Schedule a command object, and let a host read the schedule without a running scheduler. |

The `MessageBusFactory` builds the same stack in plain PHP for code with no compiled container.

## Handlers and routing

- A handler is declared with Symfony's `#[AsMessageHandler]`. The framework has no handler attribute and no locator of its own.
- A message is routed with `#[AsMessage(transport: 'async')]` on the class, which is repeatable. A class that cannot carry the attribute is routed through `MessengerOptions::$routing`.
- A message with no attribute and no route is handled inline.
- A message with no handler fails. A sync dispatch throws `NoHandlerForMessageException`; an async message is retried and then reaches the failure transport. Nothing is dropped silently.
- Handlers stay private services.

`MessageRoutingPass` fails the container compile, naming the class, when a message names a transport that is not configured, when a message routed to a `CommandSerializer` transport does not implement `CommandInterface`, or when a transport that is not synchronous has no failure transport.

A message that is only handled inline does not need to implement `CommandInterface`. A message that travels through a queue does.

## `CommandInterface` and the payload contract

`CommandInterface` is the serialized-payload contract and nothing else:

```php
public function toPayload(): array;               // primitives only
public static function fromPayload(array $payload): static;
```

There is no base class. A command is a plain class that implements the interface. The names are camelCase.

[`CommandSerializer`](https://github.com/middag-io/middag-php-framework/blob/main/src/Bus/Command/CommandSerializer.php) encodes the payload as JSON and writes the class name in the `type` header.

- It encodes only a `CommandInterface` and decodes only a subclass of it. It never calls `unserialize()` and never instantiates another class.
- It reads and writes a closed list of stamps, each under a fixed alias: redelivery, delay, error details, sent to failure transport, transport names, bus name, user context and the name of a handler that already ran. A stamp outside the list is neither written nor read back.
- A user id keeps its type, `int`, `string` or `null`, through the round trip.
- A row that cannot be decoded fails with a `MessageDecodingFailedException` that does not carry the raw row.

Changing the payload shape of messages already waiting in a transport needs a rollout plan: the interface does not version payloads.

## Transports, retry and the failure transport

A transport is Symfony's `TransportInterface`, built from a DSN. `sync://` and `in-memory://` are registered. `DoctrineTransportFactory` registers `doctrine://default?table_name=queue` when `doctrine/dbal` and `symfony/doctrine-messenger` are installed, over the container's one DBAL connection. Those two packages are suggested, never required, and `DoctrineTransportFactory::missingReason()` names the missing one.

Retry and failure handling are Symfony's: `MultiplierRetryStrategy` per transport (3 retries, 1000 ms, multiplier 2, jitter 0.1 by default), `SendFailedMessageForRetryListener` and `SendFailedMessageToFailureTransportListener`. The framework has no attempt store, no attempt stamp and no heartbeat of its own.

A transport that is not synchronous needs a failure transport, or the compile fails. The Doctrine table `messenger_messages` holds a row only while a message is in flight; it is a pipe, not a job ledger.

## Recurring commands

Symfony's `#[AsCronTask]` and `#[AsPeriodicTask]` call a service method. [`#[RecurringCommand]`](https://github.com/middag-io/middag-php-framework/blob/main/src/Bus/Attribute/RecurringCommand.php) schedules a command object instead, so the firing goes through the bus and routing decides whether it runs inline or on a worker.

```php
#[RecurringCommand(cron: '0 3 * * *')]
final readonly class PruneExpiredSessions implements CommandInterface { /* ... */ }

#[RecurringCommand(every: '1 hour', arguments: ['limit' => 500])]
final readonly class SyncCatalog implements CommandInterface { /* ... */ }
```

- Exactly one of `cron` and `every` is set. `timezone` goes with `cron`; `from` and `until` go with `every`.
- The command is built through its constructor with the named `arguments`: scalars, `null` or lists of those. No service is autowired into a command, and a command whose constructor needs a service cannot use this attribute. The container compile checks it.
- `schedule` groups commands into one Symfony `Schedule` per name. The default name is `default`.
- A product's own `#[AsSchedule]` provider with the same name is decorated, not replaced.

`RecurringCommandCatalog` is built at compile time from the same declarations. A host adapter reads `all()` or `forSchedule()` and maps each `RecurringCommandDeclaration` to its own scheduler; on each firing it dispatches `$declaration->createCommand()` on the bus. Moodle projects to task rows, and WordPress to WP-Cron intervals, with Action Scheduler required for a cron expression.

## Running the worker

The worker is Symfony's `Worker`. Where there is a console, use Symfony's commands. In the standalone composition they are loaded by `StandaloneApp::console()`:

```bash
bin/console messenger:consume async scheduler_default
bin/console messenger:failed:show
bin/console messenger:failed:retry
bin/console debug:scheduler
```

Where there is no console, a host tick builds the worker through `WorkerFactory`. Each call builds a new `Worker`, because a stopped `Worker` cannot be reused, and the per-run listeners are removed afterwards, also when the run throws.

```php
$factory->run(
    $factory->receivers('async'),
    new WorkerRunOptions(stopWhenIdle: true, messageLimit: 50, timeLimit: 50),
);
```

| Option | Effect |
| --- | --- |
| `messageLimit`, `memoryLimit`, `failureLimit` | Symfony's own limit listeners |
| `timeLimit` | The `time_limit` option of `Worker::run()` |
| `stopWhenIdle` | `StopWorkerWhenIdleListener`: stop on the first idle round, with no sleep |
| `sleepMicroseconds` | The idle sleep, one second by default |
| `signals` | `pcntl` handlers that call `stop()`; empty installs none, and a non-empty list without `pcntl` throws |

The full run guide, with the host receiver contract, is in the [framework repository](https://github.com/middag-io/middag-php-framework/blob/main/docs/worker.md).

## Under a host

A host adapter has its own queue and task runner, and it plugs into the Symfony worker in three parts: a transport over the host queue, a per-tick receiver passed to `WorkerFactory::run()` with `stopWhenIdle: true`, and a task that never rethrows. The task rethrows only when the retry or failure send itself fails, so the original stays unacknowledged and is redelivered, or when the host cannot boot the product. Otherwise the host's own retry would fire next to Symfony's and run the message twice.

The kit classes `HostReceiverConformanceTestCase` and `HostTaskFailureSemanticsConformanceTestCase` prove both parts in an adapter's own suite. See [Writing a Host Adapter](../how-to/write-a-host-adapter).

## The durable transport is for standalone hosts

The Doctrine transport suits a standalone PHP host. Under Moodle or WordPress it would open a second database connection, create a table outside `install.xml` or `dbDelta` (invisible to backup, restore and uninstall) and ignore the host's table prefix. The framework cannot tell which host it runs on, so refusing the transport there is the host adapter's job. Standalone, the queue and the domain tables share the one connection that the framework's `ConnectionAdapterInterface` also uses.

## Boundary of governed jobs

The framework ships no persisted job record. Retry history, correlation, deduplication and audit belong to proprietary products built on top of it. A command dispatched through this bus is not a persisted job aggregate, and this page does not define job fields, states or database behaviour.
