# Class: NopePackageLoader

[loader](../wiki/loader).NopePackageLoader

Helper Class to Build an inversify Container.

**`Export`**

**`Implements`**

## Hierarchy

- `NopePackageLoader`

  ↳ **`NopePackageLoader`**

## Constructors

### constructor

**new NopePackageLoader**()

#### Inherited from

NopePackageLoader.constructor

## Properties

### \_logger

 **\_logger**: [`ILogger`](../wiki/logger.ILogger)

#### Inherited from

NopePackageLoader.\_logger

___

### availableElements

 **availableElements**: [`IClassDescriptor`](../wiki/types.nope.IClassDescriptor)<[`INopeModule`](../wiki/modules.INopeModule)\>[]

#### Inherited from

NopePackageLoader.availableElements

___

### container

 **container**: `Container`

The Inversify-Container see https://github.com/inversify/InversifyJS

**`Memberof`**

NopePackageLoader

#### Inherited from

NopePackageLoader.container

___

### packages

 **packages**: `Object` = `{}`

#### Index signature

▪ [index: `string`]: [`IPackageDescription`](../wiki/types.nope.IPackageDescription)<`any`\>

#### Inherited from

NopePackageLoader.packages

## Accessors

### activationHandlers

`get` **activationHandlers**(): [`INopeActivationHanlder`](../wiki/types.nope#inopeactivationhanlder)[]

#### Returns

[`INopeActivationHanlder`](../wiki/types.nope#inopeactivationhanlder)[]

#### Inherited from

NopePackageLoader.activationHandlers

___

### dispatcher

`get` **dispatcher**(): [`INopeDispatcher`](../wiki/dispatcher.INopeDispatcher)

#### Returns

[`INopeDispatcher`](../wiki/dispatcher.INopeDispatcher)

#### Inherited from

NopePackageLoader.dispatcher

## Methods

### addActivationHandler

**addActivationHandler**(`func`): `Promise`<`void`\>

Adds an Activation Handler. (Those are called, after an Object has been created)

**`Memberof`**

NopePackageLoader

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | [`INopeActivationHanlder`](../wiki/types.nope#inopeactivationhanlder) \| [`INopeActivationHanlder`](../wiki/types.nope#inopeactivationhanlder)[] | The Corresponding Method which will be called. |

#### Returns

`Promise`<`void`\>

#### Inherited from

NopePackageLoader.addActivationHandler

___

### addContainers

**addContainers**(`container`): `void`

Adds the Container to the given Container.

**`Memberof`**

NopePackageLoader

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `container` | `Container` | the Container, that should be merged |

#### Returns

`void`

#### Inherited from

NopePackageLoader.addContainers

___

### addDecoratedElements

**addDecoratedElements**(`options?`): `Promise`<`void`\>

Function to load all decorated elements with the decorators `exportAsNopeService`

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Object` |
| `options.addClassCallback?` | (`options`: [`INopeModule`](../wiki/modules.INopeModule)) => `Promise`<`boolean`\> |
| `options.addServiceCallback?` | (`options`: [`IexportAsNopeServiceParameters`](../wiki/decorators#iexportasnopeserviceparameters)) => `Promise`<`boolean`\> |
| `options.consider?` | (``"services"`` \| ``"classes"``)[] |

#### Returns

`Promise`<`void`\>

#### Inherited from

NopePackageLoader.addDecoratedElements

___

### addDescription

**addDescription**(`_elements`, `_instance?`): `Promise`<`void`\>

Method to add an Element to the Build

**`Memberof`**

NopePackageLoader

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `_elements` | [`IClassDescriptor`](../wiki/types.nope.IClassDescriptor)<[`INopeModule`](../wiki/modules.INopeModule)\>[] | `undefined` | Definition containing the Elements that should be added |
| `_instance` | `NopePackageLoader` | `null` | - |

#### Returns

`Promise`<`void`\>

#### Inherited from

NopePackageLoader.addDescription

___

### addPackage

**addPackage**(`element`): `Promise`<`void`\>

Loader Function. This function will register all provided functions,
create the desired instances. Additionally it will add all descriptors.

**`Memberof`**

NopePackageLoader

#### Parameters

| Name | Type |
| :------ | :------ |
| `element` | [`IPackageDescription`](../wiki/types.nope.IPackageDescription)<`any`\> |

#### Returns

`Promise`<`void`\>

#### Inherited from

NopePackageLoader.addPackage

___

### dispose

**dispose**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Inherited from

NopePackageLoader.dispose

___

### generateInstances

**generateInstances**(`testRequirements?`): `Promise`<`void`\>

Function to initialize all the instances.

**`Memberof`**

NopePackageLoader

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `testRequirements?` | `boolean` | `true` |

#### Returns

`Promise`<`void`\>

#### Inherited from

NopePackageLoader.generateInstances

___

### loadPackageFile

**loadPackageFile**(`path`, `useAutostart?`, `useInstance?`): `Promise`<`void`\>

A Method, to load a package file, located at the given path.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `path` | `string` | `undefined` | Path to the `javascript` file |
| `useAutostart` | `boolean` | `true` | Flag to enable / disable the Autostart |
| `useInstance` | `boolean` | `true` | Flag to enable / disable considering the Instances. |

#### Returns

`Promise`<`void`\>

___

### provideLinkedServices

**provideLinkedServices**(): `Promise`<`void`\>

Helper to provide all linked services.

#### Returns

`Promise`<`void`\>

#### Inherited from

NopePackageLoader.provideLinkedServices

___

### reset

**reset**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Inherited from

NopePackageLoader.reset
