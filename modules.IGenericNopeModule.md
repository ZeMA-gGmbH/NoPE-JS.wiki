# Interface: IGenericNopeModule

[modules](../wiki/modules).IGenericNopeModule

## Hierarchy

- [`INopeModule`](../wiki/modules.INopeModule)

  ↳ **`IGenericNopeModule`**

## Table of contents

### Properties

- [\_markedElements](../wiki/modules.IGenericNopeModule#_markedelements)
- [author](../wiki/modules.IGenericNopeModule#author)
- [description](../wiki/modules.IGenericNopeModule#description)
- [dynamicInstanceMethods](../wiki/modules.IGenericNopeModule#dynamicinstancemethods)
- [dynamicInstanceMethodsWithOptions](../wiki/modules.IGenericNopeModule#dynamicinstancemethodswithoptions)
- [dynamicInstanceProperties](../wiki/modules.IGenericNopeModule#dynamicinstanceproperties)
- [events](../wiki/modules.IGenericNopeModule#events)
- [identifier](../wiki/modules.IGenericNopeModule#identifier)
- [methods](../wiki/modules.IGenericNopeModule#methods)
- [properties](../wiki/modules.IGenericNopeModule#properties)
- [type](../wiki/modules.IGenericNopeModule#type)
- [uiLinks](../wiki/modules.IGenericNopeModule#uilinks)
- [version](../wiki/modules.IGenericNopeModule#version)

### Methods

- [dispose](../wiki/modules.IGenericNopeModule#dispose)
- [getIdentifierOf](../wiki/modules.IGenericNopeModule#getidentifierof)
- [init](../wiki/modules.IGenericNopeModule#init)
- [listMethods](../wiki/modules.IGenericNopeModule#listmethods)
- [listProperties](../wiki/modules.IGenericNopeModule#listproperties)
- [registerMethod](../wiki/modules.IGenericNopeModule#registermethod)
- [registerProperty](../wiki/modules.IGenericNopeModule#registerproperty)
- [toDescription](../wiki/modules.IGenericNopeModule#todescription)
- [unregisterFunction](../wiki/modules.IGenericNopeModule#unregisterfunction)
- [unregisterProperty](../wiki/modules.IGenericNopeModule#unregisterproperty)

## Properties

### \_markedElements

• **\_markedElements**: { `accessor`: `string` ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions) \| [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\> ; `type`: ``"event"`` \| ``"method"`` \| ``"prop"``  }[]

Internal Element, which is used to store elements, that should be added
automaticallay.

**`Memberof`**

INopeModule

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[_markedElements](../wiki/modules.INopeModule#_markedelements)

#### Defined in

[lib/types/nope/nopeModule.interface.ts:218](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L218)

___

### author

• **author**: [`IAuthor`](../wiki/modules.IAuthor)

The Author of the Module

**`Memberof`**

INopeModuleDescription

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[author](../wiki/modules.INopeModule#author)

#### Defined in

[lib/types/nope/nopeModule.interface.ts:75](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L75)

___

### description

• **description**: `string`

A Description of the Module. This is used to describe roughly
what the module is capable of doing. Consider this as Module
a kind of Documentation. Based on the fact, that the module
will be offered in the Network, provide a meaning full documentation

**`Memberof`**

INopeModuleDescription

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[description](../wiki/modules.INopeModule#description)

#### Defined in

[lib/types/nope/nopeModule.interface.ts:67](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L67)

___

### dynamicInstanceMethods

• **dynamicInstanceMethods**: `Object`

#### Index signature

▪ [index: `string`]: <T\>(...`args`: `any`) => [`INopePromise`](../wiki/promises.INopePromise)<`T`\>

#### Defined in

[lib/types/nope/nopeModule.interface.ts:226](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L226)

___

### dynamicInstanceMethodsWithOptions

• **dynamicInstanceMethodsWithOptions**: `Object`

#### Index signature

▪ [index: `string`]: <T\>(`options`: `Partial`<[`ICallOptions`](../wiki/types.nope.ICallOptions)\>, ...`args`: `any`) => [`INopePromise`](../wiki/promises.INopePromise)<`T`\>

#### Defined in

[lib/types/nope/nopeModule.interface.ts:232](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L232)

___

### dynamicInstanceProperties

• **dynamicInstanceProperties**: `Object`

#### Index signature

▪ [index: `string`]: [`INopeObservable`](../wiki/observables.INopeObservable)<`any`\>

#### Defined in

[lib/types/nope/nopeModule.interface.ts:229](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L229)

___

### events

• `Readonly` **events**: `Object`

#### Index signature

▪ [index: `string`]: [`IEventOptions`](../wiki/modules.IEventOptions)

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[events](../wiki/modules.INopeModule#events)

#### Defined in

[lib/types/nope/nopeModule.interface.ts:95](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L95)

___

### identifier

• **identifier**: `string`

Name of the Module. The name of the module must be written in lowercase.

**`Memberof`**

INopeModuleDescription

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[identifier](../wiki/modules.INopeModule#identifier)

#### Defined in

[lib/types/nope/nopeModule.interface.ts:48](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L48)

___

### methods

• `Readonly` **methods**: `Object`

Contains the provided functions.

> **key** = `id` of the function

**`Memberof`**

INopeModuleDescription

#### Index signature

▪ [index: `string`]: [`IServiceOptions`](../wiki/modules.IServiceOptions)

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[methods](../wiki/modules.INopeModule#methods)

#### Defined in

[lib/types/nope/nopeModule.interface.ts:93](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L93)

___

### properties

• `Readonly` **properties**: `Object`

#### Index signature

▪ [index: `string`]: [`IEventOptions`](../wiki/modules.IEventOptions)

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[properties](../wiki/modules.INopeModule#properties)

#### Defined in

[lib/types/nope/nopeModule.interface.ts:97](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L97)

___

### type

• `Readonly` **type**: `string`

Type of the Module

**`Memberof`**

INopeModuleDescription

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[type](../wiki/modules.INopeModule#type)

#### Defined in

[lib/types/nope/nopeModule.interface.ts:56](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L56)

___

### uiLinks

• `Readonly` **uiLinks**: { `description`: `string` ; `link`: `string` ; `name`: `string`  }[]

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[uiLinks](../wiki/modules.INopeModule#uilinks)

#### Defined in

[lib/types/nope/nopeModule.interface.ts:99](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L99)

___

### version

• **version**: [`IVersion`](../wiki/modules.IVersion)

Description of the provided Version of the Module.

**`Memberof`**

INopeModuleDescription

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[version](../wiki/modules.INopeModule#version)

#### Defined in

[lib/types/nope/nopeModule.interface.ts:83](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L83)

## Methods

### dispose

▸ **dispose**(): `Promise`<`void`\>

Function used to Dispose the Module.

**`Memberof`**

IBaseModule

#### Returns

`Promise`<`void`\>

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[dispose](../wiki/modules.INopeModule#dispose)

#### Defined in

[lib/types/nope/nopeModule.interface.ts:201](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L201)

___

### getIdentifierOf

▸ **getIdentifierOf**(`propOrFunc`): `string`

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

#### Defined in

[lib/types/nope/nopeModule.interface.ts:110](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L110)

___

### init

▸ **init**(`...args`): `Promise`<`void`\>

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

#### Defined in

[lib/types/nope/nopeModule.interface.ts:193](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L193)

___

### listMethods

▸ **listMethods**(): `Promise`<{ `method`: (...`args`: `any`[]) => `Promise`<`any`\> ; `options`: [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\>  }[]\>

Function to list the available Functions of the module. This will hold all available functions
(dynamic and static functions).

**`Memberof`**

IBaseModule

#### Returns

`Promise`<{ `method`: (...`args`: `any`[]) => `Promise`<`any`\> ; `options`: [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\>  }[]\>

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[listMethods](../wiki/modules.INopeModule#listmethods)

#### Defined in

[lib/types/nope/nopeModule.interface.ts:173](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L173)

___

### listProperties

▸ **listProperties**(): `Promise`<{ `observable`: [`INopeObservable`](../wiki/observables.INopeObservable)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions)  }[]\>

Function used to get an List of all registered Properties.

**`Memberof`**

IBaseModule

#### Returns

`Promise`<{ `observable`: [`INopeObservable`](../wiki/observables.INopeObservable)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions)  }[]\>

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[listProperties](../wiki/modules.INopeModule#listproperties)

#### Defined in

[lib/types/nope/nopeModule.interface.ts:183](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L183)

___

### registerMethod

▸ **registerMethod**(`name`, `method`, `options`): `Promise`<`void`\>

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

#### Defined in

[lib/types/nope/nopeModule.interface.ts:123](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L123)

___

### registerProperty

▸ **registerProperty**<`T`, `S`, `G`\>(`name`, `observable`, `options`): `Promise`<`void`\>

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

#### Defined in

[lib/types/nope/nopeModule.interface.ts:151](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L151)

___

### toDescription

▸ **toDescription**(): [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)

Function used to derive a parsable Description of the Module.

**`Memberof`**

INopeModule

#### Returns

[`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)

#### Inherited from

[INopeModule](../wiki/modules.INopeModule).[toDescription](../wiki/modules.INopeModule#todescription)

#### Defined in

[lib/types/nope/nopeModule.interface.ts:209](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L209)

___

### unregisterFunction

▸ **unregisterFunction**(`name`): `Promise`<`void`\>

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

#### Defined in

[lib/types/nope/nopeModule.interface.ts:136](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L136)

___

### unregisterProperty

▸ **unregisterProperty**(`name`): `Promise`<`void`\>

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

#### Defined in

[lib/types/nope/nopeModule.interface.ts:164](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L164)
