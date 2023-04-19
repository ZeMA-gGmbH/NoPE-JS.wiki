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

## Classes

- [LoggerAsEventEmitter](../wiki/logger.LoggerAsEventEmitter)

## Interfaces

- [ILogger](../wiki/logger.ILogger)

## Type Aliases

### LoggerLevel

 **LoggerLevel**: ``"error"`` \| ``"warn"`` \| ``"info"`` \| ``"debug"`` \| ``"trace"``

Contains the Valid Types of the Loger.

___

### TCallback

 **TCallback**: (`name`: `string`, `msg`: `string`) => `void`

#### Type declaration

(`name`, `msg`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `msg` | `string` |

##### Returns

`void`

___

### TCallbackWithLevel

 **TCallbackWithLevel**: (`level`: [`LoggerLevel`](../wiki/logger#loggerlevel), `name`: `string`, `msg`: `string`) => `void`

#### Type declaration

(`level`, `name`, `msg`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `level` | [`LoggerLevel`](../wiki/logger#loggerlevel) |
| `name` | `string` |
| `msg` | `string` |

##### Returns

`void`

___

### ValidLoggerDefinition

 **ValidLoggerDefinition**: [`ILogger`](../wiki/logger.ILogger) \| [`LoggerLevel`](../wiki/logger#loggerlevel) \| ``false``

The valid defintion types for the logger.

## Variables

### DEBUG

 `Const` **DEBUG**: `any`

Debug Logger-Level

___

### ERROR

 `Const` **ERROR**: `any`

Error Logger-Level

___

### INFO

 `Const` **INFO**: `any`

Info Logger-Level

___

### LEVELS

 `Const` **LEVELS**: `Object`

The valid log-levels

#### Type declaration

| Name | Type |
| :------ | :------ |
| `debug` | `any` |
| `error` | `any` |
| `info` | `any` |
| `trace` | `any` |
| `warn` | `any` |

___

### LoggerLevels

 `Const` **LoggerLevels**: `string`[]

Array containg the Valid Types of the Loger. see [LoggerLevel](../wiki/logger#loggerlevel)

___

### TRACE

 `Const` **TRACE**: `any`

Tracing Logger-Level

___

### WARN

 `Const` **WARN**: `any`

Warn Logger-Level

## Functions

### defineNopeLogger

**defineNopeLogger**(`param`, `defaultName`): [`ILogger`](../wiki/logger.ILogger)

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

___

### enableFor

**enableFor**(`logger`, `lvl`): `void`

Enables the Logger for the desired Level.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `logger` | [`ILogger`](../wiki/logger.ILogger) | The logger |
| `lvl` | [`LoggerLevel`](../wiki/logger#loggerlevel) | The level to use |

#### Returns

`void`

___

### enabledFor

**enabledFor**(`logger`, `lvl?`): `boolean` \| [`LoggerLevel`](../wiki/logger#loggerlevel)

Tests if the Logger is enabled for the level, or extracts the level.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `logger` | [`ILogger`](../wiki/logger.ILogger) | The logger |
| `lvl?` | [`LoggerLevel`](../wiki/logger#loggerlevel) | if provided tests if the lvl matches the logger. otherwise returns the current level |

#### Returns

`boolean` \| [`LoggerLevel`](../wiki/logger#loggerlevel)

___

### generateLogfilePath

**generateLogfilePath**(`name`): `string`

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

___

### getCentralNopeLogger

**getCentralNopeLogger**(): `NopeLogger`

Return the central loger. This logger is a singleton (see [getSingleton](../wiki/helpers.singletons#getsingleton))

**`Author`**

M.Karkowski

**`Export`**

#### Returns

`NopeLogger`

A Returns the Logger NopeLogger

___

### getLogerAsEventEmitter

**getLogerAsEventEmitter**(): [`LoggerAsEventEmitter`](../wiki/logger.LoggerAsEventEmitter)

#### Returns

[`LoggerAsEventEmitter`](../wiki/logger.LoggerAsEventEmitter)

___

### getNopeLogger

**getNopeLogger**(`name`, `level?`): [`ILogger`](../wiki/logger.ILogger)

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

___

### setGlobalLoggerLevel

**setGlobalLoggerLevel**(`level`): `void`

Helper Function to set the general Logger Level.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `level` | [`LoggerLevel`](../wiki/logger#loggerlevel) | The Level of the Nope. |

#### Returns

`void`

___

### shouldLog

**shouldLog**(`loggerLevel`, `messageLevel`): `boolean`

Helper to test if the message would be logged.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `loggerLevel` | [`LoggerLevel`](../wiki/logger#loggerlevel) | The Level of the logger |
| `messageLevel` | [`LoggerLevel`](../wiki/logger#loggerlevel) | The Level of the Message |

#### Returns

`boolean`

___

### useEventLogger

**useEventLogger**(): [`LoggerAsEventEmitter`](../wiki/logger.LoggerAsEventEmitter)

Function to use a log file instead of the console log.

**`Export`**

#### Returns

[`LoggerAsEventEmitter`](../wiki/logger.LoggerAsEventEmitter)

___

### useLogFile

**useLogFile**(`pathToFile?`, `bufferSize?`): () => `Promise`<`void`\>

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

(): `Promise`<`void`\>

##### Returns

`Promise`<`void`\>
