## ✅ Width and Height in CSS

You can control the size of an element using `width` and `height`:

```css
.box {
  width: 200px;
  height: 100px;
  background-color: lightblue;
}
```

This makes a box 200 pixels wide and 100 pixels tall.

---

## ✅ CSS Units (with examples)

Here’s a breakdown of **popular CSS units**:

| Unit  | What it means                     | Example              | Relative to                         |
| ----- | --------------------------------- | -------------------- | ----------------------------------- |
| `px`  | Pixels                            | `width: 100px;`      | Fixed size (screen pixels)          |
| `%`   | Percent                           | `width: 50%;`        | Relative to parent element          |
| `em`  | Relative to element’s font size   | `padding: 2em;`      | Its own `font-size` or parent’s     |
| `rem` | Root em (based on root font size) | `font-size: 1.5rem;` | Always relative to `html` font size |
| `vh`  | Viewport height                   | `height: 100vh;`     | 1% of screen height                 |
| `vw`  | Viewport width                    | `width: 100vw;`      | 1% of screen width                  |

---

## 💡 Quick Examples

### `px` — Fixed size

```css
div {
  width: 200px;
  height: 100px;
}
```

### `%` — Relative to parent

```css
.parent {
  width: 400px;
}

.child {
  width: 50%; /* 200px if parent is 400px */
}
```

### `em` vs `rem`

```css
/* Base font-size in html */
html {
  font-size: 16px;
}

/* em is relative to parent */
.parent {
  font-size: 20px;
}
.child {
  font-size: 2em; /* 40px (20 * 2) */
}

/* rem is relative to root (html) */
.another {
  font-size: 2rem; /* 32px (16 * 2) */
}
```

### `vh` / `vw` — Screen-based

```css
.fullscreen {
  width: 100vw; /* full screen width */
  height: 100vh; /* full screen height */
}
```

---

## 🤯 Tip

- Use `px` for **exact sizes**.
- Use `%` for **flexible layout** inside containers.
- Use `rem` for **scalable text** (preferred over `em`).
- Use `vh/vw` for **full screen designs**.

---
