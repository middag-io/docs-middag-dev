---
title: 'Security defaults'
---

# Security defaults

What each library does safely without configuration, and what stays the application's decision. Each library fills only its own section. Related: [Documentation minimum](./documentation-minimum), [PHP Libraries](../).

## ui

`middag-io/ui` builds data and renders nothing, so its defaults are about what reaches the wire. The normative text is the Security section of [`API-STABILITY.md`](https://github.com/middag-io/middag-php-ui/blob/main/API-STABILITY.md#security).

| Default | What `ui` does | What stays with the host and the client |
| ------- | -------------- | --------------------------------------- |
| Unsafe URL schemes | Every URL field of the contract refuses `javascript:`, `data:` and `vbscript:` with an `InvalidArgumentException`, ignoring case, whitespace and control characters. Loose block data is checked at any depth. Proven by `tests/Architecture/UrlSchemeGuardTest.php`, which fails when a URL key of the schema has no guard. | Which other schemes and hosts a link may point to. The guard refuses what is unsafe; it is not an allow-list. See [URL fields](/framework/reference/ui/wire-contract#url-fields). |
| Escaping | None: text, labels and flash messages are data, carried as given. | The client escapes every string when it renders it, and host templates escape what they print. |
| `markdown_panel` content | Carried unchanged; the client renders it as HTML. | The caller passes only trusted content, unless the client renderer sanitizes it. |
| Rich text values | Carried as an HTML string. | The host sanitizes it when it stores it and when it outputs it; the client never injects the received HTML. |
| Authorization | `capability` is an opaque token; `ui` checks nothing. | The host adapter maps the token to its permission check and filters what the user may see. |
| CSRF | `csrfToken` is a shared prop slot only. | The framework or the host adapter issues and verifies the token. |
| Validation | `FieldConstraints` and the `validation` prop are client hints; `ui` validates nothing. | The server validates every submission on its own terms. |

## framework

`middag-io/framework`: pending — filled by the framework docs batch.

## Moodle adapter

`middag-io/moodle`: pending — filled by the Moodle adapter docs batch.

## WordPress adapter

`middag-io/wordpress`: pending — filled by the WordPress adapter docs batch.

## Demo application

`middag-io/demo-standalone`: pending — filled by the demo docs batch.
