# Class: InjectableNopeObservable<T, S, G\>

[observables](../wiki/observables).InjectableNopeObservable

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

- [`NopeObservable`](../wiki/observables.NopeObservable)<`T`, `S`, `G`\>

  ↳ **`InjectableNopeObservable`**

## Table of contents

### Constructors

- [constructor](../wiki/observables.InjectableNopeObservable#constructor)

### Properties

- [\_subscriptions](../wiki/observables.InjectableNopeObservable#_subscriptions)
- [\_value](../wiki/observables.InjectableNopeObservable#_value)
- [disablePublishing](../wiki/observables.InjectableNopeObservable#disablepublishing)
- [id](../wiki/observables.InjectableNopeObservable#id)
- [options](../wiki/observables.InjectableNopeObservable#options)
- [setter](../wiki/observables.InjectableNopeObservable#setter)

### Accessors

- [getter](../wiki/observables.InjectableNopeObservable#getter)
- [hasSubscriptions](../wiki/observables.InjectableNopeObservable#hassubscriptions)
- [observable](../wiki/observables.InjectableNopeObservable#observable)
- [observerLength](../wiki/observables.InjectableNopeObservable#observerlength)

### Methods

- [dispose](../wiki/observables.InjectableNopeObservable#dispose)
- [emit](../wiki/observables.InjectableNopeObservable#emit)
- [enhancedSubscription](../wiki/observables.InjectableNopeObservable#enhancedsubscription)
- [forcePublish](../wiki/observables.InjectableNopeObservable#forcepublish)
- [getContent](../wiki/observables.InjectableNopeObservable#getcontent)
- [once](../wiki/observables.InjectableNopeObservable#once)
- [setContent](../wiki/observables.InjectableNopeObservable#setcontent)
- [subscribe](../wiki/observables.InjectableNopeObservable#subscribe)
- [waitFor](../wiki/observables.InjectableNopeObservable#waitfor)
- [waitForUpdate](../wiki/observables.InjectableNopeObservable#waitforupdate)

## Constructors

### constructor

• **new InjectableNopeObservable**<`T`, `S`, `G`\>(`_options?`)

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

[NopeObservable](../wiki/observables.NopeObservable).[constructor](../wiki/observables.NopeObservable#constructor)

#### Defined in

[lib/observables/nopeObservable.ts:160](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/observables/nopeObservable.ts#L160)

## Properties

### \_subscriptions

• **\_subscriptions**: `Set`<() => `void`\>

A Set containing the Subscriptions

#### Inherited from

[NopeObservable](../wiki/observables.NopeObservable).[_subscriptions](../wiki/observables.NopeObservable#_subscriptions)

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:148](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L148)

___

### \_value

• **\_value**: `T`

Accessor to the currently stored value.

#### Inherited from

[NopeObservable](../wiki/observables.NopeObservable).[_value](../wiki/observables.NopeObservable#_value)

#### Defined in

[lib/observables/nopeObservable.ts:49](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/observables/nopeObservable.ts#L49)

___

### disablePublishing

• **disablePublishing**: `boolean` = `false`

Flag to Disable Publishing

#### Inherited from

[NopeObservable](../wiki/observables.NopeObservable).[disablePublishing](../wiki/observables.NopeObservable#disablepublishing)

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:153](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L153)

___

### id

• `Readonly` **id**: `string`

An id of the Observable. This might be usefull for debugging.

#### Inherited from

[NopeObservable](../wiki/observables.NopeObservable).[id](../wiki/observables.NopeObservable#id)

#### Defined in

[lib/observables/nopeObservable.ts:47](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/observables/nopeObservable.ts#L47)

___

### options

• **options**: `any`

options.

#### Inherited from

[NopeObservable](../wiki/observables.NopeObservable).[options](../wiki/observables.NopeObservable#options)

#### Defined in

[lib/observables/nopeObservable.ts:51](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/observables/nopeObservable.ts#L51)

___

### setter

• **setter**: (`value`: `S`, `options?`: `Partial`<[`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>) => { `data`: `T` ; `valid`: `boolean`  } = `null`

#### Type declaration

▸ (`value`, `options?`): `Object`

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

[NopeObservable](../wiki/observables.NopeObservable).[setter](../wiki/observables.NopeObservable#setter)

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:57](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L57)

## Accessors

### getter

• `get` **getter**(): (`value`: `T`) => `G`

#### Returns

`fn`

▸ (`value`): `G`

##### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `T` |

##### Returns

`G`

#### Inherited from

NopeObservable.getter

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:72](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L72)

• `set` **getter**(`_getter`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `_getter` | (`value`: `T`) => `G` |

#### Returns

`void`

#### Inherited from

NopeObservable.getter

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:76](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L76)

___

### hasSubscriptions

• `get` **hasSubscriptions**(): `boolean`

Flag, showing if there exists any subscription this particular observer.

#### Returns

`boolean`

#### Inherited from

NopeObservable.hasSubscriptions

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:440](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L440)

___

### observable

• `get` **observable**(): `BehaviorSubject`<[`IObservableType`](../wiki/observables#iobservabletype)<`G`, `AD`\>\>

The original Observable. Implemented by an Behaviour Subject.
See here: https://www.learnrxjs.io/learn-rxjs/subjects/behaviorsubject
for more details.

#### Returns

`BehaviorSubject`<[`IObservableType`](../wiki/observables#iobservabletype)<`G`, `AD`\>\>

#### Inherited from

NopeObservable.observable

#### Defined in

[lib/observables/nopeObservable.ts:43](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/observables/nopeObservable.ts#L43)

___

### observerLength

• `get` **observerLength**(): `number`

Returns the amout of interessed Subscribers / Observers.

#### Returns

`number`

#### Inherited from

NopeObservable.observerLength

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:444](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L444)

## Methods

### dispose

▸ **dispose**(): `void`

Function, used to dispose the observable.
Every item will be unsubscribed.

#### Returns

`void`

#### Inherited from

[NopeObservable](../wiki/observables.NopeObservable).[dispose](../wiki/observables.NopeObservable#dispose)

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:159](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L159)

___

### emit

▸ **emit**(`value`, `options?`): `boolean`

Function to update the Content

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `S` | The content |
| `options` | `Partial`<[`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> | - |

#### Returns

`boolean`

#### Inherited from

[NopeObservable](../wiki/observables.NopeObservable).[emit](../wiki/observables.NopeObservable#emit)

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:80](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L80)

___

### enhancedSubscription

▸ **enhancedSubscription**<`K`\>(`next`, `options?`): `Subscription`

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

[NopeObservable](../wiki/observables.NopeObservable).[enhancedSubscription](../wiki/observables.NopeObservable#enhancedsubscription)

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:294](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L294)

___

### forcePublish

▸ **forcePublish**(`options?`): `boolean`

Function to Force an Update

**`Author`**

M.Karkowski

**`Memberof`**

NopeObservable

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | `Partial`<[`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> | Options which might be relevant |

#### Returns

`boolean`

#### Inherited from

[NopeObservable](../wiki/observables.NopeObservable).[forcePublish](../wiki/observables.NopeObservable#forcepublish)

#### Defined in

[lib/observables/nopeObservable.ts:126](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/observables/nopeObservable.ts#L126)

___

### getContent

▸ **getContent**(): `G`

Function to extract the Content.
If a Getter is provided, the Getter will be used
to Transform the item.

#### Returns

`G`

#### Inherited from

[NopeObservable](../wiki/observables.NopeObservable).[getContent](../wiki/observables.NopeObservable#getcontent)

#### Defined in

[lib/observables/nopeObservable.ts:136](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/observables/nopeObservable.ts#L136)

___

### once

▸ **once**(`func`, `options?`): [`INopeObserver`](../wiki/eventEmitter.INopeObserver)

Creates a Subscription for the value of the Observable. After one Update the Value will be deleted

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | [`IEventCallback`](../wiki/eventEmitter#ieventcallback)<`G`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> | Function which is called when new Datas are pushed |
| `options?` | [`INopeSubscriptionOptions`](../wiki/eventEmitter.INopeSubscriptionOptions) | Additional Options |

#### Returns

[`INopeObserver`](../wiki/eventEmitter.INopeObserver)

#### Inherited from

[NopeObservable](../wiki/observables.NopeObservable).[once](../wiki/observables.NopeObservable#once)

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:327](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L327)

___

### setContent

▸ **setContent**(`value`, `options?`): `boolean`

Function to update the Content

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `S` | The content |
| `options` | `Partial`<[`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> | - |

#### Returns

`boolean`

#### Inherited from

[NopeObservable](../wiki/observables.NopeObservable).[setContent](../wiki/observables.NopeObservable#setcontent)

#### Defined in

[lib/observables/nopeObservable.ts:55](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/observables/nopeObservable.ts#L55)

___

### subscribe

▸ **subscribe**(`observer`, `options?`): [`INopeObserver`](../wiki/eventEmitter.INopeObserver)

A Function to subscribe to updates of the Observable.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `observer` | [`INopePartialObserver`](../wiki/observables.INopePartialObserver)<`G`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> \| [`IEventCallback`](../wiki/eventEmitter#ieventcallback)<`G`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> | The Observer. Could be a Function or a Partial Observer. |
| `options` | [`INopeSubscriptionOptions`](../wiki/eventEmitter.INopeSubscriptionOptions) | Additional Options. |

#### Returns

[`INopeObserver`](../wiki/eventEmitter.INopeObserver)

#### Inherited from

[NopeObservable](../wiki/observables.NopeObservable).[subscribe](../wiki/observables.NopeObservable#subscribe)

#### Defined in

[lib/observables/nopeObservable.ts:149](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/observables/nopeObservable.ts#L149)

___

### waitFor

▸ **waitFor**(`testCallback?`, `options?`): `Promise`<`G`\>

Async Function to Wait for an Update

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `testCallback` | [`IWaitForCallback`](../wiki/eventEmitter#iwaitforcallback)<`G`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> | - |
| `options` | [`INopeWaitForObservableChangeOptions`](../wiki/observables.INopeWaitForObservableChangeOptions) | Additional Options for the Wait Function. |

#### Returns

`Promise`<`G`\>

#### Inherited from

[NopeObservable](../wiki/observables.NopeObservable).[waitFor](../wiki/observables.NopeObservable#waitfor)

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:351](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L351)

___

### waitForUpdate

▸ **waitForUpdate**(`options?`): `Promise`<`G`\>

Async Function to Wait for an Update

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options?` | [`INopeSubscriptionOptions`](../wiki/eventEmitter.INopeSubscriptionOptions) | Additional Options for the Wait Function. |

#### Returns

`Promise`<`G`\>

#### Inherited from

[NopeObservable](../wiki/observables.NopeObservable).[waitForUpdate](../wiki/observables.NopeObservable#waitforupdate)

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:427](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L427)
