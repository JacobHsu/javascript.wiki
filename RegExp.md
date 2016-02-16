[RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp)

Examples
---

```js
// return masked string
function maskify(cc) {
  return cc.replace(/(?=.{5})./g, '#');
}
```
Test.assertEquals(maskify('4556364607935616'), '############5616');