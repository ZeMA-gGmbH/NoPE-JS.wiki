# Interface: IGenericNopeModule

[modules](../wiki/modules).IGenericNopeModule

## Hierarchy

- [`INopeModule`](../wiki/modules.INopeModule)

  ↳ **`IGenericNopeModule`**

## Properties

### \_markedElements

 **\_markedElements**: { `accessor`: `string` ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions) \| [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\> ; `type`: ``"event"`` \| ``"method"`` \| ``"prop"``  }[]

Internal Element, which is used to store elements, that should be added
automaticallay.

**`Memberof`**

INopeModule

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[_markedElements](../wiki/modules.INopeModule#_markedelements)

___

### author

 **author**: [`IAuthor`](../wiki/modules.IAuthor)

The Author of the Module

**`Memberof`**

INopeModuleDescription

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[author](../wiki/modules.INopeModule#author)

___

### description

 **description**: `string`

A Description of the Module. This is used to describe roughly
what the module is capable of doing. Consider this as Module
a kind of Documentation. Based on the fact, that the module
will be offered in the Network, provide a meaning full documentation

**`Memberof`**

INopeModuleDescription

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[description](../wiki/modules.INopeModule#description)

___

### dynamicInstanceMethods

 **dynamicInstanceMethods**: `Object`

#### Index signature

▪ [index: `string`]: <T\>(...`args`: `any`) => [`INopePromise`](../wiki/promises.INopePromise)<`T`\>

___

### dynamicInstanceMethodsWithOptions

 **dynamicInstanceMethodsWithOptions**: `Object`

#### Index signature

▪ [index: `string`]: <T\>(`options`: `Partial`<[`ICallOptions`](../wiki/types.nope.ICallOptions)\>, ...`args`: `any`) => [`INopePromise`](../wiki/promises.INopePromise)<`T`\>

___

### dynamicInstanceProperties

 **dynamicInstanceProperties**: `Object`

#### Index signature

▪ [index: `string`]: [`INopeObservable`](../wiki/observables.INopeObservable)<`any`\>

___

### events

 `Readonly` **events**: `Object`

#### Index signature

▪ [index: `string`]: [`IEventOptions`](../wiki/modules.IEventOptions)

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[events](../wiki/modules.INopeModule#events)

___

### identifier

 **identifier**: `string`

Name of the Module. The name of the module must be written in lowercase.

**`Memberof`**

INopeModuleDescription

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[identifier](../wiki/modules.INopeModule#identifier)

___

### methods

 `Readonly` **methods**: `Object`

Contains the provided functions.

> **key** = `id` of the function

**`Memberof`**

INopeModuleDescription

#### Index signature

▪ [index: `string`]: [`IServiceOptions`](../wiki/modules.IServiceOptions)

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[methods](../wiki/modules.INopeModule#methods)

___

### properties

 `Readonly` **properties**: `Object`

#### Index signature

▪ [index: `string`]: [`IEventOptions`](../wiki/modules.IEventOptions)

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[properties](../wiki/modules.INopeModule#properties)

___

### type

 `Readonly` **type**: `string`

Type of the Module

**`Memberof`**

INopeModuleDescription

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[type](../wiki/modules.INopeModule#type)

___

### uiLinks

 `Readonly` **uiLinks**: { `description`: `string` ; `link`: `string` ; `name`: `string`  }[]

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[uiLinks](../wiki/modules.INopeModule#uilinks)

___

### version

 **version**: [`IVersion`](../wiki/modules.IVersion)

Description of the provided Version of the Module.

**`Memberof`**

INopeModuleDescription

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[version](../wiki/modules.INopeModule#version)

## Methods

### dispose

**dispose**(): `Promise`<`void`\>

Function used to Dispose the Module.

**`Memberof`**

IBaseModule

#### Returns

`Promise`<`void`\>

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[dispose](../wiki/modules.INopeModule#dispose)

___

### getIdentifierOf

**getIdentifierOf**(`propOrFunc`): `string`

Helper Function, to extract the Name of the Property or the Identifier.

**`Memberof`**

INopeModule

#### Parameters

| Name | Type |
| :------ | :------ |
| `propOrFunc` | [`INopeObservable`](../wiki/observables.INopeObservable)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> \| (...`args`: `any`[]) => `Promise`<`any`\> |

#### Returns

`string`

{string}

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[getIdentifierOf](../wiki/modules.INopeModule#getidentifierof)

___

### init

**init**(`...args`): `Promise`<`void`\>

Function used to initialze the Module.

**`Memberof`**

IBaseModule

#### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | `any`[] |

#### Returns

`Promise`<`void`\>

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[init](../wiki/modules.INopeModule#init)

___

### listMethods

**listMethods**(): `Promise`<{ `method`: (...`args`: `any`[]) => `Promise`<`any`\> ; `options`: [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\>  }[]\>

Function to list the available Functions of the module. This will hold all available functions
(dynamic and static functions).

**`Memberof`**

IBaseModule

#### Returns

`Promise`<{ `method`: (...`args`: `any`[]) => `Promise`<`any`\> ; `options`: [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\>  }[]\>

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[listMethods](../wiki/modules.INopeModule#listmethods)

___

### listProperties

**listProperties**(): `Promise`<{ `observable`: [`INopeObservable`](../wiki/observables.INopeObservable)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions)  }[]\>

Function used to get an List of all registered Properties.

**`Memberof`**

IBaseModule

#### Returns

`Promise`<{ `observable`: [`INopeObservable`](../wiki/observables.INopeObservable)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions)  }[]\>

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[listProperties](../wiki/modules.INopeModule#listproperties)

___

### registerMethod

**registerMethod**(`name`, `method`, `options`): `Promise`<`void`\>

Function used to register a Function

**`Memberof`**

IBaseModule

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | Name of the Function |
| `method` | (...`args`: `any`[]) => `Promise`<`any`\> | The Function |
| `options` | [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\> | The Options used during subscription |

#### Returns

`Promise`<`void`\>

{Promise<void>}

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[registerMethod](../wiki/modules.INopeModule#registermethod)

___

### registerProperty

**registerProperty**<`T`, `S`, `G`\>(`name`, `observable`, `options`): `Promise`<`void`\>

Function to Register a Property. If called for an existing Property, the Data will be
updated.

**`Memberof`**

IBaseModule

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | `T` | Internal Type |
| `S` | `T` | Setter Type |
| `G` | `T` | Getter Type |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | Name of the Property. |
| `observable` | [`INopeObservable`](../wiki/observables.INopeObservable)<`T`, `S`, `G`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> | The Observable. |
| `options` | [`IEventOptions`](../wiki/modules.IEventOptions) | The Options which are used during registering the Observable. |

#### Returns

`Promise`<`void`\>

{Promise<void>}

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[registerProperty](../wiki/modules.INopeModule#registerproperty)

___

### toDescription

**toDescription**(): [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)

Function used to derive a parsable Description of the Module.

**`Memberof`**

INopeModule

#### Returns

[`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[toDescription](../wiki/modules.INopeModule#todescription)

___

### unregisterFunction

**unregisterFunction**(`name`): `Promise`<`void`\>

Function used to unregister a Function

**`Memberof`**

IBaseModule

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | Name of the Function. |

#### Returns

`Promise`<`void`\>

{Promise<void>}

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[unregisterFunction](../wiki/modules.INopeModule#unregisterfunction)

___

### unregisterProperty

**unregisterProperty**(`name`): `Promise`<`void`\>

Function used to unregister a Property

**`Memberof`**

IBaseModule

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | Name of the Property. |

#### Returns

`Promise`<`void`\>

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[unregisterProperty](../wiki/modules.INopeModule#unregisterproperty)
