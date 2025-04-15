## 🎥 ვიდეოს დამატება HTML-ში

HTML-ში ვიდეოს ჩასმა ხდება `<video>` ტეგით. მას აქვს რამდენიმე ატრიბუტი, რომლითაც შეგვიძლია ვიდეოს კონტროლი.

---

### ✅ ვარიანტი 1: ვიდეო ინტერნეტ ბმულის საშუალებით (მაგ. YouTube ან პირდაპირი mp4 ბმული)

📌 **მნიშვნელოვანია:** `<video>` ტეგი მუშაობს მხოლოდ პირდაპირ ვიდეო ფაილთან (მაგ: `.mp4`, `.webm`, `.ogg`) – YouTube-ის ბმული პირდაპირ არ გამოდგება.

#### ✅ მაგალითი პირდაპირი mp4 ბმულით:

```html
<video controls width="640" height="360">
  <source src="https://www.example.com/videos/sample.mp4" type="video/mp4" />
  Your browser does not support the video tag.
</video>
```

👉 აქ:

- `controls` – აჩვენებს ვიდეო პლეიერის ღილაკებს (play, pause და ა.შ.)
- `src` – ვიდეოს ბმული
- `type` – ფაილის ტიპი (მნიშვნელოვანია ბრაუზერისთვის)
- ბოლოს ეწერება fallback ტექსტი იმ შემთხვევაში, თუ ბრაუზერი ვიდეოს არ უჭერს მხარს.

---

### ✅ ვარიანტი 2: ლოკალური ფაილი (გადმოწერილი ვიდეო)

სტუდენტი გადმოწერს ვიდეოს და ჩააგდებს იმავე ფოლდერში სადაც HTML ფაილია ან ცალკე `videos` საქაღალდეში.

#### ფაილი იმავე ფოლდერში:

```html
<video controls width="640" height="360">
  <source src="myvideo.mp4" type="video/mp4" />
  Your browser does not support the video tag.
</video>
```

#### ფაილი `videos/` საქაღალდეში:

```html
<video controls width="640" height="360">
  <source src="videos/myvideo.mp4" type="video/mp4" />
  Your browser does not support the video tag.
</video>
```

---

## 💡 დამატებითი ატრიბუტები:

| ატრიბუტი             | აღწერა                                              |
| -------------------- | --------------------------------------------------- |
| `autoplay`           | ვიდეო ავტომატურად იწყება                            |
| `loop`               | ვიდეო თავიდან იწყება როცა მთავრდება                 |
| `muted`              | ხმა გამორთულია                                      |
| `poster="image.jpg"` | ვიდეოს დასაწყისში გამოსახულია სურათი სანამ დავაჭერთ |

#### მაგალითი:

```html
<video
  controls
  autoplay
  loop
  muted
  poster="poster.jpg"
  width="640"
  height="360"
>
  <source src="video.mp4" type="video/mp4" />
</video>
```

---

## ❌ YouTube ვიდეოს ჩასმა `<video>` ტეგით შეუძლებელია.

ამისთვის იყენებენ `<iframe>` ტეგს:

```html
<iframe
  width="560"
  height="315"
  src="https://www.youtube.com/embed/VIDEO_ID"
  title="YouTube video player"
  frameborder="0"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
  allowfullscreen
></iframe>
```

---

## 🔚 შეჯამება:

| ვიდეო ტიპი     | HTML ტეგი  | მაგალითი |
| -------------- | ---------- | -------- |
| mp4 ბმული      | `<video>`  | ✅       |
| ლოკალური ფაილი | `<video>`  | ✅       |
| YouTube        | `<iframe>` | ✅       |

---

## 🎬 HTML `<video>` ტეგის ატრიბუტები მაგალითებით

---

### ✅ 1. `controls`

**აღწერა:** აჩვენებს პლეერის ღილაკებს (დაკვრა, პაუზა, ხმა, დრო და ა.შ.)

```html
<video src="video.mp4" controls width="400"></video>
```

📌 **შედეგი:** მომხმარებელს შეუძლია მართოს ვიდეო.

---

### ✅ 2. `autoplay`

**აღწერა:** ვიდეო ავტომატურად დაიწყება გვერდის ჩატვირთვისთანავე _(თუ muted არის)_

```html
<video src="video.mp4" autoplay muted width="400"></video>
```

📌 **შენიშვნა:** თანამედროვე ბრაუზერებში `autoplay` მხოლოდ `muted`-თან ერთად მუშაობს.

---

### ✅ 3. `muted`

**აღწერა:** ჩუმად უშვებს ვიდეოს (ხმას არ გამოსცემს)

```html
<video src="video.mp4" muted controls width="400"></video>
```

📌 **გამოადგება autoplay-ისთვისაც.**

---

### ✅ 4. `loop`

**აღწერა:** ვიდეო ავტომატურად თავიდან დაიწყება როცა მთავრდება

```html
<video src="video.mp4" loop controls width="400"></video>
```

---

### ✅ 5. `poster`

**აღწერა:** გამოსახავს სურათს ვიდეოს დაწყებამდე

```html
<video src="video.mp4" poster="thumbnail.jpg" controls width="400"></video>
```

📌 **სურათი ჩნდება სანამ ვიდეოს დავაწვებით.**

---

### ✅ 6. `preload`

**აღწერა:** განსაზღვრავს ვიდეოს (წინასწარ ჩაიტვირთოს). მნიშვნელობები:

- `auto` – ვიდეო მთლიანად ჩაიტვირთება
- `metadata` – მხოლოდ ინფორმაცია (დრო, ზომა...), გვერდი რომ ჩქარა ჩაიტვირთოს
- `none` – არ იტვირთება სანამ მომხმარებელი არ დააჭერს

```html
<video src="video.mp4" preload="metadata" controls width="400"></video>
```

---

## 🧠 შეაჯამე (ცხრილი):

| ატრიბუტი   | აღწერა                              |
| ---------- | ----------------------------------- |
| `controls` | აჩვენებს პლეერის ღილაკებს           |
| `autoplay` | ავტომატურად იწყებს ვიდეოს           |
| `muted`    | ხმა გამორთულია                      |
| `loop`     | ვიდეო თავიდან იწყებს როცა მთავრდება |
| `poster`   | ვიდეოს დასაწყისში აჩვენებს სურათს   |
| `preload`  | როგორ იტვირთოს ვიდეო წინასწარ       |

---
