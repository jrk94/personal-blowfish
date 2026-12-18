---
title: "Metadata Getters: Declaring UI Customizations in the HTML GUI"
description: "A walkthrough of the PackageMetadata getters in the Critical Manufacturing HTML GUI: action bars, routes, entity types, tables, menus, side bar tabs and the rest, with the code for each and the pitfalls that are not in the documentation."
summary: "Three getters and about forty lines of declarations add a Sync Maps button to the native Material page. The same metadata service adds entity views, column editors, menus and side bar tabs, and a UI page action bar needs an id prefix that the documentation does not mention."
categories: ["MES"]
tags: ["MES", "Critical Manufacturing", "Extensibility", "Angular", "HTML GUI", "Customization", "Metadata"]
date: 2026-12-18
draft: false
showInRSS: true
authors:
  - Roque
  - Machado
---

I have seen teams copy an entire native view to add one button to it, and then carry that copy through every core update. The metadata of an HTML package declares the button, its action and the page it belongs to, and the native view stays as the product ships it.

## Overview

This post continues the HTML GUI customization series. The [previous post](https://j-roque.com/posts/20261217-ui-flex-components/) covered Flex components, which is one getter of the package metadata. Here we go through the whole set: what the metadata is, the rules that keep it fast, and the getters themselves.

There are 18 getters in total. I will not repeat Flex components, so 17 remain, and a few of those are rarely used.

| Where | Getters |
|--|--|
| Previous post | `flexComponents` |
| Worked examples in this post | `actionBars`, `actionButtons`, `actions`, `actionGroups`, `actionButtonGroups`, `routes`, `entityTypes`, `tables` |
| Short tour at the end | `credits`, `menuGroups`, `menuSubGroups`, `menuItems`, `userMenus`, `packageInfo`, `sideBarTabs`, `fileViewers`, `staticTypes` |

## What the Metadata Is

The metadata is part of the presentation tier customization framework. It defines and configures UI elements such as routes, actions, menu items and entity types, all from code, without changing any core component.

It lives in a **secondary entry point** of your library. In Angular terms, that is a subpath of the same package with its own public API. The components are in the main entry point, and the metadata is in its own. The application loads the metadata of every package at startup. The components load only when the user opens them, because the metadata refers to them through `() => import(...)` calls. That keeps the main bundle small and the first load fast.

The [metadata guide](https://developer.criticalmanufacturing.com/explore/guides/customizations/presentation/metadata/) on the developer portal, which requires a sign-in, describes the mechanism and the folder layout. The other portal links in this post need the same sign-in.

### Folder Structure

Inside each custom library, the metadata sits next to the source of the components.

```cmd
<library>/
  metadata/
    ng-package.json
    public-api.ts
    src/lib/
      <name>-metadata.module.ts
      <name>-metadata.service.ts
  src/
    ... your components
```

The two files in `src/lib` do different jobs.

- The `<name>-metadata.module.ts` file provides the metadata service, registers it as a provider, loads the fonts of the library if there are any (see [Define fonts for a library](https://developer.criticalmanufacturing.com/explore/guides/customizations/presentation/metadata/#define-fonts-for-a-library)), and initializes the metadata loader so the service runs at startup. The generator creates it, and you rarely edit it.
- The `<name>-metadata.service.ts` file is where you work. It is an Angular service that `extends PackageMetadata` and overrides one getter for each thing you want to declare.

```ts
@Injectable()
export class CustomizationMaterialMetadataService extends PackageMetadata {

    public override get actionBars(): ActionBar[] { /* ... */ }
    public override get actionButtons(): ActionButton[] { /* ... */ }
    public override get actions(): Action[] { /* ... */ }
    public override get routes(): Route[] { /* ... */ }
}
```

### The Dependency Rule

The metadata may import only three packages: `cmf-core`, `cmf-core-controls` and `cmf-core-shell`. Everything else, which means your components, your services and any other library, loads dynamically with `() => import(...)` at the place where you use it.

The reason is startup time. The metadata of every package runs for every user before the first page shows, so a static import of a heavy library in the metadata slows down the whole application, including the screens that never use it.

### One Package per Feature or Domain

Split the customization into packages by feature or domain, and avoid one package that holds the metadata of everything. Each package should be about one thing, such as material tracking, maintenance or a customer-specific labeling flow, and its name should say what is inside. When something breaks, you know which package to open, and a new team member can see what the project customizes by reading the package list. Also, remember that a small package is lighter to import, if other UIs will consume it.

## The Action Bar Family

The action bar is the ribbon of buttons at the top of a page. Most pages that you customize, such as Material, Resource or Step, end up with at least one custom button.

Adding a button takes three getters that refer to each other by id.

| Getter | What it defines |
|--|--|
| `actionBars` | Which page gets which elements, and which native elements to remove |
| `actionButtons` | The button itself: title, icon, position, and the id of its action |
| `actions` | What happens on click |

The chain is `actionBars` to `actionButtons` to `actions`. The bar entry points to a button by id, and the button points to an action by `actionId`.

### Adding a Button to the Material Page

This sample adds a **Sync Maps** button that opens a modal wizard.

```ts
public override get actionBars(): ActionBar[] {
    return [
        {
            id: 'cmf.core.business.controls.entityPage.Material',
            elementsToAdd: [
                {
                    type: ActionBarElementType.ACTION_BUTTON,
                    id: 'Custom.Material.SyncMaps',
                    requiredFunctionality: FeaturesConstants.SHOW_MATERIAL_SYNC_MAPS_BUTTON
                }
            ]
        }
    ];
}

public override get actionButtons(): ActionButton[] {
    return [
        {
            id: 'Custom.Material.SyncMaps',
            actionId: 'Custom.Material.SyncMaps',
            title: $localize`:@@customization-material/main#titles.SYNC_MAPS_LABEL:Sync Maps`,
            iconClass: 'icon-mes-st-lg-synchronize',
            onBuildContext: this.buildSyncMapsButtonContext.bind(this)
        }
    ];
}

public override get actions(): Action[] {
    return [
        {
            id: 'Custom.Material.SyncMaps',
            mode: ActionMode.ModalPage,
            canExecute: this.canExecuteMaterialSyncMaps.bind(this),
            handler: async (context: any): Promise<ActionData> => {
                return {
                    loadComponent: () => import(
                        /* webpackExports: "SyncMapsWizard" */
                        'customization-material').then(m => m.SyncMapsWizard),
                    context: context
                };
            }
        }
    ];
}
```

The `id` of the bar entry is the id of the page. For the Material entity page it is `cmf.core.business.controls.entityPage.Material`. An array with several entries customizes several pages from the same package. To hide a native button, add its id to `elementsToRemove` in the same entry, and the page loads without it.

The `requiredFunctionality` property names a **functionality** (also called a feature), which is a permission in the MES that is granted to users. `FeaturesConstants.SHOW_MATERIAL_SYNC_MAPS_BUTTON` holds the name of one. The button shows only for users who have it, as described in [Hiding a Button with a Functionality](#hiding-a-button-with-a-functionality).

After a build, the button shows in a "Custom" group on the ribbon, and a click opens the wizard.

| ![Animation of the Material page before and after the build: the ribbon gets a Sync Maps button in a Custom group, and clicking it opens a wizard that explains it will synchronize and override the maps associated with the lot](https://image.j-roque.com/posts/20261218-ui-metadata-getters/sync-maps-button.gif) |
|:--:|
| *The Material page without the button, then with it, then the wizard that the button opens.* |

### What Each Getter Holds

The action button carries the definition of the button. The properties are described in the [action buttons](https://developer.criticalmanufacturing.com/explore/guides/customizations/presentation/metadata/action_buttons/) reference.

| Property | Meaning |
|--|--|
| `id`, `title`, `alternative`, `iconClass`, `style` | Identity and look of the button |
| `onInit` | Called right before the button is rendered |
| `lessRelevant` | Moves the button under "More" instead of the ribbon |
| `actionId` | The action to run on click. A string, or a function that returns one |
| `onBuildContext` | Builds the context that the action, and the page it opens, receives as input |

The [action](https://developer.criticalmanufacturing.com/explore/guides/customizations/presentation/metadata/actions/) connects a UI element to the behavior. Besides buttons, the same actions back custom menu items and global shortcuts such as barcode scans.

| Property | Meaning |
|--|--|
| `id` | Referenced by the button, the menu item or the shortcut |
| `route` | A route to navigate to |
| `loadComponent`, `handler` | The component to load, or the logic to run, on click |
| `canExecute` | Decides whether the action can run for the current context |
| `context`, `inputs`, `outputs` | What the opened component receives, and what it emits when it finishes |
| `mode` | The `ActionMode` that says where the result opens, such as `ModalPage` or `NewTab` |

### A Bar Entry Alone Does Not Work

If the bar entry points to a button id that is missing from `actionButtons`, the page shows an error toast and an "Undefined" button in the ribbon.

| ![A Material page ribbon with a button labeled Undefined and an error toast that reads: Could not retrieve info for button Custom.Material.SyncMaps, Button Id Custom.Material.SyncMaps is not defined on metadata](https://image.j-roque.com/posts/20261218-ui-metadata-getters/missing-button-error.png) |
|:--:|
| *The bar entry exists, and the button definition does not.* |

The message names the missing id, so the fix is to add the button definition with that id.

### Hiding a Button with a Functionality

The `requiredFunctionality` property on the bar element hides the button from users who do not have that functionality. If the user does not have `SHOW_MATERIAL_SYNC_MAPS_BUTTON`, the Sync Maps button is not on the page after the build. The same property is available on the buttons inside a group.

The functionality only controls what the UI shows. The services that the action calls still need their own access control on the server.

### Action Groups

An **action group** puts several buttons under one label in the ribbon. It replaces the default "Custom" label under your buttons with a name of your choice.

```ts
public override get actionGroups(): ActionGroup[] {
    return [
        {
            id: 'Custom.Material.Mapping.Group',
            label: $localize`:@@customization-material/main#MappingCustom:Mapping Custom`,
            actionGroupButtons: [
                {
                    type: ActionBarElementType.ACTION_BUTTON,
                    id: 'Custom.Material.SyncMaps',
                    requiredFunctionality: FeaturesConstants.SHOW_MATERIAL_SYNC_MAPS_BUTTON
                },
                {
                    type: ActionBarElementType.ACTION_BUTTON,
                    id: 'Custom.Material.SyncQuantities'
                }
            ]
        }
    ];
}
```

The group has three properties: `id`, `label` and the list of buttons. The buttons keep their definitions in `actionButtons`, and the bar now refers to the group instead of to the single button.

```ts
// in actionBars, under elementsToAdd
{ id: 'Custom.Material.Mapping.Group', type: ActionBarElementType.ACTION_GROUP }
```

On a narrow window, the buttons of a group collapse into the "More" menu and stay under a section with the label of the group.

| ![The More menu of the Material page ribbon, open, with a Mapping Custom section that contains the Sync Quantities button](https://image.j-roque.com/posts/20261218-ui-metadata-getters/action-group-ribbon.png) |
|:--:|
| *On a narrow window, the group keeps its label inside the More menu.* |

### Action Button Groups

An **action button group** is one button, with an icon and a title, that opens a dropdown with the buttons inside it. The native Record Loss and Bonus buttons work like this, and so does Split, where each entry is a different way to split the material.

The group has its own definition in `actionButtonGroups`, with `id`, `title`, `alternative`, `iconClass`, `style`, `onInit` and `lessRelevant`. It has no action, because the buttons inside it carry the actions. The bar lists the buttons in `actionButtonGroupButtons`.

```ts
{
    id: 'Custom.Material.Management.Group',
    type: ActionBarElementType.ACTION_BUTTON_GROUP,
    actionButtonGroupButtons: [
        { id: 'Custom.AdjustState.Management', requiredFunctionality: FeaturesConstants.SHOW_ADJUST_STATE_BUTTON },
        { id: 'Custom.LogEvent.Management', requiredFunctionality: FeaturesConstants.SHOW_LOG_EVENT_BUTTON }
    ]
}
```

Here the group "Management Custom" holds "Manage Adjust State" and "Manage Log Event". When the ribbon has no space left, the group moves under More, in the Custom section, as a "Management Custom" entry with a submenu.

| ![The More menu of the Material page with a Custom section and a Management Custom entry that opens a submenu with the buttons Manage Adjust State and Manage Log Event](https://image.j-roque.com/posts/20261218-ui-metadata-getters/action-button-group-dropdown.png) |
|:--:|
| *The button group under More. On a wide window it is a single ribbon button with a dropdown arrow.* |

An action group organizes the bar under a label, and its buttons stay side by side. An action button group is a UI control, one button that holds the others. Use the button group for related actions that matter less than the main ones, since it takes the ribbon space of one button.

> I found no way to nest a button group inside another button group: the entries inside `actionButtonGroupButtons` have no property for another group.

The reference pages are [action groups](https://developer.criticalmanufacturing.com/explore/guides/customizations/presentation/metadata/action_groups/) and [action button groups](https://developer.criticalmanufacturing.com/explore/guides/customizations/presentation/metadata/action_button_groups/). The [action bar](https://developer.criticalmanufacturing.com/explore/guides/customizations/presentation/actionbar/) page covers the presentation side.

## Routes and the UIPage_ Prefix

The `routes` getter defines the navigation paths of your pages and components. It tells the Angular router which URL loads which page, and it is also where you control who can open the URL. You need a route when you create a custom page or a custom entity page, fix a tab on a page, or restrict access.

The properties are `path`, `loadChildren`, `data`, `canActivate`, `canDeactivate`, `canLoad`, `redirectTo` and `pathMatch`, plus `children` for nested routes. The `data` object carries the CM-specific options: `requiredFunctionalities` or `canExecute` for access control, `buildContext` to prepare the page, `buildRouteToRedirect` for redirects and `fixedTab` for fixed tabs. The [routes reference](https://developer.criticalmanufacturing.com/explore/guides/customizations/presentation/metadata/routes/) and the [routing guide](https://developer.criticalmanufacturing.com/explore/guides/customizations/presentation/routing/) describe them.

### A Route to a UI Page

A [UI Page](https://j-roque.com/posts/20260724-howuipageswork/) is built in the application, so a route that opens it goes through the native page viewer and gets the id of the page from `buildContext`.

```ts
{
    path: 'SDTrainingUIPage',
    loadChildren: () => import(
        /* webpackExports: "PageViewerRoutingModule" */
        'cmf-core-dashboards').then(m => m.PageViewerRoutingModule),
    data: {
        buildContext: (): Promise<any> => {
            return this.getUIPageIdByName('SDTrainingUIPage')
                .then(async uiPageId => ({ id: uiPageId }));
        },
        title: $localize`:@@customization-material/main#pages.sdtraining:SD Training Page`,
        iconClass: 'icon-mes-et-lg-material',
        requiredFunctionalities: FeaturesConstants.SHOW_PRINT_LABELS_BUTTON
    }
}
```

`getUIPageIdByName` is a helper in the library that looks up the UI page id by name. The page viewer needs the id, and you know the name.

An action then opens the route in a new tab, and a button in the More menu of Material triggers the action.

```ts
{
    id: 'Custom.Material.OpenSDTraining',
    route: '/SDTrainingUIPage',
    mode: ActionMode.NewTab
}
```

`ModalPage` and `NewTab` are the two `ActionMode` values in this post. `ModalPage` opens the result in a modal, `NewTab` opens a new tab inside the application, and `External` opens it outside the application. The enum also has `ModalShell`, `NewPage` and `PagePanel`, and the [actions reference](https://developer.criticalmanufacturing.com/explore/guides/customizations/presentation/metadata/actions/) describes them.

### The Prefix That the Documentation Does Not Mention

To add a button to the action bar of a UI Page, the `id` in `actionBars` must be `UIPage_` followed by the name of the page. This applies to your own UI pages and to the native ones.

```ts
{
    id: 'UIPage_SDTrainingUIPage',
    elementsToAdd: [{ id: 'Custom.UIPageButton', type: ActionBarElementType.ACTION_BUTTON }]
},
{
    id: 'UIPage_AreaView',
    elementsToAdd: [{ id: 'Custom.UIPageButton', type: ActionBarElementType.ACTION_BUTTON }]
}
```

Without the prefix, the button does not show. The prefix was not in the documentation when I wrote this, and it has been raised as an improvement.

Entity pages use a different form. The Material page in the first sample has the id `cmf.core.business.controls.entityPage.Material`, with no prefix. UI pages, which are built in the application, use `UIPage_` and the name of the page. The first entry above targets the custom page, and the second targets the native Area view. Both use the same button definition.

| ![Animation of the Material page: the More menu opens, SD Training Page is selected, and the UI page opens in a new tab with a Custom Button in its action bar](https://image.j-roque.com/posts/20261218-ui-metadata-getters/ui-page-button.gif) |
|:--:|
| *The route and the action open the UI page in a new tab, and the page shows the custom button.* |

| ![The native Area view with a Custom Button in a Custom group of its action bar](https://image.j-roque.com/posts/20261218-ui-metadata-getters/area-view-button.png) |
|:--:|
| *The same button on the native Area view, added with the `UIPage_AreaView` entry.* |

To put a button on a native page, you add an action bar entry for its id and define the button. You don't copy the page, so it keeps receiving the core updates.

## Entity Types

The `entityTypes` getter configures how the entity pages behave for Material, Resource, Product and your own entities. The [OPC-UA UI post](https://j-roque.com/posts/20260701-opcuauiinteraction/) and the [persistency viewer post](https://j-roque.com/posts/20260325-ui-persistencyviewer/) use it as well. The properties that matter most are these.

| Property | Meaning |
|--|--|
| `name` | The entity type name. It must match the name of the business object |
| `views` | Views of the entity page. You can add custom ones and hide existing ones |
| `entityTileCreator` | The tiles shown for the entity in search results and lists |
| `entityBasicInfoCreator` | The basic information shown in headers, for example in wizards |
| `contextTables` | The context tables of the entity |

You can also extend system entity types, and custom entity types get their own pages this way. The [entity types reference](https://developer.criticalmanufacturing.com/explore/guides/customizations/presentation/metadata/entity_types/) lists the rest, and the [entity page views](https://developer.criticalmanufacturing.com/explore/guides/customizations/presentation/entitypageviews/) guide covers the views.

### A Custom View on Material

This entry adds a view to the Views menu of the Material page. The view opens a UI page with the material as context.

```ts
public override get entityTypes(): EntityTypeMetadata[] {
    return [
        {
            // The entity type name (must match the business object name)
            name: 'Material',
            views: [
                {
                    id: 'Material.SDTraining',
                    path: (entityTypeName: string, material: Cmf.Navigo.BusinessObjects.Material) =>
                        `Entity/Material/${material.Id}/SDTrainingClusterView`,
                    name: $localize`:@@custom#SDTRAINING:SD Training`,
                    canExecute: (entityTypeName: string, material: Cmf.Navigo.BusinessObjects.Material, messages: string[]) =>
                        Promise.resolve(material != null),
                    type: ViewType.Advanced,
                    order: 100
                }
            ]
        }
    ];
}
```

The `canExecute` function matters when you reuse a view on another entity. A step has no material, so a view that needs one must say so, otherwise the page tries to open and fails. The `type` of `ViewType.Advanced` is a view that you navigate to, with a normal navigation that leaves the current entity page. The tooltip in the IDE describes it that way, and the behavior matches.

The `path` is a URL, so it needs a route. The route reads the id from the URL, loads what the page needs and passes it to the page viewer.

```ts
{
    path: 'Entity/Material/:id/SDTrainingClusterView',
    loadChildren: () => import(
        /* webpackExports: "PageViewerRoutingModule" */
        'cmf-core-dashboards').then(m => m.PageViewerRoutingModule),
    data: {
        buildContext: async (instruction: ActivatedRouteSnapshot): Promise<any> => {
            const uiPageId = await this.getUIPageIdByName('SDTrainingClusterView');
            return { id: uiPageId, MaterialId: instruction.params['id'] };
        }
    }
}
```

The Views dropdown of the Material page now has an "SD Training" entry, and it opens the page.

| ![Animation of the Material page: the Views dropdown opens, the SD Training entry is selected, and the SD Training View page opens](https://image.j-roque.com/posts/20261218-ui-metadata-getters/custom-entity-view.gif) |
|:--:|
| *A custom view in the Views menu of Material, and the page it opens.* |

Going back returns to the Material page, since this is a normal navigation. Views can also open without leaving the Material page, which I do not cover here.

### Extending the Basic Information

Wizards show a block of basic information about the entity they work on. For Material it holds the type, facility, flow and flow path. `entityBasicInfoCreator` changes that block, and it receives a `superMethod` that returns the native information.

```ts
entityBasicInfoCreator: async (
    material: Cmf.Navigo.BusinessObjects.Material,
    superMethod: (entityInstance: Cmf.Foundation.BusinessObjects.Entity) => Promise<EntityTypeBasicInfoProperties>
): Promise<EntityTypeBasicInfoProperties> => {
    const info = await superMethod(material);

    info.headerProperties.push({
        property: 'ModifiedOn',
        label: $localize`:@@customization-material/main#entities.ModifiedOn:Custom Modified On`
    });
    info.bodyProperties.push({
        property: 'Form',
        label: $localize`:@@customization-material/main#FORM:Custom Form`
    });
    return info;
}
```

In the Merge Materials wizard, the native rows stay, the body gets a Custom Form row, and the header line gets the modified date.

| ![The Merge Materials wizard header with the native Type, Facility, Flow and Flow Path rows, an extra Custom Form row, and a modified-on date in the header line](https://image.j-roque.com/posts/20261218-ui-metadata-getters/basic-info-extended.png) |
|:--:|
| *The basic information keeps the native rows and adds two custom ones.* |

If you skip `superMethod` and return your own `{ headerProperties: [], bodyProperties: [] }`, you replace everything, and only your fields remain.

| ![The same wizard header after replacing the basic information, showing only the custom fields](https://image.j-roque.com/posts/20261218-ui-metadata-getters/basic-info-replaced.png) |
|:--:|
| *Without `superMethod`, the native rows are gone.* |

Extend through `superMethod` unless you want the replacement. With a full replacement, a native row that a core update adds will not show in your header. The [basic information](https://developer.criticalmanufacturing.com/explore/guides/customizations/presentation/basicinformation/) guide has the details.

## Tables

The `tables` getter customizes how Smart Tables and Generic Tables display and behave. It is separate from the `contextTables` property inside an entity type, which has a similar name and a different scope.

The main properties are `name`, `type` (`MetadataTableType.SmartTable` or `MetadataTableType.GenericTable`) and `columns`. A column has `name`, `label`, `hidden`, `referenceTypeName`, `valueReferenceType`, `valueType` and `onValueChange`. The table can also set `prepareTableDataInput` and `handleTableDataOutput` to change the data request and the response, and `instanceColumn`. A common use of the data hooks is filtering which steps a table offers, with a custom query.

### Replacing the Editor of a Column

Take a table with a step column and a logical flow path column. The logical flow path is a string property, so by default the user gets a text field and has to type the value. The native logical flow path component has a browse dialog that filters the choices by step. The column definition replaces the text field with it.

```ts
{
    name: 'CustomSDTrainingST',
    type: MetadataTableType.SmartTable,
    columns: [
        {
            name: 'LogicalFlowPath',
            label: 'LogicalFlowPath',
            // Column specific component definition
            nestedEditorType: EditorType.Dynamic,
            loadComponent: () => import(
                /* webpackExports: "LogicalFlowPath" */
                'cmf-mes-business-controls').then(m => m.LogicalFlowPath),
            dynamicComponentInputs: {
                step: null // input definition as null
            }
            // If the component doesn't have the default "valueChange" output (pretty common),
            // you can define the output that should be subscribed:
            // dynamicComponentOutput: "outputThatIsNotValueChange"
        }
    ]
}
```

`dynamicComponentInputs` passes inputs to the injected component, here the `step`, declared as `null`. The component stays disabled while the step is empty. Once the row has a step, the browse offers only the logical flow paths of that step.

The same column definition was applied to a Smart Table and to a Generic Table.

| ![The Add record wizard of the Generic Table SD Training GT, with the logical flow path property rendered by the native component, a dropdown with a Browse button](https://image.j-roque.com/posts/20261218-ui-metadata-getters/table-generic.png) |
|:--:|
| *The Generic Table, with the logical flow path component and its Browse button.* |

| ![The Smart Table Custom SD Training ST, with the LogicalFlowPath column rendered by the logical flow path component, filled in after a step was selected](https://image.j-roque.com/posts/20261218-ui-metadata-getters/table-smart-dynamic-column.png) |
|:--:|
| *The Smart Table, where the logical flow path is filled in after a step was selected.* |

The two tables did not behave the same way. Right after the page loaded, the Generic Table accepted a logical flow path before any step was selected, and the Smart Table did not. That difference still has to be checked with the product team, so test both table types before you rely on the step filter.

## A Tour of the Other Getters

The remaining getters are smaller. Each returns an array of definitions, and an action or a lazily loaded component does the work.

| Getter | What it is for | Main properties |
|--|--|--|
| `credits` | Entries in the About window, under Third-party components | `name`, `nameLink`, `license`, `licenseLink` |
| `menuGroups` | A top-level entry in the left menu | `id`, `title`, `anchor`, `position`, `iconClass`, `route`, `requiredFunctionalities` |
| `menuSubGroups` | A level inside a menu group | `id`, `menuGroupId`, `title`, `position`, `requiredFunctionalities` |
| `menuItems` | Items shown on the page of a menu group | `id`, `menuGroupId`, `menuSubGroupId`, `title`, `subTitle`, `image`, `iconClass`, `actionId`, `position`, `requiredFunctionalities`, `canShow` |
| `userMenus` | The menu behind the avatar at the top right | `id`, `getUserMenuWarning`, `getCustomItems` |
| `packageInfo` | Registers the library components so UI Pages can use them | `name`, `loader`, `converters`, `widgets`, `dataSources`, `components` |
| `sideBarTabs` | Panels on the right side, under the notifications icon | `id`, `name`, `iconClass`, `loadComponent`, `onInit`, `requiredFunctionalities`, `position`, `isVisible` |
| `fileViewers` | Viewers for file types that the browser cannot show | `name`, `fileMimeTypes`, `contentTypes`, `componentFileInput`, `componentFileInputContentType`, `loadComponent`, `takeScreenshotAction` |
| `staticTypes` | Basic information for objects that are not entities | `name`, `staticBasicInfoCreatorForArray`, `staticBasicInfoCreator` |

### Credits

[Credits](https://developer.criticalmanufacturing.com/explore/guides/customizations/presentation/metadata/credits/) lists the third-party libraries of your solution in the About window. It is the place to acknowledge them, to comply with licenses that require attribution, such as MIT, Apache and GPL, and to name the contributors of the project.

### Menus

Three getters build a custom area in the left menu. [Menu groups](https://developer.criticalmanufacturing.com/explore/guides/customizations/presentation/metadata/menu_groups/) create the top-level entry, and `anchor` (`MenuGroupAnchor.Top` or the bottom) says where it sits. An empty `iconClass` gives the entry a generic icon. You do not build the page of the group: the product creates one that lists its items.

[Menu items](https://developer.criticalmanufacturing.com/explore/guides/customizations/presentation/metadata/menu_items/) fill that page. Clicking one runs an action through its `actionId`, so everything from the action bar section applies. The items sort by `position`, and the order in the array has no effect. An item with position 2 appears after an item with position 1 even when you declare it first.

[Menu sub groups](https://developer.criticalmanufacturing.com/explore/guides/customizations/presentation/metadata/menu_sub_groups/) add a level inside the group. An item joins one with `menuSubGroupId`, and items without it stay at the top level of the page. The [menu guide](https://developer.criticalmanufacturing.com/explore/guides/customizations/presentation/menu/) covers the presentation side. Menus are one of the most used customizations in projects.

### User Menus

[User menus](https://developer.criticalmanufacturing.com/explore/guides/customizations/presentation/metadata/user_menus/) customize the menu behind the avatar, which is different from the left menu. `getCustomItems` returns `CustomUserMenuItem` entries, for example an item that opens a documentation URL in a new tab. `getUserMenuWarning` returns a `CustomUserMenuToggleWarning`, which shows a warning or a notification on the avatar, such as "Your password expires in 3 days" when a password change is required. Both are useful for contextual help and quick access. I have not seen this getter used in a real project yet.

### Package Info

[Package info](https://developer.criticalmanufacturing.com/explore/guides/customizations/presentation/metadata/package_info/) registers the components, data sources, converters and widgets of your library, so [UI Pages](https://j-roque.com/posts/20260724-howuipageswork/) can find them. It also loads them lazily. The [OPC-UA UI post](https://j-roque.com/posts/20260701-opcuauiinteraction/) shows a library that depends on it.

You do not edit this one by hand. Run `ng generate package-info <your package>` after you add or remove a component, and the information updates. It works when you kept the CM schematics in your project, and the [migration guide](https://developer.criticalmanufacturing.com/explore/guides/migration/version-specific/1000/ui_migration_1000/#6-generate-packageinfo) explains the command. If something that you expect disappears from the result, something is missing in your package, and that is what to fix.

### Side Bar Tabs

[Side bar tabs](https://developer.criticalmanufacturing.com/explore/guides/customizations/presentation/metadata/side_bar_tabs/) add collapsible panels on the right of the application, under the notifications icon at the top. They suit quick actions, context-sensitive help, task lists, recent activity and monitoring panels. `loadComponent` points to the component of the panel, and `onInit` receives a function that sets the number badge on the tab.

```ts
public override get sideBarTabs(): SideBarTab[] {
    return [
        {
            id: 'cmf-custom-my-sidebar-tab',
            name: $localize`:@@customization-material/main#sidebar.SDTRAININGSIDEBAR:Training Sidebar`,
            iconClass: 'icon-core-nav-quality',
            loadComponent: () => import(
                /* webpackExports: "MySidebarTabComponent" */
                'customization-material').then(m => m.MySidebarTabComponent),
            onInit: (context: any, updateNotificationNumber: SetSideBarTabNumberIndicator) => {
                let count = 5;
                updateNotificationNumber(count);
                setInterval(() => updateNotificationNumber(++count), 30000);
            },
            position: 2000
        }
    ];
}
```

The badge starts at 5 and the timer changes it every 30 seconds.

| ![The top bar of the application with the custom Training Sidebar tab among the native side bar tabs, with a number badge that changed after 30 seconds](https://image.j-roque.com/posts/20261218-ui-metadata-getters/sidebar-tab-result.png) |
|:--:|
| *The custom tab with its badge, after the timer updated it.* |

The `position` needed a very large value, 2000 here, to land the tab in the middle of the native tabs. Check the result in the application and adjust the number.

### File Viewers and Static Types

[File viewers](https://developer.criticalmanufacturing.com/explore/guides/customizations/presentation/metadata/file_viewers/) add viewers to the `InBrowserViewer` component for file types that a browser cannot show, such as proprietary formats. `fileMimeTypes` and `contentTypes` say which files the viewer takes, and `componentFileInputContentType` (`FileViewerComponentFileInputContentType`) says how the file reaches the component: `Blob`, `Url` or `EntityDocumentation`.

[Static types](https://developer.criticalmanufacturing.com/explore/guides/customizations/presentation/metadata/static_types/) provide basic information for objects that are not entities, such as lookup tables, users and roles. There is no example for this one either.

## Final Thoughts

Most of what teams copy from the core UI is a button, a menu entry, a column editor or a line in a header. The metadata covers these cases with declarations, and each declaration points to the next by id: the bar to the button, the button to the action, the action to a route or a component.

When a declaration shows nothing on the page, I check three things: whether the ids match across the three getters, whether the page id has the `UIPage_` prefix when the target is a UI page, and whether a functionality hides the element from my own user. Keeping the metadata imports to the three allowed packages protects the startup time, and one package per feature or domain makes the next problem easier to find.

Metadata configures what a native page already exposes: the ribbon, the views, the menus, the table columns and the basic information. To put new content inside a native wizard or entity page, use a [Flex component](https://j-roque.com/posts/20261217-ui-flex-components/). For a new screen, start with a [UI Page](https://j-roque.com/posts/20260724-howuipageswork/), and write a custom Angular component, opened through a route, when the widgets of a UI Page are not enough.

> This blog post was based on a talk by Vítor Machado on 2026-04-02 @CM-Portugal
