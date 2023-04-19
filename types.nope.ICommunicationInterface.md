# Interface: ICommunicationInterface

[types](../wiki/types).[nope](../wiki/types.nope).ICommunicationInterface

A layer is an element that is used to establish a communication connection. This element implements the connection (e.g.  a MQTT layer).

A layer is utilized by the [ICommunicationBridge](../wiki/types.nope.ICommunicationBridge)

A layer has the following functionalities provided by its interface:
- The layer must implement the methods on, which are used to listen for various events that can be subscribed to by the nope systems.
- Messages are sent out using the emit method.
- The connection status of the layer is indicated in the connected observable. This value is allowed to be true only if there is a connection.
- Sometimes the layer receives its own messages (the implementation of an udp-broadcast based layer, while broadcasting we will receive our own messages). If this is the case, the receivesOwnMessages flag must be set to true to prevent messages from being received twice.
- If a layer is not used, we can destroy it with dispose.

Currently there are 3 layers implemented:
- `MQTT` (see [MQTTLayer](../wiki/communication.layers.MQTTLayer))
- `IO-Sockets`:
   - `io-client` (see [IoSocketClientLayer](../wiki/communication.layers.IoSocketClientLayer))
   - `io-server` (see [ioSocketServerLayer](../wiki/communication.layers.ioSocketServerLayer) runs as Standalone)
- `event`: an internal layer only. Is defaultly provided. (see [EventCommunicationInterface](../wiki/communication.layers.EventCommunicationInterface))

**`Export`**

ICommunicationInterface

## Hierarchy

- **`ICommunicationInterface`**

  ↳ [`ICommunicationBridge`](../wiki/types.nope.ICommunicationBridge)

## Implemented by

- [`EventCommunicationInterface`](../wiki/communication.layers.EventCommunicationInterface)
- [`MQTTLayer`](../wiki/communication.layers.MQTTLayer)

## Table of contents

### Properties

- [connected](../wiki/types.nope.ICommunicationInterface#connected)
- [id](../wiki/types.nope.ICommunicationInterface#id)
- [receivesOwnMessages](../wiki/types.nope.ICommunicationInterface#receivesownmessages)

### Methods

- [detailListeners](../wiki/types.nope.ICommunicationInterface#detaillisteners)
- [dispose](../wiki/types.nope.ICommunicationInterface#dispose)
- [emit](../wiki/types.nope.ICommunicationInterface#emit)
- [on](../wiki/types.nope.ICommunicationInterface#on)

## Properties

### connected

• `Readonly` **connected**: [`INopeObservable`](../wiki/observables.INopeObservable)<`boolean`, `boolean`, `boolean`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

Flag, indication, whether the Layer is connected or not.

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:115](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L115)

___

### id

• `Readonly` **id**: `string`

ID of the Layer.

**`Author`**

M.Karkowski

**`Memberof`**

ICommunicationInterface

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:141](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L141)

___

### receivesOwnMessages

• `Readonly` **receivesOwnMessages**: `boolean`

Used to show, whether the the layer receives its own messages

**`Memberof`**

ICommunicationInterface

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:122](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L122)

## Methods

### detailListeners

▸ `Optional` **detailListeners**(`type`, `listeners`): `any`

Helper to detail the listeners of the "event", "rpc", "data" or "responses"

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `type` | ``"event"`` \| ``"rpc"`` \| ``"data"`` \| ``"response"`` | valid type to detail the name |
| `listeners` | `string`[] | the currently used listeners. |

#### Returns

`any`

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:129](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L129)

___

### dispose

▸ **dispose**(): `Promise`<`void`\>

Disconnect the Layer.

**`Memberof`**

ICommunicationInterface

#### Returns

`Promise`<`void`\>

{Promise<void>}

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:149](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L149)

___

### emit

▸ **emit**<`T`\>(`eventname`, `data`): `Promise`<`void`\>

used to emit some data on the bride. It will distribute the event accors

**`Author`**

M.Karkowski

**`Memberof`**

ICommunicationInterface

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`EventnameToEventType`](../wiki/types.nope#eventnametoeventtype) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventname` | `T` |
| `data` | [`EventnameToEventType`](../wiki/types.nope#eventnametoeventtype)[`T`] & [`IExtraData`](../wiki/types.nope.IExtraData) |

#### Returns

`Promise`<`void`\>

{Promise<void>}

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:107](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L107)

___

### on

▸ **on**<`T`\>(`eventname`, `cb`): `Promise`<`void`\>

used to emit some data.

**`Author`**

M.Karkowski

**`Memberof`**

ICommunicationInterface

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`EventnameToEventType`](../wiki/types.nope#eventnametoeventtype) |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventname` | `T` | The Event name |
| `cb` | (`data`: [`EventnameToEventType`](../wiki/types.nope#eventnametoeventtype)[`T`] & [`IExtraData`](../wiki/types.nope.IExtraData)) => `void` | The Callback to use. |

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:92](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L92)
