# Class: NopePackageLoader

[loader](../wiki/loader).NopePackageLoader

Helper Class to Build an inversify Container.

**`Export`**

**`Implements`**

## Hierarchy

- `NopePackageLoader`

  ↳ **`NopePackageLoader`**

## Table of contents

### Constructors

- [constructor](../wiki/loader.NopePackageLoader#constructor)

### Properties

- [\_logger](../wiki/loader.NopePackageLoader#_logger)
- [availableElements](../wiki/loader.NopePackageLoader#availableelements)
- [container](../wiki/loader.NopePackageLoader#container)
- [packages](../wiki/loader.NopePackageLoader#packages)

### Accessors

- [activationHandlers](../wiki/loader.NopePackageLoader#activationhandlers)
- [dispatcher](../wiki/loader.NopePackageLoader#dispatcher)

### Methods

- [addActivationHandler](../wiki/loader.NopePackageLoader#addactivationhandler)
- [addContainers](../wiki/loader.NopePackageLoader#addcontainers)
- [addDecoratedElements](../wiki/loader.NopePackageLoader#adddecoratedelements)
- [addDescription](../wiki/loader.NopePackageLoader#adddescription)
- [addPackage](../wiki/loader.NopePackageLoader#addpackage)
- [dispose](../wiki/loader.NopePackageLoader#dispose)
- [generateInstances](../wiki/loader.NopePackageLoader#generateinstances)
- [loadPackageFile](../wiki/loader.NopePackageLoader#loadpackagefile)
- [provideLinkedServices](../wiki/loader.NopePackageLoader#providelinkedservices)
- [reset](../wiki/loader.NopePackageLoader#reset)

## Constructors

### constructor

• **new NopePackageLoader**()

#### Inherited from

NopePackageLoader.constructor

#### Defined in

[lib/loader/nopePackageLoader.ts:512](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/loader/nopePackageLoader.ts#L512)

## Properties

### \_logger

• **\_logger**: [`ILogger`](../wiki/logger.ILogger)

#### Inherited from

NopePackageLoader.\_logger

#### Defined in

[lib/loader/nopePackageLoader.ts:44](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/loader/nopePackageLoader.ts#L44)

___

### availableElements

• **availableElements**: [`IClassDescriptor`](../wiki/types.nope.IClassDescriptor)<[`INopeModule`](../wiki/modules.INopeModule)\>[]

#### Inherited from

NopePackageLoader.availableElements

#### Defined in

[lib/loader/nopePackageLoader.ts:111](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/loader/nopePackageLoader.ts#L111)

___

### container

• **container**: `Container`

The Inversify-Container see https://github.com/inversify/InversifyJS

**`Memberof`**

NopePackageLoader

#### Inherited from

NopePackageLoader.container

#### Defined in

[lib/loader/nopePackageLoader.ts:499](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/loader/nopePackageLoader.ts#L499)

___

### packages

• **packages**: `Object` = `{}`

#### Index signature

▪ [index: `string`]: [`IPackageDescription`](../wiki/types.nope.IPackageDescription)<`any`\>

#### Inherited from

NopePackageLoader.packages

#### Defined in

[lib/loader/nopePackageLoader.ts:516](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/loader/nopePackageLoader.ts#L516)

## Accessors

### activationHandlers

• `get` **activationHandlers**(): [`INopeActivationHanlder`](../wiki/types.nope#inopeactivationhanlder)[]

#### Returns

[`INopeActivationHanlder`](../wiki/types.nope#inopeactivationhanlder)[]

#### Inherited from

NopePackageLoader.activationHandlers

#### Defined in

[lib/loader/nopePackageLoader.ts:46](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/loader/nopePackageLoader.ts#L46)

___

### dispatcher

• `get` **dispatcher**(): [`INopeDispatcher`](../wiki/dispatcher.INopeDispatcher)

#### Returns

[`INopeDispatcher`](../wiki/dispatcher.INopeDispatcher)

#### Inherited from

NopePackageLoader.dispatcher

#### Defined in

[lib/loader/nopePackageLoader.ts:75](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/loader/nopePackageLoader.ts#L75)

## Methods

### addActivationHandler

▸ **addActivationHandler**(`func`): `Promise`<`void`\>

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

#### Defined in

[lib/loader/nopePackageLoader.ts:56](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/loader/nopePackageLoader.ts#L56)

___

### addContainers

▸ **addContainers**(`container`): `void`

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

#### Defined in

[lib/loader/nopePackageLoader.ts:90](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/loader/nopePackageLoader.ts#L90)

___

### addDecoratedElements

▸ **addDecoratedElements**(`options?`): `Promise`<`void`\>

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

#### Defined in

[lib/loader/nopePackageLoader.ts:735](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/loader/nopePackageLoader.ts#L735)

___

### addDescription

▸ **addDescription**(`_elements`, `_instance?`): `Promise`<`void`\>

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

#### Defined in

[lib/loader/nopePackageLoader.ts:184](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/loader/nopePackageLoader.ts#L184)

___

### addPackage

▸ **addPackage**(`element`): `Promise`<`void`\>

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

#### Defined in

[lib/loader/nopePackageLoader.ts:527](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/loader/nopePackageLoader.ts#L527)

___

### dispose

▸ **dispose**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Inherited from

NopePackageLoader.dispose

#### Defined in

[lib/loader/nopePackageLoader.ts:808](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/loader/nopePackageLoader.ts#L808)

___

### generateInstances

▸ **generateInstances**(`testRequirements?`): `Promise`<`void`\>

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

#### Defined in

[lib/loader/nopePackageLoader.ts:619](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/loader/nopePackageLoader.ts#L619)

___

### loadPackageFile

▸ **loadPackageFile**(`path`, `useAutostart?`, `useInstance?`): `Promise`<`void`\>

A Method, to load a package file, located at the given path.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `path` | `string` | `undefined` | Path to the `javascript` file |
| `useAutostart` | `boolean` | `true` | Flag to enable / disable the Autostart |
| `useInstance` | `boolean` | `true` | Flag to enable / disable considering the Instances. |

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/loader/nopePackageLoader.nodejs.ts:28](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/loader/nopePackageLoader.nodejs.ts#L28)

___

### provideLinkedServices

▸ **provideLinkedServices**(): `Promise`<`void`\>

Helper to provide all linked services.

#### Returns

`Promise`<`void`\>

#### Inherited from

NopePackageLoader.provideLinkedServices

#### Defined in

[lib/loader/nopePackageLoader.ts:712](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/loader/nopePackageLoader.ts#L712)

___

### reset

▸ **reset**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Inherited from

NopePackageLoader.reset

#### Defined in

[lib/loader/nopePackageLoader.ts:501](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/loader/nopePackageLoader.ts#L501)
