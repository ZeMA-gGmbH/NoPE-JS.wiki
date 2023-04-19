# Interface: IPubSubOptions

[types](../wiki/types).[nope](../wiki/types.nope).IPubSubOptions

Options to define the behavior of a [IPubSubSystem](../wiki/types.nope.IPubSubSystem)

The **Default** settings are.

```typescript
{
  mqttPatternBasedSubscriptions: true,
  forwardChildData: true,
  forwardParentData: true,
  matchTopicsWithoutWildcards: true,
}
```

## Table of contents

### Properties

- [forwardChildData](../wiki/types.nope.IPubSubOptions#forwardchilddata)
- [forwardParentData](../wiki/types.nope.IPubSubOptions#forwardparentdata)
- [matchTopicsWithoutWildcards](../wiki/types.nope.IPubSubOptions#matchtopicswithoutwildcards)
- [mqttPatternBasedSubscriptions](../wiki/types.nope.IPubSubOptions#mqttpatternbasedsubscriptions)

## Properties

### forwardChildData

• `Optional` **forwardChildData**: `boolean`

Flag to enable propagation of child data.
Defaults to true. This will forward data changes, if
a subscriber is listening to `'a/b'` and data on `'a/b/c'` is
changed. The subscriber will receive an object like { ... , c: ... }

If set to false, these changes arent forwarded.

**`Author`**

M.Karkowski

**`Memberof`**

TPubSubOptions

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:83](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L83)

___

### forwardParentData

• `Optional` **forwardParentData**: `boolean`

Flag to enable the propagation of parent
changed data. Defaults to true. This will forward data changes, if
a subscriber is listening to `'a/b/c'` and data on `'a/b'` is
changed. The subscriber will get the property `c` of the published object
on `'a/b'` (if it exists, otherwise it will receive null)

If set to false, these changes arent forwarded.

**`Author`**

M.Karkowski

**`Memberof`**

TPubSubOptions

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:98](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L98)

___

### matchTopicsWithoutWildcards

• `Optional` **matchTopicsWithoutWildcards**: `boolean`

If enabled, the topics match without wildcards. (must be enabled for
the defined behavior in `forwardChildData` and `forwardParentData`)

**`Author`**

M.Karkowski

**`Memberof`**

TPubSubOptions

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:108](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L108)

___

### mqttPatternBasedSubscriptions

• `Optional` **mqttPatternBasedSubscriptions**: `boolean`

If set to true, subscriptions with patterns will be handled
like on mqtt. Otherwise, we will distribute the content more
or lesss like on pattern less topic. ('#' and '+' in a topic
will cause an exception)

**`Author`**

M.Karkowski

**`Memberof`**

TPubSubOptions

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:69](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L69)
