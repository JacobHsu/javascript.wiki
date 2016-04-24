閉包 是指一個函數或函數的引用  

缺點 空間浪費 性能消耗 (未釋放掉)  


```
(function(){
	
	var _userId = 23492;
	function convert(userId){
		return +userId
	}
	export.getUserId = function(){
		return convert(_userId);
	}
	window.export = export;
}());
export.getUserId() //23492
```

[Event](http://www.codeceo.com/article/javascript-zhuangbi-guide.html)  
```
foo.addEventListener('click', (function() {
    var times = 0
    return function() {
        times++
        console.log(times)
    }
})(), false)
```