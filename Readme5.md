# 🔀 JavaScript Conditions

# 🔰 What is a Condition?
Conditions let JavaScript **make decisions** based on certain criteria.  
They execute code only if a condition is `true`.

---

# 1️⃣ if Statement
```js
let age = 18;

if (age >= 18) {
  console.log("Adult ✅");
}
```

# 2️⃣ if…else Statement
```js

let age = 16;

if (age >= 18) {
  console.log("Adult ✅");
} else {
  console.log("Minor ❌");
}
```
# 3️⃣ if…else if…else
```js
let score = 75;

if (score >= 90) {
  console.log("A");
} else if (score >= 60) {
  console.log("B");
} else {
  console.log("C");
}

```
# 4️⃣ Ternary Operator (Short Form)
```js
let age = 20;
let status = age >= 18 ? "Adult ✅" : "Minor ❌";
console.log(status);

```
