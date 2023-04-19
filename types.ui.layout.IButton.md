# Interface: IButton<D\>

[ui](../wiki/types.ui).[layout](../wiki/types.ui.layout).IButton

A Classical Button

## Type parameters

| Name | Type |
| :------ | :------ |
| `D` | extends [`IMinProvidedDataSet`](../wiki/types.ui.layout.IMinProvidedDataSet) |

## Hierarchy

- [`IBaseElement`](../wiki/types.ui.layout.IBaseElement)<`D`\>

  ↳ **`IButton`**

## Table of contents

### Properties

- [count](../wiki/types.ui.layout.IButton#count)
- [disabled](../wiki/types.ui.layout.IButton#disabled)
- [hidden](../wiki/types.ui.layout.IButton#hidden)
- [icon](../wiki/types.ui.layout.IButton#icon)
- [id](../wiki/types.ui.layout.IButton#id)
- [img](../wiki/types.ui.layout.IButton#img)
- [onClick](../wiki/types.ui.layout.IButton#onclick)
- [onRefresh](../wiki/types.ui.layout.IButton#onrefresh)
- [style](../wiki/types.ui.layout.IButton#style)
- [text](../wiki/types.ui.layout.IButton#text)
- [tooltip](../wiki/types.ui.layout.IButton#tooltip)
- [type](../wiki/types.ui.layout.IButton#type)

## Properties

### count

• `Optional` **count**: `number`

Badge to be rendered as counter (number)

#### Inherited from

[IBaseElement](../wiki/types.ui.layout.IBaseElement).[count](../wiki/types.ui.layout.IBaseElement#count)

#### Defined in

[lib/types/ui/layout.interface.ts:104](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L104)

___

### disabled

• `Optional` **disabled**: `boolean`

Flag to disable the Element

#### Inherited from

[IBaseElement](../wiki/types.ui.layout.IBaseElement).[disabled](../wiki/types.ui.layout.IBaseElement#disabled)

#### Defined in

[lib/types/ui/layout.interface.ts:86](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L86)

___

### hidden

• `Optional` **hidden**: `boolean`

Flag to hide the element.

#### Inherited from

[IBaseElement](../wiki/types.ui.layout.IBaseElement).[hidden](../wiki/types.ui.layout.IBaseElement#hidden)

#### Defined in

[lib/types/ui/layout.interface.ts:92](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L92)

___

### icon

• `Optional` **icon**: `string`

An Icon, which will be rendered next to the Label of the button

#### Defined in

[lib/types/ui/layout.interface.ts:132](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L132)

___

### id

• **id**: `string`

Id of the Element

#### Inherited from

[IBaseElement](../wiki/types.ui.layout.IBaseElement).[id](../wiki/types.ui.layout.IBaseElement#id)

#### Defined in

[lib/types/ui/layout.interface.ts:80](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L80)

___

### img

• `Optional` **img**: `string`

An Image, which will be rendered next to the Label

#### Defined in

[lib/types/ui/layout.interface.ts:134](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L134)

___

### onClick

• `Optional` **onClick**: [`ICallback`](../wiki/types.ui.layout#icallback)<`D`\>

Callback which will be called, on clicking the element

#### Inherited from

[IBaseElement](../wiki/types.ui.layout.IBaseElement).[onClick](../wiki/types.ui.layout.IBaseElement#onclick)

#### Defined in

[lib/types/ui/layout.interface.ts:120](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L120)

___

### onRefresh

• `Optional` **onRefresh**: [`ICallback`](../wiki/types.ui.layout#icallback)<`D`\>

Callback which will be called, on refresing (rerendering) the element

#### Inherited from

[IBaseElement](../wiki/types.ui.layout.IBaseElement).[onRefresh](../wiki/types.ui.layout.IBaseElement#onrefresh)

#### Defined in

[lib/types/ui/layout.interface.ts:124](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L124)

___

### style

• `Optional` **style**: `string`

Style sheet

#### Inherited from

[IBaseElement](../wiki/types.ui.layout.IBaseElement).[style](../wiki/types.ui.layout.IBaseElement#style)

#### Defined in

[lib/types/ui/layout.interface.ts:100](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L100)

___

### text

• `Optional` **text**: `string` \| (`item`: `any`) => `string`

Text to render

#### Inherited from

[IBaseElement](../wiki/types.ui.layout.IBaseElement).[text](../wiki/types.ui.layout.IBaseElement#text)

#### Defined in

[lib/types/ui/layout.interface.ts:96](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L96)

___

### tooltip

• `Optional` **tooltip**: `string`

A Tooltip, which will be renderd on hovering.

#### Inherited from

[IBaseElement](../wiki/types.ui.layout.IBaseElement).[tooltip](../wiki/types.ui.layout.IBaseElement#tooltip)

#### Defined in

[lib/types/ui/layout.interface.ts:116](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L116)

___

### type

• **type**: ``"button"``

The Type. This will be overwritten by the elements.

#### Overrides

[IBaseElement](../wiki/types.ui.layout.IBaseElement).[type](../wiki/types.ui.layout.IBaseElement#type)

#### Defined in

[lib/types/ui/layout.interface.ts:130](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L130)
