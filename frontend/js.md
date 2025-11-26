# ⚡ JavaScript Cheatsheet  

JavaScript (JS) is a versatile **programming language** used to create dynamic, interactive websites.  
It can manipulate HTML/CSS, handle events, communicate with servers, and much more.

---

## 🚀 Simple JavaScript Example  

A small example that changes text on a button click:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>JS Example</title>
</head>
<body>
  <h1 id="title">Hello JavaScript</h1>
  <button id="changeText">Click Me</button>

  <script>
    const button = document.getElementById('changeText');
    const title = document.getElementById('title');

    button.addEventListener('click', () => {
      title.textContent = 'You clicked the button!';
    });
  </script>
</body>
</html>
```
---
## 📑 Most Used JavaScript Concepts / Methods

| Concept / Method | Description | Example |
|-----------------|-------------|---------|
| `Variables` | Store data using `let`, `const`, or `var` | `let name = "John"; const PI = 3.14;` |
| `Data Types` | Different types of data | `string, number, boolean, object, array` |
| `Functions` | Reusable blocks of code | `function greet() { console.log("Hi"); }` |
| `Arrow Functions` | Shorter syntax for functions | `const sum = (a,b) => a+b;` |
| `DOM Manipulation` | Access & change HTML elements | `document.getElementById('id').textContent` |
| `Events` | Handle user actions | `element.addEventListener('click', fn)` |
| `Loops` | Repeat code | `for`, `while`, `forEach` |
| `Conditionals` | Decision-making | `if/else`, `switch` |
| `Arrays` | Store multiple values | `let arr = [1,2,3]; arr.push(4);` |
| `Objects` | Key-value pairs | `let obj = {name:"John", age:30};` |
| `Template Literals` | String interpolation | `` `Hello ${name}` `` |
| `ES6 Modules` | Import/export code between files | `import {fn} from './file.js';` |
| `Async / Await` | Handle asynchronous code | `const data = await fetch(url);` |
| `Promises` | Manage async operations | `fetch(url).then(res => res.json())` |
| `setTimeout / setInterval` | Delay or repeat execution | `setTimeout(()=>{},1000); setInterval(()=>{},1000);` |
| `Array Methods` | Useful array functions | `map`, `filter`, `reduce`, `forEach` |
| `Object Methods` | Common object functions | `Object.keys(obj), Object.values(obj)` |

--- 
## 📚 Learning Resources

| Resource | Description |
|----------|-------------|
| [JavaScript in 100 Seconds – Fireship](https://www.youtube.com/watch?v=Ukg_U3CnJWI) | A quick 100-second introduction to JavaScript by Fireship. |
| [JavaScript Crash Course – Traversy Media](https://www.youtube.com/watch?v=hdI2bqOjy3c) | Beginner-friendly JS crash course covering fundamentals. |
| [JavaScript Full Course – freeCodeCamp](https://www.youtube.com/watch?v=jS4aFq5-91M) | Complete JS course from freeCodeCamp (8 hours). |

| [MDN JavaScript Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript) | Official JavaScript documentation with examples. |

| [Awesome JavaScript – GitHub](https://github.com/sorrycc/awesome-javascript) | Curated list of awesome JS libraries, resources, and tools. |
---
