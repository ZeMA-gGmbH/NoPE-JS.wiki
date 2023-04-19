# Interface: IRemoteInstance

[types](../wiki/types).[nope](../wiki/types.nope).IRemoteInstance

## Hierarchy

- [`IInstanceDescriptionMsg`](../wiki/types.nope.IInstanceDescriptionMsg)

  ↳ **`IRemoteInstance`**

## Table of contents

### Properties

- [description](../wiki/types.nope.IRemoteInstance#description)
- [type](../wiki/types.nope.IRemoteInstance#type)

### Methods

- [dispose](../wiki/types.nope.IRemoteInstance#dispose)
- [init](../wiki/types.nope.IRemoteInstance#init)

## Properties

### description

• **description**: [`INopeModuleDescription`](../wiki/modules.INopeModuleDescription)

#### Inherited from

[IInstanceDescriptionMsg](../wiki/types.nope.IInstanceDescriptionMsg).[description](../wiki/types.nope.IInstanceDescriptionMsg#description)

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:431](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L431)

___

### type

• **type**: `string`

#### Inherited from

[IInstanceDescriptionMsg](../wiki/types.nope.IInstanceDescriptionMsg).[type](../wiki/types.nope.IInstanceDescriptionMsg#type)

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:430](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L430)

## Methods

### dispose

▸ **dispose**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/types/nope/remoteInstance.interface.ts:13](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/remoteInstance.interface.ts#L13)

___

### init

▸ **init**(`...params`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `...params` | `any`[] |

#### Returns

`Promise`<`void`\>

#### Defined in

[lib/types/nope/remoteInstance.interface.ts:12](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/remoteInstance.interface.ts#L12)
