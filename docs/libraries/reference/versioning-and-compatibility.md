---
title: 'Versioning and compatibility'
---

# Versioning and compatibility

The version family of the open-source MIDDAG PHP libraries: its members, its lifecycle, what each release may carry, the supported surface and the compatibility matrix of each MAJOR. This page states every rule a consumer of the libraries relies on. Related: [Platform](./platform), [Guards](./guards), [Documentation publication](./publication).

## The family

The open-source `middag-php-*` libraries form one version family. "MIDDAG Framework" is the name of this open-source family: the five libraries below, and nothing else. What is open source and what is not is stated in [Open source and MIDDAG](/framework/explanation/overview#open-source-and-middag).

The libraries live in separate repositories and share only the MAJOR version; MINOR and PATCH releases are per library ([Releases](#releases)). This page is the single normative copy of the family policy: `API-STABILITY.md`, `CONTRIBUTING.md` and `AGENTS.md` of each library summarize it and link here.

| Library                      | Package                     | License     | Kind     |
| ---------------------------- | --------------------------- | ----------- | -------- |
| `middag-php-ui`              | `middag-io/ui`              | Apache-2.0  | OSS      |
| `middag-php-framework`       | `middag-io/framework`       | Apache-2.0  | OSS      |
| `middag-php-moodle`          | `middag-io/moodle`          | Apache-2.0  | OSS      |
| `middag-php-wordpress`       | `middag-io/wordpress`       | Apache-2.0  | OSS      |
| `middag-php-demo-standalone` | `middag-io/demo-standalone` | Apache-2.0  | OSS      |

Each library requires its siblings with `^2.N`, where `N` is the lowest MINOR it needs, so Composer installs a compatible set. A consumer requires each package it imports with `^2.0`, or with the MINOR whose features it uses: for example `middag-io/framework` `^2.3` and `middag-io/moodle` `^2.1`. MINOR upgrades inside that range do not break.

The internal MIDDAG libraries, such as `middag-io/core`, are not open source and are not part of this family: they version on their own line, and this page does not cover them. Where their documentation lives is in [Documentation publication](./publication).

## Lifecycle

- **`2.0.0` is the first supported release of every library in the family.** Support, as defined below, starts there.
- **Releases before `2.0.0` are pre-stable and unsupported.** They carry no compatibility promise, no deprecation cycle, no security line and no maintenance branch. A breaking change may ship in a MINOR.
- **The cut to `2.0.0` is clean.** There is no upgrade path from a pre-stable release and no `UPGRADING` file before `2.0.0`. The `UPGRADING` file starts at `2.0.0` and states that stable support applies from that release on. The `CHANGELOG` continues across the cut.
- **`2.0.0` ships when the libraries are stable enough to carry full support**: deprecation before removal where possible, SemVer and the previous-MAJOR line. It has no fixed date.
- `middag-php-demo-standalone` stays on `0.x` until the family cut and joins the family at `2.0.0`. It is an example application: only its latest release is supported.

From `2.0.0`:

| Part     | May carry                                                                                                       |
| -------- | --------------------------------------------------------------------------------------------------------------- |
| PATCH    | Fixes only, per library; never raises a dependency floor                                                        |
| MINOR    | Additive `@api` changes, new ranges and raised dependency floors, per library; never a break, apart from the [rare exception](#when-a-host-breaks) of an adapter                   |
| MAJOR    | Breaking `@api` changes, released as a family MAJOR and following [Deprecation](#deprecation); the only part that raises a platform floor (PHP or Symfony line) |
| Previous | The last MINOR of the previous MAJOR receives critical and high severity security fixes only, from an `N.x` branch opened at the cut, for 6 months or until the end of life of the PHP or host version that motivated the new MAJOR, whichever comes first; the pre-stable line has none |

Fixes go to the latest MINOR of the current MAJOR, as PATCH releases. Support for a new PHP version or a new Symfony line arrives in a MINOR. The host range (Moodle, WordPress) belongs to the adapter: adding a host version, or dropping one whose upstream support has ended, is not a break ([Compatibility matrix](#compatibility-matrix)).

### Releases

Each library runs release-please on its own `main`. From `2.0.0`, every commit that releases cuts a PATCH of that library, and a MINOR or a MAJOR is cut only by a `Release-As` commit. The libraries are never released in lockstep, except for a MAJOR.

- **Up to `2.0.0`.** Each library cuts `2.0.0-rc.N` release candidates with prerelease versioning. Its `2.0.0` is a `Release-As: 2.0.0` commit on its `main`, and the five libraries ship `2.0.0` as one block. The commit that cuts `2.0.0` also switches the release-please `versioning` of that library to `always-bump-patch`.
- **PATCH.** A `fix:` cuts a PATCH of that library. It needs no window.
- **MINOR, per library.** A `feat:` merges only while the release window of that library's repository is `2.N`. The library releases that MINOR with a `Release-As: 2.N.0` commit on its `main`. A library cuts a MINOR when it has something to release; no library ships a version with no change only to follow the others.
- **MAJOR, shared.** A breaking change (`!` or a `BREAKING CHANGE:` footer) merges only while the window is `X.0`, and the MAJOR is a coordinated `Release-As: X.0.0` commit in every library of the family.

The window is the **repository** variable `PHP_LIBS_OPEN_RELEASE`, set only in the repository being cut and never on the organization: empty when closed, `2.N` for the next MINOR of that library, `X.0` for a MAJOR. The coordination of the library releases at MIDDAG opens the window of a repository for its cut and clears it right after; no workflow writes it. The required check `php-version-family-check` reads the pull request title and its commits against the window:

| Window          | Accepts                                                     | Fails                                      |
| --------------- | ----------------------------------------------------------- | ------------------------------------------ |
| empty (closed)  | `fix:` and the types that cut no release                    | `feat:`, `!` and `BREAKING CHANGE:`        |
| `2.N`           | the above and `feat:`                                       | `!` and `BREAKING CHANGE:`                 |
| `X.0`           | the above, `!` and `BREAKING CHANGE:`                       | nothing                                    |

A pull request that waits for its window stays open and is kept current by merging `main` into it, never by rebase or force-push, so `main` stays the only integration branch.

### Deprecation

A removal or incompatible change of an `@api` element ships only in a MAJOR, apart from the [rare exception](#when-a-host-breaks) of an adapter. Where possible it is announced first in a MINOR of the current MAJOR: the element carries `@deprecated` naming its replacement, the changelog lists it, and code that still runs emits an `E_USER_DEPRECATED` notice where PHP can raise one. A change that cannot be deprecated in place, such as a new abstract method on an interface or a changed signature, ships in a MAJOR with an entry in `UPGRADING.md`.

### When a host breaks

An adapter wraps the API of a host, Moodle or WordPress, and the host may change it at any time. The rule is the same for the two adapters.

- **The adapter absorbs the change.** A class that wraps an API of the host carries the full `@api` promise. When the host changes that API, a MINOR adds the new form and marks the old one `@deprecated`, naming the replacement. The old form stays until a MAJOR.
- **The rare exception.** When the host itself breaks and there is no way to keep the old form, the break may ship outside a MAJOR. It is always announced here, in [Announced exceptions](#announced-exceptions), with what to change in your code. The changelog of the release links to it.

### Announced exceptions

None so far. Each one will have its line here, newest first:

| Adapter and version | What the host broke | What to change in your code |
| --- | --- | --- |
| None | | |

## Library lifecycle and product lifecycle

The libraries and the products that consume them have separate lifecycles and separate support floors.

- The library family follows this page. Its support floors are the ranges in the [matrix](#compatibility-matrix) below.
- A product (`moodle-local_middag`, `wp-plugin-middag`, `wp-plugin-middag-account`) follows its own versioning scheme and its own support policy. A product release states the library range it is built on; it never extends the library support promise, and a library release never extends a product support promise.
- A product may support a narrower range than the libraries (for example, the PHP versions its host supports). It never supports a wider one.
- Which library MAJOR a product adopts, and when, is part of that product's release notes, not of this page.

## Maintenance

- The libraries of the family are maintained by MIDDAG for its own products. The roadmap follows what those products need.
- Issues and pull requests from outside MIDDAG are welcome and are handled on a best-effort basis: there is no response time and no commitment to accept a change. How to send one is in [Contributing](./contributing).
- Security follows the `SECURITY.md` of each library: report a vulnerability privately, never in a public issue.
- Contacts: [opensource@middag.io](mailto:opensource@middag.io) for the project and its code of conduct, [security@middag.io](mailto:security@middag.io) for vulnerabilities.

## Supported surface

- Support covers the public surface only: classes, interfaces, enums, attributes and functions tagged `@api`. Anything untagged, or tagged `@internal`, is outside the promise and may change in any release.
- Each library keeps an `API-STABILITY.md` that lists its public surface and points to this page for the support rules.
- `middag-php-demo-standalone` is an example application, not a library. It has no public surface and keeps no `API-STABILITY.md`; nothing in it is meant to be imported by another package.
- In `middag-php-moodle`, `RouterBridgeSupport` (the native-router bridge) is `@api`; the routing placeholder `Http\Routing\MiddagProxy` stays `@internal`.

## Extension rule

- A new public surface in any library, including a new adapter surface (for example a diagnostics report or a host CLI command), arrives in a MINOR of that library. It is additive and changes no existing contract.
- Such a surface is designed with the product work that needs it. It is not part of the family's target design until a MINOR plans it. The WordPress boot-diagnostics request stays with the WordPress product work.

## Compatibility matrix

Each MAJOR of the family publishes one matrix. The matrix is the support floor and ceiling of every library in that MAJOR.

### `2.x`

Every value below comes from the libraries' own `main`; the last column names the file that holds it, and [Sources](#sources) links that file in each library repository. The matrix lists a value a library declares or tests, and a library never supports more than its `composer.json` allows.

| Dimension                             | Range                                                                                                  | Source                                                                                     |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| PHP                                   | `^8.3`: 8.3, 8.4, 8.5 and 8.6, with the platform pinned to `8.3.0`                                     | `composer.json` (`require.php`, `config.platform.php`); `ci.yml` (PHP matrix)              |
| Symfony                               | `^7.4 \|\| ^8.1`, tested on 7.4 (`locked` and `lowest`, PHP 8.3) and 8.x (`highest`, PHP 8.4 to 8.6)   | `composer.json` (`symfony/*`); `ci.yml` (`highest` and `lowest` jobs)                      |
| Lowest dependency versions            | tested on PHP 8.3 in `framework`, `moodle`, `wordpress` and `demo-standalone`; `ui`, with no runtime dependency, runs no `lowest` job | `ci.yml` (`lowest` job)                                                                    |
| Sibling libraries                     | `^2.N` (each library requires its siblings at the lowest MINOR it needs)                               | `composer.json` (`middag-io/*`)                                                            |
| Moodle (`middag-io/moodle`)           | 4.5, 5.1, 5.2 and 5.3 ([Moodle versions](#moodle-versions))                                            | `ci.yml` (`stan-matrix`); `engines.yml`                                                    |
| WordPress (`middag-io/wordpress`)     | 7.0 and 7.1 (the latest major and the previous one), on the PHP versions each one supports             | `ci.yml` (`wordpress-matrix`, `wordpress-integration`)                                     |
| Database engines (`middag-io/moodle`) | PostgreSQL, MySQL and MariaDB, as supported by the Moodle version in range                             | `engines.yml`                                                                              |
| Database engines (`middag-io/wordpress`) | MySQL 8.0 and 8.4, MariaDB 10.11 and 11.4 (the LTS series of each) | `ci.yml` (`wordpress-integration`) |

Each library requires its siblings with `^2.0`: `framework` requires `middag-io/ui`, `moodle` requires `middag-io/framework` and `middag-io/ui`, `wordpress` requires `middag-io/framework`, and `demo-standalone` requires `middag-io/framework` and `middag-io/ui`.

The `highest` job proves the newest Symfony 8 minor. Every library that depends on Symfony also runs a job that holds Symfony on 8.1, the oldest 8.x minor of the range, until January 2027. `framework`, `moodle`, `wordpress` and `demo-standalone` all run it in `ci.yml`, as a second `highest` job on PHP 8.4.

How the Symfony range resolves per PHP version:

| PHP | Symfony line Composer resolves | Proven by                                                |
| --- | ------------------------------ | -------------------------------------------------------- |
| 8.3 | 7.4                            | the pinned CI jobs (`config.platform.php` `8.3.0`) and the `lowest` job |
| 8.4 | 8.x                            | the `highest` CI job                                     |
| 8.5 | 8.x                            | the `highest` CI job                                     |
| 8.6 | 8.x                            | the `highest` CI job                                     |

Rules:

- Symfony 8.x requires PHP 8.4 or later, so PHP 8.3 always resolves Symfony 7.4. In every library that depends on Symfony, CI tests Symfony 7.4 on PHP 8.3 with the platform pinned to 8.3.0 (`locked`), the lowest versions the constraints allow on PHP 8.3 (`lowest`) and the latest 8.x release on PHP 8.4, 8.5 and 8.6 (`highest`). `ui` has no Symfony dependency, so its tests cover only the PHP range ([Platform](./platform)).
- The host columns bind the adapters only. `middag-io/ui` and `middag-io/framework` run with no host.
- A Moodle version caps the PHP versions available on that host (Moodle 4.5 runs up to PHP 8.3). The adapter supports the intersection, never more.
- The supported host versions belong to each adapter. Adding a host version is a MINOR of that adapter. A host version leaves the supported range when its official upstream support ends, unless its host rule below says otherwise; dropping it is not a breaking change and ships in a MINOR.
- A Moodle version leaves the range at the end of Moodle's security support for it ([Moodle versions](#moodle-versions)).
- Moodle 5.0 is outside the range: Moodle's security support for it ended on 2026-10-05. The adapter's static analysis still runs against the Moodle 5.0 stubs while Moodle 4.5 is in range, as a transition; that run carries no support promise and no fix is owed for 5.0.
- The WordPress adapter supports the latest WordPress major and the previous one: today 7.1 and 7.0. The previous major leaves the range 6 months after the release of the next major ([Releases](https://wordpress.org/download/releases/)). WordPress officially supports only its last major release ([Supported versions](https://wordpress.org/documentation/article/supported-versions/)); the previous major is a MIDDAG grace window, not upstream support. Security fixes that WordPress backports to older branches as a courtesy do not count as support.
- A platform floor (the lowest PHP version or the lowest Symfony line) rises only in a MAJOR. Support for a new PHP version or a new Symfony LTS line is added in a MINOR, once CI runs it.
- The next MAJOR (`3.0`) raises the Symfony floor to the next Symfony LTS line once it is released, and drops the PHP versions that no longer receive security support.
- Each library's CI checks the PHP and Symfony rows above. A host version is checked where [Platform](./platform#recipe-per-library) lists a job for it.
- The Moodle adapter supports PostgreSQL, MySQL and MariaDB and is proven on all three by its Engines workflow. Its `@api` SQL helpers carry an engine statement. SQL Server and Oracle are outside the range.

#### Symfony support

- Symfony support follows upstream: a Symfony line is supported while Symfony maintains it.
- The Symfony range does not narrow within `2.x`. A Symfony 8.x minor line that Symfony no longer maintains stays installable from the range, but it is unsupported and CI does not run it; CI proves the newest 8.x minor and, until January 2027, Symfony 8.1 in every library that depends on Symfony.
- Symfony types appear in the signatures of the public surface of the libraries that depend on Symfony, so the Symfony range is part of the compatibility promise: the Symfony versions of a consumer must satisfy it.
- A dependency floor (the lowest version a library accepts of a dependency, sibling libraries included) rises only in a MINOR, never in a PATCH. A platform floor (the lowest PHP version or the lowest Symfony line) rises only in a MAJOR.

#### Moodle versions

A Moodle version stays in range until Moodle's **security support** for it ends, not its general support. The dates are the "Security support ends" column of Moodle's [Releases](https://moodledev.io/general/releases) page.

| Moodle    | PHP in CI | Supported until | Source                                         |
| --------- | --------- | --------------- | ---------------------------------------------- |
| 4.5 (LTS) | 8.3       | 2027-10-04      | `engines.yml` (`v4.5.16`); `ci.yml` (`stan-matrix` `~4.5.0`) |
| 5.1       | 8.4       | 2027-04-19      | `engines.yml` (`v5.1.9`); `ci.yml` (`stan-matrix` `~5.1.0`)  |
| 5.2       | 8.4       | 2027-10-04      | `engines.yml` (`v5.2.5`); `ci.yml` (`stan-matrix` `~5.2.0`)  |
| 5.3 (LTS) | 8.4       | 2029-10-01      | `engines.yml` (`v5.3.1`); `ci.yml` (`stan-matrix` `~5.3.0`)  |

The Engines workflow installs each version on the PHP above; PHP 8.3 is expected to work on Moodle 5.1, 5.2 and 5.3 but is not installed in CI. The static analysis (`stan-matrix`) runs on PHP 8.3 for every version.

#### UI client packages

The page contract that `middag-io/ui` emits is read by two npm packages that version on their own line, in `0.x`. Each MAJOR of `ui` pairs with them as follows:

| `middag-io/ui` | `x-contract-version` | Published schemas | `@middag-io/ui-contracts` | `@middag-io/react` |
| -------------- | -------------------- | ----------------- | ------------------------- | ------------------ |
| `2.x`          | `2`                  | `https://ui-docs.middag.io/schemas/ui/2/` | `0.x`; `0.8.0` mirrors the schemas of `v2.0.0-rc.7` | `0.x`; `0.57.0` ships types generated from the same schemas |

- `@middag-io/ui-contracts` mirrors the `schema/` files of a tag of `ui` and ships the TypeScript types and zod schemas generated from them; its `SOURCE.json` names the mirrored tag and commit. `@middag-io/react` renders the contract.
- The rule for citing the mirror version in a release of `ui` is in [`API-STABILITY.md`](https://github.com/middag-io/middag-php-ui/blob/main/API-STABILITY.md#the-wire-contract). The wire rules are in the [UI wire contract](/framework/reference/ui/wire-contract).

#### Sources

| Library                      | Files                                                                                                                                                                                                                                                                                                                                                                                                      |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `middag-php-ui`              | [`composer.json`](https://github.com/middag-io/middag-php-ui/blob/main/composer.json), [`ci.yml`](https://github.com/middag-io/middag-php-ui/blob/main/.github/workflows/ci.yml)                                                                                                                                                                                                                           |
| `middag-php-framework`       | [`composer.json`](https://github.com/middag-io/middag-php-framework/blob/main/composer.json), [`ci.yml`](https://github.com/middag-io/middag-php-framework/blob/main/.github/workflows/ci.yml)                                                                                                                                                                                                             |
| `middag-php-moodle`          | [`composer.json`](https://github.com/middag-io/middag-php-moodle/blob/main/composer.json), [`ci.yml`](https://github.com/middag-io/middag-php-moodle/blob/main/.github/workflows/ci.yml), [`engines.yml`](https://github.com/middag-io/middag-php-moodle/blob/main/.github/workflows/engines.yml)                                                                                                           |
| `middag-php-wordpress`       | [`composer.json`](https://github.com/middag-io/middag-php-wordpress/blob/main/composer.json), [`ci.yml`](https://github.com/middag-io/middag-php-wordpress/blob/main/.github/workflows/ci.yml)                                                                                                                                                                                                             |
| `middag-php-demo-standalone` | [`composer.json`](https://github.com/middag-io/middag-php-demo-standalone/blob/main/composer.json), [`ci.yml`](https://github.com/middag-io/middag-php-demo-standalone/blob/main/.github/workflows/ci.yml)                                                                                                                                                                                                 |
