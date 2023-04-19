# Interface: IClassDescriptor<T\>

[types](../wiki/types).[nope](../wiki/types.nope).IClassDescriptor

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`INopeModule`](../wiki/modules.INopeModule) = [`INopeModule`](../wiki/modules.INopeModule) |

## Table of contents

### Properties

- [factorySelector](../wiki/types.nope.IClassDescriptor#factoryselector)
- [name](../wiki/types.nope.IClassDescriptor#name)
- [options](../wiki/types.nope.IClassDescriptor#options)
- [selector](../wiki/types.nope.IClassDescriptor#selector)
- [type](../wiki/types.nope.IClassDescriptor#type)

## Properties

### factorySelector

• `Optional` **factorySelector**: `string` \| `symbol` \| (`string` \| `symbol`)[]

Selector for a the Factory.

**`Memberof`**

Y

#### Defined in

[lib/types/nope/nopePackage.interface.ts:23](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackage.interface.ts#L23)

___

### name

• **name**: `string`

Name of the Element.

**`Memberof`**

IDescriptor

#### Defined in

[lib/types/nope/nopePackage.interface.ts:58](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackage.interface.ts#L58)

___

### options

• `Optional` **options**: `Object`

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

#### Defined in

[lib/types/nope/nopePackage.interface.ts:42](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackage.interface.ts#L42)

___

### selector

• `Optional` **selector**: `string` \| `symbol` \| (`string` \| `symbol`)[]

Identifier for a Single Element

**`Memberof`**

Y

#### Defined in

[lib/types/nope/nopePackage.interface.ts:15](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackage.interface.ts#L15)

___

### type

• `Optional` **type**: `any`

Contains the Type of Constant or something similar

**`Memberof`**

Y

#### Defined in

[lib/types/nope/nopePackage.interface.ts:31](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackage.interface.ts#L31)
