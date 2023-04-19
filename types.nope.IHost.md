# Interface: IHost

[types](../wiki/types).[nope](../wiki/types.nope).IHost

## Hierarchy

- **`IHost`**

  ↳ [`IHostOverview`](../wiki/dispatcher.IHostOverview)

## Properties

### cores

 **cores**: `number`

Number of Cores

**`Author`**

M.Karkowski

___

### cpu

 **cpu**: `Object`

Some Details about the Model

**`Author`**

M.Karkowski

#### Type declaration

| Name | Type |
| :------ | :------ |
| `model` | `string` |
| `speed` | `number` |
| `usage` | `number` |

___

### name

 **name**: `string`

___

### os

 **os**: `string`

___

### ram

 **ram**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `free` | `number` |
| `total` | `number` |
| `usedPerc` | `number` |
