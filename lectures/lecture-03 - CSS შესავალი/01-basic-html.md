### **1. `<h1>` to `<h6>` — Headings**

Headings define the structure and hierarchy of your content.

- `<h1>` is the **most important** (usually the main title of the page), and `<h6>` is the **least important**.
- Search engines (SEO) and screen readers use headings to understand content structure.

```html
<h1>Main Heading</h1>
<h2>Subheading</h2>
<h3>Section Title</h3>
```

✅ Best practice: Use only **one `<h1>`** per page to represent the main topic.

---

### **2. `<p>` — Paragraph**

Defines a paragraph of text.

- Automatically adds vertical spacing before and after the content.
- Ideal for readable, structured blocks of text.

```html
<p>This is a paragraph of text that forms part of a document.</p>
```

📝 Use multiple `<p>` elements rather than line breaks for separate thoughts or ideas.

---

### **3. `<a>` — Anchor (Links)**

Used to create hyperlinks to other pages, sites, or sections.

```html
<a href="https://www.google.com">Visit Google</a>
```

- `href` defines the URL.
- You can also link to **page anchors**, like `href="#section1"`.
- Add `target="_blank"` to open links in a new tab.

🔗 Tip: Use descriptive link text (not just "click here").

---

### **4. `<img>` — Image**

Embeds images into the page.

```html
<img src="image.jpg" alt="A description of the image" />
```

- `src`: Path to the image file.
- `alt`: Describes the image for accessibility and when the image cannot be loaded.

📷 Always include `alt` text for SEO and screen readers.

---

### **5. `<ul>`, `<ol>`, `<li>` — Lists**

For grouping items in list format.

```html
<ul>
  <!-- Unordered list (bullets) -->
  <li>Apple</li>
  <li>Banana</li>
</ul>

<ol>
  <!-- Ordered list (numbers) -->
  <li>First</li>
  <li>Second</li>
</ol>
```

- `<ul>`: No specific order (bullets).
- `<ol>`: Ordered steps or ranking (numbers).
- `<li>`: List item inside either type.

📌 Nesting lists is allowed for sub-points.

---

### **6. `<div>` — Division**

A generic **block-level** container for organizing or styling content.

```html
<div class="box">
  <p>This is inside a div.</p>
</div>
```

- Commonly used with CSS or JavaScript.
- Has no visual effect on its own but helps structure the layout.

🧱 Think of `<div>` as a "box" to wrap other elements.

---

### **7. `<span>` — Inline Container**

A generic **inline** container for styling small chunks of content.

```html
<p>This is <span style="color: red;">red text</span>.</p>
```

- Doesn't create a new line (unlike `<div>`).
- Useful for applying styles or scripting specific text inside other elements.

🎨 Use it when you only want to affect a **part** of a sentence.

---

### **8. `<br>` — Line Break**

Forces a line break **within** an element (like a paragraph).

```html
<p>Line one<br />Line two</p>
```

- Does not create a new block of text.
- Self-closing: `<br />` or `<br>` (both work in modern HTML).

⚠️ Don’t overuse it for layout. Use CSS for spacing whenever possible.

---

### **9. `<strong>` and `<em>` — Emphasis and Importance**

Used to semantically emphasize text:

```html
<p><strong>Important:</strong> Read the instructions.</p>
<p><em>This is emphasized text.</em></p>
```

- `<strong>`: Strong importance (usually bold).
- `<em>`: Emphasis (usually italic).

🧠 These tags are meaningful for screen readers and accessibility.

---

### **10. `<input>` — Form Input**

Used in forms to accept various types of user input.

```html
<input type="text" placeholder="Enter your name" />
```

- Common types: `text`, `password`, `email`, `checkbox`, `radio`, `file`, etc.
- `placeholder`: Shows a hint inside the input field.
- Often used with `<label>` for accessibility.

🔒 For passwords: `<input type="password" />`

---

### **11. `<button>` — Clickable Button**

Triggers actions like form submission or running JavaScript.

```html
<button>Click Me!</button>
```

- Can be styled easily.
- Works inside forms or independently with event listeners.

🖱 Tip: Use `type="submit"` or `type="button"` to control behavior inside forms.

### **12. `<label>` — Form Label**

Associates text with a form control (like `<input>` or `<select>`):

```html
<label for="username">Username:</label> <input type="text" id="username" />
```

- Improves **accessibility** and user experience.
- The `for` attribute must match the `id` of the input it labels.

🧑‍💻 Clicking the label also focuses the corresponding input field.

---

### **13. `<form>` — Form Container**

Groups input elements and handles data submission:

```html
<form action="/submit" method="POST">
  <label for="email">Email:</label>
  <input type="email" id="email" name="email" />
  <button type="submit">Send</button>
</form>
```

- `action`: Where to send the form data.
- `method`: HTTP method (`GET` or `POST`).
- Often used with JavaScript for custom form handling.

📨 Crucial for any user-input-based website.

---

### **14. `<textarea>` — Multi-line Text Input**

Lets users write longer text entries (like messages or comments):

```html
<label for="message">Message:</label>
<textarea id="message" rows="4" cols="50"></textarea>
```

- Supports attributes like `rows`, `cols`, `placeholder`.

📝 Use this instead of `<input type="text">` for longer content.

---

### **15. `<select>` and `<option>` — Dropdown Menu**

Used for dropdown lists with multiple predefined choices:

```html
<label for="fruit">Choose a fruit:</label>
<select id="fruit">
  <option value="apple">Apple</option>
  <option value="banana">Banana</option>
</select>
```

- Useful when the user must pick one (or multiple, with `multiple`) values.
- `<option>` defines each selectable item.

🍎 Great for limiting user input to valid choices.

---

### **16. `<header>`, `<footer>`, `<main>`, `<nav>`, `<section>`, `<article>` — Semantic Layout Tags**

These elements give **meaningful structure** to the page:

```html
<header>Website Header</header>
<nav>Navigation Links</nav>
<main>
  <section>
    <article>
      <h2>Blog Post</h2>
      <p>Post content...</p>
    </article>
  </section>
</main>
<footer>Footer Content</footer>
```

- Helps with SEO and accessibility.
- Replaces generic `<div>` in many cases.

📐 Semantic tags = better organized, readable, and accessible code.

---

### **17. `<hr>` — Horizontal Rule**

Creates a thematic break (a horizontal line):

```html
<p>First section</p>
<hr />
<p>Second section</p>
```

- Often used to divide content.
- Self-closing tag.

➖ Use it to signal a change in topic or visual separation.

---
