# Interface: IRadioButton<D\>

[ui](../wiki/types.ui).[layout](../wiki/types.ui.layout).IRadioButton

A Classical Radiobutton

## Type parameters

| Name | Type |
| :------ | :------ |
| `D` | extends [`IMinProvidedDataSet`](../wiki/types.ui.layout.IMinProvidedDataSet) |

## Hierarchy

- [`IBaseElement`](../wiki/types.ui.layout.IBaseElement)<`D`\>

  ↳ **`IRadioButton`**

## Properties

### checked

 `Optional` **checked**: `boolean`

Flag, whether this element will be checked or not

___

### count

 `Optional` **count**: `number`

Badge to be rendered as counter (number)

#### Inherited from

[IBaseElement](../wiki/types.ui.layout.IBaseElement).[count](../wiki/types.ui.layout.IBaseElement#count)

___

### disabled

 `Optional` **disabled**: `boolean`

Flag to disable the Element

#### Inherited from

[IBaseElement](../wiki/types.ui.layout.IBaseElement).[disabled](../wiki/types.ui.layout.IBaseElement#disabled)

___

### group

 `Optional` **group**: `string` \| `number`

Group of the Radio-Buttons. A Group contains multiple
Element. But in a group, only one element can be selected
at the same time

___

### hidden

 `Optional` **hidden**: `boolean`

Flag to hide the element.

#### Inherited from

[IBaseElement](../wiki/types.ui.layout.IBaseElement).[hidden](../wiki/types.ui.layout.IBaseElement#hidden)

___

### icon

 `Optional` **icon**: `string`

An Icon, which will be rendered next to the Label

___

### id

 **id**: `string`

Id of the Element

#### Inherited from

[IBaseElement](../wiki/types.ui.layout.IBaseElement).[id](../wiki/types.ui.layout.IBaseElement#id)

___

### img

 `Optional` **img**: `string`

An Image, which will be rendered next to the Label

___

### onClick

 `Optional` **onClick**: [`ICallback`](../wiki/types.ui.layout#icallback)<`D`\>

Callback which will be called, on clicking the element

#### Inherited from

[IBaseElement](../wiki/types.ui.layout.IBaseElement).[onClick](../wiki/types.ui.layout.IBaseElement#onclick)

___

### onRefresh

 `Optional` **onRefresh**: [`ICallback`](../wiki/types.ui.layout#icallback)<`D`\>

Callback which will be called, on refresing (rerendering) the element

#### Inherited from

[IBaseElement](../wiki/types.ui.layout.IBaseElement).[onRefresh](../wiki/types.ui.layout.IBaseElement#onrefresh)

___

### style

 `Optional` **style**: `string`

Style sheet

#### Inherited from

[IBaseElement](../wiki/types.ui.layout.IBaseElement).[style](../wiki/types.ui.layout.IBaseElement#style)

___

### text

 `Optional` **text**: `string` \| (`item`: `any`) => `string`

Text to render

#### Inherited from

[IBaseElement](../wiki/types.ui.layout.IBaseElement).[text](../wiki/types.ui.layout.IBaseElement#text)

___

### tooltip

 `Optional` **tooltip**: `string`

A Tooltip, which will be renderd on hovering.

#### Inherited from

[IBaseElement](../wiki/types.ui.layout.IBaseElement).[tooltip](../wiki/types.ui.layout.IBaseElement#tooltip)

___

### type

 **type**: ``"radio"``

The Type. This will be overwritten by the elements.

#### Overrides

[IBaseElement](../wiki/types.ui.layout.IBaseElement).[type](../wiki/types.ui.layout.IBaseElement#type)
