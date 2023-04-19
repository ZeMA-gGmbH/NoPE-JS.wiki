# Class: ParallelPriorityTaskQueue

[helpers](../wiki/helpers).[taskQueues](../wiki/helpers.taskQueues).ParallelPriorityTaskQueue

A Task-Queue. This could be used to make parallel
Request run sequentially. For Instance during
Saving and Reading Vars to achive a consistent set
of Data.

Usage:

```typescript
 // Create a Queue
 const _queue = new PriorityTaskQueue();
 // Create a Function
 const _func = (_input: string, _cb) => {
     console.log("Hallo ", _input)
     _cb(null, null);
 }

const promises = [
 _queue.execute(_func, ['Welt priority=0'],0),
 _queue.execute(_func, ['Welt priority=1'],1),
 _queue.execute(_func, ['Welt priority=2'],2) *
];

// => Hallo Welt priority=0 <- Startet directly.
// => Hallo Welt priority=2 <- Startet because it has the highest priority.
// => Hallo Welt priority=1
```

**`Export`**

## Table of contents

### Constructors

- [constructor](../wiki/helpers.taskQueues.ParallelPriorityTaskQueue#constructor)

### Properties

- [maxParallel](../wiki/helpers.taskQueues.ParallelPriorityTaskQueue#maxparallel)
- [usePriority](../wiki/helpers.taskQueues.ParallelPriorityTaskQueue#usepriority)

### Accessors

- [length](../wiki/helpers.taskQueues.ParallelPriorityTaskQueue#length)

### Methods

- [execute](../wiki/helpers.taskQueues.ParallelPriorityTaskQueue#execute)

## Constructors

### constructor

• **new ParallelPriorityTaskQueue**()

## Properties

### maxParallel

• **maxParallel**: `number` = `1`

#### Defined in

[lib/helpers/taskQueue.ts:47](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/taskQueue.ts#L47)

___

### usePriority

• **usePriority**: `boolean` = `true`

#### Defined in

[lib/helpers/taskQueue.ts:48](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/taskQueue.ts#L48)

## Accessors

### length

• `get` **length**(): `number`

#### Returns

`number`

#### Defined in

[lib/helpers/taskQueue.ts:162](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/taskQueue.ts#L162)

## Methods

### execute

▸ **execute**<`T`\>(`func`, `args`, `priority?`, `cancel?`): [`NopePromise`](../wiki/promises.NopePromise)<`T`, `any`\>

Executes the given Task. If now Task is running it is executed immediatelly,
otherwise it is pushed in the queue and call if the other tasks are call.

**`Memberof`**

TaskQeue

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `func` | (...`args`: `any`[]) => `T` \| `Promise`<`T`\> | `undefined` |
| `args` | `any`[] | `undefined` |
| `priority` | `number` | `0` |
| `cancel` | () => `void` | `undefined` |

#### Returns

[`NopePromise`](../wiki/promises.NopePromise)<`T`, `any`\>

#### Defined in

[lib/helpers/taskQueue.ts:59](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/taskQueue.ts#L59)
