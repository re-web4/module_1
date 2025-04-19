## ✏️ **Basic CSS Text Properties**

### 1. **Text Size**

```css
p {
  font-size: 16px; /* or use rem: 1rem */
}
```

You can also use:

- `px`: fixed size
- `rem`: relative to root (`html`) font-size
- `em`: relative to parent font-size

---

### 2. **Font Family**

```css
body {
  font-family: Arial, sans-serif;
}
```

Good practice: Use **fallbacks** (`sans-serif`, `serif`, etc.)

---

### 3. **Text Color**

```css
h1 {
  color: #333; /* Hex */
}

p {
  color: red; /* Named color */
}
```

You can use `#hex`, `rgb()`, `hsl()`, or named colors.

---

### 4. **Text Alignment**

```css
.text-left {
  text-align: left;
}
.text-center {
  text-align: center;
}
.text-right {
  text-align: right;
}
.text-justify {
  text-align: justify;
}
```

---

### 5. **Text Decoration**

```css
a {
  text-decoration: none; /* remove underline */
}

.underline {
  text-decoration: underline;
}
```

Options: `none`, `underline`, `line-through`, `overline`

---

### 6. **Font Weight**

```css
.bold {
  font-weight: bold; /* or 700 */
}
.light {
  font-weight: 300; /* lighter text */
}
```

Common values: `normal`, `bold`, `lighter`, or numbers (100–900)

---

### 7. **Text Transform**

```css
.uppercase {
  text-transform: uppercase;
}
.lowercase {
  text-transform: lowercase;
}
.capitalize {
  text-transform: capitalize;
}
```

---

### 8. **Letter Spacing & Line Height**

Here are examples of how you can use the `letter-spacing` and `line-height` properties in CSS:

### **1. `letter-spacing` Examples**

```css
/* Default spacing */
p.default-spacing {
  letter-spacing: normal;
}

/* Increase spacing */
p.increased-spacing {
  letter-spacing: 2px;
}

/* Decrease spacing */
p.decreased-spacing {
  letter-spacing: -1px;
}
```

### **2. `line-height` Examples**

```css
/* Default line height */
p.default-line-height {
  line-height: normal;
}

/* Set line height as a multiplier */
p.multiplier-line-height {
  line-height: 1.8; /* 1.8 times the font size */
}

/* Set line height as a fixed value */
p.fixed-line-height {
  line-height: 24px; /* Fixed height in pixels */
}

/* Set line height as a percentage */
p.percentage-line-height {
  line-height: 150%; /* 150% of the font size */
}
```

### **Combined Example**

```css
p {
  font-size: 16px;
  letter-spacing: 1px; /* Slightly increase letter spacing */
  line-height: 1.6; /* Increase line height for better readability */
}
```

---

## 📦 Full Example

```html
<style>
  body {
    font-family: "Segoe UI", sans-serif;
    font-size: 16px;
    line-height: 1.5;
    color: #222;
    padding: 20px;
  }

  h1 {
    text-align: center;
    font-size: 2rem;
    text-transform: uppercase;
    color: #0055ff;
  }

  p {
    font-size: 1rem;
    line-height: 1.6;
    letter-spacing: 0.5px;
    text-align: justify;
  }

  a {
    color: #ff0066;
    text-decoration: none;
  }

  a:hover {
    text-decoration: underline;
  }
</style>

<h1>My First CSS Heading</h1>
<p>
  This is a paragraph to demonstrate basic text formatting in CSS. You can
  control font size, color, spacing, and more. <a href="#">Here's a link</a> as
  well!
</p>
```
