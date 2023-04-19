# Class: InjectableNopeEventEmitter<T, S, G\>

[eventEmitter](../wiki/eventEmitter).InjectableNopeEventEmitter

RsJX based Observable.

Contains additional Functionalities like:
 - property with the current value
 - function to publish values. (wrapper for next)
 - enables performing a subscription with synced call or a immediate call.

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `S` | `T` |
| `G` | `T` |

## Hierarchy

- [`NopeEventEmitter`](../wiki/eventEmitter.NopeEventEmitter)<`T`, `S`, `G`\>

  ↳ **`InjectableNopeEventEmitter`**

## Constructors

### constructor

**new InjectableNopeEventEmitter**<`T`, `S`, `G`\>(`_options?`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `S` | `T` |
| `G` | `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `_options` | [`TSubjectOptions`](../wiki/helpers.subject.TSubjectOptions) |

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[constructor](../wiki/eventEmitter.NopeEventEmitter#constructor)

## Properties

### \_subscriptions

 **\_subscriptions**: `Set`<() => `void`\>

A Set containing the Subscriptions

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[_subscriptions](../wiki/eventEmitter.NopeEventEmitter#_subscriptions)

___

### disablePublishing

 **disablePublishing**: `boolean` = `false`

Flag to Disable Publishing

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[disablePublishing](../wiki/eventEmitter.NopeEventEmitter#disablepublishing)

___

### id

 `Readonly` **id**: `string`

An id of the Observable. This might be usefull for debugging.

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[id](../wiki/eventEmitter.NopeEventEmitter#id)

___

### options

 **options**: `any`

options.

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[options](../wiki/eventEmitter.NopeEventEmitter#options)

___

### setter

 **setter**: (`value`: `S`, `options?`: `Partial`<[`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>) => { `data`: `T` ; `valid`: `boolean`  } = `null`

#### Type declaration

(`value`, `options?`): `Object`

Function to specify a Setter

##### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `S` |
| `options?` | `Partial`<[`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> |

##### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `data` | `T` |
| `valid` | `boolean` |

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[setter](../wiki/eventEmitter.NopeEventEmitter#setter)

## Accessors

### getter

`get` **getter**(): (`value`: `T`) => `G`

#### Returns

`fn`

(`value`): `G`

##### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `T` |

##### Returns

`G`

#### Inherited from

NopeEventEmitter.getter

`set` **getter**(`_getter`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `_getter` | (`value`: `T`) => `G` |

#### Returns

`void`

#### Inherited from

NopeEventEmitter.getter

___

### hasSubscriptions

`get` **hasSubscriptions**(): `boolean`

Flag, showing if there exists any subscription this particular observer.

#### Returns

`boolean`

#### Inherited from

NopeEventEmitter.hasSubscriptions

___

### observerLength

`get` **observerLength**(): `number`

Returns the amout of interessed Subscribers / Observers.

#### Returns

`number`

#### Inherited from

NopeEventEmitter.observerLength

## Methods

### dispose

**dispose**(): `void`

Function, used to dispose the observable.
Every item will be unsubscribed.

#### Returns

`void`

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[dispose](../wiki/eventEmitter.NopeEventEmitter#dispose)

___

### emit

**emit**(`value`, `options?`): `boolean`

Function to update the Content

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `S` | The content |
| `options` | `Partial`<[`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> | - |

#### Returns

`boolean`

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[emit](../wiki/eventEmitter.NopeEventEmitter#emit)

___

### enhancedSubscription

**enhancedSubscription**<`K`\>(`next`, `options?`): `Subscription`

Create an enhanced Subscription of the Observable. Use the Pipes, to
Define what should be subscribed.

#### Type parameters

| Name |
| :------ |
| `K` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `next` | (`data`: `K`) => `void` | The Next Function, used to transmit changes |
| `options` | `Object` | The Options, used to determine the Enhancements. |
| `options.pipe?` | [`IPipe`](../wiki/observables#ipipe)<`T` \| `G`, `K`\> | - |
| `options.scope?` | `Object` | - |

#### Returns

`Subscription`

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[enhancedSubscription](../wiki/eventEmitter.NopeEventEmitter#enhancedsubscription)

___

### once

**once**(`func`, `options?`): [`INopeObserver`](../wiki/eventEmitter.INopeObserver)

Creates a Subscription for the value of the Observable. After one Update the Value will be deleted

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | [`IEventCallback`](../wiki/eventEmitter#ieventcallback)<`G`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> | Function which is called when new Datas are pushed |
| `options?` | [`INopeSubscriptionOptions`](../wiki/eventEmitter.INopeSubscriptionOptions) | Additional Options |

#### Returns

[`INopeObserver`](../wiki/eventEmitter.INopeObserver)

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[once](../wiki/eventEmitter.NopeEventEmitter#once)

___

### subscribe

**subscribe**(`observer`, `options?`): [`INopeObserver`](../wiki/eventEmitter.INopeObserver)

A Function to subscribe to updates of the Observable.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `observer` | [`INopePartialObserver`](../wiki/observables.INopePartialObserver)<`G`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> \| [`IEventCallback`](../wiki/eventEmitter#ieventcallback)<`G`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> | The Observer. Could be a Function or a Partial Observer. |
| `options` | [`INopeSubscriptionOptions`](../wiki/eventEmitter.INopeSubscriptionOptions) | Additional Options. |

#### Returns

[`INopeObserver`](../wiki/eventEmitter.INopeObserver)

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[subscribe](../wiki/eventEmitter.NopeEventEmitter#subscribe)

___

### waitFor

**waitFor**(`testCallback?`, `options?`): `Promise`<`G`\>

Async Function to Wait for an Update

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `testCallback` | [`IWaitForCallback`](../wiki/eventEmitter#iwaitforcallback)<`G`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> | - |
| `options` | [`INopeWaitForObservableChangeOptions`](../wiki/observables.INopeWaitForObservableChangeOptions) | Additional Options for the Wait Function. |

#### Returns

`Promise`<`G`\>

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[waitFor](../wiki/eventEmitter.NopeEventEmitter#waitfor)

___

### waitForUpdate

**waitForUpdate**(`options?`): `Promise`<`G`\>

Async Function to Wait for an Update

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options?` | [`INopeSubscriptionOptions`](../wiki/eventEmitter.INopeSubscriptionOptions) | Additional Options for the Wait Function. |

#### Returns

`Promise`<`G`\>

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[waitForUpdate](../wiki/eventEmitter.NopeEventEmitter#waitforupdate)
