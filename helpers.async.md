# Namespace: async

[helpers](../wiki/helpers).async

## Table of contents

### Functions

- [isAsyncFunction](../wiki/helpers.async#isasyncfunction)
- [sleep](../wiki/helpers.async#sleep)
- [waitFor](../wiki/helpers.async#waitfor)

## Functions

### isAsyncFunction

▸ **isAsyncFunction**(`func`): `boolean`

Tests if a Function is async or not.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | (...`args`: `any`[]) => `any` | The function to test. |

#### Returns

`boolean`

The test result.

#### Defined in

[lib/helpers/async.ts:22](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/async.ts#L22)

___

### sleep

▸ **sleep**(`delay`): `Promise`<`void`\>

Delays some execution. Sleeps the amount of time in **ms**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `delay` | `number` | [ms] |

#### Returns

`Promise`<`void`\>

void

#### Defined in

[lib/helpers/async.ts:11](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/async.ts#L11)

___

### waitFor

▸ **waitFor**(`testCallback`, `options?`): `Promise`<`void`\>

Function which will halt the Process until the Testcallback deliveres "true"

**`Export`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `testCallback` | () => `boolean` \| `Promise`<`boolean`\> | Function which is used to periodically test the State |
| `options?` | `Object` | Options to enhance the behavior. Look at the details |
| `options.additionalDelay?` | `number` | A Delay which is added after the Test is fullfilled, before the Promise is done. |
| `options.delay?` | `number` | Delay to wait, after an unsucessfull test. |
| `options.initialWait?` | `number` | Inital delay, before the test is started. |
| `options.maxRetries?` | `number` | Max amount of retries before an execption is raised |
| `options.maxTimeout?` | `number` | Timeout afterwhich the Test will fail. |
| `options.testFirst?` | `boolean` | Flag to enable testing the call the callback directly before proceeding or just ensure the inital waiting time |

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/helpers/async.ts:34](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/async.ts#L34)
