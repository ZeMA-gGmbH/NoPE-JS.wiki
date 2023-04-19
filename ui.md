# Namespace: ui

## Table of contents

### Interfaces

- [IDataElement](../wiki/ui.IDataElement)
- [UploadArgs](../wiki/ui.UploadArgs)

### Variables

- [DEFAULT\_SETTINGS](../wiki/ui#default_settings)

### Functions

- [convertInstanceRenderPage](../wiki/ui#convertinstancerenderpage)
- [main](../wiki/ui#main)
- [readInArgs](../wiki/ui#readinargs)
- [readInWriteUiFileArgs](../wiki/ui#readinwriteuifileargs)
- [uploadUi](../wiki/ui#uploadui)
- [writeUiFile](../wiki/ui#writeuifile)

## Variables

### DEFAULT\_SETTINGS

• `Const` **DEFAULT\_SETTINGS**: [`UploadArgs`](../wiki/ui.UploadArgs)

#### Defined in

[lib/ui/helpers.nodejs.ts:198](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/ui/helpers.nodejs.ts#L198)

## Functions

### convertInstanceRenderPage

▸ **convertInstanceRenderPage**<`I`\>(`callback`): `string`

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

#### Defined in

[lib/ui/helpers.browser.ts:14](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/ui/helpers.browser.ts#L14)

___

### main

▸ **main**(`additionalArguments?`, `forcedArgs?`): `Promise`<`void`\>

Main Function.

**`Export`**

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `additionalArguments` | { `defaultValue?`: `any` ; `help`: `string` ; `name`: `string` ; `type`: ``"string"`` \| ``"number"``  }[] | `[]` |
| `forcedArgs` | `Partial`<[`UploadArgs`](../wiki/ui.UploadArgs)\> | `{}` |

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/ui/helpers.nodejs.ts:388](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/ui/helpers.nodejs.ts#L388)

___

### readInArgs

▸ **readInArgs**(`additionalArguments?`, `forcedArgs?`): `Promise`<[`UploadArgs`](../wiki/ui.UploadArgs)\>

Helper Function to Read-In the Arguments used by the
cli-tool

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `additionalArguments` | { `defaultValue?`: `any` ; `help`: `string` ; `name`: `string` ; `type`: ``"string"`` \| ``"number"``  }[] | `[]` |
| `forcedArgs` | `Partial`<[`UploadArgs`](../wiki/ui.UploadArgs)\> | `{}` |

#### Returns

`Promise`<[`UploadArgs`](../wiki/ui.UploadArgs)\>

#### Defined in

[lib/ui/helpers.nodejs.ts:210](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/ui/helpers.nodejs.ts#L210)

___

### readInWriteUiFileArgs

▸ **readInWriteUiFileArgs**(`additionalArguments?`): `Object`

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

#### Defined in

[lib/ui/helpers.nodejs.ts:123](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/ui/helpers.nodejs.ts#L123)

___

### uploadUi

▸ **uploadUi**(`args`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `args` | `Partial`<[`UploadArgs`](../wiki/ui.UploadArgs)\> |

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/ui/helpers.nodejs.ts:270](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/ui/helpers.nodejs.ts#L270)

___

### writeUiFile

▸ **writeUiFile**(`options?`): `Promise`<`void`\>

Helper Function to write a default configuration.

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Object` |
| `options.dir` | `string` |
| `options.filename` | `string` |

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/ui/helpers.nodejs.ts:24](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/ui/helpers.nodejs.ts#L24)
