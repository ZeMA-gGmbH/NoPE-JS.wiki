# Class: Bridge

[communication](../wiki/communication).Bridge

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

## Implements

- [`ICommunicationBridge`](../wiki/types.nope.ICommunicationBridge)

## Constructors

### constructor

**new Bridge**(`id?`, `logger?`)

Creates an instance of Bridge.

**`Memberof`**

Bridge

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `id?` | `string` | `undefined` | The ID. (this can be adapted later and is only used to simplify debugging) |
| `logger` | [`ValidLoggerDefinition`](../wiki/logger#validloggerdefinition) | `false` | - |

## Properties

### connected

 **connected**: [`INopeObservable`](../wiki/observables.INopeObservable)<`boolean`, `boolean`, `boolean`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

Flag, indication, whether the Layer is connected or not.

#### Implementation of

[ICommunicationBridge](../wiki/types.nope.ICommunicationBridge).[connected](../wiki/types.nope.ICommunicationBridge#connected)

___

### considerConnection

 **considerConnection**: `boolean` = `true`

___

### id

 **id**: `string`

ID of the Layer.

**`Author`**

M.Karkowski

**`Memberof`**

ICommunicationInterface

#### Implementation of

[ICommunicationBridge](../wiki/types.nope.ICommunicationBridge).[id](../wiki/types.nope.ICommunicationBridge#id)

___

### ownDispatcherId

 **ownDispatcherId**: `string`

## Accessors

### receivesOwnMessages

`get` **receivesOwnMessages**(): `boolean`

Used to show, whether the the layer receives its own messages

**`Memberof`**

ICommunicationInterface

#### Returns

`boolean`

#### Implementation of

[ICommunicationBridge](../wiki/types.nope.ICommunicationBridge).[receivesOwnMessages](../wiki/types.nope.ICommunicationBridge#receivesownmessages)

## Methods

### addCommunicationLayer

**addCommunicationLayer**(`layer`, `forwardData?`, `considerConnection?`): `Promise`<`void`\>

Function, to add an Layer to the Bridge

**`Memberof`**

ICommunicationBridge

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `layer` | [`ICommunicationInterface`](../wiki/types.nope.ICommunicationInterface) | `undefined` | The Layer to Add. |
| `forwardData` | `boolean` | `false` | - |
| `considerConnection` | `boolean` | `false` | Flag, that enables considering this flag in the [connected](../wiki/types.nope.ICommunicationInterface#connected) flag. |

#### Returns

`Promise`<`void`\>

#### Implementation of

[ICommunicationBridge](../wiki/types.nope.ICommunicationBridge).[addCommunicationLayer](../wiki/types.nope.ICommunicationBridge#addcommunicationlayer)

___

### detailListeners

**detailListeners**(`type`, `listeners`): `void`

Helper to detail the listeners of the "event", "rpc", "data" or "responses"

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `type` | ``"event"`` \| ``"rpc"`` \| ``"data"`` \| ``"response"`` | valid type to detail the name |
| `listeners` | `string`[] | the currently used listeners. |

#### Returns

`void`

#### Implementation of

[ICommunicationBridge](../wiki/types.nope.ICommunicationBridge).[detailListeners](../wiki/types.nope.ICommunicationBridge#detaillisteners)

___

### dispose

**dispose**(): `Promise`<`void`\>

Disconnect the Layer.

**`Memberof`**

ICommunicationInterface

#### Returns

`Promise`<`void`\>

{Promise<void>}

#### Implementation of

[ICommunicationBridge](../wiki/types.nope.ICommunicationBridge).[dispose](../wiki/types.nope.ICommunicationBridge#dispose)

___

### emit

**emit**<`T`\>(`eventname`, `data`): `Promise`<`void`\>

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
| `data` | [`EventnameToEventType`](../wiki/types.nope#eventnametoeventtype)[`T`] |

#### Returns

`Promise`<`void`\>

{Promise<void>}

#### Implementation of

[ICommunicationBridge](../wiki/types.nope.ICommunicationBridge).[emit](../wiki/types.nope.ICommunicationBridge#emit)

___

### on

**on**<`T`\>(`eventname`, `cb`): `Promise`<`void`\>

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
| `cb` | (`data`: [`EventnameToEventType`](../wiki/types.nope#eventnametoeventtype)[`T`]) => `void` | The Callback to use. |

#### Returns

`Promise`<`void`\>

#### Implementation of

[ICommunicationBridge](../wiki/types.nope.ICommunicationBridge).[on](../wiki/types.nope.ICommunicationBridge#on)

___

### removeCommunicationLayer

**removeCommunicationLayer**(`layer`): `Promise`<`void`\>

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

#### Implementation of

[ICommunicationBridge](../wiki/types.nope.ICommunicationBridge).[removeCommunicationLayer](../wiki/types.nope.ICommunicationBridge#removecommunicationlayer)

___

### toDescription

**toDescription**(): `Object`

Readable status of the Connection.

**`Memberof`**

ICommunicationBridge

#### Returns

`Object`

The Statsus

| Name | Type |
| :------ | :------ |
| `connected` | `boolean` |
| `layers` | { `considerConnection`: `boolean` = item.considerConnection; `forwardData`: `boolean` = item.forwardData; `id`: `string` = item.layer.id; `receivesOwnMessages`: `boolean` = item.layer.receivesOwnMessages }[] |

#### Implementation of

[ICommunicationBridge](../wiki/types.nope.ICommunicationBridge).[toDescription](../wiki/types.nope.ICommunicationBridge#todescription)
