---
title: 'Guards'
---

# Guards

The automated checks that keep the OSS libraries free of proprietary code and of host code where the design forbids it, and the shared CI gates that protect their public API and their releases. Related: [Architecture](/framework/explanation/architecture), [Platform](./platform), [Pre-PR Boundary Checklist](/framework/how-to/pre-pr-boundary-checklist).

## What is guarded

| Rule                                                                                         | Applies to                                     | Guard                                                                  |
| -------------------------------------------------------------------------------------------- | ---------------------------------------------- | ---------------------------------------------------------------------- |
| An OSS library never imports proprietary code (`middag-io/core`, any other internal or product namespace) | `framework`, `ui`, `moodle`, `wordpress`, `demo-standalone` | the cross-repository OSS purity job |
| `ui` has no runtime dependency other than PHP                                                | `ui`                                           | `ui` architecture test                                                 |
| No host vocabulary in `ui` code, docblocks or schemas                                        | `ui` (`src/` and `schema/`)                    | `ui` host-vocabulary architecture test (`tests/Architecture/HostVocabularyTest.php`) |
| No host namespace, global or function in the framework                                       | `framework`                                    | `composer check:portability` (dependency rules plus host-globals scan) |
| No host adapter directory inside the framework                                               | `framework`                                    | framework architecture test                                            |
| Each adapter talks to one host only                                                          | `moodle`, `wordpress`                          | each adapter's architecture tests (to be added)                        |
| The demo imports no host API                                                                 | `demo-standalone`                              | demo architecture test (to be added)                                   |
| A runtime package or an imported namespace stays inside the library's allowlist              | `ui`                                           | [`php-oss-purity-check`](#allowlist-purity-check)                      |
| An `@api` symbol does not break against the stable baseline                                  | `ui` (`bc-report` job)                         | the [`bc-check`](#backward-compatibility-check) input of `php-library-check` |
| No workflow change lands while a release is pending                                          | a library released by release-please           | the [release guards](#release-guards)                                  |

Rules:

- Every library has a `tests/Architecture/` suite that runs in its test step on every pull request. A new boundary rule lands with its test in the same change.
- A guard fails closed. A guard that finds nothing to scan (no libraries checked out, an empty path) fails; it never reports a skip as a pass.
- A guard scans comments and docblocks too, unless the page that states its rule says otherwise. The OSS purity job is a partial exception: type tags in docblocks are scanned; free-text comments are not ([OSS purity](#oss-purity)).
- No public repository names a proprietary namespace, in code, tests or scripts. Proprietary-import rules are checked only by the OSS purity job; library architecture tests check host rules.

## OSS purity

The purity job runs in the CI of the internal library that owns the purity command.

- It checks out the five public OSS libraries (`framework`, `ui`, `moodle`, `wordpress` and `demo-standalone`) at their `main` and runs the purity command over each.
- It fails closed. A library that is missing, a missing `src/` or a `src/` with no `.php` file fails the job; nothing is skipped.
- Type tags in docblocks are scanned; free-text comments are not. The scanned tags include `@var`, `@param`, `@return`, `@throws`, `@method`, `@property`, `@extends`, `@implements`, `@use` and `@mixin`, with their `@phpstan-` and `@psalm-` forms.
- It runs on every pull request to that library, on every push to its `main` and on a weekly schedule, so a change in an OSS library is caught even when that library does not change.
- The deny list covers every proprietary namespace, including product namespaces, in both the single- and the double-backslash forms of a fully qualified name.
- The deny list lives only in that library, which is private. No OSS library copies it into its own tests or scripts: a per-library copy would name proprietary namespaces in a public repository.
- A proprietary import in an OSS library is caught on the next push or scheduled run of the job, not on the library's own pull request.

## No host in `ui`

`middag-io/ui` describes a UI as data. It never knows the host, the transport or the renderer.

- `src/` and `schema/` carry no host vocabulary, in code, docblocks or schema text: no Moodle or WordPress API name, no host form engine, no host database global, no host capability call, no host file-area field and no host plugin convention.
- `ui` may carry a markup body produced downstream as opaque data (`RendererOutput::html()`, `RenderTarget::Html`). No `ui` contract produces markup. `html()` is not an exception to the boundary.
- The guard is the `ui` architecture test `tests/Architecture/HostVocabularyTest.php`. It scans `src/` and `schema/`, comments included, against a deny list of host vocabulary. The deny list allows `RenderTarget::Html` and the word `html`. It fails closed when a root has nothing to scan.
- A host-specific value travels as an opaque, host-neutral field that the adapter maps. A pending file upload is `FileValue::$uploadToken` (`?string`; `uploadToken` on the wire): `ui` and the client only carry it. Mapping it to the Moodle draft area is a duty of the Moodle host adapter, `middag-io/moodle`.
- The framework keeps its own `check:portability` scan, which skips comments because framework docblocks name hosts as examples.

## Shared CI gates

The gates below are components of [`middag-io/actions`](https://github.com/middag-io/actions). Each row links the release tag that introduced the gate and names the input that turns it on. A caller references a component by its major tag (for example `php-library-check-v1`) or pins the full commit SHA of a release tag.

| Gate                              | Component and tag                                                                                                              | Input                                         | Fails                                                                                       |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Backward-compatibility check      | `php-library-check`, [`php-library-check-v1.6.0`](https://github.com/middag-io/actions/releases/tag/php-library-check-v1.6.0) | `bc-check`, with `bc-baseline` and `bc-mode`  | an `@api` break, once the baseline is a stable release                                      |
| Library CI pipeline               | `.github/workflows/php-library-ci.yml`, [`php-library-check-v1.6.0`](https://github.com/middag-io/actions/releases/tag/php-library-check-v1.6.0) | the workflow inputs ([Platform](./platform#reusable-workflow)) | any enabled job, through `ci-required`                                     |
| Pipeline plan and gate            | `php-library-ci-check`, [`php-library-ci-check-v1.0.0`](https://github.com/middag-io/actions/releases/tag/php-library-ci-check-v1.0.0) | `mode` (`plan`, `changes`, `gate`)            | an invalid PHP matrix; a required job that failed, was cancelled or skipped while enabled  |
| Allowlist purity check            | `php-oss-purity-check`, [`php-oss-purity-check-v1.0.0`](https://github.com/middag-io/actions/releases/tag/php-oss-purity-check-v1.0.0) | `allowed-packages`, `allowed-namespaces`      | a runtime package or an imported namespace outside the allowlist; an empty allowlist       |
| Release guard 1: prevention       | `github-release-tag-pending-check`, [`github-release-tag-pending-check-v1.0.0`](https://github.com/middag-io/actions/releases/tag/github-release-tag-pending-check-v1.0.0) | `base-ref`; `release-tag-guard` in the workflow | a pull request that changes `.github/workflows/**` while a release tag is pending          |
| Release guard 2: detection        | `release-please`, [`release-please-v1.5.0`](https://github.com/middag-io/actions/releases/tag/release-please-v1.5.0)         | `check-blocked-releases` (default `true`)     | the release job, when a merged Release PR cannot get its release because a workflow changed |
| Version check                     | `php-version-family-check`, [`php-version-family-check-v1.4.0`](https://github.com/middag-io/actions/releases/tag/php-version-family-check-v1.4.0) | the release window variable ([Platform](./platform#ci)) | a commit type that the release window does not allow                                       |

`ui` calls the reusable workflow, with the allowlist purity check and release guard 1, plus a `schema-compat` job for its wire contract and a `bc-report` job outside its required check. The other libraries call `php-library-check` as a step of their own workflow and adopt the reusable workflow in their own CI changes ([recipe per library](./platform#recipe-per-library)); until then, their required checks are the ones their own workflow defines.

### Allowlist purity check

`php-oss-purity-check` states what a library may use, not what it may not: the component has no list of its own, and no proprietary name appears in the gate or in this page.

- `allowed-packages` lists the Composer packages the library may depend on at runtime, as globs on the whole package name (`vendor/package`, `vendor/*`). Every `require` entry of `composer.json` and every runtime `packages` entry of `composer.lock` must match; platform entries (`php`, `ext-*`, `lib-*`, `composer-*`) are ignored, and `require-dev` and `packages-dev` are not checked.
- Every `use` import and every fully qualified name in the PHP sources (`source-directories`, default `src, classes`) must be in the library's own namespace, a PHP namespace, or a namespace declared by the `autoload` of an allowed package in `composer.lock`. Global names (no namespace separator) are never checked.
- `allowed-namespaces` lists the namespaces of a host API that is not a Composer package (the classes of the host an adapter adapts). It allows those namespaces in the sources only; it never widens the `composer.json` and `composer.lock` checks.
- The scan reads code only: strings, heredocs, nowdocs and comments are skipped; attributes are code.
- `ui` has no runtime dependency, so its allowlist names only `middag-io/ui`: a new runtime package must be added to the list first.
- An empty `allowed-packages` fails. In the reusable workflow the purity job runs by default; `purity: false` is the only opt-out, and it is an explicit choice in the caller.

Unlike the cross-repository job in [OSS purity](#oss-purity), this check runs on the library's own pull request, so a dependency or import outside the allowlist is caught before it merges.

### Backward-compatibility check

The `bc-check` input of `php-library-check` runs `roave/backward-compatibility-check` between a baseline tag and the change, and keeps only the breaks of classes, interfaces, traits and enums tagged `@api` in the baseline sources.

- **Baseline.** `bc-baseline` empty reads the git tags (the checkout needs them: `fetch-depth: 0`). When the highest MAJOR among the tags has a stable release, the baseline is the highest stable tag of that MAJOR; otherwise it is the highest tag by semantic version precedence, so a MAJOR still in pre-release compares with its latest pre-release. An explicit `bc-baseline` overrides it.
- **Mode.** `bc-mode: auto` reports while the baseline is a pre-release (a break never fails the job) and blocks once the baseline is a stable release (any `@api` break fails the job). `report` and `block` force a mode. A failure of the tool itself fails the job in every mode.
- **Report.** The filtered report goes to the job summary; the outputs `bc-report`, `bc-baseline`, `bc-mode` and `bc-breaks` give the file, the resolved tag, the mode and the number of breaks.
- In the reusable workflow, `bc-check: true` adds the `bc-report` job, which is never part of `ci-required`. Requiring it is the caller's choice.

What counts as a break of the public API, and when one is allowed, is set by [Versioning and compatibility](./versioning-and-compatibility).

### Release guards

release-please creates a release with the merge commit of the Release PR as its target. Its App token has no `workflows` permission, so GitHub refuses the release when a workflow file that exists at that commit was modified, deleted or renamed on the branch after the Release PR merged. The release is not created and the Release PR stays labelled `autorelease: pending`. Two guards cover this window.

**Guard 1, prevention, in the pull request.** `github-release-tag-pending-check` derives the release tag of every package version in the release-please manifest at the tip of the base branch, the way release-please names it, and fails a pull request that changes any file under `.github/workflows/` while one of those tags does not exist yet. The checkout needs the history and the tags. In the reusable workflow this is the `release-tag-pending` job, on by default (`release-tag-guard`), and part of `ci-required`.

**Guard 2, detection, in the release job.** The `release-please` component, before it runs release-please, lists the merged Release PRs still labelled `autorelease: pending`, compares `.github/workflows` at each merge commit with the tip of the branch, and fails with an error that names the tag, the target commit, the changed workflow files and the recovery step. It catches a window that guard 1 could not prevent (a direct push, or a pull request opened before the Release PR merged). Turn it off with `check-blocked-releases: false`.

**Recovery.** A maintainer creates the release in the GitHub UI, or runs `gh release create <tag> --target <merge commit of the Release PR>` with their own token, then re-runs the release workflow. release-please finds the tag, labels the Release PR `autorelease: tagged` and continues. Until the tag exists, no further workflow change merges.

