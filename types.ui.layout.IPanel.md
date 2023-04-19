# Interface: IPanel

[ui](../wiki/types.ui).[layout](../wiki/types.ui.layout).IPanel

## Hierarchy

- [`IPanelOptions`](../wiki/types.ui.layout.IPanelOptions)

  ↳ **`IPanel`**

## Properties

### callback

 `Optional` **callback**: (`event`: `any`) => `void`

#### Type declaration

(`event`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `any` |

##### Returns

`void`

___

### content

 `Optional` **content**: `any`

#### Inherited from

[IPanelOptions](../wiki/types.ui.layout.IPanelOptions).[content](../wiki/types.ui.layout.IPanelOptions#content)

___

### height

 `Optional` **height**: `number`

#### Inherited from

[IPanelOptions](../wiki/types.ui.layout.IPanelOptions).[height](../wiki/types.ui.layout.IPanelOptions#height)

___

### hidden

 `Optional` **hidden**: `boolean`

#### Inherited from

[IPanelOptions](../wiki/types.ui.layout.IPanelOptions).[hidden](../wiki/types.ui.layout.IPanelOptions#hidden)

___

### id

 **id**: `string`

#### Overrides

[IPanelOptions](../wiki/types.ui.layout.IPanelOptions).[id](../wiki/types.ui.layout.IPanelOptions#id)

___

### maxSize

 `Optional` **maxSize**: `number`

#### Inherited from

[IPanelOptions](../wiki/types.ui.layout.IPanelOptions).[maxSize](../wiki/types.ui.layout.IPanelOptions#maxsize)

___

### minSize

 `Optional` **minSize**: `number`

#### Inherited from

[IPanelOptions](../wiki/types.ui.layout.IPanelOptions).[minSize](../wiki/types.ui.layout.IPanelOptions#minsize)

___

### onHide

 `Optional` **onHide**: (`event`: `any`) => `void`

#### Type declaration

(`event`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `any` |

##### Returns

`void`

___

### onRefresh

 `Optional` **onRefresh**: (`event`: `any`) => `void`

#### Type declaration

(`event`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `any` |

##### Returns

`void`

___

### onResizing

 `Optional` **onResizing**: (`event`: `any`) => `void`

#### Type declaration

(`event`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `any` |

##### Returns

`void`

___

### onShow

 `Optional` **onShow**: (`event`: `any`) => `void`

#### Type declaration

(`event`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `any` |

##### Returns

`void`

___

### overflow

 `Optional` **overflow**: `string`

#### Inherited from

[IPanelOptions](../wiki/types.ui.layout.IPanelOptions).[overflow](../wiki/types.ui.layout.IPanelOptions#overflow)

___

### rendering

 `Optional` **rendering**: [`TRendering`](../wiki/types.ui.layout#trendering)

#### Inherited from

[IPanelOptions](../wiki/types.ui.layout.IPanelOptions).[rendering](../wiki/types.ui.layout.IPanelOptions#rendering)

___

### resizable

 `Optional` **resizable**: `boolean`

#### Inherited from

[IPanelOptions](../wiki/types.ui.layout.IPanelOptions).[resizable](../wiki/types.ui.layout.IPanelOptions#resizable)

___

### show

 `Optional` **show**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `tabs` | `boolean` |
| `toolbar` | `boolean` |

#### Inherited from

[IPanelOptions](../wiki/types.ui.layout.IPanelOptions).[show](../wiki/types.ui.layout.IPanelOptions#show)

___

### size

 `Optional` **size**: `number`

#### Inherited from

[IPanelOptions](../wiki/types.ui.layout.IPanelOptions).[size](../wiki/types.ui.layout.IPanelOptions#size)

___

### style

 `Optional` **style**: `string`

Style for the Panel

#### Overrides

[IPanelOptions](../wiki/types.ui.layout.IPanelOptions).[style](../wiki/types.ui.layout.IPanelOptions#style)

___

### tabs

 `Optional` **tabs**: `Partial`<[`ITabProps`](../wiki/types.ui.layout.ITabProps)\>

#### Inherited from

[IPanelOptions](../wiki/types.ui.layout.IPanelOptions).[tabs](../wiki/types.ui.layout.IPanelOptions#tabs)

___

### title

 `Optional` **title**: `string`

#### Inherited from

[IPanelOptions](../wiki/types.ui.layout.IPanelOptions).[title](../wiki/types.ui.layout.IPanelOptions#title)

___

### toggle

 `Optional` **toggle**: `boolean` \| { `icon`: `string` \| { `hide`: `string` ; `show`: `string`  } ; `tooltip`: `string` \| { `hide`: `string` ; `show`: `string`  }  }

Enable / Disable the Toggle Button on the bottom. Defaults to false.

___

### type

 **type**: [`ValidPanels`](../wiki/types.ui.layout#validpanels-1)

#### Inherited from

[IPanelOptions](../wiki/types.ui.layout.IPanelOptions).[type](../wiki/types.ui.layout.IPanelOptions#type)

___

### width

 `Optional` **width**: `number`

#### Inherited from

[IPanelOptions](../wiki/types.ui.layout.IPanelOptions).[width](../wiki/types.ui.layout.IPanelOptions#width)
