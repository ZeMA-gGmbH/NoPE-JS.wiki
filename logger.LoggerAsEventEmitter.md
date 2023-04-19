# Class: LoggerAsEventEmitter

[logger](../wiki/logger).LoggerAsEventEmitter

## Table of contents

### Constructors

- [constructor](../wiki/logger.LoggerAsEventEmitter#constructor)

### Methods

- [emit](../wiki/logger.LoggerAsEventEmitter#emit)
- [onDebug](../wiki/logger.LoggerAsEventEmitter#ondebug)
- [onError](../wiki/logger.LoggerAsEventEmitter#onerror)
- [onInfo](../wiki/logger.LoggerAsEventEmitter#oninfo)
- [onLog](../wiki/logger.LoggerAsEventEmitter#onlog)
- [onWarn](../wiki/logger.LoggerAsEventEmitter#onwarn)

## Constructors

### constructor

• **new LoggerAsEventEmitter**(`_emitter?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `_emitter` | `EventEmitter` |

#### Defined in

[lib/logger/eventLogging.ts:22](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/eventLogging.ts#L22)

## Methods

### emit

▸ **emit**(`level`, `name`, `msg`): `void`

Emits a logging message.

**`Author`**

M.Karkowski

**`Memberof`**

LoggerAsEventEmitter

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `level` | [`LoggerLevel`](../wiki/logger#loggerlevel) | The logging level |
| `name` | `string` | Name of the Logger. |
| `msg` | `string` | Message |

#### Returns

`void`

#### Defined in

[lib/logger/eventLogging.ts:90](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/eventLogging.ts#L90)

___

### onDebug

▸ **onDebug**(`callback`): `void`

Register a Callback for debug messages

**`Author`**

M.Karkowski

**`Memberof`**

LoggerAsEventEmitter

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callback` | [`TCallback`](../wiki/logger#tcallback) | The callback to use |

#### Returns

`void`

#### Defined in

[lib/logger/eventLogging.ts:44](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/eventLogging.ts#L44)

___

### onError

▸ **onError**(`callback`): `void`

Register a Callback for error messages

**`Author`**

M.Karkowski

**`Memberof`**

LoggerAsEventEmitter

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callback` | [`TCallback`](../wiki/logger#tcallback) | The callback to use |

#### Returns

`void`

#### Defined in

[lib/logger/eventLogging.ts:77](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/eventLogging.ts#L77)

___

### onInfo

▸ **onInfo**(`callback`): `void`

Register a Callback for info messages

**`Author`**

M.Karkowski

**`Memberof`**

LoggerAsEventEmitter

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callback` | [`TCallback`](../wiki/logger#tcallback) | The callback to use |

#### Returns

`void`

#### Defined in

[lib/logger/eventLogging.ts:55](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/eventLogging.ts#L55)

___

### onLog

▸ **onLog**(`callback`): `void`

Register a Callback for All Log Messages

**`Author`**

M.Karkowski

**`Memberof`**

LoggerAsEventEmitter

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callback` | [`TCallbackWithLevel`](../wiki/logger#tcallbackwithlevel) | The callback to use. |

#### Returns

`void`

#### Defined in

[lib/logger/eventLogging.ts:33](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/eventLogging.ts#L33)

___

### onWarn

▸ **onWarn**(`callback`): `void`

Register a Callback for warn messages

**`Author`**

M.Karkowski

**`Memberof`**

LoggerAsEventEmitter

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callback` | [`TCallback`](../wiki/logger#tcallback) | The callback to use |

#### Returns

`void`

#### Defined in

[lib/logger/eventLogging.ts:66](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/eventLogging.ts#L66)
