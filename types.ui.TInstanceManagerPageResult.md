# Interface: TInstanceManagerPageResult<T\>

[types](../wiki/types).[ui](../wiki/types.ui).TInstanceManagerPageResult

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

  ↳ **`TInstanceManagerPageResult`**

## Table of contents

### Properties

- [onDestroy](../wiki/types.ui.TInstanceManagerPageResult#ondestroy)
- [onHide](../wiki/types.ui.TInstanceManagerPageResult#onhide)
- [onShow](../wiki/types.ui.TInstanceManagerPageResult#onshow)

### Methods

- [getData](../wiki/types.ui.TInstanceManagerPageResult#getdata)
- [isValid](../wiki/types.ui.TInstanceManagerPageResult#isvalid)

## Properties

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

[lib/types/ui/render.callbacks.ts:63](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/render.callbacks.ts#L63)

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

[lib/types/ui/render.callbacks.ts:73](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/render.callbacks.ts#L73)
