# Interface: IDispatcherConstructor

[dispatcher](../wiki/dispatcher).IDispatcherConstructor

## Table of contents

### Constructors

- [constructor](../wiki/dispatcher.IDispatcherConstructor#constructor)

## Constructors

### constructor

• **new IDispatcherConstructor**(`options`, `_generateEmitter`, `_generateObservable`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`INopeDispatcherOptions`](../wiki/dispatcher#inopedispatcheroptions) |
| `_generateEmitter` | <T\>() => [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`T`, `T`, `T`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> |
| `_generateObservable` | <T\>() => [`INopeObservable`](../wiki/observables.INopeObservable)<`T`, `T`, `T`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> |

#### Defined in

[lib/types/nope/nopeDispatcher.interface.ts:94](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDispatcher.interface.ts#L94)
