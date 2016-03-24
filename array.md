![js-array-operations](https://raw.githubusercontent.com/tooto1985/js-array-operations/master/main.jpg)

[array.join(separator)](https://www.safaribooksonline.com/library/view/javascript-the-good/9780596517748/ch08.html)
```js
var a = ['a', 'b', 'c'];
a.push('d');
var c = a.join('');    // c is 'abcd';
```


[sort by key](http://stackoverflow.com/questions/16607557/javascript-perform-join-on-value-in-object-array)  

```
  {name: "Joe", age: 22},
  {name: "Kevin", age: 24},
  {name: "Peter", age: 21}
].map(function(elem){
    return elem.name;
}).join(",");
```
Joe,Kevin,Peter