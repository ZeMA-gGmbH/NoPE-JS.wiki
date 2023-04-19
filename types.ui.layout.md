# Namespace: layout

[types](../wiki/types).[ui](../wiki/types.ui).layout

## Interfaces

- [IAdditionalSelectionContextMenuEntry](../wiki/types.ui.layout.IAdditionalSelectionContextMenuEntry)
- [IBaseElement](../wiki/types.ui.layout.IBaseElement)
- [IBasicLayoutComponent](../wiki/types.ui.layout.IBasicLayoutComponent)
- [IBreak](../wiki/types.ui.layout.IBreak)
- [IButton](../wiki/types.ui.layout.IButton)
- [ICheckbox](../wiki/types.ui.layout.ICheckbox)
- [IColor](../wiki/types.ui.layout.IColor)
- [ICustomDropDown](../wiki/types.ui.layout.ICustomDropDown)
- [ICustomHTML](../wiki/types.ui.layout.ICustomHTML)
- [ICustomRender](../wiki/types.ui.layout.ICustomRender)
- [IHotKeyAction](../wiki/types.ui.layout.IHotKeyAction)
- [ILayout](../wiki/types.ui.layout.ILayout)
- [ILayoutOptions](../wiki/types.ui.layout.ILayoutOptions)
- [IMenu](../wiki/types.ui.layout.IMenu)
- [IMenuCheckbox](../wiki/types.ui.layout.IMenuCheckbox)
- [IMenubar](../wiki/types.ui.layout.IMenubar)
- [IMinProvidedDataSet](../wiki/types.ui.layout.IMinProvidedDataSet)
- [IPanel](../wiki/types.ui.layout.IPanel)
- [IPanelControl](../wiki/types.ui.layout.IPanelControl)
- [IPanelInstance](../wiki/types.ui.layout.IPanelInstance)
- [IPanelOptions](../wiki/types.ui.layout.IPanelOptions)
- [IRadioButton](../wiki/types.ui.layout.IRadioButton)
- [IRadioMenuItemDescription](../wiki/types.ui.layout.IRadioMenuItemDescription)
- [IRenderHTML](../wiki/types.ui.layout.IRenderHTML)
- [IRenderMarkdown](../wiki/types.ui.layout.IRenderMarkdown)
- [IRenderW2UIElement](../wiki/types.ui.layout.IRenderW2UIElement)
- [ISelectionConfig](../wiki/types.ui.layout.ISelectionConfig)
- [ISelectionContextMenuEntry](../wiki/types.ui.layout.ISelectionContextMenuEntry)
- [ISelectionElement](../wiki/types.ui.layout.ISelectionElement)
- [ISelectionGroup](../wiki/types.ui.layout.ISelectionGroup)
- [ISelectionTemplate](../wiki/types.ui.layout.ISelectionTemplate)
- [ISpacer](../wiki/types.ui.layout.ISpacer)
- [ITab](../wiki/types.ui.layout.ITab)
- [ITabProps](../wiki/types.ui.layout.ITabProps)
- [ITextColor](../wiki/types.ui.layout.ITextColor)
- [IToolbar](../wiki/types.ui.layout.IToolbar)
- [IToolbarConfig](../wiki/types.ui.layout.IToolbarConfig)
- [IW2UISelection](../wiki/types.ui.layout.IW2UISelection)

## Type Aliases

### IAdaptDataCallback

 **IAdaptDataCallback**<`D`\>: (`event`: `any`, `panels`: [`IPossiblePanels`](../wiki/types.ui.layout#ipossiblepanels)) => `D`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `D` | extends [`IMinProvidedDataSet`](../wiki/types.ui.layout.IMinProvidedDataSet) |

#### Type declaration

(`event`, `panels`): `D`

Default Callback for Buttons etc inside of a toolbar and the layout.

##### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `any` |
| `panels` | [`IPossiblePanels`](../wiki/types.ui.layout#ipossiblepanels) |

##### Returns

`D`

___

### ICallback

 **ICallback**<`D`\>: (`data`: `D`) => `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `D` | extends [`IMinProvidedDataSet`](../wiki/types.ui.layout.IMinProvidedDataSet) |

#### Type declaration

(`data`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `D` |

##### Returns

`void`

___

### IPanels

 **IPanels**: { [P in ValidPanels]?: IPanelControl }

___

### IPossiblePanels

 **IPossiblePanels**: { [P in ValidPanels]?: IPanelInstance }

___

### IToolbarElements

 **IToolbarElements**<`D`\>: [`IButton`](../wiki/types.ui.layout.IButton)<`D`\> \| [`ICheckbox`](../wiki/types.ui.layout.ICheckbox)<`D`\> \| [`IRadioButton`](../wiki/types.ui.layout.IRadioButton)<`D`\> \| [`IMenu`](../wiki/types.ui.layout.IMenu)<`D`\> \| [`IMenuCheckbox`](../wiki/types.ui.layout.IMenuCheckbox)<`D`\> \| [`ICustomDropDown`](../wiki/types.ui.layout.ICustomDropDown)<`D`\> \| [`ICustomHTML`](../wiki/types.ui.layout.ICustomHTML)<`D`\> \| [`IColor`](../wiki/types.ui.layout.IColor)<`D`\> \| [`ITextColor`](../wiki/types.ui.layout.ITextColor)<`D`\> \| [`IBreak`](../wiki/types.ui.layout.IBreak) \| [`ISpacer`](../wiki/types.ui.layout.ISpacer)

Type describing valid Elements of A Menu

#### Type parameters

| Name | Type |
| :------ | :------ |
| `D` | extends [`IMinProvidedDataSet`](../wiki/types.ui.layout.IMinProvidedDataSet) |

___

### TRenderAngularComponentAtElement

 **TRenderAngularComponentAtElement**<`T`\>: (`options`: { `component`: `T` ; `element`: `any` ; `inputs?`: { `[index: string]`: `any`;  } ; `outputs?`: { `[index: string]`: (`value`: `any`) => `void`;  }  }) => { `destroy`: () => `void` ; `instance`: `T`  }

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `any` |

#### Type declaration

(`options`): `Object`

##### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Object` |
| `options.component` | `T` |
| `options.element` | `any` |
| `options.inputs?` | `Object` |
| `options.outputs?` | `Object` |

##### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `destroy` | () => `void` |
| `instance` | `T` |

___

### TRenderFunction

 **TRenderFunction**<`I`, `O`, `D`\>: (`div`: `HTMLDivElement`, `options`: { `input`: `I` ; `layout`: [`IBasicLayoutComponent`](../wiki/types.ui.layout.IBasicLayoutComponent)<`D`\> ; `setVisibilityOfPanel`: (`value`: `boolean`) => `void`  }) => `Promise`<`O`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `I` | `I` |
| `O` | extends [`TRenderFunctionResult`](../wiki/types.ui.layout#trenderfunctionresult) = [`TRenderFunctionResult`](../wiki/types.ui.layout#trenderfunctionresult) |
| `D` | extends [`IMinProvidedDataSet`](../wiki/types.ui.layout.IMinProvidedDataSet) = [`IMinProvidedDataSet`](../wiki/types.ui.layout.IMinProvidedDataSet) |

#### Type declaration

(`div`, `options`): `Promise`<`O`\>

Type which is used to render an custom html code.
Must return a function, which will be called if
the panel is destroyed.

##### Parameters

| Name | Type |
| :------ | :------ |
| `div` | `HTMLDivElement` |
| `options` | `Object` |
| `options.input` | `I` |
| `options.layout` | [`IBasicLayoutComponent`](../wiki/types.ui.layout.IBasicLayoutComponent)<`D`\> |
| `options.setVisibilityOfPanel` | (`value`: `boolean`) => `void` |

##### Returns

`Promise`<`O`\>

___

### TRenderFunctionResult

 **TRenderFunctionResult**: `Object`

Type which is used to render an custom html code.
Must return a function, which will be called if
the panel is destroyed.

Result, that must be provided by the Render Function.

#### Type declaration

| Name | Type |
| :------ | :------ |
| `onDestroy?` | () => `Promise`<`boolean`\> |
| `onHide?` | () => `Promise`<`boolean`\> |
| `onShow?` | () => `Promise`<`void`\> |

___

### TRendering

 **TRendering**: [`IRenderHTML`](../wiki/types.ui.layout.IRenderHTML) \| [`IRenderW2UIElement`](../wiki/types.ui.layout.IRenderW2UIElement) \| [`IRenderMarkdown`](../wiki/types.ui.layout.IRenderMarkdown) \| [`ICustomRender`](../wiki/types.ui.layout.ICustomRender)

___

### ValidPanels

 **ValidPanels**: ``"left"`` \| ``"right"`` \| ``"top"`` \| ``"bottom"`` \| ``"preview"`` \| ``"main"``

Valid panel defintions. (see w2ui)

## Variables

### ValidPanels

 **ValidPanels**: [`ValidPanels`](../wiki/types.ui.layout#validpanels-1)[]
