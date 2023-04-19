# Namespace: helpers

**`Author`**

Martin Karkowski

**`Email`**

m.karkowski@zema.de

# Helper Library containing different helpers, to simplify some elements.

## Table of contents

### References

- [FOLDER\_SPLIT](../wiki/helpers#folder_split)
- [IChoice](../wiki/helpers#ichoice)
- [ICliMenu](../wiki/helpers#iclimenu)
- [LazyConstructor](../wiki/helpers#lazyconstructor)
- [LimitedList](../wiki/helpers#limitedlist)
- [MULTI\_LEVEL\_WILDCARD](../wiki/helpers#multi_level_wildcard)
- [ParallelPriorityTaskQueue](../wiki/helpers#parallelprioritytaskqueue)
- [PriorityList](../wiki/helpers#prioritylist)
- [RUNNINGINLINUX](../wiki/helpers#runninginlinux)
- [RUNNINGINNODE](../wiki/helpers#runninginnode)
- [RUNNINGINWINDOWS](../wiki/helpers#runninginwindows)
- [SEPARATOR](../wiki/helpers#separator)
- [SINGLE\_LEVEL\_WILDCARD](../wiki/helpers#single_level_wildcard)
- [SPLITCHAR](../wiki/helpers#splitchar)
- [TLimitedOptions](../wiki/helpers#tlimitedoptions)
- [TMenuDefinition](../wiki/helpers#tmenudefinition)
- [TPathCompareResult](../wiki/helpers#tpathcompareresult)
- [TSubjectOptions](../wiki/helpers#tsubjectoptions)
- [TcomparePatternAndPathFunc](../wiki/helpers#tcomparepatternandpathfunc)
- [\_extractArgumentsPartFromFunction](../wiki/helpers#_extractargumentspartfromfunction)
- [arraysEqual](../wiki/helpers#arraysequal)
- [avgOfArray](../wiki/helpers#avgofarray)
- [callDirect](../wiki/helpers#calldirect)
- [callImmediate](../wiki/helpers#callimmediate)
- [camelize](../wiki/helpers#camelize)
- [capitalizeFirstLetter](../wiki/helpers#capitalizefirstletter)
- [comparePatternAndPath](../wiki/helpers#comparepatternandpath)
- [containsWildcards](../wiki/helpers#containswildcards)
- [convertData](../wiki/helpers#convertdata)
- [copy](../wiki/helpers#copy)
- [countAllArguments](../wiki/helpers#countallarguments)
- [countArguments](../wiki/helpers#countarguments)
- [countElements](../wiki/helpers#countelements)
- [createFile](../wiki/helpers#createfile)
- [createInteractiveMenu](../wiki/helpers#createinteractivemenu)
- [createPath](../wiki/helpers#createpath)
- [deepAssign](../wiki/helpers#deepassign)
- [deepClone](../wiki/helpers#deepclone)
- [deepEqual](../wiki/helpers#deepequal)
- [deflattenObject](../wiki/helpers#deflattenobject)
- [deletePath](../wiki/helpers#deletepath)
- [determineDifference](../wiki/helpers#determinedifference)
- [difference](../wiki/helpers#difference)
- [dynamicSort](../wiki/helpers#dynamicsort)
- [elementInArray](../wiki/helpers#elementinarray)
- [exists](../wiki/helpers#exists)
- [extractListElement](../wiki/helpers#extractlistelement)
- [fillOptionalArguments](../wiki/helpers#filloptionalarguments)
- [flattenDeep](../wiki/helpers#flattendeep)
- [flattenObject](../wiki/helpers#flattenobject)
- [flattenObjectType](../wiki/helpers#flattenobjecttype)
- [flattenSchema](../wiki/helpers#flattenschema)
- [generateHash](../wiki/helpers#generatehash)
- [generateId](../wiki/helpers#generateid)
- [generateResult](../wiki/helpers#generateresult)
- [getElement](../wiki/helpers#getelement)
- [getEmitterPath](../wiki/helpers#getemitterpath)
- [getLimitedOptions](../wiki/helpers#getlimitedoptions)
- [getMethodPath](../wiki/helpers#getmethodpath)
- [getPropertyPath](../wiki/helpers#getpropertypath)
- [getSingleton](../wiki/helpers#getsingleton)
- [getSubject](../wiki/helpers#getsubject)
- [getType](../wiki/helpers#gettype)
- [insert](../wiki/helpers#insert)
- [insertNewLines](../wiki/helpers#insertnewlines)
- [isAsyncFunction](../wiki/helpers#isasyncfunction)
- [isEmitterPathCorrect](../wiki/helpers#isemitterpathcorrect)
- [isFloat](../wiki/helpers#isfloat)
- [isInt](../wiki/helpers#isint)
- [isJsonSchema](../wiki/helpers#isjsonschema)
- [isMethodPathCorrect](../wiki/helpers#ismethodpathcorrect)
- [isObject](../wiki/helpers#isobject)
- [isObjectOrArray](../wiki/helpers#isobjectorarray)
- [isPropertyPathCorrect](../wiki/helpers#ispropertypathcorrect)
- [keepPropertiesOfObject](../wiki/helpers#keeppropertiesofobject)
- [limitString](../wiki/helpers#limitstring)
- [limitedCalls](../wiki/helpers#limitedcalls)
- [limitedPush](../wiki/helpers#limitedpush)
- [listFiles](../wiki/helpers#listfiles)
- [listFolders](../wiki/helpers#listfolders)
- [maxOfArray](../wiki/helpers#maxofarray)
- [minOfArray](../wiki/helpers#minofarray)
- [nestSchema](../wiki/helpers#nestschema)
- [objectToMap](../wiki/helpers#objecttomap)
- [padString](../wiki/helpers#padstring)
- [parse](../wiki/helpers#parse)
- [parseFunctionToJsonSchema](../wiki/helpers#parsefunctiontojsonschema)
- [parseWithFunctions](../wiki/helpers#parsewithfunctions)
- [patternIsValid](../wiki/helpers#patternisvalid)
- [recursiveForEach](../wiki/helpers#recursiveforeach)
- [reduceSchema](../wiki/helpers#reduceschema)
- [relativePath](../wiki/helpers#relativepath)
- [replaceAll](../wiki/helpers#replaceall)
- [rgetattr](../wiki/helpers#rgetattr)
- [rqueryAttr](../wiki/helpers#rqueryattr)
- [rsetattr](../wiki/helpers#rsetattr)
- [schemaGetDefinition](../wiki/helpers#schemagetdefinition)
- [sleep](../wiki/helpers#sleep)
- [stringify](../wiki/helpers#stringify)
- [stringifyWithFunctions](../wiki/helpers#stringifywithfunctions)
- [toSet](../wiki/helpers#toset)
- [underscore](../wiki/helpers#underscore)
- [union](../wiki/helpers#union)
- [varifyString](../wiki/helpers#varifystring)
- [waitFor](../wiki/helpers#waitfor)
- [zipArrays](../wiki/helpers#ziparrays)

### Namespaces

- [arrays](../wiki/helpers.arrays)
- [async](../wiki/helpers.async)
- [cli](../wiki/helpers.cli)
- [descriptors](../wiki/helpers.descriptors)
- [dispatcherPathes](../wiki/helpers.dispatcherPathes)
- [files](../wiki/helpers.files)
- [functions](../wiki/helpers.functions)
- [hashs](../wiki/helpers.hashs)
- [ids](../wiki/helpers.ids)
- [json](../wiki/helpers.json)
- [lazy](../wiki/helpers.lazy)
- [limit](../wiki/helpers.limit)
- [lists](../wiki/helpers.lists)
- [objects](../wiki/helpers.objects)
- [pathes](../wiki/helpers.pathes)
- [runtime](../wiki/helpers.runtime)
- [schema](../wiki/helpers.schema)
- [sets](../wiki/helpers.sets)
- [singletons](../wiki/helpers.singletons)
- [strings](../wiki/helpers.strings)
- [subject](../wiki/helpers.subject)
- [taskQueues](../wiki/helpers.taskQueues)

### Functions

- [forceGarbageCollection](../wiki/helpers#forcegarbagecollection)
- [registerGarbageCallback](../wiki/helpers#registergarbagecallback)

## References

### FOLDER\_SPLIT

Re-exports [FOLDER_SPLIT](../wiki/helpers.files#folder_split)

___

### IChoice

Re-exports [IChoice](../wiki/helpers.cli.IChoice)

___

### ICliMenu

Re-exports [ICliMenu](../wiki/helpers.cli.ICliMenu)

___

### LazyConstructor

Re-exports [LazyConstructor](../wiki/helpers.lazy.LazyConstructor)

___

### LimitedList

Re-exports [LimitedList](../wiki/helpers.lists.LimitedList)

___

### MULTI\_LEVEL\_WILDCARD

Re-exports [MULTI_LEVEL_WILDCARD](../wiki/helpers.pathes#multi_level_wildcard)

___

### ParallelPriorityTaskQueue

Re-exports [ParallelPriorityTaskQueue](../wiki/helpers.taskQueues.ParallelPriorityTaskQueue)

___

### PriorityList

Re-exports [PriorityList](../wiki/helpers.lists.PriorityList)

___

### RUNNINGINLINUX

Re-exports [RUNNINGINLINUX](../wiki/helpers.runtime#runninginlinux)

___

### RUNNINGINNODE

Re-exports [RUNNINGINNODE](../wiki/helpers.runtime#runninginnode)

___

### RUNNINGINWINDOWS

Re-exports [RUNNINGINWINDOWS](../wiki/helpers.runtime#runninginwindows)

___

### SEPARATOR

Re-exports [SEPARATOR](../wiki/helpers.pathes#separator)

___

### SINGLE\_LEVEL\_WILDCARD

Re-exports [SINGLE_LEVEL_WILDCARD](../wiki/helpers.pathes#single_level_wildcard)

___

### SPLITCHAR

Re-exports [SPLITCHAR](../wiki/helpers.objects#splitchar)

___

### TLimitedOptions

Re-exports [TLimitedOptions](../wiki/helpers.limit#tlimitedoptions)

___

### TMenuDefinition

Re-exports [TMenuDefinition](../wiki/helpers.cli#tmenudefinition)

___

### TPathCompareResult

Re-exports [TPathCompareResult](../wiki/helpers.pathes.TPathCompareResult)

___

### TSubjectOptions

Re-exports [TSubjectOptions](../wiki/helpers.subject.TSubjectOptions)

___

### TcomparePatternAndPathFunc

Re-exports [TcomparePatternAndPathFunc](../wiki/helpers.pathes#tcomparepatternandpathfunc)

___

### \_extractArgumentsPartFromFunction

Re-exports [_extractArgumentsPartFromFunction](../wiki/helpers.functions#_extractargumentspartfromfunction)

___

### arraysEqual

Re-exports [arraysEqual](../wiki/helpers.arrays#arraysequal)

___

### avgOfArray

Re-exports [avgOfArray](../wiki/helpers.arrays#avgofarray)

___

### callDirect

Re-exports [callDirect](../wiki/helpers.runtime#calldirect)

___

### callImmediate

Re-exports [callImmediate](../wiki/helpers.runtime#callimmediate)

___

### camelize

Re-exports [camelize](../wiki/helpers.strings#camelize)

___

### capitalizeFirstLetter

Re-exports [capitalizeFirstLetter](../wiki/helpers.strings#capitalizefirstletter)

___

### comparePatternAndPath

Re-exports [comparePatternAndPath](../wiki/helpers.pathes#comparepatternandpath)

___

### containsWildcards

Re-exports [containsWildcards](../wiki/helpers.pathes#containswildcards)

___

### convertData

Re-exports [convertData](../wiki/helpers.objects#convertdata)

___

### copy

Re-exports [copy](../wiki/helpers.objects#copy)

___

### countAllArguments

Re-exports [countAllArguments](../wiki/helpers.functions#countallarguments)

___

### countArguments

Re-exports [countArguments](../wiki/helpers.functions#countarguments)

___

### countElements

Re-exports [countElements](../wiki/helpers.arrays#countelements)

___

### createFile

Re-exports [createFile](../wiki/helpers.files#createfile)

___

### createInteractiveMenu

Re-exports [createInteractiveMenu](../wiki/helpers.cli#createinteractivemenu)

___

### createPath

Re-exports [createPath](../wiki/helpers.files#createpath)

___

### deepAssign

Re-exports [deepAssign](../wiki/helpers.objects#deepassign)

___

### deepClone

Re-exports [deepClone](../wiki/helpers.objects#deepclone)

___

### deepEqual

Re-exports [deepEqual](../wiki/helpers.objects#deepequal)

___

### deflattenObject

Re-exports [deflattenObject](../wiki/helpers.objects#deflattenobject)

___

### deletePath

Re-exports [deletePath](../wiki/helpers.files#deletepath)

___

### determineDifference

Re-exports [determineDifference](../wiki/helpers.sets#determinedifference)

___

### difference

Re-exports [difference](../wiki/helpers.sets#difference)

___

### dynamicSort

Re-exports [dynamicSort](../wiki/helpers.arrays#dynamicsort)

___

### elementInArray

Re-exports [elementInArray](../wiki/helpers.arrays#elementinarray)

___

### exists

Re-exports [exists](../wiki/helpers.files#exists)

___

### extractListElement

Re-exports [extractListElement](../wiki/helpers.arrays#extractlistelement)

___

### fillOptionalArguments

Re-exports [fillOptionalArguments](../wiki/helpers.functions#filloptionalarguments)

___

### flattenDeep

Re-exports [flattenDeep](../wiki/helpers.arrays#flattendeep)

___

### flattenObject

Re-exports [flattenObject](../wiki/helpers.objects#flattenobject)

___

### flattenObjectType

Re-exports [flattenObjectType](../wiki/helpers.objects#flattenobjecttype)

___

### flattenSchema

Re-exports [flattenSchema](../wiki/helpers.schema#flattenschema)

___

### generateHash

Re-exports [generateHash](../wiki/helpers.hashs#generatehash)

___

### generateId

Re-exports [generateId](../wiki/helpers.ids#generateid)

___

### generateResult

Re-exports [generateResult](../wiki/helpers.pathes#generateresult)

___

### getElement

Re-exports [getElement](../wiki/helpers.arrays#getelement)

___

### getEmitterPath

Re-exports [getEmitterPath](../wiki/helpers.dispatcherPathes#getemitterpath)

___

### getLimitedOptions

Re-exports [getLimitedOptions](../wiki/helpers.limit#getlimitedoptions)

___

### getMethodPath

Re-exports [getMethodPath](../wiki/helpers.dispatcherPathes#getmethodpath)

___

### getPropertyPath

Re-exports [getPropertyPath](../wiki/helpers.dispatcherPathes#getpropertypath)

___

### getSingleton

Re-exports [getSingleton](../wiki/helpers.singletons#getsingleton)

___

### getSubject

Re-exports [getSubject](../wiki/helpers.subject#getsubject)

___

### getType

Re-exports [getType](../wiki/helpers.objects#gettype)

___

### insert

Re-exports [insert](../wiki/helpers.strings#insert)

___

### insertNewLines

Re-exports [insertNewLines](../wiki/helpers.strings#insertnewlines)

___

### isAsyncFunction

Re-exports [isAsyncFunction](../wiki/helpers.async#isasyncfunction)

___

### isEmitterPathCorrect

Re-exports [isEmitterPathCorrect](../wiki/helpers.dispatcherPathes#isemitterpathcorrect)

___

### isFloat

Re-exports [isFloat](../wiki/helpers.objects#isfloat)

___

### isInt

Re-exports [isInt](../wiki/helpers.objects#isint)

___

### isJsonSchema

Re-exports [isJsonSchema](../wiki/helpers.schema#isjsonschema)

___

### isMethodPathCorrect

Re-exports [isMethodPathCorrect](../wiki/helpers.dispatcherPathes#ismethodpathcorrect)

___

### isObject

Re-exports [isObject](../wiki/helpers.objects#isobject)

___

### isObjectOrArray

Re-exports [isObjectOrArray](../wiki/helpers.objects#isobjectorarray)

___

### isPropertyPathCorrect

Re-exports [isPropertyPathCorrect](../wiki/helpers.dispatcherPathes#ispropertypathcorrect)

___

### keepPropertiesOfObject

Re-exports [keepPropertiesOfObject](../wiki/helpers.objects#keeppropertiesofobject)

___

### limitString

Re-exports [limitString](../wiki/helpers.strings#limitstring)

___

### limitedCalls

Re-exports [limitedCalls](../wiki/helpers.limit#limitedcalls)

___

### limitedPush

Re-exports [limitedPush](../wiki/helpers.arrays#limitedpush)

___

### listFiles

Re-exports [listFiles](../wiki/helpers.files#listfiles)

___

### listFolders

Re-exports [listFolders](../wiki/helpers.files#listfolders)

___

### maxOfArray

Re-exports [maxOfArray](../wiki/helpers.arrays#maxofarray)

___

### minOfArray

Re-exports [minOfArray](../wiki/helpers.arrays#minofarray)

___

### nestSchema

Re-exports [nestSchema](../wiki/helpers.schema#nestschema)

___

### objectToMap

Re-exports [objectToMap](../wiki/helpers.objects#objecttomap)

___

### padString

Re-exports [padString](../wiki/helpers.strings#padstring)

___

### parse

Re-exports [parse](../wiki/helpers.json#parse)

___

### parseFunctionToJsonSchema

Re-exports [parseFunctionToJsonSchema](../wiki/helpers.descriptors#parsefunctiontojsonschema)

___

### parseWithFunctions

Re-exports [parseWithFunctions](../wiki/helpers.json#parsewithfunctions)

___

### patternIsValid

Re-exports [patternIsValid](../wiki/helpers.pathes#patternisvalid)

___

### recursiveForEach

Re-exports [recursiveForEach](../wiki/helpers.objects#recursiveforeach)

___

### reduceSchema

Re-exports [reduceSchema](../wiki/helpers.schema#reduceschema)

___

### relativePath

Re-exports [relativePath](../wiki/helpers.files#relativepath)

___

### replaceAll

Re-exports [replaceAll](../wiki/helpers.strings#replaceall)

___

### rgetattr

Re-exports [rgetattr](../wiki/helpers.objects#rgetattr)

___

### rqueryAttr

Re-exports [rqueryAttr](../wiki/helpers.objects#rqueryattr)

___

### rsetattr

Re-exports [rsetattr](../wiki/helpers.objects#rsetattr)

___

### schemaGetDefinition

Re-exports [schemaGetDefinition](../wiki/helpers.schema#schemagetdefinition)

___

### sleep

Re-exports [sleep](../wiki/helpers.async#sleep)

___

### stringify

Re-exports [stringify](../wiki/helpers.json#stringify)

___

### stringifyWithFunctions

Re-exports [stringifyWithFunctions](../wiki/helpers.json#stringifywithfunctions)

___

### toSet

Re-exports [toSet](../wiki/helpers.arrays#toset)

___

### underscore

Re-exports [underscore](../wiki/helpers.strings#underscore)

___

### union

Re-exports [union](../wiki/helpers.sets#union)

___

### varifyString

Re-exports [varifyString](../wiki/helpers.strings#varifystring)

___

### waitFor

Re-exports [waitFor](../wiki/helpers.async#waitfor)

___

### zipArrays

Re-exports [zipArrays](../wiki/helpers.arrays#ziparrays)

## Functions

### forceGarbageCollection

▸ **forceGarbageCollection**(): `void`

Helper trying to call the carbage collection.
- Wont raise an exception, if the gc is not available.
- it isn't shure that the gc will be called.

#### Returns

`void`

#### Defined in

[lib/helpers/gc.ts:18](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/gc.ts#L18)

___

### registerGarbageCallback

▸ **registerGarbageCallback**(`item`, `callback`): `void`

Helper to register a callback which will be called, if the item is getting remove by the gc.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `item` | `any` | The item to be collected by the gc. |
| `callback` | (...`args`: `any`[]) => `any` | The callback to call. |

#### Returns

`void`

#### Defined in

[lib/helpers/gc.ts:44](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/gc.ts#L44)
