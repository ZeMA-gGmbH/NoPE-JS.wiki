# Class: NopeObservable<T, S, G, AD\>

[observables](../wiki/observables).NopeObservable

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
| `AD` | extends [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) = [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) |

## Hierarchy

- [`NopeEventEmitter`](../wiki/eventEmitter.NopeEventEmitter)<`T`, `S`, `G`, `AD`\>

  ↳ **`NopeObservable`**

  ↳↳ [`InjectableNopeObservable`](../wiki/observables.InjectableNopeObservable)

## Implements

- [`INopeObservable`](../wiki/observables.INopeObservable)<`T`, `S`, `G`, `AD`\>

## Table of contents

### Constructors

- [constructor](../wiki/observables.NopeObservable#constructor)

### Properties

- [\_subscriptions](../wiki/observables.NopeObservable#_subscriptions)
- [\_value](../wiki/observables.NopeObservable#_value)
- [disablePublishing](../wiki/observables.NopeObservable#disablepublishing)
- [id](../wiki/observables.NopeObservable#id)
- [options](../wiki/observables.NopeObservable#options)
- [setter](../wiki/observables.NopeObservable#setter)

### Accessors

- [getter](../wiki/observables.NopeObservable#getter)
- [hasSubscriptions](../wiki/observables.NopeObservable#hassubscriptions)
- [observable](../wiki/observables.NopeObservable#observable)
- [observerLength](../wiki/observables.NopeObservable#observerlength)

### Methods

- [dispose](../wiki/observables.NopeObservable#dispose)
- [emit](../wiki/observables.NopeObservable#emit)
- [enhancedSubscription](../wiki/observables.NopeObservable#enhancedsubscription)
- [forcePublish](../wiki/observables.NopeObservable#forcepublish)
- [getContent](../wiki/observables.NopeObservable#getcontent)
- [once](../wiki/observables.NopeObservable#once)
- [setContent](../wiki/observables.NopeObservable#setcontent)
- [subscribe](../wiki/observables.NopeObservable#subscribe)
- [waitFor](../wiki/observables.NopeObservable#waitfor)
- [waitForUpdate](../wiki/observables.NopeObservable#waitforupdate)

## Constructors

### constructor

• **new NopeObservable**<`T`, `S`, `G`, `AD`\>(`_options?`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `S` | `T` |
| `G` | `T` |
| `AD` | extends [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) = [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `_options` | [`TSubjectOptions`](../wiki/helpers.subject.TSubjectOptions) |

#### Overrides

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[constructor](../wiki/eventEmitter.NopeEventEmitter#constructor)

#### Defined in

[lib/observables/nopeObservable.ts:160](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/observables/nopeObservable.ts#L160)

## Properties

### \_subscriptions

• **\_subscriptions**: `Set`<() => `void`\>

A Set containing the Subscriptions

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[_subscriptions](../wiki/eventEmitter.NopeEventEmitter#_subscriptions)

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:148](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L148)

___

### \_value

• **\_value**: `T`

Accessor to the currently stored value.

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[_value](../wiki/observables.INopeObservable#_value)

#### Defined in

[lib/observables/nopeObservable.ts:49](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/observables/nopeObservable.ts#L49)

___

### disablePublishing

• **disablePublishing**: `boolean` = `false`

Flag to Disable Publishing

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[disablePublishing](../wiki/observables.INopeObservable#disablepublishing)

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[disablePublishing](../wiki/eventEmitter.NopeEventEmitter#disablepublishing)

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:153](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L153)

___

### id

• `Readonly` **id**: `string`

An id of the Observable. This might be usefull for debugging.

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[id](../wiki/observables.INopeObservable#id)

#### Overrides

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[id](../wiki/eventEmitter.NopeEventEmitter#id)

#### Defined in

[lib/observables/nopeObservable.ts:47](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/observables/nopeObservable.ts#L47)

___

### options

• **options**: `any`

options.

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[options](../wiki/observables.INopeObservable#options)

#### Overrides

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[options](../wiki/eventEmitter.NopeEventEmitter#options)

#### Defined in

[lib/observables/nopeObservable.ts:51](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/observables/nopeObservable.ts#L51)

___

### setter

• **setter**: (`value`: `S`, `options?`: `Partial`<`AD`\>) => { `data`: `T` ; `valid`: `boolean`  } = `null`

#### Type declaration

▸ (`value`, `options?`): `Object`

Function to specify a Setter

##### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `S` |
| `options?` | `Partial`<`AD`\> |

##### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `data` | `T` |
| `valid` | `boolean` |

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[setter](../wiki/observables.INopeObservable#setter)

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[setter](../wiki/eventEmitter.NopeEventEmitter#setter)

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

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[getter](../wiki/observables.INopeObservable#getter)

#### Inherited from

NopeEventEmitter.getter

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:72](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L72)

• `set` **getter**(`_getter`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `_getter` | (`value`: `T`) => `G` |

#### Returns

`void`

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[getter](../wiki/observables.INopeObservable#getter)

#### Inherited from

NopeEventEmitter.getter

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:76](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L76)

___

### hasSubscriptions

• `get` **hasSubscriptions**(): `boolean`

Flag, showing if there exists any subscription this particular observer.

#### Returns

`boolean`

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[hasSubscriptions](../wiki/observables.INopeObservable#hassubscriptions)

#### Inherited from

NopeEventEmitter.hasSubscriptions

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

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[observable](../wiki/observables.INopeObservable#observable)

#### Defined in

[lib/observables/nopeObservable.ts:43](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/observables/nopeObservable.ts#L43)

___

### observerLength

• `get` **observerLength**(): `number`

Returns the amout of interessed Subscribers / Observers.

#### Returns

`number`

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[observerLength](../wiki/observables.INopeObservable#observerlength)

#### Inherited from

NopeEventEmitter.observerLength

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:444](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L444)

## Methods

### dispose

▸ **dispose**(): `void`

Function, used to dispose the observable.
Every item will be unsubscribed.

#### Returns

`void`

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[dispose](../wiki/observables.INopeObservable#dispose)

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[dispose](../wiki/eventEmitter.NopeEventEmitter#dispose)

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
| `options` | `Partial`<`AD`\> | - |

#### Returns

`boolean`

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[emit](../wiki/observables.INopeObservable#emit)

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[emit](../wiki/eventEmitter.NopeEventEmitter#emit)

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

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[enhancedSubscription](../wiki/eventEmitter.NopeEventEmitter#enhancedsubscription)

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
| `options` | `Partial`<`AD`\> | Options which might be relevant |

#### Returns

`boolean`

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[forcePublish](../wiki/observables.INopeObservable#forcepublish)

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

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[getContent](../wiki/observables.INopeObservable#getcontent)

#### Defined in

[lib/observables/nopeObservable.ts:136](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/observables/nopeObservable.ts#L136)

___

### once

▸ **once**(`func`, `options?`): [`INopeObserver`](../wiki/eventEmitter.INopeObserver)

Creates a Subscription for the value of the Observable. After one Update the Value will be deleted

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | [`IEventCallback`](../wiki/eventEmitter#ieventcallback)<`G`, `AD`\> | Function which is called when new Datas are pushed |
| `options?` | [`INopeSubscriptionOptions`](../wiki/eventEmitter.INopeSubscriptionOptions) | Additional Options |

#### Returns

[`INopeObserver`](../wiki/eventEmitter.INopeObserver)

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[once](../wiki/observables.INopeObservable#once)

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[once](../wiki/eventEmitter.NopeEventEmitter#once)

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
| `options` | `Partial`<`AD`\> | - |

#### Returns

`boolean`

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[setContent](../wiki/observables.INopeObservable#setcontent)

#### Defined in

[lib/observables/nopeObservable.ts:55](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/observables/nopeObservable.ts#L55)

___

### subscribe

▸ **subscribe**(`observer`, `options?`): [`INopeObserver`](../wiki/eventEmitter.INopeObserver)

A Function to subscribe to updates of the Observable.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `observer` | [`INopePartialObserver`](../wiki/observables.INopePartialObserver)<`G`, `AD`\> \| [`IEventCallback`](../wiki/eventEmitter#ieventcallback)<`G`, `AD`\> | The Observer. Could be a Function or a Partial Observer. |
| `options` | [`INopeSubscriptionOptions`](../wiki/eventEmitter.INopeSubscriptionOptions) | Additional Options. |

#### Returns

[`INopeObserver`](../wiki/eventEmitter.INopeObserver)

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[subscribe](../wiki/observables.INopeObservable#subscribe)

#### Overrides

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[subscribe](../wiki/eventEmitter.NopeEventEmitter#subscribe)

#### Defined in

[lib/observables/nopeObservable.ts:149](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/observables/nopeObservable.ts#L149)

___

### waitFor

▸ **waitFor**(`testCallback?`, `options?`): `Promise`<`G`\>

Async Function to Wait for an Update

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `testCallback` | [`IWaitForCallback`](../wiki/eventEmitter#iwaitforcallback)<`G`, `AD`\> | - |
| `options` | [`INopeWaitForObservableChangeOptions`](../wiki/observables.INopeWaitForObservableChangeOptions) | Additional Options for the Wait Function. |

#### Returns

`Promise`<`G`\>

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[waitFor](../wiki/observables.INopeObservable#waitfor)

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[waitFor](../wiki/eventEmitter.NopeEventEmitter#waitfor)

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

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[waitForUpdate](../wiki/observables.INopeObservable#waitforupdate)

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[waitForUpdate](../wiki/eventEmitter.NopeEventEmitter#waitforupdate)

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:427](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L427)
