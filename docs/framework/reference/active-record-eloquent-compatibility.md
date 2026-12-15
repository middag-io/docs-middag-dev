---
title: 'framework — Active Record ↔ Eloquent Compatibility'
---

# Active Record ↔ Eloquent Compatibility

`middag-io/framework` does not depend on Eloquent. It ships its own host-agnostic, Eloquent-inspired Active-Record layer built on `ConnectionAdapterInterface`, plus a Data-Mapper path for a clean domain. The two paths coexist by design — see [Architecture](../explanation/architecture) for how persistence fits into the wider ecosystem.

## The three pieces

- **`Persistence/Model.php`** — the Active Record base: `find`/`all`/`where`/`save`/`delete`/casts/`fillable`, creators, opt-in timestamps, `fresh`/`refresh`/`replicate`, local scopes, relationships with eager loading. `save()` is **not final** — persistence itself lives in `performInsert()`/`performUpdate()`, which are seams — so `middag-io/core` can subclass `Model` and wrap those seams with audit, revisioning or events, without this OSS layer ever knowing about it.
- **`Persistence/Query/QueryBuilder.php`** — an **immutable** query builder: every fluent method returns a new copy rather than mutating in place. It has an **ON** mode (terminals execute via the connection) and an **OFF** mode (`compile()`/`toSql()`/`getBindings()` for inspection, caching, or testing without a live connection).
- **`Persistence/Repository/AbstractRepository.php`** + **`Mapper/AbstractMapper.php`** — the Data-Mapper path into the domain: hydrates plain POPO entities (`EntityInterface`) from rows, so the Active-Record `Model` never leaks outside infrastructure.

**Two paths, by design, not an accident:** Active Record (`Model`) for fast writes inside infrastructure code; Data-Mapper (`Repository` → POPO) for a clean domain layer. The rule that ties them together: no domain entity ever extends `Model`, and no controller ever calls the query builder directly — both are the infrastructure/repository layer's job.

## Repository boundary and transactions

Rules the persistence layer follows ([FW-013](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-013-repository-persistence-boundary.md)):

- **The repository is the domain's only path to storage.** A repository and its interface belong to the aggregate they serve. Service discovery registers them like every other class under `src/`, with no class-name suffix rule (see [Kernel Boot Lifecycle](./kernel-boot-lifecycle)). Controllers and services never call the query builder directly.
- **`AbstractRepository`** (`@api`): a subclass declares `table()` and `mapper()` and inherits `find`/`findAll`/`save`/`delete`; custom finders use the protected `query()` builder. On insert, the generated id is not written back onto the persistence-ignorant entity; re-fetch with `find()` when it is needed.
- **Caching decorates a repository**; it is never the repository's own responsibility. No cache decorator ships in this package.
- **One aggregate per transaction by default.** [`TransactionManagerInterface`](https://github.com/middag-io/middag-php-framework/blob/main/src/Database/Contract/TransactionManagerInterface.php) (`@api`) offers `executeAtomic()` (roll back and rethrow) and `executeGraceful()` (roll back the outermost transaction and return the `Throwable`; rethrow when nested). Each aggregate is its own atomic unit; coordination between aggregates is eventual, through signals or events. A transaction spanning aggregates is an exception that must be justified where it is written. The framework ships the contract only; host adapters implement it (for example the Moodle adapter's `TransactionManager` over delegated transactions). `ConnectionInterface::transaction()` is the plain connection-level primitive.
- **Entity typing.** `#[EntityType]` with `EntityTypeRegistry`/`EntityTypeRegistrar` lets an entity declare its own type, with no EAV storage assumption. Concrete product schemas (EAV, audit, jobs, activity feed) live downstream.

## Public API compatibility matrix

The framework's Active Record layer honours a **subset** of Eloquent's public API, using the same names and semantics, plus one addition (the OFF mode above). A developer coming from Laravel will recognise the surface immediately — but the gaps and divergences below are real, and copying Eloquent habits blindly here will break.

### Compatible — same name, same semantics

`find` · `findOrFail` · `all` · `first` · `where` · `orWhere` · `whereIn` · `whereNotIn` · `orWhereIn` · `whereBetween` · `whereNull` · `whereNotNull` · `whereColumn` · `orWhereColumn` · `select` · `addSelect` · `distinct` · `join` · `leftJoin` · `orderBy` · `orderByDesc` · `latest` · `oldest` · `groupBy` · `having` · `orHaving` · `union` · `unionAll` · `limit` · `offset` · `forPage` · `lockForUpdate` · `sharedLock` · `value` · `pluck` · `count` · `sum` · `avg` · `min` · `max` · `exists` · `get` · `cursor` · `chunk` · `lazy` · `insertGetId` · `updateOrInsert` · `upsert` · `save` · `delete` · `fill` · `toArray` · `getKey` · `getKeyName` · `create` · `firstOrNew` · `firstOrCreate` · `updateOrCreate` · `fresh` · `refresh` · `replicate` · `hasOne` · `hasMany` · `belongsTo` · `belongsToMany` · `with` · `load` · local scopes (`scopeX`) · model events (`retrieved`, `saving`, `saved`, `creating`, `created`, `updating`, `updated`, `deleting`, `deleted`) · `observe` · global scopes (`addGlobalScope`, `Scope`, `#[ScopedBy]`, `withoutGlobalScope`, `withoutGlobalScopes`) · custom casts (`CastsAttributes`) · `$fillable` · `$guarded` · `$casts` · `$incrementing` · `$primaryKey` · `$table` · `$timestamps`.

### Behavioural divergences — footguns to always document

| Aspect | Eloquent | MIDDAG Active Record | Impact |
|---|---|---|---|
| **Builder mutability** | Mutable (`$q->where()` mutates in place) | **Immutable** (returns a copy) | `$q->where('a', 1);` without reassigning is a **silent no-op**. Always write `$q = $q->where(...)`, or chain. |
| **Collection return** | `Illuminate\Support\Collection` | `Model::all()` and `ModelQuery::get()` return the framework's immutable `Persistence\Collection`, a subset of Laravel's; only a raw `QueryBuilder::get()` returns a plain `array` | A method with a Laravel name behaves as in Laravel, but not every Laravel method exists, and every transforming method returns a new collection. |
| **`paginate()`** | Reads the page number from the global request | Explicit `paginate(int $page, int $perPage)` | Host-agnostic by design — pagination is never implicitly coupled to a global request object. |
| **Casts** | Rich + custom `CastsAttributes` | Primitives + backed enum + array/json, lazy on read, plus custom casts through `Persistence\Contract\CastsAttributes` (`@api`, Laravel's signature), registered by class in `$casts` | Cast instances are built once per class; keep them stateless. |
| **Relation collection** | `Collection` (lazy/eager) | To-many relations return the framework's `Persistence\Collection`, cached in `$relations` | Eager-load via `with()`/`load()`; the result is immutable. |
| **`$timestamps`** | Defaults to `true` | Defaults to **`false`** (opt-in) | A table without `created_at`/`updated_at` does not break anything by default; turn timestamps on per model when you need them. |

### Absent — a recorded gap, not an oversight

- **Audited soft deletes** (`SoftDeletes`, `withTrashed`) — core.
- **Relation wheres** (`whereHas`/`has`/`withCount`) — need a correlated subquery; added only against a real, concrete use case.
- **Full `Collection`** (`Illuminate\Support\Collection`) — an intentional divergence; the framework's `Persistence\Collection` implements a subset.

## Gap policy

The OSS layer stays deliberately lean. Governed features such as audited soft delete belong to **core**, via subclassing. Query-builder parity and the Model conveniences already listed (creators, opt-in timestamps, casts, `fresh`/`refresh`/`replicate`, local and global scopes, model events, relationships with eager loading) are OSS and host-agnostic. New public surface only lands against a real use case — open an issue first rather than pre-building for a hypothetical one.
