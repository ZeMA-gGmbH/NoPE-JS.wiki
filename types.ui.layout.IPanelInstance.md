# Interface: IPanelInstance

[ui](../wiki/types.ui).[layout](../wiki/types.ui.layout).IPanelInstance

## Table of contents

### Properties

- [element](../wiki/types.ui.layout.IPanelInstance#element)
- [options](../wiki/types.ui.layout.IPanelInstance#options)
- [panel](../wiki/types.ui.layout.IPanelInstance#panel)

### Methods

- [closeMessage](../wiki/types.ui.layout.IPanelInstance#closemessage)
- [destroy](../wiki/types.ui.layout.IPanelInstance#destroy)
- [height](../wiki/types.ui.layout.IPanelInstance#height)
- [hide](../wiki/types.ui.layout.IPanelInstance#hide)
- [lock](../wiki/types.ui.layout.IPanelInstance#lock)
- [resize](../wiki/types.ui.layout.IPanelInstance#resize)
- [show](../wiki/types.ui.layout.IPanelInstance#show)
- [showMessage](../wiki/types.ui.layout.IPanelInstance#showmessage)
- [unlock](../wiki/types.ui.layout.IPanelInstance#unlock)
- [width](../wiki/types.ui.layout.IPanelInstance#width)

## Properties

### element

• **element**: `HTMLElement`

#### Defined in

[lib/types/ui/layout.interface.ts:672](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L672)

___

### options

• **options**: [`IPanelOptions`](../wiki/types.ui.layout.IPanelOptions)

#### Defined in

[lib/types/ui/layout.interface.ts:703](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L703)

___

### panel

• **panel**: `any`

#### Defined in

[lib/types/ui/layout.interface.ts:670](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L670)

## Methods

### closeMessage

▸ **closeMessage**(): `void`

#### Returns

`void`

#### Defined in

[lib/types/ui/layout.interface.ts:693](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L693)

___

### destroy

▸ **destroy**(): `void`

#### Returns

`void`

#### Defined in

[lib/types/ui/layout.interface.ts:674](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L674)

___

### height

▸ **height**(): `number`

#### Returns

`number`

#### Defined in

[lib/types/ui/layout.interface.ts:701](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L701)

___

### hide

▸ **hide**(`immediate?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `immediate?` | `boolean` |

#### Returns

`void`

#### Defined in

[lib/types/ui/layout.interface.ts:676](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L676)

___

### lock

▸ **lock**(`message?`, `showSpinner?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `message?` | `string` |
| `showSpinner?` | `boolean` |

#### Returns

`void`

#### Defined in

[lib/types/ui/layout.interface.ts:697](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L697)

___

### resize

▸ **resize**(`size`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `size` | `number` |

#### Returns

`void`

#### Defined in

[lib/types/ui/layout.interface.ts:680](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L680)

___

### show

▸ **show**(`immediate?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `immediate?` | `boolean` |

#### Returns

`void`

#### Defined in

[lib/types/ui/layout.interface.ts:678](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L678)

___

### showMessage

▸ **showMessage**(`options`): `void`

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

#### Defined in

[lib/types/ui/layout.interface.ts:682](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L682)

___

### unlock

▸ **unlock**(): `void`

#### Returns

`void`

#### Defined in

[lib/types/ui/layout.interface.ts:695](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L695)

___

### width

▸ **width**(): `number`

#### Returns

`number`

#### Defined in

[lib/types/ui/layout.interface.ts:699](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L699)
