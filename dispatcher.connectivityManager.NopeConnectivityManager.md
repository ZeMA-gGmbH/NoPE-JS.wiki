# Class: NopeConnectivityManager

[dispatcher](../wiki/dispatcher).[connectivityManager](../wiki/dispatcher.connectivityManager).NopeConnectivityManager

A Modul to manage the status of other statusmanagers.
Dispatcher should have a status manager, to ensure, the
system is online etc. Its a base implemetation of the
[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager). Please checkout the interface
for more details or the corresponding jupyter notebook.

**`Author`**

M.Karkowski

**`Export`**

**`Implements`**

## Implements

- [`INopeConnectivityManager`](../wiki/dispatcher.connectivityManager.INopeConnectivityManager)

## Constructors

### constructor

**new NopeConnectivityManager**(`options`, `_generateObservable`, `id?`)

Creates an instance of NopeConnectivityManager.

**`Author`**

M.Karkowski

**`Memberof`**

NopeConnectivityManager

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `options` | [`INopeINopeConnectivityOptions`](../wiki/dispatcher.connectivityManager#inopeinopeconnectivityoptions) | `undefined` | The Options, used by the Manager. |
| `_generateObservable` | <T\>() => [`INopeObservable`](../wiki/observables.INopeObservable)<`T`, `T`, `T`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> | `undefined` | A Helper, to generate Observables. |
| `id?` | `string` | `null` | specific id. Otherwise a ID is generated |

## Properties

### dispatchers

 `Readonly` **dispatchers**: [`IMapBasedMergeData`](../wiki/types.nope.IMapBasedMergeData)<`string`, [`INopeStatusInfo`](../wiki/types.nope.INopeStatusInfo), `string`, `string`\>

Mapping for the External Dispatchers.
You can use the Event, onChange, to
get the latest changes. Use the "data"
field, to subscribe for the latest data.

OriginalKey = Dispatcher ID;
OriginalValue = INopeStatusInfo;
ExtractedKey = Dispatcher ID;
ExtractedValue = Dispatcher ID;

**`Author`**

M.Karkowski

**`Memberof`**

INopeStatusManager

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[dispatchers](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#dispatchers)

___

### id

 `Readonly` **id**: `string` = `null`

specific id. Otherwise a ID is generated

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[id](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#id)

___

### options

 **options**: [`INopeINopeConnectivityOptions`](../wiki/dispatcher.connectivityManager#inopeinopeconnectivityoptions)

The Options, used by the Manager.

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[options](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#options)

___

### ready

 `Readonly` **ready**: [`INopeObservable`](../wiki/observables.INopeObservable)<`boolean`, `boolean`, `boolean`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

Flag, to show, that the System is ready

**`Author`**

M.Karkowski

**`Memberof`**

INopeStatusManager

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[ready](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#ready)

## Accessors

### connectedSince

`get` **connectedSince**(): `number`

see [connectedSince](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#connectedsince)

**`Author`**

M.Karkowski

**`Memberof`**

NopeConnectivityManager

#### Returns

`number`

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[connectedSince](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#connectedsince)

___

### info

`get` **info**(): [`INopeStatusInfo`](../wiki/types.nope.INopeStatusInfo)

see [info](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#info)

**`Author`**

M.Karkowski

**`Memberof`**

NopeConnectivityManager

#### Returns

[`INopeStatusInfo`](../wiki/types.nope.INopeStatusInfo)

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[info](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#info)

___

### isMaster

`get` **isMaster**(): `boolean`

see [isMaster](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#ismaster)

**`Author`**

M.Karkowski

**`Memberof`**

NopeConnectivityManager

#### Returns

`boolean`

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[isMaster](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#ismaster)

`set` **isMaster**(`value`): `void`

see [isMaster](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#ismaster)

**`Author`**

M.Karkowski

**`Memberof`**

NopeConnectivityManager

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `boolean` |

#### Returns

`void`

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[isMaster](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#ismaster)

___

### master

`get` **master**(): [`INopeStatusInfo`](../wiki/types.nope.INopeStatusInfo)

see [master](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#master)

**`Author`**

M.Karkowski

**`Memberof`**

NopeConnectivityManager

#### Returns

[`INopeStatusInfo`](../wiki/types.nope.INopeStatusInfo)

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[master](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#master)

___

### now

`get` **now**(): `number`

see [now](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#now)

**`Author`**

M.Karkowski

**`Memberof`**

NopeConnectivityManager

#### Returns

`number`

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[now](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#now)

___

### upTime

`get` **upTime**(): `number`

see [upTime](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#uptime)

**`Author`**

M.Karkowski

**`Memberof`**

NopeConnectivityManager

#### Returns

`number`

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[upTime](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#uptime)

## Methods

### dispose

**dispose**(`quiet?`): `Promise`<`void`\>

Will dispose the Dispatcher. Must be called on exit for a clean exit. Otherwise it is defined as dirty exits

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `quiet` | `boolean` | `false` |

#### Returns

`Promise`<`void`\>

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[dispose](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#dispose)

___

### emitBonjour

**emitBonjour**(): `Promise`<`void`\>

see [emitBonjour](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#emitbonjour)

**`Author`**

M.Karkowski

**`Memberof`**

NopeConnectivityManager

#### Returns

`Promise`<`void`\>

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[emitBonjour](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#emitbonjour)

___

### getAllHosts

**getAllHosts**(): `string`[]

see [getAllHosts](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#getallhosts)

**`Author`**

M.Karkowski

**`Memberof`**

NopeConnectivityManager

#### Returns

`string`[]

{string[]}

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[getAllHosts](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#getallhosts)

___

### getStatus

**getStatus**(`id`): [`INopeStatusInfo`](../wiki/types.nope.INopeStatusInfo)

see [getStatus](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#getstatus)

**`Author`**

M.Karkowski

**`Memberof`**

NopeConnectivityManager

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |

#### Returns

[`INopeStatusInfo`](../wiki/types.nope.INopeStatusInfo)

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[getStatus](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#getstatus)

___

### reset

**reset**(): `void`

see [reset](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#reset)

**`Author`**

M.Karkowski

**`Memberof`**

NopeConnectivityManager

#### Returns

`void`

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[reset](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#reset)

___

### setTimings

**setTimings**(`options`): `void`

see [setTimings](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#settimings)

**`Author`**

M.Karkowski

**`Memberof`**

NopeConnectivityManager

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Partial`<[`INopeINopeConnectivityTimeOptions`](../wiki/dispatcher.connectivityManager#inopeinopeconnectivitytimeoptions)\> |

#### Returns

`void`

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[setTimings](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#settimings)

___

### syncTime

**syncTime**(`timestamp`, `delay?`): `void`

see [syncTime](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#synctime)

**`Author`**

M.Karkowski

**`Memberof`**

NopeConnectivityManager

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `timestamp` | `number` | `undefined` |
| `delay?` | `number` | `0` |

#### Returns

`void`

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[syncTime](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#synctime)

___

### toDescription

**toDescription**(): `Object`

Describes the Data.

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `dispatchers` | `string`[] |

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[toDescription](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#todescription)
