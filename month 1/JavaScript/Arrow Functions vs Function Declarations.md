### Arrow Function Expression

```JS
const getUserById = userId => usersFromServer.find(user = user.id === userId);
```

### Function Declaration

```JS
function getUserById(userId) {
  return usersFromServer.find(user = user.id === userId);
}
```
--- 
## The Real Differences

### 1. Syntax & Readability

- Arrow functions are slick and short, especially for simple stuff. No need for `return` if it's a one-liner.
- Function declarations are a little bulkier but sometimes clearer, especially for bigger functions.

### 2. Hoisting

- Function declarations? **Hoisted**. I can use them before they're even written in the code. Magic.
- Arrow functions? Nope. They exist only after the line they're defined on. Try calling one before, and boom—error.

**Example:**  

```js
const usersFromServer = [{id: 1, name: "Jess"}, {id: 2, name: "Jane"}];

console.log(getUserById(1));

function getUserById(id) {
  return usersFromServer.find(user => user.id === id);
}

//-> {id: 1, name: 'Jess'} ✅ Works fine
```

```js
const usersFromServer = [{id: 1, name: "Jess"}, {id: 2, name: "Jane"}];

console.log(getUserById(1));

const getUserById = (id) => usersFromServer.find(user => user.id === id);

//-> Uncaught ReferenceError: getUserById is not defined ❌ Error
```

### 3. `this` is Weird

- Arrow functions **don't have their own `this`**. They just borrow it from wherever they're written.
- Function declarations? **They have their own `this`** and change depending on how they're called.

Check this out:  

```js 
const user = {
  id: 1,
  getId: () => this.id // ❌ 'this' is NOT the user object
}

console.log(user.getId());
//-> undefined
```

Now compare:  

```js
const user = {
  id: 1,
  getId() { return this.id } // ✅ 'this' actually refers to the user object
};

console.log(user.getId());
//-> 1 
```

See the problem? Arrow functions don't play nice in objects.

### 4. When to Use What?

|Feature|Arrow Function|Function Declaration|
|---|---|---|
|**Short & clean?**|✅ Yes|❌ Nope|
|**Hoisted?**|❌ Nope|✅ Yep|
|**Own `this`?**|❌ Nope (inherits)|✅ Yep (changes dynamically)|
|**Good for objects?**|❌ Nope|✅ Yep|

---

## So, What's the Verdict?

- Arrow functions = great for quick, simple stuff, especially when `this` doesn't matter (like callbacks).
- Function declarations = better when hoisting or `this` matters, like object methods.

---

## Final Thought

Honestly, I just use arrow functions whenever possible—unless `this` starts acting up. Then I switch. Simple as that. 🚀

---
source (probably ai generated): https://dev.to/jessalejo/arrow-functions-vs-function-declarations-in-javascript-ael 