# Interface: IPackageConfig

[loader](../wiki/loader).IPackageConfig

## Hierarchy

- `Partial`<[`IPackageDescription`](../wiki/types.nope.IPackageDescription)<`any`\>\>

  ↳ **`IPackageConfig`**

## Table of contents

### Properties

- [activationHandlers](../wiki/loader.IPackageConfig#activationhandlers)
- [autostart](../wiki/loader.IPackageConfig#autostart)
- [defaultInstances](../wiki/loader.IPackageConfig#defaultinstances)
- [nameOfPackage](../wiki/loader.IPackageConfig#nameofpackage)
- [path](../wiki/loader.IPackageConfig#path)
- [providedClasses](../wiki/loader.IPackageConfig#providedclasses)
- [providedServices](../wiki/loader.IPackageConfig#providedservices)
- [requiredPackages](../wiki/loader.IPackageConfig#requiredpackages)
- [types](../wiki/loader.IPackageConfig#types)

## Properties

### activationHandlers

• `Optional` **activationHandlers**: [`INopeActivationHanlder`](../wiki/types.nope#inopeactivationhanlder)[]

For Compatibility. The activation handlers are loaded after
an instance has been created.

**`Memberof`**

IPackageDescription

#### Inherited from

Partial.activationHandlers

#### Defined in

[lib/types/nope/nopePackage.interface.ts:215](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackage.interface.ts#L215)

___

### autostart

• `Optional` **autostart**: `Object`

An autostart Element.

**`Memberof`**

IPackageDescription

#### Index signature

▪ [index: `string`]: { `delay?`: `number` ; `params`: `any`[] ; `service`: `string`  }[]

#### Inherited from

Partial.autostart

#### Defined in

[lib/types/nope/nopePackage.interface.ts:189](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackage.interface.ts#L189)

___

### defaultInstances

• `Optional` **defaultInstances**: { `options`: `Partial`<[`IInstanceCreationMsg`](../wiki/types.nope.IInstanceCreationMsg)\> ; `selector`: `string` \| `symbol`  }[]

List of Defaultly created Instances. (This can be adapted by the Programmer via the config.)

**`Memberof`**

IPackageDescription

#### Inherited from

Partial.defaultInstances

#### Defined in

[lib/types/nope/nopePackage.interface.ts:156](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackage.interface.ts#L156)

___

### nameOfPackage

• `Optional` **nameOfPackage**: `string`

Name of the Module.

**`Memberof`**

IPackageDescription

#### Inherited from

Partial.nameOfPackage

#### Defined in

[lib/types/nope/nopePackage.interface.ts:167](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackage.interface.ts#L167)

___

### path

• **path**: `string`

#### Defined in

[lib/loader/loadPackages.ts:26](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/loader/loadPackages.ts#L26)

___

### providedClasses

• `Optional` **providedClasses**: [`IClassDescription`](../wiki/types.nope.IClassDescription)[]

Element containing the classes of the module.

**`Memberof`**

IPackageDescription

#### Inherited from

Partial.providedClasses

#### Defined in

[lib/types/nope/nopePackage.interface.ts:138](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackage.interface.ts#L138)

___

### providedServices

• `Optional` **providedServices**: { `options`: [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\> ; `service`: (...`args`: `any`[]) => [`IValidPromise`](../wiki/dispatcher#ivalidpromise)<`any`\>  }[]

Element containing functions of the module.

**`Memberof`**

IPackageDescription

#### Inherited from

Partial.providedServices

#### Defined in

[lib/types/nope/nopePackage.interface.ts:145](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackage.interface.ts#L145)

___

### requiredPackages

• `Optional` **requiredPackages**: `string`[]

Requried Assemblies.

**`Memberof`**

IPackageDescription

#### Inherited from

Partial.requiredPackages

#### Defined in

[lib/types/nope/nopePackage.interface.ts:175](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackage.interface.ts#L175)

___

### types

• `Optional` **types**: `any`

Element containing the Type-Identifiers

**`Memberof`**

IPackageDescription

#### Inherited from

Partial.types

#### Defined in

[lib/types/nope/nopePackage.interface.ts:207](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackage.interface.ts#L207)
