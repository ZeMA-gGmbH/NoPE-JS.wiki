# Interface: IPanelInstance

[ui](../wiki/types.ui).[layout](../wiki/types.ui.layout).IPanelInstance

## Properties

### element

 **element**: `HTMLElement`

___

### options

 **options**: [`IPanelOptions`](../wiki/types.ui.layout.IPanelOptions)

___

### panel

 **panel**: `any`

## Methods

### closeMessage

**closeMessage**(): `void`

#### Returns

`void`

___

### destroy

**destroy**(): `void`

#### Returns

`void`

___

### height

**height**(): `number`

#### Returns

`number`

___

### hide

**hide**(`immediate?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `immediate?` | `boolean` |

#### Returns

`void`

___

### lock

**lock**(`message?`, `showSpinner?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `message?` | `string` |
| `showSpinner?` | `boolean` |

#### Returns

`void`

___

### resize

**resize**(`size`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `size` | `number` |

#### Returns

`void`

___

### show

**show**(`immediate?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `immediate?` | `boolean` |

#### Returns

`void`

___

### showMessage

**showMessage**(`options`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Object` |
| `options.body?` | `string` |
| `options.buttons?` | `string` |
| `options.height?` | `number` |
| `options.hideOnClick?` | `boolean` |
| `options.html?` | `string` |
| `options.onClose?` | (`event`: `any`) => `void` |
| `options.onOpen?` | (`event`: `any`) => `void` |
| `options.width?` | `number` |

#### Returns

`void`

___

### unlock

**unlock**(): `void`

#### Returns

`void`

___

### width

**width**(): `number`

#### Returns

`number`
