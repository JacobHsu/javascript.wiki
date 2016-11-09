Document Object Model (DOM)
> (web page) (peices) (agreed-upon set of terms)

[HTML 事件處理程序](http://wiki.jikexueyuan.com/project/brief-talk-js/event-handlers.html)  

事件冒泡 逐級向上

`event.stopPropagation()`  阻止事件冒泡  
`event.preventDefault()` 阻止默認行為  

```
stopPropagarion : function(event){
  if(event.stopPropagation) //以屬性判斷
     event.stopPropagation();
 }
```

DOM中的事件對象  

`type` 獲取事件類型  
`target` 獲取事件目標  `event.target`
