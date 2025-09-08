# ⚡ JavaScript Functions

Functions are **one of the most important concepts in JavaScript**. They allow you to **group code into reusable blocks** and make your programs cleaner and more organized.

---

## 📖 Table of Contents
1. [What is a Function?](#-what-is-a-function)
2. [Function Declaration](#-function-declaration)
3. [Function Expression](#-function-expression)
4. [Arrow Functions](#-arrow-functions)
5. [Parameters and Arguments](#-parameters-and-arguments)
6. [Return Statement](#-return-statement)
7. [Anonymous Functions](#-anonymous-functions)
8. [IIFE (Immediately Invoked Function Expression)](#-iife-immediately-invoked-function-expression)
9. [Visual Example](#-visual-example)
10. [Summary](#-summary)

---

## 1️⃣ What is a Function?
A **function** is a block of code designed to perform a **specific task**.  
You can **call it multiple times** without rewriting the code.  

```js
function greet() {
  console.log("Hello, world!");
}
greet(); // Output: Hello, world!
```

# 2️⃣ Function Declaration

This is the classic way to define a function:
```js
function add(a, b) {
  return a + b;
}
console.log(add(5, 3)); // Output: 8

```


Function declarations are hoisted, meaning you can call them before they are defined.

# 3️⃣ Function Expression

A function can also be stored in a variable:

```js
const multiply = function(a, b) {
  return a * b;
};
console.log(multiply(4, 5)); // Output: 20
```
Function expressions are not hoisted.

# 4️⃣ Arrow Functions (ES6)

A shorter syntax for writing functions:

```js
const divide = (a, b) => a / b;
console.log(divide(10, 2)); // Output: 5

```
Arrow functions do not have their own this.

Great for small, simple functions.

# 5️⃣ Parameters and Arguments

Parameters are placeholders defined in the function.

Arguments are actual values passed when calling the function.
```js
function greet(name) {
  console.log(`Hello, ${name}!`);
}
greet("Abubakr"); // Output: Hello, Abubakr!
```

# 7️⃣ Anonymous Functions

Functions without a name, often used in callbacks:

```js
setTimeout(function() {
  console.log("This runs after 2 seconds");
}, 2000);
```

# 8️⃣ IIFE (Immediately Invoked Function Expression)

A function that runs immediately after creation:
```js
(function() {
  console.log("IIFE executed!");
})();
```

Useful to avoid polluting global scope.

# 9️⃣ Visual Example

# 🔟 Summary

Functions are reusable blocks of code.

Declaration, Expression, and Arrow Functions are common ways to define functions.

Functions can take parameters and return values.

Special types: Anonymous Functions and IIFE.

Use functions to organize, simplify, and reuse code efficiently.