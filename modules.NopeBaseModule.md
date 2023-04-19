# Class: NopeBaseModule

[modules](../wiki/modules).NopeBaseModule

Base Implementation of a Module.

The Module is used to share information and data. Although it implements the
the Basic behavior to fullfill a given traget.

**`Export`**

**`Implements`**

## Hierarchy

- **`NopeBaseModule`**

  ↳ [`InjectableNopeBaseModule`](../wiki/modules.InjectableNopeBaseModule)

  ↳ [`NopeGenericWrapper`](../wiki/modules.NopeGenericWrapper)

## Implements

- [`INopeModule`](../wiki/modules.INopeModule)

## Table of contents

### Constructors

- [constructor](../wiki/modules.NopeBaseModule#constructor)

### Properties

- [\_markedElements](../wiki/modules.NopeBaseModule#_markedelements)
- [author](../wiki/modules.NopeBaseModule#author)
- [description](../wiki/modules.NopeBaseModule#description)
- [identifier](../wiki/modules.NopeBaseModule#identifier)
- [uiLinks](../wiki/modules.NopeBaseModule#uilinks)
- [version](../wiki/modules.NopeBaseModule#version)

### Accessors

- [events](../wiki/modules.NopeBaseModule#events)
- [methods](../wiki/modules.NopeBaseModule#methods)
- [properties](../wiki/modules.NopeBaseModule#properties)
- [type](../wiki/modules.NopeBaseModule#type)

### Methods

- [dispose](../wiki/modules.NopeBaseModule#dispose)
- [getIdentifierOf](../wiki/modules.NopeBaseModule#getidentifierof)
- [init](../wiki/modules.NopeBaseModule#init)
- [listEvents](../wiki/modules.NopeBaseModule#listevents)
- [listMethods](../wiki/modules.NopeBaseModule#listmethods)
- [listProperties](../wiki/modules.NopeBaseModule#listproperties)
- [registerEvent](../wiki/modules.NopeBaseModule#registerevent)
- [registerMethod](../wiki/modules.NopeBaseModule#registermethod)
- [registerProperty](../wiki/modules.NopeBaseModule#registerproperty)
- [toDescription](../wiki/modules.NopeBaseModule#todescription)
- [unregisterEvent](../wiki/modules.NopeBaseModule#unregisterevent)
- [unregisterFunction](../wiki/modules.NopeBaseModule#unregisterfunction)
- [unregisterProperty](../wiki/modules.NopeBaseModule#unregisterproperty)

## Constructors

### constructor

• **new NopeBaseModule**(`_core`)

Creates an instance of BaseModule.

**`Memberof`**

BaseModule

#### Parameters

| Name | Type |
| :------ | :------ |
| `_core` | [`INopeCore`](../wiki/types.nope.INopeCore) |

#### Defined in

[lib/module/BaseModule.ts:164](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L164)

## Properties

### \_markedElements

• **\_markedElements**: { `accessor`: `string` ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions) \| [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\> ; `type`: ``"event"`` \| ``"method"`` \| ``"prop"``  }[]

Internal Element, which is used to store elements, that should be added
automaticallay.

**`Memberof`**

INopeModule

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[_markedElements](../wiki/modules.INopeModule#_markedelements)

#### Defined in

[lib/module/BaseModule.ts:152](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L152)

___

### author

• **author**: [`IAuthor`](../wiki/modules.IAuthor)

A Description of the Author. Use to Mail etc.

**`Memberof`**

BaseModule

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[author](../wiki/modules.INopeModule#author)

#### Defined in

[lib/module/BaseModule.ts:62](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L62)

___

### description

• **description**: `string`

A Description of the Module. This is used to Describe roughly
what the module is capable of
doing.

**`Memberof`**

BaseModule

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[description](../wiki/modules.INopeModule#description)

#### Defined in

[lib/module/BaseModule.ts:54](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L54)

___

### identifier

• **identifier**: `string`

The Identifier of the Module.

**`Memberof`**

BaseModule

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[identifier](../wiki/modules.INopeModule#identifier)

#### Defined in

[lib/module/BaseModule.ts:150](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L150)

___

### uiLinks

• **uiLinks**: { `description`: `string` ; `link`: `string` ; `name`: `string`  }[]

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[uiLinks](../wiki/modules.INopeModule#uilinks)

#### Defined in

[lib/module/BaseModule.ts:176](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L176)

___

### version

• **version**: [`IVersion`](../wiki/modules.IVersion)

Description of the provided Version of the Module.

**`Memberof`**

BaseModule

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[version](../wiki/modules.INopeModule#version)

#### Defined in

[lib/module/BaseModule.ts:70](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L70)

## Accessors

### events

• `get` **events**(): `Object`

Public get to receive a Description of the Properties

**`Memberof`**

BaseModule

#### Returns

`Object`

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[events](../wiki/modules.INopeModule#events)

#### Defined in

[lib/module/BaseModule.ts:134](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L134)

___

### methods

• `get` **methods**(): `Object`

Public getter for the functions

**`Memberof`**

BaseModule

#### Returns

`Object`

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[methods](../wiki/modules.INopeModule#methods)

#### Defined in

[lib/module/BaseModule.ts:102](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L102)

___

### properties

• `get` **properties**(): `Object`

Public get to receive a Description of the Properties

**`Memberof`**

BaseModule

#### Returns

`Object`

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[properties](../wiki/modules.INopeModule#properties)

#### Defined in

[lib/module/BaseModule.ts:118](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L118)

___

### type

• `get` **type**(): `string`

Return the Class Identifier.

#### Returns

`string`

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[type](../wiki/modules.INopeModule#type)

#### Defined in

[lib/module/BaseModule.ts:42](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L42)

## Methods

### dispose

▸ **dispose**(): `Promise`<`void`\>

Function, which is used to unregister the element.

**`Memberof`**

NopeBaseModule

#### Returns

`Promise`<`void`\>

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[dispose](../wiki/modules.INopeModule#dispose)

#### Defined in

[lib/module/BaseModule.ts:495](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L495)

___

### getIdentifierOf

▸ **getIdentifierOf**(`prop_event_or_func`, `type?`): `string`

Helper Function to extract the used identifiert of Property

**`Memberof`**

NopeBaseModule

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `prop_event_or_func` | [`INopeObservable`](../wiki/observables.INopeObservable)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> \| (...`args`: `any`[]) => `Promise`<`any`\> | `undefined` | The Property or the Function to receive the Name. |
| `type` | ``"topicToPublish"`` \| ``"topicToSubscribe"`` | `null` | - |

#### Returns

`string`

{string}

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[getIdentifierOf](../wiki/modules.INopeModule#getidentifierof)

#### Defined in

[lib/module/BaseModule.ts:528](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L528)

___

### init

▸ **init**(`...args`): `Promise`<`void`\>

An init Function. Used to initialize the Element.

**`Memberof`**

NopeBaseModule

#### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | `any`[] |

#### Returns

`Promise`<`void`\>

{Promise<void>}

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[init](../wiki/modules.INopeModule#init)

#### Defined in

[lib/module/BaseModule.ts:426](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L426)

___

### listEvents

▸ **listEvents**(): `Promise`<{ `emitter`: [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions)  }[]\>

Function used to list all available Properties.

**`Memberof`**

NopeBaseModule

#### Returns

`Promise`<{ `emitter`: [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions)  }[]\>

{Promise<Array<{ observable: INopeObservable<any>, options: IPropertyOptions }>>}

#### Defined in

[lib/module/BaseModule.ts:414](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L414)

___

### listMethods

▸ **listMethods**(): `Promise`<{ `method`: (...`args`: `any`[]) => `Promise`<`any`\> ; `options`: [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\>  }[]\>

Function to return all available Methods.

**`Memberof`**

NopeBaseModule

#### Returns

`Promise`<{ `method`: (...`args`: `any`[]) => `Promise`<`any`\> ; `options`: [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\>  }[]\>

{Promise<{ func: (...args: any[]) => Promise<any>; options: IServiceOptions; }[]>}

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[listMethods](../wiki/modules.INopeModule#listmethods)

#### Defined in

[lib/module/BaseModule.ts:392](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L392)

___

### listProperties

▸ **listProperties**(): `Promise`<{ `observable`: [`INopeObservable`](../wiki/observables.INopeObservable)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions)  }[]\>

Function used to list all available Properties.

**`Memberof`**

NopeBaseModule

#### Returns

`Promise`<{ `observable`: [`INopeObservable`](../wiki/observables.INopeObservable)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions)  }[]\>

{Promise<Array<{ observable: INopeObservable<any>, options: IPropertyOptions }>>}

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[listProperties](../wiki/modules.INopeModule#listproperties)

#### Defined in

[lib/module/BaseModule.ts:402](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L402)

___

### registerEvent

▸ **registerEvent**<`T`, `S`, `G`\>(`name`, `emitter`, `options`): `Promise`<`void`\>

Helper Function to register an Event(Emitter) (a Property.)

**`Memberof`**

NopeBaseModule

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | `T` | Type of the Event(Emitter) |
| `S` | `T` | Setter Type of the Event(Emitter) |
| `G` | `T` | Getter Type of the Event(Emitter) |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | Name, which should be used to register the element. The Name will ALLWAYS (automatically) be assembled using the modules identifier an then the name. |
| `emitter` | [`INopeObservable`](../wiki/observables.INopeObservable)<`T`, `S`, `G`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> | The Event(Emitter) representing the Property |
| `options` | [`IEventOptions`](../wiki/modules.IEventOptions) | The Options used to define the registration. |

#### Returns

`Promise`<`void`\>

{Promise<void>}

#### Defined in

[lib/module/BaseModule.ts:251](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L251)

___

### registerMethod

▸ **registerMethod**(`name`, `method`, `options`): `Promise`<`void`\>

Function used to register a Method. This Method will be available in the shared network.

**`Memberof`**

NopeBaseModule

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | Name of the Method, which is used during registration at the dispatcher |
| `method` | (...`args`: `any`[]) => `Promise`<`any`\> | The function itself. It must be async. |
| `options` | [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\> | The Options, used for registering. |

#### Returns

`Promise`<`void`\>

{Promise<void>}

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[registerMethod](../wiki/modules.INopeModule#registermethod)

#### Defined in

[lib/module/BaseModule.ts:306](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L306)

___

### registerProperty

▸ **registerProperty**<`T`, `S`, `G`\>(`name`, `observable`, `options`): `Promise`<`void`\>

Helper Function to register an Observable (a Property.)

**`Memberof`**

NopeBaseModule

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | `T` | Type of the Property |
| `S` | `T` | Setter Type of the Property |
| `G` | `T` | Getter Type of the Property |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | Name, which should be used to register the element. The Name will ALLWAYS (automatically) be assembled using the modules identifier an then the name. |
| `observable` | [`INopeObservable`](../wiki/observables.INopeObservable)<`T`, `S`, `G`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> | The Observable representing the Property |
| `options` | [`IEventOptions`](../wiki/modules.IEventOptions) | The Options used to define the registration. |

#### Returns

`Promise`<`void`\>

{Promise<void>}

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[registerProperty](../wiki/modules.INopeModule#registerproperty)

#### Defined in

[lib/module/BaseModule.ts:190](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L190)

___

### toDescription

▸ **toDescription**(): [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)

Helper function to extract an description of the Module.

**`Memberof`**

NopeBaseModule

#### Returns

[`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)

a parsed description

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[toDescription](../wiki/modules.INopeModule#todescription)

#### Defined in

[lib/module/BaseModule.ts:620](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L620)

___

### unregisterEvent

▸ **unregisterEvent**(`name`): `Promise`<`void`\>

Helper Function to unregister an Eventbased Property

**`Memberof`**

NopeBaseModule

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | Name of the Property, that has been used to register. |

#### Returns

`Promise`<`void`\>

{Promise<void>}

#### Defined in

[lib/module/BaseModule.ts:359](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L359)

___

### unregisterFunction

▸ **unregisterFunction**(`name`): `Promise`<`void`\>

Unregister a Function

**`Memberof`**

NopeBaseModule

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | Name of the function used during registering. |

#### Returns

`Promise`<`void`\>

{Promise<void>}

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[unregisterFunction](../wiki/modules.INopeModule#unregisterfunction)

#### Defined in

[lib/module/BaseModule.ts:342](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L342)

___

### unregisterProperty

▸ **unregisterProperty**(`name`): `Promise`<`void`\>

Helper Function to unregister an Observable (a Property.)

**`Memberof`**

NopeBaseModule

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | Name of the Property, that has been used to register. |

#### Returns

`Promise`<`void`\>

{Promise<void>}

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[unregisterProperty](../wiki/modules.INopeModule#unregisterproperty)

#### Defined in

[lib/module/BaseModule.ts:376](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L376)
