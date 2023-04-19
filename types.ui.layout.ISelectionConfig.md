# Interface: ISelectionConfig<T\>

[ui](../wiki/types.ui).[layout](../wiki/types.ui.layout).ISelectionConfig

The complete Config of the Selection interface

## Type parameters

| Name |
| :------ |
| `T` |

## Table of contents

### Properties

- [elements](../wiki/types.ui.layout.ISelectionConfig#elements)
- [favorites](../wiki/types.ui.layout.ISelectionConfig#favorites)

## Properties

### elements

• **elements**: `Object`

#### Index signature

▪ [index: `string`]: { `id`: `string` ; `items`: ([`ISelectionTemplate`](../wiki/types.ui.layout.ISelectionTemplate)<`T`\> \| [`ISelectionGroup`](../wiki/types.ui.layout.ISelectionGroup)<`T`\>)[] ; `label`: `string`  }

#### Defined in

[lib/types/ui/layout.interface.ts:737](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L737)

___

### favorites

• **favorites**: [`ISelectionTemplate`](../wiki/types.ui.layout.ISelectionTemplate)<`T`\>[]

#### Defined in

[lib/types/ui/layout.interface.ts:736](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L736)
