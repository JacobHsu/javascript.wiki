

閉包 是指一個函數或函數的引用  

✅ 官方說法：閉包就是指有權訪問另一個函數作用域中的變量的函數。  
✅ MDN說法：閉包是一種特殊的對象。它由兩部分構成：函數，以及創建該函數的環境。環境由閉包創建時在作用域中的任何局部變量組成。  
✅ 自我理解：把函數執行，形成私有上下文，並且保存和保護私有變量的機制，稱之為“閉包” ，它是一種機制。  


缺點 空間浪費 性能消耗 (未釋放掉)  

三種情況

1.當前上下文的某些東西被上下文以外的某些東西佔用，那麼當前上下文就不會被釋放。
2.如果沒有被佔用就是執行完成之後就被釋放。
3.除了這上面兩種情況還有一種情況是，上下文沒有被佔用，但是要緊接著被用一次，這樣沒有用完之前是不能釋放的，用完在釋放，這樣就形成了一個臨時不被釋放 ）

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