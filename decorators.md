# Namespace: decorators

## Table of contents

### Type Aliases

- [IexportAsNopeServiceParameters](../wiki/decorators#iexportasnopeserviceparameters)

### Functions

- [exportAsNopeService](../wiki/decorators#exportasnopeservice)
- [getCentralDecoratedContainer](../wiki/decorators#getcentraldecoratedcontainer)
- [nopeEmitter](../wiki/decorators#nopeemitter)
- [nopeMethod](../wiki/decorators#nopemethod)
- [nopeProperty](../wiki/decorators#nopeproperty)

## Type Aliases

### IexportAsNopeServiceParameters

Ƭ **IexportAsNopeServiceParameters**: [`IServiceOptions`](../wiki/modules.IServiceOptions)

#### Defined in

[lib/decorators/container.ts:10](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/decorators/container.ts#L10)

## Functions

### exportAsNopeService

▸ **exportAsNopeService**<`T`\>(`func`, `options`): `T` & { `options`: [`IexportAsNopeServiceParameters`](../wiki/decorators#iexportasnopeserviceparameters)  }

Decorator, that will export the Function to a Dispatcher

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | `T` | The Function |
| `options` | [`IexportAsNopeServiceParameters`](../wiki/decorators#iexportasnopeserviceparameters) | The Options. |

#### Returns

`T` & { `options`: [`IexportAsNopeServiceParameters`](../wiki/decorators#iexportasnopeserviceparameters)  }

#### Defined in

[lib/decorators/functionDecorators.ts:26](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/decorators/functionDecorators.ts#L26)

___

### getCentralDecoratedContainer

▸ **getCentralDecoratedContainer**(): `Object`

Return the central loger. This logger is a singleton (see [getSingleton](../wiki/helpers.singletons#getsingleton))

**`Author`**

M.Karkowski

**`Export`**

#### Returns

`Object`

A Returns the Logger NopeLogger

| Name | Type |
| :------ | :------ |
| `classes` | `Map`<`string`, [`INopeModule`](../wiki/modules.INopeModule)\> |
| `services` | `Map`<`string`, { `callback`: (...`args`: `any`) => `Promise`<`any`\> ; `options`: [`IexportAsNopeServiceParameters`](../wiki/decorators#iexportasnopeserviceparameters) ; `uri`: `string`  }\> |

#### Defined in

[lib/decorators/container.ts:19](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/decorators/container.ts#L19)

___

### nopeEmitter

▸ **nopeEmitter**(`options`): (`target`: [`INopeModule`](../wiki/modules.INopeModule), `propertyKey`: `string`, `descriptor`: `PropertyDescriptor`) => `void`

Decorator, that will link the Parameter to Nope and make it available as
Event Emitter.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | [`IEventOptions`](../wiki/modules.IEventOptions) | The Options, describing the settings for linking. |

#### Returns

`fn`

▸ (`target`, `propertyKey`, `descriptor`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `target` | [`INopeModule`](../wiki/modules.INopeModule) |
| `propertyKey` | `string` |
| `descriptor` | `PropertyDescriptor` |

##### Returns

`void`

#### Defined in

[lib/decorators/moduleDecorators.ts:72](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/decorators/moduleDecorators.ts#L72)

___

### nopeMethod

▸ **nopeMethod**(`options`): (`target`: [`INopeModule`](../wiki/modules.INopeModule), `methodName`: `string`, `descriptor`: `PropertyDescriptor`) => `void`

Decorator, used to export the Method as Service to Nope..

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\> | The options used for linking. |

#### Returns

`fn`

▸ (`target`, `methodName`, `descriptor`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `target` | [`INopeModule`](../wiki/modules.INopeModule) |
| `methodName` | `string` |
| `descriptor` | `PropertyDescriptor` |

##### Returns

`void`

#### Defined in

[lib/decorators/moduleDecorators.ts:20](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/decorators/moduleDecorators.ts#L20)

___

### nopeProperty

▸ **nopeProperty**(`options`): (`target`: [`INopeModule`](../wiki/modules.INopeModule), `propertyKey`: `string`, `descriptor`: `PropertyDescriptor`) => `void`

Decorator, will link the Parameter to Nope and make it available. it available as
Nope-Property.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | [`IEventOptions`](../wiki/modules.IEventOptions) | The Options, describing the settings for linking. |

#### Returns

`fn`

▸ (`target`, `propertyKey`, `descriptor`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `target` | [`INopeModule`](../wiki/modules.INopeModule) |
| `propertyKey` | `string` |
| `descriptor` | `PropertyDescriptor` |

##### Returns

`void`

#### Defined in

[lib/decorators/moduleDecorators.ts:49](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/decorators/moduleDecorators.ts#L49)
