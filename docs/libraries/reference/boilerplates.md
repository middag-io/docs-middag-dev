---
title: 'Boilerplates'
---

# Boilerplates

Two starter plugins show the OSS libraries composed into a real plugin on one host each. Neither is a library: they have no public surface of their own, and you can follow all of one, take a single layer, or ignore the parts you do not need. The goal for both is to depend only on public packages; the CI of each gains a purity check that fails on any proprietary package, binary or namespace before its release. Related: [Documentation minimum](./documentation-minimum), [PHP Libraries](../).

## Moodle: `local_middagboilerplate`

A Moodle plugin (GPL-3.0-or-later) that proves what a plugin gets from the public packages alone:

- A React page through Inertia: a page contract built with `middag-io/ui`, sent as an Inertia response by `middag-io/moodle` on top of `middag-io/framework`, and rendered by `@middag-io/react`.
- Database tables declared as `#[Table]` classes, checked against a `db/install.xml` maintained with the Moodle XMLDB editor.
- A render check in CI on Moodle 4.5 and 5.3 that validates the page contract and the shared props against the schemas shipped with `middag-io/ui`. It is also a release gate for `middag-io/ui`.

It is a host plugin: it boots the Moodle adapter for its own component, so install it as the only host plugin of the site.

To start:

1. Put the plugin in `local/middagboilerplate` of a Moodle 4.5 to 5.3 site (PHP 8.3 on 4.5, PHP 8.4 on 5.x).
2. In that directory, run `composer install --no-dev`, then `npm ci && npm run build` inside `ui/`.
3. Run the Moodle upgrade, then open `/local/middagboilerplate/index.php` as a logged-in user.

Repository: [`middag-io/moodle-local_middagboilerplate`](https://github.com/middag-io/moodle-local_middagboilerplate). The README there has the quickstart, the coexistence rules and the release flow.

## WordPress: `wp-plugin-middag-boilerplate`

An installable, testable reference for a WordPress plugin. It composes `middag-io/framework`, `middag-io/wordpress`, `middag-io/ui` and `@middag-io/react` end to end, with a small Widget domain:

- A domain layer with no WordPress code, persisted in its own table through the framework's repository base.
- A REST API, and two admin pages under one menu: an Inertia/React page built from a page contract, and a native WordPress settings page.
- A smoke test against a real WordPress and database, run in CI on WordPress 7.0 and 7.1.

To start:

1. Run `composer create-project middag-io/wp-boilerplate my-plugin`. The initializer rewrites the plugin identity (slug, namespace, prefix, name and package) and then deletes itself.
2. Run `composer install` if you cloned the repository instead, then `npm install` and `npm run build:wp` inside `ui/`.
3. Activate the plugin in wp-admin. It needs PHP 8.3 or newer.

Repository: [`middag-io/wp-plugin-middag-boilerplate`](https://github.com/middag-io/wp-plugin-middag-boilerplate). The README there has the full installation, the identity table and the layer rules.

## Upgrade, public surface and help

These apply to both boilerplates:

- **Upgrade.** There is no upgrade path into a plugin. A plugin created from a boilerplate owns its copy and never pulls a later boilerplate release. Each boilerplate's `CHANGELOG.md` lists what changed between its releases, for a plugin that wants to port a change by hand. The libraries a plugin depends on are upgraded through Composer and npm, following their own upgrade notes.
- **Public surface.** None. A boilerplate is a starting point, not a dependency: no type in it is `@api`, and a later release may change any of it.
- **Changelog.** [`CHANGELOG.md`](https://github.com/middag-io/moodle-local_middagboilerplate/blob/main/CHANGELOG.md) of the Moodle boilerplate and [`CHANGELOG.md`](https://github.com/middag-io/wp-plugin-middag-boilerplate/blob/main/CHANGELOG.md) of the WordPress boilerplate, both maintained by release-please from Conventional Commits.
- **Help.** Questions about the boilerplates and the open source libraries go to opensource@middag.io. A vulnerability is reported as each repository's `SECURITY.md` says ([Moodle](https://github.com/middag-io/moodle-local_middagboilerplate/blob/main/SECURITY.md), [WordPress](https://github.com/middag-io/wp-plugin-middag-boilerplate/blob/main/SECURITY.md)), never in a public issue.
