---
title: "Flex Components: Changing Core MES Screens Without Forking Them"
description: "How Flex components let you add or remove elements in core Critical Manufacturing MES HTML GUI screens, from the flexComponents getter to five real use cases and the pitfalls that come with them."
summary: "Copying a core component to add one field means merging and retesting that copy on every MES upgrade. Flex components declare the change in the HTML package metadata, and the core code stays unchanged."
categories: ["MES"]
tags: ["MES", "Critical Manufacturing", "Extensibility", "Angular", "HTML GUI", "Customization"]
date: 2026-12-17
draft: false
showInRSS: true
authors:
  - Roque
  - Costa
---

Every MES project eventually gets the request: "can we just add one more field to that wizard?", the traditional answer in MES applications is to copy the core component into your customization, or build your own, change it, and reroute navigation to it. That copy then has to be merged again on every MES upgrade.

## Overview

This post covers **Flex components**, the HTML GUI extensibility point that replaces the copy-and-reroute habit with a declaration in your package metadata. We will go through what the mechanism is, how the four configuration properties work, how to set it up, and five concrete use cases: injecting a wizard step, removing one, adding a page section, adding a property editor, and the case where you forget to set a context.

## What a Copied Core Component Costs

When you copy or build your own core component, you take ownership of everything in it. The MES design language keeps improving every version: new features, bug fixes, Angular and framework changes. Your version keeps the code from the day you copied it.

So on every MES upgrade you diff, merge and retest your copy of the whole screen, even when your change was one field.

A **Flex component** rule avoids that. Through metadata, it says that inside component X, optionally only when it lives under context Y, a component Z is injected next to anchor W, and element V is removed.

## What Flex Components Are

Flex components are a UI extensibility mechanism that lets developers dynamically add or remove components from the MES user interface. They work with both core and custom components, and the goal is advanced UI customization without modifying core MES code.

What you can inject is any Angular component, custom or core: property editors, page sections, buttons, lists, whole wizard steps. The configuration itself is small.

If you want to change a screen without writing code, look at [UI Pages](https://j-roque.com/posts/20260724-howuipageswork/) first, the low-code alternative. Flex is for the screens that are not UI Pages: the wizards and entity pages that ship with the core. For another worked example, the [OPC-UA UI post](https://j-roque.com/posts/20260701-opcuauiinteraction/) uses `flexComponents` to add a step to the Automation Driver wizard. The reference documentation lives in the [Flex components guide](https://developer.criticalmanufacturing.com/explore/guides/customizations/presentation/metadata/flex_components/) on the developer portal, which requires a sign-in.

## The `flexComponents` Getter

You configure Flex in the metadata file of your HTML package, by overriding a getter that returns `FlexComponent[]`. Each entry has four properties.

| Property | Meaning |
|--|--|
| `id` | Selector of the target component you want to change |
| `context` | Injection context. The rule applies only if this selector is an ancestor of the target. Accepts several selectors separated by commas. Without it, the rule applies to every instance of the target anywhere in the GUI |
| `subComponentsToAdd` | Components to add to the target |
| `subComponentsToRemove` | Elements to remove from the target |

### Adding: `subComponentsToAdd`

Each entry has a `target` that says where, and a `components` list that says what.

- `target.anchor`: selector of the reference element inside the target where the injection happens.
- `target.index`: when several elements match the anchor, which one to use. It is 0-based.
- `target.location`: where the injected component goes relative to the anchor.
- `components[].component`: a function that lazy-loads the component to inject, a dynamic `import()` that resolves the class. The package loads before the injection happens.
- `components[].subComponent`: the selector of the element, inside the injected component's template, that is placed at the anchor. In the examples below it is the root element of the template, such as the `cmf-core-controls-wizard-step` that wraps a new wizard step.

The table shows how `index` and `location` combine.

| `index` | `location` | Result |
|--|--|--|
| `n` (0 or more) | `FlexComponentLocation.NextTo` | Injected after the n-th match of the anchor |
| `-1` | `FlexComponentLocation.NextTo` | Injected before the first match of the anchor |
| any | `null` | Appended to the anchor, which appears to mean inside it |


### Removing: `subComponentsToRemove`

- `target.element`: selector of the element to remove. Attribute selectors work, so you can pick a wizard step by its `step-id`.
- `target.index`: which of the repeated matches to remove. If you leave it out, all matches are removed.

## Setup

1. Scaffold a customization project with an HTML package layer.
2. Set `advancedCustomization: true` in `config.json`.
3. Identify the component selectors with the browser developer tools.
4. Create the custom components, or pick existing core ones to inject.

Without step 2 no rule runs and no error is reported, so set it first.

### Finding the Selectors

Open the screen you want to change, inspect the element and read the tag names. For the Dispatch and Track-In wizard, the wizard component is `cmf-core-controls-wizard`, and its parent, the one that identifies the screen, is `cmf-mes-material-wizard-trackin`. The first is your `id`, the second your `context`.

| ![Chrome DevTools Elements panel next to the Dispatch and Track-In wizard, with the cmf-mes-material-wizard-trackin tag and its child cmf-core-controls-wizard highlighted](https://image.j-roque.com/posts/20261217-ui-flex-components/devtools-selector.png) |
|:--:|
| *The Elements panel gives you both the `id` and the `context` for the wizard rule.* |

## Use Case 1: Inject a Step into Dispatch and Track-In

The goal is an extra step where the operator enters a value that adds context to the track-in, and that value reaches the host side.

```ts
public override get flexComponents(): FlexComponent[] {
    return [
        {
            id: 'cmf-core-controls-wizard',
            context: 'cmf-mes-material-wizard-trackin',
            subComponentsToAdd: [
                {
                    target: {
                        anchor: 'cmf-core-controls-wizard-step',
                        index: 1,
                        location: FlexComponentLocation.NextTo
                    },
                    components: [
                        {
                            component: () => import(
                                /* webpackExports: "DemoWizardStepComponent" */
                                'customization-demo').then(m => m.DemoWizardStepComponent),
                            subComponent: 'cmf-core-controls-wizard-step'
                        }
                    ]
                }
            ]
        }
    ];
}
```

The rule reads: inside the wizard, only under the track-in screen, inject the new step next to the wizard step at index 1. The injected component's template is itself a wizard step holding a property editor.

```html
<cmf-core-controls-wizard-step mainTitle="Ad-Hoc-Step" position="2">
    <cmf-core-business-controls-propertyEditor [required]="true" i18n-label="Value"
        label="Name" valueType="String" [(value)]="value"
        (valueChange)="onFieldValueChange($event)"
        form-element-role="name">
    </cmf-core-business-controls-propertyEditor>
</cmf-core-controls-wizard-step>
```

The header now reads RESOURCE, AD-HOC-STEP, BOM. The step lands in second place because its template sets `position="2"`, and that attribute is what the wizard header follows. The anchor and index decide where the element goes in the DOM. If your step shows up in an unexpected place, check both.

| ![Animation of the Dispatch and Track-In wizard: Next is clicked on the Resource step, the injected AD-HOC-STEP appears between RESOURCE and BOM, and the user types into the Name field](https://image.j-roque.com/posts/20261217-ui-flex-components/adhoc-step.gif) |
|:--:|
| *The injected step sits between Resource and BOM.* |

### Doing Something with the Value

To use the value, the component injects the host wizard and wraps its `prepareTransactionInput`, the function that builds the service input when the user clicks Track-In, in a `Proxy`. It calls the original, then adds the value to `ExtraParameters`, which the host side can read, for example in a DEE action.

```ts
export class DemoWizardStepComponent extends CustomizableComponent {
    public value: any;

    constructor(
        viewContainerRef: ViewContainerRef,
        @Inject(HOST_COMPONENT) wizard: Wizard,
        @Optional() @Inject(forwardRef(() => WizardTrackIn)) private trackInWizard?: WizardTrackIn
    ) {
        super(viewContainerRef);

        const basePrepareTransactionInput = trackInWizard.prepareTransactionInput;
        trackInWizard.prepareTransactionInput = new Proxy(trackInWizard.prepareTransactionInput, {
            apply: async (input, args, hostComponent) => {
                const inputBase = await basePrepareTransactionInput.apply(trackInWizard, args);
                if (inputBase != null) {
                    if (inputBase.ExtraParameters == null) {
                        inputBase.ExtraParameters = new CMFMap<string, boolean>();
                    }
                    inputBase.ExtraParameters.set("Attribute", this.value);
                }
                return inputBase;
            }
        });
    }

    /** On form field change - update the value */
    public onFieldValueChange(valueObj: any): void {
        this.value = valueObj;
    }
}
```

The real constructor also takes the logger, the wizard bag and the feedback service. I trimmed them here. One detail to fix in your own code: the map is typed `CMFMap<string, boolean>` in the source while it carries a string. It works, and it should still be typed properly.

The network tab confirms it. The `ComplexDispatchAndTrackInMaterials` request now carries `ExtraParameters` with `CMFMapData: [["Attribute", "test123"]]`.

| ![DevTools Network payload of the ComplexDispatchAndTrackInMaterials request showing ExtraParameters with CMFMapData containing the pair Attribute and test123](https://image.j-roque.com/posts/20261217-ui-flex-components/extra-parameters-payload.png) |
|:--:|
| *The value typed in the injected step arrives in the service request.* |

The proxy is one option among several. You can pass the value to the next step through the wizard bag, override the transaction input in the metadata file instead of in the component, or replace the service call with your own custom service. From inside the wizard, the component can also change which service is called.

## Use Case 2: Remove a Step

Removing the BOM step from the same wizard uses `subComponentsToRemove` and an attribute selector on the step id.

```ts
subComponentsToRemove: [
    {
        target: {
            element: `cmf-core-controls-wizard-step[step-id="cmf.mes.material.trackin.step.bom"]`,
            index: 0
        }
    }
]
```

In older MES versions this was a known issue: the content of the step disappeared, but its tab stayed in the wizard header, so the header still listed RESOURCE, AD-HOC-STEP and BOM over an empty body. It is fixed in current versions, where the step and its tab are both removed.

| ![Track-In wizard on step 3, BOM, where the header still lists RESOURCE, AD-HOC-STEP and BOM but the body is empty](https://image.j-roque.com/posts/20261217-ui-flex-components/bom-step-removed.png) |
|:--:|
| *The known issue in older versions: the BOM content is gone and the BOM tab is still there.* |

If you are still on an older version, the workaround is to override the wizard's step-building method and splice the unwanted step out of the steps array by hand. It takes more code than the declaration, and the header then lists only the remaining steps.

## Use Case 3: Add a Section to Entity Pages

Entity pages have sections, and Flex can add one to several pages with a single rule.

```ts
{
    id: 'cmf-core-controls-page-sections',
    context: 'cmf-mes-material-pagematerialdetailsview, cmf-mes-product-pageproductdetailsview',
    subComponentsToAdd: [
        {
            target: {
                anchor: 'cmf-core-controls-page-section',
                index: -1,
                location: FlexComponentLocation.NextTo
            },
            components: [
                {
                    component: () => import(
                        /* webpackExports: "DemoPageSectionComponent" */
                        'customization-demo').then(m => m.DemoPageSectionComponent),
                    subComponent: 'cmf-core-controls-page-section'
                }
            ]
        }
    ]
}
```

The comma-separated `context` makes one entry cover both the Material and the Product details pages. And `index: -1` puts the new section before the first existing one, so it shows first.

The component can also read which entity the page is showing. It injects `EntityPageService` and reads `epEntity`, which is the Material on one page and the Product on the other.

```ts
@Component({
    selector: 'lib-demo-page-section',
    standalone: true,
    imports: [CommonModule, PropertyContainerModule, PropertyViewerModule, DeferInstantiationModule, PageSectionModule],
    templateUrl: './demo-page-section.component.html',
    styleUrls: ['./demo-page-section.component.less'],
    viewProviders: [{ provide: HOST_VIEW_COMPONENT, useExisting: forwardRef(() => DemoPageSectionComponent) }]
})
export class DemoPageSectionComponent extends CustomizableComponent {
    @ViewChild(PageSection, { static: true })
    protected section: PageSection;

    public entity: any;

    constructor(viewContainerRef: ViewContainerRef, private epService: EntityPageService) {
        super(viewContainerRef);
        this.entity = epService.epEntity;
    }
}
```

In this example, the section shows the material name on the Material page and the product name on the Product page.

| ![Animation of the Material details page with the injected Custom Page Section at the top, then the product link is clicked and the Product details page opens with the same section showing the product name](https://image.j-roque.com/posts/20261217-ui-flex-components/custom-section-two-pages.gif) |
|:--:|
| *The same injected section on the Material and Product details pages.* |

## Use Case 4: Add a Property Editor to a Wizard Step

The Ship wizard has a step with To Facility and Shipping Label. We want a required field between them.

```ts
{
    id: 'cmf-core-business-controls-propertycontainer',
    context: 'cmf-mes-material-wizard-ship-stepship',
    subComponentsToAdd: [
        {
            target: {
                anchor: 'cmf-core-business-controls-propertyeditor',
                index: 0,
                location: FlexComponentLocation.NextTo
            },
            components: [
                {
                    component: () => import(
                        /* webpackExports: "DemoPropertyEditorComponent" */
                        'customization-demo').then(m => m.DemoPropertyEditorComponent),
                    subComponent: 'cmf-core-business-controls-propertyeditor'
                }
            ]
        }
    ]
}
```

The anchor is the first property editor (index 0, To Facility), and `NextTo` places the new required "Custom Field" in second position.

| ![Ship Material wizard with an injected required Custom Field placed between To Facility and Shipping Label](https://image.j-roque.com/posts/20261217-ui-flex-components/ship-wizard-custom-field.png) |
|:--:|
| *The Custom Field lands between To Facility and Shipping Label.* |

The `context` is the step, `...-ship-stepship`, which is the narrowest ancestor that identifies the place. Property containers appear in many screens, so a broader context would add the field to all of them.

Handling the value works as in the first use case. Use the wizard bag, or proxy `prepareTransactionInput` so the Ship service receives it. In that case the component injects the Ship wizard's own host class instead of `WizardTrackIn`.

## Use Case 5: What Happens Without a Context

This rule has no `context`.

```ts
{
    id: 'cmf-core-controls-wizard-footer',
    subComponentsToAdd: [
        {
            target: { anchor: 'button', index: -1, location: FlexComponentLocation.NextTo },
            components: [
                {
                    component: () => import(
                        /* webpackExports: "DemoButtonComponent" */
                        'customization-demo').then(m => m.DemoButtonComponent),
                    subComponent: 'button'
                }
            ]
        }
    ]
}
```

The "????" button is injected before the first button of every wizard footer: Ship, Merge, Dispatch and Track-In.

| ![Animation of the Ship, Merge and Dispatch and Track-In wizards, each showing the injected ???? button to the left of Cancel](https://image.j-roque.com/posts/20261217-ui-flex-components/footer-button-everywhere.gif) |
|:--:|
| *One rule without a context, and the button shows up in every wizard.* |

You may have spotted this button already. This rule was active while I captured every example, so the stray "????" button is in every wizard screenshot above: the track-in step, the BOM removal, the Ship wizard.

Without a `context`, the rule applies everywhere and no error is reported. Sometimes changing every instance is what you want, for example a help button on every wizard. Usually it is a mistake, because shared components appear in many views.

## Considerations

Associate changes with the closest possible control in the UI hierarchy: the narrowest `id` combined with a `context`. A specific rule is less likely to be affected by core changes in other screens.

Make sure the injection logic runs after all the required components are loaded. Components injected too early may not render, or may appear in the wrong place.

These are the pitfalls I hit while preparing the examples:

- **Incorrect component selectors.** If a tag name has one wrong character, the rule matches nothing and reports no error.
- **Missing context definitions.** See the footer button.
- **Timing issues with component loading.** The lazy `import()` makes sure your package is loaded before injection, but it is still worth checking the result on a cold load.

When a rule does nothing, check in this order: `advancedCustomization` in `config.json`, the selectors, the `context`, then the timing.

## Final Thoughts

With Flex you still need to know the core UI: you read the DOM, pick selectors and decide how the value reaches the server. You don't maintain a copy of the core component, so core upgrades reach your screens, and your customization is a list of rules plus a few components of your own.

If a screen needs a bigger change than a new field, step or section, building your own UI component makes sense. For those three, a Flex rule is enough.

> This blog post was based on a talk by José Costa on 2026-02-05 @CM-Portugal