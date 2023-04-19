# Class: MQTTLayer

[communication](../wiki/communication).[layers](../wiki/communication.layers).MQTTLayer

Default implementation of an [ICommunicationInterface](../wiki/types.nope.ICommunicationInterface).

This layer will use mqtt to connect and transport messages.

Defaultly all messages will be subscribed on the following topics:
- `+/nope/<eventname>`

Defaultly all messages will be published on the following topics:
- `<preTopic>/nope/<eventname>`
- `preTopic` is set to the hostname.

The Layer is able to forward data, events etc to default ports.
Asume data is emitted using the `dataChanged` emit. If the flag
`forwardToCustomTopics` is set to true, the path of the data will
directly forward to mqtt.

## Implements

- [`ICommunicationInterface`](../wiki/types.nope.ICommunicationInterface)

## Table of contents

### Constructors

- [constructor](../wiki/communication.layers.MQTTLayer#constructor)

### Properties

- [connected](../wiki/communication.layers.MQTTLayer#connected)
- [considerConnection](../wiki/communication.layers.MQTTLayer#considerconnection)
- [forwardToCustomTopics](../wiki/communication.layers.MQTTLayer#forwardtocustomtopics)
- [id](../wiki/communication.layers.MQTTLayer#id)
- [preTopic](../wiki/communication.layers.MQTTLayer#pretopic)
- [qos](../wiki/communication.layers.MQTTLayer#qos)
- [receivesOwnMessages](../wiki/communication.layers.MQTTLayer#receivesownmessages)
- [uri](../wiki/communication.layers.MQTTLayer#uri)

### Methods

- [dispose](../wiki/communication.layers.MQTTLayer#dispose)
- [emit](../wiki/communication.layers.MQTTLayer#emit)
- [on](../wiki/communication.layers.MQTTLayer#on)

## Constructors

### constructor

• **new MQTTLayer**(`uri`, `logger?`, `preTopic?`, `qos?`, `forwardToCustomTopics?`)

Creates an instance of MQTTLayer.

**`Memberof`**

MQTTLayer

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `uri` | `string` | `undefined` | Uri of the Broker. e.g. `mqtt://localhost:1883` or `ws://localhost:9000`. |
| `logger?` | [`ValidLoggerDefinition`](../wiki/logger#validloggerdefinition) | `"info"` | Logger level |
| `preTopic?` | `string` | `undefined` | Defaultly all messages will be published on the following topics: `<preTopic>/nope/<eventname>`. `preTopic` is defaultly set to the hostname of the node in which `NoPE` is running. |
| `qos?` | ``0`` \| ``1`` \| ``2`` | `2` | The QOS of mqtt. see https://www.hivemq.com/blog/mqtt-essentials-part-6-mqtt-quality-of-service-levels/ for more details. Default = Exactly once. Otherwise there might be an issue. |
| `forwardToCustomTopics?` | `boolean` | `true` | The Layer is able to forward data, events etc to default ports. This flag enables this behavior |

#### Defined in

[lib/communication/layers/mqttLayer.ts:109](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/layers/mqttLayer.ts#L109)

## Properties

### connected

• **connected**: [`NopeObservable`](../wiki/observables.NopeObservable)<`boolean`, `boolean`, `boolean`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

Flag, indication, whether the Layer is connected or not.

#### Implementation of

[ICommunicationInterface](../wiki/types.nope.ICommunicationInterface).[connected](../wiki/types.nope.ICommunicationInterface#connected)

#### Defined in

[lib/communication/layers/mqttLayer.ts:92](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/layers/mqttLayer.ts#L92)

___

### considerConnection

• **considerConnection**: `boolean`

#### Defined in

[lib/communication/layers/mqttLayer.ts:93](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/layers/mqttLayer.ts#L93)

___

### forwardToCustomTopics

• **forwardToCustomTopics**: `boolean` = `true`

The Layer is able to forward data, events etc to default ports. This flag enables this behavior

#### Defined in

[lib/communication/layers/mqttLayer.ts:114](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/layers/mqttLayer.ts#L114)

___

### id

• **id**: `string`

See [id](../wiki/types.nope.ICommunicationInterface#id)

#### Implementation of

[ICommunicationInterface](../wiki/types.nope.ICommunicationInterface).[id](../wiki/types.nope.ICommunicationInterface#id)

#### Defined in

[lib/communication/layers/mqttLayer.ts:98](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/layers/mqttLayer.ts#L98)

___

### preTopic

• **preTopic**: `string`

Defaultly all messages will be published on the following topics: `<preTopic>/nope/<eventname>`. `preTopic` is defaultly set to the hostname of the node in which `NoPE` is running.

#### Defined in

[lib/communication/layers/mqttLayer.ts:112](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/layers/mqttLayer.ts#L112)

___

### qos

• **qos**: ``0`` \| ``1`` \| ``2`` = `2`

The QOS of mqtt. see https://www.hivemq.com/blog/mqtt-essentials-part-6-mqtt-quality-of-service-levels/ for more details. Default = Exactly once. Otherwise there might be an issue.

#### Defined in

[lib/communication/layers/mqttLayer.ts:113](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/layers/mqttLayer.ts#L113)

___

### receivesOwnMessages

• `Readonly` **receivesOwnMessages**: `boolean`

Used to show, whether the the layer receives its own messages

**`Memberof`**

ICommunicationInterface

#### Implementation of

[ICommunicationInterface](../wiki/types.nope.ICommunicationInterface).[receivesOwnMessages](../wiki/types.nope.ICommunicationInterface#receivesownmessages)

#### Defined in

[lib/communication/layers/mqttLayer.ts:216](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/layers/mqttLayer.ts#L216)

___

### uri

• **uri**: `string`

Uri of the Broker. e.g. `mqtt://localhost:1883` or `ws://localhost:9000`.

#### Defined in

[lib/communication/layers/mqttLayer.ts:110](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/layers/mqttLayer.ts#L110)

## Methods

### dispose

▸ **dispose**(): `Promise`<`void`\>

Function to dispose the Interface.

#### Returns

`Promise`<`void`\>

nothing

#### Implementation of

[ICommunicationInterface](../wiki/types.nope.ICommunicationInterface).[dispose](../wiki/types.nope.ICommunicationInterface#dispose)

#### Defined in

[lib/communication/layers/mqttLayer.ts:336](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/layers/mqttLayer.ts#L336)

___

### emit

▸ **emit**<`T`\>(`eventname`, `data`): `Promise`<`void`\>

See [emit](../wiki/types.nope.ICommunicationInterface#emit)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`EventnameToEventType`](../wiki/types.nope#eventnametoeventtype) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventname` | `T` |
| `data` | [`EventnameToEventType`](../wiki/types.nope#eventnametoeventtype)[`T`] |

#### Returns

`Promise`<`void`\>

#### Implementation of

[ICommunicationInterface](../wiki/types.nope.ICommunicationInterface).[emit](../wiki/types.nope.ICommunicationInterface#emit)

#### Defined in

[lib/communication/layers/mqttLayer.ts:180](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/layers/mqttLayer.ts#L180)

___

### on

▸ **on**<`T`\>(`eventname`, `cb`): `Promise`<`void`\>

See [on](../wiki/types.nope.ICommunicationInterface#on)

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

[lib/communication/layers/mqttLayer.ts:170](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/layers/mqttLayer.ts#L170)
