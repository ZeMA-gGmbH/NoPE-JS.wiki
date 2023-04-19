# Interface: INopePackageLoader

[types](../wiki/types).[nope](../wiki/types.nope).INopePackageLoader

## Table of contents

### Properties

- [activationHandlers](../wiki/types.nope.INopePackageLoader#activationhandlers)
- [container](../wiki/types.nope.INopePackageLoader#container)
- [dispatcher](../wiki/types.nope.INopePackageLoader#dispatcher)

### Methods

- [addActivationHandler](../wiki/types.nope.INopePackageLoader#addactivationhandler)
- [addContainers](../wiki/types.nope.INopePackageLoader#addcontainers)
- [addDecoratedElements](../wiki/types.nope.INopePackageLoader#adddecoratedelements)
- [addDescription](../wiki/types.nope.INopePackageLoader#adddescription)
- [addPackage](../wiki/types.nope.INopePackageLoader#addpackage)
- [generateInstances](../wiki/types.nope.INopePackageLoader#generateinstances)
- [provideLinkedServices](../wiki/types.nope.INopePackageLoader#providelinkedservices)
- [reset](../wiki/types.nope.INopePackageLoader#reset)

## Properties

### activationHandlers

• **activationHandlers**: [`INopeActivationHanlder`](../wiki/types.nope#inopeactivationhanlder)[]

This is a helper used during the Building process of
utilizing inversify. This might be deprecated.

**`Deprecated`**

#### Defined in

[lib/types/nope/nopePackageLoader.interface.ts:88](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackageLoader.interface.ts#L88)

___

### container

• **container**: `Container`

Internally the loader is build using inversify. InversifyJS is a powerful and lightweight
inversion of control container for JavaScript & Node.js apps powered by TypeScript.

For more details about InversifyJS please checkout: https://inversify.io/

This Element contains a default inversify container

#### Defined in

[lib/types/nope/nopePackageLoader.interface.ts:81](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackageLoader.interface.ts#L81)

___

### dispatcher

• **dispatcher**: [`INopeDispatcher`](../wiki/dispatcher.INopeDispatcher)

Accessor for a Dispatcher; This dispatcher is created using a default package,
containing definition for the dispatcher etc. please see nope.loader.generateNopeBasicPackage
to checkout the default function.

**`Memberof`**

INopePackageLoader

#### Defined in

[lib/types/nope/nopePackageLoader.interface.ts:24](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackageLoader.interface.ts#L24)

## Methods

### addActivationHandler

▸ **addActivationHandler**(`handler`): `Promise`<`void`\>

Function to add Activation Handlers.

**`Memberof`**

INopePackageLoader

#### Parameters

| Name | Type |
| :------ | :------ |
| `handler` | [`INopeActivationHanlder`](../wiki/types.nope#inopeactivationhanlder) \| [`INopeActivationHanlder`](../wiki/types.nope#inopeactivationhanlder)[] |

#### Returns

`Promise`<`void`\>

{Promise<void>}

#### Defined in

[lib/types/nope/nopePackageLoader.interface.ts:54](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackageLoader.interface.ts#L54)

___

### addContainers

▸ **addContainers**(`container`): `any`

Function to Add a different inversify container to the system. This will lead to a
merge. This might be deprecated.

**`Deprecated`**

**`Memberof`**

INopePackageLoader

#### Parameters

| Name | Type |
| :------ | :------ |
| `container` | `Container` |

#### Returns

`any`

#### Defined in

[lib/types/nope/nopePackageLoader.interface.ts:98](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackageLoader.interface.ts#L98)

___

### addDecoratedElements

▸ **addDecoratedElements**(`options?`): `Promise`<`void`\>

Helper to add the decorated Elements.

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | `Object` |
| `options.addClassCallback?` | (`options`: [`INopeModule`](../wiki/modules.INopeModule)) => `Promise`<`boolean`\> |
| `options.addServiceCallback?` | (`options`: [`IexportAsNopeServiceParameters`](../wiki/decorators#iexportasnopeserviceparameters)) => `Promise`<`boolean`\> |
| `options.consider?` | (``"services"`` \| ``"classes"``)[] |

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/types/nope/nopePackageLoader.interface.ts:121](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackageLoader.interface.ts#L121)

___

### addDescription

▸ **addDescription**(`element`): `Promise`<`void`\>

Add a Description of a Package to the Loader.
This results in hosting the contained services and
providing constructors for the shared classes.

Additionally all defined instances of a pac

**`Memberof`**

INopePackageLoader

#### Parameters

| Name | Type |
| :------ | :------ |
| `element` | [`IClassDescriptor`](../wiki/types.nope.IClassDescriptor)<[`INopeModule`](../wiki/modules.INopeModule)\>[] |

#### Returns

`Promise`<`void`\>

{Promise<void>}

#### Defined in

[lib/types/nope/nopePackageLoader.interface.ts:45](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackageLoader.interface.ts#L45)

___

### addPackage

▸ **addPackage**(`element`): `Promise`<`void`\>

Functionality to add a complete Package.
This results in hosting the contained services and
providing constructors for the shared classes.

Afterwards the provided instances can be created using
[generateInstances](../wiki/types.nope.INopePackageLoader#generateinstances).

**`Memberof`**

INopePackageLoader

#### Parameters

| Name | Type |
| :------ | :------ |
| `element` | [`IPackageDescription`](../wiki/types.nope.IPackageDescription)<`any`\> |

#### Returns

`Promise`<`void`\>

{Promise<void>}

#### Defined in

[lib/types/nope/nopePackageLoader.interface.ts:71](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackageLoader.interface.ts#L71)

___

### generateInstances

▸ **generateInstances**(`testRequirements?`): `Promise`<`void`\>

Generate the Instances that has been added via the packages.

**`Memberof`**

INopePackageLoader

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `testRequirements?` | `boolean` | Flag to turn on / off the Tests. Defaultly the test is activated. Circular dependencies are not handled. |

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/types/nope/nopePackageLoader.interface.ts:107](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackageLoader.interface.ts#L107)

___

### provideLinkedServices

▸ **provideLinkedServices**(): `Promise`<`void`\>

Generates all linked services.

**`Memberof`**

INopePackageLoader

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/types/nope/nopePackageLoader.interface.ts:115](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackageLoader.interface.ts#L115)

___

### reset

▸ **reset**(): `Promise`<`void`\>

Resets the Package Loader

**`Memberof`**

INopePackageLoader

#### Returns

`Promise`<`void`\>

{Promise<void>}

#### Defined in

[lib/types/nope/nopePackageLoader.interface.ts:32](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackageLoader.interface.ts#L32)
