# invokeBlock

這是模擬Block用的高階函式。

使用方法

```javascript
invokeBlock([fn1,fn2,fn3,...,fnN])(data)
invokeBlock([fn1,fn2,fn3,...,fnN],data)
```
例子

```javascript
const process1 = data => data + "1";
const process2 = data => data + "2";
const process3 = data => data + "3";
let data = "0";
let aaa = compose([process1, process2, process3])(data);
console.log(aaa); // '0123'
```