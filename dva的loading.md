1.dva中loading和nprogress的使用   
监听某个接口，当接口没有返回时，isLoading为true，当返回数据时，isLoading为false，例如：  
```javascript
const isLoading = loading.effects['market/query']
``` 
进度条的使用：    
```javascript
   if(isLoading){
       NProgress.start();
    }else{
        NProgress.done();
    }
```