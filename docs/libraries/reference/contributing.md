---
title: 'Contributing'
---

# Contributing

How to propose a change to the open-source MIDDAG PHP libraries. This page is the short path; the guide of each library has its commands and conventions, and holds if the two differ.

## What to expect

Issues and pull requests from outside MIDDAG are welcome and are handled on a best-effort basis: there is no response time and no commitment to accept a change ([Maintenance](./versioning-and-compatibility#maintenance)). For anything larger than a correction, open an issue first, so that you do not write code that cannot be merged.

## Security problems

**Do not open an issue, a discussion or a pull request.** Report it in private, as the [security policy](https://github.com/middag-io/.github/blob/main/SECURITY.md) says: by email, or with **Report a vulnerability** in the Security tab of the repository.

## Which repository

| Your change is about | Repository | Its guide |
| --- | --- | --- |
| The page contract and its schemas | [`middag-php-ui`](https://github.com/middag-io/middag-php-ui) | [`CONTRIBUTING.md`](https://github.com/middag-io/middag-php-ui/blob/main/CONTRIBUTING.md) |
| The framework, with no host | [`middag-php-framework`](https://github.com/middag-io/middag-php-framework) | [`CONTRIBUTING.md`](https://github.com/middag-io/middag-php-framework/blob/main/CONTRIBUTING.md) |
| What runs inside Moodle | [`middag-php-moodle`](https://github.com/middag-io/middag-php-moodle) | [`CONTRIBUTING.md`](https://github.com/middag-io/middag-php-moodle/blob/main/CONTRIBUTING.md) |
| What runs inside WordPress | [`middag-php-wordpress`](https://github.com/middag-io/middag-php-wordpress) | [`CONTRIBUTING.md`](https://github.com/middag-io/middag-php-wordpress/blob/main/CONTRIBUTING.md) |
| The example application | [`middag-php-demo-standalone`](https://github.com/middag-io/middag-php-demo-standalone) | [`CONTRIBUTING.md`](https://github.com/middag-io/middag-php-demo-standalone/blob/main/CONTRIBUTING.md) |
| A page of this site | [`docs-middag-dev`](https://github.com/middag-io/docs-middag-dev) | The [guide of the organization](https://github.com/middag-io/.github/blob/main/CONTRIBUTING.md) |

## From the idea to the pull request

1. Open an issue with the matching form, or find the one that exists.
2. Fork the repository and create a branch from `main`. Keep the pull request on one change.
3. Run the checks. In the five libraries they are `composer check` and `composer test`; an adapter also has an integration suite on the real host, which its guide explains.
4. Write the commits in the [Conventional Commits](https://www.conventionalcommits.org) format, with no `Co-Authored-By` trailer.
5. Open the pull request against `main` and fill in the template. The [required checks](./platform#required-checks-on-main) have to pass.

**A new feature may wait.** It merges only while the [release window](./versioning-and-compatibility#releases) of that library is open, and a breaking change waits for a MAJOR. The pull request stays open meanwhile.
