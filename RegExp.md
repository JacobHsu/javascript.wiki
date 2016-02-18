[RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp)

Examples
---

```js
var pwd1 = 'ABC123AB';
var pwd2 = 'ABC1'
var regexp = /^(?=.*\d)(?=.*[a-zA-Z]).{8,}$/;

console.log( pwd1.match(regexp)); //["ABC123AB"]
console.log( pwd2.match(regexp)); //null
```

```js
// return masked string
function maskify(cc) {
  return cc.replace(/(?=.{5})./g, '#');
}
```
Test.assertEquals(maskify('4556364607935616'), '############5616');