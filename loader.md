# Namespace: loader

## Classes

- [NopePackageLoader](../wiki/loader.NopePackageLoader)

## Interfaces

- [IConfigFile](../wiki/loader.IConfigFile)
- [IPackageConfig](../wiki/loader.IPackageConfig)

## Functions

### generateNopeBasicPackage

**generateNopeBasicPackage**(`options`, `singleton?`): [`IPackageDescription`](../wiki/types.nope.IPackageDescription)<{ `communicationLayer`: `symbol` = COMMUNICATION\_LAYER; `dispatcher`: `symbol` = DISPATCHER\_INSTANCE; `dispatcherOptions`: `symbol` = DISPATCHER\_OPTIONS; `emitter`: `symbol` = EMITTER\_INSTANCE; `emitterFactory`: `symbol` = EMITTER\_FACTORY; `observable`: `symbol` = OBSERVABLE\_INSTANCE; `observableFactory`: `symbol` = OBSERVABLE\_FACTORY }\>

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

___

### getPackageLoader

**getPackageLoader**(`dispatcherOptions`, `options?`): [`INopePackageLoader`](../wiki/types.nope.INopePackageLoader)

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

___

### listFunctions

**listFunctions**(`dir?`): `Promise`<{ `content`: `any` ; `path`: `string`  }[]\>

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `dir` | `string` | `"./modules"` |

#### Returns

`Promise`<{ `content`: `any` ; `path`: `string`  }[]\>

___

### listPackages

**listPackages**(`dir?`): `Promise`<{ `package`: [`IPackageDescription`](../wiki/types.nope.IPackageDescription)<`any`\> ; `path`: `string`  }[]\>

List the available Packages

**`Export`**

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `dir?` | `string` | `"./modules"` |

#### Returns

`Promise`<{ `package`: [`IPackageDescription`](../wiki/types.nope.IPackageDescription)<`any`\> ; `path`: `string`  }[]\>

___

### loadFunctions

**loadFunctions**(`loader`, `filename?`, `delay?`): `Promise`<`any`[]\>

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

___

### loadPackages

**loadPackages**(`loader`, `filename?`, `delay?`): `Promise`<`void`\>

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

___

### writeDefaultConfig

**writeDefaultConfig**(`dir?`, `filename?`): `Promise`<`void`\>

Helper Function to write a default configuration.

**`Export`**

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `dir?` | `string` | `"./modules"` |
| `filename?` | `string` | `undefined` |

#### Returns

`Promise`<`void`\>
