---
title: 'wordpress adapter — Persistence'
---

# Store data in your plugin's own tables

**Goal:** declare a custom table for your plugin, let the adapter create and upgrade it, and read and write it through the framework's connection, repositories and models, with `$wpdb` underneath.

**Prerequisites:**

- A plugin with a kernel ([Getting started](../../tutorials/wordpress/getting-started)). This guide calls it **Acme Notes**, table prefix `acme_notes_`, kernel `Acme\Notes\Core\Kernel`.
- MySQL or MariaDB with InnoDB tables, the WordPress default.

Your code depends on the framework's `ConnectionAdapterInterface`. The adapter binds it to `WpdbConnectionAdapter` in the plugin's container, so you write no database binding. To read WordPress posts and users instead of a table of your own, see [Repositories](./repositories).

## 1. Declare the table

Describe the table with the framework's schema attributes on a class of its own:

```php
<?php

declare(strict_types=1);

namespace Acme\Notes\Domain\Note;

use Middag\Framework\Database\Attribute\Column;
use Middag\Framework\Database\Attribute\Index;
use Middag\Framework\Database\Attribute\Key;
use Middag\Framework\Database\Attribute\Table;

#[Table('note')]
#[Column('id', 'bigint', notnull: true, sequence: true)]
#[Column('user_id', 'bigint', notnull: true)]
#[Column('title', 'char', length: 190, notnull: true)]
#[Column('status', 'char', length: 20, notnull: true, default: 'open')]
#[Column('created_at', 'datetime', notnull: true)]
#[Key('primary', ['id'], 'primary')]
#[Index('note_user', ['user_id'])]
final class NoteSchema {}
```

List the class in the kernel and give the plugin a schema version:

```php
protected static function plugin(): WpPluginOptions
{
    return new WpPluginOptions(
        pluginFile: \dirname(__DIR__, 2) . '/acme-notes.php',
        componentName: 'acme-notes',
        tablePrefix: 'acme_notes_',
        schemaVersion: 1,
    );
}

protected static function schemaClasses(): array
{
    return [NoteSchema::class];
}
```

The logical name `note` becomes the physical table `$wpdb->prefix . 'acme_notes_' . 'note'`: `wp_acme_notes_note`, or `wp_2_acme_notes_note` on the second site of a network.

## 2. Let the adapter create and upgrade it

You write no `dbDelta()` call and no activation code for the schema. `WpSchemaUpgrader` brings the tables to `schemaVersion` in two places, both without the container:

- **on activation**, on every site the plugin is activated on;
- **at boot**, before any hook is added, which covers an update that was not reactivated and a site of a network the activation never visited.

It renders each table in the form `dbDelta()` parses, takes a lock so two requests never run it at once, and stores the version in the option `acme_notes_schema_version` last, so a failed run is retried on the next request.

To change the schema, edit the attributes and raise `schemaVersion`. The upgrade is additive: a new table, column or index is applied. Before anything is applied, every existing table is compared with its declaration: a change of an existing column's type or default throws `MiddagPersistenceException` naming the column, even when nothing is added beside it, and the stored version stays where it was, so the next request fails the same way. Deactivation keeps the tables, and so does uninstall: remove them in `onUninstall()` if the plugin keeps no data ([Lifecycle](../../reference/adapters/wordpress/configuration#lifecycle)).

A type or default change of an existing column is your own step. Override the kernel's `beforeSchemaUpgrade()`: it runs inside the upgrade's lock when the stored version is behind, before the adapter compares the tables; on a first install it runs only over tables that already exist, with `$fromVersion` 0. The lock passes to another request after 120 seconds, so the step must fit in that time. Write the `ALTER` for each version you raise:

```php
use Middag\WordPress\Database\WpdbConnectionAdapter;

protected static function beforeSchemaUpgrade(int $fromVersion, int $toVersion, WpdbConnectionAdapter $connection): void
{
    if ($fromVersion < 3) {
        // Version 3 declares `title` as VARCHAR(255).
        $connection->execute(sprintf(
            "ALTER TABLE `%s` MODIFY `title` VARCHAR(255) NOT NULL DEFAULT ''",
            $connection->dialect()->table('note'),
        ));
    }
}
```

When the step throws, the version stays and the next request runs it again with the same `$fromVersion`, so keep each branch idempotent. A default is compared by value for the column's type, so `0` and `0.00` on a `DECIMAL` are not a change. A change of `NULL` or `NOT NULL` alone is neither refused nor applied: write it in the same step.

## 3. Read and write rows

Inject the connection. The record helpers (`insert()`, `update()`, `delete()`, `find()`, `findAll()`) take the logical name and prefix it themselves; raw SQL takes the physical one, from `dialect()->table()`. Never hand a physical name back to a helper or a query builder: it is prefixed again.

```php
<?php

declare(strict_types=1);

namespace Acme\Notes\WordPress\Persistence;

use Middag\Framework\Database\Contract\ConnectionAdapterInterface;

final readonly class NoteStore
{
    private const string TABLE = 'note';

    public function __construct(
        private ConnectionAdapterInterface $connection,
    ) {}

    public function add(int $userId, string $title): int
    {
        return $this->connection->insert(self::TABLE, [
            'user_id' => $userId,
            'title' => $title,
            'created_at' => gmdate('Y-m-d H:i:s'),
        ]);
    }

    /** @return list<array<string, mixed>> */
    public function openFor(int $userId): array
    {
        return $this->connection->fetchAll(
            "SELECT id, title FROM {$this->table()} WHERE user_id = :user AND status = :status ORDER BY id",
            ['user' => $userId, 'status' => 'open'],
        );
    }

    public function moveAll(int $fromUser, int $toUser): int
    {
        return $this->connection->transaction(
            fn (ConnectionAdapterInterface $tx): int => $tx->execute(
                "UPDATE {$this->table()} SET user_id = :to WHERE user_id = :from",
                ['to' => $toUser, 'from' => $fromUser],
            ),
        );
    }

    /** The physical name, for raw SQL only. */
    private function table(): string
    {
        return $this->connection->dialect()->table(self::TABLE);
    }
}
```

| Method | Behaviour |
| --- | --- |
| `insert($table, $record)` | inserts a row; returns the new auto-increment id |
| `update($table, $record)` | updates the row keyed on the record's `id` element |
| `delete($table, $conditions)` | deletes with column `=` value conditions |
| `find($table, $conditions)`, `findAll($table, $conditions)` | `SELECT *` with column `=` value conditions |
| `fetch($sql, $params)`, `fetchAll($sql, $params)` | one row or all rows, as associative arrays |
| `execute($sql, $params)` | any statement; returns the affected row count |
| `transaction($work)` | runs `$work` in a transaction; rolls back and rethrows when it throws |

Parameters are bound by the adapter itself, not by `$wpdb->prepare()`: each `?` or `:name` placeholder is replaced by an SQL literal it writes. A string is quoted and escaped with the connection charset (`$wpdb->_real_escape()`), an int, a float, a bool (`1`/`0`) and `null` (`NULL`) are written bare, and any other type is refused. Use named placeholders (`:user`) or positional `?`, never both in one statement. A failed statement throws `WordPressDatabaseException`. Only values are bound: never build a table or column name from request data. The framework's `TransactionManagerInterface` is bound too, for services that only open transactions.

## 4. Write a repository

For entities, extend the framework's `AbstractRepository` and give it a mapper:

```php
<?php

declare(strict_types=1);

namespace Acme\Notes\WordPress\Repository;

use Acme\Notes\Domain\Note\Note;
use Acme\Notes\WordPress\Persistence\NoteMapper;
use Middag\Framework\Database\Contract\ConnectionAdapterInterface;
use Middag\Framework\Persistence\Contract\MapperInterface;
use Middag\Framework\Persistence\Repository\AbstractRepository;

final class NoteRepository extends AbstractRepository
{
    public function __construct(
        ConnectionAdapterInterface $connection,
        private readonly NoteMapper $noteMapper,
    ) {
        parent::__construct($connection);
    }

    /** @return list<Note> */
    public function openFor(int $userId): array
    {
        $rows = $this->query()
            ->where('user_id', $userId)
            ->where('status', 'open')
            ->orderByDesc('id')
            ->get();

        return array_map(static fn (array $row): Note => Note::fromArray($row), $rows);
    }

    /** The logical name: the query builder writes the physical one. */
    protected function table(): string
    {
        return 'note';
    }

    protected function mapper(): MapperInterface
    {
        return $this->noteMapper;
    }
}
```

The base gives `find()`, `findAll()`, `save()` and `delete()`, and `query()` returns the framework's query builder on the table. The [boilerplate](https://github.com/middag-io/wp-plugin-middag-boilerplate) has a complete entity, mapper and repository on this shape.

## 5. Use models, if you want them

Every model of the plugin extends the plugin's Model base, the class `modelBase()` names. The kernel binds that base's Model slot to the plugin's connection at boot, so a model needs no connection call, and two plugins' models never share a connection:

```php
<?php

declare(strict_types=1);

namespace Acme\Notes\Domain\Note;

use Acme\Notes\Core\NotesModel;

final class NoteRecord extends NotesModel
{
    protected string $table = 'note';

    protected array $fillable = ['user_id', 'title', 'status', 'created_at'];
}
```

```php
$note = NoteRecord::create(['user_id' => 9, 'title' => 'Call the bank', 'status' => 'open', 'created_at' => gmdate('Y-m-d H:i:s')]);
$first = NoteRecord::where('user_id', 9)->first();
```

The model's `$table` is the logical name; the query builder resolves the physical one. See [Active Record (Eloquent Compatibility)](../../reference/active-record-eloquent-compatibility) for the model API.

## 6. Test the schema

`Database\Schema\Conformance\PluginSchemaConformanceTestCase` is a PHPUnit test case for a real WordPress database. Extend it with `schemaClasses()`, `pluginPrefix()` and `domainColumns()` (each logical table with the columns your code reads or writes). It checks that every table your code uses is declared with every column, that an install creates them, and that a second `dbDelta()` run finds nothing to change.

## What the connection supports

`$connection->supports(Capability::...)` tells portable code what the connection can do:

| `Capability` | On `$wpdb` |
| --- | --- |
| `Transactions` | yes (meaningful on InnoDB only) |
| `Upsert` | yes, `INSERT ... ON DUPLICATE KEY UPDATE` |
| `RowLock` | yes, `SELECT ... FOR UPDATE` |
| `JsonWhere` | yes |
| `Streaming`, `Returning`, `SchemaDiff` | no |
| `UpdateLimit` | yes, `UPDATE ... LIMIT n`: the query builder's `update()` honours `limit()` |

## What can go wrong

- **The table is not created.** `schemaVersion` is `0`, or the class is not in `schemaClasses()`. Raise the version and reload: the boot applies it.
- **`MiddagPersistenceException` about a changed type or default.** The upgrade never alters an existing column, and the plugin fails to boot until the declaration and the table agree. Apply the change in the kernel's `beforeSchemaUpgrade()` ([step 2](#_2-let-the-adapter-create-and-upgrade-it)), revert the attribute, or add a new column instead.
- **`update() ... requires an "id" element`.** `update()` keys on a column named `id`. WordPress core tables use `ID`: write to them through the WordPress APIs or the [repositories](./repositories).
- **A `LIKE` query matches too much.** A `%` or `_` in the user's term is a wildcard. Escape the term with `$wpdb->esc_like()` and pass the pattern as a parameter (`'%' . $wpdb->esc_like($term) . '%'`).
- **A table name is refused.** A logical name is a bare identifier, and the physical name is at most 64 characters.
- **`Table '...wp_acme_notes_wp_acme_notes_note' doesn't exist`.** A physical name from `dialect()->table()` went back to a record helper, a query builder or a repository's `table()`, which prefixed it again. Give those the logical name (`'note'`); use `dialect()->table()` only inside raw SQL.

## Reference

- [Database ($wpdb)](../../reference/adapters/wordpress/#database-wpdb): table names, the schema chain and the capabilities.
- [Database Schema & Migrations](../../reference/database-schema-and-migrations): the framework's schema attributes and contracts.
- [Adapter Port Catalog](../../reference/bridge-contracts): every port and its WordPress implementation.
