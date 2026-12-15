---
title: 'ui — Validate a form and show its errors'
---

# Validate a form and show its errors

**Goal:** describe a form as a `form_panel` block, give the client its validation hints, validate the submission on the server, and show the errors under their fields and above the form.

**Prerequisites:**

- An application that serves contract pages with `@middag-io/react` ([Getting Started](/framework/tutorials/ui/getting-started), steps 1 to 3).
- A route that receives the submission. This guide posts a sign-up form to `POST /members`.

The server is the authority. The props of a field are hints the client checks before it submits; `middag-io/ui` validates nothing, and the framework validates the submission ([Submission and validation](/framework/reference/ui/wire-contract#submission-and-validation)).

## 1. Describe the fields

Each field is a `FormFieldNode`: a key, a `FormComponent` and a props map. Sections and groups arrange them.

```php
use Middag\Ui\Form\FormFieldNode;
use Middag\Ui\Form\FormGroupNode;
use Middag\Ui\Form\FormSectionNode;
use Middag\Ui\Shared\Enum\FormComponent;

$schema = [
    new FormSectionNode('identity', 'Identity', [
        new FormGroupNode('names', [
            new FormFieldNode('first_name', FormComponent::Text, ['label' => 'First name', 'required' => true]),
            new FormFieldNode('last_name', FormComponent::Text, ['label' => 'Last name', 'required' => true]),
        ], columns: 2),
        new FormFieldNode('email', FormComponent::Email, ['label' => 'Email', 'required' => true]),
    ]),
    new FormSectionNode('plan', 'Plan', [
        new FormFieldNode('plan', FormComponent::Radio, ['label' => 'Plan', 'required' => true, 'options' => [
            ['value' => 'free', 'label' => 'Free'],
            ['value' => 'team', 'label' => 'Team'],
        ]]),
        new FormFieldNode('company', FormComponent::Text, [
            'label' => 'Company',
            'visibleWhen' => ['field' => 'plan', 'operator' => 'equals', 'value' => 'team'],
            'requiredWhen' => ['field' => 'plan', 'operator' => 'equals', 'value' => 'team'],
        ]),
        new FormFieldNode('coupon', FormComponent::Text, [
            'label' => 'Coupon',
            'helpText' => 'Eight letters or digits.',
            'validation' => ['pattern' => '^[A-Z0-9]{8}$', 'patternMessage' => 'Use eight capital letters or digits.'],
        ]),
    ]),
];
```

- Use snake_case keys. The key is the field's name in `values`, in the submitted payload and in the error map; the framework keys its errors by the name the client sent.
- Every prop key is camelCase, and `label` is required. The common props are `label`, `placeholder`, `helpText`, `required`, `disabled`, `readOnly`, `validation` (`minLength`, `maxLength`, `pattern`, `patternMessage`) and the conditions `visibleWhen`, `hiddenWhen`, `requiredWhen` and `disabledWhen`.
- A `pattern` is a regular expression without delimiters or flags. The schema means a whole-value match, and the server anchors it, but the `0.69.0` client does not: it accepts a value that only contains a match. Write `^` and `$` yourself, as in the example.
- `select`, `radio`, `multiselect` and `native_select` take `options`, each `{value, label}` with string values.
- `FormGroupNode` lays its children out in 1 or 2 columns; any other number throws an `InvalidArgumentException`. `FormSectionNode` takes a label and an optional `defaultCollapsed`.

The [PHP-React map](/framework/reference/ui/php-react-map#form-field-components) lists every component and the field that renders it. A framework form (`AbstractForm`) renders to the same nodes, with the framework's `RendererRegistry`: `$renderers->get(RenderTarget::Props)->render($form)->props['schema']`.

## 2. Put the form on the page

```php
use Middag\Ui\Page\PageBuilder;
use Middag\Ui\Region\RegionBuilder;

$contract = PageBuilder::page('members.new')
    ->title('Join')
    ->region('content', function (RegionBuilder $region) use ($schema): void {
        $region->formPanel('member_form', '/members', 'POST', $schema, ['plan' => 'free'], data: [
            'meta' => [
                'validation' => 'both',
                'submitLabel' => 'Create account',
                'cancelLabel' => 'Back',
                'cancelHref' => '/',
            ],
        ]);
    })
    ->build();
```

- `formPanel($key, $action, $method, $schema, $values)`. The method is `POST`, `PUT` or `PATCH`; it goes on the wire in lowercase. The client submits with an Inertia visit to `$action`.
- `values` seeds the fields. An optional field the user leaves empty is sent as `null`, never as `''`.
- `meta.validation` is `both` (the default: client and server), `client` or `server` (the client sends without checking). `data` merges over the defaults key by key, so a `meta` you pass replaces the default `meta` whole: keep `validation` in it.
- Cancel goes to `meta.cancelHref`, or back in the history without one. When the form has changes, the client asks first.

## 3. Validate on the server

A framework form request validates the payload before the action runs:

```php
use Middag\Framework\Http\Request\AbstractFormRequest;
use Symfony\Component\Validator\Constraints as Assert;

final class MemberRequest extends AbstractFormRequest
{
    public function rules(): array
    {
        return [
            'first_name' => [new Assert\NotBlank(), new Assert\Length(max: 60)],
            'last_name' => [new Assert\NotBlank(), new Assert\Length(max: 60)],
            'email' => [new Assert\NotBlank(), new Assert\Email()],
            'plan' => new Assert\Choice(choices: ['free', 'team']),
            'company' => new Assert\Optional(new Assert\Length(max: 120)),
            'coupon' => new Assert\Optional(new Assert\Regex('/^[A-Z0-9]{8}$/')),
        ];
    }
}
```

```php
use Middag\Framework\Http\Controller\AbstractController;
use Symfony\Component\HttpFoundation\RedirectResponse;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Attribute\Route;

#[Route('/members', name: 'members.store', methods: ['POST'])]
public function store(MemberRequest $request): RedirectResponse
{
    $data = $request->validated();
    // ... save the member

    $this->flash('success', 'Welcome aboard.');

    return $this->redirectToRoute('home', [], Response::HTTP_SEE_OTHER);
}
```

The conditions of step 1 run on the client only: a form request does not read `requiredWhen`. Write the same rule in `rules()` (for example with Symfony's `When` constraint), or use a framework form, whose `requiredWhen` the server also evaluates.

When a rule fails, the request never reaches the action. On an Inertia visit the framework:

1. keeps the errors for the next request, as a `FormErrors` map;
2. adds the exception message (`Validation failed`) as an `error` flash message;
3. answers `303` to the page the form came from.

The next request shares the errors as the `errors` prop. The Inertia client hands them to the form, which shows each message under the field with the same key. A key that matches no field, such as `_` or a dotted path, shows in an alert above the form. Each message is a `FieldMessage` (`message`, `key`, `domain`, `params`); the client prints `message`, or translates `key` when it owns the translations.

A JSON client gets a `422` with the same map instead ([One error shape](/framework/reference/form-lifecycle-and-validation#one-error-shape)).

## 4. Report an error only the action can check

Some checks need your data: a unique email, a coupon that expired. Throw `MiddagValidationException` from the action with a map of field names to messages. The framework answers it exactly as a failed rule:

```php
use Middag\Framework\Exception\MiddagValidationException;

if ($this->members->emailExists($data['email'])) {
    throw new MiddagValidationException('The account was not created.', [
        'email' => 'This email already has an account.',
    ]);
}

if (!$this->billing->available()) {
    throw new MiddagValidationException('The account was not created.', [
        '_' => 'Sign-up is paused. Try again in a few minutes.',
    ]);
}
```

The message (`The account was not created.`) becomes the `error` toast. The `_` key carries an error for the whole form.

## 5. Send errors with the page itself

A page that already knows about errors, such as a draft saved with invalid data, can put them in the block. `errors` in the block data is a `FormErrors`:

```php
use Middag\Ui\Form\FieldMessage;
use Middag\Ui\Form\FormErrors;

$region->formPanel('member_form', '/members', 'POST', $schema, $draft, data: [
    'errors' => new FormErrors([
        'email' => new FieldMessage('This email already has an account.', 'email_taken', 'members'),
        'coupon' => ['Too short.', 'Use capital letters.'],
    ]),
]);
```

A field error is a string, a `FieldMessage` or a list of either. `FormErrors` always serializes as a JSON object, so an empty map is `{}`. The client shows these errors when the page renders, and again after it resets the form for new `values`.

## What can go wrong

- **`A form panel submits with POST, PUT or PATCH, "get" given.`** A form never submits with `GET` or `DELETE`. Use a `link` or a `request` action for those.
- **The error shows above the form instead of under the field.** The error key and the field key differ. Use the same snake_case key in the schema and in the rules, and dotted keys only for errors that are not about one field.
- **The client blocks a submit the server would accept.** The client builds its checks from the props, and an optional `select` or `date` seeded with `null` can fail them. Set `meta.validation` to `server` for that form; the server still validates.
- **A `date` or `datetime` field throws `InvalidArgumentException`.** Its `min`, `max` or `step` hint is not in the format of the component ([Field value formats](/framework/reference/ui/wire-contract#field-value-formats)).
- **`TypeError` from `formPanel()`.** An entry of `$schema` is an array. Each entry is a `FormFieldNode`, `FormGroupNode`, `FormSectionNode` or `FormHeaderNode`.
- **Two forms on one page.** The `0.69.0` form sends no error bag, so the errors come back as one flat map. Give the fields of each form distinct keys.

## Reference

- [UI wire contract, Forms](/framework/reference/ui/wire-contract#forms) and [Form errors](/framework/reference/ui/wire-contract#form-errors).
- [Form lifecycle and validation](/framework/reference/form-lifecycle-and-validation): the framework form DSL, form requests and the error shape.
