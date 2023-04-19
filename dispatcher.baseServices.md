# Namespace: baseServices

[dispatcher](../wiki/dispatcher).baseServices

## Table of contents

### Variables

- [SERVICES\_NAME](../wiki/dispatcher.baseServices#services_name)

### Functions

- [addAllBaseServices](../wiki/dispatcher.baseServices#addallbaseservices)
- [enablingSyncingData](../wiki/dispatcher.baseServices#enablingsyncingdata)
- [generateDefineMaster](../wiki/dispatcher.baseServices#generatedefinemaster)
- [generatePingServices](../wiki/dispatcher.baseServices#generatepingservices)
- [generateSyncServices](../wiki/dispatcher.baseServices#generatesyncservices)
- [waitForDispatcher](../wiki/dispatcher.baseServices#waitfordispatcher)

## Variables

### SERVICES\_NAME

• `Const` **SERVICES\_NAME**: `Object`

Helper to define simpler names for the Services

#### Type declaration

| Name | Type |
| :------ | :------ |
| `defineMaster` | (`dispatcher`: [`INopeDispatcher`](../wiki/dispatcher.INopeDispatcher)) => `Promise`<{ `setMaster`: () => `Promise`<`void`\>  }\> |
| `pingService` | (`dispatcher`: [`INopeDispatcher`](../wiki/dispatcher.INopeDispatcher)) => `Promise`<{ `determinePing`: (`target`: `string`) => `Promise`<{ `dispatcherId`: `string` ; `isMaster`: `boolean` ; `ping`: `number` ; `requestId`: `string` ; `timestamp`: `number`  }\> ; `pingAll`: () => `Promise`<{ `avg`: `number` ; `max`: { `index`: `number` ; `max`: `number`  } ; `min`: { `index`: `number` ; `min`: `number`  } ; `pings`: { `dispatcherId`: `string` ; `isMaster`: `boolean` ; `ping`: `number` ; `requestId`: `string` ; `timestamp`: `number`  }[]  }\>  }\> |
| `syncingDataService` | (`dispatcher`: [`INopeDispatcher`](../wiki/dispatcher.INopeDispatcher)) => `Promise`<{}\> |
| `timeSyncingService` | (`dispatcher`: [`INopeDispatcher`](../wiki/dispatcher.INopeDispatcher)) => `Promise`<{ `manualSyncTime`: () => `Promise`<`void`\>  }\> |

#### Defined in

[lib/dispatcher/baseServices/index.ts:27](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/baseServices/index.ts#L27)

## Functions

### addAllBaseServices

▸ **addAllBaseServices**(`dispatcher`, `opts?`): `Promise`<{ `determinePing?`: (`target`: `string`) => `Promise`<{ `dispatcherId`: `string` ; `isMaster`: `boolean` ; `ping`: `number` ; `requestId`: `string` ; `timestamp`: `number`  }\> ; `manualSyncTime?`: () => `Promise`<`void`\> ; `pingAll?`: () => `Promise`<{ `avg`: `number` ; `max`: { `index`: `number` ; `max`: `number`  } ; `min`: { `index`: `number` ; `min`: `number`  } ; `pings`: `Promise`<{ `dispatcherId`: `string` ; `isMaster`: `boolean` ; `ping`: `number` ; `requestId`: `string` ; `timestamp`: `number`  }\>[]  }\> ; `setMaster?`: () => `Promise`<`void`\>  }\>

Helper, which will enable all BaseServices

**`Author`**

M.Karkowski

**`Export`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `dispatcher` | [`INopeDispatcher`](../wiki/dispatcher.INopeDispatcher) | The Dispatcher to use. |
| `opts?` | `Object` |  |
| `opts.services?` | (``"defineMaster"`` \| ``"pingService"`` \| ``"timeSyncingService"`` \| ``"syncingDataService"``)[] | - |

#### Returns

`Promise`<{ `determinePing?`: (`target`: `string`) => `Promise`<{ `dispatcherId`: `string` ; `isMaster`: `boolean` ; `ping`: `number` ; `requestId`: `string` ; `timestamp`: `number`  }\> ; `manualSyncTime?`: () => `Promise`<`void`\> ; `pingAll?`: () => `Promise`<{ `avg`: `number` ; `max`: { `index`: `number` ; `max`: `number`  } ; `min`: { `index`: `number` ; `min`: `number`  } ; `pings`: `Promise`<{ `dispatcherId`: `string` ; `isMaster`: `boolean` ; `ping`: `number` ; `requestId`: `string` ; `timestamp`: `number`  }\>[]  }\> ; `setMaster?`: () => `Promise`<`void`\>  }\>

The provided Functions.

#### Defined in

[lib/dispatcher/baseServices/index.ts:73](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/baseServices/index.ts#L73)

___

### enablingSyncingData

▸ **enablingSyncingData**(`dispatcher`): `Promise`<{}\>

Generate and registers a ping service.

**`Author`**

M.Karkowski

**`Export`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `dispatcher` | [`INopeDispatcher`](../wiki/dispatcher.INopeDispatcher) |

#### Returns

`Promise`<{}\>

The function to ping all dispatchers.

#### Defined in

[lib/dispatcher/baseServices/data.ts:21](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/baseServices/data.ts#L21)

___

### generateDefineMaster

▸ **generateDefineMaster**(`dispatcher`): `Promise`<{ `setMaster`: () => `Promise`<`void`\>  }\>

A Helper to create a Service to manually define a master.

**`Author`**

M.Karkowski

**`Export`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `dispatcher` | [`INopeDispatcher`](../wiki/dispatcher.INopeDispatcher) | The Dispatcher to use. |

#### Returns

`Promise`<{ `setMaster`: () => `Promise`<`void`\>  }\>

#### Defined in

[lib/dispatcher/baseServices/connectivy.ts:205](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/baseServices/connectivy.ts#L205)

___

### generatePingServices

▸ **generatePingServices**(`dispatcher`): `Promise`<{ `determinePing`: (`target`: `string`) => `Promise`<{ `dispatcherId`: `string` ; `isMaster`: `boolean` ; `ping`: `number` ; `requestId`: `string` ; `timestamp`: `number`  }\> ; `pingAll`: () => `Promise`<{ `avg`: `number` ; `max`: { `index`: `number` ; `max`: `number`  } ; `min`: { `index`: `number` ; `min`: `number`  } ; `pings`: { `dispatcherId`: `string` ; `isMaster`: `boolean` ; `ping`: `number` ; `requestId`: `string` ; `timestamp`: `number`  }[]  }\>  }\>

Generate and registers a ping service.

**`Author`**

M.Karkowski

**`Export`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `dispatcher` | [`INopeDispatcher`](../wiki/dispatcher.INopeDispatcher) |

#### Returns

`Promise`<{ `determinePing`: (`target`: `string`) => `Promise`<{ `dispatcherId`: `string` ; `isMaster`: `boolean` ; `ping`: `number` ; `requestId`: `string` ; `timestamp`: `number`  }\> ; `pingAll`: () => `Promise`<{ `avg`: `number` ; `max`: { `index`: `number` ; `max`: `number`  } ; `min`: { `index`: `number` ; `min`: `number`  } ; `pings`: { `dispatcherId`: `string` ; `isMaster`: `boolean` ; `ping`: `number` ; `requestId`: `string` ; `timestamp`: `number`  }[]  }\>  }\>

The function to ping all dispatchers.

#### Defined in

[lib/dispatcher/baseServices/connectivy.ts:20](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/baseServices/connectivy.ts#L20)

___

### generateSyncServices

▸ **generateSyncServices**(`dispatcher`): `Promise`<{ `manualSyncTime`: () => `Promise`<`void`\>  }\>

Registers a sync service, which will syncronize the time

**`Author`**

M.Karkowski

**`Export`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `dispatcher` | [`INopeDispatcher`](../wiki/dispatcher.INopeDispatcher) |

#### Returns

`Promise`<{ `manualSyncTime`: () => `Promise`<`void`\>  }\>

The Sync-Method to call

#### Defined in

[lib/dispatcher/baseServices/connectivy.ts:132](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/baseServices/connectivy.ts#L132)

___

### waitForDispatcher

▸ **waitForDispatcher**(`dispatcher`, `name`): `Promise`<{}\>

Helper, that lets enables waiting for a required dispatcher.

**`Author`**

M.Karkowski

**`Export`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `dispatcher` | [`INopeDispatcher`](../wiki/dispatcher.INopeDispatcher) |
| `name` | `string` |

#### Returns

`Promise`<{}\>

#### Defined in

[lib/dispatcher/baseServices/connectivy.ts:182](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/dispatcher/baseServices/connectivy.ts#L182)
