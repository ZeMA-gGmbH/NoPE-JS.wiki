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

## Table of contents

### Constructors

- [constructor](../wiki/dispatcher.connectivityManager.NopeConnectivityManager#constructor)

### Properties

- [dispatchers](../wiki/dispatcher.connectivityManager.NopeConnectivityManager#dispatchers)
- [id](../wiki/dispatcher.connectivityManager.NopeConnectivityManager#id)
- [options](../wiki/dispatcher.connectivityManager.NopeConnectivityManager#options)
- [ready](../wiki/dispatcher.connectivityManager.NopeConnectivityManager#ready)

### Accessors

- [connectedSince](../wiki/dispatcher.connectivityManager.NopeConnectivityManager#connectedsince)
- [info](../wiki/dispatcher.connectivityManager.NopeConnectivityManager#info)
- [isMaster](../wiki/dispatcher.connectivityManager.NopeConnectivityManager#ismaster)
- [master](../wiki/dispatcher.connectivityManager.NopeConnectivityManager#master)
- [now](../wiki/dispatcher.connectivityManager.NopeConnectivityManager#now)
- [upTime](../wiki/dispatcher.connectivityManager.NopeConnectivityManager#uptime)

### Methods

- [dispose](../wiki/dispatcher.connectivityManager.NopeConnectivityManager#dispose)
- [emitBonjour](../wiki/dispatcher.connectivityManager.NopeConnectivityManager#emitbonjour)
- [getAllHosts](../wiki/dispatcher.connectivityManager.NopeConnectivityManager#getallhosts)
- [getStatus](../wiki/dispatcher.connectivityManager.NopeConnectivityManager#getstatus)
- [reset](../wiki/dispatcher.connectivityManager.NopeConnectivityManager#reset)
- [setTimings](../wiki/dispatcher.connectivityManager.NopeConnectivityManager#settimings)
- [syncTime](../wiki/dispatcher.connectivityManager.NopeConnectivityManager#synctime)
- [toDescription](../wiki/dispatcher.connectivityManager.NopeConnectivityManager#todescription)

## Constructors

### constructor

• **new NopeConnectivityManager**(`options`, `_generateObservable`, `id?`)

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

#### Defined in

[lib/dispatcher/ConnectivityManager/ConnectivityManager.ts:204](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/ConnectivityManager/ConnectivityManager.ts#L204)

## Properties

### dispatchers

• `Readonly` **dispatchers**: [`IMapBasedMergeData`](../wiki/types.nope.IMapBasedMergeData)<`string`, [`INopeStatusInfo`](../wiki/types.nope.INopeStatusInfo), `string`, `string`\>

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

#### Defined in

[lib/dispatcher/ConnectivityManager/ConnectivityManager.ts:95](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/ConnectivityManager/ConnectivityManager.ts#L95)

___

### id

• `Readonly` **id**: `string` = `null`

specific id. Otherwise a ID is generated

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[id](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#id)

#### Defined in

[lib/dispatcher/ConnectivityManager/ConnectivityManager.ts:207](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/ConnectivityManager/ConnectivityManager.ts#L207)

___

### options

• **options**: [`INopeINopeConnectivityOptions`](../wiki/dispatcher.connectivityManager#inopeinopeconnectivityoptions)

The Options, used by the Manager.

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[options](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#options)

#### Defined in

[lib/dispatcher/ConnectivityManager/ConnectivityManager.ts:205](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/ConnectivityManager/ConnectivityManager.ts#L205)

___

### ready

• `Readonly` **ready**: [`INopeObservable`](../wiki/observables.INopeObservable)<`boolean`, `boolean`, `boolean`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

Flag, to show, that the System is ready

**`Author`**

M.Karkowski

**`Memberof`**

INopeStatusManager

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[ready](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#ready)

#### Defined in

[lib/dispatcher/ConnectivityManager/ConnectivityManager.ts:94](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/ConnectivityManager/ConnectivityManager.ts#L94)

## Accessors

### connectedSince

• `get` **connectedSince**(): `number`

see [connectedSince](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#connectedsince)

**`Author`**

M.Karkowski

**`Memberof`**

NopeConnectivityManager

#### Returns

`number`

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[connectedSince](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#connectedsince)

#### Defined in

[lib/dispatcher/ConnectivityManager/ConnectivityManager.ts:276](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/ConnectivityManager/ConnectivityManager.ts#L276)

___

### info

• `get` **info**(): [`INopeStatusInfo`](../wiki/types.nope.INopeStatusInfo)

see [info](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#info)

**`Author`**

M.Karkowski

**`Memberof`**

NopeConnectivityManager

#### Returns

[`INopeStatusInfo`](../wiki/types.nope.INopeStatusInfo)

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[info](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#info)

#### Defined in

[lib/dispatcher/ConnectivityManager/ConnectivityManager.ts:110](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/ConnectivityManager/ConnectivityManager.ts#L110)

___

### isMaster

• `get` **isMaster**(): `boolean`

see [isMaster](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#ismaster)

**`Author`**

M.Karkowski

**`Memberof`**

NopeConnectivityManager

#### Returns

`boolean`

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[isMaster](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#ismaster)

#### Defined in

[lib/dispatcher/ConnectivityManager/ConnectivityManager.ts:309](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/ConnectivityManager/ConnectivityManager.ts#L309)

• `set` **isMaster**(`value`): `void`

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

#### Defined in

[lib/dispatcher/ConnectivityManager/ConnectivityManager.ts:296](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/ConnectivityManager/ConnectivityManager.ts#L296)

___

### master

• `get` **master**(): [`INopeStatusInfo`](../wiki/types.nope.INopeStatusInfo)

see [master](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#master)

**`Author`**

M.Karkowski

**`Memberof`**

NopeConnectivityManager

#### Returns

[`INopeStatusInfo`](../wiki/types.nope.INopeStatusInfo)

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[master](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#master)

#### Defined in

[lib/dispatcher/ConnectivityManager/ConnectivityManager.ts:346](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/ConnectivityManager/ConnectivityManager.ts#L346)

___

### now

• `get` **now**(): `number`

see [now](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#now)

**`Author`**

M.Karkowski

**`Memberof`**

NopeConnectivityManager

#### Returns

`number`

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[now](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#now)

#### Defined in

[lib/dispatcher/ConnectivityManager/ConnectivityManager.ts:377](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/ConnectivityManager/ConnectivityManager.ts#L377)

___

### upTime

• `get` **upTime**(): `number`

see [upTime](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#uptime)

**`Author`**

M.Karkowski

**`Memberof`**

NopeConnectivityManager

#### Returns

`number`

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[upTime](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#uptime)

#### Defined in

[lib/dispatcher/ConnectivityManager/ConnectivityManager.ts:264](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/ConnectivityManager/ConnectivityManager.ts#L264)

## Methods

### dispose

▸ **dispose**(`quiet?`): `Promise`<`void`\>

Will dispose the Dispatcher. Must be called on exit for a clean exit. Otherwise it is defined as dirty exits

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `quiet` | `boolean` | `false` |

#### Returns

`Promise`<`void`\>

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[dispose](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#dispose)

#### Defined in

[lib/dispatcher/ConnectivityManager/ConnectivityManager.ts:719](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/ConnectivityManager/ConnectivityManager.ts#L719)

___

### emitBonjour

▸ **emitBonjour**(): `Promise`<`void`\>

see [emitBonjour](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#emitbonjour)

**`Author`**

M.Karkowski

**`Memberof`**

NopeConnectivityManager

#### Returns

`Promise`<`void`\>

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[emitBonjour](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#emitbonjour)

#### Defined in

[lib/dispatcher/ConnectivityManager/ConnectivityManager.ts:601](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/ConnectivityManager/ConnectivityManager.ts#L601)

___

### getAllHosts

▸ **getAllHosts**(): `string`[]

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

#### Defined in

[lib/dispatcher/ConnectivityManager/ConnectivityManager.ts:707](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/ConnectivityManager/ConnectivityManager.ts#L707)

___

### getStatus

▸ **getStatus**(`id`): [`INopeStatusInfo`](../wiki/types.nope.INopeStatusInfo)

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

#### Defined in

[lib/dispatcher/ConnectivityManager/ConnectivityManager.ts:590](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/ConnectivityManager/ConnectivityManager.ts#L590)

___

### reset

▸ **reset**(): `void`

see [reset](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#reset)

**`Author`**

M.Karkowski

**`Memberof`**

NopeConnectivityManager

#### Returns

`void`

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[reset](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#reset)

#### Defined in

[lib/dispatcher/ConnectivityManager/ConnectivityManager.ts:612](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/ConnectivityManager/ConnectivityManager.ts#L612)

___

### setTimings

▸ **setTimings**(`options`): `void`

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

#### Defined in

[lib/dispatcher/ConnectivityManager/ConnectivityManager.ts:624](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/ConnectivityManager/ConnectivityManager.ts#L624)

___

### syncTime

▸ **syncTime**(`timestamp`, `delay?`): `void`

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

#### Defined in

[lib/dispatcher/ConnectivityManager/ConnectivityManager.ts:577](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/ConnectivityManager/ConnectivityManager.ts#L577)

___

### toDescription

▸ **toDescription**(): `Object`

Describes the Data.

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `dispatchers` | `string`[] |

#### Implementation of

[INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager).[toDescription](../wiki/dispatcher.connectivityManager.INopeConnectivityManager#todescription)

#### Defined in

[lib/dispatcher/ConnectivityManager/ConnectivityManager.ts:740](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/ConnectivityManager/ConnectivityManager.ts#L740)
