# 📜 jQuery Cheatsheet  

jQuery is a JavaScript library that simplifies HTML document traversal, event handling, and animations.  
It lets you write less code to achieve common tasks.

---

## 1. Simple Example Using jQuery  

Here’s a small HTML page that changes text color when you click a button using jQuery:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>jQuery Example</title>
  <!-- jQuery CDN -->
  <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
</head>
<body>
  <h1 id="title">Hello jQuery</h1>
  <button id="changeColor">Change Color</button>

  <script>
    // Wait for document to load
    $(document).ready(function(){
      $('#changeColor').click(function(){
        $('#title').css('color', 'blue');
      });
    });
  </script>
</body>
</html>
```
---
# Most Used jQuery Methods  

| Method | Description | Example |
|--------|-------------|---------|
| `$(selector)` | Select elements in the DOM. | `$('#id')`, `$('.class')`, `$('p')` |
| `.ready(fn)` | Run code when the DOM is loaded. | `$(document).ready(function(){ ... });` |
| `.click(fn)` | Bind a click event handler. | `$('#btn').click(function(){ ... });` |
| `.on(event, fn)` | Attach an event handler (modern way). | `$('#el').on('mouseenter', function(){ ... });` |
| `.hide()` / `.show()` | Hide or show selected elements. | `$('#el').hide();` |
| `.toggle()` | Toggle element visibility. | `$('#el').toggle();` |
| `.css(prop, value)` | Get or set CSS styles. | `$('#el').css('color','red');` |
| `.addClass(class)` | Add a CSS class. | `$('#el').addClass('active');` |
| `.removeClass(class)` | Remove a CSS class. | `$('#el').removeClass('active');` |
| `.toggleClass(class)` | Toggle a CSS class on/off. | `$('#el').toggleClass('active');` |
| `.attr(name, value)` | Get or set an attribute. | `$('#img').attr('src','new.jpg');` |
| `.removeAttr(name)` | Remove an attribute. | `$('#img').removeAttr('alt');` |
| `.html(content)` | Get or set inner HTML. | `$('#el').html('<b>Hello</b>');` |
| `.text(content)` | Get or set text content. | `$('#el').text('Hi');` |
| `.val(value)` | Get or set form input value. | `$('#input').val('New text');` |
| `.append(content)` | Insert content at end of element. | `$('#list').append('<li>Item</li>');` |
| `.prepend(content)` | Insert content at start of element. | `$('#list').prepend('<li>First</li>');` |
| `.fadeIn()` / `.fadeOut()` | Fade in/out animation. | `$('#el').fadeOut();` |
| `.slideDown()` / `.slideUp()` | Slide animation. | `$('#el').slideUp();` |
| `.animate(props, duration)` | Custom animation of CSS properties. | `$('#el').animate({width:'200px'},1000);` |
| `.each(fn)` | Loop over elements. | `$('li').each(function(){ ... });` |
| `.parent()` / `.children()` / `.find()` | DOM traversal. | `$('#el').find('p');` |
| `.ajax(options)` | Perform AJAX requests. | `$.ajax({url:'data.json',success:fn});` |

> These are the most common jQuery methods you’ll see in everyday frontend development.

---

## 📚 Learning Resources  

Here are some helpful resources to learn jQuery:

| Resource | Description |
|----------|-------------|
| [The Legend of jQuery in 100 Seconds – Fireship](https://www.youtube.com/watch?v=UU-GebNqdbg) | A quick 100-second summary of jQuery's history and usage by Fireship. |
| [jQuery Crash Course – Traversy Media](https://www.youtube.com/watch?v=2OMzGhl9bEg) | A beginner-friendly crash course covering the basics of jQuery. |
| [jQuery Tutorial – freeCodeCamp](https://www.youtube.com/watch?v=BWXggB-T1jQ) | A full jQuery course for beginners. |
| [jQuery Official Documentation](https://api.jquery.com/) | The official jQuery API reference and docs. |
| [jQuery Learning Center](https://learn.jquery.com/) | Official tutorials and guides from the jQuery team. |
| [Awesome jQuery – GitHub](https://github.com/petk/awesome-jquery) | A curated list of awesome jQuery resources, plugins, and tools. |

---
