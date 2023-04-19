# Interface: ISelectionTemplate<T\>

[ui](../wiki/types.ui).[layout](../wiki/types.ui.layout).ISelectionTemplate

A Template for an element in the Sidebar

## Type parameters

| Name |
| :------ |
| `T` |

## Hierarchy

- **`ISelectionTemplate`**

  ↳ [`ISelectionElement`](../wiki/types.ui.layout.ISelectionElement)

## Table of contents

### Properties

- [icon](../wiki/types.ui.layout.ISelectionTemplate#icon)
- [keywords](../wiki/types.ui.layout.ISelectionTemplate#keywords)
- [template](../wiki/types.ui.layout.ISelectionTemplate#template)
- [text](../wiki/types.ui.layout.ISelectionTemplate#text)

## Properties

### icon

• `Optional` **icon**: `string`

The Icon to use

#### Defined in

[lib/types/ui/layout.interface.ts:729](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L729)

___

### keywords

• **keywords**: `string`[]

A List of Keywords, which are used to Find the corresponding Elements

#### Defined in

[lib/types/ui/layout.interface.ts:725](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L725)

___

### template

• **template**: `T`

The Element containing the Template of a Node

#### Defined in

[lib/types/ui/layout.interface.ts:727](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L727)

___

### text

• **text**: `string`

The Label / Text of the Group, if it is rendered in the Sidebar

#### Defined in

[lib/types/ui/layout.interface.ts:723](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L723)
