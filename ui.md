# Namespace: ui

## Interfaces

- [IDataElement](../wiki/ui.IDataElement)
- [UploadArgs](../wiki/ui.UploadArgs)

## Variables

### DEFAULT\_SETTINGS

 `Const` **DEFAULT\_SETTINGS**: [`UploadArgs`](../wiki/ui.UploadArgs)

## Functions

### convertInstanceRenderPage

**convertInstanceRenderPage**<`I`\>(`callback`): `string`

Converts the convertInstanceRenderPage to a string, which could be
store or something similar.

**`Export`**

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `I` | extends [`INopeModule`](../wiki/modules.INopeModule) | The Instance Type |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callback` | [`TRenderInstancePage`](../wiki/types.ui#trenderinstancepage)<`I` & [`IGenericNopeModule`](../wiki/modules.IGenericNopeModule), {}\> | The callback to stringify. |

#### Returns

`string`

The parsed String.

___

### main

**main**(`additionalArguments?`, `forcedArgs?`): `Promise`<`void`\>

Main Function.

**`Export`**

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `additionalArguments` | { `defaultValue?`: `any` ; `help`: `string` ; `name`: `string` ; `type`: ``"string"`` \| ``"number"``  }[] | `[]` |
| `forcedArgs` | `Partial`<[`UploadArgs`](../wiki/ui.UploadArgs)\> | `{}` |

#### Returns

`Promise`<`void`\>

___

### readInArgs

**readInArgs**(`additionalArguments?`, `forcedArgs?`): `Promise`<[`UploadArgs`](../wiki/ui.UploadArgs)\>

Helper Function to Read-In the Arguments used by the
cli-tool

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `additionalArguments` | { `defaultValue?`: `any` ; `help`: `string` ; `name`: `string` ; `type`: ``"string"`` \| ``"number"``  }[] | `[]` |
| `forcedArgs` | `Partial`<[`UploadArgs`](../wiki/ui.UploadArgs)\> | `{}` |

#### Returns

`Promise`<[`UploadArgs`](../wiki/ui.UploadArgs)\>

___

### readInWriteUiFileArgs

**readInWriteUiFileArgs**(`additionalArguments?`): `Object`

Helper to extract the Arguments for the `writeUiFile` function

**`See`**

writeUiFile

**`Author`**

M.Karkowski

**`Export`**

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `additionalArguments` | { `defaultValue?`: `any` ; `help`: `string` ; `name`: `string` ; `type`: ``"string"`` \| ``"number"``  }[] | `[]` | Arguments added by the nope.cli |

#### Returns

`Object`

The Arguments

| Name | Type |
| :------ | :------ |
| `dir` | `string` |
| `filename` | `string` |

___

### uploadUi

**uploadUi**(`args`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `args` | `Partial`<[`UploadArgs`](../wiki/ui.UploadArgs)\> |

#### Returns

`Promise`<`void`\>

___

### writeUiFile

**writeUiFile**(`options?`): `Promise`<`void`\>

Helper Function to write a default configuration.

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Object` |
| `options.dir` | `string` |
| `options.filename` | `string` |

#### Returns

`Promise`<`void`\>
