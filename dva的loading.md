1.dva中loading和nprogress的使用   
监听某个接口，当接口没有返回时，isLoading为true，当返回数据时，isLoading为false，例如：  
<pre>
const isLoading = loading.effects['market/query']
</pre>  
进度条的使用：    
<pre>
   if(isLoading){
       NProgress.start();
    }else{
        NProgress.done();
    }
</pre>