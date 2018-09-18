1.事件循环  
第一种情况：没有microtask   
(1)读取js代码  
(2)遇到异步任务，指给对应的异步进程进行处理。  
(3)异步任务处理完成之后，推到相应的任务队列。  
(4)当主线程任务执行完成之后，查询任务队列，根据优先级，取出优先级最高的一个任务到主线程进行处理。  
(1)->(4)->(4)的循环。      
第二种情况：有microtask       
(1)读取js代码  
(2)遇到异步任务，指给对应的异步进程进行处理。  
(3)异步任务处理完成之后，推到相应的任务队列。  
(4)执行microtask队列，按顺序执行（nextTick属于microtask），全部执行完毕。  
(5)查询macrotask队列，取出一个任务执行。  
(6)重复(4)(5)。  
(1)->(4)->(5)>(4)(5)的循环。  
异步：  
(1）onclick、setTimeout的cb进入macrotask   
(2) promise的then进入microtask   
2.nextTick的触发时机   
函数执行步骤：  
　事件循环1:  
　　step1: this.composeList12() -> update list1, update list2 -> 绑定tick’1&2’  
　　step2: this.composeList34() -> update list3 -> 绑定tick’3’ -> 设置异步1setTimeout1 -> 设置异步 macroCallback -> promise的同步任务 -> promise.then -> console.log(1)  
　　step3: this.composeList5() -> 绑定tick’5-1’ -> 设置异步2setTimeout2   
　　step4: 绑定tick’test’  
　事件循环2:  
　　将setTimeout1的callback推入执行栈 -> update list4 -> 绑定tick’4’  
　事件循环3:  
　　将setTimeout2的callback推入执行栈 -> update list5 -> 绑定tick’5’  