# Namespace: ids

[helpers](../wiki/helpers).ids

**`Author`**

Martin Karkowski

**`Email`**

m.karkowski@zema.de

Module, which provides an id-generator, see [generateId](../wiki/helpers.ids#generateid)

## Table of contents

### Functions

- [generateId](../wiki/helpers.ids#generateid)

## Functions

### generateId

▸ **generateId**(`options?`): `string`

Generates an ID.

# Example:

```javascript
// Default behavior:
generateId() // ==> 'b655f9d5-d581-411e-84b8-a6dbe1fd6cd6' will be allways different

// Using a prestring:
generateId({
 prestring: "test"
}) // ==> 'testb655f9d5-d581-411e-84b8-a6dbe1fd6cd6' will be allways different

// Using a useAsVar:
generateId({
 prestring: "test"
 useAsVar: true
}) // ==> 'testb655f9d5_d581_411e_84b8_a6dbe1fd6cd6' will be allways different
```

**`Author`**

M.Karkowski

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Object` |
| `options.prestring?` | `string` |
| `options.useAsVar?` | `boolean` |

#### Returns

`string`

#### Defined in

[lib/helpers/idMethods.ts:35](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/idMethods.ts#L35)
