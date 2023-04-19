# Namespace: subject

[helpers](../wiki/helpers).subject

## Table of contents

### Interfaces

- [TSubjectOptions](../wiki/helpers.subject.TSubjectOptions)

### Functions

- [getSubject](../wiki/helpers.subject#getsubject)

## Functions

### getSubject

▸ **getSubject**<`T`\>(`options?`): `Subject`<`T`\> \| `ReplaySubject`<`T`\> \| `BehaviorSubject`<`T`\>

Helper to define the correct RXJS Subject based on the options (see [TSubjectOptions](../wiki/helpers.subject.TSubjectOptions))

**`Author`**

M.Karkowski

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`TSubjectOptions`](../wiki/helpers.subject.TSubjectOptions) |

#### Returns

`Subject`<`T`\> \| `ReplaySubject`<`T`\> \| `BehaviorSubject`<`T`\>

#### Defined in

[lib/helpers/getSubject.ts:35](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/getSubject.ts#L35)
