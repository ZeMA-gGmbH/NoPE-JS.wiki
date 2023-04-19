# Interface: ITabProps

[ui](../wiki/types.ui).[layout](../wiki/types.ui.layout).ITabProps

A Configuration to define a Tab-Group

**`Export`**

ITabProps

## Properties

### layoutId

 **layoutId**: `string`

The id of the W2UI-Layout, where the tab-group is getting rendered

**`Memberof`**

ITabProps

___

### name

 **name**: `string`

___

### onConfigChanged

 `Optional` **onConfigChanged**: (`config`: [`ITabProps`](../wiki/types.ui.layout.ITabProps)) => `void`

#### Type declaration

(`config`): `void`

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

___

### onMount

 `Optional` **onMount**: (`item`: [`ITabProps`](../wiki/types.ui.layout.ITabProps)) => `void`

#### Type declaration

(`item`): `void`

Callback, which will be call during rendering the tab group for the first time.

**`Memberof`**

ITabProps

##### Parameters

| Name | Type |
| :------ | :------ |
| `item` | [`ITabProps`](../wiki/types.ui.layout.ITabProps) |

##### Returns

`void`

___

### onNewTab

 `Optional` **onNewTab**: () => `Promise`<``false`` \| [`ITab`](../wiki/types.ui.layout.ITab)\>

#### Type declaration

(): `Promise`<``false`` \| [`ITab`](../wiki/types.ui.layout.ITab)\>

Callback, which will be called if a new tab is created. If creating is permitted,
the promise must resolve `false`, otherwise a tab-defintion (see [ITab](../wiki/types.ui.layout.ITab)) must
be resolved.

**`Memberof`**

ITabProps

##### Returns

`Promise`<``false`` \| [`ITab`](../wiki/types.ui.layout.ITab)\>

___

### onNoTabSelected

 `Optional` **onNoTabSelected**: () => `Promise`<`void`\>

#### Type declaration

(): `Promise`<`void`\>

A callback, which will be called, if all tabs has been closed.

**`Memberof`**

ITabProps

##### Returns

`Promise`<`void`\>

___

### onTabDelete

 `Optional` **onTabDelete**: (`tabId`: [`ITab`](../wiki/types.ui.layout.ITab), `forced?`: `boolean`) => `Promise`<`boolean`\>

#### Type declaration

(`tabId`, `forced?`): `Promise`<`boolean`\>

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

___

### onTabEdit

 `Optional` **onTabEdit**: (`tab`: [`ITab`](../wiki/types.ui.layout.ITab)) => `Promise`<[`ITab`](../wiki/types.ui.layout.ITab)\>

#### Type declaration

(`tab`): `Promise`<[`ITab`](../wiki/types.ui.layout.ITab)\>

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

___

### onTabSelect

 `Optional` **onTabSelect**: (`oldTabId`: [`ITab`](../wiki/types.ui.layout.ITab), `newTabId`: [`ITab`](../wiki/types.ui.layout.ITab)) => `Promise`<`boolean`\>

#### Type declaration

(`oldTabId`, `newTabId`): `Promise`<`boolean`\>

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

___

### position

 **position**: [`ValidPanels`](../wiki/types.ui.layout#validpanels-1)

The position on the W2UI-Layout, where the tab-group is getting rendered

**`Memberof`**

ITabProps

___

### reorder

 `Optional` **reorder**: `boolean`

Flag to allow / disable reordering of the tabs.

**`Memberof`**

ITabProps

___

### tabs

 **tabs**: `Object`

Object, containing the inital tabs.

**`Memberof`**

ITabProps

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `active` | `string` | Flag of the active tab. |
| `allowNewTabs?` | `boolean` | Flag, which will ensure that there exits a tab with the label `+`. If clicked, a new tab will be inserted. This results in the calling the [onNewTab](../wiki/types.ui.layout.ITabProps#onnewtab) callback. |
| `items` | [`ITab`](../wiki/types.ui.layout.ITab)[] | List of the available tabs. |
