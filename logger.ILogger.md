# Interface: ILogger

[logger](../wiki/logger).ILogger

## Table of contents

### Properties

- [DEBUG](../wiki/logger.ILogger#debug)
- [ERROR](../wiki/logger.ILogger#error)
- [INFO](../wiki/logger.ILogger#info)
- [OFF](../wiki/logger.ILogger#off)
- [TIME](../wiki/logger.ILogger#time)
- [TRACE](../wiki/logger.ILogger#trace)
- [WARN](../wiki/logger.ILogger#warn)

### Methods

- [debug](../wiki/logger.ILogger#debug-1)
- [enabledFor](../wiki/logger.ILogger#enabledfor)
- [error](../wiki/logger.ILogger#error-1)
- [getLevel](../wiki/logger.ILogger#getlevel)
- [info](../wiki/logger.ILogger#info-1)
- [log](../wiki/logger.ILogger#log)
- [setLevel](../wiki/logger.ILogger#setlevel)
- [time](../wiki/logger.ILogger#time-1)
- [timeEnd](../wiki/logger.ILogger#timeend)
- [trace](../wiki/logger.ILogger#trace-1)
- [warn](../wiki/logger.ILogger#warn-1)

## Properties

### DEBUG

• **DEBUG**: `ILogLevel`

#### Defined in

node_modules/js-logger/src/logger.d.ts:3

___

### ERROR

• **ERROR**: `ILogLevel`

#### Defined in

node_modules/js-logger/src/logger.d.ts:7

___

### INFO

• **INFO**: `ILogLevel`

#### Defined in

node_modules/js-logger/src/logger.d.ts:4

___

### OFF

• **OFF**: `ILogLevel`

#### Defined in

node_modules/js-logger/src/logger.d.ts:8

___

### TIME

• **TIME**: `ILogLevel`

#### Defined in

node_modules/js-logger/src/logger.d.ts:5

___

### TRACE

• **TRACE**: `ILogLevel`

#### Defined in

node_modules/js-logger/src/logger.d.ts:2

___

### WARN

• **WARN**: `ILogLevel`

#### Defined in

node_modules/js-logger/src/logger.d.ts:6

## Methods

### debug

▸ **debug**(`...x`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...x` | `any`[] |

#### Returns

`void`

#### Defined in

node_modules/js-logger/src/logger.d.ts:11

___

### enabledFor

▸ **enabledFor**(`level`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `level` | `ILogLevel` |

#### Returns

`boolean`

#### Defined in

node_modules/js-logger/src/logger.d.ts:35

___

### error

▸ **error**(`...x`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...x` | `any`[] |

#### Returns

`void`

#### Defined in

node_modules/js-logger/src/logger.d.ts:15

___

### getLevel

▸ **getLevel**(): `ILogLevel`

Gets the global logging filter level

#### Returns

`ILogLevel`

the current logging level

#### Defined in

node_modules/js-logger/src/logger.d.ts:33

___

### info

▸ **info**(`...x`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...x` | `any`[] |

#### Returns

`void`

#### Defined in

node_modules/js-logger/src/logger.d.ts:12

___

### log

▸ **log**(`...x`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...x` | `any`[] |

#### Returns

`void`

#### Defined in

node_modules/js-logger/src/logger.d.ts:13

___

### setLevel

▸ **setLevel**(`level`): `void`

Sets the global logging filter level which applies to *all* previously
registered, and future Logger instances. (note that named loggers (retrieved
via `Logger.get`) can be configured independently if required).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `level` | `ILogLevel` | the level to switch to |

#### Returns

`void`

#### Defined in

node_modules/js-logger/src/logger.d.ts:26

___

### time

▸ **time**(`label`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `label` | `string` |

#### Returns

`void`

#### Defined in

node_modules/js-logger/src/logger.d.ts:16

___

### timeEnd

▸ **timeEnd**(`label`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `label` | `string` |

#### Returns

`void`

#### Defined in

node_modules/js-logger/src/logger.d.ts:17

___

### trace

▸ **trace**(`...x`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...x` | `any`[] |

#### Returns

`void`

#### Defined in

node_modules/js-logger/src/logger.d.ts:10

___

### warn

▸ **warn**(`...x`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...x` | `any`[] |

#### Returns

`void`

#### Defined in

node_modules/js-logger/src/logger.d.ts:14
