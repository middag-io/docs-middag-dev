---
title: 'ui — Use actions and targets'
---

# Use actions and targets

**Goal:** add actions to a page, a table row and an action grid, pick the target that does what you need, guard risky actions with a confirmation, and answer them on the server.

**Prerequisites:**

- An application that serves contract pages with `@middag-io/react` ([Getting Started](/framework/tutorials/ui/getting-started), steps 1 to 3).

## 1. Build an action

An `Action` has an `id`, a `label`, a `target` and an `intent`, plus an optional `icon`, `confirmation` and `capability`, and the flags `disabled` and `loading`:

```php
use Middag\Ui\Action\Action;
use Middag\Ui\Action\ActionTarget;
use Middag\Ui\Page\PageBuilder;
use Middag\Ui\Shared\Enum\ActionIntent;

$export = new Action(
    id: 'export',
    label: 'Export',
    target: ActionTarget::link('/reports/export.csv'),
    intent: ActionIntent::Secondary,
    icon: 'download',
);

// The same action, through the shortcut for page actions.
$export = PageBuilder::action('export', 'Export', ActionTarget::link('/reports/export.csv'), ActionIntent::Secondary, 'download');
```

- `intent` is the emphasis or risk of the control: `primary`, `secondary` (the default), `danger`, `success`, `warning`, `info`, `link` or `ghost`.
- `label` is a string or a `Translatable`.
- `disabled: true` shows the action locked. `loading: true` shows it busy and disabled, for work the server knows is still running.
- `capability` is an opaque token the host maps to a permission. The `0.69.0` client does not hide an action by it: leave out the actions the user cannot run, and guard their routes with `#[Auth]`.

## 2. Choose the target

`ActionTarget` has one named constructor per kind:

| Constructor | Kind | What it does |
| --- | --- | --- |
| `ActionTarget::link($href, external: false)` | `link` | Navigates to `$href`. |
| `ActionTarget::request($endpoint, HttpMethod::Post)` | `request` | Sends an HTTP request with the method (`Get`, `Post`, `Put`, `Patch`, `Delete`; default `Post`). |
| `ActionTarget::panel(?Size $size)` | `panel` | Opens the page's editable panel for the acting row. |
| `ActionTarget::modal($blocks, $title, ?Size $size)` | `modal` | Opens a dialog whose body is the given blocks; the reader stays on the page. |
| `ActionTarget::route($name, $params)` | `route` | Names a host route for the client to resolve. |

`link` and `request` refuse a `javascript:`, `data:` or `vbscript:` URL with an `InvalidArgumentException`.

Where you put the action decides which kinds `@middag-io/react` `0.69.0` runs:

| Kind | Page actions (`PageBuilder::actions()`) | Table row actions | Action grid items |
| --- | --- | --- | --- |
| `link` | yes | yes, with the row's values in `{field}` | yes |
| `request` | yes, then the page reloads | yes, then the table reloads `contract` | yes |
| `panel` | no | yes, when the editable panel is mounted ([Panel](#panel)) | no |
| `modal` | no | no | yes |
| `route` | no | no | no |

The client has no route resolver, so a `route` target does nothing. Build the URL on the server with your router and use `link` or `request`. A table bulk action always sends a request with the selected row keys, so give it a `request` target.

## 3. Ask for confirmation

Attach a `Confirmation` to an action that is hard to undo:

```php
use Middag\Ui\Action\Confirmation;
use Middag\Ui\Shared\Enum\HttpMethod;

$archive = new Action(
    id: 'archive',
    label: 'Archive',
    target: ActionTarget::request('/projects/42/archive', HttpMethod::Post),
    intent: ActionIntent::Danger,
    confirmation: new Confirmation(
        title: 'Archive this project?',
        message: 'Nobody can add tasks to an archived project.',
        confirmLabel: 'Archive',
        cancelLabel: 'Keep it',
        intent: ActionIntent::Danger,
    ),
);
```

- `title` and `message` are required; `confirmLabel` and `cancelLabel` replace the default button labels.
- `intent` sets the emphasis of the confirm button. Without it the dialog is neutral.
- The client asks before it runs the action, for page actions, table row and bulk actions, and action grid items.
- In a table, the message is filled in from the acting row (`'Archive {name}?'`), and a bulk action's message gets `{count}`, the number of selected rows.

## 4. Answer a request on the server

A `request` action is an Inertia visit. Answer it with a redirect, and use `303` so the client follows with a `GET`:

```php
use Symfony\Component\HttpFoundation\RedirectResponse;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Attribute\Route;

#[Route('/projects/{id}/archive', name: 'projects.archive', requirements: ['id' => '\d+'], methods: ['POST'])]
public function archive(int $id): RedirectResponse
{
    $this->projects->archive($id);
    $this->flash('success', 'Project archived.');

    return $this->redirectToRoute('projects.show', ['id' => $id], Response::HTTP_SEE_OTHER);
}
```

- A **page action** reloads every prop of the page it lands on, so the flash message shows as a toast.
- A **table row or bulk action** reloads only the `contract` prop. Answer with `redirectBack()` so the table keeps its sort, filters and page. Shared props such as `flash` are not part of that response, so a flash message queued here does not show; let the changed rows be the feedback.
- On an Inertia request the kernel turns a `301` or `302` after `PUT`, `PATCH` or `DELETE` into a `303`; after `POST` it keeps the status, so pass `303` yourself ([Redirects](/framework/reference/inertia-protocol#redirects)).

## 5. Open content in a modal

A `modal` target carries its body as blocks, the same block descriptors a region takes. In `0.69.0` the action grid runs it. An action grid item is a serialized action plus a `title` and a `description`:

```php
use Middag\Ui\Block\BlockBuilder;
use Middag\Ui\Region\RegionBuilder;
use Middag\Ui\Shared\Enum\Size;

$guide = new Action(
    id: 'statuses',
    label: 'Read the guide',
    target: ActionTarget::modal(
        [BlockBuilder::markdownPanel('status_guide', "A ticket moves through **open**, **pending** and **closed**.")],
        'Ticket statuses',
        Size::Small,
    ),
);

$page->region('content', function (RegionBuilder $region) use ($guide): void {
    $region->actionGrid('help', [
        [...$guide->jsonSerialize(), 'title' => 'Statuses', 'description' => 'What each ticket status means.'],
    ]);
});
```

`Size` is a request (`ExtraSmall`, `Small`, `Medium`, `Large`, `ExtraLarge`, `Full`) that the client rounds to its nearest step. A body that earns a URL of its own is a page: reach it with `link`.

## Panel

A `panel` target opens a side drawer that edits the acting row. It needs three things.

The page declares where the panel reads and saves. `{id}` is replaced with the row's key:

```php
$props = PageBuilder::page('agents.index')
    ->title('Agents')
    ->editablePanel('/agents/{id}/panel', submitEndpoint: null, width: 380)
    ->region('content', function (RegionBuilder $region) use ($columns, $rows): void {
        $region->denseTable('agents', $columns, $rows, [
            'rowActions' => [(new Action('edit', 'Edit', ActionTarget::panel(), icon: 'pencil'))->jsonSerialize()],
        ]);
    })
    ->toProps();

$contract = $props['contract'];
unset($props['contract']);

return InertiaAdapter::page($contract, $props);
```

The read endpoint answers JSON with `title`, the form `schema` (form schema nodes), and optionally `subtitle`, `values`, `submitLabel` and `cancelLabel`. The client saves the form with an Inertia visit to `submitEndpoint` (or to the read endpoint when it is `null`) with `submitMethod` (`Post` by default; `Get` and `Delete` throw an `InvalidArgumentException`). Answer the save with a `303`, as in step 4.

The client must mount the panel. No shell of `@middag-io/react` `0.69.0` does, so wrap the page when its props carry `editablePanel`:

```tsx
import { ContractPage, EditablePanelProvider, InlineEditablePanel } from "@middag-io/react";
import type { EditablePanelConfig, PageContract } from "@middag-io/react";
import { usePage } from "@inertiajs/react";

function Page() {
  const { props } = usePage<{ contract: PageContract; editablePanel?: EditablePanelConfig }>();
  const page = <ContractPage contract={props.contract} />;

  return props.editablePanel ? (
    <EditablePanelProvider config={props.editablePanel}>
      {page}
      <InlineEditablePanel />
    </EditablePanelProvider>
  ) : (
    page
  );
}
```

From `@middag-io/react` 0.70.0, `BasicShell` mounts the panel itself when the page props carry `editablePanel`. A `size` on the target prevails over the page `width` for that action.

## Fragments and `ActionResult`

`ActionResult`, `Fragment` and `RegionUpdate` describe a mutation result and partial updates (`refreshBlocks`, ready fragments, region update modes). They are provisional: the PHP types are `@internal`, and no first-party client reads them yet. You may return an `ActionResult` to a JSON client, but `@middag-io/react` `0.69.0` does nothing with it. Use redirects as above ([Fragments and mutation results](/framework/reference/ui/wire-contract#fragments-and-mutation-results)).

## What can go wrong

- **A button does nothing.** The target kind is not run where you put it (see the table in step 2), most often a `route` target, or a `modal` or `panel` target among the page actions.
- **A row's panel action does nothing.** The page has no `editablePanel`, or nothing mounts `EditablePanelProvider`.
- **The confirmation shows `{name}` literally.** Placeholders are filled in only for table row and bulk actions, from the row's fields.
- **The table loses its sort after a row action.** The handler redirected to the list URL without the query string. Use `redirectBack()`.
- **`ActionTarget href ...` or `ActionTarget endpoint ...` (`InvalidArgumentException`).** The URL uses a refused scheme.

## Reference

- [UI wire contract, Actions](/framework/reference/ui/wire-contract#actions): `Action`, `ActionTarget` and `Confirmation` on the wire.
- [Page composition contract, optional capabilities](/framework/reference/ui/composition-levels-and-capabilities#optional-capabilities-in-the-php-contract).
