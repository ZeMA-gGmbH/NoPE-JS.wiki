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

## Properties

### icon

 `Optional` **icon**: `string`

The Icon to use

#### Inherited from

[ISelectionTemplate](../wiki/types.ui.layout.ISelectionTemplate).[icon](../wiki/types.ui.layout.ISelectionTemplate#icon)

___

### id

 **id**: `number`

___

### keywords

 **keywords**: `string`[]

A List of Keywords, which are used to Find the corresponding Elements

#### Inherited from

[ISelectionTemplate](../wiki/types.ui.layout.ISelectionTemplate).[keywords](../wiki/types.ui.layout.ISelectionTemplate#keywords)

___

### template

 **template**: `T`

The Element containing the Template of a Node

#### Inherited from

[ISelectionTemplate](../wiki/types.ui.layout.ISelectionTemplate).[template](../wiki/types.ui.layout.ISelectionTemplate#template)

___

### text

 **text**: `string`

The Label / Text of the Group, if it is rendered in the Sidebar

#### Inherited from

[ISelectionTemplate](../wiki/types.ui.layout.ISelectionTemplate).[text](../wiki/types.ui.layout.ISelectionTemplate#text)
