# Namespace: files

[helpers](../wiki/helpers).files

**`Author`**

Martin Karkowski

**`Email`**

m.karkowski@zema.de

Helper to handle with files.

Central Elements are:
- [FOLDER_SPLIT](../wiki/helpers.files#folder_split): The folder splitchar of the os.
- [createFile](../wiki/helpers.files#createfile): A Helper to create a file.
- [createPath](../wiki/helpers.files#createpath): A Helper to create a file and the corresponding folders if they doesnt exists.
- [deletePath](../wiki/helpers.files#deletepath): A Helper to remove a dir,
- [relativePath](../wiki/helpers.files#relativepath): Creates a releative path
- [listFiles](../wiki/helpers.files#listfiles): list files of a specific type in defined path.
- [listFolders](../wiki/helpers.files#listfolders): list Folders in defined path.

## Table of contents

### Variables

- [FOLDER\_SPLIT](../wiki/helpers.files#folder_split)

### Functions

- [createFile](../wiki/helpers.files#createfile)
- [createPath](../wiki/helpers.files#createpath)
- [deletePath](../wiki/helpers.files#deletepath)
- [exists](../wiki/helpers.files#exists)
- [listFiles](../wiki/helpers.files#listfiles)
- [listFolders](../wiki/helpers.files#listfolders)
- [relativePath](../wiki/helpers.files#relativepath)

## Variables

### FOLDER\_SPLIT

• `Const` **FOLDER\_SPLIT**: ``"/"`` \| ``"\\"``

#### Defined in

[lib/helpers/fileMethods.ts:29](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/fileMethods.ts#L29)

## Functions

### createFile

▸ **createFile**(`fileName`, `content`, `options?`): `Promise`<`string`\>

Function to create a File

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `fileName` | `string` | Read the File. |
| `content` | `string` | content which should be stored |
| `options?` | `ObjectEncodingOptions` & { `flag?`: `string` \| `number` ; `mode?`: `string` \| `number`  } \| ``"ascii"`` \| ``"utf8"`` \| ``"utf-8"`` \| ``"utf16le"`` \| ``"ucs2"`` \| ``"ucs-2"`` \| ``"base64"`` \| ``"latin1"`` \| ``"binary"`` \| ``"hex"`` | The options to write the file. See original docu: https://nodejs.org/dist/latest-v8.x/docs/api/fs.html#fs_fs_writefile_file_data_options_callback |

#### Returns

`Promise`<`string`\>

#### Defined in

[lib/helpers/fileMethods.ts:37](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/fileMethods.ts#L37)

___

### createPath

▸ **createPath**(`path`): `Promise`<`string`\>

Function to create a File at a given Path. If the File or the dir doesnt exists it will be created.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `path` | `string` | Read the File. |

#### Returns

`Promise`<`string`\>

#### Defined in

[lib/helpers/fileMethods.ts:83](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/fileMethods.ts#L83)

___

### deletePath

▸ **deletePath**(`dir_path`): `Promise`<`void`\>

Deletes the complete Path recursevly.
> *WARNING: * Deletes Everything in the Folder.

Example:
`deletePath('C:\\Test');`

This deletes all Files and Subfolders in the given Path.
Furthermore the Folder Test itself is removed.

**`Export`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `dir_path` | `string` |

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/helpers/fileMethods.ts:101](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/fileMethods.ts#L101)

___

### exists

▸ **exists**(`path`): `Promise`<`boolean`\>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `path` | `PathLike` | A path to a file or directory. If a URL is provided, it must use the `file:` protocol. URL support is _experimental_. |

#### Returns

`Promise`<`boolean`\>

#### Defined in

node_modules/@types/node/fs.d.ts:3126

___

### listFiles

▸ **listFiles**(`_dir_path`, `type?`): `Promise`<`string`[]\>

Returns a List of File-Names.

**`Export`**

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `_dir_path` | `string` | `undefined` | Path where the system should look |
| `type?` | `string` | `""` | specified ending of the File. For Instance '.conf' |

#### Returns

`Promise`<`string`[]\>

List containing all Files

#### Defined in

[lib/helpers/fileMethods.ts:156](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/fileMethods.ts#L156)

___

### listFolders

▸ **listFolders**(`_dir_path`): `Promise`<`string`[]\>

Lists all Subfolders in the given Path

**`Export`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `_dir_path` | `string` | Start path |

#### Returns

`Promise`<`string`[]\>

Array containing all Pathes to the Subfolders

#### Defined in

[lib/helpers/fileMethods.ts:202](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/fileMethods.ts#L202)

___

### relativePath

▸ **relativePath**(`_dirPath`, `_currentPath?`): `string`

Creates a relative Path based on the Folder where
'node ...' was typed.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `_dirPath` | `string` | the path to Check |
| `_currentPath` | `string` | the current Path. |

#### Returns

`string`

#### Defined in

[lib/helpers/fileMethods.ts:141](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/fileMethods.ts#L141)
