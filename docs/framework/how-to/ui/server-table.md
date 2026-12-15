---
title: 'ui — Run a server-mode table'
---

# Run a server-mode table

**Goal:** put a `dense_table` on a page that sorts, searches, filters and pages on the server, with filters, row actions that depend on each row, and bulk actions.

**Prerequisites:**

- An application that serves contract pages with `@middag-io/react` ([Getting Started](/framework/tutorials/ui/getting-started), steps 1 to 3).
- A data source you can sort, filter and slice. This guide uses a ticket list with the columns `subject`, `status` and `priority`.

A `dense_table` is in **server mode** unless its block `meta` sets `clientSide: true`. In server mode the client asks the server for every page, sort, search and filter change, and the server sends one page of rows. The rules come from [UI-004](https://github.com/middag-io/middag-php-ui/blob/main/docs/decisions/UI-004-table-state-under-the-block-key.md).

## 1. Choose the block key

The block key names the table's query parameters, so in server mode it must:

- match `^[a-z][a-z0-9_]*$`;
- not be a parameter a host reads: `p`, `page`, `paged`, `s`, `search`, `order`, `orderby`, `route` or `id`;
- be unique among the server-mode tables of the page;
- stay the same from one request to the next.

`BlockDescriptor` throws an `InvalidArgumentException` for a key that breaks the first two rules, and `PageBuilder::build()` throws when two server-mode tables share a key. This guide uses `tickets`.

## 2. Read the state under the block key

The table writes its whole state on every change, under its key:

| State | Parameter | Value |
| --- | --- | --- |
| page | `tickets[page]` | integer, from 1; always sent |
| page size | `tickets[per_page]` | integer; always sent |
| sort column | `tickets[sort]` | a column key |
| sort direction | `tickets[direction]` | `asc` or `desc` |
| search | `tickets[search]` | string |
| filter, one value | `tickets[filter][status]` | string |
| filter, several values | `tickets[filter][status][]` | one parameter per value |

A state without a value is left out. A change of sort, direction, search, filter or page size goes back to page 1. Every other parameter of the URL stays as it is, so a host parameter such as WordPress's `page=<slug>` survives.

Read the state with `$request->query->all('tickets')` and check every value before you use it:

```php
use Symfony\Component\HttpFoundation\Request;

private const array SORTABLE = ['subject' => 'subject', 'status' => 'status', 'created' => 'created_at'];

private const array STATUSES = ['open', 'pending', 'closed'];

$state = $request->query->all('tickets');

$page = max(1, (int) ($state['page'] ?? 1));
$perPage = min(50, max(1, (int) ($state['per_page'] ?? 10)));
$sort = is_string($state['sort'] ?? null) && isset(self::SORTABLE[$state['sort']]) ? $state['sort'] : 'created';
$direction = in_array($state['direction'] ?? null, ['asc', 'desc'], true) ? $state['direction'] : 'desc';
$search = is_string($state['search'] ?? null) ? mb_substr(trim($state['search']), 0, 100) : '';

$filter = is_array($state['filter'] ?? null) ? $state['filter'] : [];
$statuses = array_values(array_intersect(self::STATUSES, (array) ($filter['status'] ?? [])));
```

- `$request->query->get('tickets')` throws on an array; `all('tickets')` is the reader. A `tickets` parameter that is not an array makes `all()` throw a bad-request exception.
- Map the column key to your own column (`created` to `created_at` here) instead of passing it to a query.
- A filter value is a string or a list of strings. Keep only the values you know.

Query your data with these values, count the total, and clamp the page to the last one when a deep link asks for a page that no longer exists.

## 3. Send the rows and the applied state

The client does not keep its own copy of the state: it shows what the contract says. Send the page of rows with the pagination, the sort and the applied filters:

```php
use Middag\Ui\Page\PageBuilder;
use Middag\Ui\Region\RegionBuilder;
use Middag\Ui\Shared\Enum\FilterType;
use Middag\Ui\Table\FilterDefinition;
use Middag\Ui\Table\Pagination;

$pagination = Pagination::of($page, $perPage, $total);

$contract = PageBuilder::page('tickets.index')
    ->title('Tickets')
    ->region('content', function (RegionBuilder $region) use ($rows, $pagination, $sort, $direction, $statuses): void {
        $region->denseTable('tickets', [
            ['key' => 'subject', 'label' => 'Subject', 'sortable' => true],
            ['key' => 'status', 'label' => 'Status', 'sortable' => true, 'variant' => 'status'],
            ['key' => 'priority', 'label' => 'Priority', 'variant' => 'rich_status'],
            ['key' => 'created', 'label' => 'Created', 'sortable' => true, 'variant' => 'timestamp', 'timestampFormat' => 'date'],
        ], $rows, [
            'pagination' => $pagination->jsonSerialize(),
            'sort' => ['column' => $sort, 'direction' => $direction],
            'filters' => [
                'available' => [
                    (new FilterDefinition('status', 'Status', FilterType::Select, [
                        ['value' => 'open', 'label' => 'Open'],
                        ['value' => 'pending', 'label' => 'Pending'],
                        ['value' => 'closed', 'label' => 'Closed'],
                    ]))->jsonSerialize(),
                ],
                'applied' => match (count($statuses)) {
                    0 => [],
                    1 => ['status' => $statuses[0]],
                    default => ['status' => $statuses],
                },
            ],
            'searchPlaceholder' => 'Search subject',
            'emptyState' => ['title' => 'No tickets', 'description' => 'No ticket matches these filters.'],
            'rowHref' => '/tickets/{id}',
        ]);
    })
    ->build();
```

- Each row is a map with an `id`. `meta.rowKey` names another key field when the rows have no `id`.
- The column `variant` picks the cell: `status` reads a string, `rich_status` reads `{label, tone, icon}`, `timestamp` reads Unix seconds and formats them with `timestampFormat` (`relative`, `datetime`, `date`, `time` or `iso`).
- `filters.applied` holds one string per filter, or a list for several values. An empty map may be `[]`.
- `rowHref` makes the row a link; `{id}` and any other `{field}` are replaced with the row's values.

Each change reloads only the `contract` page prop with an Inertia partial reload. The page data lives in that one prop, which is also the default of `meta.partialReloadKey`.

## 4. Add filters

A filter of the table payload has a `key`, a `label`, a `type` and, for a choice, `options` (`value` and `label`, both strings). The `type` on the wire is `select`, `multiselect` or `date_range`.

- `FilterDefinition` with `FilterType::Select` or `FilterType::DateRange` gives a valid entry. `FilterType` has no `multiselect` case: write that entry as an array, `['key' => 'priority', 'label' => 'Priority', 'type' => 'multiselect', 'options' => [...]]`.
- The other `FilterType` values (`text`, `date`, `boolean`, `number_range`) and the `placeholder` and `default` of `FilterDefinition` are not part of the `dense_table` filter shape. The published schema refuses them; `ContractPage` refuses the other `type` values and drops `placeholder` and `default`.
- A filter `key` must match `^[A-Za-z0-9_]+$`: it is the last part of `tickets[filter][<key>]`. `BlockDescriptor` throws an `InvalidArgumentException` for any other key.

## 5. Add row actions that depend on the row

A row action is an `Action` plus optional per-row conditions. There is no PHP class for the conditions: serialize the action and add the keys.

```php
use Middag\Ui\Action\Action;
use Middag\Ui\Action\ActionTarget;
use Middag\Ui\Action\Confirmation;
use Middag\Ui\Shared\Enum\ActionIntent;
use Middag\Ui\Shared\Enum\HttpMethod;

$close = new Action(
    id: 'close',
    label: 'Close',
    target: ActionTarget::request('/tickets/{id}/close', HttpMethod::Post),
    intent: ActionIntent::Danger,
    icon: 'circle-check',
    confirmation: new Confirmation('Close ticket?', 'Ticket "{subject}" moves to closed.', 'Close', intent: ActionIntent::Danger),
);

$rowActions = [
    (new Action('edit', 'Edit', ActionTarget::link('/tickets/{id}/edit'), icon: 'pencil'))->jsonSerialize(),
    [
        ...$close->jsonSerialize(),
        'visibleWhen' => ['field' => 'status', 'operator' => 'not_equals', 'value' => 'closed'],
        'disabledWhen' => ['field' => 'locked', 'operator' => 'truthy', 'value' => ''],
        'disabledReasonField' => 'locked_reason',
        'variant' => 'button',
    ],
];
```

Pass the list as `rowActions` in the table data. Then each row:

- shows `close` only while its `status` is not `closed` (`visibleWhen`);
- disables it while `locked` is truthy, with the text of the row's `locked_reason` field as the reason (`disabledWhen`, `disabledReasonField`);
- can show a spinner with `loadingWhen`, which also disables the action.

A condition is `{field, operator, value}`, all three required. `field` is a key of the row. The operators are `equals`, `not_equals`, `in`, `not_in`, `gt`, `gte`, `lt`, `lte`, `truthy`, `falsy`, `exists`, `empty` and `matches`; `value` is a string, or a list of strings for `in` and `not_in`, and `""` for the operators that take no operand ([Conditions](/framework/reference/ui/wire-contract#conditions)). `variant` draws the action as an `icon` (the default) or a `button`; `meta.actionsAlwaysVisible: true` shows the actions without hovering the row.

What the table does with each target:

- `link` navigates to the URL with the row's values filled in.
- `request` sends the method to the endpoint, then reloads `contract`. Answer with a `303` back (`redirectBack()`), so the table comes back with its state.
- `panel` opens the page's editable panel for the row; see [Use actions and targets](/framework/how-to/ui/actions-and-targets#panel).
- A `confirmation` opens a dialog first. Its message gets the row's values too, so `{subject}` shows the ticket's subject.

## 6. Add bulk actions

```php
'bulkActions' => [
    (new Action(
        id: 'close',
        label: 'Close selected',
        target: ActionTarget::request('/tickets/bulk/close', HttpMethod::Post),
        intent: ActionIntent::Danger,
        confirmation: new Confirmation('Close tickets?', 'Close {count} tickets?', 'Close', intent: ActionIntent::Danger),
    ))->jsonSerialize(),
],
```

The table shows row selection when it has bulk actions. On confirm, it sends `{"ids": [...]}` (the row keys of the selection, as strings) to the endpoint, and `{count}` in the confirmation is the number of selected rows. Read the ids from the payload and check each one before you act on it.

## Use a client-side table instead

For a short list that you send whole, set `meta.clientSide` to `true` (the fifth argument of `denseTable()`):

```php
$region->denseTable('recent', $columns, $rows, [], ['clientSide' => true]);
```

The client sorts, searches and pages the rows itself and writes nothing to the URL. It reads `recent[search]` once on load, so a link can open it searched. A client-side table may have any key.

## What can go wrong

- **`The key "..." of a server-mode dense_table ...` (`InvalidArgumentException`).** The key breaks the pattern or is a reserved parameter. Pick another key, or set `clientSide` to `true`.
- **`Two server-mode dense_table blocks of page "..." share the key "..."`.** Give each table its own key.
- **The table jumps back to the default sort.** The server ignored the sort it received, or did not echo it in `sort`. Echo the sort you applied.
- **Two tables on one page change together.** They read the same parameters: give them different keys and read each with its own `$request->query->all()`.
- **A row action's URL ends in an empty segment.** The row has no field with the placeholder's name. `{id}` reads the row's `id`, whatever `meta.rowKey` says.
- **A `route` target does nothing.** The `0.69.0` client does not resolve named routes. Build the URL on the server and use a `link` or `request` target.
- **A flash message from a row action never shows.** The table reloads only `contract`, so shared props such as `flash` are not part of that response. Use the change in the rows as the feedback, or a page action, which reloads every prop.
- **Settings in `options` have no effect.** `@middag-io/react` `0.69.0` does not read `options` (`perPage`, `sortColumn`, `sortDirection`, `selectable`, `searchable`) or `pagination.lastPage`; it uses `pagination`, `sort` and the presence of bulk actions.

## Reference

- [UI wire contract, Tables](/framework/reference/ui/wire-contract#tables): the `dense_table` payload and its keys.
- [Inertia protocol, Partial reloads](/framework/reference/inertia-protocol#partial-reloads): how the server filters props on a partial reload.
