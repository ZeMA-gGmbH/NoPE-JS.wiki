# Interface: IDynamicUiRenderData<D\>

[types](../wiki/types).[ui](../wiki/types.ui).IDynamicUiRenderData

Helper for the provided data:

## Type parameters

| Name | Type |
| :------ | :------ |
| `D` | extends [`IMinProvidedDataSet`](../wiki/types.ui.layout.IMinProvidedDataSet) = [`IMinProvidedDataSet`](../wiki/types.ui.layout.IMinProvidedDataSet) |

## Hierarchy

- [`IRenderData`](../wiki/types.ui.IRenderData)

  ↳ **`IDynamicUiRenderData`**

## Table of contents

### Properties

- [currentUi](../wiki/types.ui.IDynamicUiRenderData#currentui)
- [dispatcher](../wiki/types.ui.IDynamicUiRenderData#dispatcher)
- [helpers](../wiki/types.ui.IDynamicUiRenderData#helpers)
- [libraries](../wiki/types.ui.IDynamicUiRenderData#libraries)
- [logger](../wiki/types.ui.IDynamicUiRenderData#logger)
- [session](../wiki/types.ui.IDynamicUiRenderData#session)

## Properties

### currentUi

• **currentUi**: [`IBasicLayoutComponent`](../wiki/types.ui.layout.IBasicLayoutComponent)<[`IMinProvidedDataSet`](../wiki/types.ui.layout.IMinProvidedDataSet) & [`IDynamicUiRenderData`](../wiki/types.ui.IDynamicUiRenderData)<`D`\>\>

#### Defined in

[lib/types/ui/helpers.interface.ts:530](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/helpers.interface.ts#L530)

___

### dispatcher

• **dispatcher**: [`INopeDispatcher`](../wiki/dispatcher.INopeDispatcher)

#### Inherited from

[IRenderData](../wiki/types.ui.IRenderData).[dispatcher](../wiki/types.ui.IRenderData#dispatcher)

#### Defined in

[lib/types/ui/helpers.interface.ts:523](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/helpers.interface.ts#L523)

___

### helpers

• **helpers**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `connection` | { `hostname`: `string` ; `layers`: [`TSession`](../wiki/types.ui#tsession) & { `connected`: `boolean`  }[] ; `noExternalConnectionRequired`: `boolean` ; `sessionsConnected`: [`INopeObservable`](../wiki/observables.INopeObservable)<`boolean`, `boolean`, `boolean`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> ; `addCommunicationLayer`: (`_session`: [`TSession`](../wiki/types.ui#tsession)) => `void` ; `connect`: (`options?`: { `delay`: `number`  }) => `Promise`<`boolean`\> ; `removeCommunicationLayer`: (`session`: [`TSession`](../wiki/types.ui#tsession)) => `void`  } |
| `connection.hostname` | `string` |
| `connection.layers` | [`TSession`](../wiki/types.ui#tsession) & { `connected`: `boolean`  }[] |
| `connection.noExternalConnectionRequired` | `boolean` |
| `connection.sessionsConnected` | [`INopeObservable`](../wiki/observables.INopeObservable)<`boolean`, `boolean`, `boolean`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> |
| `connection.addCommunicationLayer` | [object Object] |
| `connection.connect` | [object Object] |
| `connection.removeCommunicationLayer` | [object Object] |
| `data` | { `getData`: <T\>(`key`: `string`, `defaultValue`: `T`) => `Promise`<`T`\> ; `hasData`: (`key`: `string`) => `Promise`<`boolean`\> ; `registerSchema`: (`key`: `string`, `schema`: [`IJsonSchema`](../wiki/types.IJsonSchema)) => `boolean` ; `setData`: (`key`: `string`, `value`: `any`) => `Promise`<`boolean`\> ; `store`: () => `Promise`<`boolean`\>  } |
| `data.getData` | [object Object] |
| `data.hasData` | [object Object] |
| `data.registerSchema` | [object Object] |
| `data.setData` | [object Object] |
| `data.store` | [object Object] |
| `file` | { `download`: (`content`: `string`, `fileName?`: `string`, `option?`: { `autoBom`: `boolean`  }) => `void` ; `upload`: (`options`: { `height?`: `number` ; `title`: `string` ; `width?`: `number` ; `callback`: (`error`: `any`, `data`: `string`) => `void`  }) => `void`  } |
| `file.download` | (`content`: `string`, `fileName?`: `string`, `option?`: { `autoBom`: `boolean`  }) => `void` |
| `file.upload` | (`options`: { `height?`: `number` ; `title`: `string` ; `width?`: `number` ; `callback`: (`error`: `any`, `data`: `string`) => `void`  }) => `void` |
| `layout` | { `toolbar`: { `generateRadioMenuEntry`: <D, T\>(`options`: { `items`: `T`[] ; `onSelect`: (`data`: `D`, `item`: `T`) => `void` ; `selected?`: `string`  }) => `void` ; `generateSelectMenuEntry`: <D, T\>(`options`: { `items`: (`string` \| `T`)[] ; `onSelect`: (`data`: `D`, `selection`: { `[index: string]`: `boolean`;  }) => `void` ; `selected?`: `string` ; `text`: `string`  }) => `void`  } ; `createLayout`: (`panelConfig`: [`IPanel`](../wiki/types.ui.layout.IPanel)[], `options`: [`TcreateLayoutOptions`](../wiki/types.ui#tcreatelayoutoptions), ...`args`: `any`[]) => { `layout`: { `destroy`: () => `void` ; `element`: `any` ; `layout`: `any`  } ; `panels`: [`IPossiblePanels`](../wiki/types.ui.layout#ipossiblepanels)  }  } |
| `layout.toolbar` | { `generateRadioMenuEntry`: <D, T\>(`options`: { `items`: `T`[] ; `onSelect`: (`data`: `D`, `item`: `T`) => `void` ; `selected?`: `string`  }) => `void` ; `generateSelectMenuEntry`: <D, T\>(`options`: { `items`: (`string` \| `T`)[] ; `onSelect`: (`data`: `D`, `selection`: { `[index: string]`: `boolean`;  }) => `void` ; `selected?`: `string` ; `text`: `string`  }) => `void`  } |
| `layout.toolbar.generateRadioMenuEntry` | [object Object] |
| `layout.toolbar.generateSelectMenuEntry` | [object Object] |
| `layout.createLayout` | [object Object] |
| `logging` | { `log`: (`level`: [`LoggerLevel`](../wiki/logger#loggerlevel), `sender`: `string`, `message`: `string`) => `any` ; `toast`: (`level`: [`LoggerLevel`](../wiki/logger#loggerlevel), `sender`: `string`, `message`: `string`) => `any`  } |
| `logging.log` | [object Object] |
| `logging.toast` | [object Object] |
| `ui` | { `fullscreen`: [`INopeObservable`](../wiki/observables.INopeObservable)<`boolean`, `boolean`, `boolean`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> ; `closeFullscreen`: () => `void` ; `getTheme`: () => [`IUiTheme`](../wiki/types.ui#iuitheme) ; `openFullscreen`: () => `void`  } |
| `ui.fullscreen` | [`INopeObservable`](../wiki/observables.INopeObservable)<`boolean`, `boolean`, `boolean`, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\> |
| `ui.closeFullscreen` | [object Object] |
| `ui.getTheme` | [object Object] |
| `ui.openFullscreen` | [object Object] |
| `url` | { `generateLinkWithQueryParams`: (...`objects`: [`TSettingsObject`](../wiki/types.ui#tsettingsobject)[]) => `Promise`<`string`\> ; `getObjectFromQuery`: (`simpleSchema`: [`TSimpleSchema`](../wiki/types.ui#tsimpleschema)) => `Promise`<``false`` \| { `[index: string]`: `any`;  }\> ; `getObjectFromQueryWithSchema`: (`schema`: [`IJsonSchema`](../wiki/types.IJsonSchema)) => `Promise`<``false`` \| { `[index: string]`: `any`;  }\>  } |
| `url.generateLinkWithQueryParams` | [object Object] |
| `url.getObjectFromQuery` | [object Object] |
| `url.getObjectFromQueryWithSchema` | [object Object] |

#### Inherited from

[IRenderData](../wiki/types.ui.IRenderData).[helpers](../wiki/types.ui.IRenderData#helpers)

#### Defined in

[lib/types/ui/helpers.interface.ts:229](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/helpers.interface.ts#L229)

___

### libraries

• **libraries**: [`TLibraries`](../wiki/types.ui#tlibraries)

#### Inherited from

[IRenderData](../wiki/types.ui.IRenderData).[libraries](../wiki/types.ui.IRenderData#libraries)

#### Defined in

[lib/types/ui/helpers.interface.ts:524](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/helpers.interface.ts#L524)

___

### logger

• **logger**: [`ILogger`](../wiki/logger.ILogger)

#### Inherited from

[IRenderData](../wiki/types.ui.IRenderData).[logger](../wiki/types.ui.IRenderData#logger)

#### Defined in

[lib/types/ui/helpers.interface.ts:522](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/helpers.interface.ts#L522)

___

### session

• **session**: [`IUiDefinition`](../wiki/types.ui.IUiDefinition)

Contains the information about the session.

#### Inherited from

[IRenderData](../wiki/types.ui.IRenderData).[session](../wiki/types.ui.IRenderData#session)

#### Defined in

[lib/types/ui/helpers.interface.ts:521](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/helpers.interface.ts#L521)
