# Class: NopeInstanceManager

[dispatcher](../wiki/dispatcher).[instanceManager](../wiki/dispatcher.instanceManager).NopeInstanceManager

Please checkout the Docu of [INopeInstanceManager](../wiki/types.nope.INopeInstanceManager)

## Implements

- [`INopeInstanceManager`](../wiki/types.nope.INopeInstanceManager)

## Table of contents

### Constructors

- [constructor](../wiki/dispatcher.instanceManager.NopeInstanceManager#constructor)

### Properties

- [constructorServices](../wiki/dispatcher.instanceManager.NopeInstanceManager#constructorservices)
- [constructors](../wiki/dispatcher.instanceManager.NopeInstanceManager#constructors)
- [instances](../wiki/dispatcher.instanceManager.NopeInstanceManager#instances)
- [internalInstances](../wiki/dispatcher.instanceManager.NopeInstanceManager#internalinstances)
- [options](../wiki/dispatcher.instanceManager.NopeInstanceManager#options)
- [ready](../wiki/dispatcher.instanceManager.NopeInstanceManager#ready)

### Methods

- [constructorExists](../wiki/dispatcher.instanceManager.NopeInstanceManager#constructorexists)
- [createInstance](../wiki/dispatcher.instanceManager.NopeInstanceManager#createinstance)
- [deleteInstance](../wiki/dispatcher.instanceManager.NopeInstanceManager#deleteinstance)
- [dispose](../wiki/dispatcher.instanceManager.NopeInstanceManager#dispose)
- [getInstanceDescription](../wiki/dispatcher.instanceManager.NopeInstanceManager#getinstancedescription)
- [getInstancesOfType](../wiki/dispatcher.instanceManager.NopeInstanceManager#getinstancesoftype)
- [getManagerOfInstance](../wiki/dispatcher.instanceManager.NopeInstanceManager#getmanagerofinstance)
- [getServiceName](../wiki/dispatcher.instanceManager.NopeInstanceManager#getservicename)
- [instanceExists](../wiki/dispatcher.instanceManager.NopeInstanceManager#instanceexists)
- [registerConstructor](../wiki/dispatcher.instanceManager.NopeInstanceManager#registerconstructor)
- [registerInstance](../wiki/dispatcher.instanceManager.NopeInstanceManager#registerinstance)
- [registerInternalWrapperGenerator](../wiki/dispatcher.instanceManager.NopeInstanceManager#registerinternalwrappergenerator)
- [removeDispatcher](../wiki/dispatcher.instanceManager.NopeInstanceManager#removedispatcher)
- [reset](../wiki/dispatcher.instanceManager.NopeInstanceManager#reset)
- [toDescription](../wiki/dispatcher.instanceManager.NopeInstanceManager#todescription)
- [unregisterConstructor](../wiki/dispatcher.instanceManager.NopeInstanceManager#unregisterconstructor)
- [unregisterInternalWrapperGenerator](../wiki/dispatcher.instanceManager.NopeInstanceManager#unregisterinternalwrappergenerator)

## Constructors

### constructor

• **new NopeInstanceManager**(`options`, `_generateEmitter`, `_generateObservable`, `_defaultSelector`, `_id?`, `_connectivityManager?`, `_rpcManager?`, `_core?`)

Create the Instance Manager.

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `options` | [`INopeDispatcherOptions`](../wiki/dispatcher#inopedispatcheroptions) | `undefined` |
| `_generateEmitter` | <T\>() => [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`T`, `T`, `T`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> | `undefined` |
| `_generateObservable` | <T\>() => [`INopeObservable`](../wiki/observables.INopeObservable)<`T`, `T`, `T`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> | `undefined` |
| `_defaultSelector` | [`ValidSelectorFunction`](../wiki/dispatcher.rpcManager#validselectorfunction) | `undefined` |
| `_id` | `string` | `null` |
| `_connectivityManager` | [`INopeConnectivityManager`](../wiki/dispatcher.connectivityManager.INopeConnectivityManager) | `null` |
| `_rpcManager` | [`INopeRpcManager`](../wiki/dispatcher.rpcManager.INopeRpcManager)<[`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\>\> | `null` |
| `_core` | [`INopeCore`](../wiki/types.nope.INopeCore) | `null` |

#### Defined in

[lib/dispatcher/InstanceManager/InstanceManager.ts:172](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/InstanceManager/InstanceManager.ts#L172)

## Properties

### constructorServices

• `Readonly` **constructorServices**: [`INopeObservable`](../wiki/observables.INopeObservable)<`string`[], `string`[], `string`[], [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

Contains the rpcs used to create instances.

#### Implementation of

[INopeInstanceManager](../wiki/types.nope.INopeInstanceManager).[constructorServices](../wiki/types.nope.INopeInstanceManager#constructorservices)

#### Defined in

[lib/dispatcher/InstanceManager/InstanceManager.ts:156](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/InstanceManager/InstanceManager.ts#L156)

___

### constructors

• `Readonly` **constructors**: [`IMapBasedMergeData`](../wiki/types.nope.IMapBasedMergeData)<`string`, `string`[], `string`, `string`\>

Element showing the available services.
Its more or less a map, that maps the
services with their dispatchers.

T = services name.
K = dispatcher - ids

**`Author`**

M.Karkowski

**`Memberof`**

NopeInstanceManager

#### Implementation of

[INopeInstanceManager](../wiki/types.nope.INopeInstanceManager).[constructors](../wiki/types.nope.INopeInstanceManager#constructors)

#### Defined in

[lib/dispatcher/InstanceManager/InstanceManager.ts:124](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/InstanceManager/InstanceManager.ts#L124)

___

### instances

• `Readonly` **instances**: [`IMapBasedMergeData`](../wiki/types.nope.IMapBasedMergeData)<`string`, [`IAvailableInstancesMsg`](../wiki/types.nope#iavailableinstancesmsg), `string`, [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)\>

Element showing the available instances.
Its more or less a map, that maps the
instances with their dispatchers.

originalKey = DispatcherID (string);
originalValue = Available Instance Messages (IAvailableInstancesMsg);
extractedKey = The name of the Instance (string);
extractedValue = instance-description (INopeModuleDescription);

**`Author`**

M.Karkowski

**`Memberof`**

NopeInstanceManager

#### Implementation of

[INopeInstanceManager](../wiki/types.nope.INopeInstanceManager).[instances](../wiki/types.nope.INopeInstanceManager#instances)

#### Defined in

[lib/dispatcher/InstanceManager/InstanceManager.ts:149](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/InstanceManager/InstanceManager.ts#L149)

___

### internalInstances

• `Readonly` **internalInstances**: [`INopeObservable`](../wiki/observables.INopeObservable)<`string`[], `string`[], `string`[], [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

Contains the identifiers of the instances, which are hosted in the provided dispatcher.

**`Author`**

M.Karkowski

**`Memberof`**

NopeInstanceManager

#### Implementation of

[INopeInstanceManager](../wiki/types.nope.INopeInstanceManager).[internalInstances](../wiki/types.nope.INopeInstanceManager#internalinstances)

#### Defined in

[lib/dispatcher/InstanceManager/InstanceManager.ts:167](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/InstanceManager/InstanceManager.ts#L167)

___

### options

• **options**: [`INopeDispatcherOptions`](../wiki/dispatcher#inopedispatcheroptions)

#### Defined in

[lib/dispatcher/InstanceManager/InstanceManager.ts:173](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/InstanceManager/InstanceManager.ts#L173)

___

### ready

• `Readonly` **ready**: [`INopeObservable`](../wiki/observables.INopeObservable)<`boolean`, `boolean`, `boolean`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

Flag to indicate, that the system is ready.

**`Author`**

M.Karkowski

**`Memberof`**

NopeInstanceManager

#### Implementation of

[INopeInstanceManager](../wiki/types.nope.INopeInstanceManager).[ready](../wiki/types.nope.INopeInstanceManager#ready)

#### Defined in

[lib/dispatcher/InstanceManager/InstanceManager.ts:65](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/InstanceManager/InstanceManager.ts#L65)

## Methods

### constructorExists

▸ **constructorExists**(`typeIdentifier`): `boolean`

Helper to test if a constructor linkt to the provided "typeIdentifier" exists or not.

**`Author`**

M.Karkowski

**`Memberof`**

INopeInstanceManager

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `typeIdentifier` | `string` | The identifier for the Constructor (Like a service) |

#### Returns

`boolean`

Result

#### Implementation of

[INopeInstanceManager](../wiki/types.nope.INopeInstanceManager).[constructorExists](../wiki/types.nope.INopeInstanceManager#constructorexists)

#### Defined in

[lib/dispatcher/InstanceManager/InstanceManager.ts:750](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/InstanceManager/InstanceManager.ts#L750)

___

### createInstance

▸ **createInstance**<`I`\>(`description`, `options?`): `Promise`<`I` & [`IGenericNopeModule`](../wiki/modules.IGenericNopeModule)\>

Allows to create an instance. This might be the case on remote dispatchers or
on the same element. Only a wrapper is returned, which communicates with a
dispatcher, because we dont know where the element is provided. To know which
`instanceManager` hosts the instance can use the  INopeInstanceManager.getDispatcherForInstance method.
The returned `wrapper` behaves like a normal "internal" class. If this method
is called, a `{@link IGenericNopeModule}` is returned as type by default. If a
special wrapper is required for a type, such wrappers can be defined and customized
via [registerInternalWrapperGenerator](../wiki/types.nope.INopeInstanceManager#registerinternalwrappergenerator) and [unregisterInternalWrapperGenerator](../wiki/types.nope.INopeInstanceManager#unregisterinternalwrappergenerator).
Here, too, the type is decisive.   *

If there are multiple [INopeInstanceManager](../wiki/types.nope.INopeInstanceManager) able to create an instance,
the `selector` is used to select a `dispatcher`and  its instanceManger, to create
the instance.

If the instances already exists and the type is matching, the `assignmentValid` callback
is used, to test if the required assignmet could be valid. E.g. you require the instance
to be hosted on a specific host. The `assignmentValid` will check if the assignment is valid.

# Example
```typescript   *
// Create an Instance:
const instance = await manager.createInstance<TestModule>({
  identifier: "instance",  // <- Must be provided
  type: "TestModule",      // <- Must be provided and present in the Network
  params: ["p1", "p2"],    // <- Optional. The Parameters, required by the class to initialize see {@link INopeModule.init}
});
```

**`Author`**

M.Karkowski

**`Memberof`**

INopeInstanceManager

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `I` | [`IGenericNopeModule`](../wiki/modules.IGenericNopeModule) | The Type of the Return type. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `description` | `Partial`<[`IInstanceCreationMsg`](../wiki/types.nope.IInstanceCreationMsg)\> | Description requrired to create the Message (see [IInstanceCreationMsg](../wiki/types.nope.IInstanceCreationMsg)). The properties `type` and `identifier` **must** be provided. |
| `options` | `Object` | Additional Options used during creating the Instance |
| `options.assignmentValid?` | [`TValidAsssignmentChecker`](../wiki/types.nope#tvalidasssignmentchecker) | - |
| `options.linkEvents?` | `boolean` | - |
| `options.linkProperties?` | `boolean` | - |
| `options.selector?` | [`ValidSelectorFunction`](../wiki/dispatcher.rpcManager#validselectorfunction) | - |

#### Returns

`Promise`<`I` & [`IGenericNopeModule`](../wiki/modules.IGenericNopeModule)\>

#### Implementation of

[INopeInstanceManager](../wiki/types.nope.INopeInstanceManager).[createInstance](../wiki/types.nope.INopeInstanceManager#createinstance)

#### Defined in

[lib/dispatcher/InstanceManager/InstanceManager.ts:755](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/InstanceManager/InstanceManager.ts#L755)

___

### deleteInstance

▸ **deleteInstance**<`I`\>(`instance`, `preventSendingUpdate?`, `callInstanceDispose?`): `Promise`<`boolean`\>

Disposes an instance and removes it. Thereby the Instance wont be available for other
InstanceManagers in the system.

**`Author`**

M.Karkowski

**`Memberof`**

INopeInstanceManager

#### Type parameters

| Name | Type |
| :------ | :------ |
| `I` | extends [`INopeModule`](../wiki/modules.INopeModule) |

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `instance` | `string` \| `I` | `undefined` | The Instance to consider |
| `preventSendingUpdate` | `boolean` | `false` | - |
| `callInstanceDispose` | `boolean` | `true` | - |

#### Returns

`Promise`<`boolean`\>

#### Implementation of

[INopeInstanceManager](../wiki/types.nope.INopeInstanceManager).[deleteInstance](../wiki/types.nope.INopeInstanceManager#deleteinstance)

#### Defined in

[lib/dispatcher/InstanceManager/InstanceManager.ts:949](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/InstanceManager/InstanceManager.ts#L949)

___

### dispose

▸ **dispose**(): `Promise`<`void`\>

Disposes all instances and the Manager.

**`Author`**

M.Karkowski

**`Memberof`**

INopeInstanceManager

#### Returns

`Promise`<`void`\>

{Promise<void>}

#### Implementation of

[INopeInstanceManager](../wiki/types.nope.INopeInstanceManager).[dispose](../wiki/types.nope.INopeInstanceManager#dispose)

#### Defined in

[lib/dispatcher/InstanceManager/InstanceManager.ts:1116](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/InstanceManager/InstanceManager.ts#L1116)

___

### getInstanceDescription

▸ **getInstanceDescription**(`instanceIdentifier`): ``false`` \| [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)

Returns the instance Description for a specific instance. It is just a simplified wrapper
for the "instances"-property.

**`Author`**

M.Karkowski

**`Memberof`**

INopeInstanceManager

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `instanceIdentifier` | `string` | The identifier for instance (its name) |

#### Returns

``false`` \| [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)

#### Implementation of

[INopeInstanceManager](../wiki/types.nope.INopeInstanceManager).[getInstanceDescription](../wiki/types.nope.INopeInstanceManager#getinstancedescription)

#### Defined in

[lib/dispatcher/InstanceManager/InstanceManager.ts:729](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/InstanceManager/InstanceManager.ts#L729)

___

### getInstancesOfType

▸ **getInstancesOfType**<`I`\>(`type`): `Promise`<`I`[]\>

Creates Wrappers for the Type of the given element.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `I` | extends [`INopeModule`](../wiki/modules.INopeModule) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `string` |

#### Returns

`Promise`<`I`[]\>

#### Implementation of

[INopeInstanceManager](../wiki/types.nope.INopeInstanceManager).[getInstancesOfType](../wiki/types.nope.INopeInstanceManager#getinstancesoftype)

#### Defined in

[lib/dispatcher/InstanceManager/InstanceManager.ts:1025](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/InstanceManager/InstanceManager.ts#L1025)

___

### getManagerOfInstance

▸ **getManagerOfInstance**(`identifier`): [`INopeStatusInfo`](../wiki/types.nope.INopeStatusInfo)

Returns the hosting dispatcher for the given instance.

**`Author`**

M.Karkowski

**`Memberof`**

INopeInstanceManager

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `identifier` | `string` | The identifier for instance (its name) |

#### Returns

[`INopeStatusInfo`](../wiki/types.nope.INopeStatusInfo)

The Status or false if not present.

#### Implementation of

[INopeInstanceManager](../wiki/types.nope.INopeInstanceManager).[getManagerOfInstance](../wiki/types.nope.INopeInstanceManager#getmanagerofinstance)

#### Defined in

[lib/dispatcher/InstanceManager/InstanceManager.ts:702](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/InstanceManager/InstanceManager.ts#L702)

___

### getServiceName

▸ **getServiceName**(`name`, `type`): `string`

Helper to get the corresponding Service name

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | name |
| `type` | ``"constructor"`` \| ``"dispose"`` | The desired type of the requested service name |

#### Returns

`string`

the name.

#### Defined in

[lib/dispatcher/InstanceManager/InstanceManager.ts:389](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/InstanceManager/InstanceManager.ts#L389)

___

### instanceExists

▸ **instanceExists**(`identifier`, `externalOnly?`): `boolean`

Helper, to test if an instance with the given identifier exists or not.

**`Author`**

M.Karkowski

**`Memberof`**

INopeInstanceManager

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `identifier` | `string` | `undefined` | identifier of the instance. |
| `externalOnly` | `boolean` | `true` | - |

#### Returns

`boolean`

Result

#### Implementation of

[INopeInstanceManager](../wiki/types.nope.INopeInstanceManager).[instanceExists](../wiki/types.nope.INopeInstanceManager#instanceexists)

#### Defined in

[lib/dispatcher/InstanceManager/InstanceManager.ts:690](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/InstanceManager/InstanceManager.ts#L690)

___

### registerConstructor

▸ **registerConstructor**<`I`\>(`identifier`, `cb`): `Promise`<`void`\>

Registers a Constructor, that enables other NopeInstanceManagers to create an instance of the
given type. Therefore a callback "cb" is registered with the given "typeIdentifier".

The function allways need as callback which must return a [INopeModule](../wiki/modules.INopeModule) (or an extension of it)

# Example:
# Example
```typescript
// Now we register the constructor with the type 'TestModule'
await manager.registerConstructor(
   "TestModule",
   async (core, identifier) => {
     assert(
       identifier === "instance",
       "The identifier has not been transmitted"
     );
     return new TestModule(core);
   }
);
```

**`Author`**

M.Karkowski

**`Memberof`**

INopeInstanceManager

#### Type parameters

| Name | Type |
| :------ | :------ |
| `I` | extends [`INopeModule`](../wiki/modules.INopeModule) |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `identifier` | `string` | The identifier for the Constructor (Like a service) |
| `cb` | [`TConstructorCallback`](../wiki/types.nope#tconstructorcallback)<`I`\> | The callback used, to create an instance. |

#### Returns

`Promise`<`void`\>

#### Implementation of

[INopeInstanceManager](../wiki/types.nope.INopeInstanceManager).[registerConstructor](../wiki/types.nope.INopeInstanceManager#registerconstructor)

#### Defined in

[lib/dispatcher/InstanceManager/InstanceManager.ts:476](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/InstanceManager/InstanceManager.ts#L476)

___

### registerInstance

▸ **registerInstance**<`I`\>(`instance`): `Promise`<`I`\>

Option, to statically register an instance, without using an specific generator etc.
This instance is just present in the network.

**`Author`**

M.Karkowski

**`Memberof`**

INopeInstanceManager

#### Type parameters

| Name | Type |
| :------ | :------ |
| `I` | extends [`INopeModule`](../wiki/modules.INopeModule) |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `instance` | `I` | The Instance to consider |

#### Returns

`Promise`<`I`\>

#### Implementation of

[INopeInstanceManager](../wiki/types.nope.INopeInstanceManager).[registerInstance](../wiki/types.nope.INopeInstanceManager#registerinstance)

#### Defined in

[lib/dispatcher/InstanceManager/InstanceManager.ts:935](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/InstanceManager/InstanceManager.ts#L935)

___

### registerInternalWrapperGenerator

▸ **registerInternalWrapperGenerator**<`I`\>(`identifier`, `cb`): `void`

Defaultly a generic wrapper will be returned, when an instance is created. you
can specifiy specific wrapper type for different "typeIdentifier" with this method.

**`Author`**

M.Karkowski

**`Memberof`**

INopeInstanceManager

#### Type parameters

| Name | Type |
| :------ | :------ |
| `I` | extends [`INopeModule`](../wiki/modules.INopeModule) |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `identifier` | `string` | The identifier for the Constructor (Like a service) |
| `cb` | [`TGenerateWrapperCallback`](../wiki/types.nope#tgeneratewrappercallback)<`I`\> | The Callback which creates the specific wrapper. |

#### Returns

`void`

#### Implementation of

[INopeInstanceManager](../wiki/types.nope.INopeInstanceManager).[registerInternalWrapperGenerator](../wiki/types.nope.INopeInstanceManager#registerinternalwrappergenerator)

#### Defined in

[lib/dispatcher/InstanceManager/InstanceManager.ts:663](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/InstanceManager/InstanceManager.ts#L663)

___

### removeDispatcher

▸ **removeDispatcher**(`dispatcher`): `void`

Helper to remove a dispatcher.

**`Author`**

M.Karkowski

**`Memberof`**

NopeRpcIn

#### Parameters

| Name | Type |
| :------ | :------ |
| `dispatcher` | `string` |

#### Returns

`void`

#### Defined in

[lib/dispatcher/InstanceManager/InstanceManager.ts:458](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/InstanceManager/InstanceManager.ts#L458)

___

### reset

▸ **reset**(): `void`

Resets the Instance Manager.

**`Author`**

M.Karkowski

**`Memberof`**

INopeInstanceManager

#### Returns

`void`

#### Implementation of

[INopeInstanceManager](../wiki/types.nope.INopeInstanceManager).[reset](../wiki/types.nope.INopeInstanceManager#reset)

#### Defined in

[lib/dispatcher/InstanceManager/InstanceManager.ts:1056](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/InstanceManager/InstanceManager.ts#L1056)

___

### toDescription

▸ **toDescription**(): `Object`

Describes the Data.

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `constructors` | { `all`: `string`[] ; `internal`: `string`[]  } |
| `constructors.all` | `string`[] |
| `constructors.internal` | `string`[] |
| `instances` | { `all`: [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)[] ; `internal`: `string`[]  } |
| `instances.all` | [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)[] |
| `instances.internal` | `string`[] |

#### Implementation of

[INopeInstanceManager](../wiki/types.nope.INopeInstanceManager).[toDescription](../wiki/types.nope.INopeInstanceManager#todescription)

#### Defined in

[lib/dispatcher/InstanceManager/InstanceManager.ts:1101](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/InstanceManager/InstanceManager.ts#L1101)

___

### unregisterConstructor

▸ **unregisterConstructor**(`identifier`): `Promise`<`void`\>

Unregisters a present Constructor. After this, created instances are still valid, the user isnt
able to create new ones.

**`Author`**

M.Karkowski

**`Memberof`**

INopeInstanceManager

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `identifier` | `string` | The identifier for the Constructor (Like a service) |

#### Returns

`Promise`<`void`\>

#### Implementation of

[INopeInstanceManager](../wiki/types.nope.INopeInstanceManager).[unregisterConstructor](../wiki/types.nope.INopeInstanceManager#unregisterconstructor)

#### Defined in

[lib/dispatcher/InstanceManager/InstanceManager.ts:643](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/InstanceManager/InstanceManager.ts#L643)

___

### unregisterInternalWrapperGenerator

▸ **unregisterInternalWrapperGenerator**(`identifier`): `void`

Removes a specific generator for for a wrapper.

**`Author`**

M.Karkowski

**`Memberof`**

INopeInstanceManager

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `identifier` | `string` | The identifier for the Constructor (Like a service) |

#### Returns

`void`

#### Implementation of

[INopeInstanceManager](../wiki/types.nope.INopeInstanceManager).[unregisterInternalWrapperGenerator](../wiki/types.nope.INopeInstanceManager#unregisterinternalwrappergenerator)

#### Defined in

[lib/dispatcher/InstanceManager/InstanceManager.ts:678](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/InstanceManager/InstanceManager.ts#L678)
