# CSS  

CSS (Cascading Style Sheets) is used to **style HTML elements** — controlling layout, colors, fonts, spacing, and more.  
It separates content (HTML) from design (CSS), making websites more maintainable and visually appealing.

---

## 🚀 Simple CSS Example  

A small HTML + CSS snippet:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CSS Example</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #f0f0f0;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }
    .card {
      background-color: white;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 4px 6px rgba(0,0,0,0.1);
      text-align: center;
    }
    .btn {
      background-color: #007bff;
      color: white;
      padding: 10px 20px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }
    .btn:hover {
      background-color: #0056b3;
    }
  </style>
</head>
<body>
  <div class="card">
    <h1>Hello CSS</h1>
    <p>This is a simple styled card.</p>
    <button class="btn">Click Me</button>
  </div>
</body>
</html>
```
---
## 📑 Most Used CSS Concepts / Properties

| Concept / Property | Description | Example |
|-------------------|-------------|---------|
| `color` | Text color | `color: red;` |
| `background-color` | Background color | `background-color: #f0f0f0;` |
| `font-family` | Set font | `font-family: Arial, sans-serif;` |
| `font-size` | Text size | `font-size: 16px;` |
| `margin` / `padding` | Spacing outside / inside elements | `margin: 10px; padding: 20px;` |
| `border` | Border around elements | `border: 1px solid black;` |
| `border-radius` | Rounded corners | `border-radius: 10px;` |
| `box-shadow` | Shadow effect | `box-shadow: 0 4px 6px rgba(0,0,0,0.1);` |
| `display` | Element display type | `display: flex;` |
| `flex` | Flexbox layout | `display: flex; justify-content: center;` |
| `grid` | CSS Grid layout | `display: grid; grid-template-columns: 1fr 1fr;` |
| `position` | Positioning elements | `position: absolute; top: 0; left: 0;` |
| `z-index` | Stack order | `z-index: 10;` |
| `overflow` | Scroll / hide overflow | `overflow: hidden;` |
| `transition` | Smooth animations | `transition: all 0.3s ease;` |
| `transform` | Rotate, scale, translate | `transform: rotate(45deg);` |
| `animation` | Keyframe animations | `animation: fade 2s infinite;` |

---
## 📚 Learning Resources

| Resource | Description |
|----------|-------------|
| [CSS in 100 Seconds – Fireship](https://www.youtube.com/watch?v=1Rs2ND1ryYc) | A super quick 100-second introduction to CSS by Fireship. |
| [CSS Crash Course – Traversy Media](https://www.youtube.com/watch?v=yfoY53QXEnI) | Beginner-friendly full CSS crash course. |
| [CSS Full Course – freeCodeCamp](https://www.youtube.com/watch?v=ieTHC78giGQ) | Complete CSS course from freeCodeCamp (4 hours). |
| [MDN CSS Docs](https://developer.mozilla.org/en-US/docs/Web/CSS) | Official CSS documentation with examples. |
| [Awesome CSS – GitHub](https://github.com/awesome-css-group/awesome-css) | Curated list of awesome CSS resources, tools, and frameworks. |
---
