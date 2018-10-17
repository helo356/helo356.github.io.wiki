分析:
```javascript
{{this.msg}}
```
```javascript
msg(){
   return this.firstMsg+this.secondMsg;
}
```
initComputed过程：  
>1.initComputed   
2.defineComputed   
3.createComputedGetter   
4.watcher.depend()、watcher.evaluate()   

get过程：    
1.执行initComputed,new Watcher实例化计算watcher,转到Watcher 
```javascript
 if (!isSSR) {
      // create internal watcher for the computed property.
      watchers[key] = new Watcher(
        vm,
        getter || noop,
        noop,
        computedWatcherOptions
      )
  }
```
2.如果是computed,不会马上执行this.get获取value的值，而是实例化一个Dep. 
```javascript
 if (this.computed) {
      debugger
      this.value = undefined
      this.dep = new Dep()//初始化的时候
  } else {
      debugger
      //在实例化watcher时会执行get方法
      this.value = this.get()
  }
```
3.当template中有计算属性如{{this.msg}},则会去执行createComputedGetter中的getter,进而执行watcher.depend()，此时的Dep.target是渲染watcher，相当于渲染watcher订阅了computed watcher。  
```javascript
  if (watcher) {
      watcher.depend()
      return watcher.evaluate()
   }
```
4.继续执行watcher.evaluate()，也就是this.get()，进而执行this.getter，也就是return this.firstMsg+this.secondMsg.  
```javascript
evaluate () {
    if (this.dirty) {
      this.value = this.get()
      this.dirty = false
    }
    return this.value
 }
```
5.执行到this.getter时，firstMsg和secondMsg都是响应式对象，此时会触发它们各自的getter，computed watcher将会订阅它们。  
6.返回value.  

set过程：  
1.this.dep的update,此时的this.dep是订阅computed watcher的容器,如果当前有订阅computed watcher的话，执行this.dep.notify(),针对本分析过程，由于有渲染watcher订阅了computed watcher，所以执行。如果computed watcher没有订阅者，则直接将this.dirty=true。 
```javascript
  if (this.computed) {
      if (this.dep.subs.length === 0) {
        this.dirty = true
      } else {
        this.getAndInvoke(() => {
          this.dep.notify()
        })
   }
```
2.在getAndInvoke函数中，当value和oldValue不相等时，执行回调函数，也就是this.dep.notify()。
```javascript
getAndInvoke (cb: Function) {
    const value = this.get()
    if (
      value !== this.value ||
      // Deep watchers and watchers on Object/Arrays should fire even
      // when the value is the same, because the value may
      // have mutated.
      isObject(value) ||
      this.deep
    ) {
      // set new value
      const oldValue = this.value
      this.value = value
      this.dirty = false
      if (this.user) {
        try {
          cb.call(this.vm, value, oldValue)
        } catch (e) {
          handleError(e, this.vm, `callback for watcher "${this.expression}"`)
        }
      } else {
        cb.call(this.vm, value, oldValue)
      }
    }
  }
```