# Namespace: cli

[helpers](../wiki/helpers).cli

## Table of contents

### Interfaces

- [IChoice](../wiki/helpers.cli.IChoice)
- [ICliMenu](../wiki/helpers.cli.ICliMenu)

### Type Aliases

- [TMenuDefinition](../wiki/helpers.cli#tmenudefinition)

### Functions

- [createInteractiveMenu](../wiki/helpers.cli#createinteractivemenu)

## Type Aliases

### TMenuDefinition

Ƭ **TMenuDefinition**: ([`IChoice`](../wiki/helpers.cli.IChoice) \| [`ICliMenu`](../wiki/helpers.cli.ICliMenu))[]

#### Defined in

[lib/helpers/cli.ts:26](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/cli.ts#L26)

## Functions

### createInteractiveMenu

▸ **createInteractiveMenu**(`menu`, `options?`): `Promise`<`void`\>

Helper to create an interactive menu using Inquirer.
Therefore definition of the menu is required. Once,
a choice is selected -> the provided callback is called.

Normally, in the menu, a 'back' item is added to go back
to the upper menu. Additionally the user gets an 'exit'
option to leave the app.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `menu` | [`TMenuDefinition`](../wiki/helpers.cli#tmenudefinition) | The menu which should be rendered |
| `options` | `Object` | Options to control the behavior of the exit-entry etc. |
| `options.addExit?` | `boolean` | - |
| `options.exitCallback?` | () => `Promise`<`void`\> | - |

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/helpers/cli.ts:40](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/cli.ts#L40)
