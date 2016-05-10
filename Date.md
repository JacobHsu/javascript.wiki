
`console.log(+new Date()) // 1461288164385`

[如何獲得某個月的天數？](http://www.codeceo.com/article/javascript-date-guide.html)
```js
function getDays(year, month) {
  return new Date(year, month + 1, 0).getDate();
}
```


[Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)  

```js
var nowDate = new Date();
var result = nowDate.toLocaleDateString() + " "+ nowDate.toLocaleTimeString();
console.log(result);
```

2016-03-17 09:14:12


```
var nowDate = new Date();
var today =  nowDate.toLocaleDateString();
    nowDate.setDate(nowDate.getDate() - 7);
var oneWeekAgo =  nowDate.toLocaleDateString(); 

console.log(today);
console.log(oneWeekAgo);
```
2016-03-17  
2016-03-10  

```
var res = nowDate.toISOString().slice(0,10).replace(/-/g,"");
console.log(res);
```
20160317  



```
var nowDate = new Date();
console.log(nowDate.toLocaleTimeString() );
```
下午2:58:53