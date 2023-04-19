# Class: DataPubSubSystem

[pubSub](../wiki/pubSub).DataPubSubSystem

Default implementation of [IDataPubSubSystem](../wiki/types.nope.IDataPubSubSystem)

Extends the [PubSubSystem](../wiki/pubSub.PubSubSystem) by adding the following properties and methods:
- `pushData` to push data into the system.
- `pullData` to pull data from the system. Will allways return the current data or the default value if no data is present at the given path.
- `patternbasedPullData` to pull data with a given pattern. See the example for details.
- `patternBasedPush` to push data with a given pattern into the system.
- If you want to acces the root data please check the property `data` which will contain the entire data root that has been created.

## Hierarchy

- [`PubSubSystem`](../wiki/pubSub.PubSubSystem)<[`ITopicSetContentOptions`](../wiki/types.nope.ITopicSetContentOptions), [`INopeObservable`](../wiki/observables.INopeObservable), [`INopeTopicWithDirectAccess`](../wiki/types.nope#inopetopicwithdirectaccess)\>

  ↳ **`DataPubSubSystem`**

## Implements

- [`IDataPubSubSystem`](../wiki/types.nope.IDataPubSubSystem)

## Table of contents

### Constructors

- [constructor](../wiki/pubSub.DataPubSubSystem#constructor)

### Properties

- [\_options](../wiki/pubSub.DataPubSubSystem#_options)
- [onIncrementalDataChange](../wiki/pubSub.DataPubSubSystem#onincrementaldatachange)
- [publishers](../wiki/pubSub.DataPubSubSystem#publishers)
- [subscriptions](../wiki/pubSub.DataPubSubSystem#subscriptions)

### Accessors

- [data](../wiki/pubSub.DataPubSubSystem#data)
- [emitters](../wiki/pubSub.DataPubSubSystem#emitters)
- [options](../wiki/pubSub.DataPubSubSystem#options)

### Methods

- [dispose](../wiki/pubSub.DataPubSubSystem#dispose)
- [emit](../wiki/pubSub.DataPubSubSystem#emit)
- [patternBasedPush](../wiki/pubSub.DataPubSubSystem#patternbasedpush)
- [patternbasedPullData](../wiki/pubSub.DataPubSubSystem#patternbasedpulldata)
- [pullData](../wiki/pubSub.DataPubSubSystem#pulldata)
- [pushData](../wiki/pubSub.DataPubSubSystem#pushdata)
- [register](../wiki/pubSub.DataPubSubSystem#register)
- [registerSubscription](../wiki/pubSub.DataPubSubSystem#registersubscription)
- [toDescription](../wiki/pubSub.DataPubSubSystem#todescription)
- [unregister](../wiki/pubSub.DataPubSubSystem#unregister)
- [updateMatching](../wiki/pubSub.DataPubSubSystem#updatematching)
- [updateOptions](../wiki/pubSub.DataPubSubSystem#updateoptions)

## Constructors

### constructor

• **new DataPubSubSystem**(`options?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Partial`<[`IPubSubOptions`](../wiki/types.nope.IPubSubOptions)\> & { `generateEmitterType?`: () => [`INopeObservable`](../wiki/observables.INopeObservable)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>  } |

#### Inherited from

[PubSubSystem](../wiki/pubSub.PubSubSystem).[constructor](../wiki/pubSub.PubSubSystem#constructor)

#### Defined in

[lib/pubSub/nopePubSubSystem.ts:135](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopePubSubSystem.ts#L135)

## Properties

### \_options

• **\_options**: [`IPubSubOptions`](../wiki/types.nope.IPubSubOptions)

#### Inherited from

[PubSubSystem](../wiki/pubSub.PubSubSystem).[_options](../wiki/pubSub.PubSubSystem#_options)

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

[IDataPubSubSystem](../wiki/types.nope.IDataPubSubSystem).[onIncrementalDataChange](../wiki/types.nope.IDataPubSubSystem#onincrementaldatachange)

#### Inherited from

[PubSubSystem](../wiki/pubSub.PubSubSystem).[onIncrementalDataChange](../wiki/pubSub.PubSubSystem#onincrementaldatachange)

#### Defined in

[lib/pubSub/nopePubSubSystem.ts:76](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopePubSubSystem.ts#L76)

___

### publishers

• `Readonly` **publishers**: [`IMapBasedMergeData`](../wiki/types.nope.IMapBasedMergeData)<[`INopeTopicWithDirectAccess`](../wiki/types.nope#inopetopicwithdirectaccess)<`any`, `any`, `any`\>, [`IPubSubEmitterOptions`](../wiki/types.nope.IPubSubEmitterOptions)<[`ITopicSetContentOptions`](../wiki/types.nope.ITopicSetContentOptions)\>, [`INopeTopicWithDirectAccess`](../wiki/types.nope#inopetopicwithdirectaccess)<`any`, `any`, `any`\>, `string`\>

List containing all publishers.

**`Author`**

M.Karkowski

**`Memberof`**

IPubSubSystem

#### Implementation of

[IDataPubSubSystem](../wiki/types.nope.IDataPubSubSystem).[publishers](../wiki/types.nope.IDataPubSubSystem#publishers)

#### Inherited from

[PubSubSystem](../wiki/pubSub.PubSubSystem).[publishers](../wiki/pubSub.PubSubSystem#publishers)

#### Defined in

[lib/pubSub/nopePubSubSystem.ts:87](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopePubSubSystem.ts#L87)

___

### subscriptions

• `Readonly` **subscriptions**: [`IMapBasedMergeData`](../wiki/types.nope.IMapBasedMergeData)<[`INopeTopicWithDirectAccess`](../wiki/types.nope#inopetopicwithdirectaccess)<`any`, `any`, `any`\>, [`IPubSubEmitterOptions`](../wiki/types.nope.IPubSubEmitterOptions)<[`ITopicSetContentOptions`](../wiki/types.nope.ITopicSetContentOptions)\>, [`INopeTopicWithDirectAccess`](../wiki/types.nope#inopetopicwithdirectaccess)<`any`, `any`, `any`\>, `string`\>

List, containing all subscribers.

**`Author`**

M.Karkowski

**`Memberof`**

IPubSubSystem

#### Implementation of

[IDataPubSubSystem](../wiki/types.nope.IDataPubSubSystem).[subscriptions](../wiki/types.nope.IDataPubSubSystem#subscriptions)

#### Inherited from

[PubSubSystem](../wiki/pubSub.PubSubSystem).[subscriptions](../wiki/pubSub.PubSubSystem#subscriptions)

#### Defined in

[lib/pubSub/nopePubSubSystem.ts:79](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopePubSubSystem.ts#L79)

## Accessors

### data

• `get` **data**(): `unknown`

A Getter to return a COPY of the item. Outside of the system,
you'll never receive the original object. It is allways a clone.

**`Author`**

M.Karkowski

**`Memberof`**

PubSubSystemBase

#### Returns

`unknown`

#### Implementation of

[IDataPubSubSystem](../wiki/types.nope.IDataPubSubSystem).[data](../wiki/types.nope.IDataPubSubSystem#data)

#### Defined in

[lib/pubSub/nopeDataPubSubSystem.ts:63](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopeDataPubSubSystem.ts#L63)

___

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

[IDataPubSubSystem](../wiki/types.nope.IDataPubSubSystem).[emitters](../wiki/types.nope.IDataPubSubSystem#emitters)

#### Inherited from

PubSubSystemBase.emitters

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

[IDataPubSubSystem](../wiki/types.nope.IDataPubSubSystem).[options](../wiki/types.nope.IDataPubSubSystem#options)

#### Inherited from

PubSubSystemBase.options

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

[IDataPubSubSystem](../wiki/types.nope.IDataPubSubSystem).[dispose](../wiki/types.nope.IDataPubSubSystem#dispose)

#### Inherited from

[PubSubSystem](../wiki/pubSub.PubSubSystem).[dispose](../wiki/pubSub.PubSubSystem#dispose)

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
| `options?` | [`ITopicSetContentOptions`](../wiki/types.nope.ITopicSetContentOptions) |  |

#### Returns

`void`

#### Implementation of

[IDataPubSubSystem](../wiki/types.nope.IDataPubSubSystem).[emit](../wiki/types.nope.IDataPubSubSystem#emit)

#### Inherited from

[PubSubSystem](../wiki/pubSub.PubSubSystem).[emit](../wiki/pubSub.PubSubSystem#emit)

#### Defined in

[lib/pubSub/nopePubSubSystem.ts:562](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopePubSubSystem.ts#L562)

___

### patternBasedPush

▸ **patternBasedPush**<`T`\>(`pattern`, `data`, `options?`, `fast?`): `void`

Option to push data to the system using a pattern see [patternBasedPush](../wiki/types.nope.IDataPubSubSystem#patternbasedpush) @ [IDataPubSubSystem](../wiki/types.nope.IDataPubSubSystem)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `unknown` |

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `pattern` | `string` | `undefined` | The pattern (see [pubSub](../wiki/pubSub)) |
| `data` | `T` | `undefined` | The data to push |
| `options` | `Partial`<[`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> | `{}` | The options used during pushing the data (see [IEventAdditionalData](../wiki/eventEmitter.IEventAdditionalData)) |
| `fast` | `boolean` | `false` | If enabled, firstly, the data is pushed, afterwards, we just inform once. |

#### Returns

`void`

Nothing

#### Implementation of

[IDataPubSubSystem](../wiki/types.nope.IDataPubSubSystem).[patternBasedPush](../wiki/types.nope.IDataPubSubSystem#patternbasedpush)

#### Defined in

[lib/pubSub/nopeDataPubSubSystem.ts:113](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopeDataPubSubSystem.ts#L113)

___

### patternbasedPullData

▸ **patternbasedPullData**<`T`, `D`\>(`pattern`, `_default?`): { `data`: `T` ; `path`: `string`  }[]

Option to pull data from the system with a pattern see [patternbasedPullData](../wiki/types.nope.IDataPubSubSystem#patternbasedpulldata) @ [IDataPubSubSystem](../wiki/types.nope.IDataPubSubSystem)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `unknown` |
| `D` | ``null`` |

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `pattern` | `string` | `undefined` | The pattern (see [pubSub](../wiki/pubSub)) |
| `_default` | `D` | `null` | The Default object, if data is not present. |

#### Returns

{ `data`: `T` ; `path`: `string`  }[]

#### Implementation of

[IDataPubSubSystem](../wiki/types.nope.IDataPubSubSystem).[patternbasedPullData](../wiki/types.nope.IDataPubSubSystem#patternbasedpulldata)

#### Defined in

[lib/pubSub/nopeDataPubSubSystem.ts:98](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopeDataPubSubSystem.ts#L98)

___

### pullData

▸ **pullData**<`T`, `D`\>(`topic`, `_default?`): `T`

Option to pull data from the system see [pullData](../wiki/types.nope.IDataPubSubSystem#pulldata) @ [IDataPubSubSystem](../wiki/types.nope.IDataPubSubSystem)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `unknown` |
| `D` | ``null`` |

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `topic` | `string` | `undefined` | the Topic to use. |
| `_default` | `D` | `null` | The default object, if nothing else is provided |

#### Returns

`T`

The data. Defined as T

#### Implementation of

[IDataPubSubSystem](../wiki/types.nope.IDataPubSubSystem).[pullData](../wiki/types.nope.IDataPubSubSystem#pulldata)

#### Defined in

[lib/pubSub/nopeDataPubSubSystem.ts:88](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopeDataPubSubSystem.ts#L88)

___

### pushData

▸ **pushData**<`T`\>(`path`, `content`, `options?`): `void`

Option to push data into the system see [pushData](../wiki/types.nope.IDataPubSubSystem#pushdata) @ [IDataPubSubSystem](../wiki/types.nope.IDataPubSubSystem)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `unknown` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `path` | `string` | The path of the data. |
| `content` | `T` | The content of the Data. |
| `options` | `Partial`<[`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> | The options used during pushing the data (see [IEventAdditionalData](../wiki/eventEmitter.IEventAdditionalData)) |

#### Returns

`void`

nothing.

#### Implementation of

[IDataPubSubSystem](../wiki/types.nope.IDataPubSubSystem).[pushData](../wiki/types.nope.IDataPubSubSystem#pushdata)

#### Defined in

[lib/pubSub/nopeDataPubSubSystem.ts:74](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopeDataPubSubSystem.ts#L74)

___

### register

▸ **register**(`emitter`, `options`): [`INopeTopicWithDirectAccess`](../wiki/types.nope#inopetopicwithdirectaccess)<`any`, `any`, `any`\>

Function to register an Observable. Please define the Options, to decide
whether the data of the observable should be published or subscribed.

**`Author`**

M.Karkowski

**`Memberof`**

IPubSubSystem

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `emitter` | [`INopeObservable`](../wiki/observables.INopeObservable)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> | The Emitter to consider |
| `options` | [`IEventOptions`](../wiki/modules.IEventOptions) |  |

#### Returns

[`INopeTopicWithDirectAccess`](../wiki/types.nope#inopetopicwithdirectaccess)<`any`, `any`, `any`\>

{O}

#### Implementation of

[IDataPubSubSystem](../wiki/types.nope.IDataPubSubSystem).[register](../wiki/types.nope.IDataPubSubSystem#register)

#### Inherited from

[PubSubSystem](../wiki/pubSub.PubSubSystem).[register](../wiki/pubSub.PubSubSystem#register)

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
| `subscription` | [`IEventCallback`](../wiki/eventEmitter#ieventcallback)<`T`, [`ITopicSetContentOptions`](../wiki/types.nope.ITopicSetContentOptions)\> |  |

#### Returns

[`INopeObserver`](../wiki/eventEmitter.INopeObserver)

{INopeObserver}

#### Implementation of

[IDataPubSubSystem](../wiki/types.nope.IDataPubSubSystem).[registerSubscription](../wiki/types.nope.IDataPubSubSystem#registersubscription)

#### Inherited from

[PubSubSystem](../wiki/pubSub.PubSubSystem).[registerSubscription](../wiki/pubSub.PubSubSystem#registersubscription)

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
| `data` | `unknown` |
| `publishers` | { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[] |
| `subscribers` | { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[] |

#### Implementation of

[IDataPubSubSystem](../wiki/types.nope.IDataPubSubSystem).[toDescription](../wiki/types.nope.IDataPubSubSystem#todescription)

#### Overrides

[PubSubSystem](../wiki/pubSub.PubSubSystem).[toDescription](../wiki/pubSub.PubSubSystem#todescription)

#### Defined in

[lib/pubSub/nopeDataPubSubSystem.ts:155](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopeDataPubSubSystem.ts#L155)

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
| `emitter` | [`INopeObservable`](../wiki/observables.INopeObservable)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> |

#### Returns

`boolean`

{boolean}

#### Implementation of

[IDataPubSubSystem](../wiki/types.nope.IDataPubSubSystem).[unregister](../wiki/types.nope.IDataPubSubSystem#unregister)

#### Inherited from

[PubSubSystem](../wiki/pubSub.PubSubSystem).[unregister](../wiki/pubSub.PubSubSystem#unregister)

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

[IDataPubSubSystem](../wiki/types.nope.IDataPubSubSystem).[updateMatching](../wiki/types.nope.IDataPubSubSystem#updatematching)

#### Inherited from

[PubSubSystem](../wiki/pubSub.PubSubSystem).[updateMatching](../wiki/pubSub.PubSubSystem#updatematching)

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
| `emitter` | [`INopeObservable`](../wiki/observables.INopeObservable)<`any`, `any`, `any`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> | The Emitter to consider |
| `options` | [`IEventOptions`](../wiki/modules.IEventOptions) | The modified options |

#### Returns

`void`

#### Implementation of

[IDataPubSubSystem](../wiki/types.nope.IDataPubSubSystem).[updateOptions](../wiki/types.nope.IDataPubSubSystem#updateoptions)

#### Inherited from

[PubSubSystem](../wiki/pubSub.PubSubSystem).[updateOptions](../wiki/pubSub.PubSubSystem#updateoptions)

#### Defined in

[lib/pubSub/nopePubSubSystem.ts:298](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/pubSub/nopePubSubSystem.ts#L298)
