# Interface: IPackageDescription<T\>

[types](../wiki/types).[nope](../wiki/types.nope).IPackageDescription

Element used to define a nopePackages.
A Package can be loaded automatically.

**`Export`**

IPackageDescription

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `Object` |

## Table of contents

### Properties

- [activationHandlers](../wiki/types.nope.IPackageDescription#activationhandlers)
- [autostart](../wiki/types.nope.IPackageDescription#autostart)
- [defaultInstances](../wiki/types.nope.IPackageDescription#defaultinstances)
- [nameOfPackage](../wiki/types.nope.IPackageDescription#nameofpackage)
- [providedClasses](../wiki/types.nope.IPackageDescription#providedclasses)
- [providedServices](../wiki/types.nope.IPackageDescription#providedservices)
- [requiredPackages](../wiki/types.nope.IPackageDescription#requiredpackages)
- [types](../wiki/types.nope.IPackageDescription#types)

## Properties

### activationHandlers

• **activationHandlers**: [`INopeActivationHanlder`](../wiki/types.nope#inopeactivationhanlder)[]

For Compatibility. The activation handlers are loaded after
an instance has been created.

**`Memberof`**

IPackageDescription

#### Defined in

[lib/types/nope/nopePackage.interface.ts:215](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackage.interface.ts#L215)

___

### autostart

• **autostart**: `Object`

An autostart Element.

**`Memberof`**

IPackageDescription

#### Index signature

▪ [index: `string`]: { `delay?`: `number` ; `params`: `any`[] ; `service`: `string`  }[]

#### Defined in

[lib/types/nope/nopePackage.interface.ts:189](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackage.interface.ts#L189)

___

### defaultInstances

• **defaultInstances**: { `options`: `Partial`<[`IInstanceCreationMsg`](../wiki/types.nope.IInstanceCreationMsg)\> ; `selector`: `string` \| `symbol`  }[]

List of Defaultly created Instances. (This can be adapted by the Programmer via the config.)

**`Memberof`**

IPackageDescription

#### Defined in

[lib/types/nope/nopePackage.interface.ts:156](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackage.interface.ts#L156)

___

### nameOfPackage

• **nameOfPackage**: `string`

Name of the Module.

**`Memberof`**

IPackageDescription

#### Defined in

[lib/types/nope/nopePackage.interface.ts:167](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackage.interface.ts#L167)

___

### providedClasses

• **providedClasses**: [`IClassDescription`](../wiki/types.nope.IClassDescription)[]

Element containing the classes of the module.

**`Memberof`**

IPackageDescription

#### Defined in

[lib/types/nope/nopePackage.interface.ts:138](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackage.interface.ts#L138)

___

### providedServices

• **providedServices**: { `options`: [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\> ; `service`: (...`args`: `any`[]) => [`IValidPromise`](../wiki/dispatcher#ivalidpromise)<`any`\>  }[]

Element containing functions of the module.

**`Memberof`**

IPackageDescription

#### Defined in

[lib/types/nope/nopePackage.interface.ts:145](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackage.interface.ts#L145)

___

### requiredPackages

• **requiredPackages**: `string`[]

Requried Assemblies.

**`Memberof`**

IPackageDescription

#### Defined in

[lib/types/nope/nopePackage.interface.ts:175](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackage.interface.ts#L175)

___

### types

• **types**: `T`

Element containing the Type-Identifiers

**`Memberof`**

IPackageDescription

#### Defined in

[lib/types/nope/nopePackage.interface.ts:207](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackage.interface.ts#L207)
