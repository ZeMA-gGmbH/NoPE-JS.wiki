# Interface: ILogger

[logger](../wiki/logger).ILogger

## Properties

### DEBUG

 **DEBUG**: `ILogLevel`

___

### ERROR

 **ERROR**: `ILogLevel`

___

### INFO

 **INFO**: `ILogLevel`

___

### OFF

 **OFF**: `ILogLevel`

___

### TIME

 **TIME**: `ILogLevel`

___

### TRACE

 **TRACE**: `ILogLevel`

___

### WARN

 **WARN**: `ILogLevel`

## Methods

### debug

**debug**(`...x`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...x` | `any`[] |

#### Returns

`void`

___

### enabledFor

**enabledFor**(`level`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `level` | `ILogLevel` |

#### Returns

`boolean`

___

### error

**error**(`...x`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...x` | `any`[] |

#### Returns

`void`

___

### getLevel

**getLevel**(): `ILogLevel`

Gets the global logging filter level

#### Returns

`ILogLevel`

the current logging level

___

### info

**info**(`...x`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...x` | `any`[] |

#### Returns

`void`

___

### log

**log**(`...x`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...x` | `any`[] |

#### Returns

`void`

___

### setLevel

**setLevel**(`level`): `void`

Sets the global logging filter level which applies to *all* previously
registered, and future Logger instances. (note that named loggers (retrieved
via `Logger.get`) can be configured independently if required).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `level` | `ILogLevel` | the level to switch to |

#### Returns

`void`

___

### time

**time**(`label`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `label` | `string` |

#### Returns

`void`

___

### timeEnd

**timeEnd**(`label`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `label` | `string` |

#### Returns

`void`

___

### trace

**trace**(`...x`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...x` | `any`[] |

#### Returns

`void`

___

### warn

**warn**(`...x`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...x` | `any`[] |

#### Returns

`void`
