# Interface: ISelectionContextMenuEntry<T\>

[ui](../wiki/types.ui).[layout](../wiki/types.ui.layout).ISelectionContextMenuEntry

## Type parameters

| Name |
| :------ |
| `T` |

## Hierarchy

- **`ISelectionContextMenuEntry`**

  ↳ [`IAdditionalSelectionContextMenuEntry`](../wiki/types.ui.layout.IAdditionalSelectionContextMenuEntry)

## Table of contents

### Properties

- [callback](../wiki/types.ui.layout.ISelectionContextMenuEntry#callback)
- [hidden](../wiki/types.ui.layout.ISelectionContextMenuEntry#hidden)
- [icon](../wiki/types.ui.layout.ISelectionContextMenuEntry#icon)
- [id](../wiki/types.ui.layout.ISelectionContextMenuEntry#id)
- [text](../wiki/types.ui.layout.ISelectionContextMenuEntry#text)

## Properties

### callback

• `Optional` **callback**: (`menu`: [`ISelectionContextMenuEntry`](../wiki/types.ui.layout.ISelectionContextMenuEntry)<`T`\>[], `item`: `T`) => `void`

#### Type declaration

▸ (`menu`, `item`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `menu` | [`ISelectionContextMenuEntry`](../wiki/types.ui.layout.ISelectionContextMenuEntry)<`T`\>[] |
| `item` | `T` |

##### Returns

`void`

#### Defined in

[lib/types/ui/layout.interface.ts:607](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L607)

___

### hidden

• `Optional` **hidden**: `boolean`

#### Defined in

[lib/types/ui/layout.interface.ts:606](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L606)

___

### icon

• `Optional` **icon**: `string`

#### Defined in

[lib/types/ui/layout.interface.ts:605](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L605)

___

### id

• **id**: `string`

#### Defined in

[lib/types/ui/layout.interface.ts:603](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L603)

___

### text

• **text**: `string`

#### Defined in

[lib/types/ui/layout.interface.ts:604](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L604)
