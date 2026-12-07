---
title: 'Documentation minimum'
---

# Documentation minimum

A library that is not documented is not delivered: a library cuts its release candidate only when its row below is complete. This page tracks the six items of the minimum level for each OSS library and for the two [boilerplates](./boilerplates). Each cell links the file that holds the item today, or says "pending" and names the batch of work that fills it.

The six items:

1. **What it is and for whom**: one paragraph on the entry page.
2. **Requirements and install**: supported versions and how to install.
3. **Upgrade**: the upgrade notes, which start at `2.0.0`.
4. **Public surface**: what is `@api`, or the rule that an untagged type is `@internal`, and where the reference is.
5. **Changelog** of the release.
6. **Help**: where to ask for help and where to report a problem or a vulnerability.

## Matrix

| Library                                         | 1. What it is                                                                  | 2. Requirements and install                                                           | 3. Upgrade                                       | 4. Public surface                                                                      | 5. Changelog                                                                                       | 6. Help                                                                              |
| ----------------------------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------- | ------------------------------------------------ | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `middag-io/ui`                                  | [ui overview](/framework/explanation/ui/overview#who-it-is-for)                | [ui overview](/framework/explanation/ui/overview#requirements-and-install)            | [UPGRADING.md](https://github.com/middag-io/middag-php-ui/blob/main/UPGRADING.md) | [ui overview](/framework/explanation/ui/overview#public-surface)                       | [ui overview](/framework/explanation/ui/overview#changelog-and-releases)                           | [ui overview](/framework/explanation/ui/overview#help)                               |
| `middag-io/framework`                           | [framework overview](/framework/explanation/overview#who-it-is-for)            | [framework overview](/framework/explanation/overview#requirements-and-install)        | [UPGRADING.md](https://github.com/middag-io/middag-php-framework/blob/main/UPGRADING.md) | [framework overview](/framework/explanation/overview#public-surface)                   | [framework overview](/framework/explanation/overview#changelog-and-releases)                       | [framework overview](/framework/explanation/overview#help)                           |
| `middag-io/moodle`                              | [Moodle adapter](/framework/reference/adapters/moodle/#what-it-is-and-who-it-is-for) | [Moodle adapter](/framework/reference/adapters/moodle/#requirements-and-install) | [UPGRADING.md](https://github.com/middag-io/middag-php-moodle/blob/main/UPGRADING.md) | [Moodle adapter](/framework/reference/adapters/moodle/#public-surface)                 | [Moodle adapter](/framework/reference/adapters/moodle/#changelog-decisions-and-help)               | [Moodle adapter](/framework/reference/adapters/moodle/#changelog-decisions-and-help) |
| `middag-io/wordpress`                           | [WordPress adapter](/framework/reference/adapters/wordpress/#who-it-is-for)    | [WordPress adapter](/framework/reference/adapters/wordpress/#requirements-and-install) | pending — filled by the WordPress docs batch     | [WordPress adapter](/framework/reference/adapters/wordpress/#public-surface)           | [WordPress adapter](/framework/reference/adapters/wordpress/#changelog-decisions-and-help)         | [WordPress adapter](/framework/reference/adapters/wordpress/#changelog-decisions-and-help) |
| `middag-io/demo-standalone`                     | [Demo application](/framework/reference/demo-standalone/#who-it-is-for)        | [Demo application](/framework/reference/demo-standalone/#requirements)                | pending — filled by the demo docs batch          | [Demo application](/framework/reference/demo-standalone/#public-surface)               | [Demo application](/framework/reference/demo-standalone/#changelog-and-help)                       | [Demo application](/framework/reference/demo-standalone/#changelog-and-help)         |
| `local_middagboilerplate` (Moodle boilerplate)  | [Boilerplates](./boilerplates#moodle-local_middagboilerplate)                  | [Boilerplates](./boilerplates#moodle-local_middagboilerplate)                         | pending — filled by the boilerplates docs batch  | pending — filled by the boilerplates docs batch                                        | pending — opens with the repository's publication                                                  | pending — filled by the boilerplates docs batch                                      |
| `wp-plugin-middag-boilerplate` (WordPress boilerplate) | [Boilerplates](./boilerplates#wordpress-wp-plugin-middag-boilerplate)   | [Boilerplates](./boilerplates#wordpress-wp-plugin-middag-boilerplate)                 | pending — filled by the boilerplates docs batch  | pending — filled by the boilerplates docs batch                                        | [CHANGELOG.md](https://github.com/middag-io/wp-plugin-middag-boilerplate/blob/main/CHANGELOG.md)   | pending — filled by the boilerplates docs batch                                      |

## Family pages

Each page below has one section per library, filled by that library's documentation batch:

- [Ports and host adapters](./ports-and-host-adapters)
- [Security defaults](./security-defaults)
- [Works like Symfony](./works-like-symfony)
- [Coming from Laravel](./coming-from-laravel)
- [Adapter capabilities](./adapter-capabilities)

## Positioning and evolution

What the MIDDAG Framework is for, and how the libraries evolve after `2.0.0`, is in [Open source and MIDDAG](/framework/explanation/overview#open-source-and-middag).
