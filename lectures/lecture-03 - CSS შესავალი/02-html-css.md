### **1. Inline CSS** – when the style is written directly inside the HTML tag using the `style` attribute.

```html
<p style="color: blue; font-size: 20px;">
  This is a paragraph with inline CSS.
</p>
```

---

### **2. Internal CSS** – when the CSS is written inside a `<style>` tag within the `<head>` section of the HTML document.

```html
<!DOCTYPE html>
<html>
  <head>
    <style>
      p {
        color: green;
        font-size: 18px;
      }
    </style>
  </head>
  <body>
    <p>This is a paragraph with internal CSS.</p>
  </body>
</html>
```

---

### **3. External CSS** – when the CSS is placed in a separate `.css` file and linked to the HTML file using a `<link>` tag.

**style.css**

```css
p {
  color: red;
  font-size: 22px;
}
```

**index.html**

```html
<!DOCTYPE html>
<html>
  <head>
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <p>This is a paragraph with external CSS.</p>
  </body>
</html>
```

---

რეკომენდირებულია **external CSS**, რადგან ასე კოდი უფრო სუფთაა და ადვილად მართვადი.
