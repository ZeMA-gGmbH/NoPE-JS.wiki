# Interface: INopeModuleDescription

[modules](../wiki/modules).INopeModuleDescription

## Hierarchy

- **`INopeModuleDescription`**

  ↳ [`INopeModule`](../wiki/modules.INopeModule)

## Table of contents

### Properties

- [author](../wiki/modules.INopeModuleDescription#author)
- [description](../wiki/modules.INopeModuleDescription#description)
- [events](../wiki/modules.INopeModuleDescription#events)
- [identifier](../wiki/modules.INopeModuleDescription#identifier)
- [methods](../wiki/modules.INopeModuleDescription#methods)
- [properties](../wiki/modules.INopeModuleDescription#properties)
- [type](../wiki/modules.INopeModuleDescription#type)
- [uiLinks](../wiki/modules.INopeModuleDescription#uilinks)
- [version](../wiki/modules.INopeModuleDescription#version)

## Properties

### author

• **author**: [`IAuthor`](../wiki/modules.IAuthor)

The Author of the Module

**`Memberof`**

INopeModuleDescription

#### Defined in

[lib/types/nope/nopeModule.interface.ts:75](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L75)

___

### description

• **description**: `string`

A Description of the Module. This is used to describe roughly
what the module is capable of doing. Consider this as Module
a kind of Documentation. Based on the fact, that the module
will be offered in the Network, provide a meaning full documentation

**`Memberof`**

INopeModuleDescription

#### Defined in

[lib/types/nope/nopeModule.interface.ts:67](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L67)

___

### events

• `Readonly` **events**: `Object`

#### Index signature

▪ [index: `string`]: [`IEventOptions`](../wiki/modules.IEventOptions)

#### Defined in

[lib/types/nope/nopeModule.interface.ts:95](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L95)

___

### identifier

• **identifier**: `string`

Name of the Module. The name of the module must be written in lowercase.

**`Memberof`**

INopeModuleDescription

#### Defined in

[lib/types/nope/nopeModule.interface.ts:48](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L48)

___

### methods

• `Readonly` **methods**: `Object`

Contains the provided functions.

> **key** = `id` of the function

**`Memberof`**

INopeModuleDescription

#### Index signature

▪ [index: `string`]: [`IServiceOptions`](../wiki/modules.IServiceOptions)

#### Defined in

[lib/types/nope/nopeModule.interface.ts:93](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L93)

___

### properties

• `Readonly` **properties**: `Object`

#### Index signature

▪ [index: `string`]: [`IEventOptions`](../wiki/modules.IEventOptions)

#### Defined in

[lib/types/nope/nopeModule.interface.ts:97](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L97)

___

### type

• `Readonly` **type**: `string`

Type of the Module

**`Memberof`**

INopeModuleDescription

#### Defined in

[lib/types/nope/nopeModule.interface.ts:56](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L56)

___

### uiLinks

• `Readonly` **uiLinks**: { `description`: `string` ; `link`: `string` ; `name`: `string`  }[]

#### Defined in

[lib/types/nope/nopeModule.interface.ts:99](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L99)

___

### version

• **version**: [`IVersion`](../wiki/modules.IVersion)

Description of the provided Version of the Module.

**`Memberof`**

INopeModuleDescription

#### Defined in

[lib/types/nope/nopeModule.interface.ts:83](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeModule.interface.ts#L83)
