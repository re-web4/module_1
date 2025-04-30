## 🌱 `:root` Pseudo-Class and CSS Variables – Explained

This HTML document demonstrates the use of the `:root` pseudo-class in CSS to define and manage global style variables. Let's walk through the key parts:

---

### ✅ What is `:root`?

- `:root` is a special CSS pseudo-class that matches the document's root element, which is usually the `<html>` tag.
- It is commonly used to define **global CSS variables** that can be reused throughout the entire stylesheet.

---

### 🛠️ Declaring CSS Variables

Inside the `<style>` block, the `:root` selector is used to define several CSS custom properties (variables):

```css
:root {
  --primary-color: #3498db;
  --secondary-color: #2ecc71;
  --text-color: #333;
  --background-color: #f4f4f4;
  --font-size: 16px;
}
```

These variables hold values for colors and font size, making it easy to manage and update styles consistently.

---

### 🎨 Applying the Variables

The variables are used in different elements via the `var()` function:

```css
body {
  background-color: var(--background-color);
  color: var(--text-color);
  font-size: var(--font-size);
  font-family: Arial, sans-serif;
  margin: 0;
  padding: 0;
}
```

- `body` uses the global background color, text color, and font size.
- This keeps the base styling clean and centralized.

For headings:

```css
h1 {
  color: var(--primary-color);
  font-size: calc(var(--font-size) * 2);
  text-align: center;
  margin: 20px 0;
}
```

- The `h1` element uses the primary color and doubles the base font size using `calc()`.

For emphasized or highlighted text:

```css
.highlight {
  color: var(--secondary-color);
}
```

- Any element with the `highlight` class uses the secondary color.

---

### 📱 Responsive Design with `:root`

A media query is used to override some root variables for smaller screen sizes:

```css
@media (max-width: 768px) {
  :root {
    --font-size: 14px;
    --background-color: #e8e8e8;
  }
}
```

- On screens 768px or narrower, the font size and background color are updated.
- This is a clean and scalable way to make your design responsive — no need to change individual styles, just update the variable values!

---

### 🧪 HTML Output

The HTML includes a heading and two paragraphs:

```html
<h1>Welcome to the :root Example</h1>
<p>
  This is a demonstration of using the <code>:root {}</code> pseudo-class to
  define global styles.
</p>
<p>
  For example, you can highlight important text like this:
  <span class="highlight">Look at me!</span>
</p>
```

- The heading uses the primary color and larger text.
- Paragraphs use the base font size.
- The highlighted span uses the secondary color.

---

### 📌 Summary

- `:root` allows defining global CSS variables.
- These variables help maintain consistency and make updates easier.
- Use `var()` to apply them, and `calc()` to do math with them.
- You can override variable values in media queries for responsive designs.

This is a great pattern for scalable and maintainable CSS in modern web development.
