# Interface: ICommunicationBridge

[types](../wiki/types).[nope](../wiki/types.nope).ICommunicationBridge

A `ICommunicationBridge` is used to establish different connections (a bridge can establish several connections with different layers).

The `ICommunicationBridge` is the core interface with which all Nope core elements interact. Its main task is to add and remove multiple
layers (like 'mqtt' or 'io-sockets'; see [ICommunicationInterface](../wiki/types.nope.ICommunicationInterface))

To the outside, the bridge behaves like a [ICommunicationInterface](../wiki/types.nope.ICommunicationInterface). I.e. the methods on and emit are also implemented.
However, the bridge ensures that each of the [ICommunicationInterface](../wiki/types.nope.ICommunicationInterface) added, are able to receive and send the messages.
Furthermore the status connected indicates whether all layers are connected or not.

If different layers are only optional, e.g. all connections are covered by io-sockets, but all messages are to be mirrored
to MQTT because they are to be picked up there, then this can be taken into account in the add method. These connections
are then not taken into account in the connected status.

**`Export`**

ICommunicationBridge

## Hierarchy

- [`ICommunicationInterface`](../wiki/types.nope.ICommunicationInterface)

  ↳ **`ICommunicationBridge`**

## Implemented by

- [`Bridge`](../wiki/communication.Bridge)

## Table of contents

### Properties

- [connected](../wiki/types.nope.ICommunicationBridge#connected)
- [id](../wiki/types.nope.ICommunicationBridge#id)
- [receivesOwnMessages](../wiki/types.nope.ICommunicationBridge#receivesownmessages)

### Methods

- [addCommunicationLayer](../wiki/types.nope.ICommunicationBridge#addcommunicationlayer)
- [detailListeners](../wiki/types.nope.ICommunicationBridge#detaillisteners)
- [dispose](../wiki/types.nope.ICommunicationBridge#dispose)
- [emit](../wiki/types.nope.ICommunicationBridge#emit)
- [on](../wiki/types.nope.ICommunicationBridge#on)
- [removeCommunicationLayer](../wiki/types.nope.ICommunicationBridge#removecommunicationlayer)
- [toDescription](../wiki/types.nope.ICommunicationBridge#todescription)

## Properties

### connected

• `Readonly` **connected**: [`INopeObservable`](../wiki/observables.INopeObservable)<`boolean`, `boolean`, `boolean`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

Flag, indication, whether the Layer is connected or not.

#### Inherited from

[ICommunicationInterface](../wiki/types.nope.ICommunicationInterface).[connected](../wiki/types.nope.ICommunicationInterface#connected)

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

#### Inherited from

[ICommunicationInterface](../wiki/types.nope.ICommunicationInterface).[id](../wiki/types.nope.ICommunicationInterface#id)

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:141](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L141)

___

### receivesOwnMessages

• `Readonly` **receivesOwnMessages**: `boolean`

Used to show, whether the the layer receives its own messages

**`Memberof`**

ICommunicationInterface

#### Inherited from

[ICommunicationInterface](../wiki/types.nope.ICommunicationInterface).[receivesOwnMessages](../wiki/types.nope.ICommunicationInterface#receivesownmessages)

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:122](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L122)

## Methods

### addCommunicationLayer

▸ **addCommunicationLayer**(`layer`, `forwardData?`, `considerConnection?`): `Promise`<`void`\>

Function, to add an Layer to the Bridge

**`Memberof`**

ICommunicationBridge

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `layer` | [`ICommunicationInterface`](../wiki/types.nope.ICommunicationInterface) | The Layer to Add. |
| `forwardData?` | `boolean` | - |
| `considerConnection?` | `boolean` | Flag, that enables considering this flag in the [connected](../wiki/types.nope.ICommunicationInterface#connected) flag. |

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:179](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L179)

___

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

#### Inherited from

[ICommunicationInterface](../wiki/types.nope.ICommunicationInterface).[detailListeners](../wiki/types.nope.ICommunicationInterface#detaillisteners)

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

#### Inherited from

[ICommunicationInterface](../wiki/types.nope.ICommunicationInterface).[dispose](../wiki/types.nope.ICommunicationInterface#dispose)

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

#### Inherited from

[ICommunicationInterface](../wiki/types.nope.ICommunicationInterface).[emit](../wiki/types.nope.ICommunicationInterface#emit)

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

#### Inherited from

[ICommunicationInterface](../wiki/types.nope.ICommunicationInterface).[on](../wiki/types.nope.ICommunicationInterface#on)

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:92](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L92)

___

### removeCommunicationLayer

▸ **removeCommunicationLayer**(`layer`): `Promise`<`void`\>

Function, to remove the Layer again.
Data wont be forwarded any more.

**`Memberof`**

ICommunicationBridge

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `layer` | [`ICommunicationInterface`](../wiki/types.nope.ICommunicationInterface) | The Layer to Remove |

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:192](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L192)

___

### toDescription

▸ **toDescription**(): `Object`

Readable status of the Connection.

**`Memberof`**

ICommunicationBridge

#### Returns

`Object`

The Statsus

| Name | Type |
| :------ | :------ |
| `connected` | `boolean` |
| `layers` | { `considerConnection`: `boolean` ; `forwardData`: `boolean` ; `id`: `string` ; `receivesOwnMessages`: `boolean`  }[] |

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:200](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L200)
