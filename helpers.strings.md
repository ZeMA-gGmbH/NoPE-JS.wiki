# Namespace: strings

[helpers](../wiki/helpers).strings

## Functions

### camelize

**camelize**(`str`, `char?`): `string`

Function to Camelize a String

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `str` | `string` | `undefined` | The String, |
| `char` | `string` | `"_"` | A, used to determine "new words" |

#### Returns

`string`

___

### capitalizeFirstLetter

**capitalizeFirstLetter**(`str`): `string`

Helper to capitalize the First letter of a string;

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `str` | `string` | The string; |

#### Returns

`string`

___

### insert

**insert**(`str`, `index`, `content`): `string`

Inserts a String in the String

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `str` | `string` | base string |
| `index` | `number` | index where the content should be inserted |
| `content` | `string` | the content to insert |

#### Returns

`string`

___

### insertNewLines

**insertNewLines**(`str`, `maxLength?`): `string`[]

Helper to insert new lines after a given amount of time.

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `str` | `string` | `undefined` |
| `maxLength` | `number` | `100` |

#### Returns

`string`[]

___

### limitString

**limitString**(`str`, `length`, `limitChars?`): `Object`

Helper to limit the string to a specific length. the rest is reduced by the limitChars

**`Author`**

M.Karkowski

**`Export`**

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `str` | `string` | `undefined` | The string to work with |
| `length` | `number` | `undefined` | The max length including the limitChars |
| `limitChars?` | `string` | `"..."` | The chars which should be used to express limiting |

#### Returns

`Object`

{{
  isLimited: boolean,
  original: string,
  limited: string,
}}

| Name | Type |
| :------ | :------ |
| `isLimited` | `boolean` |
| `limited` | `string` |
| `original` | `string` |

___

### padString

**padString**(`num`, `size`, `maxLength?`): `string`

Function to Pad a String.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `num` | `number` | `undefined` | The Number to pad |
| `size` | `number` | `undefined` | the amount of zeros to add |
| `maxLength` | `boolean` | `false` | The max length of the number. |

#### Returns

`string`

___

### replaceAll

**replaceAll**(`str`, `value`, `replacement?`): `string`

Replaces all Chars in a String

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `str` | `string` | `undefined` | base string |
| `value` | `string` \| (`string` \| [`string`, `string`])[] | `undefined` | the value which should be replaced, Or an array containing the value and replacer |
| `replacement` | `string` | `null` | the value which is used as replacement |

#### Returns

`string`

___

### underscore

**underscore**(`str`, `leadingToSmall?`): `string`

Function to convert a text to underscore writing (snake-case)

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `str` | `string` | `undefined` | The String to convert. |
| `leadingToSmall` | `boolean` | `false` | If set to true, the function ensures, that the name is converted without a leading underscore. |

#### Returns

`string`

___

### varifyString

**varifyString**(`str`): `string`

Helper Function to varify the given string.
Removes every char which doesn't match a variable name.
(a-z, A-Z, 0-9).

If `str` starts with an invalid char, (like a number),
an underscore is added.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `str` | `string` | the Stirng |

#### Returns

`string`

the adapted name
