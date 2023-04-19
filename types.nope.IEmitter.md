# Interface: IEmitter

[types](../wiki/types).[nope](../wiki/types.nope).IEmitter

Default Emitter, which will be used

**`Export`**

IEmitter

## Properties

### getMaxListeners

 `Optional` **getMaxListeners**: () => `number`

#### Type declaration

(): `number`

Sometimes the max amount of emitters is limited. This
function returns this amount

##### Returns

`number`

___

### setMaxListeners

 `Optional` **setMaxListeners**: (`n`: `number`) => `void`

#### Type declaration

(`n`): `void`

Sometimes the max amount of emitters is limited. This
function uüdates this amount.

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `n` | `number` | The amount to use. |

##### Returns

`void`

## Methods

### emit

**emit**(`event`, `...args`): `boolean`

Function to emit an event

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `event` | `string` \| `symbol` | the name of the event |
| `...args` | `any`[] | The content to emit |

#### Returns

`boolean`

___

### off

**off**(`event`, `listener`): [`IEmitter`](../wiki/types.nope.IEmitter)

Method to unsubscribe to events

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `event` | `string` \| `symbol` | the event name |
| `listener` | (...`args`: `any`[]) => `void` | the callback |

#### Returns

[`IEmitter`](../wiki/types.nope.IEmitter)

___

### on

**on**(`event`, `listener`): [`IEmitter`](../wiki/types.nope.IEmitter)

Method to subscribe to events

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `event` | `string` \| `symbol` | the event name |
| `listener` | (...`args`: `any`[]) => `void` | the callback |

#### Returns

[`IEmitter`](../wiki/types.nope.IEmitter)
