# Interface: IHotKeyAction<D\>

[ui](../wiki/types.ui).[layout](../wiki/types.ui.layout).IHotKeyAction

## Type parameters

| Name | Type |
| :------ | :------ |
| `D` | extends [`IMinProvidedDataSet`](../wiki/types.ui.layout.IMinProvidedDataSet) |

## Properties

### altKey

 `Optional` **altKey**: `boolean`

Optional ALT Key, which has to be pressed

**`Author`**

M.Karkowski

**`Memberof`**

IHotKeyAction

___

### ctrlKey

 `Optional` **ctrlKey**: `boolean`

Optional CTRL Key, which has to be pressed

**`Author`**

M.Karkowski

**`Memberof`**

IHotKeyAction

___

### keyCode

 **keyCode**: `string`

The Pressed Key. Please use a valid "KeyCode".

___

### onPress

 **onPress**: [`ICallback`](../wiki/types.ui.layout#icallback)<`D`\>

The corresponding Callback, which will handle the
Action if a Hotkey Press has been detected.

___

### onRelease

 `Optional` **onRelease**: [`ICallback`](../wiki/types.ui.layout#icallback)<`D`\>

The corresponding Callback, which will handle the
Action if a Hotkey Press has been detected.

___

### shiftKey

 `Optional` **shiftKey**: `boolean`

Optional SHIFT Key, which has to be pressed

**`Author`**

M.Karkowski

**`Memberof`**

IHotKeyAction
