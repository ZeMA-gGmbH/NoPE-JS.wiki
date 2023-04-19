# Namespace: observables

**`Author`**

Martin Karkowski

**`Email`**

m.karkowski@zema.de
This module contains a default implementation for a [INopeObservable](../wiki/observables.INopeObservable).

Please checkout the [INopeObservable](../wiki/observables.INopeObservable) for an example.

## Table of contents

### Classes

- [InjectableNopeObservable](../wiki/observables.InjectableNopeObservable)
- [NopeObservable](../wiki/observables.NopeObservable)

### Interfaces

- [INopeObservable](../wiki/observables.INopeObservable)
- [INopePartialObserver](../wiki/observables.INopePartialObserver)
- [INopeWaitForObservableChangeOptions](../wiki/observables.INopeWaitForObservableChangeOptions)

### Type Aliases

- [IObservableType](../wiki/observables#iobservabletype)
- [IPartialObserver](../wiki/observables#ipartialobserver)
- [IPipe](../wiki/observables#ipipe)

## Type Aliases

### IObservableType

Ƭ **IObservableType**<`T`, `AD`\>: `Partial`<`AD`\> & { `value`: `T`  }

The IObservable data contains additional value.
This is the data, which will be utilized by the 
underlying RXJS implementation.

**`Export`**

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | `T` | The datatype of the [INopeObservable](../wiki/observables.INopeObservable) |
| `AD` | extends [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) = [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) | The additional data of which is utilized by the RXJS Implementation. |

#### Defined in

[lib/types/nope/nopeObservable.interface.ts:65](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeObservable.interface.ts#L65)

___

### IPartialObserver

Ƭ **IPartialObserver**<`T`\>: `NextObserver`<`T`\> \| `ErrorObserver`<`T`\> \| `CompletionObserver`<`T`\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Defined in

[lib/types/nope/nopeObservable.interface.ts:42](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeObservable.interface.ts#L42)

___

### IPipe

Ƭ **IPipe**<`T`, `K`\>: (`scope`: { `[index: string]`: `any`;  }, `observable`: `Observable`<`T`\>) => `Observable`<`K`\>

#### Type parameters

| Name |
| :------ |
| `T` |
| `K` |

#### Type declaration

▸ (`scope`, `observable`): `Observable`<`K`\>

Helper to interact with the underlying RXJS implementation.

##### Parameters

| Name | Type |
| :------ | :------ |
| `scope` | `Object` |
| `observable` | `Observable`<`T`\> |

##### Returns

`Observable`<`K`\>

#### Defined in

[lib/types/nope/nopeObservable.interface.ts:50](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeObservable.interface.ts#L50)
