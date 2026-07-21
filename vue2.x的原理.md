# Vue 2.x 原理面试题

---

## Q1：Vue 2.x 的响应式原理是什么？

### 📖 书面版

本质是通过 `Object.defineProperty` 做**数据劫持**，然后通过**发布-订阅模式**，由 `Observer`、`Dep`、`Watcher` 三个角色协作完成。

| 角色 | 职责 |
|------|------|
| **Observer** | 把数据变成可观测的，遍历 data 用 `defineProperty` 转成 getter/setter |
| **Dep** | 订阅中心（依赖收集器），每个属性闭包里藏一个 dep，存着一堆 watcher |
| **Watcher** | 负责干活的，比如渲染 watcher 负责更新视图 |

**完整流程：**

1. **数据劫持** — `new Vue` 时，Observer 遍历 data，用 `defineProperty` 把每个属性转成 getter/setter，同时闭包里生成一个 dep 实例。

2. **依赖收集** — 模板编译成渲染函数后，创建渲染 watcher。watcher 创建时把自己放到 `Dep.target` 上，然后执行渲染函数。渲染函数读到 data 属性，触发 getter → getter 调用 `dep.depend()`，把当前 watcher 收入 `subs` 数组。收完后 `Dep.target` 恢复为 null。

3. **派发更新** — 修改 data 属性，触发 setter → 调用 `dep.notify()`，遍历 `subs`，通知每个 watcher 调用 `update()`。

4. **异步批量更新** — 更新不是立刻操作 DOM，而是把 watcher 放入更新队列，通过 `nextTick`（`Promise.then` 微任务）在当前同步代码执行完后，依次执行队列中的 watcher，重新执行渲染函数更新 DOM。

### 💬 白话版

Vue 2 的响应式说白了就是三个角色配合：**Observer 管盯梢、Dep 管联络、Watcher 管干活**。

Observer 把 data 里每个属性都装上 getter/setter，等于给每个属性装了个"监控"，同时每个属性身后偷偷藏了个 Dep，像个微信群。

模板编译成渲染函数后，创建一个渲染 Watcher。这个 Watcher 一出生就自告奋勇把自己挂到全局 `Dep.target` 上，然后去执行渲染函数。渲染函数一读 data 里的属性，就触发了 getter——getter 顺手把这个 Watcher 拉进自己的 Dep 群里（`dep.depend()`）。拉完人，`Dep.target` 恢复成 null。这就叫**依赖收集**。

后面你改了 data，触发 setter，setter 发现值变了，就让 Dep 在群里发通知（`dep.notify()`），群里的 Watcher 收到通知准备干活。

但 Watcher 不是立刻去更新 DOM，而是先排队——放进一个更新队列，然后通过 `nextTick`（用 Promise.then 这种微任务），等当前所有同步代码跑完之后，再一次性把队列里的 Watcher 都执行了，重新跑渲染函数更新 DOM。这样不会改一次就渲染一次，省性能。

---

## Q2：Vue 2 为什么不能检测数组和对象属性的变化？

### 📖 书面版

- **数组**：`defineProperty` 无法劫持索引和 `length`。Vue 2 重写了 7 个变异方法（`push`、`pop`、`shift`、`unshift`、`splice`、`sort`、`reverse`），在调用原方法后手动派发更新，并对新增元素走一遍 Observer。所以**通过索引修改**或**修改 length** 无法触发响应式。

- **新增对象属性**：初始化时没定义的属性没有 getter/setter，同样无法触发响应式，需要通过 `$set` 手动处理。

### 💬 白话版

`defineProperty` 这个 API 本身就有局限——它劫持不了数组的索引和 length。所以 Vue 2 对数组做了特殊处理，把 `push`、`pop`、`shift`、`unshift`、`splice`、`sort`、`reverse` 这 7 个方法给重写了。你调这些方法的时候，Vue 先执行原来的逻辑，然后自己手动触发更新，对新增的元素再走一遍 Observer。但如果你是 `arr[0] = 'xxx'` 这样通过索引改，或者直接改 `arr.length = 0`，Vue 就管不着了，不会触发更新。

对象也一样——只有 `new Vue` 时 data 里定义好的属性才有 getter/setter，后面动态追加的属性就是"黑户"，没有响应式。得用 `$set` 给它补办一个。

---

## Q3：Dep 和 Watcher 的数量题

### 题目

```html
<div>{{ name }}</div>
<div>{{ name }}</div>
<div>{{ age }}</div>
```

```js
data() {
  return {
    name: 'Tom',
    age: 18
  }
}
```

### 📖 书面版

| 问题 | 答案 |
|------|------|
| Dep 有几个？ | **2 个**（name 一个，age 一个） |
| Watcher 有几个？ | **1 个**（组件的渲染 watcher） |
| 修改 name 通知几个 Watcher？ | **1 个** |

**原因**：每个属性一个 Dep，每个组件一个渲染 Watcher（这里没有其他 watcher）。修改 name 时，它的 Dep 只通知订阅了它的那一个渲染 Watcher，**不管模板里用了多少次**。

### 💬 白话版

这道题考的就是「属性和 Dep 一对一、组件和渲染 Watcher 一对一」这个关系。

- **Dep 有 2 个**：data 里有两个属性 name 和 age，每个属性一个 Dep。
- **Watcher 只有 1 个**：就是这个组件的渲染 Watcher，没有 computed、没有 watch，所以只有一个。
- **修改 name 通知 1 个 Watcher**：name 的 Dep 群里只有这一个渲染 Watcher，所以就通知它一个。模板里写了两次 `{{ name }}` 也没关系——Dep 只管这个 Watcher 进没进群，不管它读了自己多少次。

---

## Q4：为什么每个属性要独立一个 Dep？

### 📖 书面版

每个属性独立一个 Dep，是为了实现**精确到属性级别**的依赖追踪和更新，做到**最小颗粒度更新**，避免不必要的计算和渲染。

如果整个 data 只有一个 Dep，那么**任意属性改变，所有 watcher 都会收到通知**，不管这个 watcher 是否依赖了那个属性——造成大量无效更新。

### 💬 白话版

你想想，如果整个 data 只有一个 Dep，那就相当于全公司只有一个大群——你改个 age，name 相关的 watcher 也收到通知，这不就乱套了嘛。

每个属性单独一个 Dep，等于每个属性都有自己的小群，谁关心我谁加进来。这样 name 变了只通知关心 name 的人，age 变了只通知关心 age 的人，精准投放，不浪费。这就是**最小颗粒度更新**。

---

## Q5：为什么要有 Watcher？直接 setter → 更新 DOM 不行吗？

### 📖 书面版

**1. 解耦平台** — watcher 执行的是虚拟 DOM 的更新，SSR 下不需要 DOM 操作，可以直接生成字符串。数据层不关心渲染平台。

**2. 统一管理** — 模板渲染不是唯一要响应数据变化的东西，还有 `computed`、`watch` 等。如果直接在 setter 里编写这些逻辑，代码会非常混乱。Watcher 把它们统一抽象。

**3. 异步批量更新** — 如果每次都 setter → 直接更新 DOM，多次修改会造成多次渲染浪费。Watcher 通过 `nextTick` 在下个微任务批量处理，同时去重，最终只执行一次渲染。

> **总结**：Watcher 把「数据变了要干什么」从数据本身剥离——数据只负责通知，Watcher 负责以最合适的时机和方式（**异步、批量、可复用**）执行任务。它解决了**平台耦合、性能、扩展性**三大问题，是响应式系统从「能用」走向「好用」的关键抽象。

### 💬 白话版

如果直接在 setter 里更新 DOM，代码会变成一锅粥。你想，除了模板渲染，还有 `computed` 要重新算、`watch` 要触发回调——全写在 setter 里，这代码还能看吗？

Watcher 就是把「数据变了后要干啥」这件事抽出来，让数据只管通知，Watcher 管执行。这样做有三个好处：

1. **解耦**：浏览器里 Watcher 更新 DOM，SSR 里同样的 Watcher 直接生成字符串就行，数据层不用变。
2. **统一入口**：不管是渲染、computed 还是 watch，都是同一种 Watcher 机制，好管理。
3. **批量更新**：你连续改三次 name，Watcher 不会傻傻地更新三次 DOM，而是排队 + 去重 + 批量执行，最终只渲染一次。性能拉满。

---

## Q6：连续修改三次数据，为什么页面只更新一次？

### 题目

```js
this.name = 'A'
this.name = 'B'
this.name = 'C'
```

### 📖 书面版

Vue 更新 DOM 是**异步 + 批量**处理的：

1. 同步修改三次数据，每次都触发 setter → `dep.notify()` → watcher 调用 `update()`。
2. `update()` 不会立刻执行渲染，而是把 watcher 推入一个**更新队列（queue）**。
3. 队列有**去重（dedupe）**机制——同一个 watcher 只会被加入一次（比如渲染 watcher 只有一个 `id`）。
4. 然后通过 **scheduler（调度器）** 调用 `nextTick`，把一个 `flushSchedulerQueue`（清空队列函数）推入微任务。
5. 等当前同步代码**全部跑完**，微任务队列开始执行，`flushSchedulerQueue` 遍历所有 watcher 并执行渲染。

最终页面只更新了一次——三次 `name` 的赋值只触发了最后一次的值 `'C'` 的渲染。

### 💬 白话版

你连续写三行 `this.name = 'A'`、`'B'`、`'C'`，这三行是同步代码，一口气跑完的。

每改一次，setter 都会通知 Watcher：「嘿，name 变了！」Watcher 收到后不是立刻就干活，而是先把自己放进一个**更新队列**里。这个队列有个**去重机制**——同一个 Watcher 只会放一次，不会重复排队。

然后调度器通过 `nextTick` 把一个「清空队列」的函数丢进微任务（Promise.then）。等三行同步代码全部跑完，微任务才执行，这时候队列里只有一个渲染 Watcher，一次性把 DOM 更新成 `'C'`。

所以页面上你只看到最终结果 `'C'`，中间 `'A'` 和 `'B'` 的渲染直接被跳过了。这就是 Vue 的**异步批量更新**。
