1.代码：

![https://github.com/helo356/helo356.github.io/blob/master/v-for1.png](https://github.com/helo356/helo356.github.io/blob/master/v-for1.png)

![https://github.com/helo356/helo356.github.io/blob/master/v-for2.png](https://github.com/helo356/helo356.github.io/blob/master/v-for2.png)


(1)当key=index时，页面的渲染如下：  
每个节点没有唯一的key，导致更新过程低效，2更新成5，3更新成2，最后再插入3.
![https://github.com/helo356/helo356.github.io/blob/master/key%E4%B8%BAindex.png](https://github.com/helo356/helo356.github.io/blob/master/key%E4%B8%BAindex.png)

(2)当key=item.value，每个key值唯一时，将会直接在1和2之间插入5这个元素。

tag:  
vue的第一种情况，5、2不会重新create，仅仅是改变text的值，只有3会重新create.  
react的第一种情况，5、2、3均会重新create.
