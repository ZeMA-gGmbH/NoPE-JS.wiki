# Interface: IMenu<D\>

[ui](../wiki/types.ui).[layout](../wiki/types.ui.layout).IMenu

An Element containing a Menu wiht Buttons

## Type parameters

| Name | Type |
| :------ | :------ |
| `D` | extends [`IMinProvidedDataSet`](../wiki/types.ui.layout.IMinProvidedDataSet) |

## Hierarchy

- [`IBaseElement`](../wiki/types.ui.layout.IBaseElement)<`D`\>

  ↳ **`IMenu`**

## Table of contents

### Properties

- [count](../wiki/types.ui.layout.IMenu#count)
- [disabled](../wiki/types.ui.layout.IMenu#disabled)
- [hidden](../wiki/types.ui.layout.IMenu#hidden)
- [icon](../wiki/types.ui.layout.IMenu#icon)
- [id](../wiki/types.ui.layout.IMenu#id)
- [items](../wiki/types.ui.layout.IMenu#items)
- [onClick](../wiki/types.ui.layout.IMenu#onclick)
- [onRefresh](../wiki/types.ui.layout.IMenu#onrefresh)
- [style](../wiki/types.ui.layout.IMenu#style)
- [text](../wiki/types.ui.layout.IMenu#text)
- [tooltip](../wiki/types.ui.layout.IMenu#tooltip)
- [type](../wiki/types.ui.layout.IMenu#type)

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

• `Optional` **icon**: ``"icon-folder"`` \| ``"icon-page"`` \| ``"icon-reload"`` \| ``"icon-columns"`` \| ``"icon-search"`` \| ``"icon-add"`` \| ``"icon-delete"`` \| ``"icon-save"`` \| ``"icon-edit"`` \| ``"icon-bullet-black"``

valid Icons next to the Menu

#### Defined in

[lib/types/ui/layout.interface.ts:214](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L214)

___

### id

• **id**: `string`

Id of the Element

#### Inherited from

[IBaseElement](../wiki/types.ui.layout.IBaseElement).[id](../wiki/types.ui.layout.IBaseElement#id)

#### Defined in

[lib/types/ui/layout.interface.ts:80](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L80)

___

### items

• **items**: ([`IMenu`](../wiki/types.ui.layout.IMenu)<`D`\> \| [`IBaseElement`](../wiki/types.ui.layout.IBaseElement)<`D`\>)[]

List of Items, which will be rendered in the Menu

#### Defined in

[lib/types/ui/layout.interface.ts:228](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L228)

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

• **type**: ``"menu"``

The Type. This will be overwritten by the elements.

#### Overrides

[IBaseElement](../wiki/types.ui.layout.IBaseElement).[type](../wiki/types.ui.layout.IBaseElement#type)

#### Defined in

[lib/types/ui/layout.interface.ts:212](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L212)
