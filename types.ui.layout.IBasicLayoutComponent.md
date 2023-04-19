# Interface: IBasicLayoutComponent<D\>

[ui](../wiki/types.ui).[layout](../wiki/types.ui.layout).IBasicLayoutComponent

Base Component to render a Layout.

## Type parameters

| Name | Type |
| :------ | :------ |
| `D` | extends [`IMinProvidedDataSet`](../wiki/types.ui.layout.IMinProvidedDataSet) = [`IMinProvidedDataSet`](../wiki/types.ui.layout.IMinProvidedDataSet) |

## Table of contents

### Properties

- [currentMousePosition](../wiki/types.ui.layout.IBasicLayoutComponent#currentmouseposition)
- [data](../wiki/types.ui.layout.IBasicLayoutComponent#data)
- [helpers](../wiki/types.ui.layout.IBasicLayoutComponent#helpers)
- [hotkeysEnabled](../wiki/types.ui.layout.IBasicLayoutComponent#hotkeysenabled)
- [panelControlEnabled](../wiki/types.ui.layout.IBasicLayoutComponent#panelcontrolenabled)
- [panelControlls](../wiki/types.ui.layout.IBasicLayoutComponent#panelcontrolls)
- [panels](../wiki/types.ui.layout.IBasicLayoutComponent#panels)
- [ready](../wiki/types.ui.layout.IBasicLayoutComponent#ready)
- [resized](../wiki/types.ui.layout.IBasicLayoutComponent#resized)
- [toolbar](../wiki/types.ui.layout.IBasicLayoutComponent#toolbar)
- [w2uiLayout](../wiki/types.ui.layout.IBasicLayoutComponent#w2uilayout)

### Methods

- [closeDynamicW2UiPanel](../wiki/types.ui.layout.IBasicLayoutComponent#closedynamicw2uipanel)
- [closeFullscreen](../wiki/types.ui.layout.IBasicLayoutComponent#closefullscreen)
- [controllVisibilityOfPanel](../wiki/types.ui.layout.IBasicLayoutComponent#controllvisibilityofpanel)
- [enablePanelControllButton](../wiki/types.ui.layout.IBasicLayoutComponent#enablepanelcontrollbutton)
- [getElementOfPanel](../wiki/types.ui.layout.IBasicLayoutComponent#getelementofpanel)
- [isPanelVisible](../wiki/types.ui.layout.IBasicLayoutComponent#ispanelvisible)
- [openDynamicW2UiPanel](../wiki/types.ui.layout.IBasicLayoutComponent#opendynamicw2uipanel)
- [openFullscreen](../wiki/types.ui.layout.IBasicLayoutComponent#openfullscreen)
- [setContentOfPanel](../wiki/types.ui.layout.IBasicLayoutComponent#setcontentofpanel)
- [setVisibilityOfPanel](../wiki/types.ui.layout.IBasicLayoutComponent#setvisibilityofpanel)
- [toggleEdit](../wiki/types.ui.layout.IBasicLayoutComponent#toggleedit)
- [toggleScreenMode](../wiki/types.ui.layout.IBasicLayoutComponent#togglescreenmode)

## Properties

### currentMousePosition

• **currentMousePosition**: `MouseEvent`

Element to access the current Mouse-Position

**`Memberof`**

IBasicLayoutComponent

#### Defined in

[lib/types/ui/layout.interface.ts:1088](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L1088)

___

### data

• `Readonly` **data**: `D`

Contains an actual set of the current data.

#### Defined in

[lib/types/ui/layout.interface.ts:1215](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L1215)

___

### helpers

• **helpers**: `Object`

Element containing specific helpers.

**`Author`**

M.Karkowski

**`Memberof`**

IBasicLayoutComponent

#### Index signature

▪ [index: `string`]: (...`args`: `any`) => `any`

#### Defined in

[lib/types/ui/layout.interface.ts:1072](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L1072)

___

### hotkeysEnabled

• **hotkeysEnabled**: `boolean`

You can disable the hot-keys defined in configuration

**`Memberof`**

IBasicLayoutComponent

#### Defined in

[lib/types/ui/layout.interface.ts:1096](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L1096)

___

### panelControlEnabled

• **panelControlEnabled**: `boolean`

Flag, to toggle the Panel-Control. If set to false this control is not shown.

**`Memberof`**

IBasicLayoutComponent

#### Defined in

[lib/types/ui/layout.interface.ts:1080](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L1080)

___

### panelControlls

• **panelControlls**: [`IPanelControl`](../wiki/types.ui.layout.IPanelControl)[]

Controll elements for the Panels. Contains a toggle function,
an icon, tooltip etc. This shows / hides the panels.

**`Memberof`**

IBasicLayoutComponent

#### Defined in

[lib/types/ui/layout.interface.ts:1009](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L1009)

___

### panels

• **panels**: [`IPossiblePanels`](../wiki/types.ui.layout#ipossiblepanels)

The Elment, holding the currently created instances.

**`Memberof`**

IBasicLayoutComponent

#### Defined in

[lib/types/ui/layout.interface.ts:1000](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L1000)

___

### ready

• **ready**: [`INopeObservable`](../wiki/observables.INopeObservable)<`boolean`, `boolean`, `boolean`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

Flag, showing if the layout is ready or not.

**`Memberof`**

IBasicLayoutComponent

#### Defined in

[lib/types/ui/layout.interface.ts:984](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L984)

___

### resized

• **resized**: [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<[`IPossiblePanels`](../wiki/types.ui.layout#ipossiblepanels), [`IPossiblePanels`](../wiki/types.ui.layout#ipossiblepanels), [`IPossiblePanels`](../wiki/types.ui.layout#ipossiblepanels), [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

An Eventemitter, to show that the system has been resized

**`Memberof`**

IBasicLayoutComponent

#### Defined in

[lib/types/ui/layout.interface.ts:992](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L992)

___

### toolbar

• **toolbar**: `Object`

Items of the Toolbar.

**`Memberof`**

IBasicLayoutComponent

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `tabElement` | `any` | The w2ui-elment of the tabs. |
| `toolbarElement` | `any` | The w2ui-element of the toolbar (The icons) |
| `add` | (`tabID`: `string`, `config`: { `disabled?`: `boolean` ; `hidden?`: `boolean` ; `menu`: [`IMenubar`](../wiki/types.ui.layout.IMenubar)<`D`\> ; `onActive?`: (`D`: `any`) => `Promise`<`boolean`\> ; `onLeave?`: (`D`: `any`) => `Promise`<`boolean`\> ; `text`: `string` ; `tooltip?`: `string`  }) => `void` | The Tab to add. |
| `destroy` | () => `void` | Callback to destroy the Toolbar. |
| `lock` | (`tab?`: `string`) => `void` | Locks the tabs. |
| `release` | (`tab?`: `string`) => `void` | Releases the tabs. |
| `remove` | (`tabID`: `string`) => `void` | Removes the tab. |

#### Defined in

[lib/types/ui/layout.interface.ts:1017](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L1017)

___

### w2uiLayout

• **w2uiLayout**: `any`

The original W2UI Layout. See [here](https://w2ui.com/web/docs/2.0/) for more details and navigate to `layout`.
There you'll find all methods, events and properties to manipulate the layout. But you should use the wrappers,
provided by the abstraction in here.

**`Memberof`**

IBasicLayoutComponent

#### Defined in

[lib/types/ui/layout.interface.ts:1064](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L1064)

## Methods

### closeDynamicW2UiPanel

▸ **closeDynamicW2UiPanel**(`options`): `Promise`<`void`\>

Closes a dynamic window!

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | `Object` | The options to use. |
| `options.panel` | [`ValidPanels`](../wiki/types.ui.layout#validpanels-1) | The Panel to show |
| `options.silent?` | `boolean` | Appends the Panel or replaces it. |

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/types/ui/layout.interface.ts:1164](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L1164)

___

### closeFullscreen

▸ **closeFullscreen**(): `void`

Helper to close the fullscreen of the Lay

#### Returns

`void`

#### Defined in

[lib/types/ui/layout.interface.ts:1210](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L1210)

___

### controllVisibilityOfPanel

▸ **controllVisibilityOfPanel**(`panel`, `visible`): `void`

Function to toggle the visiblity of a given panel.

**`Memberof`**

IBasicLayoutComponent

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `panel` | [`ValidPanels`](../wiki/types.ui.layout#validpanels-1) | The panel to manipulate. |
| `visible` | `boolean` | The visibility. `false` => hidden; `true` => visible. |

#### Returns

`void`

#### Defined in

[lib/types/ui/layout.interface.ts:1114](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L1114)

___

### enablePanelControllButton

▸ **enablePanelControllButton**(`panel`, `enabled`): `void`

Helper to enable/disable the Controll Button of a panel. Therefore the Controll-Button
must be present.

**`Memberof`**

IBasicLayoutComponent

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `panel` | [`ValidPanels`](../wiki/types.ui.layout#validpanels-1) | The panel of the button to manipulate. |
| `enabled` | `boolean` | `false` => disable; `true` => enable. |

#### Returns

`void`

#### Defined in

[lib/types/ui/layout.interface.ts:1124](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L1124)

___

### getElementOfPanel

▸ **getElementOfPanel**(`panel`): `any`

Returns the div of the panel.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `panel` | [`ValidPanels`](../wiki/types.ui.layout#validpanels-1) | THe Panel. |

#### Returns

`any`

#### Defined in

[lib/types/ui/layout.interface.ts:1175](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L1175)

___

### isPanelVisible

▸ **isPanelVisible**(`panel`): `boolean`

Helper, to check if the desired Panel is visible or not

**`Memberof`**

IBasicLayoutComponent

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `panel` | [`ValidPanels`](../wiki/types.ui.layout#validpanels-1) | The panel to check. |

#### Returns

`boolean`

#### Defined in

[lib/types/ui/layout.interface.ts:1105](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L1105)

___

### openDynamicW2UiPanel

▸ **openDynamicW2UiPanel**<`I`, `O`\>(`options`): `Promise`<`O`\>

Opens a dynamic w2ui panel

**`Author`**

M.Karkowski

**`Memberof`**

IBasicLayoutComponent

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `I` | `any` | Input data |
| `O` | extends [`TRenderFunctionResult`](../wiki/types.ui.layout#trenderfunctionresult) = [`TRenderFunctionResult`](../wiki/types.ui.layout#trenderfunctionresult) | Result Function of the Function |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | `Object` | The ptions |
| `options.append?` | `boolean` | Appends the Panel or replaces it. |
| `options.input?` | `I` | Input which is fowarded to the render Function "render" |
| `options.panel` | [`ValidPanels`](../wiki/types.ui.layout#validpanels-1) | The Panel to show |
| `options.render` | [`TRenderFunction`](../wiki/types.ui.layout#trenderfunction)<`I`, `O`, `D`\> | Callback which will be called to create the element |
| `options.showOnCreate?` | `boolean` | Show the Panel on creating |

#### Returns

`Promise`<`O`\>

#### Defined in

[lib/types/ui/layout.interface.ts:1144](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L1144)

___

### openFullscreen

▸ **openFullscreen**(): `void`

Helper to open the fullscreen of the Layout.

#### Returns

`void`

#### Defined in

[lib/types/ui/layout.interface.ts:1205](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L1205)

___

### setContentOfPanel

▸ **setContentOfPanel**(`panel`, `content`): `void`

Updates the content of the Panel.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `panel` | [`ValidPanels`](../wiki/types.ui.layout#validpanels-1) | The panel |
| `content` | `string` | The content / HTML |

#### Returns

`void`

#### Defined in

[lib/types/ui/layout.interface.ts:1182](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L1182)

___

### setVisibilityOfPanel

▸ **setVisibilityOfPanel**(`panel`, `show`): `void`

Changes the visiblity of a panel

**`Author`**

M.Karkowski

**`Memberof`**

IBasicLayoutComponent

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `panel` | [`ValidPanels`](../wiki/types.ui.layout#validpanels-1) | The panel to consider |
| `show` | `boolean` | The Flag to show / hide the panel. VISIBLE = TRUE; |

#### Returns

`void`

#### Defined in

[lib/types/ui/layout.interface.ts:1192](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L1192)

___

### toggleEdit

▸ **toggleEdit**(`mode?`): `void`

Toggles the Edit mode.

**`Memberof`**

IBasicLayoutComponent

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `mode?` | `boolean` | The Mode. To force. |

#### Returns

`void`

#### Defined in

[lib/types/ui/layout.interface.ts:1132](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L1132)

___

### toggleScreenMode

▸ **toggleScreenMode**(): `void`

Helper to toggle the Screen mode (Fullscreen or normal)

**`Author`**

M.Karkowski

**`Memberof`**

IBasicLayoutComponent

#### Returns

`void`

#### Defined in

[lib/types/ui/layout.interface.ts:1200](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L1200)
