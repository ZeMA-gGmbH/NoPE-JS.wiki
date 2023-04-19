# Interface: ISelectionContextMenuEntry<T\>

[ui](../wiki/types.ui).[layout](../wiki/types.ui.layout).ISelectionContextMenuEntry

## Type parameters

| Name |
| :------ |
| `T` |

## Hierarchy

- **`ISelectionContextMenuEntry`**

  ↳ [`IAdditionalSelectionContextMenuEntry`](../wiki/types.ui.layout.IAdditionalSelectionContextMenuEntry)

## Properties

### callback

 `Optional` **callback**: (`menu`: [`ISelectionContextMenuEntry`](../wiki/types.ui.layout.ISelectionContextMenuEntry)<`T`\>[], `item`: `T`) => `void`

#### Type declaration

(`menu`, `item`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `menu` | [`ISelectionContextMenuEntry`](../wiki/types.ui.layout.ISelectionContextMenuEntry)<`T`\>[] |
| `item` | `T` |

##### Returns

`void`

___

### hidden

 `Optional` **hidden**: `boolean`

___

### icon

 `Optional` **icon**: `string`

___

### id

 **id**: `string`

___

### text

 **text**: `string`
