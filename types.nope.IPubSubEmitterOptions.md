# Interface: IPubSubEmitterOptions<AD\>

[types](../wiki/types).[nope](../wiki/types.nope).IPubSubEmitterOptions

Only used interanlly.

## Type parameters

| Name | Type |
| :------ | :------ |
| `AD` | extends [`ITopicSetContentOptions`](../wiki/types.nope.ITopicSetContentOptions) & { `pubSubUpdate?`: `boolean`  } = [`ITopicSetContentOptions`](../wiki/types.nope.ITopicSetContentOptions) |

## Properties

### callback

 `Optional` **callback**: [`IEventCallback`](../wiki/eventEmitter#ieventcallback)<`unknown`, `AD`\>

For internal use only. A Callback to call if there is an update.

___

### observer

 `Optional` **observer**: [`INopeObserver`](../wiki/eventEmitter.INopeObserver)

For internal use only.

___

### options

 **options**: [`IEventOptions`](../wiki/modules.IEventOptions)

The options for a event.

___

### pubTopic

 **pubTopic**: `string` \| ``false``

The Topic to publish the content to. If set to `false` no update will be emitted.

___

### subTopic

 **subTopic**: `string` \| ``false``

The Topic, to subscribe to. If set to `false` no update will be received via the system.
