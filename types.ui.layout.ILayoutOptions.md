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

## Properties

### adaptData

 **adaptData**: [`IAdaptDataCallback`](../wiki/types.ui.layout#iadaptdatacallback)<`D`\>

An addtional Function which will be called before a Callback of the Context-Menu
or Toolbar will be called.

**`Memberof`**

ILayoutOptions

___

### dispose

 `Optional` **dispose**: () => `Promise`<`void`\>

#### Type declaration

(): `Promise`<`void`\>

Function, which will be called before the Componented is getting destroyed.
This function could be used to clean up everything

**`Memberof`**

ILayoutOptions

##### Returns

`Promise`<`void`\>

___

### fullScreen

 `Optional` **fullScreen**: `boolean`

Boolean to toggle the FullScreen

**`Author`**

M.Karkowski

**`Memberof`**

ILayoutOptions

___

### hotkeys

 `Optional` **hotkeys**: [`IHotKeyAction`](../wiki/types.ui.layout.IHotKeyAction)<`D`\>[]

Optional Hotkey, which will triggerd custom Functions

**`Memberof`**

ILayoutOptions

___

### id

 `Optional` **id**: `string`

Define a custom ID.

___

### onEditModeChanged

 `Optional` **onEditModeChanged**: (`editingEnabled`: `boolean`) => `Promise`<`void`\>

#### Type declaration

(`editingEnabled`): `Promise`<`void`\>

Callback, which will be used to provide the actual Editmode.

**`Memberof`**

ILayoutOptions

##### Parameters

| Name | Type |
| :------ | :------ |
| `editingEnabled` | `boolean` |

##### Returns

`Promise`<`void`\>

___

### onReady

 `Optional` **onReady**: () => `Promise`<`void`\>

#### Type declaration

(): `Promise`<`void`\>

Called if the layout is ready

**`Author`**

M.Karkowski

**`Memberof`**

ILayoutOptions

##### Returns

`Promise`<`void`\>

___

### onResized

 `Optional` **onResized**: (`panels`: [`IPossiblePanels`](../wiki/types.ui.layout#ipossiblepanels)) => `Promise`<`void`\>

#### Type declaration

(`panels`): `Promise`<`void`\>

Optional callback which will be called it a resize event occours.

**`Memberof`**

ILayoutOptions

##### Parameters

| Name | Type |
| :------ | :------ |
| `panels` | [`IPossiblePanels`](../wiki/types.ui.layout#ipossiblepanels) |

##### Returns

`Promise`<`void`\>

___

### panels

 **panels**: [`IPanel`](../wiki/types.ui.layout.IPanel)[]

A List containing all Panels, which should be generaged

**`Memberof`**

ILayoutOptions

___

### showToggleElements

 `Optional` **showToggleElements**: `boolean`

Helper to show the Toggle Elements or not.

___

### title

 **title**: `string`

The Title which will be shown on the Top.
If not present, no titlebar will be shown

**`Memberof`**

ILayoutOptions

___

### toolbar

 `Optional` **toolbar**: `Object`

Configuration of the Toolbar.

**`Memberof`**

ILayoutOptions

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `config` | [`IToolbarConfig`](../wiki/types.ui.layout.IToolbarConfig)<`D`\> | A Toolbar Configuration. |
| `panel` | [`ValidPanels`](../wiki/types.ui.layout#validpanels-1) | The Panel, which will be used to render the Toolbar. Normally this should be set to "top". |
