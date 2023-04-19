# Class: NopeGenericWrapper

[modules](../wiki/modules).NopeGenericWrapper

A Generic Wrapper

**`Author`**

M.Karkowski

**`Export`**

## Hierarchy

- [`NopeBaseModule`](../wiki/modules.NopeBaseModule)

  ↳ **`NopeGenericWrapper`**

  ↳↳ [`InjectableNopeGenericWrapper`](../wiki/modules.InjectableNopeGenericWrapper)

## Table of contents

### Constructors

- [constructor](../wiki/modules.NopeGenericWrapper#constructor)

### Properties

- [\_markedElements](../wiki/modules.NopeGenericWrapper#_markedelements)
- [author](../wiki/modules.NopeGenericWrapper#author)
- [description](../wiki/modules.NopeGenericWrapper#description)
- [dynamicInstanceEvents](../wiki/modules.NopeGenericWrapper#dynamicinstanceevents)
- [dynamicInstanceMethods](../wiki/modules.NopeGenericWrapper#dynamicinstancemethods)
- [dynamicInstanceMethodsWithOptions](../wiki/modules.NopeGenericWrapper#dynamicinstancemethodswithoptions)
- [dynamicInstanceProperties](../wiki/modules.NopeGenericWrapper#dynamicinstanceproperties)
- [identifier](../wiki/modules.NopeGenericWrapper#identifier)
- [uiLinks](../wiki/modules.NopeGenericWrapper#uilinks)
- [version](../wiki/modules.NopeGenericWrapper#version)

### Accessors

- [events](../wiki/modules.NopeGenericWrapper#events)
- [methods](../wiki/modules.NopeGenericWrapper#methods)
- [properties](../wiki/modules.NopeGenericWrapper#properties)
- [type](../wiki/modules.NopeGenericWrapper#type)

### Methods

- [dispose](../wiki/modules.NopeGenericWrapper#dispose)
- [fromDescription](../wiki/modules.NopeGenericWrapper#fromdescription)
- [getIdentifierOf](../wiki/modules.NopeGenericWrapper#getidentifierof)
- [init](../wiki/modules.NopeGenericWrapper#init)
- [listEvents](../wiki/modules.NopeGenericWrapper#listevents)
- [listMethods](../wiki/modules.NopeGenericWrapper#listmethods)
- [listProperties](../wiki/modules.NopeGenericWrapper#listproperties)
- [registerEvent](../wiki/modules.NopeGenericWrapper#registerevent)
- [registerMethod](../wiki/modules.NopeGenericWrapper#registermethod)
- [registerProperty](../wiki/modules.NopeGenericWrapper#registerproperty)
- [toDescription](../wiki/modules.NopeGenericWrapper#todescription)
- [unregisterEvent](../wiki/modules.NopeGenericWrapper#unregisterevent)
- [unregisterFunction](../wiki/modules.NopeGenericWrapper#unregisterfunction)
- [unregisterProperty](../wiki/modules.NopeGenericWrapper#unregisterproperty)

## Constructors

### constructor

• **new NopeGenericWrapper**(`_core`, `_emitterFactory`, `_observableFactory`, `_linkProperties?`, `_linkEvents?`)

Creates an instance of NopeGenericModule.

**`Memberof`**

NopeGenericModule

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `_core` | [`INopeCore`](../wiki/types.nope.INopeCore) | `undefined` |
| `_emitterFactory` | () => [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> | `undefined` |
| `_observableFactory` | () => [`INopeObservable`](../wiki/observables.INopeObservable)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> | `undefined` |
| `_linkProperties` | `boolean` | `true` |
| `_linkEvents` | `boolean` | `true` |

#### Overrides

[NopeBaseModule](../wiki/modules.NopeBaseModule).[constructor](../wiki/modules.NopeBaseModule#constructor)

#### Defined in

[lib/module/GenericWrapper.ts:259](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/GenericWrapper.ts#L259)

## Properties

### \_markedElements

• **\_markedElements**: { `accessor`: `string` ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions) \| [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\> ; `type`: ``"event"`` \| ``"method"`` \| ``"prop"``  }[]

Internal Element, which is used to store elements, that should be added
automaticallay.

**`Memberof`**

INopeModule

#### Inherited from

[NopeBaseModule](../wiki/modules.NopeBaseModule).[_markedElements](../wiki/modules.NopeBaseModule#_markedelements)

#### Defined in

[lib/module/BaseModule.ts:152](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L152)

___

### author

• **author**: [`IAuthor`](../wiki/modules.IAuthor)

A Description of the Author. Use to Mail etc.

**`Memberof`**

BaseModule

#### Inherited from

[NopeBaseModule](../wiki/modules.NopeBaseModule).[author](../wiki/modules.NopeBaseModule#author)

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

[NopeBaseModule](../wiki/modules.NopeBaseModule).[description](../wiki/modules.NopeBaseModule#description)

#### Defined in

[lib/module/BaseModule.ts:54](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L54)

___

### dynamicInstanceEvents

• **dynamicInstanceEvents**: `Object` = `{}`

#### Index signature

▪ [index: `string`]: [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`any`\>

#### Defined in

[lib/module/GenericWrapper.ts:68](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/GenericWrapper.ts#L68)

___

### dynamicInstanceMethods

• **dynamicInstanceMethods**: `Object` = `{}`

#### Index signature

▪ [index: `string`]: <T\>(...`args`: `any`) => [`INopePromise`](../wiki/promises.INopePromise)<`T`\>

#### Defined in

[lib/module/GenericWrapper.ts:62](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/GenericWrapper.ts#L62)

___

### dynamicInstanceMethodsWithOptions

• **dynamicInstanceMethodsWithOptions**: `Object` = `{}`

#### Index signature

▪ [index: `string`]: <T\>(`options`: `Partial`<[`ICallOptions`](../wiki/types.nope.ICallOptions)\>, ...`args`: `any`) => [`INopePromise`](../wiki/promises.INopePromise)<`T`\>

#### Defined in

[lib/module/GenericWrapper.ts:72](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/GenericWrapper.ts#L72)

___

### dynamicInstanceProperties

• **dynamicInstanceProperties**: `Object` = `{}`

#### Index signature

▪ [index: `string`]: [`INopeObservable`](../wiki/observables.INopeObservable)<`any`\>

#### Defined in

[lib/module/GenericWrapper.ts:65](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/GenericWrapper.ts#L65)

___

### identifier

• **identifier**: `string`

The Identifier of the Module.

**`Memberof`**

BaseModule

#### Inherited from

[NopeBaseModule](../wiki/modules.NopeBaseModule).[identifier](../wiki/modules.NopeBaseModule#identifier)

#### Defined in

[lib/module/BaseModule.ts:150](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L150)

___

### uiLinks

• **uiLinks**: { `description`: `string` ; `link`: `string` ; `name`: `string`  }[]

#### Inherited from

[NopeBaseModule](../wiki/modules.NopeBaseModule).[uiLinks](../wiki/modules.NopeBaseModule#uilinks)

#### Defined in

[lib/module/BaseModule.ts:176](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L176)

___

### version

• **version**: [`IVersion`](../wiki/modules.IVersion)

Description of the provided Version of the Module.

**`Memberof`**

BaseModule

#### Inherited from

[NopeBaseModule](../wiki/modules.NopeBaseModule).[version](../wiki/modules.NopeBaseModule#version)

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

NopeBaseModule.events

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

NopeBaseModule.methods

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

NopeBaseModule.properties

#### Defined in

[lib/module/BaseModule.ts:118](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/BaseModule.ts#L118)

___

### type

• `get` **type**(): `string`

Return the Class Identifier.

#### Returns

`string`

#### Overrides

NopeBaseModule.type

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

#### Overrides

NopeBaseModule.type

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

#### Overrides

[NopeBaseModule](../wiki/modules.NopeBaseModule).[dispose](../wiki/modules.NopeBaseModule#dispose)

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

[NopeBaseModule](../wiki/modules.NopeBaseModule).[getIdentifierOf](../wiki/modules.NopeBaseModule#getidentifierof)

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

#### Overrides

[NopeBaseModule](../wiki/modules.NopeBaseModule).[init](../wiki/modules.NopeBaseModule#init)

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

[NopeBaseModule](../wiki/modules.NopeBaseModule).[listEvents](../wiki/modules.NopeBaseModule#listevents)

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

#### Overrides

[NopeBaseModule](../wiki/modules.NopeBaseModule).[listMethods](../wiki/modules.NopeBaseModule#listmethods)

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

[NopeBaseModule](../wiki/modules.NopeBaseModule).[listProperties](../wiki/modules.NopeBaseModule#listproperties)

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

[NopeBaseModule](../wiki/modules.NopeBaseModule).[registerEvent](../wiki/modules.NopeBaseModule#registerevent)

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

#### Overrides

[NopeBaseModule](../wiki/modules.NopeBaseModule).[registerMethod](../wiki/modules.NopeBaseModule#registermethod)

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

#### Overrides

[NopeBaseModule](../wiki/modules.NopeBaseModule).[registerProperty](../wiki/modules.NopeBaseModule#registerproperty)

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

[NopeBaseModule](../wiki/modules.NopeBaseModule).[toDescription](../wiki/modules.NopeBaseModule#todescription)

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

[NopeBaseModule](../wiki/modules.NopeBaseModule).[unregisterEvent](../wiki/modules.NopeBaseModule#unregisterevent)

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

#### Overrides

[NopeBaseModule](../wiki/modules.NopeBaseModule).[unregisterFunction](../wiki/modules.NopeBaseModule#unregisterfunction)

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

#### Overrides

[NopeBaseModule](../wiki/modules.NopeBaseModule).[unregisterProperty](../wiki/modules.NopeBaseModule#unregisterproperty)

#### Defined in

[lib/module/GenericWrapper.ts:301](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/module/GenericWrapper.ts#L301)
