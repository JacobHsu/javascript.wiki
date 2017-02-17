優化 JavaScript 的首要規則：將腳本放在底部  
> 由於腳本會阻塞頁面其他資源的下載，因此推薦將所有`<script>`標籤盡可能放到`<body>`標籤的底部，以盡量減少對整個頁面下載的影響。 

減少頁面中外鏈腳本的數量將會改善性能。  
> 考慮到 HTTP 請求會帶來額外的性能開銷，因此下載單個 100Kb 的文件將比下載 5 個 20Kb 的文件更快。
  
> 瀏覽器不保證文件加載的順序。所有主流瀏覽器之中，只有 Firefox 和 Opera 保證腳本按照您指定的順序執行。其他瀏覽器將按照服務器返回它們的次序下載並運行不同的代碼文件。您可以將下載操作串聯在一起以保證他們的次序 。  


大型网页通常不采用 XHR 脚本注入技术。 `var xhr = new XMLHttpRequest(); `  
> JavaScript 文件必须与页面放置在同一个域内，不能从 CDN 下载


[12-useful-javascript-tips](http://www.codeceo.com/article/12-useful-javascript-tips.html)
```
if (conected) {
    login();
}
```
`conected && login();`
 

每次用var宣告你的變數  
使用var宣告一個變數兩次或多次 是合法無害的  
讀取未宣告的值 JS會出錯  


JavaScript的雖然支持的switch-case，不過有一種更好的寫法值得推廣：

```
// JScript source code 
//something的值是1、2、3... 
var cases = { 
    1: todoA, 
    2: todoB, 
    3: todoC 
}; 
if (cases[something]) { 
cases[something](); 
} 
```

```
    var sizeCases = { 
        'v1080p': {width:'1920',height:'1080',res:'1080'}, 
        'v720p': {width:'1280',height:'720',res:'720'},  
        'v480p': {width:'854',height:'480',res:'480'},
        'v360p': {width:'640',height:'360',res:'360'} 
    };
    
    console.log( sizeCases['v480p'].res );  //'720'
```
以for 取代for in 取出的特性才會依正確順序排列

---


[JavaScript中使用bind()方法让代码更干净](http://www.codeceo.com/article/javascript-bind-clean-code.html) 
bind和callbacks  
```js
for(var i = 0;i < 10;i++){
    (function(ii){
        setTimeout(function(){
            console.log(ii);
        },1000);
    })(i);
```

```js
function consoleLog(i){
  console.log(i);
}
for(var i = 0;i < 10;i++){
    setTimeout(consoleLog.bind(this,i),1000);
}
```
