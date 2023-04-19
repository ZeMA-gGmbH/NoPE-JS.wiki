# Class: EventCommunicationInterface

[communication](../wiki/communication).[layers](../wiki/communication.layers).EventCommunicationInterface

A Basic Mirror, used to share the events in a Mirror Style.
This Layer should not be used directly. this should only
be extended.

**`Export`**

**`Implements`**

## Hierarchy

- **`EventCommunicationInterface`**

  ↳ [`ioSocketServerLayer`](../wiki/communication.layers.ioSocketServerLayer)

  ↳ [`IoSocketClientLayer`](../wiki/communication.layers.IoSocketClientLayer)

## Implements

- [`ICommunicationInterface`](../wiki/types.nope.ICommunicationInterface)

## Table of contents

### Constructors

- [constructor](../wiki/communication.layers.EventCommunicationInterface#constructor)

### Properties

- [connected](../wiki/communication.layers.EventCommunicationInterface#connected)
- [id](../wiki/communication.layers.EventCommunicationInterface#id)
- [receivesOwnMessages](../wiki/communication.layers.EventCommunicationInterface#receivesownmessages)

### Methods

- [detailListeners](../wiki/communication.layers.EventCommunicationInterface#detaillisteners)
- [dispose](../wiki/communication.layers.EventCommunicationInterface#dispose)
- [emit](../wiki/communication.layers.EventCommunicationInterface#emit)
- [on](../wiki/communication.layers.EventCommunicationInterface#on)

## Constructors

### constructor

• **new EventCommunicationInterface**(`_emitter?`, `_logger?`, `receivesOwnMessages?`)

Creates an instance of EventMirror.

**`Memberof`**

EventMirror

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `_emitter?` | [`IEmitter`](../wiki/types.nope.IEmitter) | `undefined` | - |
| `_logger?` | [`ILogger`](../wiki/logger.ILogger) | `undefined` | a Logger |
| `receivesOwnMessages` | `boolean` | `true` | - |

#### Defined in

[lib/communication/layers/EventCommunicationInterface.ts:83](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/layers/EventCommunicationInterface.ts#L83)

## Properties

### connected

• **connected**: [`INopeObservable`](../wiki/observables.INopeObservable)<`boolean`, `boolean`, `boolean`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

Flag, showing whether the Mirror is connected or not.

**`Memberof`**

EventMirror

#### Implementation of

[ICommunicationInterface](../wiki/types.nope.ICommunicationInterface).[connected](../wiki/types.nope.ICommunicationInterface#connected)

#### Defined in

[lib/communication/layers/EventCommunicationInterface.ts:70](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/layers/EventCommunicationInterface.ts#L70)

___

### id

• **id**: `string`

ID of the Layer.

**`Author`**

M.Karkowski

**`Memberof`**

ICommunicationInterface

#### Implementation of

[ICommunicationInterface](../wiki/types.nope.ICommunicationInterface).[id](../wiki/types.nope.ICommunicationInterface#id)

#### Defined in

[lib/communication/layers/EventCommunicationInterface.ts:100](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/layers/EventCommunicationInterface.ts#L100)

___

### receivesOwnMessages

• `Readonly` **receivesOwnMessages**: `boolean` = `true`

Used to show, whether the the layer receives its own messages

**`Memberof`**

ICommunicationInterface

#### Implementation of

[ICommunicationInterface](../wiki/types.nope.ICommunicationInterface).[receivesOwnMessages](../wiki/types.nope.ICommunicationInterface#receivesownmessages)

#### Defined in

[lib/communication/layers/EventCommunicationInterface.ts:86](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/layers/EventCommunicationInterface.ts#L86)

## Methods

### detailListeners

▸ **detailListeners**(`type`, `listeners`): `void`

Helper to detail the listeners of the "event", "rpc", "data" or "responses"

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `type` | ``"event"`` \| ``"rpc"`` \| ``"data"`` \| ``"response"`` | valid type to detail the name |
| `listeners` | `string`[] | the currently used listeners. |

#### Returns

`void`

#### Implementation of

[ICommunicationInterface](../wiki/types.nope.ICommunicationInterface).[detailListeners](../wiki/types.nope.ICommunicationInterface#detaillisteners)

#### Defined in

[lib/communication/layers/EventCommunicationInterface.ts:93](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/layers/EventCommunicationInterface.ts#L93)

___

### dispose

▸ **dispose**(): `Promise`<`void`\>

Disconnect the Layer.

**`Memberof`**

ICommunicationInterface

#### Returns

`Promise`<`void`\>

{Promise<void>}

#### Implementation of

[ICommunicationInterface](../wiki/types.nope.ICommunicationInterface).[dispose](../wiki/types.nope.ICommunicationInterface#dispose)

#### Defined in

[lib/communication/layers/EventCommunicationInterface.ts:72](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/layers/EventCommunicationInterface.ts#L72)

___

### emit

▸ **emit**<`T`\>(`eventname`, `data`): `Promise`<`void`\>

Function, which will be used to emit data

**`Memberof`**

EventMirror

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`EventnameToEventType`](../wiki/types.nope#eventnametoeventtype) |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventname` | `T` | - |
| `data` | [`EventnameToEventType`](../wiki/types.nope#eventnametoeventtype)[`T`] | the data to emit |

#### Returns

`Promise`<`void`\>

#### Implementation of

[ICommunicationInterface](../wiki/types.nope.ICommunicationInterface).[emit](../wiki/types.nope.ICommunicationInterface#emit)

#### Defined in

[lib/communication/layers/EventCommunicationInterface.ts:57](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/layers/EventCommunicationInterface.ts#L57)

___

### on

▸ **on**<`T`\>(`eventname`, `cb`): `Promise`<`void`\>

Function which will be used to subscribe Data

**`Memberof`**

EventMirror

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`EventnameToEventType`](../wiki/types.nope#eventnametoeventtype) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventname` | `T` |
| `cb` | (`data`: [`EventnameToEventType`](../wiki/types.nope#eventnametoeventtype)[`T`]) => `void` |

#### Returns

`Promise`<`void`\>

#### Implementation of

[ICommunicationInterface](../wiki/types.nope.ICommunicationInterface).[on](../wiki/types.nope.ICommunicationInterface#on)

#### Defined in

[lib/communication/layers/EventCommunicationInterface.ts:38](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/layers/EventCommunicationInterface.ts#L38)
