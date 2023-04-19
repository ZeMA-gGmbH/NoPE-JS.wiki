# Namespace: eventEmitter

## Table of contents

### Classes

- [InjectableNopeEventEmitter](../wiki/eventEmitter.InjectableNopeEventEmitter)
- [NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter)

### Interfaces

- [IEventAdditionalData](../wiki/eventEmitter.IEventAdditionalData)
- [INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter)
- [INopeObserver](../wiki/eventEmitter.INopeObserver)
- [INopeSubscriptionOptions](../wiki/eventEmitter.INopeSubscriptionOptions)
- [INopeWaitForEventOptions](../wiki/eventEmitter.INopeWaitForEventOptions)

### Type Aliases

- [IEventCallback](../wiki/eventEmitter#ieventcallback)
- [IWaitForCallback](../wiki/eventEmitter#iwaitforcallback)

## Type Aliases

### IEventCallback

Ƭ **IEventCallback**<`T`, `AD`\>: (`content`: `T` \| ``null``, `options`: `Partial`<`AD`\>) => `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `unknown` |
| `AD` | extends [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) = [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) |

#### Type declaration

▸ (`content`, `options`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `content` | `T` \| ``null`` |
| `options` | `Partial`<`AD`\> |

##### Returns

`void`

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:95](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L95)

___

### IWaitForCallback

Ƭ **IWaitForCallback**<`T`, `AD`\>: (`content`: `T` \| ``null``, `options`: `Partial`<`AD`\>) => `boolean` \| `Promise`<`boolean`\>

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | `unknown` | The Type, the callback receives. This type depends of the |
| `AD` | extends [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) = [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) | The Additional Data that is reicved. (see [IEventAdditionalData](../wiki/eventEmitter.IEventAdditionalData)) |

#### Type declaration

▸ (`content`, `options`): `boolean` \| `Promise`<`boolean`\>

The Definition of a callback which can be used in the `waitFor` (see [waitFor](../wiki/eventEmitter.INopeEventEmitter#waitfor)) method of 
an [INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter) or an nope.types.INopeObservable

**`Export`**

##### Parameters

| Name | Type |
| :------ | :------ |
| `content` | `T` \| ``null`` |
| `options` | `Partial`<`AD`\> |

##### Returns

`boolean` \| `Promise`<`boolean`\>

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:19](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L19)
