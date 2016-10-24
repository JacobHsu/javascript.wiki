
ECMAScript 2015 引入的箭頭表達式。箭頭函數其實都是匿名函數

```
var simple = a => a > 15 ? 15 : a; 
simple(16); // 15
simple(10); // 10

let max = (a, b) => a > b ? a : b;
```