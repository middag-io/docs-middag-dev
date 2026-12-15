---
title: 'moodle adapter — Admin Settings'
---

# Declare admin settings and read them

**Goal:** declare your plugin's admin settings page with typed setting classes, give its keys your plugin's own prefix, and read the saved values from your code.

**Prerequisites:**

- A plugin built on the adapter ([Getting started](/framework/tutorials/moodle/getting-started)). This guide calls it **Acme Notes**, component `local_acmenotes`.

You never build `admin_setting_*` objects. You declare `Settings\Page` objects holding `Settings\Type\*` settings, and `Settings\SettingsResolver` turns them into Moodle's `admin_settingpage` objects. A `Settings\SettingsNamingPolicy` gives every key a prefix of your plugin.

| Artifact | Rule | With the prefix `acmenotes_`, extension `core` |
| --- | --- | --- |
| Config key | `{prefix}{extension}_{name}` | `acmenotes_core_perpage` |
| Admin page id | `{plugin short name}_{extension}_{page}` | `acmenotes_core_general` |
| Page label string | `settings_page_{page}` (extension `core`) | `settings_page_general` |
| Setting label string | `setting_{name}` (extension `core`) | `setting_perpage` |
| Setting description string | `{label}_desc`, used only when it exists | `setting_perpage_desc` |

The values are stored as the plugin's config, in `config_plugins` under `local_acmenotes`.

## 1. Declare the settings page

Create `settings.php`. It boots no kernel: Moodle includes it while it builds the admin tree.

```php
<?php

use Middag\Moodle\Settings\Page;
use Middag\Moodle\Settings\SettingsNamingPolicy;
use Middag\Moodle\Settings\SettingsResolver;
use Middag\Moodle\Settings\Type\Checkbox;
use Middag\Moodle\Settings\Type\Select;
use Middag\Moodle\Settings\Type\Text;

defined('MOODLE_INTERNAL') || die();

require_once __DIR__ . '/lib.php';

if ($hassiteconfig) {
    $resolver = new SettingsResolver(new SettingsNamingPolicy('acmenotes_'));
    $declared = [
        new Page('general', settings: [
            new Text('perpage', '20', param: PARAM_INT),
            new Checkbox('showauthor', '1'),
            new Select('digestformat', options: ['text', 'html'], default: 'text'),
        ]),
    ];

    foreach ($resolver->resolveExtensionPages('core', $declared, 'local_acmenotes') as $page) {
        $ADMIN->add('localplugins', $page);
    }
}
```

- `SettingsNamingPolicy('acmenotes_')` is your plugin's prefix. Without it the keys get the library's neutral `mdglib_` prefix, which any other plugin could use too.
- `resolveExtensionPages($extension, $pages, $component)` returns one `admin_settingpage` per `Page`. `core` is the extension of the plugin's own settings; a plugin split into extensions passes each extension's name, and its keys and strings carry that name (`acmenotes_shop_apikey`, `setting_shop_apikey`).
- Add the pages under `localplugins`, or under an admin category of your own.

The constructor arguments differ by type. Name them when in doubt:

| Type | Constructor |
| --- | --- |
| `Text` | `($name, $default, $label, $description, $param = PARAM_TEXT, $size = 30)` |
| `Checkbox` | `($name, $default = false, $label, $description)` |
| `Textarea` | `($name, $default, $label, $description, $rows = 8, $cols = 60)` |
| `Select` | `($name, $label, $description, $options = [], $default)` |
| `EncryptedPassword` | `($name, $label, $description)` |
| `Duration` | `($name, $default, $label, $description, $defaultUnit = 86400)` |

`$label` and `$description` are string identifiers of your language file; leave them null to use the names of the table above. `Settings\Type` has one class for each of Moodle's 22 setting types, among them `Autocomplete`, `Colourpicker`, `Htmleditor`, `Multicheckbox`, `Multiselect`, `Storedfile`, `Heading`, `Description` and `Link`.

## 2. Add the strings

```php
$string['settings_page_general'] = 'Acme Notes settings';
$string['setting_perpage'] = 'Notes per page';
$string['setting_perpage_desc'] = 'How many notes a page lists.';
$string['setting_showauthor'] = 'Show the author';
$string['setting_digestformat'] = 'Digest format';
$string['setting_digestformat_text'] = 'Plain text';
$string['setting_digestformat_html'] = 'HTML';
```

A `Select` whose options are a list of slugs (`['text', 'html']`) reads each label from `{label}_{value}`. An associative list (`['text' => 'Plain text']`) is shown as given.

Purge the caches, then open **Site administration > Plugins > Local plugins > Acme Notes settings**, or `/admin/settings.php?section=acmenotes_core_general`.

## 3. Read the values

Read a key through the framework's `ConfigResolverInterface`, which `MoodleBootstrap` binds to the plugin's config. Inject it:

```php
use Middag\Framework\Kernel\Contract\ConfigResolverInterface;

final readonly class NoteListing
{
    public function __construct(
        private ConfigResolverInterface $config,
    ) {}

    public function perPage(): int
    {
        return (int) $this->config->get('acmenotes_core_perpage', default: '20');
    }
}
```

`get()` returns the default when the key is missing or empty; `has()` tells a missing key from an empty one.

### Read through a typed key

To keep the key names in one place, declare a string-backed enum whose short name ends in `Config`. Its prefix is the extension, and each case value is a setting name:

```php
<?php

declare(strict_types=1);

namespace local_acmenotes\settings;

enum CoreConfig: string
{
    case PerPage = 'perpage';
    case ShowAuthor = 'showauthor';
    case DigestFormat = 'digestformat';
}
```

```php
use local_acmenotes\settings\CoreConfig;
use Middag\Moodle\Settings\SettingsNamingPolicy;
use Middag\Moodle\Support\SettingsSupport;

$policy = new SettingsNamingPolicy('acmenotes_');

$perPage = (int) SettingsSupport::get('local_acmenotes', CoreConfig::PerPage, $policy);  // acmenotes_core_perpage
SettingsSupport::set('local_acmenotes', CoreConfig::ShowAuthor, '0', $policy);
SettingsSupport::unset('local_acmenotes', CoreConfig::DigestFormat, $policy);
```

`CoreConfig` gives the extension `core`, as `ShopConfig` would give `shop`. Pass the same policy as `settings.php` every time: a call without it reads `mdglib_*` keys and misses your values. Keep the policy in one constant of your plugin.

## What can go wrong

- **The page is not in the admin tree.** The caches hold the old tree, or `settings.php` returned before `$ADMIN->add()`. Purge the caches.
- **Labels show as `[[setting_perpage]]`.** The string is missing from the language file. Add it and purge the caches.
- **A saved value is not read back.** The key read is not the key saved: the prefix or the extension differs. The saved key is `{prefix}{extension}_{name}`; compare it with the input name on the settings page (`s_local_acmenotes_acmenotes_core_perpage`).
- **`Settings enum ... does not follow the {slug}_config naming convention`** (`InvalidArgumentException`). The enum's short name does not end in `Config` or `_config`. Rename it.
- **A setting needs a service to build its options.** Settings are built while Moodle builds the admin tree, outside the plugin's kernel. Build the options inside `settings.php` when the page renders, never while the kernel boots.

## Reference

- [Settings & Config Keys](/framework/reference/adapters/moodle/settings-and-config-keys): the settings classes, the naming policy and the lifecycle rules.
- [Config Schema Inventory](/framework/reference/adapters/moodle/config-schema-inventory): the richer schema over the config enums, downstream of the adapter.
