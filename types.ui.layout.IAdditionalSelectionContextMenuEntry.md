# Interface: IAdditionalSelectionContextMenuEntry<T\>

[ui](../wiki/types.ui).[layout](../wiki/types.ui.layout).IAdditionalSelectionContextMenuEntry

## Type parameters

| Name |
| :------ |
| `T` |

## Hierarchy

- [`ISelectionContextMenuEntry`](../wiki/types.ui.layout.ISelectionContextMenuEntry)<`T`\>

  ↳ **`IAdditionalSelectionContextMenuEntry`**

## Table of contents

### Properties

- [callback](../wiki/types.ui.layout.IAdditionalSelectionContextMenuEntry#callback)
- [hidden](../wiki/types.ui.layout.IAdditionalSelectionContextMenuEntry#hidden)
- [icon](../wiki/types.ui.layout.IAdditionalSelectionContextMenuEntry#icon)
- [id](../wiki/types.ui.layout.IAdditionalSelectionContextMenuEntry#id)
- [text](../wiki/types.ui.layout.IAdditionalSelectionContextMenuEntry#text)

## Properties

### callback

• **callback**: (`menu`: [`ISelectionContextMenuEntry`](../wiki/types.ui.layout.ISelectionContextMenuEntry)<`T`\>[], `item`: `T`) => `void`

#### Type declaration

▸ (`menu`, `item`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `menu` | [`ISelectionContextMenuEntry`](../wiki/types.ui.layout.ISelectionContextMenuEntry)<`T`\>[] |
| `item` | `T` |

##### Returns

`void`

#### Overrides

[ISelectionContextMenuEntry](../wiki/types.ui.layout.ISelectionContextMenuEntry).[callback](../wiki/types.ui.layout.ISelectionContextMenuEntry#callback)

#### Defined in

[lib/types/ui/layout.interface.ts:612](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L612)

___

### hidden

• `Optional` **hidden**: `boolean`

#### Inherited from

[ISelectionContextMenuEntry](../wiki/types.ui.layout.ISelectionContextMenuEntry).[hidden](../wiki/types.ui.layout.ISelectionContextMenuEntry#hidden)

#### Defined in

[lib/types/ui/layout.interface.ts:606](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L606)

___

### icon

• `Optional` **icon**: `string`

#### Inherited from

[ISelectionContextMenuEntry](../wiki/types.ui.layout.ISelectionContextMenuEntry).[icon](../wiki/types.ui.layout.ISelectionContextMenuEntry#icon)

#### Defined in

[lib/types/ui/layout.interface.ts:605](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L605)

___

### id

• **id**: `string`

#### Inherited from

[ISelectionContextMenuEntry](../wiki/types.ui.layout.ISelectionContextMenuEntry).[id](../wiki/types.ui.layout.ISelectionContextMenuEntry#id)

#### Defined in

[lib/types/ui/layout.interface.ts:603](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L603)

___

### text

• **text**: `string`

#### Inherited from

[ISelectionContextMenuEntry](../wiki/types.ui.layout.ISelectionContextMenuEntry).[text](../wiki/types.ui.layout.ISelectionContextMenuEntry#text)

#### Defined in

[lib/types/ui/layout.interface.ts:604](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L604)
