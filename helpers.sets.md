# Namespace: sets

[helpers](../wiki/helpers).sets

## Table of contents

### Functions

- [determineDifference](../wiki/helpers.sets#determinedifference)
- [difference](../wiki/helpers.sets#difference)
- [union](../wiki/helpers.sets#union)

## Functions

### determineDifference

▸ **determineDifference**<`T`\>(`set01`, `set02`): `Object`

Helper Function which will determine the Difference between set01 and set02.
If values are in set02 and not in set01 they will be putted into added. If
items are in set01 but not in set02 they will be added to removed.

**`Export`**

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `set01` | `Set`<`T`\> | Base Set |
| `set02` | `Set`<`T`\> | Set to compare it with |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `added` | `Set`<`T`\> |
| `removed` | `Set`<`T`\> |

#### Defined in

[lib/helpers/setMethods.ts:18](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/setMethods.ts#L18)

___

### difference

▸ **difference**<`T`\>(`set01`, `set02`): `Set`<`T`\>

Substracts set02 from set01

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `set01` | `Set`<`T`\> | Base Set |
| `set02` | `Set`<`T`\> | The Set to substract |

#### Returns

`Set`<`T`\>

#### Defined in

[lib/helpers/setMethods.ts:69](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/setMethods.ts#L69)

___

### union

▸ **union**<`T`\>(`set01`, `set02`): `Set`<`T`\>

Unions the two sets

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `set01` | `Set`<`T`\> |
| `set02` | `Set`<`T`\> |

#### Returns

`Set`<`T`\>

#### Defined in

[lib/helpers/setMethods.ts:59](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/setMethods.ts#L59)
