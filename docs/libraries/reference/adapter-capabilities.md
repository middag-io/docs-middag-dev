---
title: 'Adapter capabilities'
---

# Adapter capabilities

What each host adapter supports, in a form that can be compared across hosts. Each library fills only its own section. Related: [Documentation minimum](./documentation-minimum), [PHP Libraries](../).

## ui

`middag-io/ui` is not a host adapter, so it has no capabilities of its own and answers none of the framework's questions. It knows no host and no transport: a host shows up only as the opaque values the contract carries, such as a `capability` token or a `FileValue::$uploadToken`, which the adapter maps.

What differs between hosts on the ui side is which blocks, layouts and shells a client renders, and that is the client registry's job, not a capability of the contract. The optional parts of the PHP contract are listed in [Page composition contract](/framework/reference/ui/composition-levels-and-capabilities#optional-capabilities-in-the-php-contract), and the keys the first-party client does not render yet are in the [wire contract](/framework/reference/ui/wire-contract).

## framework

`middag-io/framework` is not a host adapter, so it has no capabilities of its own. It defines the questions an adapter answers, and the conformance kit asserts the behaviour that matches each answer. An adapter's own section compares the answers across hosts.

| Question | Where | What it decides |
| -------- | ----- | --------------- |
| `supportsRegenerate()` | `HostSessionStorage` | Whether the framework may change the session id. With `false`, `regenerate()`, `invalidate()` and `migrate()` throw before any change; with `true`, they change the id and keep the data. |
| `supportsSave()` | `HostSessionStorage` | Whether `save()` persists the bags or does nothing. |
| `honoursTokenId()` | CSRF verifier kit | Whether a token of another id is refused, or the host keeps one value per session. |
| `persistsAcrossInstances()` | Cache adapter kit | Whether a value saved through one instance is read through another, or lives per request. |
| `supports(Capability)` | `ConnectionAdapterInterface` | Which database features the adapter has. `Capability` is an open enum, and an implementer answers `false` for a case it does not know. |

A capability answer picks between two assertions in the kit; it never skips a clause. See [FW-024](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-024-ports-stability-and-conformance-kit.md).

## Moodle adapter

`middag-io/moodle` answers the framework's questions as follows. The normative list is [Capabilities](https://github.com/middag-io/middag-php-moodle/blob/main/API-STABILITY.md#capabilities).

| Question | Answer | Why |
| -------- | ------ | --- |
| `supportsRegenerate()` | `false` | `MoodleSessionStorage`: Moodle's session manager owns the session id. |
| `supportsSave()` | `false` | Moodle writes the session when it closes it. |
| `honoursTokenId()` | `false` | The sesskey is one value per session. |
| `persistsAcrossInstances()` | `true` | `MoodleMucAdapter` stores in a MUC application area. |
| `supports(Capability)` | `Transactions`, `Streaming`, `JsonWhere` and `RowLock`: `true`; `Returning` and `SchemaDiff`: `false`; `Upsert`: for the database families the dialect writes an idiom for | `MoodleConnectionAdapter` over Moodle's DML; Moodle owns the schema through XMLDB. A case it does not know reads as `false`. |

## WordPress adapter

`middag-io/wordpress` answers the framework's questions as follows.

| Question | Answer | Why |
| -------- | ------ | --- |
| `supportsRegenerate()` | `false` | `WpSessionStorage`: the session rides on WordPress's own session token, which WordPress rotates at login. |
| `supportsSave()` | `true` | The adapter writes the session record itself. |
| `honoursTokenId()` | `true` | `WpNonceVerifier`: a WordPress nonce is made for one action, so a token of another id is refused. |
| `persistsAcrossInstances()` | `true` | `WpObjectCacheAdapter` stores in the object cache, or in transients when the site has no persistent object cache; the kit runs on both paths. |
| `supports(Capability)` | `Transactions`, `JsonWhere`, `Upsert` and `RowLock`: `true`; `Streaming`, `Returning`, `SchemaDiff` and `UpdateLimit`: `false` | `WpdbConnectionAdapter` over `$wpdb` on MySQL 8.0/8.4 and MariaDB 10.11/11.4: results are buffered, MySQL has no `RETURNING`, WordPress owns its schema through `dbDelta()`, and the adapter does not claim `UpdateLimit`, though MySQL and MariaDB accept `UPDATE ... LIMIT`. A case it does not list is not supported. |

## Demo application

`middag-io/demo-standalone` is not a host adapter and answers none of the questions. Its two host shells run the same application on the adapters' answers, and their CI jobs prove the behaviour on a real site. See [Demo Application](/framework/reference/demo-standalone/).

- **Session.** On the standalone target the shell's login calls the framework's `SessionAuthenticator::login()`, which migrates the session. On Moodle and WordPress, where `supportsRegenerate()` is `false`, no shell file logs a user in or out: the host does.
- **Token id.** The Moodle shell runs on one `sesskey` per session. The WordPress shell uses the page action `middag-helpdesk:middag` and `wp_rest` on REST; its tests refuse the page nonce of another user, and the nonce of a second framework-based plugin on the same site.
- **Cache.** The Moodle shell declares the MUC area `app` in `db/caches.php` for `cache.app`.
- **Queue and schedule.** On Moodle, `async` is an adhoc task per message and each `#[RecurringCommand]` is a scheduled task class. On WordPress, `async` runs on Action Scheduler, the SLA sweep's cron expression (`*/5 * * * *`) needs Action Scheduler, and the daily reminder runs on WP-Cron.
- **Database.** The standalone target runs on SQLite. CI runs the Moodle shell on PostgreSQL 17 (Moodle 4.5 and 5.3) and the WordPress shell on MySQL 8.4 (WordPress 7.0 and 7.1).
