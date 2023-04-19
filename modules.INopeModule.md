# Interface: INopeModule

[modules](../wiki/modules).INopeModule

## Hierarchy

- [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)

  ↳ **`INopeModule`**

  ↳↳ [`IGenericNopeModule`](../wiki/modules.IGenericNopeModule)

## Implemented by

- [`NopeBaseModule`](../wiki/modules.NopeBaseModule)

## Properties

### \_markedElements

 **\_markedElements**: { `accessor`: `string` ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions) \| [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\> ; `type`: ``"event"`` \| ``"method"`` \| ``"prop"``  }[]

Internal Element, which is used to store elements, that should be added
automaticallay.

**`Memberof`**

INopeModule

___

### author

 **author**: [`IAuthor`](../wiki/modules.IAuthor)

The Author of the Module

**`Memberof`**

INopeModuleDescription

#### Inherited from

[INopeModuleDescription](../wiki/modules.INopeModuleDescription).[author](../wiki/modules.INopeModuleDescription#author)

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

[INopeModuleDescription](../wiki/modules.INopeModuleDescription).[description](../wiki/modules.INopeModuleDescription#description)

___

### events

 `Readonly` **events**: `Object`

#### Index signature

▪ [index: `string`]: [`IEventOptions`](../wiki/modules.IEventOptions)

#### Inherited from

[INopeModuleDescription](../wiki/modules.INopeModuleDescription).[events](../wiki/modules.INopeModuleDescription#events)

___

### identifier

 **identifier**: `string`

Name of the Module. The name of the module must be written in lowercase.

**`Memberof`**

INopeModuleDescription

#### Inherited from

[INopeModuleDescription](../wiki/modules.INopeModuleDescription).[identifier](../wiki/modules.INopeModuleDescription#identifier)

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

[INopeModuleDescription](../wiki/modules.INopeModuleDescription).[methods](../wiki/modules.INopeModuleDescription#methods)

___

### properties

 `Readonly` **properties**: `Object`

#### Index signature

▪ [index: `string`]: [`IEventOptions`](../wiki/modules.IEventOptions)

#### Inherited from

[INopeModuleDescription](../wiki/modules.INopeModuleDescription).[properties](../wiki/modules.INopeModuleDescription#properties)

___

### type

 `Readonly` **type**: `string`

Type of the Module

**`Memberof`**

INopeModuleDescription

#### Inherited from

[INopeModuleDescription](../wiki/modules.INopeModuleDescription).[type](../wiki/modules.INopeModuleDescription#type)

___

### uiLinks

 `Readonly` **uiLinks**: { `description`: `string` ; `link`: `string` ; `name`: `string`  }[]

#### Inherited from

[INopeModuleDescription](../wiki/modules.INopeModuleDescription).[uiLinks](../wiki/modules.INopeModuleDescription#uilinks)

___

### version

 **version**: [`IVersion`](../wiki/modules.IVersion)

Description of the provided Version of the Module.

**`Memberof`**

INopeModuleDescription

#### Inherited from

[INopeModuleDescription](../wiki/modules.INopeModuleDescription).[version](../wiki/modules.INopeModuleDescription#version)

## Methods

### dispose

**dispose**(): `Promise`<`void`\>

Function used to Dispose the Module.

**`Memberof`**

IBaseModule

#### Returns

`Promise`<`void`\>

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

___

### listMethods

**listMethods**(): `Promise`<{ `method`: (...`args`: `any`[]) => `Promise`<`any`\> ; `options`: [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\>  }[]\>

Function to list the available Functions of the module. This will hold all available functions
(dynamic and static functions).

**`Memberof`**

IBaseModule

#### Returns

`Promise`<{ `method`: (...`args`: `any`[]) => `Promise`<`any`\> ; `options`: [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\>  }[]\>

___

### listProperties

**listProperties**(): `Promise`<{ `observable`: [`INopeObservable`](../wiki/observables.INopeObservable)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions)  }[]\>

Function used to get an List of all registered Properties.

**`Memberof`**

IBaseModule

#### Returns

`Promise`<{ `observable`: [`INopeObservable`](../wiki/observables.INopeObservable)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions)  }[]\>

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

___

### toDescription

**toDescription**(): [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)

Function used to derive a parsable Description of the Module.

**`Memberof`**

INopeModule

#### Returns

[`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)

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
