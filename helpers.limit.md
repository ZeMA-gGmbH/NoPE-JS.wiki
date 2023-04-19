# Namespace: limit

[helpers](../wiki/helpers).limit

## Table of contents

### Type Aliases

- [TLimitedOptions](../wiki/helpers.limit#tlimitedoptions)

### Functions

- [getLimitedOptions](../wiki/helpers.limit#getlimitedoptions)
- [limitedCalls](../wiki/helpers.limit#limitedcalls)

## Type Aliases

### TLimitedOptions

Ƭ **TLimitedOptions**: `Object`

The options for call

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `activeTasks` | `Set`<`string`\> | An overview with active Tasks. This is relevant for multiple Funtions. |
| `assignControlFunction` | (`args`: `any`[], `functions`: { `continueTask`: () => `void` ; `pauseTask`: () => `void`  }) => `any`[] | Helper to assign the control function, for example on an async function. |
| `awaitingTasks` | `Set`<`string`\> | An overview with active Tasks. This is relevant for multiple Funtions. |
| `callbackBetween?` | () => `Promise`<`void`\> | An additional function, wich can be used between the next function in is called. e.g. sleep. |
| `emitter` | `EventEmitter` | An emitter to use. |
| `functionId` | `string` | The Id to use. If not provided, an specific id is generated |
| `getLock` | (`functionId`: `string`, `newTaskId`: `string`) => `boolean` | Helper function to request a lock. |
| `lastDone` | `number` | - |
| `loggerLevel` | ``false`` \| [`LoggerLevel`](../wiki/logger#loggerlevel) | A logger to use. |
| `mapping` | { `[index: string]`: (...`args`: `any`) => `Promise`<`any`\>;  } | Mapping for the Functions. |
| `maxParallel` | `number` | Number of elements, which could be called in parallel. 0 = sequntial |
| `minDelay` | `number` | - |
| `queue` | [`string`, `string`, `any`[]][] | An queue that should be used. If not provided, a queue is used. |

#### Defined in

[lib/helpers/limit.ts:14](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/limit.ts#L14)

## Functions

### getLimitedOptions

▸ **getLimitedOptions**(`options`): `Partial`<[`TLimitedOptions`](../wiki/helpers.limit#tlimitedoptions)\>

Helper to get the default options in a shared context

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | `Partial`<[`TLimitedOptions`](../wiki/helpers.limit#tlimitedoptions)\> | The options to enhance the defaults. |

#### Returns

`Partial`<[`TLimitedOptions`](../wiki/helpers.limit#tlimitedoptions)\>

The options.

#### Defined in

[lib/helpers/limit.ts:86](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/limit.ts#L86)

___

### limitedCalls

▸ **limitedCalls**<`T`\>(`func`, `options`): (...`args`: `any`[]) => `Promise`<`T`\>

Function to limit the calls based on the settings.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | (...`args`: `any`[]) => `Promise`<`T`\> | The function to use. This should be an async function. |
| `options` | `Partial`<[`TLimitedOptions`](../wiki/helpers.limit#tlimitedoptions)\> | The Options. |

#### Returns

`fn`

▸ (`...args`): `Promise`<`T`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | `any`[] |

##### Returns

`Promise`<`T`\>

#### Defined in

[lib/helpers/limit.ts:108](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/limit.ts#L108)
