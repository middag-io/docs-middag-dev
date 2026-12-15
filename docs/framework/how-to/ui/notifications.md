---
title: 'ui — Show notifications and flash messages'
---

# Show notifications and flash messages

**Goal:** tell the user what happened, with a flash message that survives a redirect or a notification that travels with the page, both shown as toasts by `@middag-io/react`.

**Prerequisites:**

- An application that serves contract pages with `@middag-io/react` ([Getting Started](/framework/tutorials/ui/getting-started), steps 1 to 3), with `FlashProvider` in the client entry.

## 1. Flash a message before a redirect

A flash message is kept in the session for the next request. Queue it in the action, then redirect:

```php
use Symfony\Component\HttpFoundation\RedirectResponse;
use Symfony\Component\HttpFoundation\Response;

public function store(InvoiceRequest $request): RedirectResponse
{
    $invoice = $this->invoices->create($request->validated());

    $this->flash('success', 'Invoice created.');
    if ($invoice->dueSoon()) {
        $this->flash('warning', 'This invoice is due in less than a week.');
    }

    return $this->redirectToRoute('invoices.show', ['id' => $invoice->id], Response::HTTP_SEE_OTHER);
}
```

- `flash($level, $message)` of the framework's `AbstractController` adds to the session's flash bag. Two calls for one level give a list of two messages. It throws a `LogicException` when the request has no session.
- On the next request, the framework shares the flash bag as the `flash` prop, a `FlashMessages` map from level to a list of strings, for example `{"success": ["Invoice created."]}`. Reading it empties the bag.
- The only levels are `success`, `error`, `info` and `warning`. Another key, a value that is not a string and a blank string are dropped.
- `FlashProvider` shows one toast per message, with the toast style of its level, on each visit that brings a new `flash`. A `flash` identical to the previous visit's shows no toast.

A failed validation adds its own `error` flash message, the message of the `MiddagValidationException` ([Validate a form and show its errors](/framework/how-to/ui/form-validation#_3-validate-on-the-server)).

## 2. Notify with the page

A notification is part of the page contract, so it needs no session. Add it with the builder:

```php
use Middag\Ui\Action\Action;
use Middag\Ui\Action\ActionTarget;
use Middag\Ui\Page\PageBuilder;
use Middag\Ui\Shared\Enum\NotificationLevel;
use Middag\Ui\Shared\ValueObject\Notification;

$page = PageBuilder::page('billing.index')->title('Billing');

if ($account->cardExpiresSoon()) {
    $page->notifyWarning('Your card expires this month.', 'Update your card');
}

if ($account->hasFailedPayment()) {
    $page->notify(new Notification(
        level: NotificationLevel::Error,
        message: 'The last payment failed.',
        title: 'Payment failed',
        dismissible: true,
        timeout: 0,
        action: new Action('retry', 'Review', ActionTarget::link('/billing/payments')),
    ));
}

return InertiaAdapter::page($page->build());
```

- `notifySuccess()`, `notifyInfo()`, `notifyWarning()` and `notifyError()` take a message and an optional title, each a string or a `Translatable`. `notify()` takes a full `Notification`.
- With a title, the toast shows the title as its heading and the message below it.
- `timeout` is in milliseconds. `0` keeps the toast until the user closes it; a negative value throws an `InvalidArgumentException`. Without a timeout the client uses its default.
- `dismissible` (default `true`) shows the close button.
- The client turns `action` into the toast's button only when its target is a `link` with an `http`, `https` or relative URL. Other targets are not rendered.

`ContractPage` shows the notifications each time a response brings the contract. That includes the partial reloads of a server-mode table: every sort or page change shows them again. Keep notifications for pages without such a table, or for states the user should see on every change.

## 3. Pick one

| Situation | Use |
| --- | --- |
| An action redirects, and the next page should say how it went. | A flash message. |
| The page itself has something to say, whatever the request before it. | A notification. |
| A table row or bulk action finished. | Neither fits: the table reloads only `contract`, so a flash message does not arrive, and a notification would show again on every later table change. Let the changed rows be the feedback. |
| A form failed validation. | The framework already flashes the error message and shares the field errors. |

## 4. Make sure a toaster is mounted

The toasts need a toaster on the page. `BasicShell` (the `basic` and `product` shells), `ImmersiveShell` and `AuthShell` mount one. A custom shell renders the `Toaster` export of `@middag-io/react` itself.

## What can go wrong

- **No toast after a redirect.** `FlashProvider` is not in the client entry, or the redirect went to a page outside the Inertia app.
- **No toast after a table row action.** Expected: see the table in step 3.
- **The same toast on every sort or page change.** A notification in the contract of a page with a server-mode table. Use a flash message for one-shot feedback.
- **`There is no session on the current request; cannot flash "..."`.** The route runs without a session. Flash only from routes that have one.
- **A message with an unknown level never shows.** `FlashMessages` keeps `success`, `error`, `info` and `warning` only.

## Reference

- [UI wire contract, Shared props](/framework/reference/ui/wire-contract#shared-props): `flash` and `errors`.
- [Page composition contract, optional capabilities](/framework/reference/ui/composition-levels-and-capabilities#optional-capabilities-in-the-php-contract): the `Notification` value object.
- [Inertia protocol, Shared props](/framework/reference/inertia-protocol#shared-props): which service shares `flash` and `errors`.
