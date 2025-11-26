# 🌐 HTML Tags Cheatsheet

Below is a list of commonly used HTML tags, each with a simple description and example.

---

## 🏗️ Document Structure

| Tag | Description | Example |
|------|-------------|---------|
| `<!DOCTYPE html>` | Declares the HTML version. | `<!DOCTYPE html>` |
| `<html>` | Root element of an HTML document. | `<html> ... </html>` |
| `<head>` | Contains metadata (not displayed). | `<head><title>Title</title></head>` |
| `<title>` | Sets the page title in browser tab. | `<title>My Page</title>` |
| `<body>` | Contains all visible content. | `<body> ... </body>` |

---

## 📝 Text Elements

| Tag | Description | Example |
|------|-------------|---------|
| `<h1>`–`<h6>` | Headings, from largest (h1) to smallest (h6). | `<h1>Main Title</h1>` |
| `<p>` | Paragraph text. | `<p>This is a paragraph.</p>` |
| `<span>` | Inline container for text. | `<span>highlight</span>` |
| `<br>` | Line break. | `First line<br>Second line` |
| `<hr>` | Horizontal rule (divider). | `<hr>` |
| `<strong>` | Bold important text. | `<strong>Important</strong>` |
| `<em>` | Emphasize (italic). | `<em>italic</em>` |
| `<mark>` | Highlighted text. | `<mark>highlight</mark>` |
| `<small>` | Smaller text. | `<small>note</small>` |
| `<del>` | Deleted/strikethrough text. | `<del>Old price</del>` |
| `<ins>` | Inserted/underlined text. | `<ins>New price</ins>` |
| `<blockquote>` | Quotation block. | `<blockquote>Quote</blockquote>` |
| `<cite>` | Citation reference. | `<cite>Source</cite>` |
| `<code>` | Inline code snippet. | `<code>console.log()</code>` |
| `<pre>` | Preformatted text. | `<pre>  keeps  spacing</pre>` |

---

## 🔗 Links & Navigation

| Tag | Description | Example |
|------|-------------|---------|
| `<a>` | Hyperlink. | `<a href="https://example.com">Visit</a>` |
| `<ul>` | Unordered list (bullets). | `<ul><li>Item</li></ul>` |
| `<ol>` | Ordered list (numbers). | `<ol><li>Item</li></ol>` |
| `<li>` | List item. | `<li>Item</li>` |
| `<dl>` | Definition list. | `<dl><dt>HTML</dt><dd>Markup language</dd></dl>` |
| `<dt>` | Term in a definition list. | `<dt>HTML</dt>` |
| `<dd>` | Description in a definition list. | `<dd>Markup language</dd>` |

---

## 📸 Media & Content

| Tag | Description | Example |
|------|-------------|---------|
| `<img>` | Displays an image. | `<img src="image.jpg" alt="description">` |
| `<figure>` | Groups media with caption. | `<figure><img src="img.jpg"><figcaption>Caption</figcaption></figure>` |
| `<figcaption>` | Caption for a figure. | `<figcaption>Caption</figcaption>` |
| `<audio>` | Embed audio. | `<audio controls src="audio.mp3"></audio>` |
| `<video>` | Embed video. | `<video controls src="video.mp4"></video>` |
| `<source>` | Multiple media sources. | `<source src="movie.mp4" type="video/mp4">` |
| `<track>` | Text tracks for video/audio. | `<track src="subtitles.vtt" kind="subtitles">` |
| `<iframe>` | Embed another page. | `<iframe src="https://example.com"></iframe>` |

---

## 📊 Data Tables

| Tag | Description | Example |
|------|-------------|---------|
| `<table>` | Table container. | `<table> ... </table>` |
| `<tr>` | Table row. | `<tr><td>Cell</td></tr>` |
| `<td>` | Table cell (data). | `<td>Cell</td>` |
| `<th>` | Table header cell. | `<th>Header</th>` |
| `<thead>` | Header section of table. | `<thead>...</thead>` |
| `<tbody>` | Body section of table. | `<tbody>...</tbody>` |
| `<tfoot>` | Footer section of table. | `<tfoot>...</tfoot>` |
| `<caption>` | Table caption. | `<caption>My Table</caption>` |

---

## 📝 User Input Forms

| Tag | Description | Example |
|------|-------------|---------|
| `<form>` | Form container. | `<form action="/submit"></form>` |
| `<input>` | Input field. | `<input type="text" name="username">` |
| `<label>` | Label for input. | `<label for="name">Name</label>` |
| `<textarea>` | Multiline text input. | `<textarea></textarea>` |
| `<button>` | Button. | `<button>Click</button>` |
| `<select>` | Dropdown list. | `<select><option>Item</option></select>` |
| `<option>` | Option in dropdown. | `<option value="1">One</option>` |
| `<optgroup>` | Group of options. | `<optgroup label="Group"><option>1</option></optgroup>` |
| `<fieldset>` | Group related inputs. | `<fieldset>...</fieldset>` |
| `<legend>` | Caption for fieldset. | `<legend>Info</legend>` |
| `<datalist>` | Predefined input options. | `<datalist id="browsers"><option>Chrome</option></datalist>` |
| `<output>` | Display output. | `<output>Result</output>` |
| `<progress>` | Progress bar. | `<progress value="70" max="100"></progress>` |
| `<meter>` | Measurement within range. | `<meter value="0.6">60%</meter>` |

---

## 🏗️ Layout Elements

| Tag | Description | Example |
|------|-------------|---------|
| `<header>` | Page or section header. | `<header>Header</header>` |
| `<nav>` | Navigation links. | `<nav>...</nav>` |
| `<main>` | Main content area. | `<main>...</main>` |
| `<section>` | Thematic grouping. | `<section>...</section>` |
| `<article>` | Self-contained article. | `<article>...</article>` |
| `<aside>` | Side content. | `<aside>...</aside>` |
| `<footer>` | Footer section. | `<footer>...</footer>` |
| `<div>` | Generic block container. | `<div>...</div>` |

---

## ⚡ Interactive Elements

| Tag | Description | Example |
|------|-------------|---------|
| `<script>` | Embed or link JavaScript. | `<script src="app.js"></script>` |
| `<noscript>` | Fallback for disabled JS. | `<noscript>Please enable JS</noscript>` |

---

## 🛠️ Meta & Resources

| Tag | Description | Example |
|------|-------------|---------|
| `<link>` | External resource (CSS). | `<link rel="stylesheet" href="style.css">` |
| `<style>` | Internal CSS. | `<style>body{}</style>` |
| `<meta>` | Metadata like charset, viewport. | `<meta charset="UTF-8">` |
| `<base>` | Base URL for links. | `<base href="https://example.com/">` |

---

## 📚 Learning Resources  

Here are some helpful resources to learn HTML:

| Resource | Description |
|----------|-------------|
| [HTML in 100 Seconds – Fireship](https://www.youtube.com/watch?v=ok-plXXHlWw) | A super quick 100-second introduction to HTML by Fireship. |
| [HTML Crash Course – Traversy Media](https://www.youtube.com/watch?v=UB1O30fR-EE) | A beginner-friendly HTML crash course covering all basics. |
| [HTML Full Course – freeCodeCamp](https://www.youtube.com/watch?v=pQN-pnXPaVg) | A complete 2-hour HTML5 course from freeCodeCamp. |

| [Learn HTML – MDN Web Docs](https://developer.mozilla.org/en-US/docs/Learn/HTML) | Free interactive HTML tutorials from Mozilla Developer Network. |
| [HTML5 Specification – WHATWG](https://html.spec.whatwg.org/multipage/) | The official living HTML standard/specification. |

| [Awesome HTML – GitHub](https://github.com/diegocard/awesome-html5) | A curated list of awesome HTML5 resources, tools, and frameworks. |

---
