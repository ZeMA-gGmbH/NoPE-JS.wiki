# Interface: IEmitter

[types](../wiki/types).[nope](../wiki/types.nope).IEmitter

Default Emitter, which will be used

**`Export`**

IEmitter

## Table of contents

### Properties

- [getMaxListeners](../wiki/types.nope.IEmitter#getmaxlisteners)
- [setMaxListeners](../wiki/types.nope.IEmitter#setmaxlisteners)

### Methods

- [emit](../wiki/types.nope.IEmitter#emit)
- [off](../wiki/types.nope.IEmitter#off)
- [on](../wiki/types.nope.IEmitter#on)

## Properties

### getMaxListeners

• `Optional` **getMaxListeners**: () => `number`

#### Type declaration

▸ (): `number`

Sometimes the max amount of emitters is limited. This
function returns this amount

##### Returns

`number`

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:44](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L44)

___

### setMaxListeners

• `Optional` **setMaxListeners**: (`n`: `number`) => `void`

#### Type declaration

▸ (`n`): `void`

Sometimes the max amount of emitters is limited. This
function uüdates this amount.

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `n` | `number` | The amount to use. |

##### Returns

`void`

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:51](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L51)

## Methods

### emit

▸ **emit**(`event`, `...args`): `boolean`

Function to emit an event

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `event` | `string` \| `symbol` | the name of the event |
| `...args` | `any`[] | The content to emit |

#### Returns

`boolean`

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:38](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L38)

___

### off

▸ **off**(`event`, `listener`): [`IEmitter`](../wiki/types.nope.IEmitter)

Method to unsubscribe to events

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `event` | `string` \| `symbol` | the event name |
| `listener` | (...`args`: `any`[]) => `void` | the callback |

#### Returns

[`IEmitter`](../wiki/types.nope.IEmitter)

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:32](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L32)

___

### on

▸ **on**(`event`, `listener`): [`IEmitter`](../wiki/types.nope.IEmitter)

Method to subscribe to events

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `event` | `string` \| `symbol` | the event name |
| `listener` | (...`args`: `any`[]) => `void` | the callback |

#### Returns

[`IEmitter`](../wiki/types.nope.IEmitter)

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:26](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L26)
