# Namespace: singletons

[helpers](../wiki/helpers).singletons

## Table of contents

### Functions

- [getSingleton](../wiki/helpers.singletons#getsingleton)

## Functions

### getSingleton

▸ **getSingleton**<`T`\>(`identifier`, `create`): `Object`

Function to get a singleton. To create the singleton, the parameter *create* is used. This will be called once.
The singleton will be stored as *global* variable and can be accessed by the identifier

**`Author`**

M.Karkowski

**`Export`**

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The Type of the singleton |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `identifier` | `string` | Identifier to access the singleton |
| `create` | () => `T` | The Callback which is used to create the instance. |

#### Returns

`Object`

An object, containing the key **instances**, where you'll find the instance and an helper function **setInstance** to redefine the instance

| Name | Type |
| :------ | :------ |
| `instance` | `T` |
| `setInstance` | (`value`: `T`) => `void` |

#### Defined in

[lib/helpers/singletonMethod.ts:21](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/singletonMethod.ts#L21)
