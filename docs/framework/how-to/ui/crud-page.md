---
title: 'ui — Build a CRUD page with CrudBuilder'
---

# Build a CRUD page with CrudBuilder

**Goal:** generate the list, create, edit and show pages of one entity from a convention, adjust them where the convention does not fit, and serve them through the framework.

**Prerequisites:**

- An application that serves contract pages with `@middag-io/react` ([Getting Started](/framework/tutorials/ui/getting-started), steps 1 to 3).
- An entity class. This guide uses `App\Contacts\Contact` and a `ContactStore` that lists, finds and saves contacts.

`CrudBuilder` is the L1 and L2 level of the [composition model](/framework/reference/ui/composition-levels-and-capabilities): it emits the same `PageContract` as `PageBuilder`, with blocks chosen for you. When a page needs more than the convention allows, use `PageBuilder` for that page.

## 1. Build the list page

```php
use App\Contacts\Contact;
use Middag\Framework\Http\Inertia\InertiaAdapter;
use Middag\Framework\Http\Inertia\InertiaResponse;
use Middag\Ui\Shared\Enum\ColumnVariant;
use Middag\Ui\Table\CrudBuilder;
use Middag\Ui\Table\Pagination;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\Routing\Attribute\Route;

private function crud(): CrudBuilder
{
    return CrudBuilder::for(Contact::class, slug: 'contacts')
        ->label('Contact', 'Contacts')
        ->columns(['name', 'email', 'status'])
        ->column('status', static function (array &$col): void {
            $col['variant'] = ColumnVariant::Status;
        })
        ->sort('name', 'asc')
        ->perPage(10);
}

#[Route('/contacts', name: 'contacts.index', methods: ['GET'])]
public function index(Request $request): InertiaResponse
{
    $state = $request->query->all(CrudBuilder::tableKey('contacts'));
    $page = max(1, (int) ($state['page'] ?? 1));
    $sort = in_array($state['sort'] ?? null, ['name', 'status'], true) ? $state['sort'] : 'name';
    $direction = ($state['direction'] ?? null) === 'desc' ? 'desc' : 'asc';

    $result = $this->store->page($page, 10, $sort, $direction, (string) ($state['search'] ?? ''));

    return InertiaAdapter::page($this->crud()->build('index', [
        'rows' => $result['rows'],
        'pagination' => Pagination::of($page, 10, $result['total']),
        'sort' => ['column' => $sort, 'direction' => $direction],
    ]));
}
```

- `for($entityClass, slug:)` takes the class basename as the singular noun (`contact`). The library never builds a plural: pass a plural `slug` for plural URLs, and `label($singular, $plural)` for the titles.
- `columns()` lists the column keys. Each label is the key with `_` turned into spaces and the first letter upper-cased. `name`, `status`, `created_at` and `updated_at` are sortable by default.
- `column($key, $configurator)` receives the column as an array by reference. Set `label`, `sortable`, `searchable`, `variant`, `format`, `formatOptions` or `options`; `format` and `formatOptions` are rendered from `@middag-io/react` 0.70.0. A `variant` is a `ColumnVariant` or one of its string values; any other string throws an `InvalidArgumentException`.
- `build('index', $data)` reads `rows`, `pagination` (a `Pagination` or its array) and `sort` (`column` and `direction`; an invalid sort falls back to the one set with `sort()`).

The table is a server-mode `dense_table` whose block key is `CrudBuilder::tableKey($slug)`: the slug in lower case, with every character outside `[a-z0-9_]` turned into `_`, and a `t_` prefix when it does not start with a letter or is a reserved key. `contacts` stays `contacts`; `support-tickets` becomes `support_tickets`. The client writes the table's page, size, sort, search and filters under that key, so read them with `$request->query->all()` and check each value ([Run a server-mode table](/framework/how-to/ui/server-table#_2-read-the-state-under-the-block-key)).

The search box is always shown. `searchable()` and a searchable column only set `options.searchable`, which `@middag-io/react` `0.69.0` does not read; your index action decides whether it applies `contacts[search]`.

## 2. Serve the routes the convention links to

The generated actions point at fixed URLs under `/<slug>`. Serve each one, or replace the action:

| Action | Where | Target |
| --- | --- | --- |
| `create` | page action of the list | `link` to `GET /contacts/create` |
| `edit` | row action (default) | `link` to `GET /contacts/{id}/edit` |
| `delete` | row action (default) | `request` `DELETE /contacts/{id}`, with a `danger` confirmation |
| `show` | row action, when you list it | `link` to `GET /contacts/{id}` |
| bulk actions | `bulkActions(['delete'])` | `request` `POST /contacts/bulk/{name}`, with the selected row keys as `ids`; `delete` gets a confirmation |
| create form | `form_panel` of the create page | `POST /contacts` |
| edit form | `form_panel` of the edit page | `PUT /contacts/{id}` |

The table replaces `{id}` with the `id` of the acting row. After a row or bulk request, answer with a `303` back to the list (`redirectBack()`): the client reloads only the `contract` prop, so the table keeps its state.

To change the actions:

- `rowActions()` takes names (`edit`, `show`, `delete` or any other name, which links to `/<slug>/{id}/<name>`) and ready `Action` objects with any target. The default is `['edit', 'delete']`.
- `pageActions()` replaces the page actions; `pageActions([])` removes the create button.
- `bulkActions()` takes names only. It also turns `options.selectable` on.
- `rowHref('/contacts/{id}')` makes the whole row a link.
- `without('show')` drops an action from the convention. `hasAction('show')` tells whether it is still on.

## 3. Build the create and edit pages

The create and edit pages are one `form_panel` block, keyed `<slug>.form`. Pass its schema, values and errors in the build data:

```php
use Middag\Ui\Form\FormFieldNode;
use Middag\Ui\Shared\Enum\FormComponent;

private function schema(): array
{
    return [
        new FormFieldNode('name', FormComponent::Text, ['label' => 'Name', 'required' => true]),
        new FormFieldNode('email', FormComponent::Email, ['label' => 'Email', 'required' => true]),
    ];
}

#[Route('/contacts/create', name: 'contacts.create', methods: ['GET'])]
public function create(): InertiaResponse
{
    return InertiaAdapter::page($this->crud()->build('create', ['schema' => $this->schema()]));
}

#[Route('/contacts/{id}/edit', name: 'contacts.edit', requirements: ['id' => '\d+'], methods: ['GET'])]
public function edit(int $id): InertiaResponse
{
    $contact = $this->store->get($id);

    return InertiaAdapter::page($this->crud()->build('edit', [
        'id' => $id,
        'schema' => $this->schema(),
        'values' => ['name' => $contact->name, 'email' => $contact->email],
    ]));
}
```

The form posts to `/contacts` (create) or `PUT /contacts/{id}` (edit), and its Cancel goes to `/contacts`. Validate the submission and answer as in [Validate a form and show its errors](/framework/how-to/ui/form-validation).

`schema` is a list of form schema nodes. A framework form renders to the same nodes: `$renderers->get(RenderTarget::Props)->render($form)->props['schema']`, where `$renderers` is the framework's `RendererRegistry`.

## 4. Build the show page

The show page uses the `sidebar` layout: a `detail_panel` in `main` and an `activity_timeline` in `aside`.

```php
#[Route('/contacts/{id}', name: 'contacts.show', requirements: ['id' => '\d+'], methods: ['GET'])]
public function show(int $id): InertiaResponse
{
    $contact = $this->store->get($id);

    return InertiaAdapter::page($this->crud()->build('show', [
        'detail' => ['sections' => [[
            'id' => 'contact',
            'title' => 'Contact',
            'fields' => [
                ['key' => 'name', 'label' => 'Name', 'value' => $contact->name],
                ['key' => 'email', 'label' => 'Email', 'value' => $contact->email],
            ],
        ]]],
        'activity' => ['groups' => []],
    ]));
}
```

Each timeline group is `{label, entries}`, and each entry needs `id`, `actor`, `action`, `icon`, `tone` and `timestamp` (Unix seconds).

## 5. Go beyond the convention

`page()` hands you the underlying `PageBuilder` of every page, with the name of the action, after the convention has built it:

```php
use Middag\Ui\Page\PageBuilder;
use Middag\Ui\Region\RegionBuilder;

$props = $this->crud()
    ->layout('dashboard')
    ->page(function (PageBuilder $page, string $action) use ($total): void {
        if ($action !== 'index') {
            return;
        }

        $page->subtitle('Everyone you write to')
            ->region('metrics', fn (RegionBuilder $r) => $r->metricCard('total', $total, 'Contacts'));
    })
    ->toProps('index', $data);

$contract = $props['contract'];
unset($props['contract']);

return InertiaAdapter::page($contract, $props);
```

- `layout()` replaces the template of every page. `dashboard` renders a `metrics` region above `content`.
- Calling `region()` with an existing name replaces that region, the convention's blocks included.
- `toProps()` returns the contract with the page settings that travel next to it (`overlay`, `help`, `inspector`, `editablePanel`). Pass them as the extra props of `InertiaAdapter::page()`. `build()` returns only the contract.
- `entities()` maps entity types to route patterns; `i18n($domain)` emits the titles as `Translatable` keys instead of literals.

## What can go wrong

- **The page shows the invalid-contract diagnostic after `filters()`.** `CrudBuilder::filters()` puts the `FilterDefinition` list into the table data as a plain list, while the `dense_table` payload expects `filters` as `{available, applied}`. The published schema, and the validation of `ContractPage`, refuse it. For a filtered table, compose the list page with `PageBuilder` ([Run a server-mode table](/framework/how-to/ui/server-table)).
- **The generated links point outside the application.** The URLs are root paths (`/contacts/...`). On a host that serves the application under another path, pass ready `Action` objects to `rowActions()` and `pageActions()` with URLs from your router, and build the forms with `PageBuilder`, since their `action` is fixed.
- **A user sees actions they cannot run.** `capability('contacts.manage')` puts the token on every generated action, but the `0.69.0` table and page buttons do not hide an action by it. Leave out the actions the user cannot run, and guard every route with `#[Auth]`.
- **`Unknown CRUD action: ...`.** `build()` and `toProps()` take `index`, `create`, `edit` or `show`.
- **`A CRUD page needs a non-empty slug ...`.** The slug, or the class basename when you pass none, is empty.

## Reference

- [UI wire contract, Tables](/framework/reference/ui/wire-contract#tables): `TableConfig`, `Column`, `TableDisplayOptions` and `Pagination`.
- [PHP-React map](/framework/reference/ui/php-react-map#blocks): which component renders each block of the convention.
