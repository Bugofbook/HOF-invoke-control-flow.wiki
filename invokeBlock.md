# invokeBlock

這是模擬Block用的高階函式。本質上和redux.js的conpose函式是一樣的，只是函式的引用方向剛好相反。

```javascript
case1:
{
let input
let output1 = fn1(input);
let output2 = fn2(output1);
let output3 = fn3(output2);
...
let output =fnN(output(N-1));
return output
}
case2:
let output = fnN(...fn2(fn1(input)))
```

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