## 1.事件循环  
### 第一种情况：没有microtask   
>(1)读取js代码  
>(2)遇到异步任务，指给对应的异步进程进行处理。  
>(3)异步任务处理完成之后，推到相应的任务队列。  
>(4)当主线程任务执行完成之后，查询任务队列，根据优先级，取出优先级最高的一个任务到主线程进行处理。  
   

(1)->(4)->(4)的循环。      
### 第二种情况：有microtask       
>(1)读取js代码  
(2)遇到异步任务，指给对应的异步进程进行处理。  
(3)异步任务处理完成之后，推到相应的任务队列。  
(4)执行microtask队列，按顺序执行（nextTick属于microtask），全部执行完毕。  
(5)查询macrotask队列，取出一个任务执行。  
(6)重复(4)(5)。 
    
 
(1)->(4)->(5)->(4)(5)的循环。  
异步：  
>(1）onclick、setTimeout的cb进入macrotask   
(2) promise的then进入microtask   
## 2.nextTick的触发时机   
### 函数执行步骤：  
事件循环1:  
>step1: this.composeList12() -> update list1, update list2 -> 绑定tick’1&2’  
step2: this.composeList34() -> update list3 -> 绑定tick’3’ -> 设置异步1setTimeout1 -> 设置异步macroCallback ->promise -> console.log(1)  
step3: this.composeList5() -> 绑定tick’5-1’ -> 设置异步2setTimeout2   
step4: 绑定tick’test’
      
事件循环2:  
>promise.then-> 将setTimeout1的callback推入执行栈 -> update list4 -> 绑定tick’4’
      
事件循环3:  
>将setTimeout2的callback推入执行栈 -> update list5 -> 绑定tick’5’  
### 由于同一事件循环中的tick按执行顺序，因此消息输出为即：       
[同步环境］update list1 -> update list2 -> update list3 ->promise -> tick‘1&2’ -> tick‘3’ -> tick’5-1’ -> tick’test'    
[事件循环1］promise.then->update list4 -> tick’4’      
[事件循环2] ->update list5 -> tick’5’      
### 总结：    
>a、在同一事件循环中，只有所有的数据更新完毕，才会调用nextTick；  
b、仅在同步执行环境数据完全更新完毕，DOM才开始渲染，页面才开始展现；  
c、在同一事件循环中，如果存在多个nextTick，将会按最初的执行顺序进行调用；  
d、从同步执行环境中的四个tick对应的‘li’数量均为30000可看出，同一事件循环中，nextTick所在的视图是相同的；  
e、只有同步环境执行完毕，DOM渲染完毕之后，才会处理异步callback  
f、每个异步callback最后都会处在一个独立的事件循环中，对应自己独立的nextTick;  
```javascript
       var vm = new Vue({
            el: '#main',
            data() {
                return {
                    list1: [],
                    list2: [],
                    list3: [],
                    list4: [],
                    list5: []
                }
            },
            created() {
                this.composeList12()
                this.composeList34()
                this.composeList5()
                this.$nextTick(function () {
                    // DOM 更新了
                    console.log('finished test ' + new Date().toString())
                    console.log(document.querySelectorAll('li').length)
                })
            },
            methods: {
                composeList12() {
                    let me = this
                    let count = 3

                    for (let i = 0; i < count; i++) {
                        Vue.set(me.list1, i, 'I am a list1测试信息～～啦啦啦' + i)
                    }
                    console.log('finished list1 ' + new Date().toString())

                    for (let i = 0; i < count; i++) {
                        Vue.set(me.list2, i, 'I am a list2测试信息～～啦啦啦' + i)
                    }
                    console.log('finished list2 ' + new Date().toString())

                    this.$nextTick(function () {
                        // DOM 更新了
                        console.log('finished tick1&2 ' + new Date().toString())
                        console.log(document.querySelectorAll('li').length)
                    })
                },
                composeList34() {
                    let me = this
                    let count = 3

                    for (let i = 0; i < count; i++) {
                        Vue.set(me.list3, i, 'I am a list3测试信息～～啦啦啦' + i)
                    }
                    console.log('finished list3 ' + new Date().toString())

                    this.$nextTick(function () {
                        // DOM 更新了
                        console.log('finished tick3 ' + new Date().toString())
                        console.log(document.querySelectorAll('li').length)
                    })

                    setTimeout(me.setTimeout1, 0)


                    setTimeout(this.macroCallback, 0);
                    new Promise(function (resolve, reject) {
                        console.log('2, time = ' + new Date().toString())
                        resolve();
                        console.log('3, time = ' + new Date().toString())
                    }).then(this.microCallback).then(this.microCallback);
                    console.log('1, time = ' + new Date().toString())

                },
                macroCallback() {
                    console.log('4, time = ' + new Date().toString())
                },

                microCallback() {
                    console.log('5, time = ' + new Date().toString())
                },
                setTimeout1() {
                    let me = this
                    let count = 3

                    for (let i = 0; i < count; i++) {
                        Vue.set(me.list4, i, 'I am a list4测试信息～～啦啦啦' + i)
                    }
                    console.log('finished list4 ' + new Date().toString())

                    me.$nextTick(function () {
                        // DOM 更新了
                        console.log('finished tick4 ' + new Date().toString())
                        console.log(document.querySelectorAll('li').length)
                    })
                },
                composeList5() {
                    let me = this
                    let count = 3

                    this.$nextTick(function () {
                        // DOM 更新了
                        console.log('finished tick5-1 ' + new Date().toString())
                        console.log(document.querySelectorAll('li').length)
                    })

                    setTimeout(me.setTimeout2, 0)
                },
                setTimeout2() {
                    let me = this
                    let count = 3

                    for (let i = 0; i < count; i++) {
                        Vue.set(me.list5, i, 'I am a list5测试信息～～啦啦啦' + i)
                    }
                    console.log('finished list5 ' + new Date().toString())

                    me.$nextTick(function () {
                        // DOM 更新了
                        console.log('finished tick5 ' + new Date().toString())
                        console.log(document.querySelectorAll('li').length)
                    })
                }
            }
        });
``` 
运行结果：  
![https://github.com/helo356/helo356.github.io/blob/master/nextTick%E8%BF%90%E8%A1%8C%E7%BB%93%E6%9E%9C.png](https://github.com/helo356/helo356.github.io/blob/master/nextTick%E8%BF%90%E8%A1%8C%E7%BB%93%E6%9E%9C.png)