---
title: 'framework — Form Lifecycle & Validation Reference'
---

# Form Lifecycle & Validation Reference

Reference for how a `Form` moves from construction to submission, how field-level
validation is enforced, and how the `FormRequest` and DTO paths relate to it. Backs [FW-019](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-019-argument-resolution-and-input.md) as well.
Backs [FW-003](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-003-schema-first-forms-form-request-escalation.md).

## Lifecycle

| Stage | Trigger | What happens |
|---|---|---|
| Construct | The container builds the form (autowired, a new instance per resolution) | `AbstractForm` takes a `FormValidatorInterface`; the form starts unsubmitted. |
| Hydrate | `FormValueResolver`, only on a request method that is not safe | `hydrate(array $input)` normalizes the payload against the schema, then stores it on the form's `FormState`. On `GET` and other safe methods the form is left unhydrated: the initial render state. |
| Validate | The same resolver call, right after hydrate | `validate()` walks `schema()` against the submitted values through the validator; errors are attached to the form state. |
| Submit | The controller reads `isSubmittedAndValid()` | `true` only when the form was hydrated and `errors() === []`. `validated()` returns the submitted values of the declared fields. |

The normalization is `InputNormalizer`: strings are trimmed, `''` becomes `null`, values are typed against the field, a checkbox or switch absent from the input is `false`, and the value posted for a read-only field is discarded. `validated()` returns only the fields `schema()` declares (layout elements flattened, display-only fields left out), so forwarding it to a service never mass-assigns undeclared input. `state()` still holds the whole submission, to repopulate the form.

`FormValueResolver` (`@api`) is an argument value resolver, not a framework-specific chain. It runs when a controller action type-hints a `FormInterface` subclass, takes the form from the locator of services tagged `middag.form` (a class implementing `FormInterface` is tagged when discovered), and never throws for invalid input: the form carries its errors and the controller decides what to do with them. A form that is not registered fails with a message that says to register it as a service.

## Declaring a schema

```php
final class SiteForm extends AbstractForm
{
    public function schema(): array
    {
        return [
            FieldFactory::text('name')->label('site.name', 'ecommerce')->required()->max(255),
            FieldFactory::url('url')->label('site.url', 'ecommerce')->required(),
            FieldFactory::select('provider')->label('site.provider', 'ecommerce')
                ->options(['eduzz' => 'provider.eduzz', 'woocommerce' => 'provider.woocommerce'])
                ->required(),
            FieldFactory::password('api_key')->label('site.api_key', 'ecommerce')
                ->visibleWhen('provider', ConditionOperator::In, ['eduzz'])
                ->requiredWhen('provider', ConditionOperator::In, ['eduzz']),
        ];
    }
}
```

Field names must match `/^[a-z][a-z0-9_]*$/` (snake_case) and cannot be one of the
reserved names `id`, `submit`, `cancel`, `save`, `_token` — enforced at construction, not
left to convention.

### Field factory

`FieldFactory` is the supported way to create a field (`@api`). The concrete field classes are `@api` too, so a method can declare a more specific return type.

| Method | Field | Notes |
|---|---|---|
| `text` / `textarea` | Text | — |
| `email` / `password` / `url` | Text variant | Same `TextField` class, distinguished by an explicit `FieldType` — no separate class per variant. |
| `integer` / `decimal` | Numeric | `max`/`min` bound the numeric value itself, not a string length. |
| `checkbox` / `toggle` | Boolean | — |
| `date` / `datetime` | Date | — |
| `duration` | Duration | — |
| `select` / `multiselect` / `radio` | Choice | `options()` (static array); `select` and `multiselect` also take `optionsFrom()` (lazy loader). |
| `entityPicker` | Entity reference | — |
| `file` | Upload | — |
| `header` / `display` | Static | No submitted value. |
| `hidden` | Hidden | — |

### Common fluent methods (every field)

| Method | Effect |
|---|---|
| `label(key, component)` / `help(key, component)` | i18n intent, resolved through the translation contract — never a raw string. |
| `default(value)` | Seeds the rendered control and the client props. |
| `required()` | Statically required — enforced server-side and exposed to the renderer. |
| `readonly()` | Read-only, both internally and as a renderer prop. |
| `visibleWhen` / `hiddenWhen` / `disabledWhen` | Conditional UI behaviour — **client-only**, not enforced by the server. Each reaches the client as a `middag-io/ui` `FormCondition`. |
| `requiredWhen` | Conditional requirement — the one condition kind the server also evaluates. Operators: `matches` (an ECMAScript-and-PCRE common pattern, no delimiters or flags), `truthy`, `falsy`, `empty`, and the comparison operators. |
| `rule(Constraint)` | Attaches a raw Symfony `Constraint` (e.g. `new Assert\Email()`) — enforced server-side, never sent to the client. |
| `meta(key, value)` | Arbitrary metadata; the Inertia/React renderer does not forward it. |

Conditional behaviour is schema data (a `Condition` value object), not a procedural
callback — the same declaration renders correctly on every renderer target.

## Server-side validation

The form validator walks the schema and validates submitted values with the **Symfony Validator**, the one `ValidatorInterface` of the container, which a host replaces by binding its own.

| Field declaration | Server-side rule |
|---|---|
| `required()` / `requiredWhen()` evaluates true | `Assert\NotBlank` |
| `max(n)` / `min(n)` | A bound on the numeric value for numeric fields, on the length otherwise |
| number `min`, `max` and `step` | Enforced |
| date `min`, `max` and `step` | Enforced on the server only; `middag-io/ui` carries no date hint |
| file `maxSize` and `accept` | Enforced |
| `pattern(...)` | Anchored by the server as `/(*UTF)^(?:…)$/D`, read as ECMAScript under the `v` flag, as a browser reads an HTML `pattern` |
| `rule(Constraint)` | The given constraint, verbatim; never sent to the client |

A pattern the server cannot reproduce is refused with an `InvalidArgumentException` when the field is defined (`TextField::pattern()`), and the message names the construct that failed. The refused constructs are PCRE-only syntax, legacy octal escapes, Unicode properties that PCRE defines differently, unbalanced groups and classes, and a back reference into a repeated group. An optional field left empty (`null` or `''`) is skipped, which keeps comparison constraints from firing on nothing.

Violations come back per field as ui [`FieldMessage`](./ui/wire-contract#form-errors) objects (`{message, key, domain, params?}`): one when a single constraint fails, or a list when several fail. `message` is already resolved on the server; `key`, `domain` and `params` let a client render it in its own language. Param names have no delimiters (`limit`, `count`), and the posted value is never among them, so a posted password never reaches a flash message or a 422 body.

## `FormRequest` — standalone or companion validation

`AbstractFormRequest` is a second, independent validation path, not a subtype of `Form`. It works like Laravel's `FormRequest`. A subclass declares its rules as Symfony constraints:

```php
use Symfony\Component\Validator\Constraints as Assert;

final class SiteStoreRequest extends AbstractFormRequest
{
    public function rules(): array
    {
        return [
            'title' => [new Assert\NotBlank(), new Assert\Length(max: 255)],
            'email' => new Assert\Email(),
            'age'   => new Assert\Optional([new Assert\Type('integer'), new Assert\Positive()]),
        ];
    }
}
```

`FormRequestValueResolver` builds, hydrates and validates it when an action type-hints a `FormRequestInterface` subclass, before the action runs and after the access gate.

- **Input.** Query and body are merged and the body wins. Values are trimmed and then `''` becomes `null`, in nested arrays too; `password`, `current_password`, `password_confirmation` and the paths of `$trimExcept` are not trimmed. Uploaded files are not input. A malformed JSON body is a `JsonException`, answered as a 400.
- **`validated()`** returns only declared fields, and of a nested `Assert\Collection` only its keys. Under a `When` or an `AtLeastOneOf` only the branch that ran contributes keys.
- **Failure** throws `MiddagValidationException`: a 422 for a JSON client, or the flashed errors and a 303 back for an Inertia visit.
- **Differences from Laravel:** rules are Symfony constraints, access is `#[Auth]` on the action (there is no `authorize()`), a failure is a 422 or the Inertia error bag with no redirect-back properties, and files stay outside the input.

### When to use which

| Scenario | Mechanism |
|---|---|
| Field-level rules, simple conditional requirements | `schema()` on the `Form` alone. |
| Cross-field or database-backed validation on top of a form | Both: the action type-hints the `Form` and a `FormRequest` as two parameters; each resolver runs independently. |
| A pure REST endpoint with no UI | `FormRequest` alone, or a DTO. |
| Validation shared between a form and a REST endpoint over the same payload | The same `FormRequest` class, type-hinted by both actions. |

Pairing a `Form` with a `FormRequest` is a controller-signature convention, not a binding the framework reads. When both declare a rule for the same field, never duplicate it across the two.

## A DTO with Symfony's `#[Map*]` attributes

The third input path is a plain class whose properties carry Symfony `#[Assert\*]` constraints, mapped by Symfony's own attributes on the action argument:

```php
public function store(#[MapRequestPayload] TicketRequest $ticket): Response
{
    // $ticket is hydrated and validated before the action runs.
}
```

`#[MapRequestPayload]`, `#[MapQueryString]` and `#[MapUploadedFile]` read the body, the query string and an uploaded file, and the body and the query string stay apart. A `?string` from a form keeps `''`; `?int`, `?float` and `?DateTimeImmutable` from `''` are `null`. An out-of-format or impossible calendar date is a field error. A failed validation is the framework's 422, not Symfony's. The same properties can also carry [`#[Field]`](https://github.com/middag-io/middag-php-framework/blob/main/src/Form/Attribute/Field.php) (`@api`), which `FieldSchemaReader` reflects into the field list `schema()` returns, so one class can declare both form shape and validation.

## One error shape

A form, a `FormRequest` and a `#[Map*]` DTO all end in the same answer, whichever path failed:

| Request | Response |
| --- | --- |
| JSON or XHR client | `422` with `{success: false, error: 'validation_failed', message, errors}` |
| Inertia visit | The errors are flashed to the session and the answer is a `303` back; `FlashShareListener` re-shares them as the Inertia `errors` prop |

The 422 body is the `middag-io/ui` shape, not RFC 9457 and not Symfony's `violations` list. (A client that asks for `application/problem+json`, never an Inertia visit, gets RFC 9457 with `violations` instead.) Each field is keyed by the snake_case name the client sent, and a nested or indexed path is written in dot notation: a violation on `[tags][1]` or `items[0].streetName` is keyed `tags.1` or `items.0.street_name`. Each field error is a `FieldMessage` or a list of them.

The flash is not Symfony's flash bag. `FlashedErrors` has one writer and one reader: `flash(FormErrors $errors, ?string $bag = null)` and `pull(): FormErrors|FormErrorBags`. The errors are kept, serialized, in one session attribute that the read deletes. When the request carries an `X-Inertia-Error-Bag` header, the field map is nested under that bag name: in the 422 body `errors` becomes `{bag: {field: ...}}`, and on the flash path `pull()` returns a `FormErrorBags` (see [Error bags](./ui/wire-contract#error-bags)). Nothing queued reads back as an empty `FormErrors`.

## i18n

Labels, help text, option lists and validation error messages never carry a raw string.
`label()` / `help()` resolve to a translatable message (translation key and host domain);
Violation messages go through the host's Symfony `TranslatorInterface` (domain `validators`). `ViolationKeyMap` maps a constraint code to a short dotted key, because a Moodle string id accepts only identifier characters; a host replaces the map to change the keys. Without a configured translator, Symfony's default English messages pass through unchanged.
