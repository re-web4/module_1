## 🎨 CSS Colors

Colors in CSS are used to style text, backgrounds, borders, shadows, and more. You can define colors in multiple formats:

---

## 🔹 1. **Color Keywords**

CSS provides **named colors** like:

```css
color: red;
background-color: blue;
border-color: green;
```

Some popular color keywords:

- `black`
- `white`
- `red`
- `green`
- `blue`
- `yellow`
- `orange`
- `purple`
- `gray`
- `cyan`
- `magenta`

👉 There are **147 named colors** in CSS. You can [check the full list here](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value#color_keywords).

---

## 🔹 2. **HEX Colors**

**Hexadecimal** color codes are 6-digit values that represent RGB colors.

```css
color: #ff0000; /* red */
color: #00ff00; /* green */
color: #0000ff; /* blue */
```

Format: `#RRGGBB`

- `RR` = red (00 to FF)
- `GG` = green (00 to FF)
- `BB` = blue (00 to FF)

Short form: `#RGB`

```css
color: #f00; /* shorthand for #FF0000 */
```

---

## 🔹 3. **RGB and RGBA**

RGB = Red, Green, Blue  
Each value ranges from `0` to `255`.

```css
color: rgb(255, 0, 0); /* red */
color: rgb(0, 128, 0); /* green */
```

### ✅ RGBA (A = Alpha = Transparency)

Alpha ranges from `0` (fully transparent) to `1` (fully opaque).

```css
color: rgba(255, 0, 0, 0.5); /* semi-transparent red */
```

---

## 🔹 4. **HSL and HSLA**

HSL = Hue, Saturation, Lightness

- **Hue** = angle on the color wheel (0–360°)
- **Saturation** = intensity (0%–100%)
- **Lightness** = brightness (0%–100%)

```css
color: hsl(0, 100%, 50%); /* red */
color: hsl(120, 100%, 25%); /* dark green */
```

### ✅ HSLA (with Alpha)

```css
color: hsla(240, 100%, 50%, 0.5); /* semi-transparent blue */
```

---

## 🔹 5. **CSS Color Functions (New & Powerful)**

### ✅ `color-mix()`

Mix two colors with specified weights.

```css
color: color-mix(in srgb, red 70%, blue 30%);
```

### ✅ `color-contrast()`

Select the most readable color based on contrast.

```css
color: color-contrast(white vs black, red, blue);
```

---

## 🔹 6. **Opacity vs Transparent Colors**

- `opacity` sets the **entire element’s** transparency:

```css
opacity: 0.5; /* affects everything (text, bg, etc.) */
```

- `rgba()` or `hsla()` set **only the color's transparency**.

---

## 🔹 7. **Transparent Keyword**

```css
background-color: transparent; /* fully transparent */
```

This is equivalent to `rgba(0, 0, 0, 0)`.

---

## 🔹 8. **CurrentColor Keyword**

`currentColor` refers to the value of the element's `color` property.

```css
color: blue;
border: 2px solid currentColor; /* uses same blue */
```

Great for consistency and theming.

---

## 🔹 9. **CSS Variables with Colors**

You can store colors in custom properties (variables):

```css
:root {
  --main-color: #3498db;
  --text-color: hsl(0, 0%, 20%);
}

body {
  color: var(--text-color);
  background-color: var(--main-color);
}
```

---

## 🧪 Bonus: Tools and Tips

- Use browser dev tools or tools like [Coolors](https://coolors.co/) or [colorhunt.co](https://colorhunt.co/) to explore palettes.
- Use `:hover` to change colors on interaction:

```css
button:hover {
  background-color: darkblue;
  color: white;
}
```
