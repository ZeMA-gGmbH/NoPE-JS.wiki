# Interface: IDispatcherConstructor

[dispatcher](../wiki/dispatcher).IDispatcherConstructor

## Constructors

### constructor

**new IDispatcherConstructor**(`options`, `_generateEmitter`, `_generateObservable`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`INopeDispatcherOptions`](../wiki/dispatcher#inopedispatcheroptions) |
| `_generateEmitter` | <T\>() => [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`T`, `T`, `T`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> |
| `_generateObservable` | <T\>() => [`INopeObservable`](../wiki/observables.INopeObservable)<`T`, `T`, `T`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> |
