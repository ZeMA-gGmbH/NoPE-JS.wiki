# Interface: INopeModuleDescription

[modules](../wiki/modules).INopeModuleDescription

## Hierarchy

- **`INopeModuleDescription`**

  ↳ [`INopeModule`](../wiki/modules.INopeModule)

## Properties

### author

 **author**: [`IAuthor`](../wiki/modules.IAuthor)

The Author of the Module

**`Memberof`**

INopeModuleDescription

___

### description

 **description**: `string`

A Description of the Module. This is used to describe roughly
what the module is capable of doing. Consider this as Module
a kind of Documentation. Based on the fact, that the module
will be offered in the Network, provide a meaning full documentation

**`Memberof`**

INopeModuleDescription

___

### events

 `Readonly` **events**: `Object`

#### Index signature

▪ [index: `string`]: [`IEventOptions`](../wiki/modules.IEventOptions)

___

### identifier

 **identifier**: `string`

Name of the Module. The name of the module must be written in lowercase.

**`Memberof`**

INopeModuleDescription

___

### methods

 `Readonly` **methods**: `Object`

Contains the provided functions.

> **key** = `id` of the function

**`Memberof`**

INopeModuleDescription

#### Index signature

▪ [index: `string`]: [`IServiceOptions`](../wiki/modules.IServiceOptions)

___

### properties

 `Readonly` **properties**: `Object`

#### Index signature

▪ [index: `string`]: [`IEventOptions`](../wiki/modules.IEventOptions)

___

### type

 `Readonly` **type**: `string`

Type of the Module

**`Memberof`**

INopeModuleDescription

___

### uiLinks

 `Readonly` **uiLinks**: { `description`: `string` ; `link`: `string` ; `name`: `string`  }[]

___

### version

 **version**: [`IVersion`](../wiki/modules.IVersion)

Description of the provided Version of the Module.

**`Memberof`**

INopeModuleDescription
