1.代码：
<pre>
<!DOCTYPE html>
<html>

<head>
    <meta charset="utf-8">
    <title>mounted</title>
    <script src="../../dist/vue.js"></script>
</head>

<body>
    <div id="main">
        <h1>
            <ul>
                <li v-for="(item,index) in items" :key="item.id" >
                    {{item.id}}
                </li>
            </ul>
        </h1>
        <button @click="deleteLi">删除</button>
    </div>
    <script src="vue.js"></script>
    <script>
        var vm = new Vue({
            el: '#main',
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
        });
    </script>
</body>

</html>
</pre>

(1)当key=index时，页面的渲染为
