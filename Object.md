[Is an Object Empty?](https://bencollier.net/2011/04/javascript-is-an-object-empty/)  
```
var obj = {};
Object.getOwnPropertyNames(obj).length === 0; //true
 
obj = {'not' : 'empty'};
Object.getOwnPropertyNames(obj).length === 0; //false
```

sort by key   
```
result = { word: 'page', index: 5};
result = { word: 'action', index: 4};
```

```
  JSON.parse(jData, function(k, v) {

    var result =  translate(k, v);
    if(result){
      console.log(k,v,result);
      aMsg[result.index] = result.word;
    }
  });
```
```
aMsg = [4: " action", 5: " page"];
var sentence = aMsg.join(" ");
```
action pageNo