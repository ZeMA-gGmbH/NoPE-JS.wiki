# Class: ioSocketServerLayer

[communication](../wiki/communication).[layers](../wiki/communication.layers).ioSocketServerLayer

Mirror Layer using IO-Sockets.

**`Export`**

## Hierarchy

- [`EventCommunicationInterface`](../wiki/communication.layers.EventCommunicationInterface)

  ↳ **`ioSocketServerLayer`**

## Table of contents

### Constructors

- [constructor](../wiki/communication.layers.ioSocketServerLayer#constructor)

### Properties

- [connected](../wiki/communication.layers.ioSocketServerLayer#connected)
- [id](../wiki/communication.layers.ioSocketServerLayer#id)
- [port](../wiki/communication.layers.ioSocketServerLayer#port)
- [receivesOwnMessages](../wiki/communication.layers.ioSocketServerLayer#receivesownmessages)

### Methods

- [detailListeners](../wiki/communication.layers.ioSocketServerLayer#detaillisteners)
- [dispose](../wiki/communication.layers.ioSocketServerLayer#dispose)
- [emit](../wiki/communication.layers.ioSocketServerLayer#emit)
- [on](../wiki/communication.layers.ioSocketServerLayer#on)

## Constructors

### constructor

• **new ioSocketServerLayer**(`port`, `logger?`, `profile?`)

Creates an instance of IoSocketMirrorServer.

**`Author`**

M.Karkowski

**`Memberof`**

IoSocketMirrorServer

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `port` | `number` | `undefined` | Port the Server is running on. |
| `logger?` | [`ValidLoggerDefinition`](../wiki/logger#validloggerdefinition) | `"info"` |  |
| `profile` | `boolean` | `false` | - |

#### Overrides

[EventCommunicationInterface](../wiki/communication.layers.EventCommunicationInterface).[constructor](../wiki/communication.layers.EventCommunicationInterface#constructor)

#### Defined in

[lib/communication/layers/ioSocketServerLayer.ts:36](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/layers/ioSocketServerLayer.ts#L36)

## Properties

### connected

• **connected**: [`INopeObservable`](../wiki/observables.INopeObservable)<`boolean`, `boolean`, `boolean`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

Flag, showing whether the Mirror is connected or not.

**`Memberof`**

EventMirror

#### Inherited from

[EventCommunicationInterface](../wiki/communication.layers.EventCommunicationInterface).[connected](../wiki/communication.layers.EventCommunicationInterface#connected)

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

#### Inherited from

[EventCommunicationInterface](../wiki/communication.layers.EventCommunicationInterface).[id](../wiki/communication.layers.EventCommunicationInterface#id)

#### Defined in

[lib/communication/layers/EventCommunicationInterface.ts:100](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/layers/EventCommunicationInterface.ts#L100)

___

### port

• **port**: `number`

Port the Server is running on.

#### Defined in

[lib/communication/layers/ioSocketServerLayer.ts:37](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/layers/ioSocketServerLayer.ts#L37)

___

### receivesOwnMessages

• `Readonly` **receivesOwnMessages**: `boolean` = `true`

Used to show, whether the the layer receives its own messages

**`Memberof`**

ICommunicationInterface

#### Inherited from

[EventCommunicationInterface](../wiki/communication.layers.EventCommunicationInterface).[receivesOwnMessages](../wiki/communication.layers.EventCommunicationInterface#receivesownmessages)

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

#### Inherited from

[EventCommunicationInterface](../wiki/communication.layers.EventCommunicationInterface).[detailListeners](../wiki/communication.layers.EventCommunicationInterface#detaillisteners)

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

#### Overrides

[EventCommunicationInterface](../wiki/communication.layers.EventCommunicationInterface).[dispose](../wiki/communication.layers.EventCommunicationInterface#dispose)

#### Defined in

[lib/communication/layers/ioSocketServerLayer.ts:170](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/layers/ioSocketServerLayer.ts#L170)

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

#### Inherited from

[EventCommunicationInterface](../wiki/communication.layers.EventCommunicationInterface).[emit](../wiki/communication.layers.EventCommunicationInterface#emit)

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

#### Inherited from

[EventCommunicationInterface](../wiki/communication.layers.EventCommunicationInterface).[on](../wiki/communication.layers.EventCommunicationInterface#on)

#### Defined in

[lib/communication/layers/EventCommunicationInterface.ts:38](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/layers/EventCommunicationInterface.ts#L38)
