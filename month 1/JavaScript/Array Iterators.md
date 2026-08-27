### Looping Array Values

JavaScript provides 3 simple statements for looping over each array items:
- for ... of (loops over entries)
- for ... in (loops over indexes)
```js
// Create an Array  
const cars = ['BMW', 'Volvo', 'Mini'];  
  
// Iterate over the Array values  
let text = "";  
for (let x of cars) {  
  text += x + ",";  
}
//result:
//BMW  
//Volvo  
//Mini
//------------------

for (let x in cars) {  
  text += x + ",";  
}
//result:
//0  
//1  
//2
```

#### `forEach()`
The **`forEach()`** method  executes a provided function once for each array element.
```js 
const array = ["a", "b", "c"];

array.forEach((element) => console.log(element));

// Expected output: "a"
// Expected output: "b"
// Expected output: "c"
```

```js
forEach(callbackFn)
forEach(callbackFn, thisArg)
```
`callbackFn` A function to execute for each element in the array. Its return value is discarded. The function is called with the following arguments:
	`element` The current element being processed in the array.
	`index` The index of the current element being processed in the array.
	`array` The array `forEach()` was called upon.
```js
const numbers = [45, 4, 9, 16, 25];  
let txt = "";  
numbers.forEach(myFunction);  
  
function myFunction(value, index, array) {  
  txt += value + "<br>";  
}

//The example above uses only the value parameter. The example can be rewritten to:
const numbers = [45, 4, 9, 16, 25];  
let txt = "";  
numbers.forEach(myFunction);  
  
function myFunction(value) {  
  txt += value + "<br>";  
}
```

```js
// converting a for loop into forEach()
const items = ["item1", "item2", "item3"];
const copyItems = [];

// before
for (let i = 0; i < items.length; i++) {
  copyItems.push(items[i]);
}

// after
items.forEach((item) => {
  copyItems.push(item);
});

```

returns always **`undefined`** (aka you can't iterate functions that manupilates arrays after using it)
#### `map()`
The **`map()`** creates a new array populated with the results of calling a provided function on every element in the calling array.

```js 
const array = [1, 4, 9, 16];

// Pass a function to map
const mapped = array.map((x) => x * 2);

console.log(mapped);
// Expected output: Array [2, 8, 18, 32]

```

#### `filter()`
The **`filter()`** creates a [shallow copy](https://developer.mozilla.org/en-US/docs/Glossary/Shallow_copy) of a portion of a given array, filtered down to just the elements from the given array that pass the test implemented by the provided function.
```js 
const words = ["spray", "elite", "exuberant", "destruction", "present"];

const result = words.filter((word) => word.length > 6);

console.log(result);
// Expected output: Array ["exuberant", "destruction", "present"]

```

#### `reduce()`
the **`reduce()`** reduces the elements of an array to a single value

```js
// ---------- EXAMPLE 1 ---------- 
const prices = [5, 30, 10, 25, 15, 20]; 
const total = prices.reduce(sum); 

console.log(`$${total.toFixed(2)}`); 

function sum(accumulator, element){ // more like sum(previous, next)
	return accumulator + element; 
	} 
//result -> $105
// ---------- EXAMPLE 2 ---------- 
const scores = [75, 50, 90, 80, 65, 95]; 

const maximum = scores.reduce(getMax); 
const minimum = scores.reduce(getMin); 

console.log(maximum); //95
console.log(minimum); //50

function getMax(accumulator, element){ 
	return Math.max(accumulator, element); 
}
function getMin(accumulator, element){ 
	return Math.min(accumulator, element); 
}
```

#### `reduceRight()`
The `reduceRight()` method runs a function on each array element to produce a single value.
The `reduceRight()` works from right-to-left in the array. See also `reduce()`.
```js
const array = [
  [0, 1],
  [2, 3],
  [4, 5],
];

const result = array.reduceRight((accumulator, currentValue) =>
  accumulator.concat(currentValue),
);

console.log(result);
// Expected output: Array [4, 5, 2, 3, 0, 1]

```
#### `every()`
The `every()` method checks if all array values pass a test.
```js
function isBigEnough(element, index, array) {
  return element >= 10;
}
[12, 5, 8, 130, 44].every(isBigEnough); // false
[12, 54, 18, 130, 44].every(isBigEnough); // true
```

#### `some()`
The **`some()`** method returns `true` if it finds an element in the array that satisfies the provided testing function. Otherwise, it returns `false`.
```js
function isBiggerThan10(element, index, array) {
  return element > 10;
}

[2, 5, 8, 1, 4].some(isBiggerThan10); // false
[12, 5, 8, 1, 4].some(isBiggerThan10); // true
```

#### `find()`
he **`find()`** method  returns the first element in the provided array that satisfies the provided testing function. If no values satisfy the testing function, `undefined` is returned.

- If you need the **index** of the found element in the array, use [`findIndex()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex).
- If you need to find the **index of a value**, use [`indexOf()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf). (It's similar to [`findIndex()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex), but checks each element for equality with the value instead of using a testing function.)
- If you need to find if a value **exists** in an array, use [`includes()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes). Again, it checks each element for equality with the value instead of using a testing function.
- If you need to find if any element satisfies the provided testing function, use [`some()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/some).
- If you need to find all elements that satisfy the provided testing function, use [`filter()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter).
```js
const inventory = [
  { name: "apples", quantity: 2 },
  { name: "bananas", quantity: 0 },
  { name: "cherries", quantity: 5 },
];

function isCherries(fruit) {
  return fruit.name === "cherries";
}

console.log(inventory.find(isCherries));
// { name: 'cherries', quantity: 5 }

//OR USING DESTRUCTURING 
const result = inventory.find(({ name }) => name === "cherries");

console.log(result); // { name: 'cherries', quantity: 5 }
```

#### `includes()`
The **`includes()`** method determines whether an array includes a certain value among its entries, returning `true` or `false` as appropriate.
```js
[1, 2, 3].includes(2); // true
[1, 2, 3].includes(4); // false
[1, 2, 3].includes(3, 3); // false
[1, 2, 3].includes(3, -1); // true
[1, 2, NaN].includes(NaN); // true
["1", "2", "3"].includes(3); // false
```

#### `Array.from()`
The **`Array.from()`** static method creates a new, shallow-copied `Array` instance from an [iterable](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol) or [array-like](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Indexed_collections#working_with_array-like_objects) object.
```js 
console.log(Array.from("foo"));
// Expected output: Array ["f", "o", "o"]

console.log(Array.from([1, 2, 3], (x) => x + x));
// Expected output: Array [2, 4, 6]

```

#### `keys()`
The **`keys()`** method returns a new _[array iterator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Iterator)_ object that contains the keys for each index in the array.
```js
const array = ["a", "b", "c"];
const iterator = array.keys();

for (const key of iterator) {
  console.log(key);
}

// Expected output: 0
// Expected output: 1
// Expected output: 2

//==================
//or u can use it on sparse arrays
const arr = ["a", , "c"];
const sparseKeys = Object.keys(arr);
const denseKeys = [...arr.keys()];
console.log(sparseKeys); // ['0', '2']
console.log(denseKeys); // [0, 1, 2]
```


---
sources:
https://www.w3schools.com/JS/js_array_iteration.asp
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array