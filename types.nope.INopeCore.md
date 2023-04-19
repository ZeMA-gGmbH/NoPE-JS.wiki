# Interface: INopeCore

[types](../wiki/types).[nope](../wiki/types.nope).INopeCore

The Core Of NoPE

**`Author`**

M.Karkowski

**`Export`**

INopeCore

## Hierarchy

- **`INopeCore`**

  ↳ [`INopeDispatcher`](../wiki/dispatcher.INopeDispatcher)

## Properties

### communicator

 `Readonly` **communicator**: [`ICommunicationBridge`](../wiki/types.nope.ICommunicationBridge)

The Communicator which is used

**`Author`**

M.Karkowski

**`Memberof`**

INopeCore

___

### connectivityManager

 `Readonly` **connectivityManager**: [`INopeConnectivityManager`](../wiki/dispatcher.connectivityManager.INopeConnectivityManager)

System to manage the connectitivy of other dispatchers.

**`Author`**

M.Karkowski

**`Memberof`**

INopeCore

___

### dataDistributor

 `Readonly` **dataDistributor**: [`IDataPubSubSystem`](../wiki/types.nope.IDataPubSubSystem)<[`ITopicSetContentOptions`](../wiki/types.nope.ITopicSetContentOptions), [`INopeObservable`](../wiki/observables.INopeObservable)<`unknown`, `unknown`, `unknown`, [`ITopicSetContentOptions`](../wiki/types.nope.ITopicSetContentOptions)\>, [`INopeTopicWithDirectAccess`](../wiki/types.nope#inopetopicwithdirectaccess)<`any`, `any`, `any`\>\>

Pub-Sub-System to share the properties and their sub
properties acorss the entire network.

**`Author`**

M.Karkowski

**`Memberof`**

INopeCore

___

### disposing

 **disposing**: `boolean`

A Flag, that indicates, that the core is disposing.

**`Author`**

M.Karkowski

**`Memberof`**

INopeCore

___

### eventDistributor

 `Readonly` **eventDistributor**: [`IPubSubSystem`](../wiki/types.nope.IPubSubSystem)<[`ITopicSetContentOptions`](../wiki/types.nope.ITopicSetContentOptions), [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`unknown`, `unknown`, `unknown`, [`ITopicSetContentOptions`](../wiki/types.nope.ITopicSetContentOptions)\>, [`INopeTopic`](../wiki/types.nope#inopetopic)<`any`, `any`, `any`\>\>

Pub-Sub-System to share the events across the system.
Events wont retain after they have been fired. You can
just subscribe to events.

**`Author`**

M.Karkowski

**`Memberof`**

INopeCore

___

### id

 `Readonly` **id**: `string`

ID of the Dispatcher

**`Memberof`**

INopeCore

___

### instanceManager

 `Readonly` **instanceManager**: [`INopeInstanceManager`](../wiki/types.nope.INopeInstanceManager)

A Manager, which is capable of creating instance on different Managers in the Network.

**`Author`**

M.Karkowski

**`Memberof`**

INopeCore

___

### ready

 `Readonly` **ready**: [`INopeObservable`](../wiki/observables.INopeObservable)<`boolean`, `boolean`, `boolean`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

Flag showing, that the system is ready.

**`Author`**

M.Karkowski

**`Memberof`**

INopeCore

___

### rpcManager

 `Readonly` **rpcManager**: [`INopeRpcManager`](../wiki/dispatcher.rpcManager.INopeRpcManager)<[`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\>\>

Manager to execute and perform different

**`Author`**

M.Karkowski

**`Memberof`**

INopeCore

## Methods

### toDescription

**toDescription**(): { `bridge`: { `connected`: `boolean` ; `layers`: { `considerConnection`: `boolean` ; `forwardData`: `boolean` ; `id`: `string` ; `receivesOwnMessages`: `boolean`  }[]  } ; `connectivityManager`: { `dispatchers`: `string`[]  } ; `dataDistributor`: { `data`: `any` ; `publishers`: { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[] ; `subscribers`: { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[]  } ; `eventDistributor`: { `publishers`: { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[] ; `subscribers`: { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[]  } ; `instanceManager`: { `constructors`: { `all`: `string`[] ; `internal`: `string`[]  } ; `instances`: { `all`: [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)[] ; `internal`: `string`[]  }  } ; `ready`: `boolean` ; `rpcManager`: { `services`: { `all`: [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\>[] ; `internal`: { `func`: (...`args`: `any`[]) => `Promise`<`any`\> ; `options`: [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\>  }[]  } ; `task`: { `executing`: `string`[] ; `requested`: { `id`: `string` ; `service`: `string` ; `target`: `string` ; `timeout`: `any`  }[]  }  }  } & [`INopeStatusInfo`](../wiki/types.nope.INopeStatusInfo)

#### Returns

{ `bridge`: { `connected`: `boolean` ; `layers`: { `considerConnection`: `boolean` ; `forwardData`: `boolean` ; `id`: `string` ; `receivesOwnMessages`: `boolean`  }[]  } ; `connectivityManager`: { `dispatchers`: `string`[]  } ; `dataDistributor`: { `data`: `any` ; `publishers`: { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[] ; `subscribers`: { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[]  } ; `eventDistributor`: { `publishers`: { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[] ; `subscribers`: { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[]  } ; `instanceManager`: { `constructors`: { `all`: `string`[] ; `internal`: `string`[]  } ; `instances`: { `all`: [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)[] ; `internal`: `string`[]  }  } ; `ready`: `boolean` ; `rpcManager`: { `services`: { `all`: [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\>[] ; `internal`: { `func`: (...`args`: `any`[]) => `Promise`<`any`\> ; `options`: [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\>  }[]  } ; `task`: { `executing`: `string`[] ; `requested`: { `id`: `string` ; `service`: `string` ; `target`: `string` ; `timeout`: `any`  }[]  }  }  } & [`INopeStatusInfo`](../wiki/types.nope.INopeStatusInfo)
