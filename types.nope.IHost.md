# Interface: IHost

[types](../wiki/types).[nope](../wiki/types.nope).IHost

## Hierarchy

- **`IHost`**

  ↳ [`IHostOverview`](../wiki/dispatcher.IHostOverview)

## Table of contents

### Properties

- [cores](../wiki/types.nope.IHost#cores)
- [cpu](../wiki/types.nope.IHost#cpu)
- [name](../wiki/types.nope.IHost#name)
- [os](../wiki/types.nope.IHost#os)
- [ram](../wiki/types.nope.IHost#ram)

## Properties

### cores

• **cores**: `number`

Number of Cores

**`Author`**

M.Karkowski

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

#### Defined in

[lib/types/nope/nopeConnectivityManager.interface.ts:42](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeConnectivityManager.interface.ts#L42)

___

### name

• **name**: `string`

#### Defined in

[lib/types/nope/nopeConnectivityManager.interface.ts:58](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeConnectivityManager.interface.ts#L58)

___

### os

• **os**: `string`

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

#### Defined in

[lib/types/nope/nopeConnectivityManager.interface.ts:50](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeConnectivityManager.interface.ts#L50)
