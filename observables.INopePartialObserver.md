# Interface: INopePartialObserver<T, AD\>

[observables](../wiki/observables).INopePartialObserver

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `AD` | extends [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) = [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) |

## Properties

### complete

 `Optional` **complete**: () => `void`

#### Type declaration

(): `void`

##### Returns

`void`

___

### error

 `Optional` **error**: (`error`: `any`) => `void`

#### Type declaration

(`error`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `error` | `any` |

##### Returns

`void`

___

### next

 `Optional` **next**: [`IEventCallback`](../wiki/eventEmitter#ieventcallback)<`T`, `AD`\>
