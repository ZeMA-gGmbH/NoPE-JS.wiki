# Interface: IBaseElement<D\>

[ui](../wiki/types.ui).[layout](../wiki/types.ui.layout).IBaseElement

Base data of an W2UI-Element

**`Export`**

IBaseElement

## Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `D` | extends [`IMinProvidedDataSet`](../wiki/types.ui.layout.IMinProvidedDataSet) | The desired data, which will be used during callbacks. |

## Hierarchy

- **`IBaseElement`**

  ↳ [`IButton`](../wiki/types.ui.layout.IButton)

  ↳ [`ICheckbox`](../wiki/types.ui.layout.ICheckbox)

  ↳ [`IRadioButton`](../wiki/types.ui.layout.IRadioButton)

  ↳ [`IMenu`](../wiki/types.ui.layout.IMenu)

  ↳ [`IMenuCheckbox`](../wiki/types.ui.layout.IMenuCheckbox)

  ↳ [`ICustomDropDown`](../wiki/types.ui.layout.ICustomDropDown)

  ↳ [`ICustomHTML`](../wiki/types.ui.layout.ICustomHTML)

  ↳ [`IColor`](../wiki/types.ui.layout.IColor)

  ↳ [`ITextColor`](../wiki/types.ui.layout.ITextColor)

## Properties

### count

 `Optional` **count**: `number`

Badge to be rendered as counter (number)

___

### disabled

 `Optional` **disabled**: `boolean`

Flag to disable the Element

___

### hidden

 `Optional` **hidden**: `boolean`

Flag to hide the element.

___

### id

 **id**: `string`

Id of the Element

___

### onClick

 `Optional` **onClick**: [`ICallback`](../wiki/types.ui.layout#icallback)<`D`\>

Callback which will be called, on clicking the element

___

### onRefresh

 `Optional` **onRefresh**: [`ICallback`](../wiki/types.ui.layout#icallback)<`D`\>

Callback which will be called, on refresing (rerendering) the element

___

### style

 `Optional` **style**: `string`

Style sheet

___

### text

 `Optional` **text**: `string` \| (`item`: `any`) => `string`

Text to render

___

### tooltip

 `Optional` **tooltip**: `string`

A Tooltip, which will be renderd on hovering.

___

### type

 `Optional` **type**: `string`

The Type. This will be overwritten by the elements.
