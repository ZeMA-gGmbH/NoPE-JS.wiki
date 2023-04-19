# Interface: IServiceEditPage<T\>

[ui](../wiki/types.ui).[editor](../wiki/types.ui.editor).IServiceEditPage

Type which is used to render an custom html code.
Must return a function, which will be called if
the panel is destroyed.

Result, that must be provided by the Render Function.

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `any` |

## Hierarchy

- [`TRenderFunctionResult`](../wiki/types.ui.layout#trenderfunctionresult)

  ↳ **`IServiceEditPage`**

## Table of contents

### Properties

- [getDescriptionText](../wiki/types.ui.editor.IServiceEditPage#getdescriptiontext)
- [onDestroy](../wiki/types.ui.editor.IServiceEditPage#ondestroy)
- [onHide](../wiki/types.ui.editor.IServiceEditPage#onhide)
- [onShow](../wiki/types.ui.editor.IServiceEditPage#onshow)
- [type](../wiki/types.ui.editor.IServiceEditPage#type)

### Methods

- [getData](../wiki/types.ui.editor.IServiceEditPage#getdata)
- [isValid](../wiki/types.ui.editor.IServiceEditPage#isvalid)

## Properties

### getDescriptionText

• `Optional` **getDescriptionText**: () => `Promise`<`string`\>

#### Type declaration

▸ (): `Promise`<`string`\>

Function used to Descripe the configured Settings in a short sentence.

##### Returns

`Promise`<`string`\>

#### Defined in

[lib/types/ui/editor/IServiceEditPage.ts:58](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/IServiceEditPage.ts#L58)

___

### onDestroy

• `Optional` **onDestroy**: () => `Promise`<`boolean`\>

#### Type declaration

▸ (): `Promise`<`boolean`\>

Callback, which is called on destroyed

##### Returns

`Promise`<`boolean`\>

#### Inherited from

TRenderFunctionResult.onDestroy

#### Defined in

[lib/types/ui/layout.interface.ts:943](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L943)

___

### onHide

• `Optional` **onHide**: () => `Promise`<`boolean`\>

#### Type declaration

▸ (): `Promise`<`boolean`\>

Callback, which is called, if the panel is hide

##### Returns

`Promise`<`boolean`\>

#### Inherited from

TRenderFunctionResult.onHide

#### Defined in

[lib/types/ui/layout.interface.ts:947](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L947)

___

### onShow

• `Optional` **onShow**: () => `Promise`<`void`\>

#### Type declaration

▸ (): `Promise`<`void`\>

Callback, which is calle, if the Element is rendered.

##### Returns

`Promise`<`void`\>

#### Inherited from

TRenderFunctionResult.onShow

#### Defined in

[lib/types/ui/layout.interface.ts:951](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L951)

___

### type

• **type**: ``"node"`` \| ``"edge"``

Element showing the type of the edit panel.

#### Defined in

[lib/types/ui/editor/IServiceEditPage.ts:63](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/IServiceEditPage.ts#L63)

## Methods

### getData

▸ **getData**(): `Promise`<`T`\>

Function, which must return the current service-data.

**`Author`**

M.Karkowski

**`Memberof`**

IEditPage

#### Returns

`Promise`<`T`\>

#### Defined in

[lib/types/ui/editor/IServiceEditPage.ts:43](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/IServiceEditPage.ts#L43)

___

### isValid

▸ **isValid**(): `Promise`<`boolean`\>

Function which must return true, if the Entered-
Data is valid. Otherwise the Update will be refused

**`Author`**

M.Karkowski

**`Memberof`**

IEditPage

#### Returns

`Promise`<`boolean`\>

#### Defined in

[lib/types/ui/editor/IServiceEditPage.ts:53](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/editor/IServiceEditPage.ts#L53)
