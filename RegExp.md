[Learn regular expressions in about 55 minutes](https://qntm.org/files/re/re.html)  

[RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp)

[regex101](https://regex101.com/#javascript)  正則表達式在線測試工具  


Examples
---

password 
```
^(?=.*\\d)(?=.*[a-z])(?=.*[A-Z]).{8,10}$
```

eamil
```
[\\w!#$%&'*+/=?^_`{|}~-]+(?:\\.[\\w!#$%&'*+/=?^_`{|}~-]+)*@(?:[\\w](?:[\\w-]*[\\w])?\\.)+[\\w](?:[\\w-]*[\\w])?
```

IP
```
\\b(?:(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\\.){3}(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\\b
```

date `yyyy-mm-dd` 格式的日期校驗，已考慮平閏年。  
```
^(?:(?!0000)[0-9]{4}-(?:(?:0[1-9]|1[0-2])-(?:0[1-9]|1[0-9]|2[0-8])|(?:0[13-9]|1[0-2])-(?:29|30)|(?:0[13578]|1[02])-31)|(?:[0-9]{2}(?:0[48]|[2468][048]|[13579][26])|(?:0[48]|[2468][048]|[13579][26])00)-02-29)$
```


取得字串中的數字  
```
var text = "str9";
text.match(/\d+/g)[0]
```
9

[JavaScript String replace() Method](http://www.w3schools.com/jsref/jsref_replace.asp)
```
var str = "Mr Blue has a blue house and a blue car";
var res = str.replace(/blue/g, "red");
```
Mr Blue has a red house and a red car

**ip**  
`var ip_address = socket.handshake.address.match(/\d+.\d+.\d+.\d+/) || '';`  
"::ffff:10.5.x.x" 10.5.x.x  

```js
var pwd1 = 'ABC123AB';
var pwd2 = 'ABC1'
var regexp = /^(?=.*\d)(?=.*[a-zA-Z]).{8,}$/;

console.log( pwd1.match(regexp)); 
console.log( pwd2.match(regexp)); 
```
["ABC123AB"]  
null

```js
// return masked string
function maskify(cc) {
  return cc.replace(/(?=.{5})./g, '#');
}
```
Test.assertEquals(maskify('4556364607935616'), '############5616');



Your task is to figure out whether the Philippines is at war or not given a string of English letters. If in this string all letters of word "blue" in the exact order appear before all letters of string "red" in the exact order, than the Philippines is "FREE" and doesn't have to fight. Otherwise it is at "WAR".

```
var str= 'XCVcRebludcEXBDlXxuECVCD';
 console.log( colorOfOurFlag(str) );

function colorOfOurFlag(words) {
  console.log(words);
  
  var swords = words.toLowerCase();  
  var str =  swords.replace(/c|v/g, 'x');
  console.log(str);  
  
  var patt_red= /d/g; 
  var res, regexp;
  while(patt_red.test(str)===true) 
  {
    
    res = str.substring(0, patt_red.lastIndex);
    regexp =/r.*e.*d/;
    var res_indexOf =res.match(regexp);
    
    if(res_indexOf!=null) {
      console.log( res_indexOf.toString(), "d:" + patt_red.lastIndex );
      break;
    }
  }
  
  
  var patt_blue= /e/g; 

  while(patt_blue.test(str)===true) 
  {
    
    res = str.substring(0, patt_blue.lastIndex);
    regexp =/b.*e/;
    var blue_indexOf =res.match(regexp);
    
    if(blue_indexOf!=null) {
      console.log( blue_indexOf.toString() , "e:"+patt_blue.lastIndex );
      break;
    }
       
  }
  
  if(patt_blue.lastIndex < patt_red.lastIndex)
    return "FREE";
  else
    return "WAR";
 

}
```

`new RegExp("/^(?:([A-Za-z]+):)?..",'g')`
^ 定位點
?: 表示本段落非記憶集結
字尾詞?  表示該集結為選用集結

global 旗標g //全域 比對多次 
ignoreCase 旗標i //鈍感 忽略字元大小寫

regexp.exec(string) //最強大最慢
regexp.test(string) //最簡單最慢 勿與旗標g一併使用

string.slice(string) //slice方法　藉由複製另一個string的某部分　而製造新字串
string.substring(start,end) //與slice方法大致相同　但不會調整負值參數的問題　沒有使用substring的理由　請改用slice


`\s` 匹配任何空白字符，`\S` 匹配任何非空白字符。  
使用 `/\S/g` 正則表達式在 `testString` 中查找非空白字符  