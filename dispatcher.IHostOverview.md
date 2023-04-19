# Interface: IHostOverview

[dispatcher](../wiki/dispatcher).IHostOverview

## Hierarchy

- [`IHost`](../wiki/types.nope.IHost)

  ↳ **`IHostOverview`**

## Properties

### cores

 **cores**: `number`

Number of Cores

**`Author`**

M.Karkowski

#### Inherited from

[IHost](../wiki/types.nope.IHost).[cores](../wiki/types.nope.IHost#cores)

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

#### Inherited from

[IHost](../wiki/types.nope.IHost).[cpu](../wiki/types.nope.IHost#cpu)

___

### dispatchers

 **dispatchers**: { `id`: `string` ; `pid`: `string` \| `number`  }[]

___

### instances

 **instances**: [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)[]

___

### name

 **name**: `string`

#### Inherited from

[IHost](../wiki/types.nope.IHost).[name](../wiki/types.nope.IHost#name)

___

### os

 **os**: `string`

#### Inherited from

[IHost](../wiki/types.nope.IHost).[os](../wiki/types.nope.IHost#os)

___

### ram

 **ram**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `free` | `number` |
| `total` | `number` |
| `usedPerc` | `number` |

#### Inherited from

[IHost](../wiki/types.nope.IHost).[ram](../wiki/types.nope.IHost#ram)

___

### services

 **services**: { `name`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }[]
