# Class: NopePromise<T, E\>

[promises](../wiki/promises).NopePromise

A Custom Implementation of Nope-Promise.
They are cancelable.

**`Export`**

**`Implements`**

## Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | `T` | Type of the Default Promise |
| `E` | `any` | Type of the Cancelation Data. |

## Hierarchy

- `Promise`<`T`\>

  ↳ **`NopePromise`**

## Implements

- [`INopePromise`](../wiki/promises.INopePromise)<`T`\>

## Table of contents

### Constructors

- [constructor](../wiki/promises.NopePromise#constructor)

### Properties

- [[toStringTag]](../wiki/promises.NopePromise#%5Btostringtag%5D)
- [taskId](../wiki/promises.NopePromise#taskid)
- [[species]](../wiki/promises.NopePromise#%5Bspecies%5D)

### Methods

- [cancel](../wiki/promises.NopePromise#cancel)
- [catch](../wiki/promises.NopePromise#catch)
- [finally](../wiki/promises.NopePromise#finally)
- [then](../wiki/promises.NopePromise#then)
- [all](../wiki/promises.NopePromise#all)
- [allSettled](../wiki/promises.NopePromise#allsettled)
- [any](../wiki/promises.NopePromise#any)
- [race](../wiki/promises.NopePromise#race)
- [reject](../wiki/promises.NopePromise#reject)
- [resolve](../wiki/promises.NopePromise#resolve)

## Constructors

### constructor

• **new NopePromise**<`T`, `E`\>(`executor`, `cancel?`, `taskId?`)

Creates an instance of NopePromise.

**`Memberof`**

NopePromise

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `E` | `any` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `executor` | (`resolve`: (`value?`: `T` \| `PromiseLike`<`T`\>) => `void`, `reject`: (`reason?`: `any`) => `void`) => `void` |
| `cancel?` | (`reason`: `E`) => `void` |
| `taskId?` | `string` |

#### Overrides

Promise&lt;T\&gt;.constructor

#### Defined in

[lib/promise/nopePromise.ts:51](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/promise/nopePromise.ts#L51)

## Properties

### [toStringTag]

• `Readonly` **[toStringTag]**: `string`

#### Implementation of

[INopePromise](../wiki/promises.INopePromise).[[toStringTag]](../wiki/promises.INopePromise#%5Btostringtag%5D)

#### Inherited from

Promise.[toStringTag]

#### Defined in

node_modules/typescript/lib/lib.es2015.symbol.wellknown.d.ts:174

___

### taskId

• **taskId**: `string`

Attribute holding the Task-ID assinged by a dispatcher.

**`Memberof`**

NopePromise

#### Implementation of

[INopePromise](../wiki/promises.INopePromise).[taskId](../wiki/promises.INopePromise#taskid)

#### Defined in

[lib/promise/nopePromise.ts:42](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/promise/nopePromise.ts#L42)

___

### [species]

▪ `Static` `Readonly` **[species]**: `PromiseConstructor`

#### Inherited from

Promise.[species]

#### Defined in

node_modules/typescript/lib/lib.es2015.symbol.wellknown.d.ts:178

## Methods

### cancel

▸ **cancel**(`reason`): `void`

Function used to cancel the Element.

**`Memberof`**

NopePromise

#### Parameters

| Name | Type |
| :------ | :------ |
| `reason` | `E` |

#### Returns

`void`

#### Implementation of

[INopePromise](../wiki/promises.INopePromise).[cancel](../wiki/promises.INopePromise#cancel)

#### Defined in

[lib/promise/nopePromise.ts:32](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/promise/nopePromise.ts#L32)

___

### catch

▸ **catch**<`TResult`\>(`onrejected?`): `Promise`<`T` \| `TResult`\>

Attaches a callback for only the rejection of the Promise.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TResult` | `never` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `onrejected?` | (`reason`: `any`) => `TResult` \| `PromiseLike`<`TResult`\> | The callback to execute when the Promise is rejected. |

#### Returns

`Promise`<`T` \| `TResult`\>

A Promise for the completion of the callback.

#### Implementation of

[INopePromise](../wiki/promises.INopePromise).[catch](../wiki/promises.INopePromise#catch)

#### Inherited from

Promise.catch

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1540

___

### finally

▸ **finally**(`onfinally?`): `Promise`<`T`\>

Attaches a callback that is invoked when the Promise is settled (fulfilled or rejected). The
resolved value cannot be modified from the callback.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `onfinally?` | () => `void` | The callback to execute when the Promise is settled (fulfilled or rejected). |

#### Returns

`Promise`<`T`\>

A Promise for the completion of the callback.

#### Implementation of

[INopePromise](../wiki/promises.INopePromise).[finally](../wiki/promises.INopePromise#finally)

#### Inherited from

Promise.finally

#### Defined in

node_modules/typescript/lib/lib.es2018.promise.d.ts:31

___

### then

▸ **then**<`TResult1`, `TResult2`\>(`onfulfilled?`, `onrejected?`): `Promise`<`TResult1` \| `TResult2`\>

Attaches callbacks for the resolution and/or rejection of the Promise.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TResult1` | `T` |
| `TResult2` | `never` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `onfulfilled?` | (`value`: `T`) => `TResult1` \| `PromiseLike`<`TResult1`\> | The callback to execute when the Promise is resolved. |
| `onrejected?` | (`reason`: `any`) => `TResult2` \| `PromiseLike`<`TResult2`\> | The callback to execute when the Promise is rejected. |

#### Returns

`Promise`<`TResult1` \| `TResult2`\>

A Promise for the completion of which ever callback is executed.

#### Implementation of

[INopePromise](../wiki/promises.INopePromise).[then](../wiki/promises.INopePromise#then)

#### Inherited from

Promise.then

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1533

___

### all

▸ `Static` **all**<`T`\>(`values`): `Promise`<`Awaited`<`T`\>[]\>

Creates a Promise that is resolved with an array of results when all of the provided Promises
resolve, or rejected when any Promise is rejected.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | `Iterable`<`T` \| `PromiseLike`<`T`\>\> | An iterable of Promises. |

#### Returns

`Promise`<`Awaited`<`T`\>[]\>

A new Promise.

#### Inherited from

Promise.all

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:227

▸ `Static` **all**<`T`\>(`values`): `Promise`<{ -readonly [P in string \| number \| symbol]: Awaited<T[P]\> }\>

Creates a Promise that is resolved with an array of results when all of the provided Promises
resolve, or rejected when any Promise is rejected.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [] \| readonly `unknown`[] |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | `T` | An array of Promises. |

#### Returns

`Promise`<{ -readonly [P in string \| number \| symbol]: Awaited<T[P]\> }\>

A new Promise.

#### Inherited from

Promise.all

#### Defined in

node_modules/typescript/lib/lib.es2015.promise.d.ts:41

___

### allSettled

▸ `Static` **allSettled**<`T`\>(`values`): `Promise`<{ -readonly [P in string \| number \| symbol]: PromiseSettledResult<Awaited<T[P]\>\> }\>

Creates a Promise that is resolved with an array of results when all
of the provided Promises resolve or reject.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [] \| readonly `unknown`[] |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | `T` | An array of Promises. |

#### Returns

`Promise`<{ -readonly [P in string \| number \| symbol]: PromiseSettledResult<Awaited<T[P]\>\> }\>

A new Promise.

#### Inherited from

Promise.allSettled

#### Defined in

node_modules/typescript/lib/lib.es2020.promise.d.ts:40

▸ `Static` **allSettled**<`T`\>(`values`): `Promise`<`PromiseSettledResult`<`Awaited`<`T`\>\>[]\>

Creates a Promise that is resolved with an array of results when all
of the provided Promises resolve or reject.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | `Iterable`<`T` \| `PromiseLike`<`T`\>\> | An array of Promises. |

#### Returns

`Promise`<`PromiseSettledResult`<`Awaited`<`T`\>\>[]\>

A new Promise.

#### Inherited from

Promise.allSettled

#### Defined in

node_modules/typescript/lib/lib.es2020.promise.d.ts:48

___

### any

▸ `Static` **any**<`T`\>(`values`): `Promise`<`Awaited`<`T`[`number`]\>\>

The any function returns a promise that is fulfilled by the first given promise to be fulfilled, or rejected with an AggregateError containing an array of rejection reasons if all of the given promises are rejected. It resolves all elements of the passed iterable to promises as it runs this algorithm.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [] \| readonly `unknown`[] |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | `T` | An array or iterable of Promises. |

#### Returns

`Promise`<`Awaited`<`T`[`number`]\>\>

A new Promise.

#### Inherited from

Promise.any

#### Defined in

node_modules/typescript/lib/lib.es2021.promise.d.ts:42

▸ `Static` **any**<`T`\>(`values`): `Promise`<`Awaited`<`T`\>\>

The any function returns a promise that is fulfilled by the first given promise to be fulfilled, or rejected with an AggregateError containing an array of rejection reasons if all of the given promises are rejected. It resolves all elements of the passed iterable to promises as it runs this algorithm.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | `Iterable`<`T` \| `PromiseLike`<`T`\>\> | An array or iterable of Promises. |

#### Returns

`Promise`<`Awaited`<`T`\>\>

A new Promise.

#### Inherited from

Promise.any

#### Defined in

node_modules/typescript/lib/lib.es2021.promise.d.ts:49

___

### race

▸ `Static` **race**<`T`\>(`values`): `Promise`<`Awaited`<`T`\>\>

Creates a Promise that is resolved or rejected when any of the provided Promises are resolved
or rejected.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | `Iterable`<`T` \| `PromiseLike`<`T`\>\> | An iterable of Promises. |

#### Returns

`Promise`<`Awaited`<`T`\>\>

A new Promise.

#### Inherited from

Promise.race

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:235

▸ `Static` **race**<`T`\>(`values`): `Promise`<`Awaited`<`T`[`number`]\>\>

Creates a Promise that is resolved or rejected when any of the provided Promises are resolved
or rejected.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [] \| readonly `unknown`[] |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | `T` | An array of Promises. |

#### Returns

`Promise`<`Awaited`<`T`[`number`]\>\>

A new Promise.

#### Inherited from

Promise.race

#### Defined in

node_modules/typescript/lib/lib.es2015.promise.d.ts:52

___

### reject

▸ `Static` **reject**<`T`\>(`reason?`): `Promise`<`T`\>

Creates a new rejected promise for the provided reason.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `never` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `reason?` | `any` | The reason the promise was rejected. |

#### Returns

`Promise`<`T`\>

A new rejected Promise.

#### Inherited from

Promise.reject

#### Defined in

node_modules/typescript/lib/lib.es2015.promise.d.ts:62

___

### resolve

▸ `Static` **resolve**(): `Promise`<`void`\>

Creates a new resolved promise.

#### Returns

`Promise`<`void`\>

A resolved promise.

#### Inherited from

Promise.resolve

#### Defined in

node_modules/typescript/lib/lib.es2015.promise.d.ts:68

▸ `Static` **resolve**<`T`\>(`value`): `Promise`<`Awaited`<`T`\>\>

Creates a new resolved promise for the provided value.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `T` | A promise. |

#### Returns

`Promise`<`Awaited`<`T`\>\>

A promise whose internal state matches the provided promise.

#### Inherited from

Promise.resolve

#### Defined in

node_modules/typescript/lib/lib.es2015.promise.d.ts:74

▸ `Static` **resolve**<`T`\>(`value`): `Promise`<`Awaited`<`T`\>\>

Creates a new resolved promise for the provided value.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `T` \| `PromiseLike`<`T`\> | A promise. |

#### Returns

`Promise`<`Awaited`<`T`\>\>

A promise whose internal state matches the provided promise.

#### Inherited from

Promise.resolve

#### Defined in

node_modules/typescript/lib/lib.es2015.promise.d.ts:80
