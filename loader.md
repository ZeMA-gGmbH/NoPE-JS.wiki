# Namespace: loader

## Table of contents

### Classes

- [NopePackageLoader](../wiki/loader.NopePackageLoader)

### Interfaces

- [IConfigFile](../wiki/loader.IConfigFile)
- [IPackageConfig](../wiki/loader.IPackageConfig)

### Functions

- [generateNopeBasicPackage](../wiki/loader#generatenopebasicpackage)
- [getPackageLoader](../wiki/loader#getpackageloader)
- [listFunctions](../wiki/loader#listfunctions)
- [listPackages](../wiki/loader#listpackages)
- [loadFunctions](../wiki/loader#loadfunctions)
- [loadPackages](../wiki/loader#loadpackages)
- [writeDefaultConfig](../wiki/loader#writedefaultconfig)

## Functions

### generateNopeBasicPackage

▸ **generateNopeBasicPackage**(`options`, `singleton?`): [`IPackageDescription`](../wiki/types.nope.IPackageDescription)<{ `communicationLayer`: `symbol` = COMMUNICATION\_LAYER; `dispatcher`: `symbol` = DISPATCHER\_INSTANCE; `dispatcherOptions`: `symbol` = DISPATCHER\_OPTIONS; `emitter`: `symbol` = EMITTER\_INSTANCE; `emitterFactory`: `symbol` = EMITTER\_FACTORY; `observable`: `symbol` = OBSERVABLE\_INSTANCE; `observableFactory`: `symbol` = OBSERVABLE\_FACTORY }\>

Generates the Default Package, containing all relevant elements of the
nope-package. This package is used by the [NopePackageLoader](../wiki/loader.NopePackageLoader) to
provided a basic package, which could be used for injecting different
nope-elements into other elements. (To make use of injection, checkout https://inversify.io/)

**`Export`**

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `options` | [`INopeDispatcherOptions`](../wiki/dispatcher#inopedispatcheroptions) | `undefined` | ommunicationLayer The Layer, which should be used. |
| `singleton` | `boolean` | `false` | Enables a Single Dispatcher in a Process. Otherwise multiple Dispatchers are used. |

#### Returns

[`IPackageDescription`](../wiki/types.nope.IPackageDescription)<{ `communicationLayer`: `symbol` = COMMUNICATION\_LAYER; `dispatcher`: `symbol` = DISPATCHER\_INSTANCE; `dispatcherOptions`: `symbol` = DISPATCHER\_OPTIONS; `emitter`: `symbol` = EMITTER\_INSTANCE; `emitterFactory`: `symbol` = EMITTER\_FACTORY; `observable`: `symbol` = OBSERVABLE\_INSTANCE; `observableFactory`: `symbol` = OBSERVABLE\_FACTORY }\>

#### Defined in

[lib/loader/generateNopeBasicPackage.ts:41](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/loader/generateNopeBasicPackage.ts#L41)

___

### getPackageLoader

▸ **getPackageLoader**(`dispatcherOptions`, `options?`): [`INopePackageLoader`](../wiki/types.nope.INopePackageLoader)

Function to extract the Package-Loader. This one here includes file access.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `dispatcherOptions` | [`INopeDispatcherOptions`](../wiki/dispatcher#inopedispatcheroptions) | The provided options for the Dispatcher |
| `options` | `Object` | Settings for the creation of the Dispatcher etc. |
| `options.dispatcherConstructorClass?` | [`IDispatcherConstructor`](../wiki/dispatcher.IDispatcherConstructor) | - |
| `options.packageLoaderConstructorClass?` | [`INopePackageLoaderConstructor`](../wiki/types.nope.INopePackageLoaderConstructor) | - |
| `options.singleton?` | `boolean` | - |
| `options.useBaseServices?` | `boolean` | - |

#### Returns

[`INopePackageLoader`](../wiki/types.nope.INopePackageLoader)

The Package loader.

#### Defined in

[lib/loader/getPackageLoader.nodejs.ts:21](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/loader/getPackageLoader.nodejs.ts#L21)

___

### listFunctions

▸ **listFunctions**(`dir?`): `Promise`<{ `content`: `any` ; `path`: `string`  }[]\>

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `dir` | `string` | `"./modules"` |

#### Returns

`Promise`<{ `content`: `any` ; `path`: `string`  }[]\>

#### Defined in

[lib/loader/loadPackages.ts:72](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/loader/loadPackages.ts#L72)

___

### listPackages

▸ **listPackages**(`dir?`): `Promise`<{ `package`: [`IPackageDescription`](../wiki/types.nope.IPackageDescription)<`any`\> ; `path`: `string`  }[]\>

List the available Packages

**`Export`**

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `dir?` | `string` | `"./modules"` |

#### Returns

`Promise`<{ `package`: [`IPackageDescription`](../wiki/types.nope.IPackageDescription)<`any`\> ; `path`: `string`  }[]\>

#### Defined in

[lib/loader/loadPackages.ts:44](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/loader/loadPackages.ts#L44)

___

### loadFunctions

▸ **loadFunctions**(`loader`, `filename?`, `delay?`): `Promise`<`any`[]\>

Helper to read function provided in the defined configuration.

**`Author`**

M.Karkowski

**`Export`**

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `loader` | [`INopePackageLoader`](../wiki/types.nope.INopePackageLoader) | `undefined` |
| `filename?` | `string` | `undefined` |
| `delay` | `number` | `2` |

#### Returns

`Promise`<`any`[]\>

#### Defined in

[lib/loader/loadPackages.ts:235](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/loader/loadPackages.ts#L235)

___

### loadPackages

▸ **loadPackages**(`loader`, `filename?`, `delay?`): `Promise`<`void`\>

Function to load the Packages.

**`Export`**

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `loader` | [`INopePackageLoader`](../wiki/types.nope.INopePackageLoader) | `undefined` |
| `filename` | `string` | `undefined` |
| `delay` | `number` | `2` |

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/loader/loadPackages.ts:146](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/loader/loadPackages.ts#L146)

___

### writeDefaultConfig

▸ **writeDefaultConfig**(`dir?`, `filename?`): `Promise`<`void`\>

Helper Function to write a default configuration.

**`Export`**

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `dir?` | `string` | `"./modules"` |
| `filename?` | `string` | `undefined` |

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/loader/loadPackages.ts:106](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/loader/loadPackages.ts#L106)
