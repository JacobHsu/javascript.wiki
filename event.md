阻止事件冒泡  
```
 event = event || window.event;
 event.stopPropagation();
 menu.style.display='block'; //  block 區塊元素  inline  行內元素
```

```
menu.style.display='none'; // 隱藏或顯示
```