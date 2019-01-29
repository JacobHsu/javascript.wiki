JavaScript 沒有Class 是弱型別 區分大小寫
JavaScript最重要的資料型別是物件
物件是 名稱與值的群集 或是 字串對應至值的映射

[var/let/const 作用域(Scope)](https://ithelp.ithome.com.tw/articles/10200107): 變數生存的空間
> 能用 `const` 儘量用，可能要改值，就用 let ，最後才用 var


相等比较

在 js 中，務必使用 `===` 三個等於號來比較對象，或者自定義方法來比較，不要使用 `==`。
比如 var x = 31243; var y = '31243'，比較時，這麼做：`String(x) === String(y)`


JSLint does not expect to see new Object (use {} instead).  

JSLint does not expect to see new Array (use [] instead).  




switch case匹配是由 === (嚴格等於) 並非 == 相等運算子
do/while迴圈用到的機會比while少 因為需要迴圈主體至少執行一次的清況並不常見



方法(methods) 函式與物件結合

JS函式最重要的特色是它們也是值，JS可以把它們當一般的物件
建構式專為函式設定初值 定義務件類別
變數不具型別由var關鍵字宣告
在JS中，字串是不可變有續序列，無法更動現存字串的文字

隱含全域變數的觀念(未宣告就使用的變數會自動變成全域物件的屬性)

DOM操作是昂貴的

屬性可以用delete運算子刪除，但是變數不行
for-in迴圈(列舉)不保證屬性列出的順序
for迴圈重複陣列，for-in迴圈重複物件

hasOwnProperty() 過濾原型的屬性，不過濾會倒置clone方法顯示出來
JavaSctipt裡沒有真正的空物件 (即使{}也有繼承Object.prototype的屬性與方法)
函式是物件 函式提供了區域作用域

回呼並非一次性的匿名函式或全域函式，而是某預見的方法，如果回呼使用this去參考所屬物件，會出現非預期行為(this會參考至全域物件)

prototype 應指向一個物件而非函式，所以他必須指向父建構式所建立的物件(實體)

使用closure(閉包 )

屬性讀寫 : obj.x比較好 obj['x'+i] 用於迴圈

JavaScript的物件從未真正為空 因為他們可從prototype鏈取得成員

`function foo(){} `
`var foo = function foo(){};` //清楚表明foo是個變數

typeof 無法分辨null與物件
null是false家族的一員
物件則屬於true家族




js 連結屬性的地方 所有用點的都可以中括號  
`element['on'+type] handler;`  
`element.onclick  === element['onclick']`  


