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

## Constructors

### constructor

**new NopeBaseModule**(`_core`)

Creates an instance of BaseModule.

**`Memberof`**

BaseModule

#### Parameters

| Name | Type |
| :------ | :------ |
| `_core` | [`INopeCore`](../wiki/types.nope.INopeCore) |

## Properties

### \_markedElements

 **\_markedElements**: { `accessor`: `string` ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions) \| [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\> ; `type`: ``"event"`` \| ``"method"`` \| ``"prop"``  }[]

Internal Element, which is used to store elements, that should be added
automaticallay.

**`Memberof`**

INopeModule

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[_markedElements](../wiki/modules.INopeModule#_markedelements)

___

### author

 **author**: [`IAuthor`](../wiki/modules.IAuthor)

A Description of the Author. Use to Mail etc.

**`Memberof`**

BaseModule

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[author](../wiki/modules.INopeModule#author)

___

### description

 **description**: `string`

A Description of the Module. This is used to Describe roughly
what the module is capable of
doing.

**`Memberof`**

BaseModule

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[description](../wiki/modules.INopeModule#description)

___

### identifier

 **identifier**: `string`

The Identifier of the Module.

**`Memberof`**

BaseModule

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[identifier](../wiki/modules.INopeModule#identifier)

___

### uiLinks

 **uiLinks**: { `description`: `string` ; `link`: `string` ; `name`: `string`  }[]

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[uiLinks](../wiki/modules.INopeModule#uilinks)

___

### version

 **version**: [`IVersion`](../wiki/modules.IVersion)

Description of the provided Version of the Module.

**`Memberof`**

BaseModule

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[version](../wiki/modules.INopeModule#version)

## Accessors

### events

`get` **events**(): `Object`

Public get to receive a Description of the Properties

**`Memberof`**

BaseModule

#### Returns

`Object`

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[events](../wiki/modules.INopeModule#events)

___

### methods

`get` **methods**(): `Object`

Public getter for the functions

**`Memberof`**

BaseModule

#### Returns

`Object`

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[methods](../wiki/modules.INopeModule#methods)

___

### properties

`get` **properties**(): `Object`

Public get to receive a Description of the Properties

**`Memberof`**

BaseModule

#### Returns

`Object`

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[properties](../wiki/modules.INopeModule#properties)

___

### type

`get` **type**(): `string`

Return the Class Identifier.

#### Returns

`string`

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[type](../wiki/modules.INopeModule#type)

## Methods

### dispose

**dispose**(): `Promise`<`void`\>

Function, which is used to unregister the element.

**`Memberof`**

NopeBaseModule

#### Returns

`Promise`<`void`\>

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[dispose](../wiki/modules.INopeModule#dispose)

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

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[getIdentifierOf](../wiki/modules.INopeModule#getidentifierof)

___

### init

**init**(`...args`): `Promise`<`void`\>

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

___

### listEvents

**listEvents**(): `Promise`<{ `emitter`: [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions)  }[]\>

Function used to list all available Properties.

**`Memberof`**

NopeBaseModule

#### Returns

`Promise`<{ `emitter`: [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions)  }[]\>

{Promise<Array<{ observable: INopeObservable<any>, options: IPropertyOptions }>>}

___

### listMethods

**listMethods**(): `Promise`<{ `method`: (...`args`: `any`[]) => `Promise`<`any`\> ; `options`: [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\>  }[]\>

Function to return all available Methods.

**`Memberof`**

NopeBaseModule

#### Returns

`Promise`<{ `method`: (...`args`: `any`[]) => `Promise`<`any`\> ; `options`: [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\>  }[]\>

{Promise<{ func: (...args: any[]) => Promise<any>; options: IServiceOptions; }[]>}

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[listMethods](../wiki/modules.INopeModule#listmethods)

___

### listProperties

**listProperties**(): `Promise`<{ `observable`: [`INopeObservable`](../wiki/observables.INopeObservable)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions)  }[]\>

Function used to list all available Properties.

**`Memberof`**

NopeBaseModule

#### Returns

`Promise`<{ `observable`: [`INopeObservable`](../wiki/observables.INopeObservable)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> ; `options`: [`IEventOptions`](../wiki/modules.IEventOptions)  }[]\>

{Promise<Array<{ observable: INopeObservable<any>, options: IPropertyOptions }>>}

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[listProperties](../wiki/modules.INopeModule#listproperties)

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

___

### registerMethod

**registerMethod**(`name`, `method`, `options`): `Promise`<`void`\>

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

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[registerProperty](../wiki/modules.INopeModule#registerproperty)

___

### toDescription

**toDescription**(): [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)

Helper function to extract an description of the Module.

**`Memberof`**

NopeBaseModule

#### Returns

[`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)

a parsed description

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[toDescription](../wiki/modules.INopeModule#todescription)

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

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[unregisterFunction](../wiki/modules.INopeModule#unregisterfunction)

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

#### Implementation of

[INopeModule](../wiki/modules.INopeModule).[unregisterProperty](../wiki/modules.INopeModule#unregisterproperty)
