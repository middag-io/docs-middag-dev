---
title: 'moodle adapter — Inertia Pages'
---

# Render a React page with Inertia

**Goal:** answer a route with an Inertia page that React renders inside Moodle's page layout, post from the page with the sesskey, and send flash messages and validation errors back to it.

**Prerequisites:**

- A plugin with a kernel and a composition root ([Getting started](/framework/tutorials/moodle/getting-started)). This guide calls it **Acme Notes**, component `local_acmenotes`, composition root `local_acmenotes\app\Bootstrap`.
- Node 22 and npm, to build the React entry. Moodle never runs Node: you ship the build.

The adapter binds the plugin's Inertia configuration in `MoodleBootstrap::configure()`. On the first visit of a page it prints Moodle's header and footer around the mount element and the page data, and calls `init()` of the plugin's AMD module `local_acmenotes/inertia_app`, which loads the React build. Later visits are Inertia's JSON requests.

| Piece | Where |
| --- | --- |
| The route that answers the page | a controller extending `Http\Controller\AbstractController` |
| The mount id | `InertiaConfiguration::$appId`, `app` by default |
| The AMD entry Moodle loads | `amd/src/inertia_app.js` and `amd/build/inertia_app.min.js` |
| The React build it loads | `ui/` built to `dist/app.js` and `dist/app.css` |

## 1. Give the mount element the plugin's id

The default mount id is `app`. Give it an id of your plugin, so it cannot clash with anything else on a Moodle page. In the composition root, after `MoodleBootstrap::configure()`, replace the configuration with one built from the adapter's:

```php
use Middag\Framework\Http\Inertia\InertiaConfiguration;
use Middag\Moodle\Http\Inertia\MoodleInertiaBootstrap;
use Symfony\Component\DependencyInjection\Reference;

// In Bootstrap::definitions(), after MoodleBootstrap::configure():
$builder->register(InertiaConfiguration::class, InertiaConfiguration::class)
    ->setFactory([self::class, 'inertiaConfiguration'])
    ->setArguments([new Reference(RouterInterface::class)]);

// In Bootstrap:
public const string APP_ID = 'acmenotes-app';

public static function inertiaConfiguration(RouterInterface $router): InertiaConfiguration
{
    $base = MoodleInertiaBootstrap::configuration($router, Kernel::COMPONENT);

    return new InertiaConfiguration(
        version: $base->version,
        bundlePath: $base->bundlePath,
        urlGenerator: $base->urlGenerator,
        htmlBootstrap: $base->htmlBootstrap,
        appId: self::APP_ID,
    );
}
```

`bundlePath` is `amd/build/inertia_app.min.js` of the plugin; the asset version of the pages follows that file.

## 2. Write the AMD entry

Moodle loads JavaScript through AMD modules. The entry is a thin module whose `init()` adds the React build to the page once. Create `amd/src/inertia_app.js`:

```js
define(['core/config'], function (Config) {
  var started = false

  return {
    init: function () {
      if (started) {
        return
      }
      started = true

      var base = Config.wwwroot + '/local/acmenotes/dist/'
      var rev = '?rev=' + encodeURIComponent(Config.jsrev)

      var link = document.createElement('link')
      link.rel = 'stylesheet'
      link.href = base + 'app.css' + rev
      document.head.appendChild(link)

      var script = document.createElement('script')
      script.type = 'module'
      script.src = base + 'app.js' + rev
      document.head.appendChild(script)
    },
  }
})
```

Moodle serves `amd/build/inertia_app.min.js`: the same code, minified, with the module id as the first argument of `define()`, `define("local_acmenotes/inertia_app", ["core/config"], function (Config) { ... })`. Build it with Moodle's `grunt amd`, or keep the two files in step by hand as the boilerplate does.

## 3. Write and build the React entry

Create `ui/package.json`:

```json
{
  "name": "local-acmenotes-ui",
  "private": true,
  "type": "module",
  "scripts": {
    "build": "tsc --noEmit && vite build"
  },
  "devDependencies": {
    "@inertiajs/react": "^3.0.0",
    "@types/react": "^19.0.0",
    "@types/react-dom": "^19.0.0",
    "@vitejs/plugin-react": "^4.0.0",
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "typescript": "^5.7.0",
    "vite": "^6.4.5"
  }
}
```

Create `ui/src/main.tsx`. The `id` must equal `Bootstrap::APP_ID`: Inertia reads the first page from the `<script type="application/json" data-page="acmenotes-app">` element the adapter prints:

```tsx
import type { ComponentType } from 'react'
import { createRoot } from 'react-dom/client'
import { createInertiaApp } from '@inertiajs/react'
import Notes from './pages/Notes'

const pages: Record<string, ComponentType<any>> = { Notes }

createInertiaApp({
  id: 'acmenotes-app',
  resolve: (name) => ({ default: pages[name] }),
  setup({ el, App, props }) {
    createRoot(el).render(<App {...props} />)
  },
})
```

Create `ui/src/pages/Notes.tsx`:

```tsx
import { router } from '@inertiajs/react'

export default function Notes({ greeting, pinUrl }: { greeting: string; pinUrl: string }) {
  return (
    <div>
      <p>{greeting}</p>
      <button type="button" onClick={() => router.post(pinUrl)}>
        Pin
      </button>
    </div>
  )
}
```

Create `ui/vite.config.ts`. The build has fixed file names, because the AMD entry names them. Moodle pages carry RequireJS, whose global `define` breaks UMD dependencies in the bundle; the banner shadows it:

```ts
import { resolve } from 'node:path'
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  define: { 'process.env.NODE_ENV': JSON.stringify('production') },
  base: './',
  build: {
    outDir: resolve(__dirname, '../dist'),
    emptyOutDir: true,
    cssCodeSplit: false,
    rollupOptions: {
      input: resolve(__dirname, 'src/main.tsx'),
      output: {
        banner: 'var define;',
        entryFileNames: 'app.js',
        chunkFileNames: '[name]-[hash].js',
        assetFileNames: (assetInfo) =>
          assetInfo.names?.some((name) => name.endsWith('.css')) ? 'app.css' : '[name]-[hash][extname]',
      },
    },
  },
})
```

Build it:

```bash
cd local/acmenotes/ui
npm install
npm run build
```

The build lands in `local/acmenotes/dist/`, which Moodle serves as static files.

## 4. Answer the route with the page

```php
<?php

declare(strict_types=1);

namespace local_acmenotes\http;

use Middag\Framework\Exception\MiddagValidationException;
use Middag\Framework\Http\Attribute\Auth;
use Middag\Framework\Http\Inertia\InertiaResponse;
use Middag\Moodle\Http\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Attribute\Route;

#[Auth(capabilities: ['notes.view'])]
#[Route('/app', name: 'acmenotes_app_')]
final class AppController extends AbstractController
{
    #[Route('/', name: 'index', methods: ['GET'])]
    public function index(): InertiaResponse
    {
        $title = get_string('pluginname', 'local_acmenotes');
        $this->setPageTitle($title);
        $this->setPageHeading($title);

        return $this->inertia('Notes', [
            'greeting' => 'Hello from Acme',
            'pinUrl' => $this->generateUrl('acmenotes_app_pin'),
        ]);
    }

    #[Route('/pin', name: 'pin', methods: ['POST'])]
    #[Auth(capabilities: ['notes.manage'])]
    public function pin(): Response
    {
        $this->handle();
        $this->flash('success', 'Pinned.');

        return $this->inertiaRedirect('acmenotes_app_index');
    }

    #[Route('/rename', name: 'rename', methods: ['POST'])]
    #[Auth(capabilities: ['notes.manage'])]
    public function rename(): Response
    {
        $this->handle();

        throw new MiddagValidationException('The note is invalid.', ['title' => 'Title is required.']);
    }
}
```

Add the controller to `Bootstrap::CONTROLLERS`, raise the plugin version or purge the caches, and open `/local/acmenotes/index.php/app/`.

- `inertia()` sets up `$PAGE` and returns the Inertia response. The first visit is the HTML of Moodle's layout around the mount; an Inertia visit is JSON.
- `inertiaRedirect()` answers a post with a redirect Inertia follows, so the page renders again with the new `flash` prop.
- A `MiddagValidationException` makes the kernel flash the field errors and redirect back with `303`; the next render carries them in the `errors` prop.
- The posts need no extra code for the sesskey: the adapter sets it in the `XSRF-TOKEN` cookie and Inertia sends it back as `X-XSRF-TOKEN`.

Every page also receives the adapter's shared props: `auth` (the user and the keys of the capability map the user holds), `navigation` (the plugin's navigation registry, empty when none is bound), `theme`, `scope` and `locale`, besides the framework's `flash`, `errors` and `csrfToken`. Moodle's notification queue is merged into `flash`.

To render pages from typed `middag-io/ui` page contracts with the `@middag-io/react` component library instead of your own components, start from the [Moodle plugin boilerplate](https://github.com/middag-io/moodle-local_middagboilerplate): its `HomeController` builds a `PageContract` and its `ui/src/main.tsx` renders it with `ContractPage`.

## What can go wrong

- **The page shows Moodle's layout and nothing inside it.** The AMD entry or the build is missing, or the browser console shows a 404 for `dist/app.js`. Run `npm run build` and check the path in `amd/build/inertia_app.min.js`.
- **Moodle loads an old AMD module.** Moodle caches JavaScript. Purge the caches after you change `amd/build/`.
- **React does not mount.** The `id` of `createInertiaApp()` is not `Bootstrap::APP_ID`.
- **`Mismatched anonymous define()` in the console.** The bundle has no `var define;` banner, so a UMD dependency called RequireJS's `define()`.
- **A post answers `403` with `csrf_token_mismatch`.** The request did not carry the `XSRF-TOKEN` cookie's value. Post through Inertia's `router`, or send the sesskey in the `X-CSRF-Token` header.
- **The page renders, but `navigation` is empty.** No `Middag\Ui\Navigation\Contract\NavigationRegistryInterface` is bound in the composition root. The boilerplate's `NavigationRegistry` is an example.

## Reference

- [Frontend Build & Theme Bridge](/framework/reference/adapters/moodle/frontend-build-detail): the build and the theme bridge on Moodle.
- [Inertia Protocol](/framework/reference/inertia-protocol): the framework's Inertia responses, redirects and shared props.
- [Navigation Integration](/framework/reference/adapters/moodle/navigation-integration-detail): the plugin's navigation in Moodle and in the `navigation` prop.
