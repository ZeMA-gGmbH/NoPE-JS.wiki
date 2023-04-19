# Interface: INopeRpcManager<T\>

[dispatcher](../wiki/dispatcher).[rpcManager](../wiki/dispatcher.rpcManager).INopeRpcManager

The `rpcManager` is essentially a service registry.

#### Service Registry

A service registry is a tool used to store and manage information about available services in a distributed system. It is an important
component of microservices architectures, where applications are divided into smaller, independent services that communicate over the network.

A service registry serves as a central repository for metadata about each service, including its address, port number, protocol, and API
version. When a service is started, it registers with the service registry, and when it is stopped, it is removed from it.

Other services in the architecture can then query the Service Registry to find out which services are available and how they can
communicate. This reduces the complexity of managing distributed systems and improves scalability and flexibility

#### Service Broker

A broker in the services world refers to a software tool or mechanism that acts as an intermediary between different services or applications.
A broker is typically used in a service-oriented architecture (SOA) to facilitate and manage interaction and communication between different services.

A broker provides various functions, such as message routing and transformation, monitoring, and security management. The broker can also
perform tasks such as caching messages and routing requests to the most appropriate service.

In an SOA environment, applications or services may communicate using different protocols and transports, and the broker acts as an intermediary
to ensure that messages are exchanged correctly and reliably between the different systems. The broker can also help improve the scalability
and flexibility of services by providing centralized control and management of service interactions.

#### Implementation of a service registry and broker in `NoPE` by the `rpcManager`.

A service in `NoPE` is defined by an `id`. This usually corresponds to a name with which the service is to be addressed.

In order to implement the required functionalities of a service registry, the `rpcManager` has the following methods and attributes:
- `registerService`: This can be used to register services. These are then made available to all participants of the NoPE network.
- `unregisterService`: This can be used to remove services from the network.
- The `services` property provides an overview of which services are available (including frequency and their parameters and description).
- The `serviceExists` method can be used to test whether the service is available.
- `performCall` execute a service. All relevant communications are mapped by the `rpcManager`. The user does not know which runtime provides the service.
   - The execution leads to a so called `task` which can be aborted by `cancelTask`. This leads to an exception at the calling unit.
   - If several service providers (NoPE-Runtime) are able to execute the service, the provider can be selected via a callback. For this purpose there are predefined `selectors`
       - `master` (see `connectivityManager`) the master must execute the process
       - `first`: any provider executes the serives (the first in the list)
       - `dispatcher`: a specific dispatcher must run the service (defined by its id)
       - `host`: a dispatcher on the defined host.
       - `cpu-usage`: the dispatcher with the least CPU usage
       - `free-ram`: The dispatcher with the lowest RAM usage
 - services with `callbacks` can also be hosted via a plugin

**`Author`**

M.Karkowski

**`Export`**

INopeRpcManager

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`IServiceOptions`](../wiki/modules.IServiceOptions) = [`IServiceOptions`](../wiki/modules.IServiceOptions) |

## Implemented by

- [`NopeRpcManager`](../wiki/dispatcher.rpcManager.NopeRpcManager)

## Table of contents

### Properties

- [methodInterface](../wiki/dispatcher.rpcManager.INopeRpcManager#methodinterface)
- [methodInterfaceWithOptions](../wiki/dispatcher.rpcManager.INopeRpcManager#methodinterfacewithoptions)
- [onCancelTask](../wiki/dispatcher.rpcManager.INopeRpcManager#oncanceltask)
- [ready](../wiki/dispatcher.rpcManager.INopeRpcManager#ready)
- [services](../wiki/dispatcher.rpcManager.INopeRpcManager#services)

### Methods

- [cancelRunningTasksOfDispatcher](../wiki/dispatcher.rpcManager.INopeRpcManager#cancelrunningtasksofdispatcher)
- [cancelRunningTasksOfService](../wiki/dispatcher.rpcManager.INopeRpcManager#cancelrunningtasksofservice)
- [cancelTask](../wiki/dispatcher.rpcManager.INopeRpcManager#canceltask)
- [clearTasks](../wiki/dispatcher.rpcManager.INopeRpcManager#cleartasks)
- [dispose](../wiki/dispatcher.rpcManager.INopeRpcManager#dispose)
- [isProviding](../wiki/dispatcher.rpcManager.INopeRpcManager#isproviding)
- [performCall](../wiki/dispatcher.rpcManager.INopeRpcManager#performcall)
- [registerService](../wiki/dispatcher.rpcManager.INopeRpcManager#registerservice)
- [removeDispatcher](../wiki/dispatcher.rpcManager.INopeRpcManager#removedispatcher)
- [reset](../wiki/dispatcher.rpcManager.INopeRpcManager#reset)
- [serviceExists](../wiki/dispatcher.rpcManager.INopeRpcManager#serviceexists)
- [toDescription](../wiki/dispatcher.rpcManager.INopeRpcManager#todescription)
- [unregisterAll](../wiki/dispatcher.rpcManager.INopeRpcManager#unregisterall)
- [unregisterService](../wiki/dispatcher.rpcManager.INopeRpcManager#unregisterservice)
- [updateDispatcher](../wiki/dispatcher.rpcManager.INopeRpcManager#updatedispatcher)

## Properties

### methodInterface

• **methodInterface**: `Object`

A Proxy to the provided Methods (without the Options)

**`Author`**

M.Karkowski

**`Memberof`**

INopeRpcManager

#### Index signature

▪ [index: `string`]: <T\>(...`args`: `any`) => [`INopePromise`](../wiki/promises.INopePromise)<`T`\>

#### Defined in

[lib/types/nope/nopeRpcManager.interface.ts:145](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeRpcManager.interface.ts#L145)

___

### methodInterfaceWithOptions

• **methodInterfaceWithOptions**: `Object`

A Proxy to the provided Methods (including the Options)

**`Author`**

M.Karkowski

**`Memberof`**

INopeRpcManager

#### Index signature

▪ [index: `string`]: <T\>(`options`: [`ICallOptions`](../wiki/types.nope.ICallOptions), ...`args`: `any`) => [`INopePromise`](../wiki/promises.INopePromise)<`T`\>

#### Defined in

[lib/types/nope/nopeRpcManager.interface.ts:135](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeRpcManager.interface.ts#L135)

___

### onCancelTask

• **onCancelTask**: [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<[`ITaskCancelationMsg`](../wiki/types.nope#itaskcancelationmsg), [`ITaskCancelationMsg`](../wiki/types.nope#itaskcancelationmsg), [`ITaskCancelationMsg`](../wiki/types.nope#itaskcancelationmsg), [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

Event, which is fired, if a task has been canceled.
this is called after a the method.

**`Author`**

M.Karkowski

**`Memberof`**

INopeRpcManager

#### Defined in

[lib/types/nope/nopeRpcManager.interface.ts:155](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeRpcManager.interface.ts#L155)

___

### ready

• **ready**: [`INopeObservable`](../wiki/observables.INopeObservable)<`boolean`, `boolean`, `boolean`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

Flag, to show, that the System is ready

**`Author`**

M.Karkowski

**`Memberof`**

INopeRpcManager

#### Defined in

[lib/types/nope/nopeRpcManager.interface.ts:127](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeRpcManager.interface.ts#L127)

___

### services

• **services**: [`IMapBasedMergeData`](../wiki/types.nope.IMapBasedMergeData)<`string`, [`IAvailableServicesMsg`](../wiki/types.nope.IAvailableServicesMsg), `string`, `T`\>

Element showing the available services.

OriginalKey = Dispatcher ID (string);
OriginalValue = Original Message (IAvailableServicesMsg);
ExtractedKey = Function ID (string);
ExtractedValue = FunctionOptions (T);

**`Author`**

M.Karkowski

**`Memberof`**

INopeRpcManager

#### Defined in

[lib/types/nope/nopeRpcManager.interface.ts:169](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeRpcManager.interface.ts#L169)

## Methods

### cancelRunningTasksOfDispatcher

▸ **cancelRunningTasksOfDispatcher**(`dispatcher`, `reason`): `void`

cancel all Tasks of the given dispatcher. If the Dispatcher isnt present,
an error is raised

**`Author`**

M.Karkowski

**`Memberof`**

INopeRpcManager

#### Parameters

| Name | Type |
| :------ | :------ |
| `dispatcher` | `string` |
| `reason` | `Error` |

#### Returns

`void`

#### Defined in

[lib/types/nope/nopeRpcManager.interface.ts:225](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeRpcManager.interface.ts#L225)

___

### cancelRunningTasksOfService

▸ **cancelRunningTasksOfService**(`serviceName`, `reason`): `void`

**`Author`**

M.Karkowski

**`Memberof`**

INopeRpcManager

#### Parameters

| Name | Type |
| :------ | :------ |
| `serviceName` | `string` |
| `reason` | `Error` |

#### Returns

`void`

#### Defined in

[lib/types/nope/nopeRpcManager.interface.ts:214](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeRpcManager.interface.ts#L214)

___

### cancelTask

▸ **cancelTask**(`taskId`, `reason`, `quiet?`): `Promise`<`boolean`\>

Function to cancel the given Task

**`Author`**

M.Karkowski

**`Memberof`**

INopeRpcManager

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `taskId` | `string` | The ID of the Task |
| `reason` | `Error` | The Reason to Cancel the Task |
| `quiet?` | `boolean` | Disables Log or not. |

#### Returns

`Promise`<`boolean`\>

#### Defined in

[lib/types/nope/nopeRpcManager.interface.ts:204](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeRpcManager.interface.ts#L204)

___

### clearTasks

▸ **clearTasks**(): `void`

Clear all Tasks.

**`Author`**

M.Karkowski

**`Memberof`**

INopeRpcManager

#### Returns

`void`

#### Defined in

[lib/types/nope/nopeRpcManager.interface.ts:313](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeRpcManager.interface.ts#L313)

___

### dispose

▸ **dispose**(): `Promise`<`void`\>

Disposes the StatusManager and thereby,

**`Author`**

M.Karkowski

**`Memberof`**

INopeRpcManager

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/types/nope/nopeRpcManager.interface.ts:339](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeRpcManager.interface.ts#L339)

___

### isProviding

▸ **isProviding**(`id`): `boolean`

Simple checker, to test, if this rpc-mananger is providing a service with the given id.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `string` | The id of the service, which is used during registration |

#### Returns

`boolean`

The result

#### Defined in

[lib/types/nope/nopeRpcManager.interface.ts:243](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeRpcManager.interface.ts#L243)

___

### performCall

▸ **performCall**<`T`\>(`serviceName`, `params`, `options?`): [`INopePromise`](../wiki/promises.INopePromise)<`T`, `any`\>

`performCall` execute a service. All relevant communications are mapped by the `rpcManager`. The user does not know which runtime provides the service.
   - The execution leads to a so called `task` which can be aborted by `cancelTask`. This leads to an exception at the calling unit.
   - If several service providers (NoPE-Runtime) are able to execute the service, the provider can be selected via a callback. For this purpose there are predefined `selectors`
       - `master` (see `connectivityManager`) the master must execute the process
       - `first`: any provider executes the serives (the first in the list)
       - `dispatcher`: a specific dispatcher must run the service (defined by its id)
       - `host`: a dispatcher on the defined host.
       - `cpu-usage`: the dispatcher with the least CPU usage
       - `free-ram`: The dispatcher with the lowest RAM usage

**`Author`**

M.Karkowski

**`Memberof`**

INopeRpcManager

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `serviceName` | `string` \| `string`[] | The name of the service. If a list is provided, all services will be called at the same time using the same parameters |
| `params` | `unknown`[] | Parameters |
| `options?` | [`ValidCallOptions`](../wiki/types.nope#validcalloptions) \| [`ValidCallOptions`](../wiki/types.nope#validcalloptions)[] |  |

#### Returns

[`INopePromise`](../wiki/promises.INopePromise)<`T`, `any`\>

{INopePromise<T>}

#### Defined in

[lib/types/nope/nopeRpcManager.interface.ts:301](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeRpcManager.interface.ts#L301)

___

### registerService

▸ **registerService**<`T`\>(`func`, `options`): (...`args`: `any`[]) => `Promise`<`T`\>

Registers a function

**`Author`**

M.Karkowski

**`Memberof`**

INopeRpcManager

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `func` | (...`args`: `any`[]) => `Promise`<`T`\> |
| `options` | { `addNopeServiceIdPrefix?`: `boolean`  } & [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\> |

#### Returns

`fn`

{(...args) => Promise<T>}

▸ (`...args`): `Promise`<`T`\>

Registers a function

**`Author`**

M.Karkowski

**`Memberof`**

INopeRpcManager

##### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | `any`[] |

##### Returns

`Promise`<`T`\>

{(...args) => Promise<T>}

#### Defined in

[lib/types/nope/nopeRpcManager.interface.ts:262](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeRpcManager.interface.ts#L262)

___

### removeDispatcher

▸ **removeDispatcher**(`dispatcher`): `void`

Function, that must be called if a dispatcher is is gone. This might be the
case on slow connections or an a triggered disconnect.

**`Author`**

M.Karkowski

**`Memberof`**

INopeRpcManager

#### Parameters

| Name | Type |
| :------ | :------ |
| `dispatcher` | `string` |

#### Returns

`void`

#### Defined in

[lib/types/nope/nopeRpcManager.interface.ts:184](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeRpcManager.interface.ts#L184)

___

### reset

▸ **reset**(): `void`

Resets the RPC Manager. This clears all running tasks and unregisters all callbacks

**`Author`**

M.Karkowski

**`Memberof`**

INopeRpcManager

#### Returns

`void`

#### Defined in

[lib/types/nope/nopeRpcManager.interface.ts:329](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeRpcManager.interface.ts#L329)

___

### serviceExists

▸ **serviceExists**(`id`): `boolean`

Simple helper to find the existing Services

**`Author`**

M.Karkowski

**`Memberof`**

INopeRpcManager

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `string` | The id of the service, which is used during registration |

#### Returns

`boolean`

The result

#### Defined in

[lib/types/nope/nopeRpcManager.interface.ts:235](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeRpcManager.interface.ts#L235)

___

### toDescription

▸ **toDescription**(): `Object`

Description of a RPC-Manager

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `services` | { `all`: `T`[] ; `internal`: { `func`: (...`args`: `any`[]) => `Promise`<`any`\> ; `options`: `T`  }[]  } |
| `services.all` | `T`[] |
| `services.internal` | { `func`: (...`args`: `any`[]) => `Promise`<`any`\> ; `options`: `T`  }[] |
| `task` | { `executing`: `string`[] ; `requested`: { `id`: `string` ; `service`: `string` ; `target`: `string` ; `timeout`: `any`  }[]  } |
| `task.executing` | `string`[] |
| `task.requested` | { `id`: `string` ; `service`: `string` ; `target`: `string` ; `timeout`: `any`  }[] |

#### Defined in

[lib/types/nope/nopeRpcManager.interface.ts:344](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeRpcManager.interface.ts#L344)

___

### unregisterAll

▸ **unregisterAll**(): `void`

Unregisters all registered Callbacks

**`Author`**

M.Karkowski

**`Memberof`**

INopeRpcManager

#### Returns

`void`

#### Defined in

[lib/types/nope/nopeRpcManager.interface.ts:321](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeRpcManager.interface.ts#L321)

___

### unregisterService

▸ **unregisterService**(`func`): `Promise`<`boolean`\>

Helper to unregister an callback.

**`Author`**

M.Karkowski

**`Memberof`**

INopeRpcManager

#### Parameters

| Name | Type |
| :------ | :------ |
| `func` | `string` \| (...`args`: `any`[]) => `any` |

#### Returns

`Promise`<`boolean`\>

Success of the Operation

#### Defined in

[lib/types/nope/nopeRpcManager.interface.ts:277](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeRpcManager.interface.ts#L277)

___

### updateDispatcher

▸ **updateDispatcher**(`dispatcher`): `void`

Function, that must be called, to update the available dispatchers.

**`Author`**

M.Karkowski

**`Memberof`**

INopeRpcManager

#### Parameters

| Name | Type |
| :------ | :------ |
| `dispatcher` | [`IAvailableServicesMsg`](../wiki/types.nope.IAvailableServicesMsg) |

#### Returns

`void`

#### Defined in

[lib/types/nope/nopeRpcManager.interface.ts:193](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeRpcManager.interface.ts#L193)
