# Interface: IToolbarConfig<D\>

[ui](../wiki/types.ui).[layout](../wiki/types.ui.layout).IToolbarConfig

An Interface to define a Windows-Like-Toolbar.

## Type parameters

| Name | Type |
| :------ | :------ |
| `D` | extends [`IMinProvidedDataSet`](../wiki/types.ui.layout.IMinProvidedDataSet) |

## Table of contents

### Properties

- [activeTab](../wiki/types.ui.layout.IToolbarConfig#activetab)
- [tabs](../wiki/types.ui.layout.IToolbarConfig#tabs)

## Properties

### activeTab

• `Optional` **activeTab**: `string`

#### Defined in

[lib/types/ui/layout.interface.ts:620](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L620)

___

### tabs

• **tabs**: `Object`

#### Index signature

▪ [index: `string`]: { `disabled?`: `boolean` ; `hidden?`: `boolean` ; `menu`: [`IMenubar`](../wiki/types.ui.layout.IMenubar)<`D`\> ; `onActive?`: (`D`: `any`) => `Promise`<`boolean`\> ; `onLeave?`: (`D`: `any`) => `Promise`<`boolean`\> ; `text`: `string` ; `tooltip?`: `string`  }

#### Defined in

[lib/types/ui/layout.interface.ts:622](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L622)
