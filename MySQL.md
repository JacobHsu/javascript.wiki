
query users data in mysql 

```js

var fruits = ["Banana", "Orange", "Apple", "Mango"];
var energy = fruits.join(); // Banana,Orange,Apple,Mango

var id_arr = [9,5,2,7];
var sql = "SELECT * FROM user ";
    sql += "WHERE id IN (" + id_arr.join(",") + ")";

sql  = SELECT * FROM user WHERE id IN (9,5,2,7 )

```