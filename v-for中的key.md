1.代码：
<pre>
 `<ul>`<ul>
    <li v-for="(item,index) in items" :key="item.id" >
        {{item.id}}
    </li>
 </ul>
</pre>
<pre>
data: function () {
                return {
                    h1: 1,
                    items: [
                        { id: 1 },
                        { id: 2 },
                        { id: 3 }]
                };
            },
            methods: {
                deleteLi() {
                   temp=this.items.splice(1,0,{id:5});
                }
            }
</pre>

(1)当key=index时，页面的渲染如下：
![https://github.com/helo356/helo356.github.io/blob/master/key%E4%B8%BAindex.png](https://github.com/helo356/helo356.github.io/blob/master/key%E4%B8%BAindex.png)
(2)当key=item.value，每个key值唯一时，将会直接在1和2之间插入5这个元素。