# Class: InjectableNopeGenericWrapper

[modules](../wiki/modules).InjectableNopeGenericWrapper

A Generic Wrapper

**`Author`**

M.Karkowski

**`Export`**

## Hierarchy

- [`NopeGenericWrapper`](../wiki/modules.NopeGenericWrapper)

  ↳ **`InjectableNopeGenericWrapper`**

## Table of contents

### Constructors

- [constructor](../wiki/modules.InjectableNopeGenericWrapper#constructor)

### Properties

- [\_markedElements](../wiki/modules.InjectableNopeGenericWrapper#_markedelements)
- [author](../wiki/modules.InjectableNopeGenericWrapper#author)
- [description](../wiki/modules.InjectableNopeGenericWrapper#description)
- [dynamicInstanceEvents](../wiki/modules.InjectableNopeGenericWrapper#dynamicinstanceevents)
- [dynamicInstanceMethods](../wiki/modules.InjectableNopeGenericWrapper#dynamicinstancemethods)
- [dynamicInstanceMethodsWithOptions](../wiki/modules.InjectableNopeGenericWrapper#dynamicinstancemethodswithoptions)
- [dynamicInstanceProperties](../wiki/modules.InjectableNopeGenericWrapper#dynamicinstanceproperties)
- [identifier](../wiki/modules.InjectableNopeGenericWrapper#identifier)
- [uiLinks](../wiki/modules.InjectableNopeGenericWrapper#uilinks)
- [version](../wiki/modules.InjectableNopeGenericWrapper#version)

### Accessors

- [events](../wiki/modules.InjectableNopeGenericWrapper#events)
- [methods](../wiki/modules.InjectableNopeGenericWrapper#methods)
- [properties](../wiki/modules.InjectableNopeGenericWrapper#properties)
- [type](../wiki/modules.InjectableNopeGenericWrapper#type)

### Methods

- [dispose](../wiki/modules.InjectableNopeGenericWrapper#dispose)
- [fromDescription](../wiki/modules.InjectableNopeGenericWrapper#fromdescription)
- [getIdentifierOf](../wiki/modules.InjectableNopeGenericWrapper#getidentifierof)
- [init](../wiki/modules.InjectableNopeGenericWrapper#init)
- [listEvents](../wiki/modules.InjectableNopeGenericWrapper#listevents)
- [listMethods](../wiki/modules.InjectableNopeGenericWrapper#listmethods)
- [listProperties](../wiki/modules.InjectableNopeGenericWrapper#listproperties)
- [registerEvent](../wiki/modules.InjectableNopeGenericWrapper#registerevent)
- [registerMethod](../wiki/modules.InjectableNopeGenericWrapper#registermethod)
- [registerProperty](../wiki/modules.InjectableNopeGenericWrapper#registerproperty)
- [toDescription](../wiki/modules.InjectableNopeGenericWrapper#todescription)
- [unregisterEvent](../wiki/modules.InjectableNopeGenericWrapper#unregisterevent)
- [unregisterFunction](../wiki/modules.InjectableNopeGenericWrapper#unregisterfunction)
- [unregisterProperty](../wiki/modules.InjectableNopeGenericWrapper#unregisterproperty)

## Constructors

### constructor

• **new InjectableNopeGenericWrapper**(`_core`, `_observableFactory`, `_emitterFactory`)

Creates an instance of NopeGenericModule.

**`Memberof`**

NopeGenericModule

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `_core` | [`INopeCore`](../wiki/types.nope.INopeCore) | The NopeCore-Element. Usally is provided as dispatcher |
| `_observableFactory` | () => [`INopeObservable`](../wiki/observables.INopeObservable)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> | A Factory, to generate some Observables. |
| `_emitterFactory` | () => [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> | - |

#### Overrides

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[constructor](../wiki/modules.NopeGenericWrapper#constructor)

#### Defined in

[lib/module/GenericWrapper.injectable.ts:24](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/GenericWrapper.injectable.ts#L24)

## Properties

### \_markedElements

• **\_markedElements**: { `accessor`: `string` ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions) \| [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\> ; `type`: ``"event"`` \| ``"method"`` \| ``"prop"``  }[]

Internal Element, which is used to store elements, that should be added
automaticallay.

**`Memberof`**

INopeModule

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[_markedElements](../wiki/modules.NopeGenericWrapper#_markedelements)

#### Defined in

[lib/module/BaseModule.ts:152](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L152)

___

### author

• **author**: [`IAuthor`](../wiki/modules.IAuthor)

A Description of the Author. Use to Mail etc.

**`Memberof`**

BaseModule

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[author](../wiki/modules.NopeGenericWrapper#author)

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

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[description](../wiki/modules.NopeGenericWrapper#description)

#### Defined in

[lib/module/BaseModule.ts:54](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L54)

___

### dynamicInstanceEvents

• **dynamicInstanceEvents**: `Object` = `{}`

#### Index signature

▪ [index: `string`]: [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`any`\>

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[dynamicInstanceEvents](../wiki/modules.NopeGenericWrapper#dynamicinstanceevents)

#### Defined in

[lib/module/GenericWrapper.ts:68](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/GenericWrapper.ts#L68)

___

### dynamicInstanceMethods

• **dynamicInstanceMethods**: `Object` = `{}`

#### Index signature

▪ [index: `string`]: <T\>(...`args`: `any`) => [`INopePromise`](../wiki/promises.INopePromise)<`T`\>

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[dynamicInstanceMethods](../wiki/modules.NopeGenericWrapper#dynamicinstancemethods)

#### Defined in

[lib/module/GenericWrapper.ts:62](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/GenericWrapper.ts#L62)

___

### dynamicInstanceMethodsWithOptions

• **dynamicInstanceMethodsWithOptions**: `Object` = `{}`

#### Index signature

▪ [index: `string`]: <T\>(`options`: `Partial`<[`ICallOptions`](../wiki/types.nope.ICallOptions)\>, ...`args`: `any`) => [`INopePromise`](../wiki/promises.INopePromise)<`T`\>

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[dynamicInstanceMethodsWithOptions](../wiki/modules.NopeGenericWrapper#dynamicinstancemethodswithoptions)

#### Defined in

[lib/module/GenericWrapper.ts:72](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/GenericWrapper.ts#L72)

___

### dynamicInstanceProperties

• **dynamicInstanceProperties**: `Object` = `{}`

#### Index signature

▪ [index: `string`]: [`INopeObservable`](../wiki/observables.INopeObservable)<`any`\>

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[dynamicInstanceProperties](../wiki/modules.NopeGenericWrapper#dynamicinstanceproperties)

#### Defined in

[lib/module/GenericWrapper.ts:65](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/GenericWrapper.ts#L65)

___

### identifier

• **identifier**: `string`

The Identifier of the Module.

**`Memberof`**

BaseModule

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[identifier](../wiki/modules.NopeGenericWrapper#identifier)

#### Defined in

[lib/module/BaseModule.ts:150](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L150)

___

### uiLinks

• **uiLinks**: { `description`: `string` ; `link`: `string` ; `name`: `string`  }[]

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[uiLinks](../wiki/modules.NopeGenericWrapper#uilinks)

#### Defined in

[lib/module/BaseModule.ts:176](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L176)

___

### version

• **version**: [`IVersion`](../wiki/modules.IVersion)

Description of the provided Version of the Module.

**`Memberof`**

BaseModule

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[version](../wiki/modules.NopeGenericWrapper#version)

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

#### Inherited from

NopeGenericWrapper.events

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

#### Inherited from

NopeGenericWrapper.methods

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

#### Inherited from

NopeGenericWrapper.properties

#### Defined in

[lib/module/BaseModule.ts:118](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L118)

___

### type

• `get` **type**(): `string`

Return the Class Identifier.

#### Returns

`string`

#### Inherited from

NopeGenericWrapper.type

#### Defined in

[lib/module/GenericWrapper.ts:51](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/GenericWrapper.ts#L51)

• `set` **type**(`value`): `void`

Return the Class Identifier.

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `string` |

#### Returns

`void`

#### Inherited from

NopeGenericWrapper.type

#### Defined in

[lib/module/GenericWrapper.ts:58](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/GenericWrapper.ts#L58)

## Methods

### dispose

▸ **dispose**(): `Promise`<`void`\>

Function, which is used to unregister the element.

**`Memberof`**

NopeBaseModule

#### Returns

`Promise`<`void`\>

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[dispose](../wiki/modules.NopeGenericWrapper#dispose)

#### Defined in

[lib/module/GenericWrapper.ts:313](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/GenericWrapper.ts#L313)

___

### fromDescription

▸ **fromDescription**(`description`, `mode?`): `Promise`<`void`\>

Function, used to add the Attributes based on the Description.

**`Memberof`**

NopeGenericModule

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `description` | [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription) | `undefined` |
| `mode?` | ``"add"`` \| ``"overwrite"`` | `"overwrite"` |

#### Returns

`Promise`<`void`\>

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[fromDescription](../wiki/modules.NopeGenericWrapper#fromdescription)

#### Defined in

[lib/module/GenericWrapper.ts:88](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/GenericWrapper.ts#L88)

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

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[getIdentifierOf](../wiki/modules.NopeGenericWrapper#getidentifierof)

#### Defined in

[lib/module/BaseModule.ts:528](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L528)

___

### init

▸ **init**(): `Promise`<`void`\>

An init Function. Used to initialize the Element.

**`Memberof`**

NopeBaseModule

#### Returns

`Promise`<`void`\>

{Promise<void>}

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[init](../wiki/modules.NopeGenericWrapper#init)

#### Defined in

[lib/module/GenericWrapper.ts:305](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/GenericWrapper.ts#L305)

___

### listEvents

▸ **listEvents**(): `Promise`<{ `emitter`: [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions)  }[]\>

Function used to list all available Properties.

**`Memberof`**

NopeBaseModule

#### Returns

`Promise`<{ `emitter`: [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions)  }[]\>

{Promise<Array<{ observable: INopeObservable<any>, options: IPropertyOptions }>>}

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[listEvents](../wiki/modules.NopeGenericWrapper#listevents)

#### Defined in

[lib/module/BaseModule.ts:414](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L414)

___

### listMethods

▸ **listMethods**(): `Promise`<{ `method`: <T\>(...`args`: `any`[]) => [`INopePromise`](../wiki/promises.INopePromise)<`T`, `any`\> ; `options`: `any` = null }[]\>

Function to return all available Methods.

**`Memberof`**

NopeBaseModule

#### Returns

`Promise`<{ `method`: <T\>(...`args`: `any`[]) => [`INopePromise`](../wiki/promises.INopePromise)<`T`, `any`\> ; `options`: `any` = null }[]\>

{Promise<{ func: (...args: any[]) => Promise<any>; options: IServiceOptions; }[]>}

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[listMethods](../wiki/modules.NopeGenericWrapper#listmethods)

#### Defined in

[lib/module/GenericWrapper.ts:269](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/GenericWrapper.ts#L269)

___

### listProperties

▸ **listProperties**(): `Promise`<{ `observable`: [`INopeObservable`](../wiki/observables.INopeObservable)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions)  }[]\>

Function used to list all available Properties.

**`Memberof`**

NopeBaseModule

#### Returns

`Promise`<{ `observable`: [`INopeObservable`](../wiki/observables.INopeObservable)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions)  }[]\>

{Promise<Array<{ observable: INopeObservable<any>, options: IPropertyOptions }>>}

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[listProperties](../wiki/modules.NopeGenericWrapper#listproperties)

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

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[registerEvent](../wiki/modules.NopeGenericWrapper#registerevent)

#### Defined in

[lib/module/BaseModule.ts:251](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L251)

___

### registerMethod

▸ **registerMethod**(`name`, `func`, `options`): `Promise`<`void`\>

Function used to register a Method. This Method will be available in the shared network.

**`Memberof`**

NopeBaseModule

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `name` | `string` | Name of the Method, which is used during registration at the dispatcher |
| `func` | (...`args`: `any`[]) => `Promise`<`any`\> | The function itself. It must be async. |
| `options` | [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\> | The Options, used for registering. |

#### Returns

`Promise`<`void`\>

{Promise<void>}

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[registerMethod](../wiki/modules.NopeGenericWrapper#registermethod)

#### Defined in

[lib/module/GenericWrapper.ts:289](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/GenericWrapper.ts#L289)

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

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[registerProperty](../wiki/modules.NopeGenericWrapper#registerproperty)

#### Defined in

[lib/module/GenericWrapper.ts:281](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/GenericWrapper.ts#L281)

___

### toDescription

▸ **toDescription**(): [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)

Helper function to extract an description of the Module.

**`Memberof`**

NopeBaseModule

#### Returns

[`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)

a parsed description

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[toDescription](../wiki/modules.NopeGenericWrapper#todescription)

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

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[unregisterEvent](../wiki/modules.NopeGenericWrapper#unregisterevent)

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

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[unregisterFunction](../wiki/modules.NopeGenericWrapper#unregisterfunction)

#### Defined in

[lib/module/GenericWrapper.ts:297](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/GenericWrapper.ts#L297)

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

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[unregisterProperty](../wiki/modules.NopeGenericWrapper#unregisterproperty)

#### Defined in

[lib/module/GenericWrapper.ts:301](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/GenericWrapper.ts#L301)
