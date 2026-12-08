---
title: 'wordpress adapter — Definitions and Settings'
---

# Register definitions, read options and add a settings page

**Goal:** register post types, taxonomies and shortcodes from value objects, read your plugin's options, and build a settings page that saves them, protected by your plugin's own capability.

**Prerequisites:**

- A plugin with a kernel ([Getting started](../../tutorials/wordpress/getting-started)). This guide calls it **Acme Notes**, component `acme-notes`, kernel `Acme\Notes\Core\Kernel`.
- A capability map with the key `settings.manage`, mapped to `acme_notes_settings` and granted on activation ([The capability map](../../reference/adapters/wordpress/configuration#the-capability-map)).

## 1. Register post types, taxonomies and shortcodes

The definition value objects describe what WordPress registers, and `DefinitionRegistrar` registers them. Call it on `init` from the kernel's `wire()`:

```php
use Middag\WordPress\Definition\DefinitionRegistrar;
use Middag\WordPress\Definition\PostTypeDefinition;
use Middag\WordPress\Definition\ShortcodeDefinition;
use Middag\WordPress\Definition\TaxonomyDefinition;

protected function wire(): void
{
    $this->on('init', static function (): void {
        (new DefinitionRegistrar())->register([
            new PostTypeDefinition('acme_note', 'Note', 'Notes', ['supports' => ['title', 'editor'], 'show_in_rest' => true]),
            new TaxonomyDefinition('acme_label', ['acme_note'], 'Label', 'Labels'),
            new ShortcodeDefinition('acme_note_count', static fn (): string => (string) wp_count_posts('acme_note')->publish),
        ]);
    });
}
```

- `PostTypeDefinition($slug, $singular, $plural, $args)` builds the labels from the two names and defaults to a private post type with an admin screen (`public => false`, `show_ui => true`, `supports => ['title']`). Keys in `$args` replace the defaults.
- `TaxonomyDefinition($slug, $objectTypes, $singular, $plural, $args)` defaults to a private, flat taxonomy with an admin screen.
- `ShortcodeDefinition($tag, $render)` registers the shortcode. Its output goes through `wp_kses_post()` before WordPress puts it on the page, unless the handler carries the framework's `#[TrustedOutput]` attribute and escapes its own output. A shortcode that returns the plugin's data checks access first, with `WpCallbackGate::isGranted()` ([Callbacks outside the kernel](../../reference/adapters/wordpress/routing-surfaces#callbacks-outside-the-kernel)).
- A new post type changes the rewrite rules. Delete `rewrite_rules` in `onActivate()` so WordPress rebuilds them on the next request.

Recurring work does not need a schedule of its own: run it as a recurring command ([Queue work and run recurring commands](./queue#_4-run-a-command-on-a-schedule)).

## 2. Read option values

Read a plain `wp_options` row with `OptionSupport`, and pass the default every time:

```php
use Middag\WordPress\Support\OptionSupport;

$perPage = (int) OptionSupport::get('acme_notes_per_page', 20);
```

For values a site owner may also set from the environment, use the framework's `ConfigResolverInterface` with your plugin's prefixes ([Configuration resolution](../../reference/adapters/wordpress/configuration#configuration-resolution)).

## 3. Add a settings page

`Settings\SettingsPageRegistrar` turns a tree of value objects (tabs, then sections, then fields) into Settings API calls, adds the page to a menu with your mapped capability, and gates the page before it renders. The adapter registers it in the plugin's container: inject it.

Keep the page in one class. The class's `#[Auth]` is the access of the page:

```php
<?php

declare(strict_types=1);

namespace Acme\Notes\WordPress\Settings;

use Middag\Framework\Http\Attribute\Auth;
use Middag\WordPress\Settings\Enum\FieldType;
use Middag\WordPress\Settings\Field;
use Middag\WordPress\Settings\Section;
use Middag\WordPress\Settings\SettingsPageRegistrar;
use Middag\WordPress\Settings\Tab;

#[Auth(capabilities: ['settings.manage'])]
final readonly class NotesSettings
{
    public const string PAGE = 'acme-notes-settings';

    public const string OPTION_GROUP = 'acme_notes_general';

    public function __construct(
        private SettingsPageRegistrar $registrar,
    ) {}

    /** @return list<Tab> */
    public function tabs(): array
    {
        return [
            new Tab('general', 'General', [
                new Section('acme_notes_display', 'Display', [
                    new Field(
                        'acme_notes_per_page',
                        'Notes per page',
                        FieldType::Number,
                        20,
                        attributes: ['min' => '1', 'max' => '100'],
                        sanitizer: static fn (mixed $value): int => max(1, min(100, (int) $value)),
                    ),
                    new Field('acme_notes_show_author', 'Show the author', FieldType::Checkbox, '1'),
                    new Field('acme_notes_digest_format', 'Digest format', FieldType::Select, 'text', options: [
                        'text' => 'Plain text',
                        'html' => 'HTML',
                    ]),
                ], description: 'How the note list looks.'),
            ]),
        ];
    }

    /** Wire on admin_init. */
    public function register(): void
    {
        $this->registrar->register(self::PAGE, self::OPTION_GROUP, $this->tabs(), 'settings.manage');
    }

    /** Wire on admin_menu. */
    public function addPage(): void
    {
        $this->registrar->addPage(
            'options-general.php',
            self::PAGE,
            'Acme Notes',
            'Acme Notes',
            'settings.manage',
            self::class,
            'renderPage',
            $this->renderPage(...),
        );
    }

    public function renderPage(): void
    {
        echo '<div class="wrap"><h1>' . esc_html(get_admin_page_title()) . '</h1>';
        echo '<form method="post" action="options.php">';
        settings_fields(self::OPTION_GROUP);
        do_settings_sections($this->registrar->tabPage(self::PAGE, $this->tabs()[0]));
        submit_button();
        echo '</form></div>';
    }
}
```

List the class in `hostEntries()` and wire it:

```php
protected static function hostEntries(): array
{
    return [NotesSettings::class];
}

protected function wire(): void
{
    $this->on('admin_init', static fn () => static::get(NotesSettings::class)->register());
    $this->on('admin_menu', static fn () => static::get(NotesSettings::class)->addPage());
}
```

- `register($page, $optionGroup, $tabs, $capabilityKey)` registers every field under one option group, with the mapped capability of the key. It filters `option_page_capability_{group}`, so `options.php` checks your capability instead of `manage_options`.
- `addPage($parentSlug, $page, $pageTitle, $menuTitle, $capabilityKey, $controller, $action, $render)` adds the page under a parent menu (`options-general.php` for **Settings**, or your plugin's own menu slug) with the mapped capability. Before `$render` runs, the page callback asks the gate for `$controller::$action`, the method whose `#[Auth]` decides; a refusal ends with `wp_die()` `401` or `403`. It returns the page's hook suffix, or `false`.
- `tabPage($page, $tab)` returns the slug a tab's sections register under, `{page}-{tab}`.
- The key has no default, and an unmapped key is a `LogicException`.

### Several tabs

Use one option group per tab: call `register()` once per tab, each with its own group, and print the active tab's group and sections. WordPress saves every option of the posted group and writes an empty value for the ones missing from the form, so a group shared by several tabs makes saving one tab erase the fields of the others.

### The value objects

- `Tab($slug, $title, $sections)`; `Section($id, $title, $fields, $description = '')`, whose description is printed, escaped, above the fields.
- `Field($name, $title, $type = FieldType::Text, $default = '', $options = [], $description = '', $attributes = [], $sanitizer = null, $html = '')`: `$name` is the option name, so each field is its own row in `wp_options`. `$options` holds the choices (`value => label`) of a `Select` or a `CheckboxList`. `$attributes` adds HTML attributes to the control.
- `FieldType` is a closed enum: `Text`, `Textarea`, `Number`, `Checkbox`, `CheckboxList`, `Select`, `Password`, `Email` and `RawHtml`. `RawHtml` prints the markup in `$html`.

### What happens on save

`options.php` checks the nonce and your mapped capability. Then, for each field, the sanitizer runs: when the current user lacks the capability, it keeps the stored value; otherwise it runs the field's `$sanitizer`, or the default of its type:

| Type | Stored value |
| --- | --- |
| `Text`, `Password`, `Select` | `sanitize_text_field()` |
| `Textarea` | `sanitize_textarea_field()` |
| `Email` | `sanitize_email()` |
| `Number` | the number, or `0` when the value is not numeric |
| `Checkbox` | `'1'` when checked, else `''` |
| `CheckboxList` | the checked values, each through `sanitize_text_field()` |
| `RawHtml` | `wp_kses_post()` |

Read the values as in step 2, with the same default as the field: the field's default applies only in the requests where `register()` ran.

## What can go wrong

- **`LogicException` from `register()`.** The capability key is not in the map, the option group is one of WordPress's own (`general`, `reading`, `options` and the other groups of `options.php`), or a field is named after an option of WordPress (`siteurl`, `default_role`, `users_can_register` and the rest) or of another group. Use your plugin's own group and option names.
- **`The service "...NotesSettings" cannot be read through Acme\Notes\Core\Kernel::get(): ...`.** List the class in `hostEntries()`.
- **The page shows no fields, or saving fails with `The ... options page is not in the allowed options list.`** `register()` did not run on that request. Call it on `admin_init`, which also runs on the `options.php` save.
- **A user who can open the page gets `403`.** The user lacks the mapped capability, or the menu and the page name different keys. Use the same key in `register()`, `addPage()` and the class's `#[Auth]`.
- **A value outside the choices or the limits is saved.** The default sanitizers do not check a `Select` value against `$options`, and `min` and `max` only limit the browser. Pass a `$sanitizer`.
- **The stored password is in the page source.** A `Password` field prints the stored value in its `value` attribute. Keep secrets in the environment and read them with the config resolver.
- **`Invalid HTML attribute name "..." on field "..."`** (`SettingsRenderException`). A key of `$attributes` is not a valid attribute name. The error comes when the page prints the field.
- **The post type does not exist yet.** The definitions exist only after the `init` callback ran. Code that uses them earlier, or on `init` before your callback, does not find them.

## Reference

- [Callbacks outside the kernel](../../reference/adapters/wordpress/routing-surfaces#callbacks-outside-the-kernel): how the settings page and shortcodes are gated.
- [Support layer](../../reference/adapters/wordpress/#support-layer): `OptionSupport`, `PostTypeSupport` and `ShortcodeSupport`.
- [Public surface](../../reference/adapters/wordpress/#public-surface): the `Settings` and `Definition` builders are `@api`.
