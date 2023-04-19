# Class: NopeRpcManager<T\>

[dispatcher](../wiki/dispatcher).[rpcManager](../wiki/dispatcher.rpcManager).NopeRpcManager

A Dispatcher to perform a function on a Remote
Dispatcher. Therefore a Task is created and forwarded
to the remote.

For a detailled description please checkout [INopeRpcManager](../wiki/dispatcher.rpcManager.INopeRpcManager)

**`Export`**

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`IServiceOptions`](../wiki/modules.IServiceOptions) = [`IServiceOptions`](../wiki/modules.IServiceOptions) |

## Implements

- [`INopeRpcManager`](../wiki/dispatcher.rpcManager.INopeRpcManager)

## Table of contents

### Constructors

- [constructor](../wiki/dispatcher.rpcManager.NopeRpcManager#constructor)

### Properties

- [methodInterface](../wiki/dispatcher.rpcManager.NopeRpcManager#methodinterface)
- [methodInterfaceWithOptions](../wiki/dispatcher.rpcManager.NopeRpcManager#methodinterfacewithoptions)
- [onCancelTask](../wiki/dispatcher.rpcManager.NopeRpcManager#oncanceltask)
- [options](../wiki/dispatcher.rpcManager.NopeRpcManager#options)
- [ready](../wiki/dispatcher.rpcManager.NopeRpcManager#ready)
- [services](../wiki/dispatcher.rpcManager.NopeRpcManager#services)

### Methods

- [adaptServiceId](../wiki/dispatcher.rpcManager.NopeRpcManager#adaptserviceid)
- [cancelRequestedTasksOfDispatcher](../wiki/dispatcher.rpcManager.NopeRpcManager#cancelrequestedtasksofdispatcher)
- [cancelRunningTasksOfDispatcher](../wiki/dispatcher.rpcManager.NopeRpcManager#cancelrunningtasksofdispatcher)
- [cancelTask](../wiki/dispatcher.rpcManager.NopeRpcManager#canceltask)
- [clearTasks](../wiki/dispatcher.rpcManager.NopeRpcManager#cleartasks)
- [dispose](../wiki/dispatcher.rpcManager.NopeRpcManager#dispose)
- [isProviding](../wiki/dispatcher.rpcManager.NopeRpcManager#isproviding)
- [performCall](../wiki/dispatcher.rpcManager.NopeRpcManager#performcall)
- [registerService](../wiki/dispatcher.rpcManager.NopeRpcManager#registerservice)
- [removeDispatcher](../wiki/dispatcher.rpcManager.NopeRpcManager#removedispatcher)
- [reset](../wiki/dispatcher.rpcManager.NopeRpcManager#reset)
- [serviceExists](../wiki/dispatcher.rpcManager.NopeRpcManager#serviceexists)
- [toDescription](../wiki/dispatcher.rpcManager.NopeRpcManager#todescription)
- [unregisterAll](../wiki/dispatcher.rpcManager.NopeRpcManager#unregisterall)
- [unregisterService](../wiki/dispatcher.rpcManager.NopeRpcManager#unregisterservice)
- [updateDispatcher](../wiki/dispatcher.rpcManager.NopeRpcManager#updatedispatcher)

## Constructors

### constructor

• **new NopeRpcManager**<`T`\>(`options`, `_generateObservable`, `_defaultSelector`, `_id?`, `_connectivityManager?`)

Creates an instance of NopeRpcManager.

**`Memberof`**

performCall

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`, `T`\> = [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\> |

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `options` | [`INopeDispatcherOptions`](../wiki/dispatcher#inopedispatcheroptions) | `undefined` | The Options, used by the rpc-manager. |
| `_generateObservable` | <T\>() => [`INopeObservable`](../wiki/observables.INopeObservable)<`T`, `T`, `T`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> | `undefined` | helper to generate an nope observable. might be used to replace the default observable. |
| `_defaultSelector` | [`ValidSelectorFunction`](../wiki/dispatcher.rpcManager#validselectorfunction) | `undefined` | Default selector see [performCall](../wiki/dispatcher.rpcManager.INopeRpcManager#performcall) |
| `_id?` | `string` | `null` | A Provided a for the rpc-manager |
| `_connectivityManager?` | [`INopeConnectivityManager`](../wiki/dispatcher.connectivityManager.INopeConnectivityManager) | `null` | A [INopeConnectivityManager](../wiki/dispatcher.connectivityManager.INopeConnectivityManager) used to listen for new and dead dispatchers |

#### Defined in

[lib/dispatcher/RpcManager/NopeRpcManager.ts:203](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/RpcManager/NopeRpcManager.ts#L203)

## Properties

### methodInterface

• **methodInterface**: `Object`

Proxy for accessing the Methods. This proxy provides additional
options, which can be used to detail the calls.

**`Author`**

M.Karkowski

**`Memberof`**

NopeRpcManager

#### Index signature

▪ [index: `string`]: <T\>(...`args`: `any`) => [`INopePromise`](../wiki/promises.INopePromise)<`T`\>

#### Implementation of

[INopeRpcManager](../wiki/dispatcher.rpcManager.INopeRpcManager).[methodInterface](../wiki/dispatcher.rpcManager.INopeRpcManager#methodinterface)

#### Defined in

[lib/dispatcher/RpcManager/NopeRpcManager.ts:110](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/RpcManager/NopeRpcManager.ts#L110)

___

### methodInterfaceWithOptions

• **methodInterfaceWithOptions**: `Object`

Proxy for accessing the Methods. This proxy provides additional
options, which can be used to detail the calls.

**`Author`**

M.Karkowski

**`Memberof`**

NopeRpcManager

#### Index signature

▪ [index: `string`]: <T\>(`options`: `Partial`<[`ICallOptions`](../wiki/types.nope.ICallOptions)\>, ...`args`: `any`) => [`INopePromise`](../wiki/promises.INopePromise)<`T`\>

#### Implementation of

[INopeRpcManager](../wiki/dispatcher.rpcManager.INopeRpcManager).[methodInterfaceWithOptions](../wiki/dispatcher.rpcManager.INopeRpcManager#methodinterfacewithoptions)

#### Defined in

[lib/dispatcher/RpcManager/NopeRpcManager.ts:96](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/RpcManager/NopeRpcManager.ts#L96)

___

### onCancelTask

• `Readonly` **onCancelTask**: [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<[`ITaskCancelationMsg`](../wiki/types.nope#itaskcancelationmsg), [`ITaskCancelationMsg`](../wiki/types.nope#itaskcancelationmsg), [`ITaskCancelationMsg`](../wiki/types.nope#itaskcancelationmsg), [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

An event Emitter, which will be called when a task is getting
canceled.

**`Author`**

M.Karkowski

**`Memberof`**

NopeRpcManager

#### Implementation of

[INopeRpcManager](../wiki/dispatcher.rpcManager.INopeRpcManager).[onCancelTask](../wiki/dispatcher.rpcManager.INopeRpcManager#oncanceltask)

#### Defined in

[lib/dispatcher/RpcManager/NopeRpcManager.ts:141](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/RpcManager/NopeRpcManager.ts#L141)

___

### options

• **options**: [`INopeDispatcherOptions`](../wiki/dispatcher#inopedispatcheroptions)

The Options, used by the rpc-manager.

#### Defined in

[lib/dispatcher/RpcManager/NopeRpcManager.ts:204](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/RpcManager/NopeRpcManager.ts#L204)

___

### ready

• `Readonly` **ready**: [`INopeObservable`](../wiki/observables.INopeObservable)<`boolean`, `boolean`, `boolean`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

Flag to indicate, that the system is ready.

**`Author`**

M.Karkowski

**`Memberof`**

NopeRpcManager

#### Implementation of

[INopeRpcManager](../wiki/dispatcher.rpcManager.INopeRpcManager).[ready](../wiki/dispatcher.rpcManager.INopeRpcManager#ready)

#### Defined in

[lib/dispatcher/RpcManager/NopeRpcManager.ts:186](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/RpcManager/NopeRpcManager.ts#L186)

___

### services

• `Readonly` **services**: [`IMapBasedMergeData`](../wiki/types.nope.IMapBasedMergeData)<`string`, [`IAvailableServicesMsg`](../wiki/types.nope.IAvailableServicesMsg), `string`, `T`\>

Element showing the available services.
Its more or less a map, that maps the
services with their dispatchers.

OriginalKey = Dispatcher ID (string);
OriginalValue = Original Message (IAvailableServicesMsg);
ExtractedKey = Function ID (string);
ExtractedValue = FunctionOptions (T);

**`Author`**

M.Karkowski

**`Memberof`**

INopeRpcManager

#### Implementation of

[INopeRpcManager](../wiki/dispatcher.rpcManager.INopeRpcManager).[services](../wiki/dispatcher.rpcManager.INopeRpcManager#services)

#### Defined in

[lib/dispatcher/RpcManager/NopeRpcManager.ts:126](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/RpcManager/NopeRpcManager.ts#L126)

## Methods

### adaptServiceId

▸ **adaptServiceId**(`name`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

`string`

#### Defined in

[lib/dispatcher/RpcManager/NopeRpcManager.ts:780](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/RpcManager/NopeRpcManager.ts#L780)

___

### cancelRequestedTasksOfDispatcher

▸ **cancelRequestedTasksOfDispatcher**(`dispatcher`, `reason`): `Promise`<`void`\>

Helper to cancel all Tasks which have been requested by a Dispatcher.

**`Author`**

M.Karkowski

**`Memberof`**

NopeRpcManager

#### Parameters

| Name | Type |
| :------ | :------ |
| `dispatcher` | `string` |
| `reason` | `Error` |

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/dispatcher/RpcManager/NopeRpcManager.ts:674](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/RpcManager/NopeRpcManager.ts#L674)

___

### cancelRunningTasksOfDispatcher

▸ **cancelRunningTasksOfDispatcher**(`dispatcher`, `reason`): `Promise`<`void`\>

Cancels all Tasks of the given Dispatcher.
see [cancelTask](../wiki/dispatcher.rpcManager.NopeRpcManager#canceltask)

**`Author`**

M.Karkowski

**`Memberof`**

NopeRpcManager

#### Parameters

| Name | Type |
| :------ | :------ |
| `dispatcher` | `string` |
| `reason` | `Error` |

#### Returns

`Promise`<`void`\>

#### Implementation of

[INopeRpcManager](../wiki/dispatcher.rpcManager.INopeRpcManager).[cancelRunningTasksOfDispatcher](../wiki/dispatcher.rpcManager.INopeRpcManager#cancelrunningtasksofdispatcher)

#### Defined in

[lib/dispatcher/RpcManager/NopeRpcManager.ts:701](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/RpcManager/NopeRpcManager.ts#L701)

___

### cancelTask

▸ **cancelTask**(`taskId`, `reason`, `quiet?`): `Promise`<`boolean`\>

Function to cancel an indivual Task. This might be the case, if a
connection to a specific dispatcher is lost or might have a user-based reason.

**`Memberof`**

nopeDispatcher

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `taskId` | `string` | `undefined` | The Id of the Task. Which should be canceled. |
| `reason` | `Error` | `undefined` | The Reason, why the Task should be canceled (In general shoudl be something meaning full) |
| `quiet` | `boolean` | `false` | - |

#### Returns

`Promise`<`boolean`\>

Flag, that indicates, whether cancelation was sucessfull or not.

#### Implementation of

[INopeRpcManager](../wiki/dispatcher.rpcManager.INopeRpcManager).[cancelTask](../wiki/dispatcher.rpcManager.INopeRpcManager#canceltask)

#### Defined in

[lib/dispatcher/RpcManager/NopeRpcManager.ts:600](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/RpcManager/NopeRpcManager.ts#L600)

___

### clearTasks

▸ **clearTasks**(): `void`

Function to clear all pending tasks

**`Memberof`**

nopeDispatcher

#### Returns

`void`

#### Implementation of

[INopeRpcManager](../wiki/dispatcher.rpcManager.INopeRpcManager).[clearTasks](../wiki/dispatcher.rpcManager.INopeRpcManager#cleartasks)

#### Defined in

[lib/dispatcher/RpcManager/NopeRpcManager.ts:1074](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/RpcManager/NopeRpcManager.ts#L1074)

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

#### Implementation of

[INopeRpcManager](../wiki/dispatcher.rpcManager.INopeRpcManager).[dispose](../wiki/dispatcher.rpcManager.INopeRpcManager#dispose)

#### Defined in

[lib/dispatcher/RpcManager/NopeRpcManager.ts:1113](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/RpcManager/NopeRpcManager.ts#L1113)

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

#### Implementation of

[INopeRpcManager](../wiki/dispatcher.rpcManager.INopeRpcManager).[isProviding](../wiki/dispatcher.rpcManager.INopeRpcManager#isproviding)

#### Defined in

[lib/dispatcher/RpcManager/NopeRpcManager.ts:736](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/RpcManager/NopeRpcManager.ts#L736)

___

### performCall

▸ **performCall**<`T`\>(`serviceName`, `params`, `options?`): [`INopePromise`](../wiki/promises.INopePromise)<`T`, `any`\>

Function which is used to perform a call on the remote.
Please see [performCall](../wiki/dispatcher.rpcManager.INopeRpcManager#performcall) for more Info.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `serviceName` | `string` \| `string`[] |
| `params` | `unknown`[] |
| `options?` | [`ValidCallOptions`](../wiki/types.nope#validcalloptions) \| [`ValidCallOptions`](../wiki/types.nope#validcalloptions)[] |

#### Returns

[`INopePromise`](../wiki/promises.INopePromise)<`T`, `any`\>

#### Implementation of

[INopeRpcManager](../wiki/dispatcher.rpcManager.INopeRpcManager).[performCall](../wiki/dispatcher.rpcManager.INopeRpcManager#performcall)

#### Defined in

[lib/dispatcher/RpcManager/NopeRpcManager.ts:1042](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/RpcManager/NopeRpcManager.ts#L1042)

___

### registerService

▸ **registerService**(`func`, `options`): (...`args`: `any`[]) => `Promise`<`any`\>

Function to register a Function in the Dispatcher

**`Memberof`**

nopeDispatcher

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | (...`args`: `any`[]) => `Promise`<`any`\> | The function which should be called if a request is mapped to the Function. |
| `options` | { `addNopeServiceIdPrefix?`: `boolean`  } & `T` | Options to enhance the registered ID and enabling unregistering the Element after calling it. |

#### Returns

`fn`

{(...args) => Promise<any>} The registered Function

▸ (`...args`): `Promise`<`any`\>

Function to register a Function in the Dispatcher

**`Memberof`**

nopeDispatcher

##### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | `any`[] |

##### Returns

`Promise`<`any`\>

{(...args) => Promise<any>} The registered Function

#### Implementation of

[INopeRpcManager](../wiki/dispatcher.rpcManager.INopeRpcManager).[registerService](../wiki/dispatcher.rpcManager.INopeRpcManager#registerservice)

#### Defined in

[lib/dispatcher/RpcManager/NopeRpcManager.ts:800](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/RpcManager/NopeRpcManager.ts#L800)

___

### removeDispatcher

▸ **removeDispatcher**(`dispatcher`): `void`

Helper to remove a dispatcher. This leads to
closing all open task related to this dispatcher ->
Exceptions should be thrown. Additional, internal
task, requested by the dispatcher will be canceled.

**`Author`**

M.Karkowski

**`Memberof`**

NopeRpcManager

#### Parameters

| Name | Type |
| :------ | :------ |
| `dispatcher` | `string` |

#### Returns

`void`

#### Implementation of

[INopeRpcManager](../wiki/dispatcher.rpcManager.INopeRpcManager).[removeDispatcher](../wiki/dispatcher.rpcManager.INopeRpcManager#removedispatcher)

#### Defined in

[lib/dispatcher/RpcManager/NopeRpcManager.ts:570](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/RpcManager/NopeRpcManager.ts#L570)

___

### reset

▸ **reset**(): `void`

Function to reset the Dispatcher.

**`Memberof`**

nopeDispatcher

#### Returns

`void`

#### Implementation of

[INopeRpcManager](../wiki/dispatcher.rpcManager.INopeRpcManager).[reset](../wiki/dispatcher.rpcManager.INopeRpcManager#reset)

#### Defined in

[lib/dispatcher/RpcManager/NopeRpcManager.ts:1103](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/RpcManager/NopeRpcManager.ts#L1103)

___

### serviceExists

▸ **serviceExists**(`id`): `boolean`

Function to test if a specific Service exists.

**`Memberof`**

nopeDispatcher

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `string` | The Id of the Serivce |

#### Returns

`boolean`

The result of the Test. True if either local or remotly a service is known.

#### Implementation of

[INopeRpcManager](../wiki/dispatcher.rpcManager.INopeRpcManager).[serviceExists](../wiki/dispatcher.rpcManager.INopeRpcManager#serviceexists)

#### Defined in

[lib/dispatcher/RpcManager/NopeRpcManager.ts:726](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/RpcManager/NopeRpcManager.ts#L726)

___

### toDescription

▸ **toDescription**(): `Object`

Describes the Data.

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

#### Implementation of

[INopeRpcManager](../wiki/dispatcher.rpcManager.INopeRpcManager).[toDescription](../wiki/dispatcher.rpcManager.INopeRpcManager#todescription)

#### Defined in

[lib/dispatcher/RpcManager/NopeRpcManager.ts:1122](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/RpcManager/NopeRpcManager.ts#L1122)

___

### unregisterAll

▸ **unregisterAll**(): `void`

Function to unregister all Functions of the Dispatcher.

**`Memberof`**

nopeDispatcher

#### Returns

`void`

#### Implementation of

[INopeRpcManager](../wiki/dispatcher.rpcManager.INopeRpcManager).[unregisterAll](../wiki/dispatcher.rpcManager.INopeRpcManager#unregisterall)

#### Defined in

[lib/dispatcher/RpcManager/NopeRpcManager.ts:1085](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/RpcManager/NopeRpcManager.ts#L1085)

___

### unregisterService

▸ **unregisterService**(`func`): `Promise`<`boolean`\>

Function to unregister a Function from the Dispatcher

**`Memberof`**

nopeDispatcher

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | `string` \| (...`args`: `any`[]) => `void` | The Function to unregister |

#### Returns

`Promise`<`boolean`\>

{boolean} Flag, whether the element was removed (only if found) or not.

#### Implementation of

[INopeRpcManager](../wiki/dispatcher.rpcManager.INopeRpcManager).[unregisterService](../wiki/dispatcher.rpcManager.INopeRpcManager#unregisterservice)

#### Defined in

[lib/dispatcher/RpcManager/NopeRpcManager.ts:759](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/RpcManager/NopeRpcManager.ts#L759)

___

### updateDispatcher

▸ **updateDispatcher**(`msg`): `void`

Function, which will be called, if an dispatcher is updated.
This may leads to service that has been removed or added.
This change emitted on see [services](../wiki/dispatcher.rpcManager.INopeRpcManager#services)

**`Author`**

M.Karkowski

**`Memberof`**

NopeRpcManager

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | [`IAvailableServicesMsg`](../wiki/types.nope.IAvailableServicesMsg) | The Update Message see [IAvailableServicesMsg](../wiki/types.nope.IAvailableServicesMsg) |

#### Returns

`void`

#### Implementation of

[INopeRpcManager](../wiki/dispatcher.rpcManager.INopeRpcManager).[updateDispatcher](../wiki/dispatcher.rpcManager.INopeRpcManager#updatedispatcher)

#### Defined in

[lib/dispatcher/RpcManager/NopeRpcManager.ts:285](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/RpcManager/NopeRpcManager.ts#L285)
