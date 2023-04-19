# Interface: ITabProps

[ui](../wiki/types.ui).[layout](../wiki/types.ui.layout).ITabProps

A Configuration to define a Tab-Group

**`Export`**

ITabProps

## Table of contents

### Properties

- [layoutId](../wiki/types.ui.layout.ITabProps#layoutid)
- [name](../wiki/types.ui.layout.ITabProps#name)
- [onConfigChanged](../wiki/types.ui.layout.ITabProps#onconfigchanged)
- [onMount](../wiki/types.ui.layout.ITabProps#onmount)
- [onNewTab](../wiki/types.ui.layout.ITabProps#onnewtab)
- [onNoTabSelected](../wiki/types.ui.layout.ITabProps#onnotabselected)
- [onTabDelete](../wiki/types.ui.layout.ITabProps#ontabdelete)
- [onTabEdit](../wiki/types.ui.layout.ITabProps#ontabedit)
- [onTabSelect](../wiki/types.ui.layout.ITabProps#ontabselect)
- [position](../wiki/types.ui.layout.ITabProps#position)
- [reorder](../wiki/types.ui.layout.ITabProps#reorder)
- [tabs](../wiki/types.ui.layout.ITabProps#tabs)

## Properties

### layoutId

• **layoutId**: `string`

The id of the W2UI-Layout, where the tab-group is getting rendered

**`Memberof`**

ITabProps

#### Defined in

[lib/types/ui/layout.interface.ts:456](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L456)

___

### name

• **name**: `string`

#### Defined in

[lib/types/ui/layout.interface.ts:449](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L449)

___

### onConfigChanged

• `Optional` **onConfigChanged**: (`config`: [`ITabProps`](../wiki/types.ui.layout.ITabProps)) => `void`

#### Type declaration

▸ (`config`): `void`

Callback, which is called if the Configuration has been changed. This is the case, if a
tab as been `added`, `selected` or `removed`

**`Memberof`**

ITabProps

##### Parameters

| Name | Type |
| :------ | :------ |
| `config` | [`ITabProps`](../wiki/types.ui.layout.ITabProps) |

##### Returns

`void`

#### Defined in

[lib/types/ui/layout.interface.ts:411](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L411)

___

### onMount

• `Optional` **onMount**: (`item`: [`ITabProps`](../wiki/types.ui.layout.ITabProps)) => `void`

#### Type declaration

▸ (`item`): `void`

Callback, which will be call during rendering the tab group for the first time.

**`Memberof`**

ITabProps

##### Parameters

| Name | Type |
| :------ | :------ |
| `item` | [`ITabProps`](../wiki/types.ui.layout.ITabProps) |

##### Returns

`void`

#### Defined in

[lib/types/ui/layout.interface.ts:362](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L362)

___

### onNewTab

• `Optional` **onNewTab**: () => `Promise`<``false`` \| [`ITab`](../wiki/types.ui.layout.ITab)\>

#### Type declaration

▸ (): `Promise`<``false`` \| [`ITab`](../wiki/types.ui.layout.ITab)\>

Callback, which will be called if a new tab is created. If creating is permitted,
the promise must resolve `false`, otherwise a tab-defintion (see [ITab](../wiki/types.ui.layout.ITab)) must
be resolved.

**`Memberof`**

ITabProps

##### Returns

`Promise`<``false`` \| [`ITab`](../wiki/types.ui.layout.ITab)\>

#### Defined in

[lib/types/ui/layout.interface.ts:371](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L371)

___

### onNoTabSelected

• `Optional` **onNoTabSelected**: () => `Promise`<`void`\>

#### Type declaration

▸ (): `Promise`<`void`\>

A callback, which will be called, if all tabs has been closed.

**`Memberof`**

ITabProps

##### Returns

`Promise`<`void`\>

#### Defined in

[lib/types/ui/layout.interface.ts:403](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L403)

___

### onTabDelete

• `Optional` **onTabDelete**: (`tabId`: [`ITab`](../wiki/types.ui.layout.ITab), `forced?`: `boolean`) => `Promise`<`boolean`\>

#### Type declaration

▸ (`tabId`, `forced?`): `Promise`<`boolean`\>

Callback, which is call if the user wants to change the tab. The callback must resolve
a `boolean`, where as `true` allows the deleting the tab, `false` permits deleting the
tab.

**`Memberof`**

ITabProps

##### Parameters

| Name | Type |
| :------ | :------ |
| `tabId` | [`ITab`](../wiki/types.ui.layout.ITab) |
| `forced?` | `boolean` |

##### Returns

`Promise`<`boolean`\>

#### Defined in

[lib/types/ui/layout.interface.ts:396](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L396)

___

### onTabEdit

• `Optional` **onTabEdit**: (`tab`: [`ITab`](../wiki/types.ui.layout.ITab)) => `Promise`<[`ITab`](../wiki/types.ui.layout.ITab)\>

#### Type declaration

▸ (`tab`): `Promise`<[`ITab`](../wiki/types.ui.layout.ITab)\>

Callback, which is called, if the Tab receivs a `double-click`. The function can adapt
the Tab configuration (for example its label) which must be returned by this label.

**`Memberof`**

ITabProps

##### Parameters

| Name | Type |
| :------ | :------ |
| `tab` | [`ITab`](../wiki/types.ui.layout.ITab) |

##### Returns

`Promise`<[`ITab`](../wiki/types.ui.layout.ITab)\>

#### Defined in

[lib/types/ui/layout.interface.ts:387](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L387)

___

### onTabSelect

• `Optional` **onTabSelect**: (`oldTabId`: [`ITab`](../wiki/types.ui.layout.ITab), `newTabId`: [`ITab`](../wiki/types.ui.layout.ITab)) => `Promise`<`boolean`\>

#### Type declaration

▸ (`oldTabId`, `newTabId`): `Promise`<`boolean`\>

Callback, which is call if the user wants to change the tab. The callback must resolve
a `boolean`, where as `true` allows the tab-change, `false` permits the change.

**`Memberof`**

ITabProps

##### Parameters

| Name | Type |
| :------ | :------ |
| `oldTabId` | [`ITab`](../wiki/types.ui.layout.ITab) |
| `newTabId` | [`ITab`](../wiki/types.ui.layout.ITab) |

##### Returns

`Promise`<`boolean`\>

#### Defined in

[lib/types/ui/layout.interface.ts:379](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L379)

___

### position

• **position**: [`ValidPanels`](../wiki/types.ui.layout#validpanels-1)

The position on the W2UI-Layout, where the tab-group is getting rendered

**`Memberof`**

ITabProps

#### Defined in

[lib/types/ui/layout.interface.ts:463](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L463)

___

### reorder

• `Optional` **reorder**: `boolean`

Flag to allow / disable reordering of the tabs.

**`Memberof`**

ITabProps

#### Defined in

[lib/types/ui/layout.interface.ts:418](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L418)

___

### tabs

• **tabs**: `Object`

Object, containing the inital tabs.

**`Memberof`**

ITabProps

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `active` | `string` | Flag of the active tab. |
| `allowNewTabs?` | `boolean` | Flag, which will ensure that there exits a tab with the label `+`. If clicked, a new tab will be inserted. This results in the calling the [onNewTab](../wiki/types.ui.layout.ITabProps#onnewtab) callback. |
| `items` | [`ITab`](../wiki/types.ui.layout.ITab)[] | List of the available tabs. |

#### Defined in

[lib/types/ui/layout.interface.ts:425](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L425)
