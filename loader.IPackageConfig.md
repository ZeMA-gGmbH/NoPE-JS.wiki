# Interface: IPackageConfig

[loader](../wiki/loader).IPackageConfig

## Hierarchy

- `Partial`<[`IPackageDescription`](../wiki/types.nope.IPackageDescription)<`any`\>\>

  ↳ **`IPackageConfig`**

## Properties

### activationHandlers

 `Optional` **activationHandlers**: [`INopeActivationHanlder`](../wiki/types.nope#inopeactivationhanlder)[]

For Compatibility. The activation handlers are loaded after
an instance has been created.

**`Memberof`**

IPackageDescription

#### Inherited from

Partial.activationHandlers

___

### autostart

 `Optional` **autostart**: `Object`

An autostart Element.

**`Memberof`**

IPackageDescription

#### Index signature

▪ [index: `string`]: { `delay?`: `number` ; `params`: `any`[] ; `service`: `string`  }[]

#### Inherited from

Partial.autostart

___

### defaultInstances

 `Optional` **defaultInstances**: { `options`: `Partial`<[`IInstanceCreationMsg`](../wiki/types.nope.IInstanceCreationMsg)\> ; `selector`: `string` \| `symbol`  }[]

List of Defaultly created Instances. (This can be adapted by the Programmer via the config.)

**`Memberof`**

IPackageDescription

#### Inherited from

Partial.defaultInstances

___

### nameOfPackage

 `Optional` **nameOfPackage**: `string`

Name of the Module.

**`Memberof`**

IPackageDescription

#### Inherited from

Partial.nameOfPackage

___

### path

 **path**: `string`

___

### providedClasses

 `Optional` **providedClasses**: [`IClassDescription`](../wiki/types.nope.IClassDescription)[]

Element containing the classes of the module.

**`Memberof`**

IPackageDescription

#### Inherited from

Partial.providedClasses

___

### providedServices

 `Optional` **providedServices**: { `options`: [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\> ; `service`: (...`args`: `any`[]) => [`IValidPromise`](../wiki/dispatcher#ivalidpromise)<`any`\>  }[]

Element containing functions of the module.

**`Memberof`**

IPackageDescription

#### Inherited from

Partial.providedServices

___

### requiredPackages

 `Optional` **requiredPackages**: `string`[]

Requried Assemblies.

**`Memberof`**

IPackageDescription

#### Inherited from

Partial.requiredPackages

___

### types

 `Optional` **types**: `any`

Element containing the Type-Identifiers

**`Memberof`**

IPackageDescription

#### Inherited from

Partial.types
