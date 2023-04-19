# Interface: INopeModule

[modules](../wiki/modules).INopeModule

## Hierarchy

- [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)

  ↳ **`INopeModule`**

  ↳↳ [`IGenericNopeModule`](../wiki/modules.IGenericNopeModule)

## Implemented by

- [`NopeBaseModule`](../wiki/modules.NopeBaseModule)

## Table of contents

### Properties

- [\_markedElements](../wiki/modules.INopeModule#_markedelements)
- [author](../wiki/modules.INopeModule#author)
- [description](../wiki/modules.INopeModule#description)
- [events](../wiki/modules.INopeModule#events)
- [identifier](../wiki/modules.INopeModule#identifier)
- [methods](../wiki/modules.INopeModule#methods)
- [properties](../wiki/modules.INopeModule#properties)
- [type](../wiki/modules.INopeModule#type)
- [uiLinks](../wiki/modules.INopeModule#uilinks)
- [version](../wiki/modules.INopeModule#version)

### Methods

- [dispose](../wiki/modules.INopeModule#dispose)
- [getIdentifierOf](../wiki/modules.INopeModule#getidentifierof)
- [init](../wiki/modules.INopeModule#init)
- [listMethods](../wiki/modules.INopeModule#listmethods)
- [listProperties](../wiki/modules.INopeModule#listproperties)
- [registerMethod](../wiki/modules.INopeModule#registermethod)
- [registerProperty](../wiki/modules.INopeModule#registerproperty)
- [toDescription](../wiki/modules.INopeModule#todescription)
- [unregisterFunction](../wiki/modules.INopeModule#unregisterfunction)
- [unregisterProperty](../wiki/modules.INopeModule#unregisterproperty)

## Properties

### \_markedElements

• **\_markedElements**: { `accessor`: `string` ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions) \| [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\> ; `type`: ``"event"`` \| ``"method"`` \| ``"prop"``  }[]

Internal Element, which is used to store elements, that should be added
automaticallay.

**`Memberof`**

INopeModule

#### Defined in

[lib/types/nope/nopeModule.interface.ts:218](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L218)

___

### author

• **author**: [`IAuthor`](../wiki/modules.IAuthor)

The Author of the Module

**`Memberof`**

INopeModuleDescription

#### Inherited from

[INopeModuleDescription](../wiki/modules.INopeModuleDescription).[author](../wiki/modules.INopeModuleDescription#author)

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

[INopeModuleDescription](../wiki/modules.INopeModuleDescription).[description](../wiki/modules.INopeModuleDescription#description)

#### Defined in

[lib/types/nope/nopeModule.interface.ts:67](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L67)

___

### events

• `Readonly` **events**: `Object`

#### Index signature

▪ [index: `string`]: [`IEventOptions`](../wiki/modules.IEventOptions)

#### Inherited from

[INopeModuleDescription](../wiki/modules.INopeModuleDescription).[events](../wiki/modules.INopeModuleDescription#events)

#### Defined in

[lib/types/nope/nopeModule.interface.ts:95](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L95)

___

### identifier

• **identifier**: `string`

Name of the Module. The name of the module must be written in lowercase.

**`Memberof`**

INopeModuleDescription

#### Inherited from

[INopeModuleDescription](../wiki/modules.INopeModuleDescription).[identifier](../wiki/modules.INopeModuleDescription#identifier)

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

[INopeModuleDescription](../wiki/modules.INopeModuleDescription).[methods](../wiki/modules.INopeModuleDescription#methods)

#### Defined in

[lib/types/nope/nopeModule.interface.ts:93](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L93)

___

### properties

• `Readonly` **properties**: `Object`

#### Index signature

▪ [index: `string`]: [`IEventOptions`](../wiki/modules.IEventOptions)

#### Inherited from

[INopeModuleDescription](../wiki/modules.INopeModuleDescription).[properties](../wiki/modules.INopeModuleDescription#properties)

#### Defined in

[lib/types/nope/nopeModule.interface.ts:97](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L97)

___

### type

• `Readonly` **type**: `string`

Type of the Module

**`Memberof`**

INopeModuleDescription

#### Inherited from

[INopeModuleDescription](../wiki/modules.INopeModuleDescription).[type](../wiki/modules.INopeModuleDescription#type)

#### Defined in

[lib/types/nope/nopeModule.interface.ts:56](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L56)

___

### uiLinks

• `Readonly` **uiLinks**: { `description`: `string` ; `link`: `string` ; `name`: `string`  }[]

#### Inherited from

[INopeModuleDescription](../wiki/modules.INopeModuleDescription).[uiLinks](../wiki/modules.INopeModuleDescription#uilinks)

#### Defined in

[lib/types/nope/nopeModule.interface.ts:99](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L99)

___

### version

• **version**: [`IVersion`](../wiki/modules.IVersion)

Description of the provided Version of the Module.

**`Memberof`**

INopeModuleDescription

#### Inherited from

[INopeModuleDescription](../wiki/modules.INopeModuleDescription).[version](../wiki/modules.INopeModuleDescription#version)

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

#### Defined in

[lib/types/nope/nopeModule.interface.ts:164](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L164)
