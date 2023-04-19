# Interface: IPubSubSystem<AD, I, O\>

[types](../wiki/types).[nope](../wiki/types.nope).IPubSubSystem

The default Publish and Subscribe System.

The System contains of `publishers` and `subscribers` which are linked using `topics` (based on `strings`).
- To add new `publishers` or `subscribers` use the function: `register` and provide the required options (see [register](../wiki/types.nope.IPubSubSystem#register))
- To add new `subscriber` you can use the function : `registerSubscription` which will receive a topic and a `callback` (see [registerSubscription](../wiki/types.nope.IPubSubSystem#registersubscription))
- After adding `publishers` or `subscribers` you can change the behavior using `updateOptions` (see [updateOptions](../wiki/types.nope.IPubSubSystem#updateoptions))
- To remove `publishers` or `subscribers` use `unregister` (see [unregister](../wiki/types.nope.IPubSubSystem#unregister))
- to `emit` data use `emit`  (see [emit](../wiki/types.nope.IPubSubSystem#emit))
- internally, if a subscriber / publisher is added, its options are changed or its removed, the pub sub system updates an matching structure. In the case you want to perform this manually execute [updateMatching](../wiki/types.nope.IPubSubSystem#updatematching)
- to check which `publishers` and `subscribers` are present, checkout the corresponding properties.
- You can subscribe to incremental changes using the eventEmitter [onIncrementalDataChange](../wiki/types.nope.IPubSubSystem#onincrementaldatachange)
- If the pub-sub-system isnt needed any more `dispose` it!

The publisher might be `observabes` or `eventEmitters`.

The `IPubSubSystem` is implemented by the `PubSubSystemBase`-**Class**

The Behavior may differ based on the settings. Your are not able to change these options, after the instance has been created. (see [IPubSubOptions](../wiki/types.nope.IPubSubOptions) for details)
The **Default** of these options are settings are.

```typescript
{
  mqttPatternBasedSubscriptions: true,
  forwardChildData: true,
  forwardParentData: true,
  matchTopicsWithoutWildcards: true,
}
```

# Example 1

```typescript
// Describe the required Test:
let pubSubSystem = new PubSubSystemBase({
  generateEmitterType: function () {
    return new NopeEventEmitter() as INopeEventEmitter;
  },
});

// Create a Publisher for the system:
let publisher: INopeEventEmitter = new NopeEventEmitter();

pubSubSystem.register(publisher, {
  mode: "publish",
  schema: {},
  topic: "this/is/a/test",
});

// Create a Subscriber
let subscriber: INopeEventEmitter = new NopeEventEmitter();

subscriber = pubSubSystem.register(subscriber, {
  mode: "subscribe",
  schema: {},
  topic: "this/#",
});

subscriber.subscribe(console.log);
publisher.emit("Hello World!"); // Logs the following => "Hello World!", {...}
```

**`Author`**

M.Karkowski

**`Export`**

## Type parameters

| Name | Type |
| :------ | :------ |
| `AD` | extends [`ITopicSetContentOptions`](../wiki/types.nope.ITopicSetContentOptions) = [`ITopicSetContentOptions`](../wiki/types.nope.ITopicSetContentOptions) |
| `I` | extends [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`unknown`, `unknown`, `unknown`, `AD`\> = [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`unknown`, `unknown`, `unknown`, `AD`\> |
| `O` | extends [`INopeTopic`](../wiki/types.nope#inopetopic) = [`INopeTopic`](../wiki/types.nope#inopetopic) |

## Hierarchy

- **`IPubSubSystem`**

  ↳ [`IDataPubSubSystem`](../wiki/types.nope.IDataPubSubSystem)

## Implemented by

- [`PubSubSystem`](../wiki/pubSub.PubSubSystem)

## Table of contents

### Properties

- [emitters](../wiki/types.nope.IPubSubSystem#emitters)
- [onIncrementalDataChange](../wiki/types.nope.IPubSubSystem#onincrementaldatachange)
- [options](../wiki/types.nope.IPubSubSystem#options)
- [publishers](../wiki/types.nope.IPubSubSystem#publishers)
- [subscriptions](../wiki/types.nope.IPubSubSystem#subscriptions)

### Methods

- [dispose](../wiki/types.nope.IPubSubSystem#dispose)
- [emit](../wiki/types.nope.IPubSubSystem#emit)
- [register](../wiki/types.nope.IPubSubSystem#register)
- [registerSubscription](../wiki/types.nope.IPubSubSystem#registersubscription)
- [toDescription](../wiki/types.nope.IPubSubSystem#todescription)
- [unregister](../wiki/types.nope.IPubSubSystem#unregister)
- [updateMatching](../wiki/types.nope.IPubSubSystem#updatematching)
- [updateOptions](../wiki/types.nope.IPubSubSystem#updateoptions)

## Properties

### emitters

• `Readonly` **emitters**: `Object`

List all known Emitters in the System.

#### Type declaration

| Name | Type |
| :------ | :------ |
| `publishers` | { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[] |
| `subscribers` | { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[] |

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:240](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L240)

___

### onIncrementalDataChange

• `Readonly` **onIncrementalDataChange**: [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<[`IIncrementalChange`](../wiki/types.nope.IIncrementalChange), [`IIncrementalChange`](../wiki/types.nope.IIncrementalChange), [`IIncrementalChange`](../wiki/types.nope.IIncrementalChange), [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

An observable which holds the incremental data change.
this will be triggered, if the an emitter (publisher) changes its data.
Contains only the last emitted data and the topic

```typescript
// Describe the required Test:
let pubSubSystem = new PubSubSystemBase({
  generateEmitterType: function () {
    return new NopeEventEmitter() as INopeEventEmitter;
  },
});

// Create a Publisher for the system:
let publisher: INopeEventEmitter = new NopeEventEmitter();

pubSubSystem.register(publisher, {
  mode: "publish",
  schema: {},
  topic: "this/is/a/test",
});

pubSubSystem.onIncrementalDataChange.subscribe(console.log);
publisher.emit("Hello World!"); // Logs the following => {path: "this/is/a/test", data: "Hello World!"}
```

**`Author`**

M.Karkowski

**`Memberof`**

IPubSubSystem

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:349](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L349)

___

### options

• `Readonly` **options**: [`IPubSubOptions`](../wiki/types.nope.IPubSubOptions)

Options which describe the Behavior

**`Author`**

M.Karkowski

**`Memberof`**

IPubSubSystem

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:235](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L235)

___

### publishers

• `Readonly` **publishers**: [`IMapBasedMergeData`](../wiki/types.nope.IMapBasedMergeData)<`O`, [`IPubSubEmitterOptions`](../wiki/types.nope.IPubSubEmitterOptions)<`AD`\>, `O`, `string`\>

List containing all publishers.

**`Author`**

M.Karkowski

**`Memberof`**

IPubSubSystem

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:372](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L372)

___

### subscriptions

• `Readonly` **subscriptions**: [`IMapBasedMergeData`](../wiki/types.nope.IMapBasedMergeData)<`O`, [`IPubSubEmitterOptions`](../wiki/types.nope.IPubSubEmitterOptions)<`AD`\>, `O`, `string`\>

List, containing all subscribers.

**`Author`**

M.Karkowski

**`Memberof`**

IPubSubSystem

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:358](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L358)

## Methods

### dispose

▸ **dispose**(): `void`

Disposes the Pub-Sub-System.

**`Author`**

M.Karkowski

**`Memberof`**

IPubSubSystem

#### Returns

`void`

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:385](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L385)

___

### emit

▸ **emit**(`path`, `data`, `options?`): `void`

Emits an Events and all subscribes, where the pattern matches
will be informed

**`Author`**

M.Karkowski

**`Memberof`**

IPubSubSystem

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `path` | `string` | The Topic. |
| `data` | `any` | The Data of the Event. |
| `options?` | `Partial`<`AD`\> |  |

#### Returns

`void`

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:302](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L302)

___

### register

▸ **register**(`emitter`, `options`): `O`

Function to register an Observable. Please define the Options, to decide
whether the data of the observable should be published or subscribed.

**`Author`**

M.Karkowski

**`Memberof`**

IPubSubSystem

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `emitter` | `I` | The Emitter to consider |
| `options` | [`IEventOptions`](../wiki/modules.IEventOptions) |  |

#### Returns

`O`

{O}

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:255](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L255)

___

### registerSubscription

▸ **registerSubscription**<`T`\>(`path`, `subscription`): [`INopeObserver`](../wiki/eventEmitter.INopeObserver)

A Helper, that allows the user to subscribe to changes. Therfore he must transmit

**`Author`**

M.Karkowski

**`Memberof`**

IPubSubSystem

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | `unknown` | Expected Type of the content |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `path` | `string` | The |
| `subscription` | [`IEventCallback`](../wiki/eventEmitter#ieventcallback)<`T`, `AD`\> |  |

#### Returns

[`INopeObserver`](../wiki/eventEmitter.INopeObserver)

{INopeObserver}

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:287](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L287)

___

### toDescription

▸ **toDescription**(): `Object`

Lists all publishers and subscribers of the system.

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `publishers` | { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[] |
| `subscribers` | { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[] |

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:390](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L390)

___

### unregister

▸ **unregister**(`emitter`): `boolean`

Removes an observable of the Pub-Sub-System.

**`Author`**

M.Karkowski

**`Memberof`**

IPubSubSystem

#### Parameters

| Name | Type |
| :------ | :------ |
| `emitter` | `I` |

#### Returns

`boolean`

{boolean}

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:275](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L275)

___

### updateMatching

▸ **updateMatching**(): `void`

Helper to manually Trigger an update of the Matching. This will update subscribers and publishers and link them. Normally this is not necessary.

This will build an internal linking (based on the settings) between publishers and subscribers.

**`Author`**

M.Karkowski

**`Memberof`**

IPubSubSystem

#### Returns

`void`

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:312](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L312)

___

### updateOptions

▸ **updateOptions**(`emitter`, `options`): `void`

Function to update the options and there by the topics of an observable.

**`Author`**

M.Karkowski

**`Memberof`**

IPubSubSystem

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `emitter` | `I` | The Emitter to consider |
| `options` | [`IEventOptions`](../wiki/modules.IEventOptions) | The modified options |

#### Returns

`void`

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:265](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L265)
