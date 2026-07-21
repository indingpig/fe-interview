# Vue 2.x 原理面试题

---

## Q1：Vue 2.x 的响应式原理是什么？

### 回答

本质是通过 `Object.defineProperty` 做**数据劫持**，然后通过**发布-订阅模式**，由 `Observer`、`Dep`、`Watcher` 三个角色协作完成。

| 角色 | 职责 |
|------|------|
| **Observer** | 把数据变成可观测的，遍历 data 用 `defineProperty` 转成 getter/setter |
| **Dep** | 订阅中心（依赖收集器），每个属性闭包里藏一个 dep，存着一堆 watcher |
| **Watcher** | 负责干活的，比如渲染 watcher 负责更新视图 |

### 完整流程

1. **数据劫持** — `new Vue` 时，Observer 遍历 data，用 `defineProperty` 把每个属性转成 getter/setter，同时闭包里生成一个 dep 实例。

2. **依赖收集** — 模板编译成渲染函数后，创建渲染 watcher。watcher 创建时把自己放到 `Dep.target` 上，然后执行渲染函数。渲染函数读到 data 属性，触发 getter → getter 调用 `dep.depend()`，把当前 watcher 收入 `subs` 数组。收完后 `Dep.target` 恢复为 null。

3. **派发更新** — 修改 data 属性，触发 setter → 调用 `dep.notify()`，遍历 `subs`，通知每个 watcher 调用 `update()`。

4. **异步批量更新** — 更新不是立刻操作 DOM，而是把 watcher 放入更新队列，通过 `nextTick`（`Promise.then` 微任务）在当前同步代码执行完后，依次执行队列中的 watcher，重新执行渲染函数更新 DOM。

---

## Q2：Vue 2 为什么不能检测数组和对象属性的变化？

### 回答

- **数组**：`defineProperty` 无法劫持索引和 `length`。Vue 2 重写了 7 个变异方法（`push`、`pop`、`shift`、`unshift`、`splice`、`sort`、`reverse`），在调用原方法后手动派发更新，并对新增元素走一遍 Observer。所以**通过索引修改**或**修改 length** 无法触发响应式。

- **新增对象属性**：初始化时没定义的属性没有 getter/setter，同样无法触发响应式，需要通过 `$set` 手动处理。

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

> - Dep 有几个？
> - Watcher 有几个？
> - 修改一次 name，会通知几个 Watcher？
> - 为什么？

### 回答

| 问题 | 答案 |
|------|------|
| Dep 有几个？ | **2 个**（name 一个，age 一个） |
| Watcher 有几个？ | **1 个**（组件的渲染 watcher） |
| 修改 name 通知几个 Watcher？ | **1 个** |

**原因**：每个属性一个 Dep，每个组件一个渲染 Watcher（这里没有其他 watcher）。修改 name 时，它的 Dep 只通知订阅了它的那一个渲染 Watcher，**不管模板里用了多少次**。

---

## Q4：为什么每个属性要独立一个 Dep？

### 回答

每个属性独立一个 Dep，是为了实现**精确到属性级别**的依赖追踪和更新，做到**最小颗粒度更新**，避免不必要的计算和渲染。

如果整个 data 只有一个 Dep，那么**任意属性改变，所有 watcher 都会收到通知**，不管这个 watcher 是否依赖了那个属性——造成大量无效更新。

---

## Q5：为什么要有 Watcher？直接 setter → 更新 DOM 不行吗？

### 回答

**1. 解耦平台** — watcher 执行的是虚拟 DOM 的更新，SSR 下不需要 DOM 操作，可以直接生成字符串。数据层不关心渲染平台。

**2. 统一管理** — 模板渲染不是唯一要响应数据变化的东西，还有 `computed`、`watch` 等。如果直接在 setter 里编写这些逻辑，代码会非常混乱。Watcher 把它们统一抽象。

**3. 异步批量更新** — 如果每次都 setter → 直接更新 DOM，多次修改会造成多次渲染浪费。Watcher 通过 `nextTick` 在下个微任务批量处理，同时去重，最终只执行一次渲染。

> **总结**：Watcher 把「数据变了要干什么」从数据本身剥离——数据只负责通知，Watcher 负责以最合适的时机和方式（**异步、批量、可复用**）执行任务。它解决了**平台耦合、性能、扩展性**三大问题，是响应式系统从「能用」走向「好用」的关键抽象。

---

## Q6：连续修改三次数据，为什么页面只更新一次？

### 题目

```js
this.name = 'A'
this.name = 'B'
this.name = 'C'
```

> 为什么页面只更新一次？Vue 是怎么做到的？
> 请说明：更新队列（queue）、去重（dedupe）、scheduler（调度器）、flushSchedulerQueue。

### 回答

Vue 更新 DOM 是**异步 + 批量**处理的：

1. 同步修改三次数据，每次都触发 setter → `dep.notify()` → watcher 调用 `update()`。
2. `update()` 不会立刻执行渲染，而是把 watcher 推入一个**更新队列（queue）**。
3. 队列有**去重（dedupe）**机制——同一个 watcher 只会被加入一次（比如渲染 watcher 只有一个 `id`）。
4. 然后通过 **scheduler（调度器）** 调用 `nextTick`，把一个 `flushSchedulerQueue`（清空队列函数）推入微任务。
5. 等当前同步代码**全部跑完**，微任务队列开始执行，`flushSchedulerQueue` 遍历所有 watcher 并执行渲染。

最终页面只更新了一次——三次 `name` 的赋值只触发了最后一次的值 `'C'` 的渲染。
