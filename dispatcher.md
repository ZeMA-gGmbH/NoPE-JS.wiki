# Namespace: dispatcher

**`Author`**

Martin Karkowski

**`Email`**

m.karkowski@zema.de
# NoPE - Dispatcher

The NoPE-Dispatcher is designed as Layer between the different Modules / Dispatchers. They allow distributed computing or just a simple ***Service oriented Architecture*** (*SOA*). A dispatcher is used to link the modules, share data and events and provide a remote procedure call (rpc) interface.

## Building Blocks of a Dispatcher:

| element | description |
|-|-|
| `connectivityManager`: [connectivityManager](../wiki/dispatcher.connectivityManager) | establishes a connection to other dispatchers and manages the status of the remotely connected dispatchers. It checks their health and removes dead dispatchers. |
| `eventDistributor`: [PubSubSystem](../wiki/pubSub.PubSubSystem) | shares events accross the network (or internally). You can use this element to listen for specific events. The subscription to those events allows `mqtt`-patterns. Additionaly, you are allowed to emit event on specific topics, or pattern based topics |
| `dataDistributor`: [DataPubSubSystem](../wiki/pubSub.DataPubSubSystem) | shares data accross the network (or internally). In comperisson to events, data is persistent and is available all the time. You can use this sub-module to listen for specific data-changes (install data-hooks), pull specific data or push data. You can pull / push data using a `mqtt`-pattern based path. |
| `rpcManager`: [rpcManager](../wiki/dispatcher.rpcManager) | Used to perform `remote procedure calls` (see [here](https://de.wikipedia.org/wiki/Remote_Procedure_Call)). The manager keeps track of the available services. You must use the sub-module to register/unregister (new) services. |
| `instanceManager`: [instanceManager](../wiki/dispatcher.instanceManager) | Used to create/dispose (remote) instances. The manager keeps track of the available instances in the network, allows to create `wrappers` for those instances. You must use the sub-module to register/unregister (new) instances. To allow the system to provide a service for creating instances of as specific type, you can provide a generator and provide it as `service`. |

## Create a Dispatcher

To start exploring the capabilities of the dispatcher we will firstly create a dispatcher with the code below:

```javascript
// First lets install nope using npm
const nope = require("../dist-nodejs/index.nodejs")

// Lets create our dispatcher
const dispatcher = nope.dispatcher.getDispatcher({
   // We will use the event layer (which just runs internally)
   communicator: nope.getLayer("event"),

   // We will adapt the timings (normally, we send a hartbeat and check for dead dispatchers)
   timings: {

     // Interval for the alive message given in [ms]. If "0" is provided,
     // no alive messages are provided
     sendAliveInterval: 0,

     // Interval, to check the other dispatcher for being slow, dead, etc..
     // should be lager then the "sendAliveInterval". The value is given in [ms]
     // If "0" is provided, no alive messages are provided
     checkInterval: 0

   }
});
```

## Settings for creating:

The relevant Settings are described by the [INopeDispatcherOptions](../wiki/dispatcher#inopedispatcheroptions). This options allows to define:
  * the communication bridge. (use `getLayer` to receive a bridge with the specified layer)
  * define a specific `id`
  * provide a logger (otherwise the dispatcher wont log anything)
  * define the timings for `heartbeats` and `checks` (see [INopeINopeConnectivityTimeOptions](../wiki/dispatcher.connectivityManager#inopeinopeconnectivitytimeoptions) for more details)
  * a `defaultSelector` which is used as selector for a service provide

## Playing with the dispatcher:

To play with a dispatcher, you can use the `nope-js` repl tool. this tool creates a `dispatcher` and you are able to interact with the dispatcher in an interactive console.

## Table of contents

### References

- [IexportAsNopeServiceParameters](../wiki/dispatcher#iexportasnopeserviceparameters)
- [exportAsNopeService](../wiki/dispatcher#exportasnopeservice)
- [nopeEmitter](../wiki/dispatcher#nopeemitter)
- [nopeMethod](../wiki/dispatcher#nopemethod)
- [nopeProperty](../wiki/dispatcher#nopeproperty)

### Namespaces

- [baseServices](../wiki/dispatcher.baseServices)
- [connectivityManager](../wiki/dispatcher.connectivityManager)
- [instanceManager](../wiki/dispatcher.instanceManager)
- [rpcManager](../wiki/dispatcher.rpcManager)

### Interfaces

- [IDispatcherConstructor](../wiki/dispatcher.IDispatcherConstructor)
- [IHostOverview](../wiki/dispatcher.IHostOverview)
- [INopeDispatcher](../wiki/dispatcher.INopeDispatcher)

### Type Aliases

- [IGenerateInstanceCallback](../wiki/dispatcher#igenerateinstancecallback)
- [IGenerateRemoteInstanceCallback](../wiki/dispatcher#igenerateremoteinstancecallback)
- [IGenerateRemoteInstanceForOtherDispatcherCallback](../wiki/dispatcher#igenerateremoteinstanceforotherdispatchercallback)
- [INopeDispatcherOptions](../wiki/dispatcher#inopedispatcheroptions)
- [IValidPromise](../wiki/dispatcher#ivalidpromise)

### Functions

- [getDispatcher](../wiki/dispatcher#getdispatcher)

## References

### IexportAsNopeServiceParameters

Re-exports [IexportAsNopeServiceParameters](../wiki/decorators#iexportasnopeserviceparameters)

___

### exportAsNopeService

Re-exports [exportAsNopeService](../wiki/decorators#exportasnopeservice)

___

### nopeEmitter

Re-exports [nopeEmitter](../wiki/decorators#nopeemitter)

___

### nopeMethod

Re-exports [nopeMethod](../wiki/decorators#nopemethod)

___

### nopeProperty

Re-exports [nopeProperty](../wiki/decorators#nopeproperty)

## Type Aliases

### IGenerateInstanceCallback

Ƭ **IGenerateInstanceCallback**<`I`\>: () => `Promise`<`I`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `I` | extends [`INopeModule`](../wiki/modules.INopeModule) |

#### Type declaration

▸ (): `Promise`<`I`\>

##### Returns

`Promise`<`I`\>

#### Defined in

[lib/types/nope/nopeDispatcher.interface.ts:27](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDispatcher.interface.ts#L27)

___

### IGenerateRemoteInstanceCallback

Ƭ **IGenerateRemoteInstanceCallback**<`I`\>: (`dispatcher`: [`INopeDispatcher`](../wiki/dispatcher.INopeDispatcher), `description`: [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription), ...`args`: `any`) => `Promise`<`I`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `I` | extends [`INopeModule`](../wiki/modules.INopeModule) |

#### Type declaration

▸ (`dispatcher`, `description`, `...args`): `Promise`<`I`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `dispatcher` | [`INopeDispatcher`](../wiki/dispatcher.INopeDispatcher) |
| `description` | [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription) |
| `...args` | `any` |

##### Returns

`Promise`<`I`\>

#### Defined in

[lib/types/nope/nopeDispatcher.interface.ts:28](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDispatcher.interface.ts#L28)

___

### IGenerateRemoteInstanceForOtherDispatcherCallback

Ƭ **IGenerateRemoteInstanceForOtherDispatcherCallback**<`I`\>: (`dispatcher`: [`INopeDispatcher`](../wiki/dispatcher.INopeDispatcher), `identifier`: `string`, ...`args`: `any`) => `Promise`<`I`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `I` | extends [`INopeModule`](../wiki/modules.INopeModule) |

#### Type declaration

▸ (`dispatcher`, `identifier`, `...args`): `Promise`<`I`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `dispatcher` | [`INopeDispatcher`](../wiki/dispatcher.INopeDispatcher) |
| `identifier` | `string` |
| `...args` | `any` |

##### Returns

`Promise`<`I`\>

#### Defined in

[lib/types/nope/nopeDispatcher.interface.ts:33](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDispatcher.interface.ts#L33)

___

### INopeDispatcherOptions

Ƭ **INopeDispatcherOptions**: { `defaultSelector?`: [`ValidDefaultSelectors`](../wiki/dispatcher.rpcManager#validdefaultselectors-1) ; `forceUsingSelectors?`: `boolean` ; `forceUsingValidVarNames?`: `boolean` ; `id?`: `string` ; `useExportedServices?`: `boolean`  } & [`INopeINopeConnectivityOptions`](../wiki/dispatcher.connectivityManager#inopeinopeconnectivityoptions)

#### Defined in

[lib/types/nope/nopeDispatcher.interface.ts:39](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDispatcher.interface.ts#L39)

___

### IValidPromise

Ƭ **IValidPromise**<`T`\>: `Promise`<`T`\> \| [`INopePromise`](../wiki/promises.INopePromise)<`T`\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Defined in

[lib/types/nope/nopeDispatcher.interface.ts:37](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDispatcher.interface.ts#L37)

## Functions

### getDispatcher

▸ **getDispatcher**(`dispatcherOptions`, `options?`): [`INopeDispatcher`](../wiki/dispatcher.INopeDispatcher)

Helper to get a Dispatcher.

```typescript
// Create a communication layer:
const communicator = getLayer("event");
// Now create the Dispatcher.
const dispatcher = getDispatcher({communicator});
```

**`Export`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `dispatcherOptions` | [`INopeDispatcherOptions`](../wiki/dispatcher#inopedispatcheroptions) | The options, that will be used for the dispatcher. |
| `options?` | `TAdditionalOptions` | Options. You can provide a different Dispatcher-Class; Controll the scope (Singleton or not.) and define wehter the Base-Services should be added etc. see TAdditionalOptions |

#### Returns

[`INopeDispatcher`](../wiki/dispatcher.INopeDispatcher)

The dispatcher.

#### Defined in

[lib/dispatcher/getDispatcher.ts:57](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/getDispatcher.ts#L57)
