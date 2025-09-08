# 📝 Variables in JavaScript

## 🔰 What is a Variable?
A **variable** is like a **box** where you store data.  
In JavaScript, variables hold values such as numbers, text, or even objects.

---

## 1️⃣ Ways to Declare Variables
JavaScript provides **three keywords** to declare variables:

1. **`var`** – the old way (avoid using it in modern code).  
2. **`let`** – the modern way for variables that can change.  
3. **`const`** – for variables that should **not change**.  

```js
var name = "Abubakr";   // old way
let age = 14;           // can be changed
const country = "Tajikistan"; // cannot be changed
 ```
# 3️⃣ Rules for Naming Variables

Must start with a letter, _, or $.

Cannot start with a number.

Names are case-sensitive (age ≠ Age).

Use camelCase for readability (userName, totalScore).

❌ Bad examples: 1name, var, let
✅ Good examples: userName, my_age, totalScore 

# 4️⃣ Best Practice

✅ Use const by default.

✅ Use let if the value needs to change.

❌ Avoid var in modern JavaScript.