# Interface: ICustomHTML<D\>

[ui](../wiki/types.ui).[layout](../wiki/types.ui.layout).ICustomHTML

A customizable HTML element in the Menu

## Type parameters

| Name | Type |
| :------ | :------ |
| `D` | extends [`IMinProvidedDataSet`](../wiki/types.ui.layout.IMinProvidedDataSet) |

## Hierarchy

- [`IBaseElement`](../wiki/types.ui.layout.IBaseElement)<`D`\>

  ↳ **`ICustomHTML`**

## Properties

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

### hidden

 `Optional` **hidden**: `boolean`

Flag to hide the element.

#### Inherited from

[IBaseElement](../wiki/types.ui.layout.IBaseElement).[hidden](../wiki/types.ui.layout.IBaseElement#hidden)

___

### html

 **html**: `string` \| (`value`: `any`) => `string`

A text (containing the HTML Code), or a function, which will
return the HTML code.

___

### id

 **id**: `string`

Id of the Element

#### Inherited from

[IBaseElement](../wiki/types.ui.layout.IBaseElement).[id](../wiki/types.ui.layout.IBaseElement#id)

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

 **type**: ``"html"``

The Type. This will be overwritten by the elements.

#### Overrides

[IBaseElement](../wiki/types.ui.layout.IBaseElement).[type](../wiki/types.ui.layout.IBaseElement#type)
