# Class: PubSubSystem<AD, I, O\>

[pubSub](../wiki/pubSub).PubSubSystem

Default implementation of a [IPubSubSystem](../wiki/types.nope.IPubSubSystem).

## Type parameters

| Name | Type |
| :------ | :------ |
| `AD` | extends [`ITopicSetContentOptions`](../wiki/types.nope.ITopicSetContentOptions) & { `pubSubUpdate?`: `boolean`  } = [`ITopicSetContentOptions`](../wiki/types.nope.ITopicSetContentOptions) |
| `I` | extends [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`unknown`, `unknown`, `unknown`, `AD`\> = [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`unknown`, `unknown`, `unknown`, `AD`\> |
| `O` | extends [`INopeTopic`](../wiki/types.nope#inopetopic) = [`INopeTopic`](../wiki/types.nope#inopetopic) |

## Hierarchy

- **`PubSubSystem`**

  ↳ [`DataPubSubSystem`](../wiki/pubSub.DataPubSubSystem)

## Implements

- [`IPubSubSystem`](../wiki/types.nope.IPubSubSystem)<`AD`, `I`, `O`\>

## Table of contents

### Constructors

- [constructor](../wiki/pubSub.PubSubSystem#constructor)

### Properties

- [\_options](../wiki/pubSub.PubSubSystem#_options)
- [onIncrementalDataChange](../wiki/pubSub.PubSubSystem#onincrementaldatachange)
- [publishers](../wiki/pubSub.PubSubSystem#publishers)
- [subscriptions](../wiki/pubSub.PubSubSystem#subscriptions)

### Accessors

- [emitters](../wiki/pubSub.PubSubSystem#emitters)
- [options](../wiki/pubSub.PubSubSystem#options)

### Methods

- [dispose](../wiki/pubSub.PubSubSystem#dispose)
- [emit](../wiki/pubSub.PubSubSystem#emit)
- [register](../wiki/pubSub.PubSubSystem#register)
- [registerSubscription](../wiki/pubSub.PubSubSystem#registersubscription)
- [toDescription](../wiki/pubSub.PubSubSystem#todescription)
- [unregister](../wiki/pubSub.PubSubSystem#unregister)
- [updateMatching](../wiki/pubSub.PubSubSystem#updatematching)
- [updateOptions](../wiki/pubSub.PubSubSystem#updateoptions)

## Constructors

### constructor

• **new PubSubSystem**<`AD`, `I`, `O`\>(`options?`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `AD` | extends [`ITopicSetContentOptions`](../wiki/types.nope.ITopicSetContentOptions) & { `pubSubUpdate?`: `boolean`  } = [`ITopicSetContentOptions`](../wiki/types.nope.ITopicSetContentOptions) |
| `I` | extends [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`unknown`, `unknown`, `unknown`, `AD`, `I`\> = [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`unknown`, `unknown`, `unknown`, `AD`\> |
| `O` | extends [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`any`, `any`, `any`, [`ITopicSetContentOptions`](../wiki/types.nope.ITopicSetContentOptions), `O`\> = [`INopeTopic`](../wiki/types.nope#inopetopic)<`any`, `any`, `any`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Partial`<[`IPubSubOptions`](../wiki/types.nope.IPubSubOptions)\> & { `generateEmitterType?`: () => `I`  } |

#### Defined in

[lib/pubSub/nopePubSubSystem.ts:135](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopePubSubSystem.ts#L135)

## Properties

### \_options

• **\_options**: [`IPubSubOptions`](../wiki/types.nope.IPubSubOptions)

#### Defined in

[lib/pubSub/nopePubSubSystem.ts:64](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopePubSubSystem.ts#L64)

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

#### Implementation of

[IPubSubSystem](../wiki/types.nope.IPubSubSystem).[onIncrementalDataChange](../wiki/types.nope.IPubSubSystem#onincrementaldatachange)

#### Defined in

[lib/pubSub/nopePubSubSystem.ts:76](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopePubSubSystem.ts#L76)

___

### publishers

• `Readonly` **publishers**: [`IMapBasedMergeData`](../wiki/types.nope.IMapBasedMergeData)<`O`, [`IPubSubEmitterOptions`](../wiki/types.nope.IPubSubEmitterOptions)<`AD`\>, `O`, `string`\>

List containing all publishers.

**`Author`**

M.Karkowski

**`Memberof`**

IPubSubSystem

#### Implementation of

[IPubSubSystem](../wiki/types.nope.IPubSubSystem).[publishers](../wiki/types.nope.IPubSubSystem#publishers)

#### Defined in

[lib/pubSub/nopePubSubSystem.ts:87](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopePubSubSystem.ts#L87)

___

### subscriptions

• `Readonly` **subscriptions**: [`IMapBasedMergeData`](../wiki/types.nope.IMapBasedMergeData)<`O`, [`IPubSubEmitterOptions`](../wiki/types.nope.IPubSubEmitterOptions)<`AD`\>, `O`, `string`\>

List, containing all subscribers.

**`Author`**

M.Karkowski

**`Memberof`**

IPubSubSystem

#### Implementation of

[IPubSubSystem](../wiki/types.nope.IPubSubSystem).[subscriptions](../wiki/types.nope.IPubSubSystem#subscriptions)

#### Defined in

[lib/pubSub/nopePubSubSystem.ts:79](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopePubSubSystem.ts#L79)

## Accessors

### emitters

• `get` **emitters**(): `Object`

List all known Emitters in the System.

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `publishers` | { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[] |
| `subscribers` | { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[] |

#### Implementation of

[IPubSubSystem](../wiki/types.nope.IPubSubSystem).[emitters](../wiki/types.nope.IPubSubSystem#emitters)

#### Defined in

[lib/pubSub/nopePubSubSystem.ts:373](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopePubSubSystem.ts#L373)

___

### options

• `get` **options**(): [`IPubSubOptions`](../wiki/types.nope.IPubSubOptions)

Options which describe the Behavior

**`Author`**

M.Karkowski

**`Memberof`**

IPubSubSystem

#### Returns

[`IPubSubOptions`](../wiki/types.nope.IPubSubOptions)

#### Implementation of

[IPubSubSystem](../wiki/types.nope.IPubSubSystem).[options](../wiki/types.nope.IPubSubSystem#options)

#### Defined in

[lib/pubSub/nopePubSubSystem.ts:71](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopePubSubSystem.ts#L71)

## Methods

### dispose

▸ **dispose**(): `void`

Unregisters all Emitters and removes all subscriptions of the
"onIncrementalDataChange", "publishers" and "subscriptions"

**`Author`**

M.Karkowski

**`Memberof`**

PubSubSystemBase

#### Returns

`void`

#### Implementation of

[IPubSubSystem](../wiki/types.nope.IPubSubSystem).[dispose](../wiki/types.nope.IPubSubSystem#dispose)

#### Defined in

[lib/pubSub/nopePubSubSystem.ts:573](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopePubSubSystem.ts#L573)

___

### emit

▸ **emit**(`eventName`, `data`, `options?`): `void`

Emits an Events and all subscribes, where the pattern matches
will be informed

**`Author`**

M.Karkowski

**`Memberof`**

IPubSubSystem

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` | The Topic. |
| `data` | `any` | The Data of the Event. |
| `options?` | `AD` |  |

#### Returns

`void`

#### Implementation of

[IPubSubSystem](../wiki/types.nope.IPubSubSystem).[emit](../wiki/types.nope.IPubSubSystem#emit)

#### Defined in

[lib/pubSub/nopePubSubSystem.ts:562](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopePubSubSystem.ts#L562)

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

#### Implementation of

[IPubSubSystem](../wiki/types.nope.IPubSubSystem).[register](../wiki/types.nope.IPubSubSystem#register)

#### Defined in

[lib/pubSub/nopePubSubSystem.ts:178](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopePubSubSystem.ts#L178)

___

### registerSubscription

▸ **registerSubscription**<`T`\>(`topic`, `subscription`): [`INopeObserver`](../wiki/eventEmitter.INopeObserver)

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
| `topic` | `string` | The |
| `subscription` | [`IEventCallback`](../wiki/eventEmitter#ieventcallback)<`T`, `AD`\> |  |

#### Returns

[`INopeObserver`](../wiki/eventEmitter.INopeObserver)

{INopeObserver}

#### Implementation of

[IPubSubSystem](../wiki/types.nope.IPubSubSystem).[registerSubscription](../wiki/types.nope.IPubSubSystem#registersubscription)

#### Defined in

[lib/pubSub/nopePubSubSystem.ts:350](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopePubSubSystem.ts#L350)

___

### toDescription

▸ **toDescription**(): `Object`

Describes the Data.

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `publishers` | { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[] |
| `subscribers` | { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[] |

#### Implementation of

[IPubSubSystem](../wiki/types.nope.IPubSubSystem).[toDescription](../wiki/types.nope.IPubSubSystem#todescription)

#### Defined in

[lib/pubSub/nopePubSubSystem.ts:847](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopePubSubSystem.ts#L847)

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

#### Implementation of

[IPubSubSystem](../wiki/types.nope.IPubSubSystem).[unregister](../wiki/types.nope.IPubSubSystem#unregister)

#### Defined in

[lib/pubSub/nopePubSubSystem.ts:333](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopePubSubSystem.ts#L333)

___

### updateMatching

▸ **updateMatching**(): `void`

Internal Match-Making Algorithm. This allowes to Create a predefined
List between Publishers and Subscribers. Thereby the Process is speed
up, by utilizing this Look-Up-Table

**`Author`**

M.Karkowski

**`Memberof`**

PubSubSystemBase

#### Returns

`void`

#### Implementation of

[IPubSubSystem](../wiki/types.nope.IPubSubSystem).[updateMatching](../wiki/types.nope.IPubSubSystem#updatematching)

#### Defined in

[lib/pubSub/nopePubSubSystem.ts:409](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopePubSubSystem.ts#L409)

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

#### Implementation of

[IPubSubSystem](../wiki/types.nope.IPubSubSystem).[updateOptions](../wiki/types.nope.IPubSubSystem#updateoptions)

#### Defined in

[lib/pubSub/nopePubSubSystem.ts:298](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopePubSubSystem.ts#L298)
