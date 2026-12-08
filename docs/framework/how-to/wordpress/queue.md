---
title: 'wordpress adapter — Queue Work and Recurring Commands'
---

# Queue work and run recurring commands

**Goal:** run work outside the request as queued commands on Action Scheduler or WP-Cron, run a command on a schedule, and inspect and retry failed messages with WP-CLI.

**Prerequisites:**

- A plugin with a kernel ([Getting started](../../tutorials/wordpress/getting-started)). This guide calls it **Acme Notes**, component `acme-notes`, table prefix `acme_notes_`, kernel `Acme\Notes\Core\Kernel`.
- WP-CLI, for the operator commands.

The queue is Symfony Messenger. A command is a small data object, a handler runs it, and the adapter's transports carry it between requests. You never schedule a WordPress hook by hand for the plugin's own work.

| Piece | What it is |
| --- | --- |
| `wp-action-scheduler://default` | the async transport: one Action Scheduler action per message, or a WP-Cron single event when the site has no Action Scheduler |
| `wp-failure://default?table=...` | the durable failure transport: a table of the plugin |
| `CommandInterface` | the framework contract of a queued command |
| `#[RecurringCommand]` | puts a command on a schedule |
| `MessengerCommandRegistrar` | adds `wp <root> failed` and `wp <root> recurring run` |

## 1. Declare the transports

Turn on the failure table in `plugin()` and declare the transports in `messengerOptions()`. The failure table is always `<tablePrefix>messenger_failures`, and the schema step creates it, so the schema version is 1 or more:

```php
use Acme\Notes\Domain\Command\ReindexNote;
use Acme\Notes\Domain\Command\SendDigest;
use Middag\Framework\Bus\DependencyInjection\MessengerOptions;
use Middag\Framework\Bus\DependencyInjection\TransportOptions;

protected static function plugin(): WpPluginOptions
{
    return new WpPluginOptions(
        pluginFile: \dirname(__DIR__, 2) . '/acme-notes.php',
        componentName: 'acme-notes',
        tablePrefix: 'acme_notes_',
        schemaVersion: 1,
        failureTable: true,
    );
}

protected static function messengerOptions(): MessengerOptions
{
    return new MessengerOptions(
        transports: [
            'async' => new TransportOptions('wp-action-scheduler://default'),
            'failed' => new TransportOptions('wp-failure://default?table=acme_notes_messenger_failures'),
        ],
        failureTransport: 'failed',
        routing: [
            ReindexNote::class => ['async'],
            SendDigest::class => ['async'],
        ],
    );
}
```

- A message routed to `async` is queued; any other message runs in the request that dispatches it.
- The container build fails when a host transport has no durable failure transport, or one on another table.
- Each queued message is one Action Scheduler action on the hook `acme-notes_messenger_envelope`, in the group `acme-notes`. Without Action Scheduler, the transport uses WP-Cron single events, each with a lease that redelivers it when its run dies, up to `WpPluginOptions::$maxRedeliveries` times.

## 2. Write a command and its handler

A queued command implements the framework's `CommandInterface`. The transport stores `toPayload()` as JSON and rebuilds the command with `fromPayload()`; no PHP serialization is written or read. Keep it to data, never a service:

```php
<?php

declare(strict_types=1);

namespace Acme\Notes\Domain\Command;

use Middag\Framework\Bus\Contract\CommandInterface;

final readonly class ReindexNote implements CommandInterface
{
    public function __construct(
        public int $noteId,
    ) {}

    public function toPayload(): array
    {
        return ['noteId' => $this->noteId];
    }

    public static function fromPayload(array $payload): static
    {
        return new self((int) $payload['noteId']);
    }
}
```

The handler is a service with Symfony's `#[AsMessageHandler]`. Discovery registers it:

```php
<?php

declare(strict_types=1);

namespace Acme\Notes\WordPress\Message;

use Acme\Notes\Domain\Command\ReindexNote;
use Acme\Notes\Domain\NoteIndex;
use Symfony\Component\Messenger\Attribute\AsMessageHandler;

#[AsMessageHandler]
final readonly class ReindexNoteHandler
{
    public function __construct(
        private NoteIndex $index,
    ) {}

    public function __invoke(ReindexNote $command): void
    {
        $this->index->rebuild($command->noteId);
    }
}
```

Delivery is at least once, so a handler is idempotent: running it twice leaves the same result.

## 3. Dispatch it

Inject Symfony's `MessageBusInterface` where the work starts:

```php
use Acme\Notes\Domain\Command\ReindexNote;
use Symfony\Component\Messenger\MessageBusInterface;

final readonly class NoteService
{
    public function __construct(
        private MessageBusInterface $bus,
    ) {}

    public function rename(int $noteId, string $title): void
    {
        // ... save the title ...
        $this->bus->dispatch(new ReindexNote($noteId));
    }
}
```

The message runs as the user who dispatched it: `current_user_can()` and the default post author follow that user in the handler. A message dispatched from WP-Cron, WP-CLI or a queue runner runs with no user. A message is at most 7936 characters of JSON, the user stamp included.

## 4. Run a command on a schedule

Put `#[RecurringCommand]` on the command class. Discovery finds it, and the adapter keeps the schedule in step with the plugin:

```php
<?php

declare(strict_types=1);

namespace Acme\Notes\Domain\Command;

use Middag\Framework\Bus\Attribute\RecurringCommand;
use Middag\Framework\Bus\Contract\CommandInterface;

#[RecurringCommand(every: 86400)]
final readonly class SendDigest implements CommandInterface
{
    public function toPayload(): array
    {
        return [];
    }

    public static function fromPayload(array $payload): static
    {
        return new self();
    }
}
```

- **A fixed frequency of 60 seconds or more** (`every: 3600`) runs on WP-Cron. Each tick dispatches the command; because `SendDigest` is routed to `async`, the tick only enqueues it, and the queue runs it with Symfony's retries and the failure table behind it.
- **A cron expression** (`cron: '0 6 * * *'`, five fields or one of the six macros, in UTC) or **a calendar frequency** runs on Action Scheduler and needs it on the site. Either install and activate the Action Scheduler plugin (or WooCommerce, which ships it) on the site, or require the package and load it from the main plugin file before `plugins_loaded`:

  ```bash
  composer require woocommerce/action-scheduler
  ```

  ```php
  require __DIR__ . '/vendor/autoload.php';
  require_once __DIR__ . '/vendor/woocommerce/action-scheduler/action-scheduler.php';
  ```

- A cron expression or a calendar frequency on a site without Action Scheduler fails the boot with its own message, which names the command and both ways to get Action Scheduler: `Acme\Notes\Domain\Command\SendDigest needs Action Scheduler: install and activate the Action Scheduler plugin (or WooCommerce, which ships it) on the site, or require woocommerce/action-scheduler in the plugin and include its action-scheduler.php from the plugin main file before plugins_loaded.`
- Anything else WordPress cannot run fails the boot too, and the PHP error log names the command and the field (`#[RecurringCommand] on "...", field "...": ...`). The refusals are:
  - a frequency under 60 seconds;
  - `transports`, `from`, `until` or a `jitter` above zero;
  - a `timezone` other than UTC;
  - a hashed (`#`) expression, a macro Action Scheduler does not know, an expression with other than five fields, or one Action Scheduler's parser refuses;
  - the same declaration twice, with the same schedule and arguments.
- `arguments` passes named constructor arguments to the command, scalars or lists of scalars: `#[RecurringCommand(every: 3600, arguments: ['scope' => 'open'])]`.

## 5. Add the operator commands

Register the WP-CLI commands in `wire()`, under a root of your own:

```php
use Middag\WordPress\Bus\MessengerCommandRegistrar;
use Middag\WordPress\Bus\MessengerConsole;

$this->on('cli_init', static function (): void {
    (new MessengerCommandRegistrar(static::get(MessengerConsole::class), 'acme'))->register();
});
```

The root is lowercase letters, digits and dashes. Outside WP-CLI, `register()` does nothing.

```bash
wp acme recurring run SendDigest   # run a recurring command now, in this process
wp acme failed show                # list the failed messages
wp acme failed show 12             # one message, with its error
wp acme failed retry 12            # retry it; the row is claimed, so two operators never run it twice
wp acme failed remove 12           # drop it
```

`recurring run` takes the command's class or its short name. The `failed` commands are Symfony's `messenger:failed:*` commands over the plugin's failure table. Action Scheduler's own screen (**Tools > Scheduled Actions**, group `acme-notes`) shows the queued actions.

## 6. What the lifecycle does with the queue

- **Deactivation** parks the pending WP-Cron messages and clears the recurring schedule.
- **Activation** restores them and creates the failure table when it is missing.
- **Uninstall** removes the plugin's actions, events, options and failure table, and nothing of another plugin.

On multisite each step runs on every site the plugin is on. You write no code for any of it.

## What can go wrong

- **The plugin is inert after you add a recurring command.** The boot failed: a schedule that needs Action Scheduler on a site without it (the log line names the command and says `needs Action Scheduler`), or a refusal listed in step 4, such as a frequency under 60 seconds (the log line names the command and the field).
- **`The schema step creates the failure table: a plugin with a failure table has a schema version of 1 or more.`** `WpPluginOptions` throws it (`InvalidArgumentException`), so the boot fails. Set `schemaVersion` to 1 or more.
- **Nothing runs on a quiet site.** WP-Cron runs on page loads. On a site with little traffic, or with `DISABLE_WP_CRON`, run it from the system cron (`wp cron event run --due-now`), and run the Action Scheduler queue with `wp action-scheduler run`.
- **A long handler runs twice.** Action Scheduler marks an action that runs longer than its failure period as failed. Set `action_scheduler_failure_period` above the longest handler, and keep handlers idempotent.
- **`dispatch()` throws `WpTransportException`.** The action's argument encodes to more than 7936 characters of JSON: the message body and its headers, stamps included, with the envelope fields (carry ids, not records), or it was dispatched before Action Scheduler initialised on `init`. Dispatch from `init` or later.
- **A message goes to the failure table without running.** Its user stamp is not a WordPress user id above zero.
- **`wp acme failed` is not a registered command.** `wire()` did not run, because the boot failed, or the `cli_init` callback is missing.
- **The failure table is missing.** `wp acme doctor` reports it as `failure-table` ([Boot diagnostics](./diagnostics)). Deactivate and activate the plugin to run the schema step.

## Reference

- [Queue and recurring commands](../../reference/adapters/wordpress/#queue-and-recurring-commands): the transports and their limits.
- [Command bus, handlers and scheduling](../../reference/command-bus): the framework's bus, `CommandInterface` and `#[RecurringCommand]`.
- [Configuration & Identity](../../reference/adapters/wordpress/configuration#lifecycle): what activation, deactivation and uninstall do.
