# Namespace: runtime

[helpers](../wiki/helpers).runtime

## Variables

### RUNNINGINLINUX

 `Const` **RUNNINGINLINUX**: `boolean`

___

### RUNNINGINNODE

 `Const` **RUNNINGINNODE**: `boolean` = `_runningInNode`

___

### RUNNINGINWINDOWS

 `Const` **RUNNINGINWINDOWS**: `boolean`

## Functions

### callDirect

**callDirect**(`callback`, `...args`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `callback` | (...`args`: `any`[]) => `void` |
| `...args` | `any`[] |

#### Returns

`void`

___

### callImmediate

**callImmediate**(`callback`, `...args`): `any`

Function to call a function something direct async

#### Parameters

| Name | Type |
| :------ | :------ |
| `callback` | (...`args`: `any`[]) => `void` |
| `...args` | `any`[] |

#### Returns

`any`
