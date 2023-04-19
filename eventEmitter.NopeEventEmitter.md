# Class: NopeEventEmitter<T, S, G, AD\>

[eventEmitter](../wiki/eventEmitter).NopeEventEmitter

RsJX based Observable.

Contains additional Functionalities like:
 - property with the current value
 - function to publish values. (wrapper for next)
 - enables performing a subscription with synced call or a immediate call.

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `unknown` |
| `S` | `T` |
| `G` | `T` |
| `AD` | extends [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) = [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) |

## Hierarchy

- **`NopeEventEmitter`**

  ↳ [`InjectableNopeEventEmitter`](../wiki/eventEmitter.InjectableNopeEventEmitter)

  ↳ [`NopeObservable`](../wiki/observables.NopeObservable)

## Implements

- [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`T`, `S`, `G`, `AD`\>

## Table of contents

### Constructors

- [constructor](../wiki/eventEmitter.NopeEventEmitter#constructor)

### Properties

- [\_subscriptions](../wiki/eventEmitter.NopeEventEmitter#_subscriptions)
- [disablePublishing](../wiki/eventEmitter.NopeEventEmitter#disablepublishing)
- [id](../wiki/eventEmitter.NopeEventEmitter#id)
- [options](../wiki/eventEmitter.NopeEventEmitter#options)
- [setter](../wiki/eventEmitter.NopeEventEmitter#setter)

### Accessors

- [getter](../wiki/eventEmitter.NopeEventEmitter#getter)
- [hasSubscriptions](../wiki/eventEmitter.NopeEventEmitter#hassubscriptions)
- [observerLength](../wiki/eventEmitter.NopeEventEmitter#observerlength)

### Methods

- [dispose](../wiki/eventEmitter.NopeEventEmitter#dispose)
- [emit](../wiki/eventEmitter.NopeEventEmitter#emit)
- [enhancedSubscription](../wiki/eventEmitter.NopeEventEmitter#enhancedsubscription)
- [once](../wiki/eventEmitter.NopeEventEmitter#once)
- [subscribe](../wiki/eventEmitter.NopeEventEmitter#subscribe)
- [waitFor](../wiki/eventEmitter.NopeEventEmitter#waitfor)
- [waitForUpdate](../wiki/eventEmitter.NopeEventEmitter#waitforupdate)

## Constructors

### constructor

• **new NopeEventEmitter**<`T`, `S`, `G`, `AD`\>(`_options?`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `unknown` |
| `S` | `T` |
| `G` | `T` |
| `AD` | extends [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) = [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `_options` | [`TSubjectOptions`](../wiki/helpers.subject.TSubjectOptions) |

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:448](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L448)

## Properties

### \_subscriptions

• **\_subscriptions**: `Set`<() => `void`\>

A Set containing the Subscriptions

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:148](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L148)

___

### disablePublishing

• **disablePublishing**: `boolean` = `false`

Flag to Disable Publishing

#### Implementation of

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[disablePublishing](../wiki/eventEmitter.INopeEventEmitter#disablepublishing)

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:153](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L153)

___

### id

• `Readonly` **id**: `string`

An id of the Observable. This might be usefull for debugging.

#### Implementation of

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[id](../wiki/eventEmitter.INopeEventEmitter#id)

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:48](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L48)

___

### options

• **options**: `any`

options.

#### Implementation of

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[options](../wiki/eventEmitter.INopeEventEmitter#options)

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:50](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L50)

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

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[setter](../wiki/eventEmitter.INopeEventEmitter#setter)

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

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[getter](../wiki/eventEmitter.INopeEventEmitter#getter)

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

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[getter](../wiki/eventEmitter.INopeEventEmitter#getter)

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:76](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L76)

___

### hasSubscriptions

• `get` **hasSubscriptions**(): `boolean`

Flag, showing if there exists any subscription this particular observer.

#### Returns

`boolean`

#### Implementation of

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[hasSubscriptions](../wiki/eventEmitter.INopeEventEmitter#hassubscriptions)

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:440](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L440)

___

### observerLength

• `get` **observerLength**(): `number`

Returns the amout of interessed Subscribers / Observers.

#### Returns

`number`

#### Implementation of

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[observerLength](../wiki/eventEmitter.INopeEventEmitter#observerlength)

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

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[dispose](../wiki/eventEmitter.INopeEventEmitter#dispose)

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

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[emit](../wiki/eventEmitter.INopeEventEmitter#emit)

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

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:294](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L294)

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

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[once](../wiki/eventEmitter.INopeEventEmitter#once)

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:327](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L327)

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

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[subscribe](../wiki/eventEmitter.INopeEventEmitter#subscribe)

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:176](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L176)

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

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[waitFor](../wiki/eventEmitter.INopeEventEmitter#waitfor)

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

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[waitForUpdate](../wiki/eventEmitter.INopeEventEmitter#waitforupdate)

#### Defined in

[lib/eventEmitter/nopeEventEmitter.ts:427](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/eventEmitter/nopeEventEmitter.ts#L427)
