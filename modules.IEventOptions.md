# Interface: IEventOptions

[modules](../wiki/modules).IEventOptions

Descriptor of an Property.

**`Export`**

IEventOptions

## Table of contents

### Properties

- [isDynamic](../wiki/modules.IEventOptions#isdynamic)
- [mode](../wiki/modules.IEventOptions#mode)
- [schema](../wiki/modules.IEventOptions#schema)
- [topic](../wiki/modules.IEventOptions#topic)

## Properties

### isDynamic

• `Optional` **isDynamic**: `boolean`

Flag, to indicate, that the Item is dynamic.

**`Memberof`**

IEventOptions

#### Defined in

[lib/types/nope/nopeModule.interface.ts:276](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L276)

___

### mode

• **mode**: ``"subscribe"`` \| ``"publish"`` \| (``"subscribe"`` \| ``"publish"``)[]

Mode of the Property Connection.

#### Defined in

[lib/types/nope/nopeModule.interface.ts:250](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L250)

___

### schema

• **schema**: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor) \| { `getter`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor) ; `internal`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor) ; `setter`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }

Schema of the Property.

#### Defined in

[lib/types/nope/nopeModule.interface.ts:255](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L255)

___

### topic

• **topic**: `string` \| { `publish?`: `string` ; `subscribe?`: `string`  }

#### Defined in

[lib/types/nope/nopeModule.interface.ts:263](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L263)
