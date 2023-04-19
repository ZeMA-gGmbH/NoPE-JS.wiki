# Namespace: functions

[helpers](../wiki/helpers).functions

## Table of contents

### Functions

- [\_extractArgumentsPartFromFunction](../wiki/helpers.functions#_extractargumentspartfromfunction)
- [countAllArguments](../wiki/helpers.functions#countallarguments)
- [countArguments](../wiki/helpers.functions#countarguments)
- [fillOptionalArguments](../wiki/helpers.functions#filloptionalarguments)

## Functions

### \_extractArgumentsPartFromFunction

▸ **_extractArgumentsPartFromFunction**(`func`): `string`

Helper to extrat the code of the function:

**`Example`**

```javascript
function func(betterMakeSure, itWorksWith, longVariables = 'too') {}

const r = extractArgumentsPartFromFunction(func);

// => r  = (betterMakeSure,itWorksWith,longVariables='too')

```

#### Parameters

| Name | Type |
| :------ | :------ |
| `func` | `any` |

#### Returns

`string`

#### Defined in

[lib/helpers/functionMethods.ts:19](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/functionMethods.ts#L19)

___

### countAllArguments

▸ **countAllArguments**(`func`): `number`

Helper to count all arguments of an function (including the optional ones.)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | `any` | The function, where we want to count the parameters |

#### Returns

`number`

#### Defined in

[lib/helpers/functionMethods.ts:45](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/functionMethods.ts#L45)

___

### countArguments

▸ **countArguments**(`func`): `Object`

Helper to count the arguments.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | `any` | The function ot be analysed |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `optional` | `number` |
| `static` | `number` |
| `total` | `number` |

#### Defined in

[lib/helpers/functionMethods.ts:74](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/functionMethods.ts#L74)

___

### fillOptionalArguments

▸ **fillOptionalArguments**(`func`, `providedArg`, `argsToFill`, `fromEnd?`): `any`[]

Helper to fill provided arguments for the function.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `func` | `any` | `undefined` | The function ot be analysed |
| `providedArg` | `any`[] | `undefined` | The allready provided args |
| `argsToFill` | `any`[] | `undefined` | The Arguments to fill |
| `fromEnd` | `boolean` | `true` | A Flag to toggle, whether the arguments should be filled from the end or the beginning. |

#### Returns

`any`[]

#### Defined in

[lib/helpers/functionMethods.ts:94](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/functionMethods.ts#L94)
