# Interface: ISelectionElement<T\>

[ui](../wiki/types.ui).[layout](../wiki/types.ui.layout).ISelectionElement

The Element, which is rendered in the Selection

(The ID is required by the W2UI)

## Type parameters

| Name |
| :------ |
| `T` |

## Hierarchy

- [`ISelectionTemplate`](../wiki/types.ui.layout.ISelectionTemplate)<`T`\>

  ↳ **`ISelectionElement`**

## Table of contents

### Properties

- [icon](../wiki/types.ui.layout.ISelectionElement#icon)
- [id](../wiki/types.ui.layout.ISelectionElement#id)
- [keywords](../wiki/types.ui.layout.ISelectionElement#keywords)
- [template](../wiki/types.ui.layout.ISelectionElement#template)
- [text](../wiki/types.ui.layout.ISelectionElement#text)

## Properties

### icon

• `Optional` **icon**: `string`

The Icon to use

#### Inherited from

[ISelectionTemplate](../wiki/types.ui.layout.ISelectionTemplate).[icon](../wiki/types.ui.layout.ISelectionTemplate#icon)

#### Defined in

[lib/types/ui/layout.interface.ts:729](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L729)

___

### id

• **id**: `number`

#### Defined in

[lib/types/ui/layout.interface.ts:752](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L752)

___

### keywords

• **keywords**: `string`[]

A List of Keywords, which are used to Find the corresponding Elements

#### Inherited from

[ISelectionTemplate](../wiki/types.ui.layout.ISelectionTemplate).[keywords](../wiki/types.ui.layout.ISelectionTemplate#keywords)

#### Defined in

[lib/types/ui/layout.interface.ts:725](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L725)

___

### template

• **template**: `T`

The Element containing the Template of a Node

#### Inherited from

[ISelectionTemplate](../wiki/types.ui.layout.ISelectionTemplate).[template](../wiki/types.ui.layout.ISelectionTemplate#template)

#### Defined in

[lib/types/ui/layout.interface.ts:727](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L727)

___

### text

• **text**: `string`

The Label / Text of the Group, if it is rendered in the Sidebar

#### Inherited from

[ISelectionTemplate](../wiki/types.ui.layout.ISelectionTemplate).[text](../wiki/types.ui.layout.ISelectionTemplate#text)

#### Defined in

[lib/types/ui/layout.interface.ts:723](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L723)
