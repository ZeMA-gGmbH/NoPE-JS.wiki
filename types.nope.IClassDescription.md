# Interface: IClassDescription

[types](../wiki/types).[nope](../wiki/types.nope).IClassDescription

## Table of contents

### Properties

- [description](../wiki/types.nope.IClassDescription#description)
- [settings](../wiki/types.nope.IClassDescription#settings)
- [ui](../wiki/types.nope.IClassDescription#ui)

## Properties

### description

• **description**: [`IClassDescriptor`](../wiki/types.nope.IClassDescriptor)<[`INopeModule`](../wiki/modules.INopeModule)\>

Descriptor of the class

#### Defined in

[lib/types/nope/nopePackage.interface.ts:65](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackage.interface.ts#L65)

___

### settings

• **settings**: `Object`

Settings used for the creator.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `allowInstanceGeneration?` | `boolean` | You can prevent creating instances. Defaults to `true` |
| `maxAmountOfInstance?` | `number` | Max amount, of instances, that are allowed to be created by the local dispatcher. (This is only used for hosting.) |

#### Defined in

[lib/types/nope/nopePackage.interface.ts:69](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackage.interface.ts#L69)

___

### ui

• `Optional` **ui**: `Object`

UI Related Methods.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `config?` | [`TRenderInstancePage`](../wiki/types.ui#trenderinstancepage)<[`INopeModule`](../wiki/modules.INopeModule), {}\> | Specialized config view. |
| `creator?` | [`TInstanceManagerPage`](../wiki/types.ui#tinstancemanagerpage)<[`INopeModule`](../wiki/modules.INopeModule), {}\> | Creates a a custom function used for rendering the creator function. This wont be used if a `creatorSchema` is provided. |
| `creatorSchema?` | { `order`: (`item`: { `[index: string]`: `any`;  }) => `any`[] ; `schema`: [`IJsonSchema`](../wiki/types.IJsonSchema)  } | Helper to simply creation of a creator interface. Uses the the schema to create the ui. |
| `creatorSchema.order` | (`item`: { `[index: string]`: `any`;  }) => `any`[] | Function used sort the inputs given by the schema. |
| `creatorSchema.schema` | [`IJsonSchema`](../wiki/types.IJsonSchema) | Schema for the init method. |
| `icon?` | `string` | Helper to get the Icon, it must be available under 'assets/icons/{icon}.png'. Just enter the **name** |

#### Defined in

[lib/types/nope/nopePackage.interface.ts:85](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePackage.interface.ts#L85)
