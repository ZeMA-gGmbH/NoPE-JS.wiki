# Interface: IHotKeyAction<D\>

[ui](../wiki/types.ui).[layout](../wiki/types.ui.layout).IHotKeyAction

## Type parameters

| Name | Type |
| :------ | :------ |
| `D` | extends [`IMinProvidedDataSet`](../wiki/types.ui.layout.IMinProvidedDataSet) |

## Table of contents

### Properties

- [altKey](../wiki/types.ui.layout.IHotKeyAction#altkey)
- [ctrlKey](../wiki/types.ui.layout.IHotKeyAction#ctrlkey)
- [keyCode](../wiki/types.ui.layout.IHotKeyAction#keycode)
- [onPress](../wiki/types.ui.layout.IHotKeyAction#onpress)
- [onRelease](../wiki/types.ui.layout.IHotKeyAction#onrelease)
- [shiftKey](../wiki/types.ui.layout.IHotKeyAction#shiftkey)

## Properties

### altKey

• `Optional` **altKey**: `boolean`

Optional ALT Key, which has to be pressed

**`Author`**

M.Karkowski

**`Memberof`**

IHotKeyAction

#### Defined in

[lib/types/ui/layout.interface.ts:787](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L787)

___

### ctrlKey

• `Optional` **ctrlKey**: `boolean`

Optional CTRL Key, which has to be pressed

**`Author`**

M.Karkowski

**`Memberof`**

IHotKeyAction

#### Defined in

[lib/types/ui/layout.interface.ts:779](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L779)

___

### keyCode

• **keyCode**: `string`

The Pressed Key. Please use a valid "KeyCode".

#### Defined in

[lib/types/ui/layout.interface.ts:771](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L771)

___

### onPress

• **onPress**: [`ICallback`](../wiki/types.ui.layout#icallback)<`D`\>

The corresponding Callback, which will handle the
Action if a Hotkey Press has been detected.

#### Defined in

[lib/types/ui/layout.interface.ts:802](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L802)

___

### onRelease

• `Optional` **onRelease**: [`ICallback`](../wiki/types.ui.layout#icallback)<`D`\>

The corresponding Callback, which will handle the
Action if a Hotkey Press has been detected.

#### Defined in

[lib/types/ui/layout.interface.ts:809](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L809)

___

### shiftKey

• `Optional` **shiftKey**: `boolean`

Optional SHIFT Key, which has to be pressed

**`Author`**

M.Karkowski

**`Memberof`**

IHotKeyAction

#### Defined in

[lib/types/ui/layout.interface.ts:795](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/ui/layout.interface.ts#L795)
