# Namespace: subject

[helpers](../wiki/helpers).subject

## Interfaces

- [TSubjectOptions](../wiki/helpers.subject.TSubjectOptions)

## Functions

### getSubject

**getSubject**<`T`\>(`options?`): `Subject`<`T`\> \| `ReplaySubject`<`T`\> \| `BehaviorSubject`<`T`\>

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
