---
title: 'Moodle Adapter — Static Generation: Definitions, Naming & Exclusions'
---

# Static Generation: Definitions, Naming & Exclusions

Reference for how the static files a Moodle plugin needs (`db/access.php`, `db/caches.php`, `db/services.php`, `db/messages.php`, `db/hooks.php`, `db/events.php` and the generated event classes, `db/tasks.php`) are produced from typed definitions. Verified against `middag-php-moodle` `v2.0.0-rc.23` on 2026-12-15. The adapter ships the typed definitions and no generator.

## Who does what

| Piece                                                                 | Where                                     |
| --------------------------------------------------------------------- | ----------------------------------------- |
| Typed definition classes (`@api`, `final readonly`)                   | This adapter, `src/Definition/`           |
| Declaring definitions                                                 | The consumer's extensions (modules)       |
| Collecting, rendering and writing the files                           | The consumer plugin, by hand or with its own tooling |

Every definition implements `Definition\Contract\DefinitionInterface`:

| Method                                   | Purpose                                                                       |
| ---------------------------------------- | ----------------------------------------------------------------------------- |
| `toMoodleArray(string $pluginName)`      | The entry exactly as Moodle expects it in the generated file                  |
| `isCompatible(string $moodleVersion)`    | Applies the definition's `minMoodle` / `maxMoodle` range                      |
| `getName()`                              | The key the entry is written under                                            |

## Definition classes

| Definition             | Target                                         | Declared by the extension through | Main fields                                                                                                                   |
| ---------------------- | ---------------------------------------------- | --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `CacheDefinition`      | `db/caches.php`                                | `getCacheDefinitions()`           | `name`, `mode` (`CacheMode`, default application), `simpleKeys`, `simpleData`                                                 |
| `CapabilityDefinition` | `db/access.php`                                | `getCapabilities()`               | `name`, `archetypes`, `type` (`CapabilityType`), `context` (`ContextLevel`), `risk` (`CapabilityRisk`), `cloneFrom`           |
| `ServiceDefinition`    | `db/services.php` (`$functions`)               | `getServiceDefinitions()`         | `name`, `classname`, `type` (`read`/`write`), `method`, `description`, `ajax`, `services`, `capabilities`                       |
| `WebServiceDefinition` | `db/services.php` (`$services`)                | `getWebServiceDefinitions()`      | `name`, `shortname`, `functions`, `enabled`, `restrictedUsers`                                                                |
| `MessageDefinition`    | `db/messages.php`                              | `getMessageDefinitions()`         | `name`, `popup`, `email` (`MessagePermission`)                                                                                 |
| `HookDefinition`       | `db/hooks.php`                                 | `getHookDefinitions()`            | `hookClass`, `callback`, `priority`; `minMoodle` defaults to `'4.3'`                                                          |
| `EventDefinition`      | `db/events.php` and `classes/event/*`          | `getEventDefinitions()`           | `name`, `crud`, `edulevel` (`EventEdulevel`), `objecttable`, `description`                                                    |
| `FileAreaDefinition`   | Not generated; read at request time            | `getFileAreaDefinitions()`        | `name`, `contextLevel`, `handler`, `supportsPreview`, `description`; see [File Areas](./file-areas-pluginfile-routing)       |
| `CheckDefinition`      | Not generated; collected at runtime for `lib.php` callbacks | (consumer-defined)      | `name`, `classname`, `type` (`CheckType`)                                                                                     |
| `LangDefinition`       | A managed block inside `lang/<locale>/<plugin>.php` | Passed explicitly by the consumer's tooling (catalogs, not extensions) | `key`, `strings` (locale ⇒ string, `en` required)                                       |

Every definition also carries `minMoodle` / `maxMoodle`.

### Tasks

A recurring command is declared with the framework's `#[RecurringCommand]` on the command. The plugin writes `db/tasks.php` by hand: it calls `Bus\ScheduledTaskProjection::row()` once per `Bus\AbstractRecurringCommandTask` subclass and boots nothing. Moodle's cron has five clock fields, one time zone and one schedule per task class, so an `every:` interval is converted to cron fields only when the clock can express it exactly (a number of minutes that divides an hour, a number of hours that divides a day, one day or one week) and refused otherwise; `timezone`, `jitter`, `transports`, start and end dates, a seconds field and macros such as `@daily` are refused. Both checks run when the container compiles and when the row is built.

## Naming

Capabilities and file areas share one convention, implemented by `getQualifiedName()`:

| Extension      | Capability                                                         | File area                                        |
| -------------- | ------------------------------------------------------------------ | ------------------------------------------------ |
| `core` or none | `{plugin}:{name}` (for example `local/example:manage`)             | `{name}` (for example `attachments`)             |
| Any other      | `{plugin}:{extension}_{name}` (for example `local/example:ecommerce_manage`) | `{extension}_{name}` (for example `customdocs_templates`) |

Here `{plugin}` is the frankenstyle name with `_` replaced by `/`. External functions are named `{plugin_name}_{name}` (`ServiceDefinition::getQualifiedName()`). Generated event classes are `\{plugin_name}\event\{extension}_{name}`, with no extension prefix for `core` (`EventDefinition::getEventClassname()`); see [Event Observation](./event-observation-detail).

## Rendering

Each definition renders its own entry with `toMoodleArray()`, and `isCompatible()` drops it on a Moodle version outside its range. The adapter has no console command and no file writer: a plugin keeps its `db/*.php` files in its repository, written by hand or rendered by its own tooling from these definitions. Sort entries by name so diffs stay predictable.

## Outside the pipeline

| Path                                       | How it is maintained                                                                                                                       |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `db/install.xml`                           | By hand (XMLDB)                                                                                                                            |
| `db/upgrade*.php`, `db/install.php`        | By hand, delegating to the adapter (`Persistence\UpgradeHelper`, `Database\Schema\XmldbSchemaAdapter`) |
| `lang/`                                    | By hand, except the managed block rendered from `LangDefinition` catalogs; hand-written strings outside the block are preserved            |
| Admin settings                             | Not generated: the same typed-definition pattern, resolved at runtime by `SettingsResolver`; see [Settings & Config Keys](./settings-and-config-keys) |
| File-area routing                          | Not generated: resolved at request time; see [File Areas](./file-areas-pluginfile-routing)                                                  |

## Enforcement state

| Clause                                                         | State                                                                 |
| -------------------------------------------------------------- | --------------------------------------------------------------------- |
| One typed definition per static kind                           | **coded** — the `Definition/` classes; review decides new kinds       |
| Capability and file-area naming                                | **coded** — `getQualifiedName()` on the definitions                   |

Not in the table: the static files live in the consumer plugin, so whether they are edited by hand is consumer code this package cannot check (MDL-001); keeping settings and file-area routing out of the static files is a review judgment.

---

Decision record: MDL-016 in [`middag-php-moodle/docs/decisions`](https://github.com/middag-io/middag-php-moodle/tree/main/docs/decisions).
