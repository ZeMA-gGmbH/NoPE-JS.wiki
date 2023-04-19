# Interface: INopePartialObserver<T, AD\>

[observables](../wiki/observables).INopePartialObserver

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `AD` | extends [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) = [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) |

## Table of contents

### Properties

- [complete](../wiki/observables.INopePartialObserver#complete)
- [error](../wiki/observables.INopePartialObserver#error)
- [next](../wiki/observables.INopePartialObserver#next)

## Properties

### complete

• `Optional` **complete**: () => `void`

#### Type declaration

▸ (): `void`

##### Returns

`void`

#### Defined in

[lib/types/nope/nopeObservable.interface.ts:39](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeObservable.interface.ts#L39)

___

### error

• `Optional` **error**: (`error`: `any`) => `void`

#### Type declaration

▸ (`error`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `error` | `any` |

##### Returns

`void`

#### Defined in

[lib/types/nope/nopeObservable.interface.ts:38](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeObservable.interface.ts#L38)

___

### next

• `Optional` **next**: [`IEventCallback`](../wiki/eventEmitter#ieventcallback)<`T`, `AD`\>

#### Defined in

[lib/types/nope/nopeObservable.interface.ts:37](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeObservable.interface.ts#L37)
