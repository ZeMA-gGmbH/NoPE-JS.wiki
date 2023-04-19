# Class: InjectableNopeGenericWrapper

[modules](../wiki/modules).InjectableNopeGenericWrapper

A Generic Wrapper

**`Author`**

M.Karkowski

**`Export`**

## Hierarchy

- [`NopeGenericWrapper`](../wiki/modules.NopeGenericWrapper)

  ↳ **`InjectableNopeGenericWrapper`**

## Constructors

### constructor

**new InjectableNopeGenericWrapper**(`_core`, `_observableFactory`, `_emitterFactory`)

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

## Properties

### \_markedElements

 **\_markedElements**: { `accessor`: `string` ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions) \| [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\> ; `type`: ``"event"`` \| ``"method"`` \| ``"prop"``  }[]

Internal Element, which is used to store elements, that should be added
automaticallay.

**`Memberof`**

INopeModule

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[_markedElements](../wiki/modules.NopeGenericWrapper#_markedelements)

___

### author

 **author**: [`IAuthor`](../wiki/modules.IAuthor)

A Description of the Author. Use to Mail etc.

**`Memberof`**

BaseModule

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[author](../wiki/modules.NopeGenericWrapper#author)

___

### description

 **description**: `string`

A Description of the Module. This is used to Describe roughly
what the module is capable of
doing.

**`Memberof`**

BaseModule

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[description](../wiki/modules.NopeGenericWrapper#description)

___

### dynamicInstanceEvents

 **dynamicInstanceEvents**: `Object` = `{}`

#### Index signature

▪ [index: `string`]: [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`any`\>

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[dynamicInstanceEvents](../wiki/modules.NopeGenericWrapper#dynamicinstanceevents)

___

### dynamicInstanceMethods

 **dynamicInstanceMethods**: `Object` = `{}`

#### Index signature

▪ [index: `string`]: <T\>(...`args`: `any`) => [`INopePromise`](../wiki/promises.INopePromise)<`T`\>

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[dynamicInstanceMethods](../wiki/modules.NopeGenericWrapper#dynamicinstancemethods)

___

### dynamicInstanceMethodsWithOptions

 **dynamicInstanceMethodsWithOptions**: `Object` = `{}`

#### Index signature

▪ [index: `string`]: <T\>(`options`: `Partial`<[`ICallOptions`](../wiki/types.nope.ICallOptions)\>, ...`args`: `any`) => [`INopePromise`](../wiki/promises.INopePromise)<`T`\>

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[dynamicInstanceMethodsWithOptions](../wiki/modules.NopeGenericWrapper#dynamicinstancemethodswithoptions)

___

### dynamicInstanceProperties

 **dynamicInstanceProperties**: `Object` = `{}`

#### Index signature

▪ [index: `string`]: [`INopeObservable`](../wiki/observables.INopeObservable)<`any`\>

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[dynamicInstanceProperties](../wiki/modules.NopeGenericWrapper#dynamicinstanceproperties)

___

### identifier

 **identifier**: `string`

The Identifier of the Module.

**`Memberof`**

BaseModule

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[identifier](../wiki/modules.NopeGenericWrapper#identifier)

___

### uiLinks

 **uiLinks**: { `description`: `string` ; `link`: `string` ; `name`: `string`  }[]

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[uiLinks](../wiki/modules.NopeGenericWrapper#uilinks)

___

### version

 **version**: [`IVersion`](../wiki/modules.IVersion)

Description of the provided Version of the Module.

**`Memberof`**

BaseModule

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[version](../wiki/modules.NopeGenericWrapper#version)

## Accessors

### events

`get` **events**(): `Object`

Public get to receive a Description of the Properties

**`Memberof`**

BaseModule

#### Returns

`Object`

#### Inherited from

NopeGenericWrapper.events

___

### methods

`get` **methods**(): `Object`

Public getter for the functions

**`Memberof`**

BaseModule

#### Returns

`Object`

#### Inherited from

NopeGenericWrapper.methods

___

### properties

`get` **properties**(): `Object`

Public get to receive a Description of the Properties

**`Memberof`**

BaseModule

#### Returns

`Object`

#### Inherited from

NopeGenericWrapper.properties

___

### type

`get` **type**(): `string`

Return the Class Identifier.

#### Returns

`string`

#### Inherited from

NopeGenericWrapper.type

`set` **type**(`value`): `void`

Return the Class Identifier.

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `string` |

#### Returns

`void`

#### Inherited from

NopeGenericWrapper.type

## Methods

### dispose

**dispose**(): `Promise`<`void`\>

Function, which is used to unregister the element.

**`Memberof`**

NopeBaseModule

#### Returns

`Promise`<`void`\>

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[dispose](../wiki/modules.NopeGenericWrapper#dispose)

___

### fromDescription

**fromDescription**(`description`, `mode?`): `Promise`<`void`\>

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

___

### getIdentifierOf

**getIdentifierOf**(`prop_event_or_func`, `type?`): `string`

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

___

### init

**init**(): `Promise`<`void`\>

An init Function. Used to initialize the Element.

**`Memberof`**

NopeBaseModule

#### Returns

`Promise`<`void`\>

{Promise<void>}

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[init](../wiki/modules.NopeGenericWrapper#init)

___

### listEvents

**listEvents**(): `Promise`<{ `emitter`: [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions)  }[]\>

Function used to list all available Properties.

**`Memberof`**

NopeBaseModule

#### Returns

`Promise`<{ `emitter`: [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions)  }[]\>

{Promise<Array<{ observable: INopeObservable<any>, options: IPropertyOptions }>>}

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[listEvents](../wiki/modules.NopeGenericWrapper#listevents)

___

### listMethods

**listMethods**(): `Promise`<{ `method`: <T\>(...`args`: `any`[]) => [`INopePromise`](../wiki/promises.INopePromise)<`T`, `any`\> ; `options`: `any` = null }[]\>

Function to return all available Methods.

**`Memberof`**

NopeBaseModule

#### Returns

`Promise`<{ `method`: <T\>(...`args`: `any`[]) => [`INopePromise`](../wiki/promises.INopePromise)<`T`, `any`\> ; `options`: `any` = null }[]\>

{Promise<{ func: (...args: any[]) => Promise<any>; options: IServiceOptions; }[]>}

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[listMethods](../wiki/modules.NopeGenericWrapper#listmethods)

___

### listProperties

**listProperties**(): `Promise`<{ `observable`: [`INopeObservable`](../wiki/observables.INopeObservable)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions)  }[]\>

Function used to list all available Properties.

**`Memberof`**

NopeBaseModule

#### Returns

`Promise`<{ `observable`: [`INopeObservable`](../wiki/observables.INopeObservable)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions)  }[]\>

{Promise<Array<{ observable: INopeObservable<any>, options: IPropertyOptions }>>}

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[listProperties](../wiki/modules.NopeGenericWrapper#listproperties)

___

### registerEvent

**registerEvent**<`T`, `S`, `G`\>(`name`, `emitter`, `options`): `Promise`<`void`\>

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

___

### registerMethod

**registerMethod**(`name`, `func`, `options`): `Promise`<`void`\>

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

___

### registerProperty

**registerProperty**<`T`, `S`, `G`\>(`name`, `observable`, `options`): `Promise`<`void`\>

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

___

### toDescription

**toDescription**(): [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)

Helper function to extract an description of the Module.

**`Memberof`**

NopeBaseModule

#### Returns

[`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)

a parsed description

#### Inherited from

[NopeGenericWrapper](../wiki/modules.NopeGenericWrapper).[toDescription](../wiki/modules.NopeGenericWrapper#todescription)

___

### unregisterEvent

**unregisterEvent**(`name`): `Promise`<`void`\>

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

___

### unregisterFunction

**unregisterFunction**(`name`): `Promise`<`void`\>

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

___

### unregisterProperty

**unregisterProperty**(`name`): `Promise`<`void`\>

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
