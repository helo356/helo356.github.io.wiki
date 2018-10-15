`入口文件`： core/instance/state.js 流程：

1.通过 this.msg = xxx 来修改 msg 的值，他被 observer 监听，因此 observer 可以知道这个更新的发生

2.Observer 中有一个 dep 记录了依赖，他会调用 dep.notify 来通知那些订阅者

3.dep.subs 就保存了订阅者（watcher实例），会调用他们的 update方法

4.调用了 watcher.update 方法，经过几次调用后最终会在 nextTick 的时候更新 this.value的值

举例：

```javascript
addDep (dep: Dep) {
    const id = dep.id
    if (!this.newDepIds.has(id)) {
      this.newDepIds.add(id)
      this.newDeps.push(dep)
      if (!this.depIds.has(id)) {
        dep.addSub(this)
      }
    }
  }
```

当执行addDep时，会把dep存起来，这里初始化两个数组的原因就是去重。

第一种情况：

```javascript
upMsg(){
  return this.msg+this.msg;
}
```

取this.msg时会触发两次getter函数，dep.depend()没有任何判断重复条件，第一次取this.msg时，newDepIds和depIds都会更新，第二次取this.msg时，由于newDepIds中已经存在改实例的id,将会直接忽略。

第二种情况：

```javascript
mounted(){
  this.msg="xxx"
}
```

在msg取完值后会执行cleanupDeps，该函数会将newDepIds清空。当再次执行this.msg时，虽然newDepIds已经清空，但是depIds中仍然有该实例的id，因此不会对msg重复依赖。