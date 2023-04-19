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

## Table of contents

### Properties

- [count](../wiki/types.ui.layout.IBaseElement#count)
- [disabled](../wiki/types.ui.layout.IBaseElement#disabled)
- [hidden](../wiki/types.ui.layout.IBaseElement#hidden)
- [id](../wiki/types.ui.layout.IBaseElement#id)
- [onClick](../wiki/types.ui.layout.IBaseElement#onclick)
- [onRefresh](../wiki/types.ui.layout.IBaseElement#onrefresh)
- [style](../wiki/types.ui.layout.IBaseElement#style)
- [text](../wiki/types.ui.layout.IBaseElement#text)
- [tooltip](../wiki/types.ui.layout.IBaseElement#tooltip)
- [type](../wiki/types.ui.layout.IBaseElement#type)

## Properties

### count

• `Optional` **count**: `number`

Badge to be rendered as counter (number)

#### Defined in

[lib/types/ui/layout.interface.ts:104](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L104)

___

### disabled

• `Optional` **disabled**: `boolean`

Flag to disable the Element

#### Defined in

[lib/types/ui/layout.interface.ts:86](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L86)

___

### hidden

• `Optional` **hidden**: `boolean`

Flag to hide the element.

#### Defined in

[lib/types/ui/layout.interface.ts:92](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L92)

___

### id

• **id**: `string`

Id of the Element

#### Defined in

[lib/types/ui/layout.interface.ts:80](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L80)

___

### onClick

• `Optional` **onClick**: [`ICallback`](../wiki/types.ui.layout#icallback)<`D`\>

Callback which will be called, on clicking the element

#### Defined in

[lib/types/ui/layout.interface.ts:120](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L120)

___

### onRefresh

• `Optional` **onRefresh**: [`ICallback`](../wiki/types.ui.layout#icallback)<`D`\>

Callback which will be called, on refresing (rerendering) the element

#### Defined in

[lib/types/ui/layout.interface.ts:124](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L124)

___

### style

• `Optional` **style**: `string`

Style sheet

#### Defined in

[lib/types/ui/layout.interface.ts:100](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L100)

___

### text

• `Optional` **text**: `string` \| (`item`: `any`) => `string`

Text to render

#### Defined in

[lib/types/ui/layout.interface.ts:96](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L96)

___

### tooltip

• `Optional` **tooltip**: `string`

A Tooltip, which will be renderd on hovering.

#### Defined in

[lib/types/ui/layout.interface.ts:116](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L116)

___

### type

• `Optional` **type**: `string`

The Type. This will be overwritten by the elements.

#### Defined in

[lib/types/ui/layout.interface.ts:110](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L110)
