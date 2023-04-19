# Interface: INopeInstanceManager

[types](../wiki/types).[nope](../wiki/types.nope).INopeInstanceManager

A Manager, which is capable of creating instance on different Managers in the Network.

It is defaultly implemented by NopeInstanceManager

The `instanceManager` is used to create, remove and get access to instances. the approach is based on the object oriented method. I.e. there are the following elements:
- Classes:
 - These describe a blueprint of a behavior.
 - Are identified in `NoPE` by an ID / a `type`.
 - Classes have constructors that create an instance:
   - Offered in `NoPE` as a service (service name includes the identifier, among other things).
- Instances:
    - Are instances of a class (corresponds to so-called objects).
    - Are identified in `NoPE` by identifier (here `strings`)
    - have the properties, methods and eventEmitters created in the classes.
    - Can be "destroyed" via so-called destroyers. Thus they are deleted.

The manager keeps track of the available instances in the network and allows to create `wrappers` for these instances. This allows to simplify and unify the access for the user of instances running in a different runtime. To make this possible it uses the following elements:
- `connectivityManager`: see above. Used to identify new and dead dispatchers.
    - if a new `dispatcher` is identified, standardized descriptions of all hosted instances are sent.
    - if a `dispatcher` is identified as dead, the `wrappers` are deleted or removed.
- rpcManager`: see above. Used here to distribute `constructors` of classes and `destructors` of instances on the network. I.e.:
    - The creation of a new instance corresponds to a service call.
    - Deleting an instance corresponds to a service call
    - The `constructors` of the classes and `destructors` of the instances follow a defined naming convention, so that they can be identified by the `instanceManager`.
The `InstanceManger` can be interacted with using the following methods and properties:
- `getInstancesOfType`: returns all available instances of a given type.
- `instanceExists`: tests if an instance with the given identifier exists.
- `getInstanceDescription`: Returns the standardized description of an instance. This information is also shared with all `instanceManagers` on the network.
- `registerInstance`: Allows to **manually** register an instance.
- `deleteInstance`: Allows the **manual** removal of an instance.
- `registerConstructor`: Registers a constructor. Among other things, it is possible to specify the number of instances that may be created on the `instanceManager`. If more than one `dispatcher` is able to create an instance with the given type, then - as with `rpcManger` - the selection follows via a so-called selector.
- `unregisterConstructor`: Removes a constructor.
- `constructorExists`: Tests if a constructor is known for a type.
- `createInstance`: Allows the creation of an instance. This may be the case for remote dispatchers or for the same element. Only a wrapper communicating with a dispatcher is returned, since we do not know where the element is provided. To know which `instanceManager` hosts the instance can use the `getDispatcherForInstance` method. The returned `wrapper` behaves like a normal "internal" class. If this method is called, a `GenericModule` is returned as type by default. If a special wrapper is required for a type, such wrappers can be defined and customized via `registerInternalWrapperGenerator` and `unregisterInternalWrapperGenerator`. Here, too, the type is decisive.

# Example
```typescript
// Describe the required Test:
let manager = new NopeInstanceManager(
  {
    communicator: getLayer("event", "", false),
    logger: false,
  },
  () => new NopeEventEmitter(),
  () => new NopeObservable(),
  async () => "test",
  "test",
  undefined,
  undefined,
  manager as any
);

// Crate a sample Class we want to be able to create:
class TestModule extends NopeBaseModule {

  public async dispose(): Promise<void> {
    await super.dispose();
    called = true;
  }

  public async init(p1: string, p2: string): Promise<void> {
    this.author = {
      forename: "test",
      surename: "test",
      mail: "test",
    };
    this.version = {
      date: new Date(),
      version: 1,
    };
    this.description = "Sample Class";
    await super.init();
  }

}

await manager.ready.waitFor();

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

// Check the Constructors
const constructors = manager.constructors.extractedKey;
expect(constructors).to.include("TestModule");
expect(manager.constructors.amountOf.get("TestModule")).to.be(1);
expect(manager.constructorExists("TestModule")).to.be.true;

// Create an Instance:
const instance = await manager.createInstance<TestModule>({
  identifier: "instance",
  type: "TestModule",
  params: ["p1", "p2"],
});
```

**`Author`**

M.Karkowski

**`Export`**

INopeInstanceManager

## Implemented by

- [`NopeInstanceManager`](../wiki/dispatcher.instanceManager.NopeInstanceManager)

## Table of contents

### Properties

- [constructorServices](../wiki/types.nope.INopeInstanceManager#constructorservices)
- [constructors](../wiki/types.nope.INopeInstanceManager#constructors)
- [instances](../wiki/types.nope.INopeInstanceManager#instances)
- [internalInstances](../wiki/types.nope.INopeInstanceManager#internalinstances)
- [ready](../wiki/types.nope.INopeInstanceManager#ready)

### Methods

- [constructorExists](../wiki/types.nope.INopeInstanceManager#constructorexists)
- [createInstance](../wiki/types.nope.INopeInstanceManager#createinstance)
- [deleteInstance](../wiki/types.nope.INopeInstanceManager#deleteinstance)
- [dispose](../wiki/types.nope.INopeInstanceManager#dispose)
- [getInstanceDescription](../wiki/types.nope.INopeInstanceManager#getinstancedescription)
- [getInstancesOfType](../wiki/types.nope.INopeInstanceManager#getinstancesoftype)
- [getManagerOfInstance](../wiki/types.nope.INopeInstanceManager#getmanagerofinstance)
- [instanceExists](../wiki/types.nope.INopeInstanceManager#instanceexists)
- [registerConstructor](../wiki/types.nope.INopeInstanceManager#registerconstructor)
- [registerInstance](../wiki/types.nope.INopeInstanceManager#registerinstance)
- [registerInternalWrapperGenerator](../wiki/types.nope.INopeInstanceManager#registerinternalwrappergenerator)
- [reset](../wiki/types.nope.INopeInstanceManager#reset)
- [toDescription](../wiki/types.nope.INopeInstanceManager#todescription)
- [unregisterConstructor](../wiki/types.nope.INopeInstanceManager#unregisterconstructor)
- [unregisterInternalWrapperGenerator](../wiki/types.nope.INopeInstanceManager#unregisterinternalwrappergenerator)

## Properties

### constructorServices

• `Readonly` **constructorServices**: [`INopeObservable`](../wiki/observables.INopeObservable)<`string`[], `string`[], `string`[], [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

Contains the rpcs used to create instances.

#### Defined in

[lib/types/nope/nopeInstanceManager.interface.ts:189](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeInstanceManager.interface.ts#L189)

___

### constructors

• `Readonly` **constructors**: [`IMapBasedMergeData`](../wiki/types.nope.IMapBasedMergeData)<`string`, `string`[], `string`, `string`\>

Overview of the available Constructors in the
network.

**`Author`**

M.Karkowski

**`Memberof`**

INopeInstanceManager

#### Defined in

[lib/types/nope/nopeInstanceManager.interface.ts:179](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeInstanceManager.interface.ts#L179)

___

### instances

• `Readonly` **instances**: [`IMapBasedMergeData`](../wiki/types.nope.IMapBasedMergeData)<`string`, [`IAvailableInstancesMsg`](../wiki/types.nope#iavailableinstancesmsg), `string`, [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)\>

Overview of the available instances in the network.

OriginalKey = DispatcherID (string);
OriginalValue = Available Instance Messages (IAvailableInstancesMsg);
ExtractedKey = The name of the Instance (string);
ExtractedValue = instance-description (INopeModuleDescription);

**`Author`**

M.Karkowski

**`Memberof`**

INopeInstanceManager

#### Defined in

[lib/types/nope/nopeInstanceManager.interface.ts:205](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeInstanceManager.interface.ts#L205)

___

### internalInstances

• `Readonly` **internalInstances**: [`INopeObservable`](../wiki/observables.INopeObservable)<`string`[], `string`[], `string`[], [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

Contains the identifiers of the instances, which are hosted in the provided dispatcher.

**`Author`**

M.Karkowski

**`Memberof`**

INopeInstanceManager

#### Defined in

[lib/types/nope/nopeInstanceManager.interface.ts:219](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeInstanceManager.interface.ts#L219)

___

### ready

• `Readonly` **ready**: [`INopeObservable`](../wiki/observables.INopeObservable)<`boolean`, `boolean`, `boolean`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

Flag to indicate, that the system is ready.

**`Author`**

M.Karkowski

**`Memberof`**

INopeInstanceManager

#### Defined in

[lib/types/nope/nopeInstanceManager.interface.ts:165](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeInstanceManager.interface.ts#L165)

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

#### Defined in

[lib/types/nope/nopeInstanceManager.interface.ts:384](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeInstanceManager.interface.ts#L384)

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
| `options?` | `Object` | Additional Options used during creating the Instance |
| `options.assignmentValid?` | [`TValidAsssignmentChecker`](../wiki/types.nope#tvalidasssignmentchecker) | If the instances already exists and the type is matching, the `assignmentValid` callback is used, to test if the required assignmet could be valid. E.g. you require the instance to be hosted on a specific host. The `assignmentValid` will check if the assignment is valid. |
| `options.linkEvents?` | `boolean` | Flag to link the events. Defaults to true. Should not be touched. can be used, if e.g. only methods of an instance are relevant. |
| `options.linkProperties?` | `boolean` | Flag to link the properties. Defaults to true. Should not be touched. can be used, if e.g. only methods of an instance are relevant. |
| `options.selector?` | [`ValidSelectorFunction`](../wiki/dispatcher.rpcManager#validselectorfunction) | If there are multiple [INopeInstanceManager](../wiki/types.nope.INopeInstanceManager) able to create an instance, the `selector` is used to select a `dispatcher`and its instanceManger, to create the instance. |

#### Returns

`Promise`<`I` & [`IGenericNopeModule`](../wiki/modules.IGenericNopeModule)\>

#### Defined in

[lib/types/nope/nopeInstanceManager.interface.ts:300](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeInstanceManager.interface.ts#L300)

___

### deleteInstance

▸ **deleteInstance**<`I`\>(`instance`): `Promise`<`boolean`\>

Disposes an instance and removes it. Thereby the Instance wont be available for other
InstanceManagers in the system.

**`Author`**

M.Karkowski

**`Memberof`**

INopeInstanceManager

#### Type parameters

| Name | Type |
| :------ | :------ |
| `I` | extends [`INopeModule`](../wiki/modules.INopeModule) = [`INopeModule`](../wiki/modules.INopeModule) |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `instance` | `string` \| `I` | The Instance to consider |

#### Returns

`Promise`<`boolean`\>

#### Defined in

[lib/types/nope/nopeInstanceManager.interface.ts:433](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeInstanceManager.interface.ts#L433)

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

#### Defined in

[lib/types/nope/nopeInstanceManager.interface.ts:452](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeInstanceManager.interface.ts#L452)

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

#### Defined in

[lib/types/nope/nopeInstanceManager.interface.ts:405](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeInstanceManager.interface.ts#L405)

___

### getInstancesOfType

▸ **getInstancesOfType**<`I`\>(`type`): `Promise`<`I` & [`IGenericNopeModule`](../wiki/modules.IGenericNopeModule)[]\>

Creates Wrappers for the Type of the given element.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `I` | [`IGenericNopeModule`](../wiki/modules.IGenericNopeModule) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `string` |

#### Returns

`Promise`<`I` & [`IGenericNopeModule`](../wiki/modules.IGenericNopeModule)[]\>

#### Defined in

[lib/types/nope/nopeInstanceManager.interface.ts:339](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeInstanceManager.interface.ts#L339)

___

### getManagerOfInstance

▸ **getManagerOfInstance**(`instanceIdentifier`): ``false`` \| [`INopeStatusInfo`](../wiki/types.nope.INopeStatusInfo)

Returns the hosting dispatcher for the given instance.

**`Author`**

M.Karkowski

**`Memberof`**

INopeInstanceManager

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `instanceIdentifier` | `string` | The identifier for instance (its name) |

#### Returns

``false`` \| [`INopeStatusInfo`](../wiki/types.nope.INopeStatusInfo)

The Status or false if not present.

#### Defined in

[lib/types/nope/nopeInstanceManager.interface.ts:394](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeInstanceManager.interface.ts#L394)

___

### instanceExists

▸ **instanceExists**(`instanceIdentifier`): `boolean`

Helper, to test if an instance with the given identifier exists or not.

**`Author`**

M.Karkowski

**`Memberof`**

INopeInstanceManager

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `instanceIdentifier` | `string` | identifier of the instance. |

#### Returns

`boolean`

Result

#### Defined in

[lib/types/nope/nopeInstanceManager.interface.ts:374](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeInstanceManager.interface.ts#L374)

___

### registerConstructor

▸ **registerConstructor**<`I`\>(`typeIdentifier`, `cb`): `Promise`<`void`\>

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
| `I` | extends [`INopeModule`](../wiki/modules.INopeModule) = [`INopeModule`](../wiki/modules.INopeModule) |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `typeIdentifier` | `string` | The identifier for the Constructor (Like a service) |
| `cb` | [`TConstructorCallback`](../wiki/types.nope#tconstructorcallback)<`I`\> | The callback used, to create an instance. |

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/types/nope/nopeInstanceManager.interface.ts:249](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeInstanceManager.interface.ts#L249)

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
| `I` | extends [`INopeModule`](../wiki/modules.INopeModule) = [`INopeModule`](../wiki/modules.INopeModule) |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `instance` | `I` | The Instance to consider |

#### Returns

`Promise`<`I`\>

#### Defined in

[lib/types/nope/nopeInstanceManager.interface.ts:419](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeInstanceManager.interface.ts#L419)

___

### registerInternalWrapperGenerator

▸ **registerInternalWrapperGenerator**(`typeIdentifier`, `cb`): `void`

Defaultly a generic wrapper will be returned, when an instance is created. you
can specifiy specific wrapper type for different "typeIdentifier" with this method.

**`Author`**

M.Karkowski

**`Memberof`**

INopeInstanceManager

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `typeIdentifier` | `string` | The identifier for the Constructor (Like a service) |
| `cb` | [`TGenerateWrapperCallback`](../wiki/types.nope#tgeneratewrappercallback)<[`INopeModule`](../wiki/modules.INopeModule)\> | The Callback which creates the specific wrapper. |

#### Returns

`void`

#### Defined in

[lib/types/nope/nopeInstanceManager.interface.ts:352](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeInstanceManager.interface.ts#L352)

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

#### Defined in

[lib/types/nope/nopeInstanceManager.interface.ts:443](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeInstanceManager.interface.ts#L443)

___

### toDescription

▸ **toDescription**(): `Object`

Description of an Instance-Manager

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

#### Defined in

[lib/types/nope/nopeInstanceManager.interface.ts:457](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeInstanceManager.interface.ts#L457)

___

### unregisterConstructor

▸ **unregisterConstructor**(`typeIdentifier`): `Promise`<`void`\>

Unregisters a present Constructor. After this, created instances are still valid, the user isnt
able to create new ones.

**`Author`**

M.Karkowski

**`Memberof`**

INopeInstanceManager

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `typeIdentifier` | `string` | The identifier for the Constructor (Like a service) |

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/types/nope/nopeInstanceManager.interface.ts:263](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeInstanceManager.interface.ts#L263)

___

### unregisterInternalWrapperGenerator

▸ **unregisterInternalWrapperGenerator**(`typeIdentifier`): `void`

Removes a specific generator for for a wrapper.

**`Author`**

M.Karkowski

**`Memberof`**

INopeInstanceManager

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `typeIdentifier` | `string` | The identifier for the Constructor (Like a service) |

#### Returns

`void`

#### Defined in

[lib/types/nope/nopeInstanceManager.interface.ts:364](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeInstanceManager.interface.ts#L364)
