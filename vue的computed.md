分析:
<pre> 
{{this.msg}}
</pre>
<pre> 
msg(){
   return this.firstMsg+this.secondMsg;
}
</pre>
initComputed过程：  
>1.initComputed   
2.defineComputed   
3.createComputedGetter   
4.watcher.depend()、watcher.evaluate()   

get过程：    
>1.执行initComputed,new Watcher实例化计算watcher,转到Watcher   
2.如果是computed,不会马上执行this.get获取value的值，而是实例化一个Dep.   
3.当template中有计算属性如{{this.msg}},则会去执行createComputedGetter中的getter,进而执行watcher.depend()，此时的Dep.target是渲染watcher，相当于渲染watcher订阅了computed watcher。  
4.继续执行watcher.evaluate()，也就是this.get()，进而执行this.getter，也就是return this.firstMsg+this.secondMsg.   
5.执行到this.getter时，firstMsg和secondMsg都是响应式对象，此时会触发它们各自的getter，computed watcher将会订阅它们。  
6.返回value.  

  
set过程：  
>1.this.dep的update,此时的this.dep是computed watcher,如果当前有订阅computed watcher的话，执行this.dep.notify(),针对本分析过程，由于有渲染watcher订阅了computed watcher，所以执行。如果computed watcher没有订阅者，则直接将this.dirty=true。  
2.在getAndInvoke函数中，当value和oldValue不相等时，执行回调函数，也就是this.dep.notify()。