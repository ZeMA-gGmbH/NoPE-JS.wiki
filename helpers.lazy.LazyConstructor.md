# Class: LazyConstructor<T\>

[helpers](../wiki/helpers).[lazy](../wiki/helpers.lazy).LazyConstructor

Sometimes, the creation of an new Instance is very slow. Therefore this Lazy-Constructor could be used.
Instead of creating a new Instance, it looks for a not used and returns that Instance. By returning
the unused Instance it is marked as used. After the usage the instance could marked as unused again.
If there is no unused Instance available an new Instance is created.

To utilize the Lazy-Constructor a specific create-instance method and a compare function is required.

**`Export`**

**`Template`**

Type of the Instance

## Type parameters

| Name | Description |
| :------ | :------ |
| `T` | Args which are required to Construct an Instance |

## Table of contents

### Constructors

- [constructor](../wiki/helpers.lazy.LazyConstructor#constructor)

### Methods

- [createInstance](../wiki/helpers.lazy.LazyConstructor#createinstance)
- [releaseInstance](../wiki/helpers.lazy.LazyConstructor#releaseinstance)

## Constructors

### constructor

• **new LazyConstructor**<`T`\>(`_ctor`)

Creates an instance of LazyConstructor.

**`Memberof`**

LazyConstructor

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `_ctor` | (...`arggs`: `any`[]) => `T` |

#### Defined in

[lib/helpers/lazyMethods.ts:29](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/lazyMethods.ts#L29)

## Methods

### createInstance

▸ **createInstance**(`...args`): `T`

Creates a new Instance and tries to use an already existing
one if possible.

**`Memberof`**

LazyConstructor

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...args` | `any`[] | An Object containing the args which are required to create an Instance |

#### Returns

`T`

new Object

#### Defined in

[lib/helpers/lazyMethods.ts:39](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/lazyMethods.ts#L39)

___

### releaseInstance

▸ **releaseInstance**(`instance`): `void`

Releases a used Instance. Thereby it could be
used again.

**`Memberof`**

LazyConstructor

#### Parameters

| Name | Type |
| :------ | :------ |
| `instance` | `T` |

#### Returns

`void`

#### Defined in

[lib/helpers/lazyMethods.ts:61](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/lazyMethods.ts#L61)
