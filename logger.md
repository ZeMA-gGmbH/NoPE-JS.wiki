# Namespace: logger

**`Author`**

Martin Karkowski

**`Email`**

m.karkowski@zema.de

This module contains the basics of for logging content.

For a logger please use the following methods.
- [defineNopeLogger](../wiki/logger#definenopelogger) -> Helper to define Logger, based on given parameters or prevent to create that logger.
- [getCentralNopeLogger](../wiki/logger#getcentralnopelogger) -> The main Logger (singleton)
- [getNopeLogger](../wiki/logger#getnopelogger) -> A logger with a given name. Child of the `centralLogger`

To change the logging behavior use the one of the following funtions:
- [enabledFor](../wiki/logger#enabledfor),
- [enableFor](../wiki/logger#enablefor),
- [shouldLog](../wiki/logger#shouldlog),

You can convert the logger to an eventEmitter using the function [getLogerAsEventEmitter](../wiki/logger#getlogeraseventemitter)

In the backend (`nodejs`) you can use the [useLogFile](../wiki/logger#uselogfile) method to log the content to a file.

-----

# Using a Logger:
1. Lets create our logger:

```javascript
// First lets install nope using npm
const nope = require("../dist-nodejs/index.nodejs");

// Create our Observable:
const logger = nope.getNopeLogger("demo");
```

Now, that our logger has been created, we are able to log our first messages:

```javascript
logger.trace("hello from 'trace' level")
logger.debug("hello from 'debug' level")
logger.info("hello from 'info' level")
logger.warn("hello from 'warn' level")
logger.error("hello from 'error' level")
```

>```
>    2023-03-28T15:50:49.827Z - DEBUG - demo : hello from 'debug' level
>    2023-03-28T15:50:49.827Z - INFO  - demo : hello from 'info' level
>
>
>    2023-03-28T15:50:49.827Z - WARN  - demo : hello from 'warn' level
>    2023-03-28T15:50:49.827Z - ERROR - demo : hello from 'error' level
>```

To change the logging level use the property level:

```javascript
logger.setLevel(nope.WARN);
```

```javascript
logger.trace("hello from 'trace' level")
logger.debug("hello from 'debug' level")
logger.info("hello from 'info' level")
logger.warn("hello from 'warn' level")
logger.error("hello from 'error' level")
```

>```
>    2023-03-28T15:52:36.027Z - WARN  - demo : hello from 'warn' level
>    2023-03-28T15:52:36.027Z - ERROR - demo : hello from 'error' level
>```

As you can see you are able to change the log level.

## Table of contents

### Classes

- [LoggerAsEventEmitter](../wiki/logger.LoggerAsEventEmitter)

### Interfaces

- [ILogger](../wiki/logger.ILogger)

### Type Aliases

- [LoggerLevel](../wiki/logger#loggerlevel)
- [TCallback](../wiki/logger#tcallback)
- [TCallbackWithLevel](../wiki/logger#tcallbackwithlevel)
- [ValidLoggerDefinition](../wiki/logger#validloggerdefinition)

### Variables

- [DEBUG](../wiki/logger#debug)
- [ERROR](../wiki/logger#error)
- [INFO](../wiki/logger#info)
- [LEVELS](../wiki/logger#levels)
- [LoggerLevels](../wiki/logger#loggerlevels)
- [TRACE](../wiki/logger#trace)
- [WARN](../wiki/logger#warn)

### Functions

- [defineNopeLogger](../wiki/logger#definenopelogger)
- [enableFor](../wiki/logger#enablefor)
- [enabledFor](../wiki/logger#enabledfor)
- [generateLogfilePath](../wiki/logger#generatelogfilepath)
- [getCentralNopeLogger](../wiki/logger#getcentralnopelogger)
- [getLogerAsEventEmitter](../wiki/logger#getlogeraseventemitter)
- [getNopeLogger](../wiki/logger#getnopelogger)
- [setGlobalLoggerLevel](../wiki/logger#setgloballoggerlevel)
- [shouldLog](../wiki/logger#shouldlog)
- [useEventLogger](../wiki/logger#useeventlogger)
- [useLogFile](../wiki/logger#uselogfile)

## Type Aliases

### LoggerLevel

Ƭ **LoggerLevel**: ``"error"`` \| ``"warn"`` \| ``"info"`` \| ``"debug"`` \| ``"trace"``

Contains the Valid Types of the Loger.

#### Defined in

[lib/logger/nopeLogger.ts:123](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/nopeLogger.ts#L123)

___

### TCallback

Ƭ **TCallback**: (`name`: `string`, `msg`: `string`) => `void`

#### Type declaration

▸ (`name`, `msg`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `msg` | `string` |

##### Returns

`void`

#### Defined in

[lib/logger/eventLogging.ts:14](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/eventLogging.ts#L14)

___

### TCallbackWithLevel

Ƭ **TCallbackWithLevel**: (`level`: [`LoggerLevel`](../wiki/logger#loggerlevel), `name`: `string`, `msg`: `string`) => `void`

#### Type declaration

▸ (`level`, `name`, `msg`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `level` | [`LoggerLevel`](../wiki/logger#loggerlevel) |
| `name` | `string` |
| `msg` | `string` |

##### Returns

`void`

#### Defined in

[lib/logger/eventLogging.ts:15](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/eventLogging.ts#L15)

___

### ValidLoggerDefinition

Ƭ **ValidLoggerDefinition**: [`ILogger`](../wiki/logger.ILogger) \| [`LoggerLevel`](../wiki/logger#loggerlevel) \| ``false``

The valid defintion types for the logger.

#### Defined in

[lib/logger/getLogger.ts:45](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/getLogger.ts#L45)

## Variables

### DEBUG

• `Const` **DEBUG**: `any`

Debug Logger-Level

#### Defined in

[lib/logger/index.browser.ts:76](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/index.browser.ts#L76)

___

### ERROR

• `Const` **ERROR**: `any`

Error Logger-Level

#### Defined in

[lib/logger/index.browser.ts:88](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/index.browser.ts#L88)

___

### INFO

• `Const` **INFO**: `any`

Info Logger-Level

#### Defined in

[lib/logger/index.browser.ts:80](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/index.browser.ts#L80)

___

### LEVELS

• `Const` **LEVELS**: `Object`

The valid log-levels

#### Type declaration

| Name | Type |
| :------ | :------ |
| `debug` | `any` |
| `error` | `any` |
| `info` | `any` |
| `trace` | `any` |
| `warn` | `any` |

#### Defined in

[lib/logger/index.browser.ts:93](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/index.browser.ts#L93)

___

### LoggerLevels

• `Const` **LoggerLevels**: `string`[]

Array containg the Valid Types of the Loger. see [LoggerLevel](../wiki/logger#loggerlevel)

#### Defined in

[lib/logger/nopeLogger.ts:127](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/nopeLogger.ts#L127)

___

### TRACE

• `Const` **TRACE**: `any`

Tracing Logger-Level

#### Defined in

[lib/logger/index.browser.ts:72](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/index.browser.ts#L72)

___

### WARN

• `Const` **WARN**: `any`

Warn Logger-Level

#### Defined in

[lib/logger/index.browser.ts:84](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/index.browser.ts#L84)

## Functions

### defineNopeLogger

▸ **defineNopeLogger**(`param`, `defaultName`): [`ILogger`](../wiki/logger.ILogger)

Helper to define a Logger based on the given Logger-Definition.
Based on the type, a new logger is created ("LoggerLevel"), the
provided Logger is used or if "false" no logger is returned.

**`Author`**

M.Karkowski

**`Export`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`ValidLoggerDefinition`](../wiki/logger#validloggerdefinition) |
| `defaultName` | `string` |

#### Returns

[`ILogger`](../wiki/logger.ILogger)

#### Defined in

[lib/logger/getLogger.ts:58](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/getLogger.ts#L58)

___

### enableFor

▸ **enableFor**(`logger`, `lvl`): `void`

Enables the Logger for the desired Level.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `logger` | [`ILogger`](../wiki/logger.ILogger) | The logger |
| `lvl` | [`LoggerLevel`](../wiki/logger#loggerlevel) | The level to use |

#### Returns

`void`

#### Defined in

[lib/logger/nopeLogger.ts:202](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/nopeLogger.ts#L202)

___

### enabledFor

▸ **enabledFor**(`logger`, `lvl?`): `boolean` \| [`LoggerLevel`](../wiki/logger#loggerlevel)

Tests if the Logger is enabled for the level, or extracts the level.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `logger` | [`ILogger`](../wiki/logger.ILogger) | The logger |
| `lvl?` | [`LoggerLevel`](../wiki/logger#loggerlevel) | if provided tests if the lvl matches the logger. otherwise returns the current level |

#### Returns

`boolean` \| [`LoggerLevel`](../wiki/logger#loggerlevel)

#### Defined in

[lib/logger/nopeLogger.ts:185](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/nopeLogger.ts#L185)

___

### generateLogfilePath

▸ **generateLogfilePath**(`name`): `string`

Generates a Log-File Path based on the given name with the following format:
/logs/{name}_{date}.log

**`Export`**

**`Backend`**

**Only in Nodejs available**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | Name of the File. |

#### Returns

`string`

#### Defined in

[lib/logger/fileLogging.ts:37](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/fileLogging.ts#L37)

___

### getCentralNopeLogger

▸ **getCentralNopeLogger**(): `NopeLogger`

Return the central loger. This logger is a singleton (see [getSingleton](../wiki/helpers.singletons#getsingleton))

**`Author`**

M.Karkowski

**`Export`**

#### Returns

`NopeLogger`

A Returns the Logger NopeLogger

#### Defined in

[lib/logger/getLogger.ts:20](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/getLogger.ts#L20)

___

### getLogerAsEventEmitter

▸ **getLogerAsEventEmitter**(): [`LoggerAsEventEmitter`](../wiki/logger.LoggerAsEventEmitter)

#### Returns

[`LoggerAsEventEmitter`](../wiki/logger.LoggerAsEventEmitter)

#### Defined in

[lib/logger/eventLogging.ts:109](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/eventLogging.ts#L109)

___

### getNopeLogger

▸ **getNopeLogger**(`name`, `level?`): [`ILogger`](../wiki/logger.ILogger)

Helper Function, to create a Logger. Therefore it uses a specific Level and a Lable of the
Logger. The Logger-Level can be overwritten by the central-logger see [getCentralNopeLogger](../wiki/logger#getcentralnopelogger)

**`Export`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | - |
| `level?` | [`LoggerLevel`](../wiki/logger#loggerlevel) | The Level, which should be rendered |

#### Returns

[`ILogger`](../wiki/logger.ILogger)

Returns a Logger.

#### Defined in

[lib/logger/getLogger.ts:38](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/getLogger.ts#L38)

___

### setGlobalLoggerLevel

▸ **setGlobalLoggerLevel**(`level`): `void`

Helper Function to set the general Logger Level.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `level` | [`LoggerLevel`](../wiki/logger#loggerlevel) | The Level of the Nope. |

#### Returns

`void`

#### Defined in

[lib/logger/setGlobalLoggerLevel.ts:16](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/setGlobalLoggerLevel.ts#L16)

___

### shouldLog

▸ **shouldLog**(`loggerLevel`, `messageLevel`): `boolean`

Helper to test if the message would be logged.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `loggerLevel` | [`LoggerLevel`](../wiki/logger#loggerlevel) | The Level of the logger |
| `messageLevel` | [`LoggerLevel`](../wiki/logger#loggerlevel) | The Level of the Message |

#### Returns

`boolean`

#### Defined in

[lib/logger/nopeLogger.ts:212](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/nopeLogger.ts#L212)

___

### useEventLogger

▸ **useEventLogger**(): [`LoggerAsEventEmitter`](../wiki/logger.LoggerAsEventEmitter)

Function to use a log file instead of the console log.

**`Export`**

#### Returns

[`LoggerAsEventEmitter`](../wiki/logger.LoggerAsEventEmitter)

#### Defined in

[lib/logger/eventLogging.ts:121](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/eventLogging.ts#L121)

___

### useLogFile

▸ **useLogFile**(`pathToFile?`, `bufferSize?`): () => `Promise`<`void`\>

Function to use a log file instead of the console log.

**`Author`**

M.Karkowski

**`Export`**

**`Backend`**

**Only in Nodejs available**

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `pathToFile?` | `string` | `DEFAULT_FILE` | Path to the logfile |
| `bufferSize?` | `number` | `100` | Default Buffer-Size. If > 0 we will write the log with buffering. |

#### Returns

`fn`

▸ (): `Promise`<`void`\>

##### Returns

`Promise`<`void`\>

#### Defined in

[lib/logger/fileLogging.ts:50](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/logger/fileLogging.ts#L50)
