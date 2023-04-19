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

## Properties

### activationHandlers

 **activationHandlers**: [`INopeActivationHanlder`](../wiki/types.nope#inopeactivationhanlder)[]

For Compatibility. The activation handlers are loaded after
an instance has been created.

**`Memberof`**

IPackageDescription

___

### autostart

 **autostart**: `Object`

An autostart Element.

**`Memberof`**

IPackageDescription

#### Index signature

▪ [index: `string`]: { `delay?`: `number` ; `params`: `any`[] ; `service`: `string`  }[]

___

### defaultInstances

 **defaultInstances**: { `options`: `Partial`<[`IInstanceCreationMsg`](../wiki/types.nope.IInstanceCreationMsg)\> ; `selector`: `string` \| `symbol`  }[]

List of Defaultly created Instances. (This can be adapted by the Programmer via the config.)

**`Memberof`**

IPackageDescription

___

### nameOfPackage

 **nameOfPackage**: `string`

Name of the Module.

**`Memberof`**

IPackageDescription

___

### providedClasses

 **providedClasses**: [`IClassDescription`](../wiki/types.nope.IClassDescription)[]

Element containing the classes of the module.

**`Memberof`**

IPackageDescription

___

### providedServices

 **providedServices**: { `options`: [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\> ; `service`: (...`args`: `any`[]) => [`IValidPromise`](../wiki/dispatcher#ivalidpromise)<`any`\>  }[]

Element containing functions of the module.

**`Memberof`**

IPackageDescription

___

### requiredPackages

 **requiredPackages**: `string`[]

Requried Assemblies.

**`Memberof`**

IPackageDescription

___

### types

 **types**: `T`

Element containing the Type-Identifiers

**`Memberof`**

IPackageDescription
