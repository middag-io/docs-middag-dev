---
title: 'UI stack and design system'
---

# UI stack and design system

[UI-001](https://github.com/middag-io/middag-php-ui/blob/main/docs/decisions/UI-001-zero-dependency-contracts-package.md) records why the UI contracts are a separate, zero-dependency PHP package that describes UI and never renders it. [UI-003](https://github.com/middag-io/middag-php-ui/blob/main/docs/decisions/UI-003-first-party-client-stack.md) records that the first-party client that renders those contracts is React + TypeScript over Inertia, with ReUI (shadcn/ui, Radix UI and Tailwind CSS, MIT, copy-paste distribution) as the design system foundation. The PHP package [`middag-php-ui`](https://github.com/middag-io/middag-php-ui) owns transport-neutral page and block contracts; [`@middag-io/react`](https://github.com/middag-io/middag-react) owns the React renderer and components. A Moodle or WordPress adapter connects those pieces to its host.

| Concern | Current source |
| --- | --- |
| Package boundary decision | [UI-001](https://github.com/middag-io/middag-php-ui/blob/main/docs/decisions/UI-001-zero-dependency-contracts-package.md) |
| First-party client decision | [UI-003](https://github.com/middag-io/middag-php-ui/blob/main/docs/decisions/UI-003-first-party-client-stack.md) |
| PHP page and block contracts | [`middag-php-ui/src`](https://github.com/middag-io/middag-php-ui/tree/main/src) |
| React components and renderer | [`middag-react/src`](https://github.com/middag-io/middag-react/tree/main/src) |
| React setup and supported components | [`middag-react/docs`](https://github.com/middag-io/middag-react/tree/main/docs) |

At the 2026-11-04 review (`middag-react/main@56f72c697f79da42c4b811f272053a5d1e668c17`, package version 0.42.0), `@middag-io/react` declared React 19 and `@inertiajs/react` 3 as peer dependencies. Check the package version used by a product before selecting components or installation steps. Component inventory, bundle size, and third-party license terms belong to the current package and its dependencies; this page does not freeze those changing values.

## Visual vocabulary and design tokens

`middag-io/ui` names visual intent with a small set of enum values; it never names a colour or a size in pixels. `@middag-io/react` maps each value to a design-system token, a CSS custom property declared once and exposed as a Tailwind utility, so a theme that redefines the tokens restyles every page. Checked on 2026-12-15 against `middag-php-ui` `v2.0.0-rc.9` and `@middag-io/react` `v0.69.0`. A value the client does not know falls back as the last column says.

| Enum (`Shared/Enum/`) | Value | Client token or style | Unknown value |
| --- | --- | --- | --- |
| `Tone` | `neutral` | `muted`, `muted-foreground` | `neutral` |
| `Tone` | `info` | `info`, `info-subtle`, `info-text`, `info-foreground` | `neutral` |
| `Tone` | `success` | `success`, `success-subtle`, `success-text`, `success-foreground` | `neutral` |
| `Tone` | `warning` | `warning`, `warning-subtle`, `warning-text`, `warning-foreground` | `neutral` |
| `Tone` | `danger` | `destructive`, `destructive-subtle`, `destructive-text`, `destructive-foreground` | `neutral` |
| `Emphasis` | `subtle` | the tone's tinted pill: `<tone>-subtle` background, `<tone>-text` text | `subtle` |
| `Emphasis` | `strong` | the tone's solid fill: `<tone>` background, `<tone>-foreground` text | `subtle` |
| `ActionIntent` | `primary` | button `default` (`primary`) | `danger` |
| `ActionIntent` | `secondary` | button `outline` | `danger` |
| `ActionIntent` | `danger` | button `destructive` (`destructive`) | `danger` |
| `ActionIntent` | `ghost` | button `ghost` | `danger` |
| `ActionIntent` | `success`, `warning`, `info`, `link` | the block's default button variant | `danger` |
| `NotificationLevel` | `success`, `info`, `warning`, `error` | toast of the same level; `error` uses `destructive` | `info` |
| `DeltaDirection` | `positive`, `negative`, `neutral` | `success-text`, `destructive`, `muted-foreground` | inferred from the sign of the delta |
| `Size` (modal) | `xs`, `sm`, `md`, `lg`, `xl`, `full` | `sm`–`xl`: `--dialog-width-sm` to `--dialog-width-xl`; `xs`: Tailwind `max-w-sm`; `full`: `min(72rem, 100vw - 4rem)` | `md` |
| `Size` (panel) | `xs`, `sm`, `md`, `lg`, `xl`, `full` | 320, 384, 480, 640 and 800 px, `100vw` | the page's panel width |
| `ThemeMode` | `light`, `dark`, `system` | the `dark` class on `<html>`; `system` follows the host page's theme, then `prefers-color-scheme` | `system` |

An unknown `ActionIntent` is drawn as `danger` on purpose: an action the client cannot classify is treated as destructive, so it never looks safer than it is.

### Divergences under change

The crossing found five places where the vocabulary and the tokens do not line up. The changes are decided and wait for a confirmation of the UI and UX design before they start:

| Divergence | Decided change |
| --- | --- |
| `ActionIntent` `success`, `warning` and `info` have no button style of their own. | The client gains button variants on the `success`, `warning` and `info` roles. |
| `ActionIntent` `link` falls back to the block's default button, although the button has a `link` variant. | The client maps `link` to the `link` variant. |
| One role, three names: `Tone` `danger`, `NotificationLevel` `error`, and the design role `destructive`. | `NotificationLevel` `error` is renamed `danger` before `2.0.0`, in `middag-io/ui` and the client together. |
| `Size` `xs` and `full` of a modal, and every panel width, use fixed values outside the tokens. | The client adds dialog and panel width tokens for those sizes. |
| `DeltaDirection` `negative` uses `destructive`, where `Tone` `danger` text uses the contrast-tuned `destructive-text`. | The client uses `destructive-text`. |

## Client stack rationale

Why the first-party client is React + TypeScript with ReUI, and what that choice costs, is explained in [ui architecture](../../explanation/ui/architecture#why-the-first-party-client-is-react-and-reui). The wire contract does not depend on that choice: another renderer can consume the same JSON; see [UI wire contract](./wire-contract).
