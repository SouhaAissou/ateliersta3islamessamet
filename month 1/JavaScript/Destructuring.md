The **destructuring** syntax is a JavaScript syntax that makes it possible to unpack values from arrays, or properties from objects, into distinct variables.
##### Array Destructuring
Array members can be unpacked into different variables. The following are different examples.
```js 
const a = [10, 20, 30, 40]

console.log("Example 1");
const [x, y, z, w] = a;
console.log(x);
console.log(y);
console.log(z);
console.log(w);

const [p, q, , r] = a;
console.log("Example 2");
console.log(p);
console.log(q);
console.log(r);

const [s, t] = a;
console.log("Example 3");
console.log(s);
console.log(t);

//output
//Example 1
//10
//20
//30
//40
//Example 2
//10
//20
//40
//Example 3
//10
//20

```
	
**Example with Rest Operator:**
In order to assign some array elements to variable and rest of the array elements to only a single variable can be achieved by using *rest operator (...)* as in below implementation. But one limitation of rest operator is that it works correctly only with the last elements implying a subarray cannot be obtained leaving the last element in the array.
```js
let [fst, , ...last] = ["a", "b", "c", "d"];  
console.log(fst); 
console.log(last);

//output
//a
//[ 'c', 'd' ]
```

source: https://www.geeksforgeeks.org/javascript/destructuring-assignment-in-javascript/