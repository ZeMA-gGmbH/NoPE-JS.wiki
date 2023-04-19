# Interface: INopeStatusInfo

[types](../wiki/types).[nope](../wiki/types.nope).INopeStatusInfo

## Table of contents

### Properties

- [connectedSince](../wiki/types.nope.INopeStatusInfo#connectedsince)
- [env](../wiki/types.nope.INopeStatusInfo#env)
- [host](../wiki/types.nope.INopeStatusInfo#host)
- [id](../wiki/types.nope.INopeStatusInfo#id)
- [isMaster](../wiki/types.nope.INopeStatusInfo#ismaster)
- [isMasterForced](../wiki/types.nope.INopeStatusInfo#ismasterforced)
- [pid](../wiki/types.nope.INopeStatusInfo#pid)
- [plugins](../wiki/types.nope.INopeStatusInfo#plugins)
- [status](../wiki/types.nope.INopeStatusInfo#status)
- [timestamp](../wiki/types.nope.INopeStatusInfo#timestamp)
- [version](../wiki/types.nope.INopeStatusInfo#version)

## Properties

### connectedSince

• **connectedSince**: `number`

The Amount of Time, the system is up.

**`Author`**

M.Karkowski

**`Memberof`**

INopeStatusInfo

#### Defined in

[lib/types/nope/nopeConnectivityManager.interface.ts:85](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeConnectivityManager.interface.ts#L85)

___

### env

• **env**: `string`

The Environment, in which the Dispatcher is running
In nodejs it should be "nodejs".

**`Author`**

M.Karkowski

**`Memberof`**

IDispatcherInfo

#### Defined in

[lib/types/nope/nopeConnectivityManager.interface.ts:118](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeConnectivityManager.interface.ts#L118)

___

### host

• **host**: [`IHost`](../wiki/types.nope.IHost)

Some Information about the Host.

**`Author`**

M.Karkowski

**`Memberof`**

IDispatcherInfo

#### Defined in

[lib/types/nope/nopeConnectivityManager.interface.ts:134](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeConnectivityManager.interface.ts#L134)

___

### id

• **id**: `string`

Id of the Dispatcher

**`Author`**

M.Karkowski

**`Memberof`**

IDispatcherInfo

#### Defined in

[lib/types/nope/nopeConnectivityManager.interface.ts:69](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeConnectivityManager.interface.ts#L69)

___

### isMaster

• **isMaster**: `boolean`

Status, whether the system is regarded as master or not.

**`Author`**

M.Karkowski

**`Memberof`**

INopeStatusInfo

#### Defined in

[lib/types/nope/nopeConnectivityManager.interface.ts:101](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeConnectivityManager.interface.ts#L101)

___

### isMasterForced

• **isMasterForced**: `boolean`

Status, whether master-status is forced or not.

**`Author`**

M.Karkowski

**`Memberof`**

INopeStatusInfo

#### Defined in

[lib/types/nope/nopeConnectivityManager.interface.ts:109](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeConnectivityManager.interface.ts#L109)

___

### pid

• **pid**: `string` \| `number`

Process ID of the Dispatcher.

#### Defined in

[lib/types/nope/nopeConnectivityManager.interface.ts:138](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeConnectivityManager.interface.ts#L138)

___

### plugins

• **plugins**: `string`[]

Field containing the Plugins

#### Defined in

[lib/types/nope/nopeConnectivityManager.interface.ts:142](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeConnectivityManager.interface.ts#L142)

___

### status

• **status**: [`ENopeDispatcherStatus`](../wiki/types.nope.ENopeDispatcherStatus)

The Status of the Dispatcher

**`Author`**

M.Karkowski

**`Memberof`**

IDispatcherInfo

#### Defined in

[lib/types/nope/nopeConnectivityManager.interface.ts:93](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeConnectivityManager.interface.ts#L93)

___

### timestamp

• **timestamp**: `number`

Timestamp of the Message

**`Author`**

M.Karkowski

**`Memberof`**

IDispatcherInfo

#### Defined in

[lib/types/nope/nopeConnectivityManager.interface.ts:77](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeConnectivityManager.interface.ts#L77)

___

### version

• **version**: `string`

Displays the current Version of the Implementation. This is espacially relevant
for the protocol

**`Author`**

M.Karkowski

**`Memberof`**

IDispatcherInfo

#### Defined in

[lib/types/nope/nopeConnectivityManager.interface.ts:127](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeConnectivityManager.interface.ts#L127)
