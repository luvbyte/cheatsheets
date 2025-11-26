# 🎨 Tailwind CSS Utility Cheatsheet

Tailwind CSS is a utility-first CSS framework. It lets you style elements directly in your HTML using pre-defined classes.

---

## 🚀 Quick Start

Here's a small webpage built with Tailwind CSS utilities:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Tailwind Example</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100 flex items-center justify-center h-screen">
  <div class="bg-white shadow-lg rounded-xl p-6 max-w-sm text-center">
    <h1 class="text-2xl font-bold text-gray-800 mb-4">Hello Tailwind</h1>
    <p class="text-gray-600 mb-6">This is a simple card styled with Tailwind CSS utilities.</p>
    <button class="bg-blue-500 hover:bg-blue-600 text-white font-medium py-2 px-4 rounded">
      Click Me
    </button>
  </div>
</body>
</html>
```

---

## 🎯 Common Utility Classes

| Category | Class (Pattern) | Description | Example |
|----------|-----------------|-------------|---------|
| **Background** | `bg-{color}` | Set background color | `bg-gray-100`, `bg-blue-500` |
| **Text Color** | `text-{color}` | Set text color | `text-gray-700`, `text-white` |
| **Font Weight** | `font-{weight}` | Font weight (light, medium, bold) | `font-bold` |
| **Font Size** | `text-{size}` | Text size (sm, base, lg, xl…) | `text-2xl` |
| **Padding** | `p-{n}` `px-{n}` `py-{n}` | Add padding (all / x-axis / y-axis) | `p-4`, `px-6`, `py-2` |
| **Margin** | `m-{n}` `mx-{n}` `my-{n}` | Add margin (all / x-axis / y-axis) | `m-4`, `mx-auto` |
| **Width & Height** | `w-{n}` `h-{n}` | Control width and height | `w-full`, `h-screen` |
| **Border** | `border` `border-{color}` | Add border and color | `border border-gray-300` |
| **Border Radius** | `rounded` `rounded-lg` `rounded-full` | Add rounded corners | `rounded-xl` |
| **Shadow** | `shadow` `shadow-md` `shadow-lg` | Add box shadows | `shadow-lg` |
| **Flexbox** | `flex` `items-{pos}` `justify-{pos}` | Flex container and alignment | `flex items-center justify-between` |
| **Grid** | `grid` `grid-cols-{n}` `gap-{n}` | Grid layout and spacing | `grid grid-cols-3 gap-4` |
| **Hover Effects** | `hover:bg-{color}` | Change bg on hover | `hover:bg-blue-600` |
| **Cursor** | `cursor-pointer` | Show pointer cursor | `cursor-pointer` |
| **Position** | `absolute` `relative` `top-{n}` `left-{n}` | Control element position | `absolute top-0 left-0` |
| **Transition** | `transition` `duration-{n}` | Smooth transitions | `transition duration-300` |

> Replace `{color}`, `{size}`, `{n}`, `{weight}`, `{pos}` with actual values from Tailwind's scale.

---

## 🏗️ Layout & Spacing

| Concept | Description | Example |
|---------|-------------|---------|
| **Container** | Responsive container with padding | `<div class="container mx-auto">` |
| **Flexbox** | One-dimensional layout | `flex`, `flex-row`, `flex-col` |
| **Grid** | Two-dimensional layout | `grid`, `grid-cols-4`, `gap-4` |
| **Display** | Element display behavior | `block`, `inline`, `hidden` |
| **Overflow** | Content overflow handling | `overflow-hidden`, `overflow-scroll` |
| **Position** | Element positioning | `relative`, `absolute`, `fixed` |

---

## 💡 Responsive Design

| Breakpoint Prefix | Screen Width | Usage |
|------------------|--------------|-------|
| `sm:` | 640px+ | Small screens |
| `md:` | 768px+ | Medium screens |
| `lg:` | 1024px+ | Large screens |
| `xl:` | 1280px+ | Extra large screens |
| `2xl:` | 1536px+ | 2X large screens |

**Example:**
```html
<div class="w-full md:w-1/2 lg:w-1/3">
  Responsive column that changes width
</div>
```

---

## 📚 Learning Resources

| Resource | Description |
|----------|-------------|
| [Tailwind CSS in 100 Seconds – Fireship](https://www.youtube.com/watch?v=mr15Xzb1Ook) | A super quick 100-second introduction to Tailwind CSS by Fireship. |
| [Tailwind CSS Full Course – freeCodeCamp](https://www.youtube.com/watch?v=lCxcTsOHrjo) | A complete 3-hour Tailwind CSS course. |
| [Tailwind CSS Crash Course – Traversy Media](https://www.youtube.com/watch?v=dFgzHOX84xQ) | A beginner-friendly crash course covering the basics of Tailwind CSS. |
| [Tailwind CSS From Scratch – The Net Ninja](https://www.youtube.com/playlist?list=PL4cUxeGkcC9hH1tAjyUPZPjbj-7s200a4) | A full playlist covering Tailwind CSS step by step. |
| [Tailwind CSS Documentation](https://tailwindcss.com/docs) | The official documentation — always up to date. |
| [Awesome Tailwind CSS – GitHub](https://github.com/aniftyco/awesome-tailwindcss) | A curated list of awesome Tailwind CSS resources, tools, plugins, and starters. |

---