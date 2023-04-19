# Namespace: cli

## Table of contents

### Variables

- [NOPELOGO](../wiki/cli#nopelogo)

### Functions

- [getRunNopeBackendArgs](../wiki/cli#getrunnopebackendargs)
- [runNopeBackend](../wiki/cli#runnopebackend)

## Variables

### NOPELOGO

• `Const` **NOPELOGO**: ``"\n -----              .---.                                        ..----******--.            -------------------.                 \n.Peeeen.            =eeeP*                                     .oPeeeeeeeeeeeeePo|-.  ....-*oeeeeeeeeeeeeeeeeePP*.........-*||-  \n.PeeeePo-           =eeee*                                     -eeeePn=======oPPPPPn- ....-*oeeeePPPPPPPPPPPPPPP-          -**.  \n.PeeeeeeP*          =eeee*               ------                -eeeeo.         *oeeeP-      oeeee-                               \n.PeeePPPPP|         neeee*        .     -******.    .          -eeeeo.          *eeeP=    .-oeeee-                          ..   \n.PeeeP|oeeP|        neeee*      .****-.-********..-***-.       -eeeeo.          .eeePo-...-*oeeeP*-------------------------|++-  \n.Peeee..nPePn.      neeee*     *************************-      -eeeeo.           eeeeP-  ..-oeeee-                          -.   \n.Peeee.  =PPPn.     neeee*      -********||**||********.       -eeeeo.          .eeePn      oeeee-                               \n.Peeee.   +PPPn.    neeee*      .*****|||*-..-*||******        -eeeeo.          +eeeP|  ...-oeeeen=+++++++++++*            .--   \n.PeeeP-    |PPPo-   neeee*  *********||-        *|*********-   -eeeeP**--..--*|oPePP|.....-*oeeeeeeeeeeeeeeeePn------------*+|-  \n.Peeee-.....|PPPo.  neeee*  *********|*         .+|********-   -eeeeePeeeeeeeeePPP=-       -oeeee|-------------             .    \n.Peeee*    ..|PePn. neeee*  *********||.        -||********-   -eeeeP==nnnoonn=|*.          oeeee-                               \n.Peeee*    ...*oPPo|oeeee*..-.  .*****||*-....-*|******.       -eeeeo.                ....-*oeeee*                        .-**.  \n.oeeee*....... *PePPPeeee=****- .*******||||||||*******.       -eeeeo.                ....-*oeeeP*........................-*||-  \n.oeeee-    .****|Peeeeeee=***- -************************-      -eeeeo.                     .oeeee-                               \n.oeeee.    .*****+Peeeeee=****---****---********--*****-       -eeeeo.                     .oPeee*..............                 \n.oPeee.       -***+PPeeee=******  -.    -******.   .-.         -eeeeo.                ....-*oeeeePeeeeeeeeeeeeeP=..........*||-  \n nPPPP.      -*****+PPPPP=**-..         .******                .oPPPo.                ....--oPPPPPPPPPPPPPPPPPPP=..........-**.  \n             .**--**********-                                                                                                    \n                  -***- .-*-.                                                                                                    \n                   ...                                                                                                           \n"``

**`Author`**

Martin Karkowski

**`Email`**

m.karkowski@zema.de

**`Create`**

date 2021-01-18 18:00:39

**`Modify`**

date 2021-01-18 18:23:06

**`Desc`**

[description]

#### Defined in

[lib/cli/renderNope.ts:9](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/cli/renderNope.ts#L9)

## Functions

### getRunNopeBackendArgs

▸ **getRunNopeBackendArgs**(`additionalArguments?`, `forcedArgs?`, `parser?`): `Promise`<`RunArgs`\>

Helper Function to Read-In the Arguments used by the
cli-tool

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `additionalArguments` | { `defaultValue?`: `any` ; `help`: `string` ; `name`: `string` ; `type`: ``"string"`` \| ``"number"``  }[] | `[]` |
| `forcedArgs` | `Partial`<`RunArgs`\> | `{}` |
| `parser` | `ArgumentParser` | `null` |

#### Returns

`Promise`<`RunArgs`\>

#### Defined in

[lib/cli/runNopeBackend.ts:96](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/cli/runNopeBackend.ts#L96)

___

### runNopeBackend

▸ **runNopeBackend**(`_args?`): `Promise`<[`INopePackageLoader`](../wiki/types.nope.INopePackageLoader)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `_args` | `Partial`<`RunArgs`\> |

#### Returns

`Promise`<[`INopePackageLoader`](../wiki/types.nope.INopePackageLoader)\>

#### Defined in

[lib/cli/runNopeBackend.ts:268](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/cli/runNopeBackend.ts#L268)
