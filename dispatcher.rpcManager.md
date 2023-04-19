# Namespace: rpcManager

[dispatcher](../wiki/dispatcher).rpcManager

## Classes

- [NopeRpcManager](../wiki/dispatcher.rpcManager.NopeRpcManager)

## Interfaces

- [INopeRpcManager](../wiki/dispatcher.rpcManager.INopeRpcManager)

## Type Aliases

### ValidDefaultSelectors

 **ValidDefaultSelectors**: ``"first"`` \| ``"master"`` \| ``"dispatcher"`` \| ``"host"`` \| ``"free-ram"`` \| ``"cpu-usage"``

___

### ValidSelectorFunction

 **ValidSelectorFunction**: (`options`: { `rpcManager`: [`INopeRpcManager`](../wiki/dispatcher.rpcManager.INopeRpcManager) ; `serviceName`: `string`  }) => `Promise`<`string`\>

#### Type declaration

(`options`): `Promise`<`string`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Object` |
| `options.rpcManager` | [`INopeRpcManager`](../wiki/dispatcher.rpcManager.INopeRpcManager) |
| `options.serviceName` | `string` |

##### Returns

`Promise`<`string`\>

## Variables

### ValidDefaultSelectors

 **ValidDefaultSelectors**: `string`[]

## Functions

### generateSelector

**generateSelector**(`selector`, `core`): [`ValidSelectorFunction`](../wiki/dispatcher.rpcManager#validselectorfunction)

A Helper Function, to generate the Basic selector Functions.

**`Author`**

M.Karkowski

**`Export`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `selector` | [`ValidDefaultSelectors`](../wiki/dispatcher.rpcManager#validdefaultselectors-1) |
| `core` | [`INopeCore`](../wiki/types.nope.INopeCore) |

#### Returns

[`ValidSelectorFunction`](../wiki/dispatcher.rpcManager#validselectorfunction)
