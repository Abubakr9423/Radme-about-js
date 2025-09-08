# 🔄 JavaScript Loops

## 🔰 What is a Loop?
Loops let you **repeat code multiple times** without writing it again and again.

---

## 1️⃣ for Loop
```js
for (let i = 1; i <= 5; i++) {
  console.log("Number: " + i);
}
```
## 2️⃣ while Loop
```js
let i = 1;
while (i <= 5) {
  console.log("Number: " + i);
  i++;
}
```

## 3️⃣ do…while Loop
```js
let i = 1;
do {
  console.log("Number: " + i);
  i++;
} while (i <= 5);
```


Executes at least once, then checks the condition.

## 4️⃣ for…of Loop (ES6)
```js
let fruits = ["Apple", "Banana", "Cherry"];
for (let fruit of fruits) {
  console.log(fruit);
}
```


Iterates over values of an array.