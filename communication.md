# Namespace: communication

**`Author`**

Martin Karkowski

**`Email`**

m.karkowski@zema.de

**`Create`**

date 2021-08-04 15:30:10

**`Modify`**

date 2022-01-10 16:01:15

**`Desc`**

[description]

## Table of contents

### Namespaces

- [layers](../wiki/communication.layers)

### Classes

- [Bridge](../wiki/communication.Bridge)

### Variables

- [validLayers](../wiki/communication#validlayers)

### Functions

- [getLayer](../wiki/communication#getlayer)

## Variables

### validLayers

• `Const` **validLayers**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `event` | typeof [`Bridge`](../wiki/communication.Bridge) |
| `io-client` | typeof [`IoSocketClientLayer`](../wiki/communication.layers.IoSocketClientLayer) |
| `io-server` | typeof [`ioSocketServerLayer`](../wiki/communication.layers.ioSocketServerLayer) |
| `mqtt` | typeof [`MQTTLayer`](../wiki/communication.layers.MQTTLayer) |

#### Defined in

[lib/communication/getLayer.nodejs.ts:23](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/getLayer.nodejs.ts#L23)

## Functions

### getLayer

▸ **getLayer**(`layer`, `parameter?`, `logger?`): [`ICommunicationBridge`](../wiki/types.nope.ICommunicationBridge)

Function, that will create a Bridge, based on the provided function.
Based on the parameter "layer", a corresponding layer or mirror will
be added to the bridge. You can provide custom parameters using the
parameter "parameter". This will receive either the uri or ports.
Additionally you are able to assign a log-level to the bridge.

**`Export`**

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `layer` | `validLayerOrMirror` | `undefined` | the layer to add |
| `parameter?` | `string` \| `number` | `null` | the parameter required for the additonal layer / mirror |
| `logger?` | [`ValidLoggerDefinition`](../wiki/logger#validloggerdefinition) | `false` | the level of the debugger |

#### Returns

[`ICommunicationBridge`](../wiki/types.nope.ICommunicationBridge)

{ICommunicationBridge}

#### Defined in

[lib/communication/getLayer.nodejs.ts:50](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/communication/getLayer.nodejs.ts#L50)
