# Namespace: rpcManager

[dispatcher](../wiki/dispatcher).rpcManager

## Table of contents

### Classes

- [NopeRpcManager](../wiki/dispatcher.rpcManager.NopeRpcManager)

### Interfaces

- [INopeRpcManager](../wiki/dispatcher.rpcManager.INopeRpcManager)

### Type Aliases

- [ValidDefaultSelectors](../wiki/dispatcher.rpcManager#validdefaultselectors)
- [ValidSelectorFunction](../wiki/dispatcher.rpcManager#validselectorfunction)

### Variables

- [ValidDefaultSelectors](../wiki/dispatcher.rpcManager#validdefaultselectors-1)

### Functions

- [generateSelector](../wiki/dispatcher.rpcManager#generateselector)

## Type Aliases

### ValidDefaultSelectors

Ƭ **ValidDefaultSelectors**: ``"first"`` \| ``"master"`` \| ``"dispatcher"`` \| ``"host"`` \| ``"free-ram"`` \| ``"cpu-usage"``

#### Defined in

[lib/types/nope/nopeRpcManager.interface.ts:25](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeRpcManager.interface.ts#L25)

[lib/types/nope/nopeRpcManager.interface.ts:33](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeRpcManager.interface.ts#L33)

___

### ValidSelectorFunction

Ƭ **ValidSelectorFunction**: (`options`: { `rpcManager`: [`INopeRpcManager`](../wiki/dispatcher.rpcManager.INopeRpcManager) ; `serviceName`: `string`  }) => `Promise`<`string`\>

#### Type declaration

▸ (`options`): `Promise`<`string`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Object` |
| `options.rpcManager` | [`INopeRpcManager`](../wiki/dispatcher.rpcManager.INopeRpcManager) |
| `options.serviceName` | `string` |

##### Returns

`Promise`<`string`\>

#### Defined in

[lib/types/nope/nopeRpcManager.interface.ts:42](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeRpcManager.interface.ts#L42)

## Variables

### ValidDefaultSelectors

• **ValidDefaultSelectors**: `string`[]

#### Defined in

[lib/types/nope/nopeRpcManager.interface.ts:25](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeRpcManager.interface.ts#L25)

[lib/types/nope/nopeRpcManager.interface.ts:33](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeRpcManager.interface.ts#L33)

## Functions

### generateSelector

▸ **generateSelector**(`selector`, `core`): [`ValidSelectorFunction`](../wiki/dispatcher.rpcManager#validselectorfunction)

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

#### Defined in

[lib/dispatcher/RpcManager/selectors.ts:25](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/RpcManager/selectors.ts#L25)
