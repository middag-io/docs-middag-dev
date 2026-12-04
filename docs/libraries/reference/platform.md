---
title: 'Platform'
---

# Platform

The platform every library of the open-source MIDDAG PHP family declares, when its PHP floor rises, and how CI proves it. This page states every platform rule a consumer of the libraries relies on. The family policy itself (versions, releases, windows and compatibility) has one normative copy, [Versioning and compatibility](./versioning-and-compatibility), which each library links to instead of repeating it. Related: [Versioning and compatibility](./versioning-and-compatibility), [Guards](./guards) (with the [shared CI gates](./guards#shared-ci-gates) and their release tags).

## Declared platform

Every library declares the same values. The Symfony row applies only to a library that depends on a Symfony component; `ui` depends on none.

| Item                             | Value                                              | Where                                          |
| -------------------------------- | -------------------------------------------------- | ---------------------------------------------- |
| PHP requirement                  | `^8.3`                                             | `composer.json` `require.php`                  |
| Platform pin                     | `8.3.0`                                            | `composer.json` `config.platform.php`          |
| Symfony packages                 | `^7.4 \|\| ^8.1`                                   | every Symfony component (`symfony/*` on the 7.x/8.x release line) in `require` and `require-dev`, in a library that has one |
| Sibling libraries                | `^2.N`, the lowest MINOR it needs | `require` / `require-dev`                      |
| Rector target                    | `LevelSetList::UP_TO_PHP_83`                       | `rector.php`                                   |
| PHPStan PHP version              | `80300`                                            | `phpVersion` in the PHPStan config             |
| CI PHP versions                  | 8.3, 8.4, 8.5 and 8.6                              | the library CI workflow                        |

Rules:

- The pin equals the floor (`<floor>.0`). Composer resolves the lowest PHP of the range locally and in the pinned CI jobs, so a dependency that needs a newer PHP fails at install time, not in production.
- No Symfony component is held to one major line. A constraint such as `^7.0` alone, or `^8.0` alone, is a platform defect.
- The Symfony contracts (`symfony/*-contracts`) and polyfills (`symfony/polyfill-*`) are versioned on their own line, not on the 7.x/8.x line of the components. They keep their own ranges (for example `symfony/event-dispatcher-contracts` `^3.0`) and are outside the `^7.4 || ^8.1` rule.
- The Rector and PHPStan targets equal the floor. A target above the floor would rewrite code into syntax the floor cannot parse.

## Raising the floor

- The floor is never lower than the PHP minimum of the Symfony range or the PHP minimum of any dependency. On `2.x` it is PHP 8.3. A PHP version that loses security support on php.net stays the floor until the next MAJOR drops it.
- A platform floor (the lowest PHP version or the lowest Symfony line) rises only in a MAJOR. Support for a new PHP version or a new Symfony LTS line is added in a MINOR, once CI runs it.
- The next MAJOR (`3.0`) raises the Symfony floor to the next Symfony LTS line once it is released, and drops the PHP versions that no longer receive security support.
- A newly required PHP extension counts as a floor change, because the host must install it.
- Any other dependency floor (the lowest version a library accepts of a dependency, sibling libraries included) rises only in a MINOR of that library, never in a PATCH.
- A floor rises in a family MAJOR, in every library at once; no library goes alone. The PHP requirement, the platform pin, the Rector and PHPStan targets and the CI PHP versions change together in that release.

## CI

Each library's CI runs these jobs on every pull request and on `main`.

| Job                  | PHP           | Pin             | Purpose                                                                                     |
| -------------------- | ------------- | --------------- | ------------------------------------------------------------------------------------------- |
| Library check        | 8.3, 8.4, 8.5, 8.6 | kept (`8.3.0`)  | Lint, static analysis, code style, Rector dry run, audit and tests                          |
| `highest`            | 8.4, 8.5, 8.6 | removed         | Installs the highest versions the range allows and runs the tests                           |
| `lowest`             | 8.3           | removed         | Installs the lowest versions the range allows and runs the tests; in a library with Symfony components it asserts that they resolve to 7.x (`ui`, with no Symfony component, makes no such assertion) |
| Version check        | —             | —               | [`php-version-family-check`](https://github.com/middag-io/actions/releases/tag/php-version-family-check-v1.4.0): reads the pull request title and commits against the release window of the library's repository (the repository variable `PHP_LIBS_OPEN_RELEASE`) and fails a commit type the window does not allow. See [Releases](./versioning-and-compatibility#releases) |

The `highest` job:

- removes the platform pin before `composer update` (by unsetting `config.platform.php` or by overriding it for the run), so Composer resolves on the real PHP of the runner;
- in a library that depends on a Symfony component, **asserts that its Symfony packages resolve to 8.x**: the packages listed in its `expect-majors` ([recipe per library](#recipe-per-library)). A green run that resolved Symfony 7.4 does not pass;
- in a library with no Symfony component (`ui`), makes no Symfony assertion: its `expect-majors` is empty. The job still runs on 8.4, 8.5 and 8.6 without the pin; it proves only the PHP range;
- runs the library's test suite (the demo leaves out its `api-coverage` group in this job).

The library check and the `highest` job come from the shared PHP library check of `middag-io/actions` (`php-library-check`), a composite action called as a step. The PHP matrix lives in the library's own workflow, and each matrix cell passes its `php-version` to the action. The `highest` run calls the same action again on PHP 8.4, 8.5 and 8.6: a second job (`php-library-check-highest`) in a library that calls the action as a step, the `highest` job of the [reusable workflow](#reusable-workflow) in `ui`. It uses these inputs:

| Input                 | Value in the `highest` call | Effect                                                                                                 |
| --------------------- | --------------------------- | ------------------------------------------------------------------------------------------------------ |
| `php-version`         | `8.4`, `8.5` and `8.6` (matrix) | Symfony 8.x needs PHP 8.4 or later, so 8.3 stays in the library check only                             |
| `dependency-versions` | `highest`                   | Runs `composer update` instead of `composer install`                                                   |
| `unset-platform-php`  | `true`                      | Unsets `config.platform.php` before the install, so the PHP of the runner constrains the resolution     |
| `expect-majors`       | `<vendor>/<package>:<major>` items | Each listed package must be installed at that major version, or the job fails. Empty means no assertion |

### Recipe per library

Every library runs the library check on `["8.3", "8.4", "8.5", "8.6"]` and the `highest` job at least on `["8.4", "8.5", "8.6"]`. `ui` runs both in the full matrix of the reusable workflow (its Release PR, its weekly schedule and a manual run); its other pull requests and its pushes run PHP 8.3 and 8.4 plus `lowest`. The table lists what differs.

| Library                      | Call form                                                                                                                              | `expect-majors` of `highest`                                    | Own jobs, next to the shared check                                                                                                                  |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `middag-php-ui`              | the reusable workflow `php-library-ci.yml` (job `ci`), pinned to the commit of `php-library-check-v1.6.0`, with the allowlist purity check (`allowed-packages: middag-io/ui`) | empty                                                           | `schema-compat`: compares `schema/*.json` with the latest tag and fails a wire-contract break. `bc-report`: the `@api` report on the Release PR and on `main`, outside `CI required` |
| `middag-php-framework`       | composite action in a PHP matrix job                                                                                                   | `symfony/dependency-injection:8`, `symfony/http-kernel:8`       | none                                                                                                                                                |
| `middag-php-moodle`          | composite action in a PHP matrix job                                                                                                   | `symfony/dependency-injection:8`, `symfony/http-client:8`, `symfony/http-foundation:8`, `symfony/messenger:8`, `symfony/psr-http-message-bridge:8`, `symfony/routing:8` | `stan-matrix`: PHPStan against the Moodle stubs of each Moodle version in range (4.5, 5.1, 5.2 and 5.3) and of 5.0, kept while 4.5 is in range (static analysis only, no support promise). `engines`: installs Moodle 4.5 (PHP 8.3) and 5.1, 5.2 and 5.3 (PHP 8.4) on PostgreSQL, MySQL and MariaDB and runs the SQL of every `DbSupport` helper. |
| `middag-php-wordpress`       | composite action in a PHP matrix job                                                                                                   | `symfony/dependency-injection:8`, `symfony/http-foundation:8`, `symfony/psr-http-message-bridge:8`, `symfony/routing:8` | `wordpress-matrix`: PHPStan against the WordPress stubs of the latest major and the previous one (`~7.1.0` and `~7.0.0`). `wordpress-integration`: the integration suite (`tests/Integration`) on a real WordPress of each supported major (the newest patch of 7.0 and 7.1, checksum verified), on PHP 8.3 with a MySQL 8.4 service. The unit suite runs in the shared check |
| `middag-php-demo-standalone` | composite action in a PHP matrix job; installs from its committed `composer.lock`                                                                       | `symfony/dotenv:8`, `symfony/console:8`, `symfony/doctrine-messenger:8`, `symfony/event-dispatcher:8`, `symfony/filesystem:8`, `symfony/finder:8`, `symfony/lock:8`, `symfony/var-dumper:8` | the UI type check and lint, the Docker image build with a smoke test (no push), and the end-to-end tests                                                                        |

Rules:

- A library keeps a job of its own only for a check the shared component cannot run. A platform check that the `highest` job covers is not kept.
- `expect-majors` lists at least one Symfony package of each library that depends on Symfony, chosen from its own `require`, or from `require-dev` when it has no runtime Symfony dependency.
- The demo follows the library recipe: `^8.3`, pin `8.3.0`, its `composer.lock` regenerated at the pin and its Symfony constraints `^7.4 || ^8.1`. It runs the same Symfony jobs as every library; the lock its Docker image ships resolves Symfony 7.4.

The shared check also owns caching: the Composer cache, and the Rector, PHPStan and PHP-CS-Fixer caches through its `tool-cache-paths` input. A library adds no cache step of its own; it passes the directory its tools write to (for example `.cache`), and any other cache it needs is a change to the shared check.

### Reusable workflow

`php-library-check` also ships the reusable workflow `.github/workflows/php-library-ci.yml`, released with the component since [`php-library-check-v1.6.0`](https://github.com/middag-io/actions/releases/tag/php-library-check-v1.6.0). It composes the shared components into the whole CI of one library, so a library calls one workflow instead of copying the jobs. A caller references it with the tags of `php-library-check`, by full commit SHA with the tag as a comment. Its plan and gate decisions come from [`php-library-ci-check`](https://github.com/middag-io/actions/releases/tag/php-library-ci-check-v1.0.0).

| Job                   | Runs                                                       | What it does                                                                                                   |
| --------------------- | ---------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `plan`                | always                                                     | Checks the JSON lists of PHP versions and that `static-checks-php` is in the matrix                            |
| `changes`             | always                                                     | Tells a pull request that changes only files matching `docs-only-paths`                                        |
| `checks`              | not a docs-only pull request                               | The library check, one job per PHP version; the static checks on `static-checks-php` only                     |
| `lowest`              | `lowest: true`, not a docs-only pull request               | The lowest dependency versions, on the lowest PHP version of the matrix                                       |
| `highest`             | `full-matrix: true`, not a docs-only pull request          | The highest dependency versions, platform pin removed, `expect-majors` asserted                               |
| `purity`              | `purity: true` (default)                                   | The [allowlist purity check](./guards#allowlist-purity-check); fails when `allowed-packages` is empty          |
| `bc-report`           | `bc-check: true`                                           | The [`@api` backward-compatibility check](./guards#backward-compatibility-check); never part of `ci-required` |
| `release-tag-pending` | `release-tag-guard: true` (default), on a pull request     | [Release guard 1](./guards#release-guards)                                                                     |
| `ci-required`         | always                                                     | The aggregator: the one required check of the caller                                                           |

Rules:

- `ci-required` needs every job except `bc-report`. It fails when a needed job failed or was cancelled, or was skipped although its input enables it. A job is accepted as skipped only when an input disables it, or, for `checks`, `lowest` and `highest`, when `changes` reported a docs-only pull request.
- The matrix has two levels. By default a pull request runs `checks` on `php-versions` plus `lowest`. With `full-matrix: true`, which the caller sets on the Release PR and on a schedule, `checks` runs on `php-versions-full` and `highest` runs too. The workflow never reads the event to choose the level.
- A workflow whose `ci-required` is a required check has no `paths-ignore` or `paths` on its `pull_request` trigger: a filtered pull request starts no run and the required check never reports. Documentation-only pull requests are handled inside the workflow by `docs-only-paths`, which skips the heavy jobs and still reports `ci-required`.
- Every job asks for `contents: read` only, and every checkout uses `persist-credentials: false`. The `composer-auth` secret is passed in one explicit line; it is never inherited.
- `ui` calls the reusable workflow, with the allowlist purity check, and keeps `schema-compat` as a job of its own; its `CI required` needs the `ci` job (the reusable workflow, which gates its own jobs through `ci-required`) and `schema-compat`. The other libraries still call `php-library-check` as a step and adopt the reusable workflow in their own CI changes ([recipe per library](#recipe-per-library)).

## Release window

Which commits a library may merge, and when, is set by the release window of its repository: see [Releases](./versioning-and-compatibility#releases).

## Required checks on `main`

- The organization ruleset requires the version check on `main` of every library, with the branch up to date before merge.
- Each library also requires its `CI required` check through a ruleset of its own repository. `CI required` is a job of the library's CI workflow that needs every other job of that workflow: the library check across the PHP and dependency matrix, and the host jobs of an adapter. It fails when one of them fails or is cancelled.
- The jobs behind `CI required` are not required one by one, so a change to the PHP matrix does not touch the rules.
