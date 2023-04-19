# Interface: IClassDescriptor<T\>

[types](../wiki/types).[nope](../wiki/types.nope).IClassDescriptor

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`INopeModule`](../wiki/modules.INopeModule) = [`INopeModule`](../wiki/modules.INopeModule) |

## Properties

### factorySelector

 `Optional` **factorySelector**: `string` \| `symbol` \| (`string` \| `symbol`)[]

Selector for a the Factory.

**`Memberof`**

Y

___

### name

 **name**: `string`

Name of the Element.

**`Memberof`**

IDescriptor

___

### options

 `Optional` **options**: `Object`

Additional Options

**`Memberof`**

Y

#### Type declaration

| Name | Type |
| :------ | :------ |
| `addition?` | { `args`: `any`[] ; `name`: ``"whenTargetTagged"`` \| ``"whenTargetNamed"`` \| ``"onActivation"``  } |
| `addition.args` | `any`[] |
| `addition.name` | ``"whenTargetTagged"`` \| ``"whenTargetNamed"`` \| ``"onActivation"`` |
| `factoryCallback?` | (`context`: `Context`) => (...`args`: `any`[]) => `T` |
| `scope?` | ``"inRequestScope"`` \| ``"inSingletonScope"`` \| ``"inTransientScope"`` |
| `toConstant?` | `boolean` |

___

### selector

 `Optional` **selector**: `string` \| `symbol` \| (`string` \| `symbol`)[]

Identifier for a Single Element

**`Memberof`**

Y

___

### type

 `Optional` **type**: `any`

Contains the Type of Constant or something similar

**`Memberof`**

Y
