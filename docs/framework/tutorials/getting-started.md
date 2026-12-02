---
title: 'framework — Getting Started'
---

# Getting Started with framework

Requires PHP `^8.3` (8.3, 8.4, 8.5 and 8.6 are supported; see [Platform](/libraries/reference/platform)). Install via Composer:

```bash
composer require middag-io/framework
```

A controller that loads your domain and renders an Inertia page — attribute routing, a domain service injected by the container, no host API in sight:

```php
use Middag\Framework\Http\Controller\AbstractController;
use Middag\Framework\Http\Inertia\InertiaAdapter;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Attribute\Route;

final class CourseController extends AbstractController
{
    #[Route('/courses', name: 'courses')]
    public function index(CourseCatalog $catalog): Response
    {
        // CourseCatalog is your own domain service, injected by the container.
        return InertiaAdapter::render('Courses/Index', [
            'courses' => $catalog->published(),
        ]);
    }
}
```

The controller code is host-neutral. In a standalone app, `RouteLoader` (`@api`, no host dependency) reads the `#[Route]` attributes into the `RouteCollection` that `HttpKernelFactory` takes:

```php
use Middag\Framework\Http\HttpKernelFactory;
use Middag\Framework\Http\Routing\RouteLoader;
use Symfony\Component\Routing\RouteCollection;

$routes = new RouteCollection();
$loader = new RouteLoader();

// One controller at a time...
$loader->loadRoutes($routes, $container, CourseController::class);
// ...or every controller with a #[Route] under some directories.
$loader->discoverRoutes($routes, $container, [__DIR__ . '/src/Controller']);

$kernel = (new HttpKernelFactory())->create($container, $routes);
```

Registering each route by hand with `new Route(...)` is the alternative; the [demo application](../reference/demo-standalone/) does that. The WordPress adapter's router runs the same loader for its controllers.

## Where it runs

| Target | How |
|--------|-----|
| **Standalone** | Implement `BootstrapInterface`, build the container with `ContainerFactory::build()`, and serve through `Http\StandaloneKernel`, the Symfony HttpKernel adapter over a PSR-15 handler. `Runtime\StandaloneRuntime` is the separate worker runtime ([Standalone Runtime](../reference/standalone-runtime)). |
| **Moodle** | The OSS `middag-io/moodle` adapter (`MoodleBootstrap` plus the bridge contracts). |
| **WordPress** | The OSS `middag-io/wordpress` adapter. |

## Next

- [Overview](../explanation/overview) — the OSS × MIDDAG boundary and licensing model.
- [Architecture](../explanation/architecture) — the four pillars, concern-first layout, and bridge contracts.
- [Bootstrap](../explanation/bootstrap-lifecycle) — boot phases and the concrete boot flow.
