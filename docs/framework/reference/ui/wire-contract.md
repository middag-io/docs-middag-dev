---
title: 'UI wire contract'
---

# UI wire contract

This page describes the JSON that [`middag-php-ui`](https://github.com/middag-io/middag-php-ui) emits and that a client renderer consumes. [UI-002](https://github.com/middag-io/middag-php-ui/blob/main/docs/decisions/UI-002-page-contract-composition-model.md) records why there is one versioned contract published as schema; this page is the specification.

## Envelopes and version

Two envelopes go on the wire. Both implement [`ContractEnvelopeInterface`](https://github.com/middag-io/middag-php-ui/blob/main/src/Envelope/Contract/ContractEnvelopeInterface.php), which holds the single `VERSION` constant (currently `'2'`). Each serialized envelope carries it as `version`, so a full page and a partial update can never disagree on the contract version. The same value is the `x-contract-version` of every schema bundle, including the shared props bundle described in [Shared props](#shared-props).

| Envelope | Use | Required keys | Optional keys |
| --- | --- | --- | --- |
| [`PageContract`](https://github.com/middag-io/middag-php-ui/blob/main/src/Page/PageContract.php) | A full page render. | `version`, `shell`, `page`, `layout` | `notifications`, `entities`, `help`, `inspector` |
| [`Fragment`](https://github.com/middag-io/middag-php-ui/blob/main/src/Region/Fragment.php) | A partial slice when the client already owns the page. | `version`, `kind` | `payload`, `notifications`, `customType` |

Optional keys are omitted from the JSON when they are empty, so adding an optional capability does not change the wire shape of payloads that do not use it.

## Page contract layers

A `PageContract` is built from five layers:

| Layer | Key | Carries |
| --- | --- | --- |
| Shell | `shell` | The macro frame of the experience, as a string. `PageBuilder` defaults to `product`, the default application frame every client registers; the default is part of the wire contract. |
| Page | `page` (`PageMeta`) | Screen identity: key, title, subtitle, breadcrumbs and global actions. |
| Layout | `layout.template` | The structural template, as a string. `PageBuilder` defaults to `stack`; `CrudBuilder` uses `stack`, and `sidebar` for `show`, with the regions `main` and `aside`. |
| Regions | `layout.regions` | Named slots, each an ordered list of blocks. `CrudBuilder` uses `content`, and `main` plus `aside` for `show`. |
| Blocks | `BlockDescriptor` | A typed widget: `type`, `key`, `data`, with optional `variant`, `title`, `subtitle`, `actions`, `meta`, `poll`, `deferred` and `remember`. |

`entities` maps an entity type to a route pattern; blocks resolve entity references against it. `{id}` in a pattern is the placeholder for the entity id, for example `{"user": "/users/{id}"}`. `PageBuilder::entities()` and `CrudBuilder::entities()` set the map, and each pattern goes through the [URL scheme guard](#url-fields) when it is set. The map must have string keys: a list such as `['/users/{id}']` would serialize as a JSON array, so it is rejected.

Every named block constructor of `BlockBuilder`, `RegionBuilder` and `RegionBuilderInterface` takes an optional last parameter `title` (a string or a [`Translatable`](#opaque-data)), which fills the block `title`. The generic `block()` takes no `title`.

`help` (`{title, body, learnMore?}`) and `inspector` (an [`InspectorDescriptor`](https://github.com/middag-io/middag-php-ui/blob/main/src/Inspector/InspectorDescriptor.php): `endpoint`, a `width` in pixels and an optional `poll`) carry the page help and the inspector; `PageBuilder::build()` fills them from `help()` and `inspector()`.

The contract has no `resources` key and carries no feature flags or branding. Identity, capabilities, theme and locale travel in the [shared props](#shared-props) only. After `shell`, `page` and `layout`, the `PageContract` constructor takes `notifications`, `entities`, `help` and `inspector`, all optional; pass them by name.

### Open vocabulary

Shell names, layout templates, region names and block types are plain strings in PHP and in the schema. The package does not enumerate them: the client's registry decides which values it can render. [`BlockBuilder`](https://github.com/middag-io/middag-php-ui/blob/main/src/Block/BlockBuilder.php) and [`RegionBuilder`](https://github.com/middag-io/middag-php-ui/blob/main/src/Region/RegionBuilder.php) ship named constructors for the standard block types (`dense_table`, `form_panel`, `detail_panel`, `metric_card`, `empty_state`, `status_strip`, `activity_timeline`, `markdown_panel`, `card_grid`, `action_grid`, `link_list`, `chart`, `tabs`). `RegionBuilder::block()` emits any other type, and the same contract carries standard and custom blocks the same way. Tables and forms are blocks (`dense_table`, `form_panel`), not per-screen code; see [Tables and forms](#tables-and-forms).

### Block hints

`deferred: true` marks a block whose data the client fetches after the first render. `remember: true` marks a block whose local UI state the client restores on back and forward navigation. Both are omitted when false and are renderer-neutral hints: a client that does not support one renders the block as usual. The first-party client reads the lazy-loading keys from `meta`: `meta.lazyProp` names the page prop that carries the block's data, `meta.whenVisible` fetches it when the block scrolls into view, and `meta.buffer` sets how many pixels before the viewport the fetch starts.

## Tables and forms

### Tables

A `dense_table` block carries a table definition plus the current page of rows. [`TableConfig`](https://github.com/middag-io/middag-php-ui/blob/main/src/Table/TableConfig.php) (built by [`TableBuilder`](https://github.com/middag-io/middag-php-ui/blob/main/src/Table/TableBuilder.php), or by `CrudBuilder` for an L1/L2 index page) serializes:

| Key | Value object | Carries |
| --- | --- | --- |
| `columns` | [`Column`](https://github.com/middag-io/middag-php-ui/blob/main/src/Table/Column.php) | `key`, `label`, `sortable`, `searchable`, a `format` (`ValueFormat`), optional `formatOptions`, `options` and a cell `variant` (`ColumnVariant`, see [optional capabilities](./composition-levels-and-capabilities#optional-capabilities-in-the-php-contract)). |
| `filters` | [`FilterDefinition`](https://github.com/middag-io/middag-php-ui/blob/main/src/Table/FilterDefinition.php) | `key`, `label`, a control `type` (`FilterType`: `select`, `text`, `date`, `date_range`, `boolean`, `number_range`), and optional `options`, `placeholder` and `default`. |
| `rowActions` | `Action` | Per-row actions; their targets use an `{id}` placeholder for the row. |
| `bulkActions` | `Action` | Actions applied to the selected rows. |
| `options` | [`TableDisplayOptions`](https://github.com/middag-io/middag-php-ui/blob/main/src/Table/TableDisplayOptions.php) | `perPage` (default 25), optional `sortColumn`, `sortDirection` (default `desc`), `selectable` and `searchable`. |

`CrudBuilder` merges this configuration with `rows` and a [`Pagination`](https://github.com/middag-io/middag-php-ui/blob/main/src/Table/Pagination.php) (`page`, `perPage`, `total`, `lastPage`; `Pagination::of()` derives `lastPage`) into the block `data`. The contract declares which columns sort and search and which filters exist; the server applies sorting, filtering and pagination and sends the resulting page. `CrudBuilder` turns `selectable` on when bulk actions are configured and `searchable` on when any column is searchable. The block `meta` bag can ask the client to sort, filter and paginate the supplied rows itself (`clientSide`); `meta` is passthrough, so the client decides which keys it reads.

The `dense_table` block `data` is validated by the `DenseTableBlockData` payload (`columns` and `rows` required; `pagination`, `sort`, `filters`, `rowActions`, `bulkActions`, `rowHref`, `emptyState`, `searchPlaceholder`, `options`, `saveViewAction` and `saveViewActive` optional); see [Block data](#block-data). `TableConfig`, `TableDisplayOptions`, `FilterDefinition`, `Pagination` and `Column` are registered in the schema bundles as the PHP-side shapes.

### Forms

A `form_panel` block carries `action`, a lowercase `method`, a `schema` (a list of form schema nodes), `values`, `errors` and `meta`; `BlockBuilder::formPanel()` defaults `errors` to an empty object and `meta.validation` to `both`, and adds `steps` and `multiStep` for a multi-step form. Multi-step forms are outside the support promise: the first-party client does not render `steps` or `multiStep`, and `FormStep` is `@internal`. Each `schema` entry is a [`FormSchemaNodeInterface`](https://github.com/middag-io/middag-php-ui/blob/main/src/Form/Contract/FormSchemaNodeInterface.php) value object (`FormFieldNode`, `FormGroupNode`, `FormSectionNode`, `FormHeaderNode`), serialized by the builder; a loose array raises a `TypeError`. A file field's value is a [`FileValue`](https://github.com/middag-io/middag-php-ui/blob/main/src/Form/FileValue.php) (or a list of them), on the wire either a bare URL or an object with `url` and optional `name`, `size`, `type`, `id` and `uploadToken`. `uploadToken` is a string: an opaque reference to a pending upload, issued by the host's upload endpoint and sent back with the form. It is not the file id (`id`). `ui` and the client only carry it; the host adapter maps it to its own storage.

The `size` of a `FileValue` is a byte count (an integer), not a [`Size`](#visual-vocabularies).

### Field value formats

The value of a field travels in the `form_panel` `values` map, under the field `key`. Most components carry the plain value the user typed or picked. These have a fixed format:

| Component | Value | Empty |
| --- | --- | --- |
| `richtext` | An HTML fragment, as a string. The client never injects the received HTML; the host sanitizes it when it stores it and when it outputs it. | `''` |
| `time` | A 24-hour `HH:mm` string (a producer may send `HH:mm:ss`). No date and no time zone. | `''` |
| `autocomplete` | One string, the value of one of `props.options`. No free text and no remote search (that is `entity_picker`); a value outside the options is kept and shown as is. | `''` |
| `duration` | Whole seconds, an integer `>= 0`. `props.units` (a non-empty list) and `props.defaultUnit` are unit sizes in seconds, each an integer `>= 1`, for example `[60, 3600, 86400]` and `60`. | `null` |

The `props` of a `date` or `datetime` field may carry `min`, `max` and `step` in the format of the native input. For `date`, `min` and `max` are ISO dates (`YYYY-MM-DD`) and `step` is a whole number of days; for `datetime`, they are ISO local date-times without a zone (`YYYY-MM-DDTHH:MM` or `YYYY-MM-DDTHH:MM:SS`) and `step` is in seconds. `FormFieldNode` throws `InvalidArgumentException` on a hint out of that format, the year 0000, a non-finite or non-positive step, a fractional step on `date` and a `min` after `max`. The schema is looser than that check: it accepts either bound form and any positive step on both components. Like `FieldConstraints`, they are hints for the client: the server validates the submission. See [Form field rules](https://github.com/middag-io/middag-php-ui/blob/main/API-STABILITY.md#form-field-rules).

### Submission and validation

- An optional field left empty is sent as `null` or omitted, never as `''` in JSON. An implementation of [`FormInterface`](https://github.com/middag-io/middag-php-ui/blob/main/src/Form/Contract/FormInterface.php) reads a missing key and `null` the same way.
- `FormInterface::validated()` returns only the keys the form schema declares, flattened across sections and groups. A key the payload carried and the schema does not declare is never returned.
- [`FieldConstraints`](https://github.com/middag-io/middag-php-ui/blob/main/src/Form/FieldConstraints.php) (`required`, `min`, `max`, `minLength`, `maxLength`, `pattern`, `step`) are HTML5-style hints for the client. They do not map the constraints of any server-side validator, and `ui` validates nothing: the server validates the submission on its own terms.
- A `pattern`, in `FieldConstraints` and in the `validation` prop of a field ([`FormFieldValidation`](https://github.com/middag-io/middag-php-ui/blob/main/src/Form/FormFieldValidation.php)), is a regular expression without delimiters or flags, written in the common ECMAScript/PCRE subset: the same rule as the `matches` operator of a [condition](#conditions). The client tests it against the whole field value. A pattern with delimiters or flags, such as `/^a$/i`, is not part of the contract.

### Conditions

A field shows, hides or enables itself with a [`FormCondition`](https://github.com/middag-io/middag-php-ui/blob/main/src/Form/FormCondition.php): `{field, operator, value}`, all three required. `operator` takes every value of the server-side `ConditionOperator`, so a condition built on the server keeps its operator on the client:

| Operator | `value` |
| --- | --- |
| `equals`, `not_equals` | The string to compare with. |
| `in`, `not_in` | A list of strings. |
| `gt`, `gte`, `lt`, `lte` | A numeric string; the client compares both sides as numbers. |
| `truthy`, `falsy`, `exists`, `empty` | No operand: the server sends `""` and the client ignores it. |
| `matches` | An ECMAScript-compatible regular expression pattern, without delimiters or flags. |

Every field prop key is camelCase. A field's props carry its conditions under `visibleWhen`, `hiddenWhen`, `requiredWhen` and `disabledWhen`; a conditional row action carries `visibleWhen`, `disabledWhen`, `loadingWhen` and `disabledReasonField`.

`value` is a string or a list of strings, so a server value of another type is sent as a string. As on the PHP server, a field value is falsy when PHP casts it to `false` (`null`, `false`, `0`, `0.0`, `'0'`, `''` or `[]`) and truthy otherwise, and it is empty when it is `null`, `''` or `[]`. The operator set is a closed control enum: it grows only in a MAJOR.

The form DSL itself lives in the framework. A host renderer that cannot consume the JSON implements [`FormRendererInterface`](https://github.com/middag-io/middag-php-ui/blob/main/src/Form/Contract/FormRendererInterface.php), which returns a `RendererOutput` for one `RenderTarget`; those renderers live in the framework and the host adapters, not in this package.

## Fragments and mutation results

These shapes are provisional: `Fragment`, `RegionUpdate`, `ActionResult`, `FragmentKind` and `RegionUpdateMode` have no reader in a first-party client yet, so they are outside the support promise and may change or be removed in any release, including a MINOR. Their `$defs` start with `Provisional:`, and the PHP types are `@internal`. See [Provisional wire shapes](https://github.com/middag-io/middag-php-ui/blob/main/API-STABILITY.md#provisional-wire-shapes).

[`FragmentKind`](https://github.com/middag-io/middag-php-ui/blob/main/src/Shared/Enum/FragmentKind.php) tells the client how to route a fragment: `block`, `region`, `table`, `form`, `detail`, `inspector`, `notifications` or `custom`. A `custom` fragment also carries `customType`, so a host can ship its own payload kind without widening the enum. A `notifications` fragment has no payload. Fragments reuse the page value objects; they introduce no new data shapes.

A `region` fragment carries a [`RegionUpdate`](https://github.com/middag-io/middag-php-ui/blob/main/src/Region/RegionUpdate.php) with a mode from `RegionUpdateMode`: `replace`, `append`, `prepend` and `update` read `blocks`; `remove` reads `keys`.

[`ActionResult`](https://github.com/middag-io/middag-php-ui/blob/main/src/Action/ActionResult.php) is the server's answer to a mutation. It carries `success`, notifications, an optional redirect, validation errors keyed by field (a [`FormErrors`](#form-errors) map; the reserved `_` key holds form-level errors), and two ways to update the view: `refreshBlocks` lists block keys the client re-fetches (pull), and `fragments` carries ready pieces to swap in (push).

## Actions

An [`Action`](https://github.com/middag-io/middag-php-ui/blob/main/src/Action/Action.php) requires `id`, `label`, `target` and `intent` (an [`ActionIntent`](#visual-vocabularies)), and has the optional `icon`, `confirmation`, `capability` and the flags `disabled` and `loading` (emitted only when true). [`ActionTarget`](https://github.com/middag-io/middag-php-ui/blob/main/src/Action/ActionTarget.php) is discriminated by `kind`; each branch carries only its own keys:

| Kind | Carries |
| --- | --- |
| `link` | `href`, optionally `external` |
| `route` | a host-named `route` and its `params`, resolved by the client |
| `request` | an HTTP mutation: `endpoint` and `method` (`HttpMethod`: `get`, `post`, `put`, `patch`, `delete`) |
| `panel` | an optional `size`; opens the page's editable panel for the acting row, with its data from the page `editablePanel` |
| `modal` | `blocks` (the modal body, the same block descriptors a region takes), an optional `title` and an optional `size` |

A `modal` carries content, not a destination: the reader stays where they were. A body that earns a URL of its own is a page, reached with `link`. The `size` of a `panel` or `modal` target is a [`Size`](#visual-vocabularies) request. For a `panel`, the action's `size`, when present, prevails over the editable panel `width` for that action; without it, the drawer uses that width.

A [`Confirmation`](https://github.com/middag-io/middag-php-ui/blob/main/src/Action/Confirmation.php) asks the user before the action runs: `title` and `message` are required, `confirmLabel` and `cancelLabel` are optional, and an optional `intent` (`ActionIntent`) sets the emphasis of the confirm control. Without `intent`, the dialog is neutral.

## Opaque data

The contract carries authorization and translation as data and never resolves them:

- **Authorization.** `Action`, `NavigationNode` and `CrudBuilder` accept a `capability` string. It is an opaque token that the host adapter maps to its own permission check. The tokens the current user holds travel as a list of strings in the `auth` slot of the [shared props](#shared-props) (`SharedAuth.capabilities`).
- **Translation.** [`Translatable`](https://github.com/middag-io/middag-php-ui/blob/main/src/Shared/ValueObject/Translatable.php) serializes a `key`, a host i18n `domain` and optional `params`. The client resolves it with the host's i18n tool. `params` is keyed by the bare placeholder name, without delimiter: `count`, never `%count%` or `{{ count }}`. The client puts its own delimiter around the name when it interpolates. Entity data stays a plain string; the client tells the two apart by type (object to resolve, string to print).

Navigation is built through [`NavigationRegistryInterface`](https://github.com/middag-io/middag-php-ui/blob/main/src/Navigation/Contract/NavigationRegistryInterface.php): modules register groups, sections and items during boot, and the registry filters by capability and serializes the tree for the client. Hosts register against the registry instead of exposing their own navigation callbacks. `build()` returns a [`NavigationTree`](#navigation-tree) value object. See [Navigation registry](#navigation-registry) for what each registration takes.

## Page props

`schema/page-props.json` publishes the props of a page response, root `PageProps`, as `PageBuilder::toProps()` and `CrudBuilder::toProps()` return them: `contract` (required, the `PageContract`), plus `overlay`, `help`, `inspector` and `editablePanel`. The open-source client renders `overlay`; `help` and `inspector` are the open layer that carries data to a commercial client, and `editablePanel` carries the page-level editable panel config. The open-source client exports the panel components, but none of its shells mounts them, so a shell that does renders the panel. The root is open, so a host can merge its own props into the same object; the typed slots stay strict.

## Shared props

[`SharedProps`](https://github.com/middag-io/middag-php-ui/blob/main/src/Shared/ValueObject/SharedProps.php) describes the props shared with every page, next to the page contract. It is the root of its own schema bundle, `shared-props.json`. The root is open (`additionalProperties: true`), so hosts and products can add their own keys, such as `middag.*`; the typed slots stay strict. Every slot is optional. A slot left `null` is omitted from the wire, except `scope`, which is always emitted.

| Slot | Type | Carries |
| --- | --- | --- |
| `auth` | [`SharedAuth`](https://github.com/middag-io/middag-php-ui/blob/main/src/Shared/ValueObject/SharedAuth.php) | The authenticated user, as one flat object: the `Identity` keys `id` (string), `name`, and optional `email`, `avatarUrl` and `roles` (a list of strings, omitted when empty); then `capabilities` (a list of strings, always emitted) and an optional `logoutUrl`. `id`, `name` and `capabilities` are required. |
| `theme` | [`SharedTheme`](https://github.com/middag-io/middag-php-ui/blob/main/src/Shared/ValueObject/SharedTheme.php) | An optional `appearance` (`ThemeMode`: `light`, `dark`, `system`) and `strings`, a map of string overrides for the client, always emitted and `{}` when empty. |
| `flash` | [`FlashMessages`](https://github.com/middag-io/middag-php-ui/blob/main/src/Shared/ValueObject/FlashMessages.php) | One-shot messages for the next render: a map from level to a non-empty list of strings, for example `{"success": ["Saved."]}`. The only levels are `success`, `error`, `info` and `warning`; a level never carries a bare string. |
| `errors` | [`FormErrors`](#form-errors) or [`FormErrorBags`](#error-bags) | The validation errors of the current request. |
| `csrfToken` | string | A CSRF token. |
| `locale` | string | The current locale. |
| `scope` | object | An open object that describes the current scope. Always emitted, `{}` when empty. |
| `navigation` | [`NavigationTree`](#navigation-tree) | The navigation payload. |

`ui` defines these shapes only. Which values a host puts in each slot is up to the host adapter.

`FlashMessages` emits only the levels that carry text: an item that is not a string, or is empty or whitespace-only, is dropped, a level left with no item is omitted, and an empty set serializes to `{}`. `FlashMessages::fromArray()` takes the array a session flash bag returns for all levels (`array<string, list<string>>`) as it is. It drops keys other than the four levels and a level that is not an array, and it reindexes each level in order; none of this is rejected. The text is data: `ui` neither interprets nor escapes it, and the client escapes it on render.

Every shared prop key is camelCase. A host-defined key may be namespaced with dots, such as `middag.example`; the schema checks the key names with `propertyNames`.

### Navigation tree

[`NavigationTree`](https://github.com/middag-io/middag-php-ui/blob/main/src/Navigation/NavigationTree.php) always emits its three keys:

| Key | Carries |
| --- | --- |
| `tree` | The main list of [`NavigationNode`](https://github.com/middag-io/middag-php-ui/blob/main/src/Navigation/NavigationNode.php). |
| `activeKey` | The dot-notation key of the active node. The empty string `''` means that no node is active. |
| `footer` | The secondary list of `NavigationNode`, shown at the bottom. |

The constructor rejects a `tree` or `footer` that is not a list of `NavigationNode`. A `NavigationNode` requires `key` and `label` (a string or a [`Translatable`](#opaque-data)) and has the optional `icon`, `href`, `badge`, `children` and the flags `active`, `drilldown`, `collapsible` and `defaultOpen` (emitted only when true). It also has four optional fields, each omitted when unset: `entityType` (a string), `badgeEmphasis` (an [`Emphasis`](#visual-vocabularies): how strongly the badge stands out), `tone` (a [`Tone`](#visual-vocabularies): the semantic colour of the node) and `target` (an HTML link target, such as `_blank`). The constructor rejects an `href` whose scheme is `javascript:`, `data:` or `vbscript:` with an `InvalidArgumentException`, as every [URL field](#url-fields) does.

### Navigation registry

The registry takes what a `NavigationNode` carries:

| Method | Registers | Takes |
| --- | --- | --- |
| `group()` | A top-level group | `key`, `label`, and the optional `icon`, `weight` (default `50`), `entityType`, `badgeEmphasis` (`?Emphasis`) and `tone` (`?Tone`) |
| `section()` | A section in a group (`{group}.{section}`) | The same parameters as `group()` |
| `item()` | A leaf item in a section (`{group}.{section}.{item}`) | `key`, `label`, a nullable `route`, and the optional `routeParams`, `icon`, `weight`, `entityType`, `badgeEmphasis`, `tone`, `target` and `href` |

A label is a string or a `Translatable`, stored as given: the registry never translates it, and a `Translatable` reaches the client as `{key, domain, params?}`. An item has exactly one destination: a `route`, which the host resolves to a URL, or an external `href`, which the registry uses as given. An `href` must be an absolute URL that starts with a lowercase `http://` or `https://`, with a non-empty host and no whitespace or control characters, and it takes no `routeParams`. An item without a route is never marked active.

```php
$registry->group('audience', Translatable::of('nav.audience', 'app'), icon: 'users', tone: Tone::Info)
    ->section('audience.segments', 'Segments')
    ->item('audience.segments.index', 'All segments', 'segments.index')
    ->item('audience.segments.review', 'To review', 'segments.review', badgeEmphasis: Emphasis::Strong, tone: Tone::Warning)
    ->item('audience.segments.docs', 'Docs', null, href: 'https://docs.example', target: '_blank');
```

`Tone` and `Emphasis` are the enums under `Middag\Ui\Shared\Enum`. The registry also has `capability()`, `collapsible()`, `drilldown()` and `badge()` (a closure that resolves the badge value when the tree is built), which act on a registered node.

`NavigationRegistryInterface` is an implementable contract: its method signatures, including parameter names, are frozen for 2.x. An implementation must use the interface's parameter names, so named arguments work against any implementation.

### Form errors

[`FormErrors`](https://github.com/middag-io/middag-php-ui/blob/main/src/Form/FormErrors.php) maps a field name to a [`FieldError`](https://github.com/middag-io/middag-php-ui/blob/main/src/Form/FieldError.php). A `FieldError` is one of:

- a message, as a string;
- a [`FieldMessage`](https://github.com/middag-io/middag-php-ui/blob/main/src/Form/FieldMessage.php): `{message, key, domain, params?}`;
- a list whose entries are strings or `FieldMessage` objects.

A `FieldMessage` carries the message the server already resolved (`message`, which the client can print as is) next to the translation `key`, the host i18n `domain` and the placeholder `params`, so a client that owns the translations can render the message in the user's language. `params` is a map keyed by the bare placeholder name, without delimiter (`count`, not `%count%` or `{{ count }}`), and is omitted when empty; a non-empty list is rejected. Clients must accept the object form.

The reserved key `_` carries errors for the whole form, and dotted keys such as `address.zip` target nested fields. The map always serializes as a JSON object: an empty set is `{}`, and numeric field names such as `0` and `1` stay object keys. The same shape types the `errors` of the shared props and of an `ActionResult`; `ActionResult` omits `errors` when there are none.

### Error bags

[`FormErrorBags`](https://github.com/middag-io/middag-php-ui/blob/main/src/Form/FormErrorBags.php) maps a bag name to a `FormErrors`. The `errors` shared prop carries it instead of a flat `FormErrors` when the request named an error bag with the `X-Inertia-Error-Bag` header, so several forms on one page keep their errors apart. Bag names must not be empty, and the map always serializes as a JSON object.

The wire does not say which of the two shapes it carries. The client that sent the header reads `errors[bag]`, and any other client reads the map as flat. In the schema, the `errors` slot is `anyOf [FormErrors, FormErrorBags]`.

### URL fields

Every URL field of the contract refuses the `javascript:`, `data:` and `vbscript:` schemes. The builder or value object that receives the URL throws an `InvalidArgumentException`, so an unsafe URL never reaches the wire. URL fields are:

- the keys `href`, `url` and `endpoint`, and any key that ends in `Href`, `Url` or `Endpoint` (such as `rowHref`, `loadMoreHref`, `ctaHref`, `avatarUrl`, `logoutUrl`, `lottieUrl`);
- `redirect` and `learnMore`;
- the route patterns of `entities`.

Loose block data is checked at any depth when the block is built, through the block and the region builders alike. The check ignores case, whitespace and control characters, as a browser does when it reads a scheme, so ` JaVaScRiPt:x` is refused too. Any other value passes: a path, a relative URL, `https:`, `mailto:` and other schemes. The guard names what is unsafe; it is not an allow-list. What else `ui` leaves to the host and the client is in [Security defaults](/libraries/reference/security-defaults#ui).

### Empty maps

An empty map goes on the wire as a JSON object `{}`, never as an empty array `[]`. This applies to `FormErrors`, `FormErrorBags`, `FlashMessages`, `SharedTheme.strings` and `SharedProps.scope`. Some block payloads also accept an empty list where PHP encodes an empty map; see [Block data](#block-data).

## Visual vocabularies

Each visual concept has one word on the wire and one shared `$def`. A new key that carries one of these concepts uses that word and the shared `$def`; the schema has no inline colour enum, and a colour outside these vocabularies comes from the theme, never from a free string on the wire. Composite values are snake_case, such as `first_use`.

| Word | `$def` | Values | Meaning |
| --- | --- | --- | --- |
| `intent` | `ActionIntent` | `primary`, `secondary`, `danger`, `success`, `warning`, `info`, `link`, `ghost` | The emphasis or risk of a control the user acts on: an action button, or the confirm control of a `Confirmation` (absent there: a neutral dialog). |
| `tone` | `Tone` | `neutral`, `info`, `success`, `warning`, `danger` | The semantic colour of a state shown to the user: status strip items and the `status_strip` `data.tone` accent, cell values, timeline entries, `statusMap` values and the `tone` of a `NavigationNode`. An unknown value renders as `neutral`. |
| `level` | `NotificationLevel` | `success`, `info`, `warning`, `error` | The severity of feedback. It keeps `error`, where `tone` says `danger`. |
| `variant` | `ColumnVariant`, `CardGridVariant`, `EmptyStateVariant`, `ConditionalActionVariant` | per `$def` | Which component or shape renders the data. `EmptyStateVariant` (the `empty_state` `data.variant`) is `first_use`, `no_results`, `error` or `permission`. |
| `size` | `Size` | `xs`, `sm`, `md`, `lg`, `xl`, `full` | A dimension request that the renderer rounds to its nearest step, not a measurement: the `size` of an `ActionTarget` of kind `modal` or `panel`. |
| `badgeEmphasis` | `Emphasis` | `subtle`, `strong` | How strongly a navigation badge stands out: `subtle` is a quiet count, `strong` asks for attention. An unknown value renders as `subtle`. |

Three keys look like these words and are not:

- The `size` of a `FileValue` is a byte count (an integer).
- The `width` of `EditablePanelDescriptor` and `InspectorDescriptor` is an exact width in pixels, not a size request. A `panel` action's `size` prevails over the editable panel `width`.
- `ChartSeries.color` is a CSS token for a series, not a tone.

The vocabularies in the table above are open: a client falls back to a safe default for a value it does not know ([Enum evolution](#enum-evolution)).

## Published schemas

The PHP value objects are the source of truth. Each wire value object and enum declares a hand-authored `jsonSchema()` next to its `jsonSerialize()`. [`SchemaRegistry`](https://github.com/middag-io/middag-php-ui/blob/main/src/Schema/SchemaRegistry.php) (`@internal`) bundles them into four JSON Schema draft 2020-12 files under [`schema/`](https://github.com/middag-io/middag-php-ui/tree/main/schema):

| File | Root | `$id` |
| --- | --- | --- |
| `page-contract.json` | `PageContract` | `https://ui-docs.middag.io/schemas/ui/2/page-contract.json` |
| `page-props.json` | `PageProps` | `https://ui-docs.middag.io/schemas/ui/2/page-props.json` |
| `shared-props.json` | `SharedProps` | `https://ui-docs.middag.io/schemas/ui/2/shared-props.json` |
| `fragment.json` (provisional) | `Fragment` | `https://ui-docs.middag.io/schemas/ui/2/fragment.json` |

The MAJOR version is in the path, so a later MAJOR never reuses the URL of an earlier one.

Each bundle declares `x-contract-version` (the envelope `VERSION`), a `$ref` to its root and every type under `$defs`. `@middag-io/ui-contracts` ships the TypeScript types and zod schemas that `@middag-io/ui-contracts-codegen` generates from these files.

The schemas are strict. Every value object is `additionalProperties: false`, except the `SharedProps` and `PageProps` roots, `PageMeta` (a product may subclass it to add page-header keys; the keys it types stay strict), the `FormErrors` map (field name to `FieldError`) and the `FormErrorBags` map (bag name to `FormErrors`). `FieldPropsBase`, which other schemas compose through `allOf`, declares no `additionalProperties`. Discriminated unions such as `ActionTarget` use `oneOf` on a `kind` const. The other open objects are `SharedProps.scope` and passthrough bags: a block's `meta`, the `data` of a block type without a typed payload, layout `meta`, the `form_panel` `meta` and `values`, table, card grid and chart rows, a fragment's `payload`, `Translatable` `params`, `FieldMessage` `params`, route `params`, and a column's `options` and `formatOptions`.

### Block data

`BlockDescriptor.data` is validated by the payload `$def` that matches the sibling `type`, through an `if`/`then` on `type`. A `type` without a typed payload (a custom or third-party block) keeps an open `data` object. The builders keep taking plain arrays.

| Block `type` | Payload `$def` |
| --- | --- |
| `form_panel` | `FormPanelBlockData` (its `schema` items are `FormSchemaNode`) |
| `dense_table` | `DenseTableBlockData` |
| `metric_card` | `MetricCardBlockData` |
| `empty_state` | `EmptyStateBlockData` |
| `status_strip` | `StatusStripBlockData` |
| `detail_panel` | `DetailPanelBlockData` |
| `activity_timeline` | `ActivityTimelineBlockData` |
| `markdown_panel` | `MarkdownPanelBlockData` |
| `card_grid` | `CardGridBlockData` |
| `link_list` | `LinkListBlockData` |
| `chart` | `ChartBlockData` |
| `tabs` | `TabsBlockData` |
| `action_grid` | `ActionGridBlockData` |

Where PHP encodes an empty map as `[]`, these payloads accept an empty list too: `dense_table` `filters` and `filters.applied`, the rows of `dense_table` and `card_grid`, the `chart` data rows, a column's `statusMap`, `formatOptions` and `options`, and the `form_panel` `values`.

### Drift gate

| Check | What it guards |
| --- | --- |
| `composer emit:schemas` | Writes `schema/*.json` from the registry. |
| `composer check:schemas` (`bin/emit-schemas.php --check`, part of `composer check`) | Fails when a committed schema differs from the code. |
| `tests/Schema/SchemaCoverageTest.php` | Every registered type exposes a schema, so a new wire type cannot ship without one. |
| `tests/Schema/SchemaRoundtripTest.php` | Serializer output validates against the schema, including required keys and discriminator strictness. |
| `tests/Envelope/ContractEnvelopeInterfaceTest.php` | Page and fragment share one version constant. |
| `tests/Architecture/EnumPolicyTest.php` | Every enum of the schema carries `x-enum-policy`, and the annotation agrees with `API-STABILITY.md`. |
| `tests/Architecture/UrlSchemeGuardTest.php` | Every URL key of the schema has a probe that refuses an unsafe scheme, so a new URL field without the guard fails. |

## Evolution rules

The wire JSON follows the same SemVer rules as the PHP `@api` surface ([`API-STABILITY.md`](https://github.com/middag-io/middag-php-ui/blob/main/API-STABILITY.md#the-wire-contract) is the normative text):

- Adding an optional key or a new `$def` is additive and ships in a MINOR. Clients ignore keys they do not know.
- Adding a discriminator value (`kind`, `type`) is additive and ships in a MINOR. Clients treat an unknown value as unsupported and degrade that element instead of rejecting the whole payload.
- Removing or renaming a key, removing an enum value, changing a type or making a key required is a breaking change: it ships in a MAJOR and raises `ContractEnvelopeInterface::VERSION` and `x-contract-version`.

### Enum evolution

Whether an enum can grow in a MINOR depends on what the client does with a value it does not know. [`API-STABILITY.md`](https://github.com/middag-io/middag-php-ui/blob/main/API-STABILITY.md#enum-evolution-on-the-wire) classifies every enum on the wire, and the published schema carries the same class on each enum as `x-enum-policy`: `open` for the first group below, `control` for the second. A client or a compatibility check can read the policy from the schema instead of from this table.

| Group | Enums | Unknown value on the client | Add a value | Remove or rename a value |
| --- | --- | --- | --- | --- |
| Open vocabularies | `BlockDescriptor.type` (a string, not an enum), `ActionIntent`, `NotificationLevel`, `ThemeMode`, `ValueFormat`, `ColumnVariant`, `FilterType`, `ChartType`, `CardGridVariant`, `DeltaDirection`, `Tone`, `Emphasis`, `EmptyStateVariant`, `TimestampFormat`, `ConditionalActionVariant`, `Size`; inline: `FormFieldNode.component`, `DenseTableFilterDef.type`, `CardGridColumnDef.kind`, `DetailPanelFieldDef.kind` | Falls back to a safe default (a plain button, a text cell, a neutral colour) or renders the block as unsupported | MINOR | MAJOR |
| Closed control enums and discriminators | `HttpMethod`, `ActionTarget.kind` (`link`, `route`, `request`, `panel`, `modal`); inline: `FormCondition.operator`, `FormPanelBlockData.method` and `EditablePanelDescriptor.submitMethod` (`post`, `put`, `patch`), the `empty_state` `cta.method` (`get`, `post`), `DenseTableSort.direction`, `FormFieldNode.props.documentScope`, `FormFieldNode.props.pattern`, `FormGroupNode.columns` and `DetailPanelBlockData.columns` | Rejected: these values drive behavior, so the contract does not guess | MAJOR | MAJOR |

`FragmentKind` and `RegionUpdateMode` join the closed group once their shapes leave the provisional list. `DenseTableColumnDef.variant` and the `card_grid` `variant` also take any other string. The PHP enums that no `$ref` of the schema reaches (`FieldType`, `FormComponent`, `ConditionOperator`, `RenderTarget`, `ActionTargetKind`) follow the PHP rules of `API-STABILITY.md`, not this table.

On the client, `@middag-io/ui-contracts` keeps the control enums strict and lets an unknown value of an open enum through to the renderer, typed as a plain string. The `@middag-io/react` renderer shows an action with an unknown `ActionIntent` in the destructive (danger) style.

## What the Community client renders

The open-source React client (`@middag-io/react`, as of `0.69.0`) reads most of the wire. A test in its repository fails when a key of the published schemas is neither read nor listed as ignored. These are the keys it does not render today, with the reason:

| Key | Reason |
| --- | --- |
| `Fragment`, `RegionUpdate`, `ActionResult` (provisional shapes) | No reader yet; see [Fragments and mutation results](#fragments-and-mutation-results). |
| `FormPanelBlockData.steps`, `multiStep`, `FormStep.help` | Multi-step forms are not rendered. |
| `PageContract.help`, `PageContract.inspector`, `PageProps.help`, `PageProps.inspector` | Rendered by the commercial client only. |
| `PageProps.editablePanel` | The Community client exports the panel components, but none of its shells mounts them; the config is read by a shell that does. |
| `BlockDescriptor.deferred` | The client reads `meta.lazyProp`, not the flag. |
| `NavigationNode.drilldown` | A hint for the client shell; the Community shells do not read it. |
| `TableDisplayOptions.selectable`, `searchable`, `sortColumn`, `sortDirection`; `Column.formatOptions`, `DenseTableColumnDef.formatOptions`; `Pagination.lastPage`, `DenseTablePagination.lastPage` | Table display options and format options are not read; the last page is derived from the total and the page size. |
| `ActivityTimelineBlockData.limit` | The client renders every entry it receives. |
| `Identity.roles`, `SharedAuth.roles` | The client reads capabilities, not roles. |

`PageContract.notifications` is rendered: each entry becomes a toast, the same toast as a flash message.

## What the contract does not cover

The contract does not guarantee that a particular host or client renders every block type, layout or shell; that is the client registry's job. Rendering, HTTP transport and host wiring live in `middag-io/framework`, the host adapters and the client. See [Page composition contract](./composition-levels-and-capabilities) for the builder levels and [ui architecture](../../explanation/ui/architecture) for the package boundaries.

Verified against `middag-php-ui` tag `v2.0.0-rc.9` and `@middag-io/react` `0.69.0` on 2026-12-15. On the client's `main`, `PageContract.version` is read: a contract version the client does not know reloads the page once, and the invalid-contract diagnostic renders if the same version comes back ([UI-005](https://github.com/middag-io/middag-php-ui/blob/main/docs/decisions/UI-005-contract-version-check.md)).
