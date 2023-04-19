# Interface: IEventOptions

[modules](../wiki/modules).IEventOptions

Descriptor of an Property.

**`Export`**

IEventOptions

## Properties

### isDynamic

 `Optional` **isDynamic**: `boolean`

Flag, to indicate, that the Item is dynamic.

**`Memberof`**

IEventOptions

___

### mode

 **mode**: ``"subscribe"`` \| ``"publish"`` \| (``"subscribe"`` \| ``"publish"``)[]

Mode of the Property Connection.

___

### schema

 **schema**: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor) \| { `getter`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor) ; `internal`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor) ; `setter`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)  }

Schema of the Property.

___

### topic

 **topic**: `string` \| { `publish?`: `string` ; `subscribe?`: `string`  }
