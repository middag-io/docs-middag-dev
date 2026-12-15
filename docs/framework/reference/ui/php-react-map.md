---
title: 'PHP-React map'
---

# PHP-React map

This page maps each UI contract type that [`middag-php-ui`](https://github.com/middag-io/middag-php-ui) emits to the [`@middag-io/react`](https://github.com/middag-io/middag-react) export that renders it. It is a reference: it describes the [UI wire contract](/framework/reference/ui/wire-contract) that both sides already share, one row per type.

Each row gives:

- **PHP:** the builder method or class that produces the type, linked to its source in `middag-php-ui`.
- **Wire:** the block `type`, node `kind` or `component` value on the wire, and the `$defs` entry of the schema bundles that describes it.
- **React:** the `@middag-io/react` export that renders it and its source file in `middag-react`. "No renderer" means the client ships no component for that type.

`registerDefaults()` ([`src/engine/register-defaults.ts`](https://github.com/middag-io/middag-react/blob/main/src/engine/register-defaults.ts)) registers every shell, layout, block and field component listed here. A host that registers blocks one by one imports the block exports below and calls `registerBlock()` with the wire `type` as the key.

## Blocks

`BlockBuilder` ([`src/Block/BlockBuilder.php`](https://github.com/middag-io/middag-php-ui/blob/main/src/Block/BlockBuilder.php)) has one named constructor per block type, and `RegionBuilder` ([`src/Region/RegionBuilder.php`](https://github.com/middag-io/middag-php-ui/blob/main/src/Region/RegionBuilder.php)) has the same method on a region. Every block travels as a `BlockDescriptor`; its `type` selects the `$defs` entry of its `data`. `ContractPage` resolves the React component from the block registry by that `type`.

| Block `type` | PHP builder | `data` `$def` | React export | React source |
| --- | --- | --- | --- | --- |
| `dense_table` | `BlockBuilder::denseTable()`, `RegionBuilder::denseTable()` | [`DenseTableBlockData`](https://github.com/middag-io/middag-php-ui/blob/main/src/Block/DenseTableBlockData.php) | `DenseTableBlock` | [`src/base/blocks/DenseTableBlock.tsx`](https://github.com/middag-io/middag-react/blob/main/src/base/blocks/DenseTableBlock.tsx) |
| `form_panel` | `BlockBuilder::formPanel()`, `RegionBuilder::formPanel()` | [`FormPanelBlockData`](https://github.com/middag-io/middag-php-ui/blob/main/src/Block/FormPanelBlockData.php) | `FormPanelBlock` (the lazy wrapper; it loads the form module on first render) | [`src/base/blocks/FormPanelBlock.lazy.tsx`](https://github.com/middag-io/middag-react/blob/main/src/base/blocks/FormPanelBlock.lazy.tsx), [`src/base/blocks/FormPanelBlock.tsx`](https://github.com/middag-io/middag-react/blob/main/src/base/blocks/FormPanelBlock.tsx) |
| `detail_panel` | `BlockBuilder::detailPanel()`, `RegionBuilder::detailPanel()` | [`DetailPanelBlockData`](https://github.com/middag-io/middag-php-ui/blob/main/src/Block/DetailPanelBlockData.php) | `DetailPanelBlock` | [`src/base/blocks/DetailPanelBlock.tsx`](https://github.com/middag-io/middag-react/blob/main/src/base/blocks/DetailPanelBlock.tsx) |
| `metric_card` | `BlockBuilder::metricCard()`, `RegionBuilder::metricCard()` | [`MetricCardBlockData`](https://github.com/middag-io/middag-php-ui/blob/main/src/Block/MetricCardBlockData.php) | `MetricCardBlock` | [`src/base/blocks/MetricCardBlock.tsx`](https://github.com/middag-io/middag-react/blob/main/src/base/blocks/MetricCardBlock.tsx) |
| `empty_state` | `BlockBuilder::emptyState()`, `RegionBuilder::emptyState()` | [`EmptyStateBlockData`](https://github.com/middag-io/middag-php-ui/blob/main/src/Block/EmptyStateBlockData.php) | `EmptyStateBlock` | [`src/base/blocks/EmptyStateBlock.tsx`](https://github.com/middag-io/middag-react/blob/main/src/base/blocks/EmptyStateBlock.tsx) |
| `status_strip` | `BlockBuilder::statusStrip()`, `RegionBuilder::statusStrip()` | [`StatusStripBlockData`](https://github.com/middag-io/middag-php-ui/blob/main/src/Block/StatusStripBlockData.php) | `StatusStripBlock` | [`src/base/blocks/StatusStripBlock.tsx`](https://github.com/middag-io/middag-react/blob/main/src/base/blocks/StatusStripBlock.tsx) |
| `activity_timeline` | `BlockBuilder::activityTimeline()`, `RegionBuilder::activityTimeline()` | [`ActivityTimelineBlockData`](https://github.com/middag-io/middag-php-ui/blob/main/src/Block/ActivityTimelineBlockData.php) | `ActivityTimelineBlock` | [`src/base/blocks/ActivityTimelineBlock.tsx`](https://github.com/middag-io/middag-react/blob/main/src/base/blocks/ActivityTimelineBlock.tsx) |
| `markdown_panel` | `BlockBuilder::markdownPanel()`, `RegionBuilder::markdownPanel()` | [`MarkdownPanelBlockData`](https://github.com/middag-io/middag-php-ui/blob/main/src/Block/MarkdownPanelBlockData.php) | `MarkdownPanelBlock` | [`src/base/blocks/MarkdownPanelBlock.tsx`](https://github.com/middag-io/middag-react/blob/main/src/base/blocks/MarkdownPanelBlock.tsx) |
| `card_grid` | `BlockBuilder::cardGrid()`, `RegionBuilder::cardGrid()` | [`CardGridBlockData`](https://github.com/middag-io/middag-php-ui/blob/main/src/Block/CardGridBlockData.php) | `CardGridBlock` | [`src/base/blocks/CardGridBlock.tsx`](https://github.com/middag-io/middag-react/blob/main/src/base/blocks/CardGridBlock.tsx) |
| `action_grid` | `BlockBuilder::actionGrid()`, `RegionBuilder::actionGrid()` | [`ActionGridBlockData`](https://github.com/middag-io/middag-php-ui/blob/main/src/Block/ActionGridBlockData.php) | `ActionGridBlock` | [`src/base/blocks/ActionGridBlock.tsx`](https://github.com/middag-io/middag-react/blob/main/src/base/blocks/ActionGridBlock.tsx) |
| `link_list` | `BlockBuilder::linkList()`, `RegionBuilder::linkList()` | [`LinkListBlockData`](https://github.com/middag-io/middag-php-ui/blob/main/src/Block/LinkListBlockData.php) | `LinkListBlock` | [`src/base/blocks/LinkListBlock.tsx`](https://github.com/middag-io/middag-react/blob/main/src/base/blocks/LinkListBlock.tsx) |
| `chart` | `BlockBuilder::chart()`, `RegionBuilder::chart()` | [`ChartBlockData`](https://github.com/middag-io/middag-php-ui/blob/main/src/Block/ChartBlockData.php) | `ChartBlock` | [`src/base/blocks/ChartBlock.tsx`](https://github.com/middag-io/middag-react/blob/main/src/base/blocks/ChartBlock.tsx) |
| `tabs` | `BlockBuilder::tabs()`, `RegionBuilder::tabs()` | [`TabsBlockData`](https://github.com/middag-io/middag-php-ui/blob/main/src/Block/TabsBlockData.php) | `TabsBlock` | [`src/base/blocks/TabsBlock.tsx`](https://github.com/middag-io/middag-react/blob/main/src/base/blocks/TabsBlock.tsx) |

The nested `$defs` of a block's `data` (columns, filters, sections, items, series and so on) are rendered by the block component of that row.

`CrudBuilder` ([`src/Table/CrudBuilder.php`](https://github.com/middag-io/middag-php-ui/blob/main/src/Table/CrudBuilder.php)) composes these blocks: `dense_table` on the index page, `form_panel` on create and edit, and `detail_panel` (region `main`) with `activity_timeline` (region `aside`) on show. It adds no block type of its own.

## Form schema nodes

The `schema` of a `form_panel` is a list of nodes, each tagged by `kind`. `FormPanelBlock` switches on `kind`.

| Node `kind` | PHP class and `$def` | React rendering |
| --- | --- | --- |
| `field` | [`FormFieldNode`](https://github.com/middag-io/middag-php-ui/blob/main/src/Form/FormFieldNode.php) | `FormField` ([`src/base/form/FormField.tsx`](https://github.com/middag-io/middag-react/blob/main/src/base/form/FormField.tsx)), routed by `component` (see [Form field components](#form-field-components)). |
| `section` | [`FormSectionNode`](https://github.com/middag-io/middag-php-ui/blob/main/src/Form/FormSectionNode.php) | `FormSection` ([`src/base/partials/FormSection/index.tsx`](https://github.com/middag-io/middag-react/blob/main/src/base/partials/FormSection/index.tsx)), rendered by `FormPanelBlock`. |
| `group` | [`FormGroupNode`](https://github.com/middag-io/middag-php-ui/blob/main/src/Form/FormGroupNode.php) | Inline in `FormPanelBlock` ([`src/base/blocks/FormPanelBlock.tsx`](https://github.com/middag-io/middag-react/blob/main/src/base/blocks/FormPanelBlock.tsx)); no separate export. |
| `header` | [`FormHeaderNode`](https://github.com/middag-io/middag-php-ui/blob/main/src/Form/FormHeaderNode.php) | Inline in `FormPanelBlock` ([`src/base/blocks/FormPanelBlock.tsx`](https://github.com/middag-io/middag-react/blob/main/src/base/blocks/FormPanelBlock.tsx)); no separate export. |
| (`steps` of `form_panel`) | [`FormStep`](https://github.com/middag-io/middag-php-ui/blob/main/src/Form/FormStep.php), passed as `$steps` to `BlockBuilder::formPanel()` | No renderer. The schema marks `steps` as outside the support promise, and `FormPanelBlock` does not render multi-step forms. |

## Form field components

A `FormFieldNode` carries a `component` from the [`FormComponent`](https://github.com/middag-io/middag-php-ui/blob/main/src/Shared/Enum/FormComponent.php) enum. The root export `FormField` ([`src/base/form/FormField.tsx`](https://github.com/middag-io/middag-react/blob/main/src/base/form/FormField.tsx)) routes each value to a field component under [`src/base/form/fields/`](https://github.com/middag-io/middag-react/tree/main/src/base/form/fields). The field components are not root exports. `registerFieldComponent()` adds a component for a `component` value that `FormField` does not route itself; it does not replace a built-in field.

| `component` | `FormComponent` case | React field component | Loading |
| --- | --- | --- | --- |
| `text` | `Text` | `TextField` (`TextField.tsx`) | eager |
| `email` | `Email` | `TextField` (`TextField.tsx`) | eager |
| `url` | `Url` | `TextField` (`TextField.tsx`) | eager |
| `textarea` | `Textarea` | `TextareaField` (`TextareaField.tsx`) | eager |
| `password` | `Password` | `PasswordField` (`PasswordField.tsx`) | eager |
| `otp` | `Otp` | `OtpField` (`OtpField.tsx`) | eager |
| `int` | `Int` | `NumberFieldComponent` (`NumberField.tsx`) | eager |
| `float` | `Float` | `NumberFieldComponent` (`NumberField.tsx`) | eager |
| `slider` | `Slider` | `SliderField` (`SliderField.tsx`) | eager |
| `select` | `Select` | `SelectField` (`SelectField.tsx`) | eager |
| `native_select` | `NativeSelect` | `NativeSelectField` (`NativeSelectField.tsx`) | eager |
| `multiselect` | `Multiselect` | `MultiSelectField` (`MultiSelectField.tsx`) | eager |
| `radio` | `Radio` | `RadioField` (`RadioField.tsx`) | eager |
| `checkbox` | `Checkbox` | `CheckboxField` (`CheckboxField.tsx`) | eager |
| `switch` | `Switch` | `SwitchField` (`SwitchField.tsx`) | eager |
| `date` | `Date` | `DateField` (`DateField.tsx`) | lazy |
| `datetime` | `DateTime` | `DateField` (`DateField.tsx`) | lazy |
| `time` | `Time` | `TimeField` (`TimeField.tsx`) | eager |
| `duration` | `Duration` | `DurationField` (`DurationField.tsx`) | eager |
| `date_range` | `DateRange` | `DateRangeField` (`DateRangeField.tsx`) | lazy |
| `file` | `File` | `FileUploadField` (`FileUploadField.tsx`) | eager |
| `entity_picker` | `EntityPicker` | `EntityPickerField` (`EntityPickerField.tsx`) | eager |
| `autocomplete` | `Autocomplete` | `AutocompleteField` (`AutocompleteField.tsx`) | eager |
| `phone` | `Phone` | `PhoneField` (`PhoneField.tsx`) | lazy |
| `document` | `Document` | `DocumentField` (`DocumentField.tsx`) | lazy |
| `currency` | `Currency` | `CurrencyField` (`CurrencyField.tsx`) | eager |
| `color` | `Color` | `ColorField` (`ColorField.tsx`) | eager |
| `slug` | `Slug` | `SlugField` (`SlugField.tsx`) | eager |
| `tags` | `Tags` | `TagsField` (`TagsField.tsx`) | eager |
| `rating` | `Rating` | `RatingField` (`RatingField.tsx`) | eager |
| `richtext` | `Richtext` | `RichTextField` (`RichTextField.tsx`) | lazy |
| `static` | `Static` | `StaticField` (`StaticField.tsx`) | eager |
| `hidden` | `Hidden` | Inline in `FormField` (a hidden input); no separate component file. | eager |
| `header` | `Header` | Inline in `FormField` (a heading); no separate component file. | eager |

A lazy field loads its module the first time it renders. A `component` that `FormField` does not know is resolved from the field registry; if nothing is registered under it, `FormField` renders an "Unknown field component" message.

## Page envelope and chrome

| Wire type (`$def`) | PHP builder or class | React rendering |
| --- | --- | --- |
| `PageContract` | `PageBuilder::page()` … `build()` ([`src/Page/PageBuilder.php`](https://github.com/middag-io/middag-php-ui/blob/main/src/Page/PageBuilder.php)); [`PageContract`](https://github.com/middag-io/middag-php-ui/blob/main/src/Page/PageContract.php) | `ContractPage` ([`src/engine/ContractPage.tsx`](https://github.com/middag-io/middag-react/blob/main/src/engine/ContractPage.tsx)): validates the contract, resolves the shell, the layout and each block. |
| `shell` (string) | `PageBuilder::shell()`; defaults to `product` | Shell registry: `basic` and `product` → `BasicShell` ([`src/base/shell/BasicShell.tsx`](https://github.com/middag-io/middag-react/blob/main/src/base/shell/BasicShell.tsx)), `immersive` → `ImmersiveShell` ([`src/base/shell/ImmersiveShell.tsx`](https://github.com/middag-io/middag-react/blob/main/src/base/shell/ImmersiveShell.tsx)), `auth` → `AuthShell` ([`src/base/shell/AuthShell.tsx`](https://github.com/middag-io/middag-react/blob/main/src/base/shell/AuthShell.tsx)). An unknown key falls back to `immersive`. |
| `LayoutDescriptor` | `PageBuilder::layout()`, `PageBuilder::region()`; [`LayoutDescriptor`](https://github.com/middag-io/middag-php-ui/blob/main/src/Block/LayoutDescriptor.php) | Layout registry by `template`: `stack` → `StackLayout`, `sidebar` → `SidebarLayout`, `dashboard` → `DashboardLayout`, `wizard` → `WizardLayout` (all in [`src/base/layout/`](https://github.com/middag-io/middag-react/tree/main/src/base/layout)). An unknown template falls back to `stack`. |
| `PageMeta` | `PageBuilder::title()`, `subtitle()`, `breadcrumbs()`, `actions()`; [`PageMeta`](https://github.com/middag-io/middag-php-ui/blob/main/src/Page/PageMeta.php) | Read by the shell: `BasicShell` renders the title, breadcrumbs and page actions; `ImmersiveShell` uses the last breadcrumb as its back link. |
| `Breadcrumb` | `BreadcrumbListBuilder::item()`, `current()` ([`src/Navigation/BreadcrumbListBuilder.php`](https://github.com/middag-io/middag-php-ui/blob/main/src/Navigation/BreadcrumbListBuilder.php)), through `PageBuilder::breadcrumbs()` | `BasicShell` breadcrumb trail. |
| `Action` (page actions) | [`Action`](https://github.com/middag-io/middag-php-ui/blob/main/src/Action/Action.php), through `PageBuilder::actions()` | `PageActionButton` ([`src/base/shell/partials/PageActionButton.tsx`](https://github.com/middag-io/middag-react/blob/main/src/base/shell/partials/PageActionButton.tsx)), mounted by `BasicShell` for the page actions (and by `WizardLayout` for the actions in its layout `meta`); not a root export. Block-level actions are rendered by the block that carries them. |
| `Notification` | `PageBuilder::notify()`, `notifySuccess()`, `notifyInfo()`, `notifyWarning()`, `notifyError()`; [`Notification`](https://github.com/middag-io/middag-php-ui/blob/main/src/Shared/ValueObject/Notification.php) | `ContractPage` turns `notifications` into toasts through `useContractNotifications` ([`src/engine/providers/contract-notifications.ts`](https://github.com/middag-io/middag-react/blob/main/src/engine/providers/contract-notifications.ts)); not a root export. |
| `PollConfig` | `RegionBuilder::poll()`; [`PollConfig`](https://github.com/middag-io/middag-php-ui/blob/main/src/Region/PollConfig.php) | `usePolling` ([`src/base/hooks/usePolling.ts`](https://github.com/middag-io/middag-react/blob/main/src/base/hooks/usePolling.ts)), called by `DenseTableBlock` only. The other blocks ignore `poll`. |
| `PageProps` `overlay` | `PageBuilder::overlay()`, `toProps()`; [`PageProps`](https://github.com/middag-io/middag-php-ui/blob/main/src/Page/PageProps.php) | `ContractPage` (`overlay` prop) wraps the page in `OverlayScreen` ([`src/base/shell/partials/OverlayScreen.tsx`](https://github.com/middag-io/middag-react/blob/main/src/base/shell/partials/OverlayScreen.tsx)); not a root export. |
| `EditablePanelDescriptor` | `PageBuilder::editablePanel()`; [`EditablePanelDescriptor`](https://github.com/middag-io/middag-php-ui/blob/main/src/EditablePanel/EditablePanelDescriptor.php) | `EditablePanelProvider` ([`src/base/shell/partials/EditablePanelProvider.tsx`](https://github.com/middag-io/middag-react/blob/main/src/base/shell/partials/EditablePanelProvider.tsx)) and `InlineEditablePanel` ([`src/base/shell/partials/InlineEditablePanel.tsx`](https://github.com/middag-io/middag-react/blob/main/src/base/shell/partials/InlineEditablePanel.tsx)) are root exports. No shell of `@middag-io/react` mounts them; a custom shell does. |
| `InspectorDescriptor` | `PageBuilder::inspector()`; [`InspectorDescriptor`](https://github.com/middag-io/middag-php-ui/blob/main/src/Inspector/InspectorDescriptor.php) | No renderer. `@middag-io/react` exports the inspector context (`InspectorContext`, `useInspector`) that blocks read, but nothing reads `inspector` from the contract. |
| `PageContract` `help` | `PageBuilder::help()` | No renderer. |
| `NavigationTree` (shared props) | [`NavigationTree`](https://github.com/middag-io/middag-php-ui/blob/main/src/Navigation/NavigationTree.php), carried by [`SharedProps`](https://github.com/middag-io/middag-php-ui/blob/main/src/Shared/ValueObject/SharedProps.php) | `BasicShell` sidebar, rendered flat. |
| `FlashMessages` (shared props) | [`FlashMessages`](https://github.com/middag-io/middag-php-ui/blob/main/src/Shared/ValueObject/FlashMessages.php), carried by `SharedProps` | `FlashProvider` ([`src/engine/providers/flash.tsx`](https://github.com/middag-io/middag-react/blob/main/src/engine/providers/flash.tsx)), toasts on each navigation. |

## Partial updates

| Wire type (`$def`) | PHP builder or class | React rendering |
| --- | --- | --- |
| `Fragment` | `Fragment::block()`, `region()`, `table()`, `form()`, `notifications()`, `custom()`, `of()` ([`src/Region/Fragment.php`](https://github.com/middag-io/middag-php-ui/blob/main/src/Region/Fragment.php)) | No renderer. The generated `Fragment` type sits in `src/contracts/generated/types.ts` and is not a root export; no component consumes a `Fragment` response. |
| `RegionUpdate` | `RegionUpdate::replace()`, `append()`, `prepend()`, `update()`, `remove()` ([`src/Region/RegionUpdate.php`](https://github.com/middag-io/middag-php-ui/blob/main/src/Region/RegionUpdate.php)) | No renderer. |
| `TableConfig` | `TableBuilder::make()` … `build()` ([`src/Table/TableBuilder.php`](https://github.com/middag-io/middag-php-ui/blob/main/src/Table/TableBuilder.php)), sent through `Fragment::table()` | No renderer. A table on a page travels as a `dense_table` block instead. |

Checked against `middag-php-ui` tag `v2.0.0-rc.9` and `@middag-io/react` `0.69.0` on 2026-12-15.
