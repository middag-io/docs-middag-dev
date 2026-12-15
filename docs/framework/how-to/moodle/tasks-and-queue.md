---
title: 'moodle adapter — Scheduled and Queued Work'
---

# Run scheduled and queued work

**Goal:** run work outside the request as queued commands that Moodle's cron runs as ad hoc tasks, run a command on a schedule as a Moodle scheduled task, and inspect and retry the messages that failed.

**Prerequisites:**

- A plugin with a kernel and a composition root ([Getting started](/framework/tutorials/moodle/getting-started)). This guide calls it **Acme Notes**, component `local_acmenotes`, kernel `local_acmenotes\app\Kernel`, composition root `local_acmenotes\app\Bootstrap`.
- Moodle's cron running on the site. The plugin needs no worker of its own.

The queue is Symfony Messenger. A command is a small data object, a handler runs it, and the adapter's transports carry it between requests.

| Piece | What it is |
| --- | --- |
| `moodle-adhoc://<name>` | the queue transport: one Moodle ad hoc task per message, of a task class of your plugin |
| `moodle-failed://default` | the failure transport: a table of your plugin |
| `Bus\AbstractMessengerAdhocTask` | the base of the ad hoc task class that runs one message |
| `#[RecurringCommand]` | puts a command on a schedule |
| `Bus\AbstractRecurringCommandTask` and `Bus\ScheduledTaskProjection` | the scheduled task of a recurring command and its row in `db/tasks.php` |
| `Bus\FailedMessagesCli` | the CLI over the failure table |

## 1. Create the failure table

A queue needs a place for the messages that fail for good. Add the table to `db/install.xml`; its name is the one the composition root passes to `MoodleBootstrap`:

```xml
<TABLE NAME="local_acmenotes_failed" COMMENT="Messages the Messenger worker could not deliver">
    <FIELDS>
        <FIELD NAME="id" TYPE="int" LENGTH="10" NOTNULL="true" SEQUENCE="true" />
        <FIELD NAME="body" TYPE="text" NOTNULL="true" SEQUENCE="false" />
        <FIELD NAME="headers" TYPE="text" NOTNULL="true" SEQUENCE="false" />
        <FIELD NAME="transport" TYPE="char" LENGTH="100" NOTNULL="true" SEQUENCE="false" />
        <FIELD NAME="timecreated" TYPE="int" LENGTH="10" NOTNULL="true" DEFAULT="0" SEQUENCE="false" />
        <FIELD NAME="availableat" TYPE="int" LENGTH="10" NOTNULL="true" DEFAULT="0" SEQUENCE="false" />
    </FIELDS>
    <KEYS>
        <KEY NAME="primary" TYPE="primary" FIELDS="id" />
    </KEYS>
    <INDEXES>
        <INDEX NAME="timecreated" UNIQUE="false" FIELDS="timecreated" />
        <INDEX NAME="availableat" UNIQUE="false" FIELDS="availableat" />
    </INDEXES>
</TABLE>
```

On a site that already has the plugin, create it in `db/upgrade.php` too, with `$dbman->install_one_table_from_xmldb_file(__DIR__ . '/install.xml', 'local_acmenotes_failed')` ([Store data in your plugin's tables](/framework/how-to/moodle/persistence#_2-change-it-in-db-upgrade-php)). The rows keep the user the message was sent for, so declare the table in the [privacy provider](/framework/how-to/moodle/privacy).

## 2. Write the queue task

The transport stores each message as an ad hoc task of a class of your plugin. The class only names the kernel. Create `classes/task/queue_task.php`:

```php
<?php

declare(strict_types=1);

namespace local_acmenotes\task;

use local_acmenotes\app\Kernel;
use Middag\Moodle\Bus\AbstractMessengerAdhocTask;

// Cron loads this class without lib.php: register the autoloader first.
require_once __DIR__ . '/../../vendor/autoload.php';

final class queue_task extends AbstractMessengerAdhocTask
{
    protected static function kernelClass(): string
    {
        return Kernel::class;
    }
}
```

Moodle builds task classes itself: add `'task'` to the exclusions of `ServiceDiscovery::register()` in the composition root.

When cron runs the task, the base reads one message and hands it to Symfony's worker in your plugin's kernel, so Symfony's retry and failure listeners are the only retry logic. A message that fails is retried with Symfony's defaults (3 retries, from 1 second, doubling); after the last retry it moves to the failure table.

## 3. Declare the transports

In `Bootstrap::definitions()`, register Messenger before the framework defaults, then route each queued command to the queue:

```php
use local_acmenotes\domain\command\ReindexNote;
use local_acmenotes\task\queue_task;
use Middag\Framework\Bus\DependencyInjection\MessengerConfigurator;
use Middag\Framework\Bus\DependencyInjection\MessengerDefinitions;
use Middag\Framework\Bus\DependencyInjection\MessengerOptions;
use Middag\Framework\Bus\DependencyInjection\TransportOptions;
use Middag\Moodle\Bus\MoodleFailureTransport;

// After the synthetic router, before FrameworkDefaults::register():
MessengerDefinitions::register($builder);
MessengerConfigurator::configure($builder, new MessengerOptions(
    transports: [
        'async' => new TransportOptions(dsn: 'moodle-adhoc://async', options: ['task' => queue_task::class]),
        MoodleFailureTransport::NAME => new TransportOptions(dsn: 'moodle-failed://default'),
    ],
    failureTransport: MoodleFailureTransport::NAME,
    routing: [ReindexNote::class => ['async']],
));
```

- The host of a `moodle-adhoc://` DSN is the transport's name. Each queue transport needs its own task class.
- A message routed to `async` is queued; any other message runs in the request that dispatches it.
- The container build fails when a queue transport has no failure table name or no `moodle-failed://` transport. Its message carries the table definition to copy.

## 4. Write a command and its handler

A queued command implements the framework's `CommandInterface`. The transport stores `toPayload()` and rebuilds the command with `fromPayload()`. Keep it to plain values, never a service:

```php
<?php

declare(strict_types=1);

namespace local_acmenotes\domain\command;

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

namespace local_acmenotes\domain\command;

use local_acmenotes\domain\NoteIndex;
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

## 5. Dispatch it

Inject Symfony's `MessageBusInterface` where the work starts, in a controller or a service:

```php
use local_acmenotes\domain\command\ReindexNote;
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

- The message runs as the user who dispatched it: the bus stamps the acting user on a send from a web request, and the adapter sets `$USER` to that user while the handler runs. To be explicit, or from a CLI script, pass the stamp yourself: `$this->bus->dispatch($command, [new UserContextStamp((int) $USER->id)])` (`Middag\Framework\Bus\Context\UserContextStamp`).
- A message with no user, or a null one, runs as no user, never as the cron user.
- While an administrator is logged in as another user, a send is refused with `LoginAsDispatchException`: queued work would run with that user's full session.

## 6. Run a command on a schedule

Put `#[RecurringCommand]` on the command class. Discovery finds it, and the build checks that Moodle's cron can run it:

```php
<?php

declare(strict_types=1);

namespace local_acmenotes\domain\command;

use Middag\Framework\Bus\Attribute\RecurringCommand;
use Middag\Framework\Bus\Contract\CommandInterface;

#[RecurringCommand(cron: '15 3 * * *')]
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

Moodle keys a scheduled task by its class, so each recurring command gets one task class. Create `classes/task/send_digest_task.php`:

```php
<?php

declare(strict_types=1);

namespace local_acmenotes\task;

use local_acmenotes\app\Kernel;
use local_acmenotes\domain\command\SendDigest;
use Middag\Moodle\Bus\AbstractRecurringCommandTask;

// Cron and the scheduled task page load this class without lib.php.
require_once __DIR__ . '/../../vendor/autoload.php';

final class send_digest_task extends AbstractRecurringCommandTask
{
    public static function commandClass(): string
    {
        return SendDigest::class;
    }

    public function get_name(): string
    {
        return get_string('task_send_digest', 'local_acmenotes');
    }

    protected static function kernelClass(): string
    {
        return Kernel::class;
    }
}
```

List it in `db/tasks.php`. The row's schedule is read from the attribute, with no container and no kernel:

```php
<?php

defined('MOODLE_INTERNAL') || die();

require_once __DIR__ . '/../vendor/autoload.php';

$tasks = [
    \Middag\Moodle\Bus\ScheduledTaskProjection::row(\local_acmenotes\task\send_digest_task::class),
];
```

Add the `task_send_digest` string, raise the plugin version and run the upgrade: Moodle reads `db/tasks.php` only then, so a schedule changes only with a version bump. `row($taskClass, disabled: true)` ships the task switched off.

- **`cron`** takes five fields: `*`, `*/n`, a number, a range `a-b`, or a list of numbers and ranges. Moodle evaluates them in the server time zone.
- **`every`** takes an interval the clock can say exactly: a number of minutes that divides an hour, a number of hours that divides a day, one day or one week (`every: 900`, `every: 'PT15M'`, `every: '1 day'`).
- **Refused**, at the build and again in `db/tasks.php`: a macro (`@daily`) or a hashed expression, a sixth field for seconds, `timezone`, `jitter`, `from`, `until`, `transports`, and a Symfony `#[AsCronTask]` or `#[AsPeriodicTask]`, which nothing runs on Moodle.

When cron runs the task, it dispatches a new command on the default bus as no user; routing decides whether it runs in the task or is queued. An exception from a handler that runs in the task fails the task, and Moodle records the failure.

## 7. Run and inspect the work

Run the queue or one scheduled task now, from the Moodle code directory:

```bash
php admin/cli/adhoc_task.php --execute
php admin/cli/scheduled_task.php --execute='\local_acmenotes\task\send_digest_task'
```

For the failed messages, add a CLI script of your plugin, `cli/failed_messages.php`:

```php
<?php

define('CLI_SCRIPT', true);

require __DIR__ . '/../../../config.php';
require_once __DIR__ . '/../lib.php';

exit(\Middag\Moodle\Bus\FailedMessagesCli::run(\local_acmenotes\app\Kernel::class, $argv));
```

```bash
php local/acmenotes/cli/failed_messages.php messenger:failed:show        # list the failed messages
php local/acmenotes/cli/failed_messages.php messenger:failed:show 12     # one message, with its error
php local/acmenotes/cli/failed_messages.php messenger:failed:retry 12    # retry it
php local/acmenotes/cli/failed_messages.php messenger:failed:remove 12   # drop it
```

They are Symfony's `messenger:failed:*` commands over the plugin's failure table. A retried or removed row leaves the table. `FailedMessagesCli::run()` refuses to run outside a CLI script.

## What can go wrong

- **The build fails with `The plugin declares the adhoc transports [async] and has no place to keep failed messages`.** The failure table name or the `moodle-failed://default` transport is missing. Add them as in steps 1 and 3.
- **`The transport "async" needs the option "task"`.** The queue transport has no `task` option, or the class does not extend `AbstractMessengerAdhocTask`.
- **`The #[RecurringCommand] of ... cannot run on Moodle cron`.** The message names the field and why it is refused. Change the declaration as in step 6.
- **A new or changed schedule does not show on the scheduled tasks page.** Moodle reads `db/tasks.php` on upgrade. Raise the version and run the upgrade.
- **Nothing runs.** Moodle's cron is not running. Run `php admin/cli/cron.php` from the system scheduler, as Moodle requires.
- **A queued message fails at once with the boot error.** The kernel did not boot under cron. The task rethrows the boot failure and Moodle retries the untouched row with its own fail delay; fix the boot and the row runs again.
- **`dispatch()` throws `LoginAsDispatchException`.** The user is logged in as another user. Dispatch the work outside the login-as session.

## Reference

- [Command bus, handlers and scheduling](/framework/reference/command-bus): the framework's bus, `CommandInterface` and `#[RecurringCommand]`.
- [Reference — Moodle Adapter](/framework/reference/adapters/moodle/#public-surface): the `Bus` classes of the adapter.
- [Implement the privacy provider](/framework/how-to/moodle/privacy): the failure table holds personal data.
