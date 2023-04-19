# Namespace: descriptors

[helpers](../wiki/helpers).descriptors

## Table of contents

### Functions

- [parseFunctionToJsonSchema](../wiki/helpers.descriptors#parsefunctiontojsonschema)

## Functions

### parseFunctionToJsonSchema

▸ **parseFunctionToJsonSchema**(`schema`, `toJSONSchema?`, `workWithRefs?`, `definitions?`, `prePathInput?`, `prePathOutput?`, `splitChar?`): `Object`

Helper, to parse a [INopeDescriptor](../wiki/types.nope.INopeDescriptor) to a

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `schema` | [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor) | `undefined` |
| `toJSONSchema` | `boolean` | `true` |
| `workWithRefs` | `boolean` | `true` |
| `definitions` | `Object` | `{}` |
| `prePathInput` | `string` | `"input"` |
| `prePathOutput` | `string` | `"output"` |
| `splitChar` | `string` | `SPLITCHAR` |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `definitions` | { `[index: string]`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor);  } |
| `ids` | `string`[] |
| `inputId` | `string` |
| `order` | `string`[] |
| `outputId` | `string` |

#### Defined in

[lib/helpers/descriptors.ts:18](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/descriptors.ts#L18)
