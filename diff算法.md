当重新修改标签内的值，会在vnode中对两次修改前后的节点进行对比。

1）如果修改前后两个节点所对应的vnode不同（key、tag、input的type类型、comment、data都相同），则直接创建新的vnode，并将其插入到oldVnode的兄弟节点，再通过父节点将oldVnode删除。（在渲染{{message}}时，在oldVnode销毁之前打断点会出现message和hello同时出现在页面的情况。）

2）如果修改前后的两个节点所对应的vnode相同，则进行patchVnode，其使用了diff算法。

在进入diff算法之前，当前dom是oldVnode值，diff算法移动节点也是在该基础之上的。

diff算法：

1）定义了四个指针:

<pre>
 oldStartIdx、oldEndIdx、newStartIdx、newEndIdx
</pre>

2）dom中的vnode替换原则包括：

A.四个指针对应的值两两做比较，若其中两个能对应上，则将dom中的相应节点移动到vnode的对应位置。比如说：

a.oldStartIdx的值==newEndIdx的值，那么真实dom中的第一个节点会移动到最后。

b.oldEndIdx的值==newStartIdx的值，那么真实dom中的最后一个节点将会移动到最前面第一个位置，指针将会从两侧向中间移动。

B.（**设置key值**）当四个指针对应的四个值两两都未匹配上，则遍历oldVnode，将newStartIdx对应的值与其一一做比较，如果有相等的值，则将dom中该值移动到最前面，如果没有与newStartIdx对应的值相等的值时，直接将vnode节点插入到dom中相应的oldStartIdx位置。

有key值的情况：举例:

两两不相等：
![https://github.com/helo356/helo356.github.io/blob/master/diff1.png](https://github.com/helo356/helo356.github.io/blob/master/diff1.png)
两两不相等：
![https://github.com/helo356/helo356.github.io/blob/master/diff2.png](https://github.com/helo356/helo356.github.io/blob/master/diff2.png)
newStartIdx==oldEndIdx:
![https://github.com/helo356/helo356.github.io/blob/master/diff3.png](https://github.com/helo356/helo356.github.io/blob/master/diff3.png)
newStartIdx==oldEndIdx==newEndIdx:
![https://github.com/helo356/helo356.github.io/blob/master/difff4.png](https://github.com/helo356/helo356.github.io/blob/master/difff4.png)
newStartIdx>newEndIdx:
![https://github.com/helo356/helo356.github.io/blob/master/diff5.png](https://github.com/helo356/helo356.github.io/blob/master/diff5.png)
dom:
![https://github.com/helo356/helo356.github.io/blob/master/diff6.png](https://github.com/helo356/helo356.github.io/blob/master/diff6.png)

针对v-for和map形成的子标签：
设置key值时，再次渲染时只需要插入新的节点。
不设置key值时，则认为它们是不同的节点，需要重新渲染。不建议使用index作为key值。