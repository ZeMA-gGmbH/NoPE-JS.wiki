# Interface: IToolbarConfig<D\>

[ui](../wiki/types.ui).[layout](../wiki/types.ui.layout).IToolbarConfig

An Interface to define a Windows-Like-Toolbar.

## Type parameters

| Name | Type |
| :------ | :------ |
| `D` | extends [`IMinProvidedDataSet`](../wiki/types.ui.layout.IMinProvidedDataSet) |

## Properties

### activeTab

 `Optional` **activeTab**: `string`

___

### tabs

 **tabs**: `Object`

#### Index signature

▪ [index: `string`]: { `disabled?`: `boolean` ; `hidden?`: `boolean` ; `menu`: [`IMenubar`](../wiki/types.ui.layout.IMenubar)<`D`\> ; `onActive?`: (`D`: `any`) => `Promise`<`boolean`\> ; `onLeave?`: (`D`: `any`) => `Promise`<`boolean`\> ; `text`: `string` ; `tooltip?`: `string`  }
