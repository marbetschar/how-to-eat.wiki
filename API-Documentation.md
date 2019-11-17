# Possible requests
Base Url: https://how-to-eat.eu-gb.cf.appdomain.cloud/
## Get all
`/all`
Returns an array of all objects in the database<br>
Example Request: <br>
`https://how-to-eat.eu-gb.cf.appdomain.cloud/all`<br>
Example Output:
```json
[{"foodname":"apple","foodcategory":"vefr","calories":"50","ratio":"1.25"},{"foodname":"rice","foodcategory":"cbhd","calories":"50","ratio":""},{"foodname":"pasta","foodcategory":"cbhd","calories":"80","ratio":""},{"foodname":"chocolate","foodcategory":"swet","calories":"536","ratio":""},{"foodname":"pork","foodcategory":"fnda","calories":"95","ratio":""},{"foodname":"beans","foodcategory":"vefr","calories":"80","ratio":""}]
```

## Get food
`/get/name` or `/get?name=value` <br>
Returns a object of the searched for food <br>
Example Request:<br>
`https://how-to-eat.eu-gb.cf.appdomain.cloud/get/rice` or `https://how-to-eat.eu-gb.cf.appdomain.cloud/get?name=rice`<br>
Example Output: <br>
```json
{"foodname":"rice","foodcategory":"cbhd","calories":"50","ratio":""}
```

## Get foodcategory
`/getcat/category` <br>
Returns all foods of that foodcategory <br>
Example request: <br>
`https://how-to-eat.eu-gb.cf.appdomain.cloud/getcat/cbhd`<br>
Example Output: <br>
```json
[{"foodname":"rice","foodcategory":"cbhd","calories":"50","ratio":""},{"foodname":"pasta","foodcategory":"cbhd","calories":"80","ratio":""}]
```