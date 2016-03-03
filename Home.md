Welcome to the JavaScript wiki!

JavaScript is a loosely typed dynamic-object language.  
There are six basic types of values in JavaScript: `numbers, strings, Booleans, objects, functions, and undefined values`.

### domready VS onload  

domReady表示dom樹加載完畢執行,而不包括圖片,iframe,flash等元素,只要dom標籤加載完畢則運行;  
onload表示當頁面所有元素加載完畢後才執行,所以頁面圖片越多onload距離執行的時間越慢;  


### QA
[How to get file name without extension in file upload ?] (http://stackoverflow.com/questions/20323999/how-to-get-file-name-without-extension-in-file-upload-using-java-script)  

### void 
In many languages, void is a type that has no values. In JavaScript, void is an operator that takes an operand and returns undefined. This is not useful, and it is very confusing. Avoid void.

In most C-like languages, void is a type. In JavaScript, void is a prefix operator that always returns undefined. JSLint does not expect to see void because it is confusing and not very useful.


### hashtag

[How do I get the value after hash (#) ](http://stackoverflow.com/questions/11662693/how-do-i-get-the-value-after-hash-from-a-url-using-jquery)
url/page#:id
```js
if(window.location.hash) {
   vm.idSelected = window.location.hash.substring(1);
}
```



#Script Tags

Order is essential  
Load in parallel  
DOM 顺序即执行顺序  

CommonJS
---
CommonJS module system like browserify or webpack. 