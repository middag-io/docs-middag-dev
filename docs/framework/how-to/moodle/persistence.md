---
title: 'moodle adapter — Persistence'
---

# Store data in your plugin's tables

**Goal:** declare a table for your plugin in `db/install.xml`, change it in `db/upgrade.php`, describe it with typed `#[Table]` classes kept equal to the XML by a test, and read and write it through the framework's connection, repositories and models, with Moodle's `$DB` underneath.

**Prerequisites:**

- A plugin with a kernel and a composition root ([Getting started](/framework/tutorials/moodle/getting-started)). This guide calls it **Acme Notes**, component `local_acmenotes`.
- PostgreSQL, MySQL or MariaDB, as your Moodle version supports them.

Moodle owns the schema: tables are created from `db/install.xml` on install and changed by `db/upgrade.php`, never by the adapter. Your code depends on the framework's `ConnectionAdapterInterface`, which `MoodleBootstrap` binds to the adapter's connection over `$DB` in the plugin's container, so you write no database binding.

| Where | Name of the table |
| --- | --- |
| `db/install.xml`, `db/upgrade.php`, `#[Table]` | the Moodle name, which starts with the component: `local_acmenotes_note` |
| the connection, repositories, models | the logical name, without the component: `note` |

## 1. Declare the table in `db/install.xml`

Edit `db/install.xml` with Moodle's XMLDB editor (**Site administration > Development > XMLDB editor**), as for any Moodle plugin:

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<XMLDB PATH="local/acmenotes/db" VERSION="2026121500" COMMENT="XMLDB file for local/acmenotes"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:noNamespaceSchemaLocation="../../../lib/xmldb/xmldb.xsd">
    <TABLES>
        <TABLE NAME="local_acmenotes_note" COMMENT="Notes of Acme Notes">
            <FIELDS>
                <FIELD NAME="id" TYPE="int" LENGTH="10" NOTNULL="true" SEQUENCE="true" />
                <FIELD NAME="userid" TYPE="int" LENGTH="10" NOTNULL="true" SEQUENCE="false" COMMENT="Author" />
                <FIELD NAME="title" TYPE="char" LENGTH="190" NOTNULL="true" SEQUENCE="false" COMMENT="Title" />
                <FIELD NAME="status" TYPE="char" LENGTH="20" NOTNULL="true" DEFAULT="open" SEQUENCE="false" COMMENT="open or done" />
                <FIELD NAME="timecreated" TYPE="int" LENGTH="10" NOTNULL="true" DEFAULT="0" SEQUENCE="false" COMMENT="Creation time" />
            </FIELDS>
            <KEYS>
                <KEY NAME="primary" TYPE="primary" FIELDS="id" />
            </KEYS>
            <INDEXES>
                <INDEX NAME="userid" UNIQUE="false" FIELDS="userid" />
            </INDEXES>
        </TABLE>
    </TABLES>
</XMLDB>
```

Moodle creates the table when it installs the plugin. Moodle requires a plugin's tables to start with its component (an activity module's with the module name), and the adapter follows the same rule.

## 2. Change it in `db/upgrade.php`

A site that already has the plugin never reads `install.xml` again. Change the XML, then add an upgrade step and raise `$plugin->version` to the step's version:

```php
<?php

defined('MOODLE_INTERNAL') || die();

function xmldb_local_acmenotes_upgrade(int $oldversion): bool
{
    global $DB;

    $dbman = $DB->get_manager();

    if ($oldversion < 2026122000) {
        $table = new xmldb_table('local_acmenotes_note');
        $field = new xmldb_field('pinned', XMLDB_TYPE_INTEGER, '1', null, XMLDB_NOTNULL, null, '0', 'status');

        if (!$dbman->field_exists($table, $field)) {
            $dbman->add_field($table, $field);
        }

        upgrade_plugin_savepoint(true, 2026122000, 'local', 'acmenotes');
    }

    return true;
}
```

Keep `db/*.php` files free of the kernel: Moodle includes them on install, on upgrade and on admin pages, where the plugin's container must not be built.

## 3. Describe the table with `#[Table]`

A class with the framework's schema attributes describes the same table for typed use in code. It changes nothing in the database:

```php
<?php

declare(strict_types=1);

namespace local_acmenotes\schema;

use Middag\Framework\Database\Attribute\Column;
use Middag\Framework\Database\Attribute\Index;
use Middag\Framework\Database\Attribute\Key;
use Middag\Framework\Database\Attribute\Table;

#[Table('local_acmenotes_note', comment: 'Notes of Acme Notes')]
#[Column('id', 'int', length: 10, notnull: true, sequence: true)]
#[Column('userid', 'int', length: 10, notnull: true, comment: 'Author')]
#[Column('title', 'char', length: 190, notnull: true, comment: 'Title')]
#[Column('status', 'char', length: 20, notnull: true, default: 'open', comment: 'open or done')]
#[Column('timecreated', 'int', length: 10, notnull: true, default: '0', comment: 'Creation time')]
#[Key('primary', ['id'], name: 'primary')]
#[Index('userid', ['userid'])]
final class Note {}
```

- The `#[Table]` name is the Moodle name, as in `install.xml`. The types are the XMLDB ones: `int`, `char`, `text`, `float`, `number` and `binary`.
- Keep the schema classes out of discovery: add `'schema'` to the exclusions of `ServiceDiscovery::register()` in the composition root.
- Keep the two equal with a test. The boilerplate's [`tests/schema_install_xml_test.php`](https://github.com/middag-io/moodle-local_middagboilerplate/blob/main/tests/schema_install_xml_test.php) reads every class under `classes/schema/` with the framework's `SchemaAttributeReader`, loads `install.xml` with Moodle's `xmldb_file`, and compares each column (type, length, decimals, not-null, sequence, default, comment), key and index. Copy it and change the namespace.

## 4. Read and write rows

Inject the connection. The record helpers (`insert()`, `update()`, `delete()`, `find()`, `findAll()`) take the logical name and add the component themselves. Raw SQL takes the braced Moodle name from `dialect()->table()`, `{local_acmenotes_note}`, and Moodle adds the site prefix when it runs.

```php
<?php

declare(strict_types=1);

namespace local_acmenotes\domain;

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
            'userid' => $userId,
            'title' => $title,
            'timecreated' => time(),
        ]);
    }

    /** @return list<array<string, mixed>> */
    public function openFor(int $userId): array
    {
        return $this->connection->fetchAll(
            "SELECT id, title FROM {$this->table()} WHERE userid = :user AND status = :status ORDER BY id",
            ['user' => $userId, 'status' => 'open'],
        );
    }

    public function moveAll(int $fromUser, int $toUser): int
    {
        return $this->connection->transaction(
            fn (ConnectionAdapterInterface $tx): int => $tx->execute(
                "UPDATE {$this->table()} SET userid = :to WHERE userid = :from",
                ['to' => $toUser, 'from' => $fromUser],
            ),
        );
    }

    /** The braced Moodle name, for raw SQL only. */
    private function table(): string
    {
        return $this->connection->dialect()->table(self::TABLE);
    }
}
```

| Method | Behaviour |
| --- | --- |
| `insert($table, $record)` | inserts a row; returns the new id |
| `update($table, $record)` | updates the row keyed on the record's `id` element |
| `delete($table, $conditions)` | deletes with column `=` value conditions; refuses empty conditions |
| `find($table, $conditions)`, `findAll($table, $conditions)` | rows with column `=` value conditions, as associative arrays |
| `fetch($sql, $params)`, `fetchAll($sql, $params)` | one row or all rows of raw SQL, as associative arrays |
| `execute($sql, $params)` | any statement; returns the affected rows of an `INSERT`, `UPDATE`, `DELETE` or `WITH`, and 0 for anything else |
| `transaction($work)` | runs `$work` in a Moodle delegated transaction; rolls back and rethrows when it throws |

- Parameters go to Moodle's DML: `:name` placeholders or `?`, never both in one statement. Only values are bound: never build a table or column name from request data.
- A failed `execute()` throws `MiddagPersistenceException`, with Moodle's exception as `previous`. The record helpers and the reads let Moodle's own `dml_exception` through.
- Moodle has no savepoints. A transaction opened inside another is the same transaction: when the inner one fails, the outer one cannot commit. Treat an inner failure as fatal and do not catch it to go on.
- `dialect()->table()` names only the plugin's own tables (`user` is `{local_acmenotes_user}`). For a core table, write `{user}` in the SQL yourself.

## 5. Write a repository

For entities, extend the framework's `AbstractRepository` and give it a mapper:

```php
<?php

declare(strict_types=1);

namespace local_acmenotes\persistence;

use local_acmenotes\domain\Note;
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
            ->where('userid', $userId)
            ->where('status', 'open')
            ->orderByDesc('id')
            ->get();

        return array_map(fn (array $row): Note => $this->noteMapper->dbToDomain($row, []), $rows);
    }

    /** The logical name: the query builder writes the Moodle one. */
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

The base gives `find()`, `findAll()`, `save()` and `delete()`, and `query()` returns the framework's query builder on the table. The mapper implements `dbToDomain()` and `domainToDb()` between rows and your entity.

## 6. Use models, if you want them

Every model of the plugin extends the plugin's Model base, the class the kernel's `modelBase()` names. The kernel binds that base's Model slot to the plugin's connection at boot, so a model needs no connection call, and two plugins' models never share one:

```php
<?php

declare(strict_types=1);

namespace local_acmenotes\domain;

use local_acmenotes\app\PluginModel;

final class NoteRecord extends PluginModel
{
    protected string $table = 'note';

    protected array $fillable = ['userid', 'title', 'status', 'timecreated'];
}
```

```php
$note = NoteRecord::create(['userid' => 9, 'title' => 'Call the bank', 'status' => 'open', 'timecreated' => time()]);
$first = NoteRecord::where('userid', 9)->first();
```

The model's `$table` is the logical name. Models are data: keep their folder out of discovery. See [Active Record (Eloquent Compatibility)](/framework/reference/active-record-eloquent-compatibility) for the model API.

## What can go wrong

- **`Invalid table name "local_acmenotes_note": it already starts with the plugin's table prefix`.** The Moodle name went to the connection, a repository or a model. Give them the logical name, `note`.
- **`Invalid table name "...": the physical name "..." has ... characters, above the 53 Moodle allows`.** Shorten the logical name: the component counts toward Moodle's limit.
- **The table does not exist.** The plugin was installed before the table was in `install.xml`. Add an upgrade step that creates it (`$dbman->install_one_table_from_xmldb_file(__DIR__ . '/install.xml', 'local_acmenotes_note')`) and raise the version.
- **The schema test reports a difference.** `install.xml` and the `#[Table]` class disagree. Change the class, or change the XML in the XMLDB editor and add the upgrade step.
- **`update()` throws Moodle's `coding_exception`.** The record has no `id` element: Moodle's `update_record()` keys on `id`.
- **`execute()` returns 0 for a statement that changed rows.** It counts only `INSERT`, `UPDATE`, `DELETE` and `WITH`. On MySQL and MariaDB it counts changed rows, so an `UPDATE` that writes the values a row already holds counts 0.
- **`Tried to commit transaction after lower level rollback`.** A nested transaction failed and the code caught it. Let the failure reach the outermost boundary.

## Reference

- [Adapter Port Catalog](/framework/reference/bridge-contracts): the connection and the transaction mapping on Moodle.
- [Database Schema & Migrations](/framework/reference/database-schema-and-migrations): the framework's schema attributes and contracts.
- [Reference — Moodle Adapter](/framework/reference/adapters/moodle/#public-surface): `Database\Schema\XmldbSchemaAdapter`, `Persistence\UpgradeHelper` and the other persistence types.
