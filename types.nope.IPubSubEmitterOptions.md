# Interface: IPubSubEmitterOptions<AD\>

[types](../wiki/types).[nope](../wiki/types.nope).IPubSubEmitterOptions

Only used interanlly.

## Type parameters

| Name | Type |
| :------ | :------ |
| `AD` | extends [`ITopicSetContentOptions`](../wiki/types.nope.ITopicSetContentOptions) & { `pubSubUpdate?`: `boolean`  } = [`ITopicSetContentOptions`](../wiki/types.nope.ITopicSetContentOptions) |

## Table of contents

### Properties

- [callback](../wiki/types.nope.IPubSubEmitterOptions#callback)
- [observer](../wiki/types.nope.IPubSubEmitterOptions#observer)
- [options](../wiki/types.nope.IPubSubEmitterOptions#options)
- [pubTopic](../wiki/types.nope.IPubSubEmitterOptions#pubtopic)
- [subTopic](../wiki/types.nope.IPubSubEmitterOptions#subtopic)

## Properties

### callback

• `Optional` **callback**: [`IEventCallback`](../wiki/eventEmitter#ieventcallback)<`unknown`, `AD`\>

For internal use only. A Callback to call if there is an update.

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:142](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L142)

___

### observer

• `Optional` **observer**: [`INopeObserver`](../wiki/eventEmitter.INopeObserver)

For internal use only.

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:146](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L146)

___

### options

• **options**: [`IEventOptions`](../wiki/modules.IEventOptions)

The options for a event.

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:130](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L130)

___

### pubTopic

• **pubTopic**: `string` \| ``false``

The Topic to publish the content to. If set to `false` no update will be emitted.

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:138](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L138)

___

### subTopic

• **subTopic**: `string` \| ``false``

The Topic, to subscribe to. If set to `false` no update will be received via the system.

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:134](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L134)
