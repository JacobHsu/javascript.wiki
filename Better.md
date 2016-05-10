

[12-useful-javascript-tips](http://www.codeceo.com/article/12-useful-javascript-tips.html)
```
if (conected) {
    login();
}
```
`conected && login();`


`console.log('Thanks for V8'+user.name+'.')`  
`console.log('Thanks for V8, $(user.name).')`  
 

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