# Interface: INopeDispatcher

[dispatcher](../wiki/dispatcher).INopeDispatcher

# NoPE - Dispatcher

The NoPE-Dispatcher is designed as Layer between the different Modules / Dispatchers. They allow distributed computing or just a simple ***Service oriented Architecture*** (*SOA*). A dispatcher is used to link the modules, share data and events and provide a remote procedure call (rpc) interface.

## Building Blocks of a Dispatcher:

| element | description |
|-|-|
| `connectivityManager` | establishes a connection to other dispatchers and manages the status of the remotely connected dispatchers. It checks their health and removes dead dispatchers. |
| `eventDistributor` | shares events accross the network (or internally). You can use this element to listen for specific events. The subscription to those events allows `mqtt`-patterns. Additionaly, you are allowed to emit event on specific topics, or pattern based topics |
| `dataDistributor` | shares data accross the network (or internally). In comperisson to events, data is persistent and is available all the time. You can use this sub-module to listen for specific data-changes (install data-hooks), pull specific data or push data. You can pull / push data using a `mqtt`-pattern based path. |
| `rpcManager` | Used to perform `remote procedure calls` (see [here](https://de.wikipedia.org/wiki/Remote_Procedure_Call)). The manager keeps track of the available services. You must use the sub-module to register/unregister (new) services. |
| `instanceManager` | Used to create/dispose (remote) instances. The manager keeps track of the available instances in the network, allows to create `wrappers` for those instances. You must use the sub-module to register/unregister (new) instances. To allow the system to provide a service for creating instances of as specific type, you can provide a generator and provide it as `service`. |

**`Export`**

INopeDispatcher

## Hierarchy

- [`INopeCore`](../wiki/types.nope.INopeCore)

  ↳ **`INopeDispatcher`**

## Table of contents

### Properties

- [communicator](../wiki/dispatcher.INopeDispatcher#communicator)
- [connectivityManager](../wiki/dispatcher.INopeDispatcher#connectivitymanager)
- [dataDistributor](../wiki/dispatcher.INopeDispatcher#datadistributor)
- [disposing](../wiki/dispatcher.INopeDispatcher#disposing)
- [eventDistributor](../wiki/dispatcher.INopeDispatcher#eventdistributor)
- [id](../wiki/dispatcher.INopeDispatcher#id)
- [instanceManager](../wiki/dispatcher.INopeDispatcher#instancemanager)
- [options](../wiki/dispatcher.INopeDispatcher#options)
- [ready](../wiki/dispatcher.INopeDispatcher#ready)
- [rpcManager](../wiki/dispatcher.INopeDispatcher#rpcmanager)

### Methods

- [dispose](../wiki/dispatcher.INopeDispatcher#dispose)
- [emitEvent](../wiki/dispatcher.INopeDispatcher#emitevent)
- [pullData](../wiki/dispatcher.INopeDispatcher#pulldata)
- [pushData](../wiki/dispatcher.INopeDispatcher#pushdata)
- [query](../wiki/dispatcher.INopeDispatcher#query)
- [subscribeToEvent](../wiki/dispatcher.INopeDispatcher#subscribetoevent)
- [toDescription](../wiki/dispatcher.INopeDispatcher#todescription)

## Properties

### communicator

• `Readonly` **communicator**: [`ICommunicationBridge`](../wiki/types.nope.ICommunicationBridge)

The Communicator which is used

**`Author`**

M.Karkowski

**`Memberof`**

INopeCore

#### Inherited from

[INopeCore](../wiki/types.nope.INopeCore).[communicator](../wiki/types.nope.INopeCore#communicator)

#### Defined in

[lib/types/nope/nopeCore.interface.ts:51](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCore.interface.ts#L51)

___

### connectivityManager

• `Readonly` **connectivityManager**: [`INopeConnectivityManager`](../wiki/dispatcher.connectivityManager.INopeConnectivityManager)

System to manage the connectitivy of other dispatchers.

**`Author`**

M.Karkowski

**`Memberof`**

INopeCore

#### Inherited from

[INopeCore](../wiki/types.nope.INopeCore).[connectivityManager](../wiki/types.nope.INopeCore#connectivitymanager)

#### Defined in

[lib/types/nope/nopeCore.interface.ts:81](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCore.interface.ts#L81)

___

### dataDistributor

• `Readonly` **dataDistributor**: [`IDataPubSubSystem`](../wiki/types.nope.IDataPubSubSystem)<[`ITopicSetContentOptions`](../wiki/types.nope.ITopicSetContentOptions), [`INopeObservable`](../wiki/observables.INopeObservable)<`unknown`, `unknown`, `unknown`, [`ITopicSetContentOptions`](../wiki/types.nope.ITopicSetContentOptions)\>, [`INopeTopicWithDirectAccess`](../wiki/types.nope#inopetopicwithdirectaccess)<`any`, `any`, `any`\>\>

Pub-Sub-System to share the properties and their sub
properties acorss the entire network.

**`Author`**

M.Karkowski

**`Memberof`**

INopeCore

#### Inherited from

[INopeCore](../wiki/types.nope.INopeCore).[dataDistributor](../wiki/types.nope.INopeCore#datadistributor)

#### Defined in

[lib/types/nope/nopeCore.interface.ts:72](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCore.interface.ts#L72)

___

### disposing

• **disposing**: `boolean`

A Flag, that indicates, that the core is disposing.

**`Author`**

M.Karkowski

**`Memberof`**

INopeCore

#### Inherited from

[INopeCore](../wiki/types.nope.INopeCore).[disposing](../wiki/types.nope.INopeCore#disposing)

#### Defined in

[lib/types/nope/nopeCore.interface.ts:108](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCore.interface.ts#L108)

___

### eventDistributor

• `Readonly` **eventDistributor**: [`IPubSubSystem`](../wiki/types.nope.IPubSubSystem)<[`ITopicSetContentOptions`](../wiki/types.nope.ITopicSetContentOptions), [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`unknown`, `unknown`, `unknown`, [`ITopicSetContentOptions`](../wiki/types.nope.ITopicSetContentOptions)\>, [`INopeTopic`](../wiki/types.nope#inopetopic)<`any`, `any`, `any`\>\>

Pub-Sub-System to share the events across the system.
Events wont retain after they have been fired. You can
just subscribe to events.

**`Author`**

M.Karkowski

**`Memberof`**

INopeCore

#### Inherited from

[INopeCore](../wiki/types.nope.INopeCore).[eventDistributor](../wiki/types.nope.INopeCore#eventdistributor)

#### Defined in

[lib/types/nope/nopeCore.interface.ts:62](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCore.interface.ts#L62)

___

### id

• `Readonly` **id**: `string`

ID of the Dispatcher

**`Memberof`**

INopeCore

#### Inherited from

[INopeCore](../wiki/types.nope.INopeCore).[id](../wiki/types.nope.INopeCore#id)

#### Defined in

[lib/types/nope/nopeCore.interface.ts:42](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCore.interface.ts#L42)

___

### instanceManager

• `Readonly` **instanceManager**: [`INopeInstanceManager`](../wiki/types.nope.INopeInstanceManager)

A Manager, which is capable of creating instance on different Managers in the Network.

**`Author`**

M.Karkowski

**`Memberof`**

INopeCore

#### Inherited from

[INopeCore](../wiki/types.nope.INopeCore).[instanceManager](../wiki/types.nope.INopeCore#instancemanager)

#### Defined in

[lib/types/nope/nopeCore.interface.ts:99](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCore.interface.ts#L99)

___

### options

• `Readonly` **options**: [`INopeDispatcherOptions`](../wiki/dispatcher#inopedispatcheroptions)

#### Defined in

[lib/types/nope/nopeDispatcher.interface.ts:119](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDispatcher.interface.ts#L119)

___

### ready

• `Readonly` **ready**: [`INopeObservable`](../wiki/observables.INopeObservable)<`boolean`, `boolean`, `boolean`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

Flag showing, that the system is ready.

**`Author`**

M.Karkowski

**`Memberof`**

INopeCore

#### Inherited from

[INopeCore](../wiki/types.nope.INopeCore).[ready](../wiki/types.nope.INopeCore#ready)

#### Defined in

[lib/types/nope/nopeCore.interface.ts:34](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCore.interface.ts#L34)

___

### rpcManager

• `Readonly` **rpcManager**: [`INopeRpcManager`](../wiki/dispatcher.rpcManager.INopeRpcManager)<[`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\>\>

Manager to execute and perform different

**`Author`**

M.Karkowski

**`Memberof`**

INopeCore

#### Inherited from

[INopeCore](../wiki/types.nope.INopeCore).[rpcManager](../wiki/types.nope.INopeCore#rpcmanager)

#### Defined in

[lib/types/nope/nopeCore.interface.ts:90](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCore.interface.ts#L90)

## Methods

### dispose

▸ **dispose**(): `Promise`<`void`\>

Function used to dispose the Dispatcher. This will
dispose all instances an remove the them. They wont
be available in the NoPE-Network.

**`Author`**

M.Karkowski

**`Memberof`**

INopeDispatcher

#### Returns

`Promise`<`void`\>

{Promise<void>}

#### Defined in

[lib/types/nope/nopeDispatcher.interface.ts:184](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDispatcher.interface.ts#L184)

___

### emitEvent

▸ **emitEvent**(`eventName`, `data`): `any`

Emits an event with the given name. All
event-subscriber, where the topic matches
will receive this notification.

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` |
| `data` | `any` |

#### Returns

`any`

#### Defined in

[lib/types/nope/nopeDispatcher.interface.ts:157](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDispatcher.interface.ts#L157)

___

### pullData

▸ **pullData**<`T`, `D`\>(`path`, `_default?`): `T`

Helper to pull some data from the system.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `unknown` |
| `D` | ``null`` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `path` | `string` | The path to the Data. |
| `_default?` | `D` | The value to use if no data has been found. If not provided an error is thrown. Defaults to None. |

#### Returns

`T`

#### Defined in

[lib/types/nope/nopeDispatcher.interface.ts:138](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDispatcher.interface.ts#L138)

___

### pushData

▸ **pushData**<`T`\>(`path`, `content`, `options`): `void`

Pushs the desired data into the system.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `unknown` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `path` | `string` | The path to the Data. |
| `content` | `T` | The Content to Push |
| `options` | [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) | The Options during pushing |

#### Returns

`void`

#### Defined in

[lib/types/nope/nopeDispatcher.interface.ts:127](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDispatcher.interface.ts#L127)

___

### query

▸ **query**(`pattern`, `type`): `string`[]

Receive the "instances" | "services" | "properties" | "events"
which matches with the given pattern. Therefore the user provides
the pattern and tyle.

**`Author`**

M.Karkowski

**`Memberof`**

INopeDispatcher

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `pattern` | `string` | Pattern to query the provided type. |
| `type` | ``"instances"`` \| ``"services"`` \| ``"properties"`` \| ``"events"`` | Type which should be querried |

#### Returns

`string`[]

List of the matching items.

#### Defined in

[lib/types/nope/nopeDispatcher.interface.ts:170](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDispatcher.interface.ts#L170)

___

### subscribeToEvent

▸ **subscribeToEvent**<`T`\>(`event`, `subscription`): [`INopeObserver`](../wiki/eventEmitter.INopeObserver)

Helper to subscribe to specific events.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `unknown` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `event` | `string` | Name of the relevant event |
| `subscription` | [`IEventCallback`](../wiki/eventEmitter#ieventcallback)<`T`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> | the Callback to use. |

#### Returns

[`INopeObserver`](../wiki/eventEmitter.INopeObserver)

#### Defined in

[lib/types/nope/nopeDispatcher.interface.ts:145](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDispatcher.interface.ts#L145)

___

### toDescription

▸ **toDescription**(): { `bridge`: { `connected`: `boolean` ; `layers`: { `considerConnection`: `boolean` ; `forwardData`: `boolean` ; `id`: `string` ; `receivesOwnMessages`: `boolean`  }[]  } ; `connectivityManager`: { `dispatchers`: `string`[]  } ; `dataDistributor`: { `data`: `any` ; `publishers`: { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[] ; `subscribers`: { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[]  } ; `eventDistributor`: { `publishers`: { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[] ; `subscribers`: { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[]  } ; `instanceManager`: { `constructors`: { `all`: `string`[] ; `internal`: `string`[]  } ; `instances`: { `all`: [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)[] ; `internal`: `string`[]  }  } ; `ready`: `boolean` ; `rpcManager`: { `services`: { `all`: [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\>[] ; `internal`: { `func`: (...`args`: `any`[]) => `Promise`<`any`\> ; `options`: [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\>  }[]  } ; `task`: { `executing`: `string`[] ; `requested`: { `id`: `string` ; `service`: `string` ; `target`: `string` ; `timeout`: `any`  }[]  }  }  } & [`INopeStatusInfo`](../wiki/types.nope.INopeStatusInfo)

#### Returns

{ `bridge`: { `connected`: `boolean` ; `layers`: { `considerConnection`: `boolean` ; `forwardData`: `boolean` ; `id`: `string` ; `receivesOwnMessages`: `boolean`  }[]  } ; `connectivityManager`: { `dispatchers`: `string`[]  } ; `dataDistributor`: { `data`: `any` ; `publishers`: { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[] ; `subscribers`: { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[]  } ; `eventDistributor`: { `publishers`: { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[] ; `subscribers`: { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[]  } ; `instanceManager`: { `constructors`: { `all`: `string`[] ; `internal`: `string`[]  } ; `instances`: { `all`: [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)[] ; `internal`: `string`[]  }  } ; `ready`: `boolean` ; `rpcManager`: { `services`: { `all`: [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\>[] ; `internal`: { `func`: (...`args`: `any`[]) => `Promise`<`any`\> ; `options`: [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\>  }[]  } ; `task`: { `executing`: `string`[] ; `requested`: { `id`: `string` ; `service`: `string` ; `target`: `string` ; `timeout`: `any`  }[]  }  }  } & [`INopeStatusInfo`](../wiki/types.nope.INopeStatusInfo)

#### Inherited from

[INopeCore](../wiki/types.nope.INopeCore).[toDescription](../wiki/types.nope.INopeCore#todescription)

#### Defined in

[lib/types/nope/nopeCore.interface.ts:110](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCore.interface.ts#L110)
