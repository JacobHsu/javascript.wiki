[JSON Editor Online](http://jsoneditoronline.org)

```js

{
  "array": [
    1,
    2,
    3
  ],
  "boolean": true,
  "null": null,
  "number": 123,
  "object": {
    "a": "b",
    "c": "d",
    "e": "f"
  },
  "string": "Hello World"
}
```


json string to object   
`JSON.parse( )`

json object to string  
`JSON.stringify(oData)`



key = 'tureKeyName'  
function(key,item) {  
```
var param = {
   'id': item.id,
    key: item[cmd]
}
```
Object {id: "5", key: "1"}


```
var param={};
param['id'] = item.id;
param[key] = item[cmd];
```
Object {id: "5", tureKeyName: "1"}

