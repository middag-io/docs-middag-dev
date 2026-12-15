---
title: 'ui — Getting Started'
---

# Getting Started with ui

In this tutorial you build a **Contacts** page with `middag-io/ui` and render it with `@middag-io/react`. The page has metric cards, a table that sorts, searches, filters and pages on the server, a page action that opens a form, a form that shows validation errors, and a row action that deletes a contact after a confirmation. You never write markup: PHP describes the page as a `PageContract`, the framework sends it as an Inertia response, and the React client renders it.

You need:

- PHP `^8.3` (8.3, 8.4, 8.5 and 8.6 are supported; see [Platform](/libraries/reference/platform)) and Composer.
- A standalone application built with the [framework tutorial](/framework/tutorials/getting-started), with `NoAuthenticator::None` and `AccessDefault::Public`. This tutorial adds to it.
- Node.js and a bundler (for example Vite) for the client bundle.

The code was checked against `middag-io/ui` `v2.0.0-rc.9`, `middag-io/framework` `v2.0.0-rc.26` and `@middag-io/react` `0.69.0`.

## 1. Install

`middag-io/framework` requires `middag-io/ui`, so the framework install from the prerequisite already brought it in. The client needs the renderer and its peers:

```bash
npm install @middag-io/react@^0.69 @inertiajs/react@^3 @inertiajs/core@^3 react@^19 react-dom@^19
```

## 2. Write the client entry

The framework renders every contract page as the Inertia component `Page`, with the contract in the `contract` prop. One React component reads that prop and hands it to `ContractPage`:

```tsx
// assets/app.tsx
import { createRoot } from "react-dom/client";
import { createInertiaApp, usePage } from "@inertiajs/react";
import {
  ContractPage,
  FlashProvider,
  I18nProvider,
  registerDefaults,
  type PageContract,
} from "@middag-io/react";
import "@middag-io/react/style.css";

registerDefaults();

function Page() {
  const { props } = usePage<{ contract: PageContract }>();
  return <ContractPage contract={props.contract} />;
}

createInertiaApp({
  id: "app",
  resolve: () => ({ default: Page }),
  setup({ el, App, props }) {
    createRoot(el).render(
      <App {...props}>
        {({ Component, props: pageProps, key }) => (
          <I18nProvider>
            <FlashProvider>
              <Component key={key} {...pageProps} />
            </FlashProvider>
          </I18nProvider>
        )}
      </App>,
    );
  },
});
```

- `registerDefaults()` registers every shell, layout, block and field component of the package.
- `ContractPage` validates the contract, then resolves the shell, the layout and each block from the registries.
- `FlashProvider` turns the `flash` shared prop into toasts. No shell mounts it, so the entry does.

Build the entry so that it writes `public/build/app.js` and `public/build/app.css`, or change the two paths in the next step to match your build.

## 3. Serve Inertia pages

Pass Inertia settings to `StandaloneApp::create()`. Without them the framework registers no Inertia listener. The HTML bootstrap is the document of a first visit: it prints the page object as JSON and loads the bundle.

```php
use Middag\Framework\Http\Inertia\InertiaConfiguration;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;

StandaloneApp::create(
    projectDir: dirname(__DIR__),
    debug: true,
    authenticator: NoAuthenticator::None,
    accessDefault: AccessDefault::Public,
    inertia: new InertiaConfiguration(
        htmlBootstrap: static fn (array $page, string $json, string $attribute, Request $request): Response => new Response(
            '<!doctype html><html lang="en"><head><meta charset="utf-8">'
            . '<link rel="stylesheet" href="/build/app.css"></head><body>'
            . '<script data-page="app" type="application/json">' . $json . '</script>'
            . '<div id="app"></div>'
            . '<script type="module" src="/build/app.js"></script>'
            . '</body></html>',
        ),
    ),
)->run(Request::createFromGlobals());
```

`$json` is already encoded with the HTML-safe JSON flags, so it cannot close the `<script>` tag. The `data-page` value and the element id match the `id` of `createInertiaApp`. The framework also sets the `XSRF-TOKEN` cookie on every response, and the Inertia client sends it back as the `X-XSRF-TOKEN` header, which the CSRF check accepts.

## 4. Store some contacts

The page needs data. This store keeps contacts in a JSON file under `var/`, so the tutorial has no database:

```php
<?php

declare(strict_types=1);

namespace App\Contacts;

final class ContactStore
{
    private readonly string $file;

    public function __construct()
    {
        $this->file = dirname(__DIR__, 2) . '/var/contacts.json';
    }

    /** @return list<array{id: int, name: string, email: string, status: string}> */
    public function all(): array
    {
        if (!is_file($this->file)) {
            return [
                ['id' => 1, 'name' => 'Ada Lovelace', 'email' => 'ada@example.com', 'status' => 'active'],
                ['id' => 2, 'name' => 'Alan Turing', 'email' => 'alan@example.com', 'status' => 'archived'],
            ];
        }

        return json_decode((string) file_get_contents($this->file), true, flags: JSON_THROW_ON_ERROR);
    }

    /** @param array{name: string, email: string, status: string} $contact */
    public function add(array $contact): void
    {
        $all = $this->all();
        $all[] = ['id' => max([0, ...array_column($all, 'id')]) + 1, ...$contact];
        $this->save($all);
    }

    public function delete(int $id): void
    {
        $this->save(array_values(array_filter($this->all(), static fn (array $c): bool => $c['id'] !== $id)));
    }

    public function emailExists(string $email): bool
    {
        return in_array(strtolower($email), array_map('strtolower', array_column($this->all(), 'email')), true);
    }

    /** @param list<array{id: int, name: string, email: string, status: string}> $all */
    private function save(array $all): void
    {
        file_put_contents($this->file, json_encode($all, JSON_THROW_ON_ERROR));
    }
}
```

Discovery registers every class under `src/` as an autowired service, so the controller can ask for it.

## 5. Describe the page

A page has a shell, a layout and named regions that hold blocks. `PageBuilder::page()` starts one. The `dashboard` layout renders a `metrics` region above the `content` region.

Create the controller with the index action. The table reads its state in the next step; for now it shows every contact:

```php
<?php

declare(strict_types=1);

namespace App\Contacts;

use Middag\Framework\Http\Controller\AbstractController;
use Middag\Framework\Http\Inertia\InertiaAdapter;
use Middag\Framework\Http\Inertia\InertiaResponse;
use Middag\Ui\Action\ActionTarget;
use Middag\Ui\Page\PageBuilder;
use Middag\Ui\Region\RegionBuilder;
use Middag\Ui\Shared\Enum\ActionIntent;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\Routing\Attribute\Route;

final class ContactController extends AbstractController
{
    public function __construct(
        private readonly ContactStore $store,
    ) {}

    #[Route('/contacts', name: 'contacts.index', methods: ['GET'])]
    public function index(Request $request): InertiaResponse
    {
        $contacts = $this->store->all();
        $active = count(array_filter($contacts, static fn (array $c): bool => $c['status'] === 'active'));

        $contract = PageBuilder::page('contacts.index')
            ->title('Contacts')
            ->layout('dashboard')
            ->actions([
                PageBuilder::action('new', 'New contact', ActionTarget::link('/contacts/new'), ActionIntent::Primary, 'plus'),
            ])
            ->region('metrics', function (RegionBuilder $region) use ($contacts, $active): void {
                $region->metricCard('total', count($contacts), 'Contacts', icon: 'users');
                $region->metricCard('active', $active, 'Active');
            })
            ->region('content', function (RegionBuilder $region) use ($contacts): void {
                $region->denseTable('contacts', [
                    ['key' => 'name', 'label' => 'Name', 'sortable' => true],
                    ['key' => 'email', 'label' => 'Email', 'sortable' => true],
                    ['key' => 'status', 'label' => 'Status', 'variant' => 'status', 'statusMap' => ['active' => 'success', 'archived' => 'neutral']],
                ], $contacts);
            })
            ->build();

        return InertiaAdapter::page($contract);
    }
}
```

- `PageBuilder::page('contacts.index')` names the screen. The shell defaults to `product`, which `@middag-io/react` renders with `BasicShell`: the title, the breadcrumbs and the page actions.
- `actions()` takes `Action` value objects. `PageBuilder::action()` builds one from an id, a label, an `ActionTarget`, an `ActionIntent` and an icon name. A `link` target navigates.
- In a `region()` closure, each `RegionBuilder` method adds one block. `metricCard()` adds a `metric_card` block; `denseTable()` adds a `dense_table` block from its columns and rows.
- A column's `variant` picks the cell component. `status` shows a coloured pill, and `statusMap` maps each value to a tone.
- `InertiaAdapter::page()` returns an `InertiaResponse` for the component `Page`, with the contract in the `contract` prop. The kernel turns it into the HTML bootstrap on a first visit and into the JSON page object on an Inertia visit.

Start the server (`php -S 127.0.0.1:8000 public/index.php`) and open `http://127.0.0.1:8000/contacts`. The two seeded contacts are listed.

## 6. Sort, search, filter and page on the server

The table is in server mode: its block `meta` does not set `clientSide: true`. In server mode the client writes its state into the query string under the block key and asks the server for each change ([UI-004](https://github.com/middag-io/middag-php-ui/blob/main/docs/decisions/UI-004-table-state-under-the-block-key.md)). With the key `contacts`, a sort by name on page 2 is `?contacts[page]=2&contacts[per_page]=10&contacts[sort]=name&contacts[direction]=asc`. A search adds `contacts[search]`, a filter `contacts[filter][status]`.

The key matches `^[a-z][a-z0-9_]*$` and is not a parameter a host reads (`p`, `page`, `paged`, `s`, `search`, `order`, `orderby`, `route`, `id`). `BlockDescriptor` throws an `InvalidArgumentException` for any other key of a server-mode table, and `PageBuilder::build()` throws when two server-mode tables of one page share a key.

Replace the `index()` action. It reads the state with `$request->query->all('contacts')`, checks each value, applies it and sends the page of rows back with the state it applied. Put the `use` lines at the top of the file and the constants and the action in the class:

```php
use Middag\Ui\Action\Action;
use Middag\Ui\Action\Confirmation;
use Middag\Ui\Shared\Enum\FilterType;
use Middag\Ui\Shared\Enum\HttpMethod;
use Middag\Ui\Table\FilterDefinition;
use Middag\Ui\Table\Pagination;

private const string TABLE = 'contacts';

private const array SORTABLE = ['name', 'email'];

private const array STATUSES = ['active' => 'Active', 'archived' => 'Archived'];

#[Route('/contacts', name: 'contacts.index', methods: ['GET'])]
public function index(Request $request): InertiaResponse
{
    $state = $request->query->all(self::TABLE);

    $page = max(1, (int) ($state['page'] ?? 1));
    $perPage = min(50, max(1, (int) ($state['per_page'] ?? 10)));
    $sort = in_array($state['sort'] ?? null, self::SORTABLE, true) ? $state['sort'] : 'name';
    $direction = ($state['direction'] ?? null) === 'desc' ? 'desc' : 'asc';
    $search = is_string($state['search'] ?? null) ? trim($state['search']) : '';
    $filter = is_array($state['filter'] ?? null) ? $state['filter'] : [];
    $status = is_string($filter['status'] ?? null) && isset(self::STATUSES[$filter['status']]) ? $filter['status'] : null;

    $contacts = $this->store->all();
    $active = count(array_filter($contacts, static fn (array $c): bool => $c['status'] === 'active'));

    $rows = array_values(array_filter($contacts, static fn (array $c): bool => ($status === null || $c['status'] === $status)
        && ($search === '' || str_contains(strtolower($c['name'] . ' ' . $c['email']), strtolower($search)))));
    usort($rows, static fn (array $a, array $b): int => $direction === 'asc' ? strcmp($a[$sort], $b[$sort]) : strcmp($b[$sort], $a[$sort]));

    $pagination = Pagination::of($page, $perPage, count($rows));
    if ($page > $pagination->lastPage) {
        $pagination = Pagination::of($pagination->lastPage, $perPage, count($rows));
    }
    $rows = array_slice($rows, ($pagination->page - 1) * $perPage, $perPage);

    $delete = new Action(
        id: 'delete',
        label: 'Delete',
        target: ActionTarget::request('/contacts/{id}', HttpMethod::Delete),
        intent: ActionIntent::Danger,
        confirmation: new Confirmation('Delete contact?', 'This removes {name} for good.', 'Delete', intent: ActionIntent::Danger),
    );

    $contract = PageBuilder::page('contacts.index')
        ->title('Contacts')
        ->layout('dashboard')
        ->actions([
            PageBuilder::action('new', 'New contact', ActionTarget::link('/contacts/new'), ActionIntent::Primary, 'plus'),
        ])
        ->region('metrics', function (RegionBuilder $region) use ($contacts, $active): void {
            $region->metricCard('total', count($contacts), 'Contacts', icon: 'users');
            $region->metricCard('active', $active, 'Active');
        })
        ->region('content', function (RegionBuilder $region) use ($rows, $pagination, $sort, $direction, $status, $delete): void {
            $region->denseTable(self::TABLE, [
                ['key' => 'name', 'label' => 'Name', 'sortable' => true],
                ['key' => 'email', 'label' => 'Email', 'sortable' => true],
                ['key' => 'status', 'label' => 'Status', 'variant' => 'status', 'statusMap' => ['active' => 'success', 'archived' => 'neutral']],
            ], $rows, [
                'pagination' => $pagination->jsonSerialize(),
                'sort' => ['column' => $sort, 'direction' => $direction],
                'filters' => [
                    'available' => [
                        (new FilterDefinition('status', 'Status', FilterType::Select, [
                            ['value' => 'active', 'label' => 'Active'],
                            ['value' => 'archived', 'label' => 'Archived'],
                        ]))->jsonSerialize(),
                    ],
                    'applied' => $status !== null ? ['status' => $status] : [],
                ],
                'searchPlaceholder' => 'Search name or email',
                'rowActions' => [$delete->jsonSerialize()],
            ]);
        })
        ->build();

    return InertiaAdapter::page($contract);
}
```

- `$request->query->all('contacts')` returns the array under the key. `$request->query->get('contacts')` throws on an array, so it is not the reader. A `contacts` parameter that is not an array makes `all()` throw a bad-request exception.
- Every value is checked or clamped: a sort that names no sortable column, a status that does not exist and a page past the last page fall back to a default.
- The client does not echo its state; the contract does. `pagination`, `sort` and `filters.applied` tell the table what it shows. The search box reads `contacts[search]` from the URL.
- Each change reloads only the `contract` prop with an Inertia partial reload, so the page keeps its scroll and the URL keeps every other parameter.
- The row action's target carries `{id}`. The table replaces `{field}` placeholders with the values of the acting row, in the target and in the confirmation message.

Reload the page. Sort by name, type in the search box and pick a status: the URL changes under `contacts[...]` and the rows follow.

## 7. Add a form that shows validation errors

A form is a `form_panel` block. Its `schema` is a list of form schema nodes; a `FormFieldNode` is one field, with a key, a `FormComponent` and its props.

Add the form page to the controller (the `use` lines go at the top of the file):

```php
use Middag\Ui\Form\FormFieldNode;
use Middag\Ui\Navigation\BreadcrumbListBuilder;
use Middag\Ui\Shared\Enum\FormComponent;

#[Route('/contacts/new', name: 'contacts.new', methods: ['GET'])]
public function create(): InertiaResponse
{
    $statuses = [['value' => 'active', 'label' => 'Active'], ['value' => 'archived', 'label' => 'Archived']];

    $contract = PageBuilder::page('contacts.new')
        ->title('New contact')
        ->breadcrumbs(static fn (BreadcrumbListBuilder $trail) => $trail->item('Contacts', '/contacts')->current('New'))
        ->region('content', function (RegionBuilder $region) use ($statuses): void {
            $region->formPanel('contact_form', '/contacts', 'POST', [
                new FormFieldNode('name', FormComponent::Text, ['label' => 'Name', 'required' => true]),
                new FormFieldNode('email', FormComponent::Email, ['label' => 'Email', 'required' => true]),
                new FormFieldNode('status', FormComponent::Select, ['label' => 'Status', 'options' => $statuses]),
            ], ['status' => 'active'], data: [
                'meta' => ['validation' => 'both', 'submitLabel' => 'Save contact', 'cancelHref' => '/contacts'],
            ]);
        })
        ->build();

    return InertiaAdapter::page($contract);
}
```

- `formPanel($key, $action, $method, $schema, $values)` posts to `$action`. The method is `POST`, `PUT` or `PATCH`, and goes on the wire in lowercase.
- `required` in the props is a hint for the client. With `meta.validation` at `both`, the client checks it before it submits, and the server checks the submission again.
- `meta` replaces the default `meta` as a whole, so keep `validation` in it. `submitLabel` and `cancelHref` set the submit label and where Cancel goes.

The server validates with a framework form request. Its rules are Symfony constraints:

```php
<?php

declare(strict_types=1);

namespace App\Contacts;

use Middag\Framework\Http\Request\AbstractFormRequest;
use Symfony\Component\Validator\Constraints as Assert;

final class ContactRequest extends AbstractFormRequest
{
    public function rules(): array
    {
        return [
            'name' => [new Assert\NotBlank(), new Assert\Length(max: 100)],
            'email' => [new Assert\NotBlank(), new Assert\Email()],
            'status' => new Assert\Choice(choices: ['active', 'archived']),
        ];
    }
}
```

Add the action that stores the contact:

```php
use Middag\Framework\Exception\MiddagValidationException;
use Symfony\Component\HttpFoundation\RedirectResponse;
use Symfony\Component\HttpFoundation\Response;

#[Route('/contacts', name: 'contacts.store', methods: ['POST'])]
public function store(ContactRequest $request): RedirectResponse
{
    /** @var array{name: string, email: string, status: ?string} $data */
    $data = $request->validated();

    if ($this->store->emailExists($data['email'])) {
        throw new MiddagValidationException('The contact was not saved.', ['email' => 'This email is already in use.']);
    }

    $this->store->add(['name' => $data['name'], 'email' => $data['email'], 'status' => $data['status'] ?? 'active']);
    $this->flash('success', 'Contact saved.');

    return $this->redirectToRoute('contacts.index', [], Response::HTTP_SEE_OTHER);
}
```

What happens on a failure:

1. When a rule fails, the form request throws `MiddagValidationException` before the action runs. The action throws the same exception for a check only it can make.
2. On an Inertia visit, the framework keeps the field errors for the next request, adds the exception message as an `error` flash message and answers `303` back to the form.
3. The next request shares the errors as the `errors` prop, a `FormErrors` map. The Inertia client reads it, and the form shows each message under its field. A key that is no field, such as `_`, shows above the form.

On success, `flash('success', ...)` queues a toast for the next page and the `303` goes to the list.

## 8. Delete a contact

The row action of step 6 sends `DELETE /contacts/{id}` after the user confirms. Add the route:

```php
#[Route('/contacts/{id}', name: 'contacts.delete', requirements: ['id' => '\d+'], methods: ['DELETE'])]
public function delete(int $id): RedirectResponse
{
    $this->store->delete($id);

    return $this->redirectBack(fallback: '/contacts');
}
```

`redirectBack()` answers `303` to the referring page, so the table comes back with the sort, search, filter and page it had. The table sent the request as a partial reload of `contract`, so only the contract comes back: a flash message queued here would not reach the page. The row that goes away is the feedback.

## 9. Check that it works

Ask for the page as an Inertia visit and read the table state the server applied:

```bash
curl -s -H 'X-Inertia: true' \
  'http://127.0.0.1:8000/contacts?contacts%5Bsort%5D=name&contacts%5Bdirection%5D=desc&contacts%5Bfilter%5D%5Bstatus%5D=active' \
  | php -r '$p = json_decode(stream_get_contents(STDIN), true); $t = $p["props"]["contract"]["layout"]["regions"]["content"][0]; echo $p["component"], " ", $t["type"], " ", $t["key"], " ", json_encode($t["data"]["sort"]), " ", json_encode($t["data"]["filters"]["applied"]), PHP_EOL;'
```

The output is:

```text
Page dense_table contacts {"column":"name","direction":"desc"} {"status":"active"}
```

Then check the flows in the browser:

- **New contact** opens the form. Submit it with an empty name: the client shows the error before any request. Submit an email that is already listed: the server answers and the error shows under **Email**, with a toast.
- A valid submission lands on the list with a **Contact saved.** toast.
- **Delete** on a row asks for confirmation with the contact's name, then the row goes away and the table keeps its state.

## Where it's consumed

| Consumer | How |
|---|---|
| `middag-io/framework` | Sends the contract as an Inertia response (`InertiaAdapter::page()`), renders its form DSL to form schema nodes, and shares `flash` and `errors`. |
| Host adapters (Moodle, WordPress) | Serve the same controllers and contracts inside the host, through the framework. |
| `@middag-io/react` (NPM) | Renders the contract with `ContractPage`. |

## Next

- [How-to guides for ui](/framework/how-to/ui/crud-page): a CRUD page with `CrudBuilder`, a server-mode table, forms, actions and notifications.
- [UI wire contract](/framework/reference/ui/wire-contract): every key of the JSON this page produced.
- [PHP-React map](/framework/reference/ui/php-react-map): which React component renders each block, field and target.
- [Architecture](/framework/explanation/ui/architecture): the PageContract system, the composition levels, the concern-first layout, and why nothing here renders.
- [Page Composition Contract](/framework/reference/ui/composition-levels-and-capabilities): the L1-L3 PHP entry points and the `PageContract`/`BlockDescriptor` shape.
