# Interface: IHostOverview

[dispatcher](../wiki/dispatcher).IHostOverview

## Hierarchy

- [`IHost`](../wiki/types.nope.IHost)

  ↳ **`IHostOverview`**

## Table of contents

### Properties

- [cores](../wiki/dispatcher.IHostOverview#cores)
- [cpu](../wiki/dispatcher.IHostOverview#cpu)
- [dispatchers](../wiki/dispatcher.IHostOverview#dispatchers)
- [instances](../wiki/dispatcher.IHostOverview#instances)
- [name](../wiki/dispatcher.IHostOverview#name)
- [os](../wiki/dispatcher.IHostOverview#os)
- [ram](../wiki/dispatcher.IHostOverview#ram)
- [services](../wiki/dispatcher.IHostOverview#services)

## Properties

### cores

• **cores**: `number`

Number of Cores

**`Author`**

M.Karkowski

#### Inherited from

[IHost](../wiki/types.nope.IHost).[cores](../wiki/types.nope.IHost#cores)

#### Defined in

[lib/types/nope/nopeConnectivityManager.interface.ts:36](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeConnectivityManager.interface.ts#L36)

___

### cpu

• **cpu**: `Object`

Some Details about the Model

**`Author`**

M.Karkowski

#### Type declaration

| Name | Type |
| :------ | :------ |
| `model` | `string` |
| `speed` | `number` |
| `usage` | `number` |

#### Inherited from

[IHost](../wiki/types.nope.IHost).[cpu](../wiki/types.nope.IHost#cpu)

#### Defined in

[lib/types/nope/nopeConnectivityManager.interface.ts:42](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeConnectivityManager.interface.ts#L42)

___

### dispatchers

• **dispatchers**: { `id`: `string` ; `pid`: `string` \| `number`  }[]

#### Defined in

[lib/types/nope/nopeDispatcher.interface.ts:82](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDispatcher.interface.ts#L82)

___

### instances

• **instances**: [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)[]

#### Defined in

[lib/types/nope/nopeDispatcher.interface.ts:86](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDispatcher.interface.ts#L86)

___

### name

• **name**: `string`

#### Inherited from

[IHost](../wiki/types.nope.IHost).[name](../wiki/types.nope.IHost#name)

#### Defined in

[lib/types/nope/nopeConnectivityManager.interface.ts:58](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeConnectivityManager.interface.ts#L58)

___

### os

• **os**: `string`

#### Inherited from

[IHost](../wiki/types.nope.IHost).[os](../wiki/types.nope.IHost#os)

#### Defined in

[lib/types/nope/nopeConnectivityManager.interface.ts:49](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeConnectivityManager.interface.ts#L49)

___

### ram

• **ram**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `free` | `number` |
| `total` | `number` |
| `usedPerc` | `number` |

#### Inherited from

[IHost](../wiki/types.nope.IHost).[ram](../wiki/types.nope.IHost#ram)

#### Defined in

[lib/types/nope/nopeConnectivityManager.interface.ts:50](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeConnectivityManager.interface.ts#L50)

___

### services

• **services**: { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[]

#### Defined in

[lib/types/nope/nopeDispatcher.interface.ts:87](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDispatcher.interface.ts#L87)
