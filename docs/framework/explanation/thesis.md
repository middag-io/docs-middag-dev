---
title: 'Framework Thesis'
---

# Framework Thesis

The framework is Symfony-like, and Laravel-like where it helps. Symfony components do the work underneath. A thin layer of Laravel-style ergonomics sits on top, for the code a developer writes every day.

## Symfony underneath

The framework builds on Symfony components and PSR contracts instead of writing its own. A host adapter swaps the parts that touch the host and leaves the rest alone.

| Concern             | What runs underneath                                                                                            |
| ------------------- | --------------------------------------------------------------------------------------------------------------- |
| HTTP                | `HttpKernel` and `HttpFoundation`, with PSR-15 as an optional edge ([HTTP kernel](../reference/psr15-bridge-and-middleware)) |
| Services            | `DependencyInjection`, compiled to a container ([Kernel Boot Lifecycle](../reference/kernel-boot-lifecycle))   |
| Typed events        | `EventDispatcher` ([Events × Hooks × Host Bridge](../reference/events-hooks-host-bridge))                                  |
| Commands and queues | `Messenger` ([Dispatch, Handlers & Scheduling](../reference/command-bus))                                       |
| Session and CSRF    | `HttpFoundation` session and `security-csrf`                                                                    |
| Mail, cache, HTTP   | `Mailer`, `Cache`, `HttpClient` and `Translation` contracts                                                     |

When a Symfony contract does the job of a port, the port is that contract. An adapter implements the contract and the framework builds the rest on top of it ([Adapter Port Catalog](../reference/bridge-contracts)).

## Laravel-like on top

Some call sites are not part of the dependency graph: a host callback, a view, a one-line script. For those, and for the shortest path through a form or a record, the framework offers the names a Laravel developer expects.

| Name          | What it gives you                                                                                                                      |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Facades       | static entry points over container services, with a slot per product ([Principles & Patterns](./principles-and-patterns))              |
| `FormRequest` | a request class that validates before the action runs ([Form Lifecycle & Validation](../reference/form-lifecycle-and-validation))      |
| `Model`       | an Active Record over the host database ([Active Record (Eloquent Compatibility)](../reference/active-record-eloquent-compatibility)) |

## The naming rule

A Laravel name in the framework means Laravel behaviour, or a documented difference. A name never promises behaviour it does not have. Where behaviour differs, the page for that type says so, and [Coming from Laravel](/libraries/reference/coming-from-laravel#framework) lists the differences. Where a feature is plain Symfony, [Works like Symfony](/libraries/reference/works-like-symfony#framework) lists what it shares and where the framework adds to it.

The ergonomics layer is optional. Domain code does not need it: it depends on contracts, and a facade is a convenience for code that cannot receive an injected service.
