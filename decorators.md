# Namespace: decorators

## Type Aliases

### IexportAsNopeServiceParameters

 **IexportAsNopeServiceParameters**: [`IServiceOptions`](../wiki/modules.IServiceOptions)

## Functions

### exportAsNopeService

**exportAsNopeService**<`T`\>(`func`, `options`): `T` & { `options`: [`IexportAsNopeServiceParameters`](../wiki/decorators#iexportasnopeserviceparameters)  }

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

___

### getCentralDecoratedContainer

**getCentralDecoratedContainer**(): `Object`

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

___

### nopeEmitter

**nopeEmitter**(`options`): (`target`: [`INopeModule`](../wiki/modules.INopeModule), `propertyKey`: `string`, `descriptor`: `PropertyDescriptor`) => `void`

Decorator, that will link the Parameter to Nope and make it available as
Event Emitter.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | [`IEventOptions`](../wiki/modules.IEventOptions) | The Options, describing the settings for linking. |

#### Returns

`fn`

(`target`, `propertyKey`, `descriptor`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `target` | [`INopeModule`](../wiki/modules.INopeModule) |
| `propertyKey` | `string` |
| `descriptor` | `PropertyDescriptor` |

##### Returns

`void`

___

### nopeMethod

**nopeMethod**(`options`): (`target`: [`INopeModule`](../wiki/modules.INopeModule), `methodName`: `string`, `descriptor`: `PropertyDescriptor`) => `void`

Decorator, used to export the Method as Service to Nope..

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | [`IServiceOptions`](../wiki/modules.IServiceOptions)<`any`\> | The options used for linking. |

#### Returns

`fn`

(`target`, `methodName`, `descriptor`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `target` | [`INopeModule`](../wiki/modules.INopeModule) |
| `methodName` | `string` |
| `descriptor` | `PropertyDescriptor` |

##### Returns

`void`

___

### nopeProperty

**nopeProperty**(`options`): (`target`: [`INopeModule`](../wiki/modules.INopeModule), `propertyKey`: `string`, `descriptor`: `PropertyDescriptor`) => `void`

Decorator, will link the Parameter to Nope and make it available. it available as
Nope-Property.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | [`IEventOptions`](../wiki/modules.IEventOptions) | The Options, describing the settings for linking. |

#### Returns

`fn`

(`target`, `propertyKey`, `descriptor`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `target` | [`INopeModule`](../wiki/modules.INopeModule) |
| `propertyKey` | `string` |
| `descriptor` | `PropertyDescriptor` |

##### Returns

`void`
