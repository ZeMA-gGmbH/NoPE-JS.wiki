# Interface: INopeObservable<T, S, G, AD\>

[observables](../wiki/observables).INopeObservable

The Observable extends the [INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter). 

Instead of the [INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter) the `Observable` contains persistend data. This results in
the following behavior:

> Subscribing an `Observable` immediatly will call the subscriber, be cause `data` is present.

> `data` can be accessed with `getContent`

Contains additional Functionalities like:
 - property with the current value
 - function to publish values. (wrapper for next)
 - enables performing a subscription with synced call or a immediate call.

# Example:

## Usage of `nope.observables`

To work with `observables` we have to import these:

```typescript
import * as nope from "nope-js-node";
```

Afterward we are able to create our first Observable.

```typescript
// Create our Observable:
const obs = new nope.observables.NopeObservable<number>()
```

### `setContent`: Change the content of the Observable.

To change the content of an observable use the method `setContent`.

```typescript
// Set the content to "1337"
obs.setContent(5);

// Print the content (see getContent)
console.log("current value =",obs.getContent());
```
This will print:

    current value = 5
    

#### `setter`: Define a specific setter for the observable.

You can specify a specifc getter for the observable for instance, to limit the number to the following constrains `> 0` and `< 10`.

---

The setter function will receive multiple parameters, as listed below:

1. `value`,
2. ``options`` containing:
    * `sender`: The Element, which changed the data
    * `timestamp`: The timestamp of the change
    * `args`: additional args. 

---

The setter function have to return a `dict` with the following keys:
| key | type | content |
| - | - | - |
| `valid` | `bool` | A Flag, to show whether the data are valid or not. If the data is invalid, the observable wont store them |
| `value` | `any` | The Data that has been adapted |

---

Below, we will implement an example to show the setter above.

```typescript
obs.setter = (value, options) => {
  // Print, which data we received
  console.log("setter received", value, options);
  // Show the result of our comparison
  console.log("data is valid:", (value > 0) && (value < 10));
  return {
    // The Value
    value: value,
    // Valid
    valid: (value > 0) && (value < 10)
  }
}

// Set the content to "1337" ==> But our setter will prevent using this value because it isnt valid.
obs.setContent(1337);

// Print the content (see getContent) ==> we expect to get "5"
console.log("current value =", obs.getContent());
```

This will print:

    setter received 1337 {}
    data is valid: false
    current value = 5
    

Now we can reset the setter by assigning `null`. This disables the setter again:

```typescript
obs.setter = null

// Set the content to "1337" we do not have any setter ==> we will use this parameter
obs.setContent(1337);

// Print the content (see getContent) ==> we expect to get "1337"
console.log("current value =", obs.getContent());
```

This will print:

    current value = 1337
    

To remove such a getter just set the getter property to `null`.

### `getContent`: Get the current content of the Observable.
To extract the content of our observable, we are able to use the function `getContent`

```typescript
let content = obs.getContent();
console.log("current value =", content)
```

This will print:

    current value = 1337
    

If no data is assigned, this will result in `undefined`. Otherwise the current data is returned.

#### `getter`: Define a specific getter for the observable.

You can specify a specifc getter for the observable for instance, to allways return a `string`

```typescript
// Define a getter
obs.getter = (value) => "Allways this result";
console.log("current value (with getter) =", obs.getContent());
```

This will print:

    current value (with getter) = Allways this result
    

To remove such a getter just set the getter property to `null`. 

The Original value is not changed ==> we expect to get "1337"

```typescript
// Reset the getter.
obs.getter = null;
console.log("current value (after removing the getter) =", obs.getContent());
```

This will print:

    current value (after removing the getter) = 1337
    

# Subscriptions

You can use an observable to get informed about changes:

1. define a `callback`, which receives both, the value and the options.
2. `subscribe` the observable.

During subscribing you can use the following options for subscribing:

| key | type | content |
| - | - | - |
| `skipCurrent` | `bool` | A Flag, which will call the callback if set to true the first time after a change. Defaults to False |

Lets determine the behavior using an example code:

```typescript
function onChange(value, options){
    console.log("options.skipCurrent = False. Value is now:", value)
}
    
function onChangeSkip(value, options){
    console.log("options.skipCurrent = True. Value is now:", value);
}

const observer_01 = obs.subscribe(onChange)
const observer_02 = obs.subscribe(onChangeSkip, {"skipCurrent": true})

obs.setContent("new-value")
obs.setContent("new-value-2")
```

This code results in:

    options.skipCurrent = False. Value is now: 1337
    options.skipCurrent = False. Value is now: new-value
    options.skipCurrent = True. Value is now: new-value
    options.skipCurrent = False. Value is now: new-value-2
    options.skipCurrent = True. Value is now: new-value-2

 INopeObservable

## Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | `any` | The internal Datatype of the Observable. This is the datatype of the `_value` property |
| `S` | `T` | Datatype, the `setContent` method must receive |
| `G` | `T` | Datatype, that will be during forwarding the event data. |
| `AD` | extends [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) = [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) | The Additional Event-Data, that observers will receive. |

## Hierarchy

- [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`T`, `S`, `G`, `AD`\>

  ↳ **`INopeObservable`**

## Implemented by

- [`NopeObservable`](../wiki/observables.NopeObservable)

## Table of contents

### Properties

- [\_value](../wiki/observables.INopeObservable#_value)
- [disablePublishing](../wiki/observables.INopeObservable#disablepublishing)
- [getter](../wiki/observables.INopeObservable#getter)
- [hasSubscriptions](../wiki/observables.INopeObservable#hassubscriptions)
- [id](../wiki/observables.INopeObservable#id)
- [observable](../wiki/observables.INopeObservable#observable)
- [observerLength](../wiki/observables.INopeObservable#observerlength)
- [options](../wiki/observables.INopeObservable#options)
- [setter](../wiki/observables.INopeObservable#setter)

### Methods

- [dispose](../wiki/observables.INopeObservable#dispose)
- [emit](../wiki/observables.INopeObservable#emit)
- [forcePublish](../wiki/observables.INopeObservable#forcepublish)
- [getContent](../wiki/observables.INopeObservable#getcontent)
- [once](../wiki/observables.INopeObservable#once)
- [setContent](../wiki/observables.INopeObservable#setcontent)
- [subscribe](../wiki/observables.INopeObservable#subscribe)
- [waitFor](../wiki/observables.INopeObservable#waitfor)
- [waitForUpdate](../wiki/observables.INopeObservable#waitforupdate)

## Properties

### \_value

• **\_value**: `T`

Accessor to the currently stored value.

#### Defined in

[lib/types/nope/nopeObservable.interface.ts:310](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeObservable.interface.ts#L310)

___

### disablePublishing

• **disablePublishing**: `boolean`

Flag to Disable Publishing of the emitter. This results in 
**not** inform the relevant subscriber / observers.

#### Inherited from

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[disablePublishing](../wiki/eventEmitter.INopeEventEmitter#disablepublishing)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:204](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L204)

___

### getter

• **getter**: (`value`: `T`) => `G`

#### Type declaration

▸ (`value`): `G`

Helper to transform the data using a getter.

##### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `T` |

##### Returns

`G`

#### Inherited from

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[getter](../wiki/eventEmitter.INopeEventEmitter#getter)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:189](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L189)

___

### hasSubscriptions

• `Readonly` **hasSubscriptions**: `boolean`

Flag, showing if there exists any subscription this particular observer.

#### Inherited from

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[hasSubscriptions](../wiki/eventEmitter.INopeEventEmitter#hassubscriptions)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:257](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L257)

___

### id

• `Readonly` **id**: `string`

An id of the Observable. This might be usefull for debugging.

#### Inherited from

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[id](../wiki/eventEmitter.INopeEventEmitter#id)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:159](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L159)

___

### observable

• **observable**: `BehaviorSubject`<[`IObservableType`](../wiki/observables#iobservabletype)<`G`, `AD`\>\>

The original Observable. Implemented by an Behaviour Subject.
See here: https://www.learnrxjs.io/learn-rxjs/subjects/behaviorsubject
for more details.

#### Defined in

[lib/types/nope/nopeObservable.interface.ts:305](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeObservable.interface.ts#L305)

___

### observerLength

• `Readonly` **observerLength**: `number`

Returns the amout of interessed Subscribers / Observers.

#### Inherited from

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[observerLength](../wiki/eventEmitter.INopeEventEmitter#observerlength)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:265](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L265)

___

### options

• **options**: `any`

options.

#### Inherited from

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[options](../wiki/eventEmitter.INopeEventEmitter#options)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:164](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L164)

___

### setter

• **setter**: (`value`: `S`, `options?`: `Partial`<`AD`\>) => { `data`: `T` ; `valid`: `boolean`  }

#### Type declaration

▸ (`value`, `options?`): `Object`

Property, a custom setter.

This setter is used to determine, whether the event should be published or not
Therefore it is implemented as callback, which has to return the adpated `data`,
and a flag, which shows whether the `data` is `valid` or not. If the data is 
marked es invalid, the event wont be published.

If not required the setter must be set to `null`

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

#### Inherited from

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[setter](../wiki/eventEmitter.INopeEventEmitter#setter)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:176](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L176)

## Methods

### dispose

▸ **dispose**(): `void`

Function, used to dispose the observable.
Every item will be unsubscribed.

#### Returns

`void`

#### Inherited from

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[dispose](../wiki/eventEmitter.INopeEventEmitter#dispose)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:210](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L210)

___

### emit

▸ **emit**(`value`, `options?`): `boolean`

Function to update the Content

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `S` | The content |
| `options?` | `Partial`<`AD`\> | - |

#### Returns

`boolean`

#### Inherited from

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[emit](../wiki/eventEmitter.INopeEventEmitter#emit)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:198](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L198)

___

### forcePublish

▸ **forcePublish**(`options?`): `boolean`

Function to Force an Update.

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | `Partial`<`AD`\> |

#### Returns

`boolean`

#### Defined in

[lib/types/nope/nopeObservable.interface.ts:327](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeObservable.interface.ts#L327)

___

### getContent

▸ **getContent**(): `G`

Function to extract the Content.
If a Getter is provided, the [getter](../wiki/eventEmitter.INopeEventEmitter#getter) will be used
to Transform the data.

#### Returns

`G`

#### Defined in

[lib/types/nope/nopeObservable.interface.ts:334](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeObservable.interface.ts#L334)

___

### once

▸ **once**(`func`, `options?`): [`INopeObserver`](../wiki/eventEmitter.INopeObserver)

Creates a Subscription for the value of the Event Emitter. After one Update the Subscription will be deleted

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | [`IEventCallback`](../wiki/eventEmitter#ieventcallback)<`G`, `AD`\> | Function which is called when new Datas are pushed. The Function must follow the definition in [IEventCallback](../wiki/eventEmitter#ieventcallback) |
| `options?` | [`INopeSubscriptionOptions`](../wiki/eventEmitter.INopeSubscriptionOptions) | Additional Options used during subscribing [INopeSubscriptionOptions](../wiki/eventEmitter.INopeSubscriptionOptions) |

#### Returns

[`INopeObserver`](../wiki/eventEmitter.INopeObserver)

#### Inherited from

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[once](../wiki/eventEmitter.INopeEventEmitter#once)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:227](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L227)

___

### setContent

▸ **setContent**(`value`, `options?`): `boolean`

Function to update the Content

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `S` | The content |
| `options?` | `Partial`<`AD`\> | - |

#### Returns

`boolean`

#### Defined in

[lib/types/nope/nopeObservable.interface.ts:319](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeObservable.interface.ts#L319)

___

### subscribe

▸ **subscribe**(`listener`, `options?`): [`INopeObserver`](../wiki/eventEmitter.INopeObserver)

A Function to subscribe to updates of the Event Emitter.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `listener` | [`IEventCallback`](../wiki/eventEmitter#ieventcallback)<`G`, `AD`\> | Function which is called when new Datas are pushed. The Function must follow the definition in [IEventCallback](../wiki/eventEmitter#ieventcallback) |
| `options?` | [`INopeSubscriptionOptions`](../wiki/eventEmitter.INopeSubscriptionOptions) | Additional Options used during subscribing [INopeSubscriptionOptions](../wiki/eventEmitter.INopeSubscriptionOptions) |

#### Returns

[`INopeObserver`](../wiki/eventEmitter.INopeObserver)

#### Inherited from

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[subscribe](../wiki/eventEmitter.INopeEventEmitter#subscribe)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:217](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L217)

___

### waitFor

▸ **waitFor**(`testCallback?`, `options?`): `Promise`<`G`\>

Async Function to Wait for an Update until the given `testCallback` returns `true`.
The `testCallback` defaultly test for `true`

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `testCallback?` | [`IWaitForCallback`](../wiki/eventEmitter#iwaitforcallback)<`G`, `AD`\> | Test-Callback which can be implemented `async` or `sync`. It must return `true` to fullfill the promise. |
| `options?` | [`INopeWaitForEventOptions`](../wiki/eventEmitter.INopeWaitForEventOptions) | Options, to controll the method. (see [INopeWaitForEventOptions](../wiki/eventEmitter.INopeWaitForEventOptions)) |

#### Returns

`Promise`<`G`\>

Contains the Data, which firstly fullfilled the `testCallback`

#### Inherited from

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[waitFor](../wiki/eventEmitter.INopeEventEmitter#waitfor)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:240](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L240)

___

### waitForUpdate

▸ **waitForUpdate**(`options?`): `Promise`<`G`\>

Async Function to Wait for an Update. No specific condition must match. 
The code will be just awaited until an updat is received.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options?` | [`INopeSubscriptionOptions`](../wiki/eventEmitter.INopeSubscriptionOptions) | Additional Options for the Wait Function. |

#### Returns

`Promise`<`G`\>

#### Inherited from

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[waitForUpdate](../wiki/eventEmitter.INopeEventEmitter#waitforupdate)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:252](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L252)
