# Interface: INopeStatusInfo

[types](../wiki/types).[nope](../wiki/types.nope).INopeStatusInfo

## Properties

### connectedSince

 **connectedSince**: `number`

The Amount of Time, the system is up.

**`Author`**

M.Karkowski

**`Memberof`**

INopeStatusInfo

___

### env

 **env**: `string`

The Environment, in which the Dispatcher is running
In nodejs it should be "nodejs".

**`Author`**

M.Karkowski

**`Memberof`**

IDispatcherInfo

___

### host

 **host**: [`IHost`](../wiki/types.nope.IHost)

Some Information about the Host.

**`Author`**

M.Karkowski

**`Memberof`**

IDispatcherInfo

___

### id

 **id**: `string`

Id of the Dispatcher

**`Author`**

M.Karkowski

**`Memberof`**

IDispatcherInfo

___

### isMaster

 **isMaster**: `boolean`

Status, whether the system is regarded as master or not.

**`Author`**

M.Karkowski

**`Memberof`**

INopeStatusInfo

___

### isMasterForced

 **isMasterForced**: `boolean`

Status, whether master-status is forced or not.

**`Author`**

M.Karkowski

**`Memberof`**

INopeStatusInfo

___

### pid

 **pid**: `string` \| `number`

Process ID of the Dispatcher.

___

### plugins

 **plugins**: `string`[]

Field containing the Plugins

___

### status

 **status**: [`ENopeDispatcherStatus`](../wiki/types.nope.ENopeDispatcherStatus)

The Status of the Dispatcher

**`Author`**

M.Karkowski

**`Memberof`**

IDispatcherInfo

___

### timestamp

 **timestamp**: `number`

Timestamp of the Message

**`Author`**

M.Karkowski

**`Memberof`**

IDispatcherInfo

___

### version

 **version**: `string`

Displays the current Version of the Implementation. This is espacially relevant
for the protocol

**`Author`**

M.Karkowski

**`Memberof`**

IDispatcherInfo
