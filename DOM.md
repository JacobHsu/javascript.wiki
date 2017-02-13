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


DOMContentLoaded”事件：一旦事件發生，無論是加載完畢都將顯示。

DOM 會告訴瀏覽器，一旦 HTML 被加載，它就已經準備好了，然而有時 CSS 和 JS 還沒有進來。但是，如果你在頭部放入CSS 樣式和在頁腳中放入JS 腳本，這樣你就可以保證在DOM 觸發“DOMContentLoaded”事件之前，所有內容都將被載入，這個事件會把網頁展示給用戶。