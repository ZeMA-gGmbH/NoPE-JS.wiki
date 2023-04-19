# Namespace: runtime

[helpers](../wiki/helpers).runtime

## Table of contents

### Variables

- [RUNNINGINLINUX](../wiki/helpers.runtime#runninginlinux)
- [RUNNINGINNODE](../wiki/helpers.runtime#runninginnode)
- [RUNNINGINWINDOWS](../wiki/helpers.runtime#runninginwindows)

### Functions

- [callDirect](../wiki/helpers.runtime#calldirect)
- [callImmediate](../wiki/helpers.runtime#callimmediate)

## Variables

### RUNNINGINLINUX

• `Const` **RUNNINGINLINUX**: `boolean`

#### Defined in

[lib/helpers/runtimeMethods.ts:53](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/runtimeMethods.ts#L53)

___

### RUNNINGINNODE

• `Const` **RUNNINGINNODE**: `boolean` = `_runningInNode`

#### Defined in

[lib/helpers/runtimeMethods.ts:49](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/runtimeMethods.ts#L49)

___

### RUNNINGINWINDOWS

• `Const` **RUNNINGINWINDOWS**: `boolean`

#### Defined in

[lib/helpers/runtimeMethods.ts:50](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/runtimeMethods.ts#L50)

## Functions

### callDirect

▸ **callDirect**(`callback`, `...args`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `callback` | (...`args`: `any`[]) => `void` |
| `...args` | `any`[] |

#### Returns

`void`

#### Defined in

[lib/helpers/runtimeMethods.ts:45](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/runtimeMethods.ts#L45)

___

### callImmediate

▸ **callImmediate**(`callback`, `...args`): `any`

Function to call a function something direct async

#### Parameters

| Name | Type |
| :------ | :------ |
| `callback` | (...`args`: `any`[]) => `void` |
| `...args` | `any`[] |

#### Returns

`any`

#### Defined in

[lib/helpers/runtimeMethods.ts:19](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/runtimeMethods.ts#L19)
