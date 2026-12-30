---
title: 'framework — Exception Hierarchy: Status Codes, Layer Matrix & Anti-Patterns'
---

# Exception Hierarchy: Status Codes, Layer Matrix & Anti-Patterns

Reference for the typed exception hierarchy in `middag-io/framework` — the status-code table, per-layer throw restrictions and anti-patterns to avoid. Backs [FW-010](https://github.com/middag-io/middag-php-framework/blob/main/docs/decisions/FW-010-typed-exception-hierarchy.md).

## Class hierarchy and status codes

`MiddagException` is abstract, extends `RuntimeException` and implements Symfony's `HttpExceptionInterface`. The status is per class: a subclass overrides `getStatusCode()`. `getHeaders()` carries headers that belong to the failure (`WWW-Authenticate` on a 401), and `getErrorCode()` lets a 4xx class declare its own machine code. Because the root is an HTTP exception, Symfony's `ErrorListener` reads the status and the log level of a framework exception with no second copy of the rules.

| Class | Extends | HTTP status | `error` code | Log level |
|---|---|---|---|---|
| `MiddagException` (abstract) | `\RuntimeException` | 500 | `server_error` | `error` |
| `MiddagDomainException` | `MiddagException` | 400 | `http_error` | `info` |
| `MiddagValidationException` | `MiddagDomainException` | 422 | `validation_failed` | `info` |
| `MiddagNotFoundException` | `MiddagDomainException` | 404 | `not_found` | `info` |
| `MiddagConflictException` | `MiddagDomainException` | 409 | `conflict` | `info` |
| `MiddagInfrastructureException` | `MiddagException` | 500 | `server_error` | `error` |
| `MiddagPersistenceException` | `MiddagInfrastructureException` | 500 | `server_error` | `error` |
| `MiddagDuplicateRecordException` | `MiddagPersistenceException` | 500 | `server_error` | `error` |
| `MiddagAuthenticationException` | `MiddagException` | 401 | `unauthorized` | `notice` |
| `MiddagAuthorizationException` | `MiddagException` | 403 | `forbidden` | `notice` |
| `MiddagCsrfTokenMismatchException` | `MiddagAuthorizationException` | 403 | `csrf_token_mismatch` | `warning` |
| `MiddagLifecycleViolationException` | `MiddagException` | 500 | `server_error` | `error` |

All classes live in `Exception/` and are imported directly by `throw` and `catch`, with no facade. `ErrorCode` holds the machine codes. `MiddagDomainException` and `MiddagInfrastructureException` are the two branch nodes under the single root. Any class without its own override inherits the root's 500. `#[WithHttpStatus]` is not used on a `MiddagException` subclass, because Symfony ignores it for an HTTP exception.

## How the kernel maps a throwable

A throwable raised on any step, a PHP `Error` included, becomes a `kernel.exception` event. Status, log and body are three separate steps ([Error responses](https://github.com/middag-io/middag-php-framework/blob/main/API-STABILITY.md#error-responses)).

**Status precedence.** First the host's mapping (the container parameter `middag.exceptions_mapping`), then the exception's own status, then `#[WithHttpStatus]` on a class the framework does not own, then 500. A request exception from HttpFoundation (an invalid `Host`, a malformed JSON body) is a 400. A routing failure is Symfony's 404, or 405 with `Allow`. The renderer reads the original exception through `getPrevious()`, so a wrapped exception keeps its error code, and `WrappedExceptionUnwrapListener` unwraps a Messenger wrapper to the exception that carries the highest status.

**One log line.** `ErrorListener` writes it once, at the level of the host's mapping, then `#[WithLogLevel]` on the class, then the default (`error` for a 5xx). A 400, 404 or 405 never logs at `warning` or above. A renderer never logs. The logger is the injected one wrapped in `RedactingLogger` and `FailSafeLogger`: a context key such as `password` or `token` reaches the log redacted, the trace carries no argument values, and a logger that throws does not change the response.

**Body.** One JSON envelope, whoever writes it: `{success: false, error, message}`. In WordPress it also has `request`, the id of the request.

| Status | `error` |
|---|---|
| any 5xx, a `MiddagException` included | `server_error` |
| 401 | `unauthorized` |
| 403 | `forbidden` |
| 403 from the CSRF check | `csrf_token_mismatch` |
| 404 | `not_found` |
| 405 | `method_not_allowed` |
| 409 | `conflict` |
| 422 | `validation_failed` |
| 429 | `rate_limited` |
| any other 4xx | `http_error` |

A request whose `Accept` lists `application/problem+json` (never an Inertia visit) gets RFC 9457 instead, with `type` of `urn:middag:error:<error code>`, `title`, `status`, `detail`, `code` and, on a 422, `violations`. An Inertia visit is never answered with JSON errors. The rendering goes through `ExceptionRendererInterface`: the host's renderer when bound, else `DefaultExceptionRenderer`, which shows the developer page only when the container's `kernel.debug` parameter is `true`.

**Messages.** Below 500 the response carries the exception's own message (a request exception's message stays on the wrapped exception, and the response says `Bad Request`). From 500, without debug, the response carries only a generic message and no class and no trace, whatever the exception says.

## Layer usage matrix

Which layer may throw which type. This is a code-review convention, not a static-analysis rule: nothing in the framework or its CI enforces it today.

| Layer | Allowed to throw |
|---|---|
| Domain | `MiddagDomainException`, `MiddagValidationException`, `MiddagNotFoundException` |
| Infrastructure (persistence, external I/O) | `MiddagInfrastructureException`, `MiddagPersistenceException` |
| Host boundary (adapters) | `MiddagInfrastructureException`, wrapping the host failure |
| Kernel / HTTP | `MiddagLifecycleViolationException`, `MiddagAuthenticationException`, `MiddagAuthorizationException` |
| Extensions | `MiddagDomainException`, `MiddagValidationException`, `MiddagNotFoundException`, `MiddagConflictException`, `MiddagAuthorizationException` — never infrastructure types directly; they delegate to the service that coordinates that concern |

`MiddagAuthenticationException` is reserved exclusively for the HTTP layer — domain/service code must never throw it directly. `MiddagCsrfTokenMismatchException` is raised by the access gate only. Any native exception (a database driver exception, for example) is wrapped into the matching framework exception before it crosses a layer boundary.

**Host adapter exceptions.** The Moodle adapter's own exceptions descend from the framework family: in `middag-php-moodle`, `MoodleAdapterException`, `MoodleConfigurationException`, `MoodleTransportException`, `MoodleVersionException` and `EmailNotSentException` all extend `MiddagInfrastructureException` (`src/Exception/`, on `main` and in release v1.19.1). The kernel maps them to a 500 through `getStatusCode()`.

### What an extension may throw

An extension is code that a host application adds on top of the framework: its services, data providers and controllers. It sits on the domain side of the matrix, plus authorization:

| Exception | Status | When an extension throws it |
|---|---|---|
| `MiddagDomainException` | 400 | A business rule or invariant fails |
| `MiddagValidationException` | 422 | Input fails validation; pass the field map as `errors:` (see [Validation errors](#validation-errors)) |
| `MiddagNotFoundException` | 404 | A lookup by id or criteria finds no record |
| `MiddagConflictException` | 409 | The moment does not allow the action, such as an order that is already closed |
| `MiddagAuthorizationException` | 403 | The caller lacks the permission for the action |

`MiddagNotFoundException` extends `MiddagDomainException`, so it belongs to the domain branch that the extension row already allows. The framework uses it the same way: `Model::findOrFail()` throws it when no record matches the key. An extension's service or data provider throws it when a record it was asked for does not exist, and the kernel answers 404.

An extension does not throw these types:

- `MiddagInfrastructureException` or `MiddagPersistenceException`: it delegates to the service that coordinates that concern, which wraps the host failure.
- `MiddagAuthenticationException`: only the HTTP layer throws it.
- `MiddagLifecycleViolationException`: only the kernel throws it, when code runs a register-phase operation outside its phase. Its docblock calls it a developer error, not a runtime failure: fix the call order instead of catching it.

## Validation errors

`MiddagValidationException` carries a map of field errors. Its constructor:

```php
public function __construct(
    string $message = 'Validation failed',
    private readonly array $errors = [],
    ?Throwable $previous = null,
)
```

- `errors` is the second parameter. Pass it by position or by name (`errors:`). It defaults to `[]`.
- The map type is `array<string, list<string|TranslatableInterface>|string|TranslatableInterface>`: each field maps to one message or a list of messages. A message is a plain string or a Symfony `TranslatableInterface`.
- The constructor passes code `0` to the parent, so the exception code is always `0`.
- `errors(): array` returns the map unchanged.
- `getStatusCode()` returns `422`.

```php
use Middag\Framework\Exception\MiddagValidationException;

throw new MiddagValidationException(
    message: 'Invalid contact',
    errors: [
        'name' => 'The name is required.',
        'email' => ['The email address is not valid.'],
    ],
);
```

```php
try {
    $service->save($input);
} catch (MiddagValidationException $e) {
    $fieldErrors = $e->errors(); // the map passed as errors:
    $status = $e->getStatusCode(); // 422
}
```

`errors()` is the only way to read the map. The kernel reads it to build the 422 body: see [One error shape](./form-lifecycle-and-validation#one-error-shape).

## Wrapping a native exception at a boundary crossing

```php
try {
    $record = $DB->get_record_or_die('middag_items', ['id' => $id]);
} catch (\dml_exception $e) {
    throw new MiddagPersistenceException("Failed to load item {$id}", previous: $e);
}
```

Always preserve `previous` — losing the original exception when wrapping destroys the debugging trail.

## Security rule

Any 5xx response carries only a generic message (`Server Error` for a 500) with no class and no trace, outside debug; the actual detail goes to the log only, redacted. A 4xx response never carries debug detail, and problem+json never does.

## Anti-patterns

- `throw new \Exception('...')` — a bare native exception bypasses the whole hierarchy; the kernel has no status to map it to.
- An extension throwing `MiddagInfrastructureException` directly instead of delegating to the coordinating service.
- Catching bare `\Exception` instead of `MiddagException` — this silently swallows genuinely unexpected PHP exceptions that should have been allowed to propagate.
- Exposing a stack trace in an API response.
- Wrapping a native exception without preserving `previous`.
- A `MiddagValidationException` thrown with no `errors` array attached — the client has nothing to map back onto the offending field.
- Putting `#[WithHttpStatus]` on a `MiddagException` subclass: Symfony ignores it, and a test refuses it.
