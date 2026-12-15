---
title: 'moodle adapter — Privacy Provider'
---

# Implement the privacy provider

**Goal:** answer Moodle's privacy API (data export and deletion requests) for the personal data your plugin stores, with the queries in one repository of your plugin's container.

**Prerequisites:**

- A plugin with a kernel and a composition root ([Getting started](/framework/tutorials/moodle/getting-started)). This guide calls it **Acme Notes**, component `local_acmenotes`, kernel `local_acmenotes\app\Kernel`, composition root `local_acmenotes\app\Bootstrap`.
- A table with personal data. This guide uses `local_acmenotes_note`, whose `userid` column is the author ([Store data in your plugin's tables](/framework/how-to/moodle/persistence)).

Moodle calls static methods of `classes/privacy/provider.php`, with fixed signatures. Each method hands your plugin's `Kernel` class to the adapter's delegate, `Privacy\PrivacyProvider`, which reads the plugin's `Privacy\Contract\PrivacyRepositoryInterface` through the kernel and calls it.

| Piece | Role |
| --- | --- |
| `classes/privacy/provider.php` | Moodle's entry: metadata, and one line per request method |
| `Privacy\PrivacyProvider` | the delegate: calls the repository, then every extra provider |
| your `PrivacyRepositoryInterface` | the queries: find, export and delete the user's data |

## 1. Write the repository

The repository answers the six requests of Moodle's privacy API. Inject the connection and use the table's logical name:

```php
<?php

declare(strict_types=1);

namespace local_acmenotes\privacy;

use context_system;
use core\context;
use core_privacy\local\request\approved_contextlist;
use core_privacy\local\request\approved_userlist;
use core_privacy\local\request\contextlist;
use core_privacy\local\request\transform;
use core_privacy\local\request\userlist;
use core_privacy\local\request\writer;
use Middag\Framework\Database\Contract\ConnectionAdapterInterface;
use Middag\Moodle\Privacy\Contract\PrivacyRepositoryInterface;

final readonly class note_repository implements PrivacyRepositoryInterface
{
    private const string TABLE = 'note';

    public function __construct(
        private ConnectionAdapterInterface $connection,
    ) {}

    public function addContextsForUserid(int $userid, contextlist $contextlist): void
    {
        if ($this->connection->findAll(self::TABLE, ['userid' => $userid]) !== []) {
            $contextlist->add_system_context();
        }
    }

    public function exportUserData(approved_contextlist $contextlist): void
    {
        if (!self::hasSystemContext($contextlist->get_contexts())) {
            return;
        }

        $notes = array_map(
            static fn (array $row): object => (object) [
                'title' => $row['title'],
                'status' => $row['status'],
                'timecreated' => transform::datetime((int) $row['timecreated']),
            ],
            $this->connection->findAll(self::TABLE, ['userid' => (int) $contextlist->get_user()->id]),
        );

        if ($notes !== []) {
            writer::with_context(context_system::instance())->export_data(
                [get_string('privacy:path:notes', 'local_acmenotes')],
                (object) ['notes' => $notes],
            );
        }
    }

    public function deleteDataForAllUsersInContext(context $context): void
    {
        if ($context->contextlevel == CONTEXT_SYSTEM) {
            $this->connection->execute('DELETE FROM ' . $this->connection->dialect()->table(self::TABLE));
        }
    }

    public function deleteDataForUser(approved_contextlist $contextlist): void
    {
        if (self::hasSystemContext($contextlist->get_contexts())) {
            $this->connection->delete(self::TABLE, ['userid' => (int) $contextlist->get_user()->id]);
        }
    }

    public function addUsersInContext(userlist $userlist): void
    {
        if ($userlist->get_context()->contextlevel != CONTEXT_SYSTEM) {
            return;
        }

        $rows = $this->connection->fetchAll('SELECT DISTINCT userid FROM ' . $this->connection->dialect()->table(self::TABLE));
        $userlist->add_users(array_map(static fn (array $row): int => (int) $row['userid'], $rows));
    }

    public function deleteDataForUsers(approved_userlist $userlist): void
    {
        if ($userlist->get_context()->contextlevel != CONTEXT_SYSTEM) {
            return;
        }

        foreach ($userlist->get_userids() as $userid) {
            $this->connection->delete(self::TABLE, ['userid' => (int) $userid]);
        }
    }

    /** @param array<\context> $contexts */
    private static function hasSystemContext(array $contexts): bool
    {
        foreach ($contexts as $context) {
            if ($context->contextlevel == CONTEXT_SYSTEM) {
                return true;
            }
        }

        return false;
    }
}
```

The notes live at system context, so every method answers for the system context only. Each operation must be idempotent: an administrator repeats a failed request, and it must finish.

## 2. Bind it in the composition root

The delegate reads the repository through `Kernel::get()`, so it is a public service. In `Bootstrap::definitions()`, before `KernelPasses::register()`:

```php
use local_acmenotes\privacy\note_repository;
use Middag\Framework\Kernel\Container\HostVisibilityPass;
use Middag\Moodle\Privacy\Contract\PrivacyRepositoryInterface;

$builder->register(PrivacyRepositoryInterface::class, note_repository::class)
    ->setAutowired(true)
    ->addTag(HostVisibilityPass::HOST_ENTRY_TAG);
```

Moodle loads the classes of `classes/privacy/` itself: add `'privacy'` to the exclusions of `ServiceDiscovery::register()`.

## 3. Write the provider

Create `classes/privacy/provider.php`:

```php
<?php

declare(strict_types=1);

namespace local_acmenotes\privacy;

use context;
use core_privacy\local\metadata\collection;
use core_privacy\local\request\approved_contextlist;
use core_privacy\local\request\approved_userlist;
use core_privacy\local\request\contextlist;
use core_privacy\local\request\core_userlist_provider;
use core_privacy\local\request\userlist;
use local_acmenotes\app\Kernel;
use Middag\Moodle\Privacy\PrivacyProvider;

// Moodle's privacy manager loads this class without lib.php.
require_once __DIR__ . '/../../vendor/autoload.php';

final class provider implements \core_privacy\local\metadata\provider, core_userlist_provider, \core_privacy\local\request\plugin\provider
{
    public const array TABLES = [
        'local_acmenotes_note' => [
            'fields' => [
                'userid' => 'privacy:metadata:note:userid',
                'title' => 'privacy:metadata:note:title',
                'timecreated' => 'privacy:metadata:note:timecreated',
            ],
            'summary' => 'privacy:metadata:note',
        ],
    ];

    public static function get_metadata(collection $collection): collection
    {
        return PrivacyProvider::metadata($collection, self::TABLES);
    }

    public static function get_contexts_for_userid(int $userid): contextlist
    {
        return PrivacyProvider::get_contexts_for_userid(Kernel::class, $userid);
    }

    public static function export_user_data(approved_contextlist $contextlist): void
    {
        PrivacyProvider::export_user_data(Kernel::class, $contextlist);
    }

    public static function delete_data_for_all_users_in_context(context $context): void
    {
        PrivacyProvider::delete_data_for_all_users_in_context(Kernel::class, $context);
    }

    public static function delete_data_for_user(approved_contextlist $contextlist): void
    {
        PrivacyProvider::delete_data_for_user(Kernel::class, $contextlist);
    }

    public static function get_users_in_context(userlist $userlist): void
    {
        PrivacyProvider::get_users_in_context(Kernel::class, $userlist);
    }

    public static function delete_data_for_users(approved_userlist $userlist): void
    {
        PrivacyProvider::delete_data_for_users(Kernel::class, $userlist);
    }
}
```

- `get_metadata()` runs no repository: Moodle asks for metadata on pages that build no container. `PrivacyProvider::metadata()` adds each table with its fields and summary, which are string identifiers. For data that leaves the site, call Moodle's `$collection->add_external_location_link()` on the result.
- The table names in the metadata are the Moodle names, as in `install.xml`.

Add the strings:

```php
$string['privacy:metadata:note'] = 'The notes a user writes.';
$string['privacy:metadata:note:userid'] = 'The id of the user who wrote the note.';
$string['privacy:metadata:note:title'] = 'The title of the note.';
$string['privacy:metadata:note:timecreated'] = 'The time the note was written.';
$string['privacy:path:notes'] = 'Notes';
```

## 4. Cover the queue's failure table

A plugin with a queue keeps failed messages in its failure table, and each row keeps the user the message was sent for in its headers ([Run scheduled and queued work](/framework/how-to/moodle/tasks-and-queue)). Declare the table in `TABLES`, with its `body`, `headers`, `transport` and `timecreated` fields, and answer for its rows. The boilerplate's [`classes/privacy/failed_message_repository.php`](https://github.com/middag-io/moodle-local_middagboilerplate/blob/main/classes/privacy/failed_message_repository.php) finds a row's user from the user stamp in the headers without decoding the message.

There is one repository binding. To answer for a second store, implement `Privacy\Contract\PrivacyProviderInterface`, which has the same six methods, and tag its definition with `PrivacyProvider::PROVIDER_TAG` (`privacy.provider`). The delegate calls the repository first, then each tagged provider in order.

## 5. Check it

Purge the caches, then open **Site administration > Users > Privacy and policies > Plugin privacy registry**: Acme Notes lists the table and its fields. Then create a data export request for a user who wrote a note in **Data requests**, approve it, and let cron process it. The export holds a `Notes` folder with the user's notes.

## What can go wrong

- **The privacy manager reports the component as failed.** The repository or a provider threw. The delegate logs the operation and the provider through the plugin's error logger, without personal data, and rethrows the exception unchanged; the remaining providers do not run. Fix the cause and repeat the request.
- **`The service "Middag\Moodle\Privacy\Contract\PrivacyRepositoryInterface" is not a public service of ...`.** The binding has no `middag.host_entry` tag, or there is no binding. Bind it as in step 2.
- **`The kernel of local_acmenotes\app\Kernel failed to boot`.** The privacy request needs the kernel; a boot failure fails the request instead of returning an empty answer, so a deletion is never skipped silently.
- **`The service "..." is tagged "privacy.provider" but is not a ...PrivacyProviderInterface`.** A tagged service does not implement the interface.

## Reference

- [Reference — Moodle Adapter](/framework/reference/adapters/moodle/#public-surface): `Privacy\PrivacyProvider` and the `Privacy\Contract` interfaces.
- [Store data in your plugin's tables](/framework/how-to/moodle/persistence): the connection the repository uses.
