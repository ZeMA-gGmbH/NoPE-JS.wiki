# Interface: IUiDefinition

[types](../wiki/types).[ui](../wiki/types.ui).IUiDefinition

## Table of contents

### Properties

- [classes](../wiki/types.ui.IUiDefinition#classes)
- [functions](../wiki/types.ui.IUiDefinition#functions)

## Properties

### classes

• **classes**: `Object`

Contains all UIs for the class

#### Index signature

▪ [index: `string`]: { `methods`: { `[index: string]`: [`IServiceOptions`](../wiki/modules.IServiceOptions)[``"ui"``];  } ; `ui?`: [`IClassDescription`](../wiki/types.nope.IClassDescription)[``"ui"``]  }

#### Defined in

[lib/types/ui/helpers.interface.ts:189](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/helpers.interface.ts#L189)

___

### functions

• **functions**: `Object`

Contains the ui-defintions of the Functions

#### Index signature

▪ [index: `string`]: { `id`: `string` ; `schema`: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor) ; `ui`: [`IServiceOptions`](../wiki/modules.IServiceOptions)[``"ui"``]  }

#### Defined in

[lib/types/ui/helpers.interface.ts:164](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/helpers.interface.ts#L164)
