# 💚 Vue.js Cheatsheet  

Vue.js is a **progressive JavaScript framework** for building user interfaces.  
It is component-based, reactive, and focuses on simplicity and flexibility.

---

## 🚀 Simple Vue Example  

A small Vue component that shows a counter:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Vue 3 Counter</title>
</head>
<body>
  <div id="app">
    <h1>{{ message }}</h1>
    <p>Count: {{ count }}</p>
    <button @click="increment">Increase</button>
  </div>

  <!-- Vue 3 Global Build -->
  <script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
  <script>
    const { createApp } = Vue;

    createApp({
      data() {
        return {
          message: "Hello Vue",
          count: 0
        };
      },
      methods: {
        increment() {
          this.count++;
        }
      }
    }).mount('#app');
  </script>
</body>
</html>
```
---
## 📑 Most Used Vue Concepts / Directives

| Concept / Directive | Description | Example |
|-------------------|-------------|---------|
| `v-bind` | Bind attribute dynamically | `<img :src="imageUrl">` |
| `v-model` | Two-way data binding | `<input v-model="name">` |
| `v-if` / `v-else-if` / `v-else` | Conditional rendering | `<p v-if="show">Visible</p>` |
| `v-for` | Render lists | `<li v-for="item in items" :key="item.id">{{ item.name }}</li>` |
| `v-on` / `@event` | Listen to events | `<button @click="handleClick">Click</button>` |
| `computed` | Computed properties | `computed: { reversed: () => this.text.split('').reverse().join('') }` |
| `watch` | Watch data changes | `watch: { count(newVal) { ... } }` |
| `methods` | Component methods | `methods: { increment() { this.count++; } }` |
| `props` | Pass data to components | `<Child :title="parentTitle"/>` |
| `emits` | Emit events to parent | `this.$emit('update', value)` |
| `components` | Register child components | `components: { ChildComponent }` |
| `ref` | Reference DOM element or component | `<input ref="inputEl"> this.$refs.inputEl.focus();` |
| `v-show` | Conditional display (CSS) | `<p v-show="isVisible">Visible</p>` |
| `Teleport` | Render element outside parent | `<teleport to="body"><Modal/></teleport>` |

---
## 📚 Learning Resources

| Resource | Description |
|----------|-------------|
| [Vue.js in 100 Seconds – Fireship](https://www.youtube.com/watch?v=FXpIoQ_rT_c) | A quick 100-second introduction to Vue.js by Fireship. |
| [Vue 3 Crash Course – Traversy Media](https://www.youtube.com/watch?v=ZqgiuPt5QZo) | Beginner-friendly Vue 3 crash course covering fundamentals. |
| [Vue 3 Full Course – freeCodeCamp](https://www.youtube.com/watch?v=qZXt1Aom3Cs) | Complete Vue 3 course from freeCodeCamp. |

| [Vue.js Official Docs](https://vuejs.org/) | Official Vue.js documentation with examples. |

| [Awesome Vue – GitHub](https://github.com/vuejs/awesome-vue) | Curated list of awesome Vue.js resources, libraries, and tools. |
---
