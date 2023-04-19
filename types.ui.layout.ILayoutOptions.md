# Interface: ILayoutOptions<D\>

[ui](../wiki/types.ui).[layout](../wiki/types.ui.layout).ILayoutOptions

Options for a Layout

**`Export`**

ILayoutOptions

**`Template`**

The Template Element.

## Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `D` | extends [`IMinProvidedDataSet`](../wiki/types.ui.layout.IMinProvidedDataSet) | Callback Data |

## Table of contents

### Properties

- [adaptData](../wiki/types.ui.layout.ILayoutOptions#adaptdata)
- [dispose](../wiki/types.ui.layout.ILayoutOptions#dispose)
- [fullScreen](../wiki/types.ui.layout.ILayoutOptions#fullscreen)
- [hotkeys](../wiki/types.ui.layout.ILayoutOptions#hotkeys)
- [id](../wiki/types.ui.layout.ILayoutOptions#id)
- [onEditModeChanged](../wiki/types.ui.layout.ILayoutOptions#oneditmodechanged)
- [onReady](../wiki/types.ui.layout.ILayoutOptions#onready)
- [onResized](../wiki/types.ui.layout.ILayoutOptions#onresized)
- [panels](../wiki/types.ui.layout.ILayoutOptions#panels)
- [showToggleElements](../wiki/types.ui.layout.ILayoutOptions#showtoggleelements)
- [title](../wiki/types.ui.layout.ILayoutOptions#title)
- [toolbar](../wiki/types.ui.layout.ILayoutOptions#toolbar)

## Properties

### adaptData

• **adaptData**: [`IAdaptDataCallback`](../wiki/types.ui.layout#iadaptdatacallback)<`D`\>

An addtional Function which will be called before a Callback of the Context-Menu
or Toolbar will be called.

**`Memberof`**

ILayoutOptions

#### Defined in

[lib/types/ui/layout.interface.ts:902](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L902)

___

### dispose

• `Optional` **dispose**: () => `Promise`<`void`\>

#### Type declaration

▸ (): `Promise`<`void`\>

Function, which will be called before the Componented is getting destroyed.
This function could be used to clean up everything

**`Memberof`**

ILayoutOptions

##### Returns

`Promise`<`void`\>

#### Defined in

[lib/types/ui/layout.interface.ts:894](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L894)

___

### fullScreen

• `Optional` **fullScreen**: `boolean`

Boolean to toggle the FullScreen

**`Author`**

M.Karkowski

**`Memberof`**

ILayoutOptions

#### Defined in

[lib/types/ui/layout.interface.ts:929](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L929)

___

### hotkeys

• `Optional` **hotkeys**: [`IHotKeyAction`](../wiki/types.ui.layout.IHotKeyAction)<`D`\>[]

Optional Hotkey, which will triggerd custom Functions

**`Memberof`**

ILayoutOptions

#### Defined in

[lib/types/ui/layout.interface.ts:913](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L913)

___

### id

• `Optional` **id**: `string`

Define a custom ID.

#### Defined in

[lib/types/ui/layout.interface.ts:824](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L824)

___

### onEditModeChanged

• `Optional` **onEditModeChanged**: (`editingEnabled`: `boolean`) => `Promise`<`void`\>

#### Type declaration

▸ (`editingEnabled`): `Promise`<`void`\>

Callback, which will be used to provide the actual Editmode.

**`Memberof`**

ILayoutOptions

##### Parameters

| Name | Type |
| :------ | :------ |
| `editingEnabled` | `boolean` |

##### Returns

`Promise`<`void`\>

#### Defined in

[lib/types/ui/layout.interface.ts:886](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L886)

___

### onReady

• `Optional` **onReady**: () => `Promise`<`void`\>

#### Type declaration

▸ (): `Promise`<`void`\>

Called if the layout is ready

**`Author`**

M.Karkowski

**`Memberof`**

ILayoutOptions

##### Returns

`Promise`<`void`\>

#### Defined in

[lib/types/ui/layout.interface.ts:921](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L921)

___

### onResized

• `Optional` **onResized**: (`panels`: [`IPossiblePanels`](../wiki/types.ui.layout#ipossiblepanels)) => `Promise`<`void`\>

#### Type declaration

▸ (`panels`): `Promise`<`void`\>

Optional callback which will be called it a resize event occours.

**`Memberof`**

ILayoutOptions

##### Parameters

| Name | Type |
| :------ | :------ |
| `panels` | [`IPossiblePanels`](../wiki/types.ui.layout#ipossiblepanels) |

##### Returns

`Promise`<`void`\>

#### Defined in

[lib/types/ui/layout.interface.ts:879](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L879)

___

### panels

• **panels**: [`IPanel`](../wiki/types.ui.layout.IPanel)[]

A List containing all Panels, which should be generaged

**`Memberof`**

ILayoutOptions

#### Defined in

[lib/types/ui/layout.interface.ts:872](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L872)

___

### showToggleElements

• `Optional` **showToggleElements**: `boolean`

Helper to show the Toggle Elements or not.

#### Defined in

[lib/types/ui/layout.interface.ts:838](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L838)

___

### title

• **title**: `string`

The Title which will be shown on the Top.
If not present, no titlebar will be shown

**`Memberof`**

ILayoutOptions

#### Defined in

[lib/types/ui/layout.interface.ts:833](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L833)

___

### toolbar

• `Optional` **toolbar**: `Object`

Configuration of the Toolbar.

**`Memberof`**

ILayoutOptions

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `config` | [`IToolbarConfig`](../wiki/types.ui.layout.IToolbarConfig)<`D`\> | A Toolbar Configuration. |
| `panel` | [`ValidPanels`](../wiki/types.ui.layout#validpanels-1) | The Panel, which will be used to render the Toolbar. Normally this should be set to "top". |

#### Defined in

[lib/types/ui/layout.interface.ts:849](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L849)
