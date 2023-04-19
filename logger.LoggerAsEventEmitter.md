# Class: LoggerAsEventEmitter

[logger](../wiki/logger).LoggerAsEventEmitter

## Constructors

### constructor

**new LoggerAsEventEmitter**(`_emitter?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `_emitter` | `EventEmitter` |

## Methods

### emit

**emit**(`level`, `name`, `msg`): `void`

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

___

### onDebug

**onDebug**(`callback`): `void`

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

___

### onError

**onError**(`callback`): `void`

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

___

### onInfo

**onInfo**(`callback`): `void`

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

___

### onLog

**onLog**(`callback`): `void`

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

___

### onWarn

**onWarn**(`callback`): `void`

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
