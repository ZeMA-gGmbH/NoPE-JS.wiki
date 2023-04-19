# Namespace: plugins

## Table of contents

### Variables

- [availablePlugins](../wiki/plugins#availableplugins)

### Functions

- [allPlugins](../wiki/plugins#allplugins)
- [installPlugins](../wiki/plugins#installplugins)
- [plugin](../wiki/plugins#plugin)

## Variables

### availablePlugins

• `Const` **availablePlugins**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `ackMessages` | `Plugin` |
| `hello` | `Plugin` |
| `rpcWithCallbacks` | `Plugin` |

#### Defined in

[lib/plugins/index.ts:8](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/plugins/index.ts#L8)

## Functions

### allPlugins

▸ **allPlugins**(): `string`[]

Helper to list all Plugins

#### Returns

`string`[]

List of recognized Plugins

#### Defined in

[lib/plugins/plugin.ts:370](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/plugins/plugin.ts#L370)

___

### installPlugins

▸ **installPlugins**(`lib`, `plugins`, `log?`): `void`

Helper function to install Plugins.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `lib` | `string` \| `NodeModule` | `undefined` | The Library to modify. |
| `plugins` | `string` \| `Plugin` \| (`string` \| `Plugin`)[] | `undefined` | The Plugins install. This can be the registered names, pathes in the library or the plugin itself. |
| `log` | `boolean` | `true` | Flag to control the log information. |

#### Returns

`void`

#### Defined in

[lib/plugins/plugin.ts:292](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/plugins/plugin.ts#L292)

___

### plugin

▸ **plugin**(`base`, `extend`, `name?`): `Plugin`

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `base` | `string` \| `string`[] | `undefined` |
| `extend` | `ExtendFunction` | `undefined` |
| `name` | `string` | `""` |

#### Returns

`Plugin`

#### Defined in

[lib/plugins/plugin.ts:230](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/plugins/plugin.ts#L230)
