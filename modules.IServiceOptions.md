# Interface: IServiceOptions<T\>

[modules](../wiki/modules).IServiceOptions

Options, used to register a Function.

**`Export`**

IServiceOptions

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `any` |

## Hierarchy

- `Partial`<[`ICallOptions`](../wiki/types.nope.ICallOptions)\>

  ↳ **`IServiceOptions`**

## Table of contents

### Properties

- [id](../wiki/modules.IServiceOptions#id)
- [isDynamic](../wiki/modules.IServiceOptions#isdynamic)
- [package](../wiki/modules.IServiceOptions#package)
- [resultSink](../wiki/modules.IServiceOptions#resultsink)
- [schema](../wiki/modules.IServiceOptions#schema)
- [timeout](../wiki/modules.IServiceOptions#timeout)
- [ui](../wiki/modules.IServiceOptions#ui)

## Properties

### id

• `Optional` **id**: `string`

Instead of generating a uuid an id could be provided

**`Memberof`**

IServiceOptions

#### Defined in

[lib/types/nope/nopeModule.interface.ts:292](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L292)

___

### isDynamic

• `Optional` **isDynamic**: `boolean`

Flag, to indicate, that the Item is dynamic.

**`Memberof`**

IServiceOptions

#### Defined in

[lib/types/nope/nopeModule.interface.ts:364](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L364)

___

### package

• `Optional` **package**: `string`

The Package of the service to list it in.

#### Defined in

[lib/types/nope/nopeModule.interface.ts:369](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L369)

___

### resultSink

• `Optional` **resultSink**: `string`

Desired result sink. If implemented,
the result will be published on this
topic as well.

**`Author`**

M.Karkowski

**`Memberof`**

ICallOptions

#### Inherited from

Partial.resultSink

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:459](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L459)

___

### schema

• **schema**: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)

Schema of the Function.

**`Memberof`**

IServiceOptions

#### Defined in

[lib/types/nope/nopeModule.interface.ts:300](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L300)

___

### timeout

• `Optional` **timeout**: `number`

A User Provided Timeout of the call. After the timeout has been
ellapsed, the task is cancelled with a timeout error.
The Time is given in **ms**

#### Inherited from

Partial.timeout

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:468](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L468)

___

### ui

• `Optional` **ui**: `Object`

The ui definition of the service.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `autoGenBySchema?` | ``true`` \| { `getData?`: (`item`: { `[index: string]`: `any`;  }) => `T` ; `getDescriptionText?`: (`item`: { `[index: string]`: `any`;  }) => `string` ; `getPorts?`: (`item`: { `[index: string]`: `any`;  }) => [`TServiceGetPortsReturn`](../wiki/types.ui.editor#tservicegetportsreturn)  } | Helper to enable auto generating a configuration |
| `getPorts?` | [`TGetPorts`](../wiki/types.ui.editor#tgetports)<`T`, {}\> | Helper to generate the Pors based on the provided node data. |
| `icon?` | `string` | Helper to get the Icon, it must be available under 'assets/icons/{icon}.png'. Just enter the **name** |
| `requiredProvidersForRendering?` | `string`[] | Flag to indicate, that rendering the service configuration requires a provider itself. This for instance is the case, if some functions needs to be called. |
| `serviceConfiguration?` | [`TRenderConfigureServicePage`](../wiki/types.ui#trenderconfigureservicepage)<`T`, {}\> | Custom function to render the service in the editor |

#### Defined in

[lib/types/nope/nopeModule.interface.ts:305](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L305)
