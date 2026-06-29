# 🎨 Learning HTML & CSS — एचटीएमएल और सीएसएस सीखें

> **Complete HTML + CSS reference with easy explanations, examples, and memory tricks**
> **पूरी HTML + CSS गाइड — आसान भाषा में, उदाहरणों और याद रखने के टिप्स के साथ**

---

## 📖 How to Use This Guide / इस गाइड का उपयोग कैसे करें

| Symbol | Meaning (English) | अर्थ (हिंदी) |
|--------|-------------------|-------------|
| 💡 | Memory Trick / Tip | याद रखने का तरीका |
| 📝 | Example from project | प्रोजेक्ट से उदाहरण |
| ⚠️ | Common Mistake | आम गलती |
| ✅ | Best Practice | अच्छा तरीका |
| 🎯 | Quick Revision | त्वरित पुनरावलोकन |

---

# PART 1: HTML — HyperText Markup Language

> **HTML = Structure of a webpage (like the skeleton of a body)**
> **HTML = वेबपेज की संरचना (जैसे शरीर में कंकाल)**

---

## 📁 Project Structure — प्रोजेक्ट संरचना

```
LEARNING CSS/
│
├── 📄 Animate.html                   → CSS Animations
├── 📄 Css Transform.html             → CSS Transforms
├── 📄 flexbox.html                   → Flexbox Layout
├── 📄 fontfamilycss.html             → Google Fonts & Icons
├── 📄 grid.html                      → CSS Grid Layout
├── 📄 media queries.html             → Responsive Design
├── 📄 padding property.html          → Box Model
├── 📄 position property.html         → Positioning
├── 📄 pseudo classes transtion .html → Pseudo-classes
├── 📄 Responsive.html                → Relative Units
│
├── 📁 Levels/
│   ├── index.html     → Colors & Selectors
│   ├── level 3.html   → Text Styling
│   ├── level 5.html   → Display Property
│   └── level 6.html   → Float Property
│
├── 📁 PRACTICE SETS/
│   ├── practice set.html   → Icons & Nested Divs
│   ├── practice set4.html  → Padding, Margin
│   ├── practice 5.html     → Positioning & Nav
│   ├── practice set6.html  → Flexbox & Media Queries
│   ├── practice7.html      → Animated Progress Bar
│   └── Task 2.html         → Background Shorthand
│
└── 📁 Myntra clone project/
    ├── myntra clone.html   → Full Homepage Clone
    └── myntra.css          → Stylesheet
```

---

## 1️⃣ HTML Basic Structure — HTML की बुनियादी संरचना

### 🎯 Quick Revision Card

```html
<!DOCTYPE html>            <!-- Tells browser it's HTML5 / ब्राउज़र को बताता है कि यह HTML5 है -->
<html lang="en">           <!-- Root element / मुख्य एलिमेंट -->
<head>                     <!-- Meta-info (not visible) / मेटा-जानकारी (दिखता नहीं) -->
    <meta charset="UTF-8"> <!-- Character encoding / एन्कोडिंग -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0"> <!-- Mobile responsive -->
    <title>Page Title</title> <!-- Browser tab text / टैब पर दिखने वाला टेक्स्ट -->
    <link rel="stylesheet" href="style.css"> <!-- Link to CSS / CSS फ़ाइल जोड़ना -->
</head>
<body>                     <!-- Visible content / दिखने वाला कंटेंट -->
    ...
</body>
</html>
```

**💡 MEMORY TRICK:** `!DOCTYPE` → `html` → `head` + `body` = **Daddy Has Babies** (डॉक्टर, हेड, बॉडी)
**💡 याद रखें:** `!DOCTYPE` → `html` → `head` → `body` — **डॉक्टर एचटीएमएल हमेशा बॉडी देखता है**

**📝 From project:** Every `.html` file in this project follows this structure!

---

## 2️⃣ Text Tags — टेक्स्ट टैग्स

### Headings (h1 to h6) — शीर्षक

| Tag | Size | Use |
|-----|------|-----|
| `<h1>` | Biggest (मुख्य शीर्षक) | Main page title — only ONE per page |
| `<h2>` | Large | Section heading |
| `<h3>` | Medium | Sub-section |
| `<h4>` | Small | Minor heading |
| `<h5>` | Smaller | Small heading |
| `<h6>` | Smallest | Tiny heading |

### Paragraph, Line Break, Horizontal Rule

```html
<p>This is a paragraph of text.</p>
<br>        <!-- Line break (new line) / नई लाइन -->
<hr>        <!-- Horizontal line (thematic break) / क्षैतिज रेखा -->
```

**💡 MEMORY TRICK:** h1 = **King** (1 per page), h6 = **Servant** (use freely). Remember: 1 = most important!
**💡 याद रखें:** h1 = राजा (सिर्फ एक), h6 = नौकर (जितने चाहें)

**📝 From project:** `Levels/level 3.html` uses `<h1>` for main heading, `<a>` for links

---

## 3️⃣ Links (Anchor Tag) — लिंक (एंकर टैग)

```html
<a href="https://www.google.com">Click here</a>    <!-- External link / बाहरी लिंक -->
<a href="#">Home</a>                                <!-- "#" = stays on same page -->
<a href="page2.html">Next Page</a>                  <!-- Internal link / आंतरिक लिंक -->
```

| Attribute | What it does | Hindi |
|-----------|-------------|-------|
| `href` | URL or file path | लिंक कहाँ जाएगा |
| `target="_blank"` | Opens in new tab | नई टैब में खोले |

**💡 MEMORY TRICK:** `a` = **A**nchor (लंगर) — an anchor connects a ship to land, just like `<a>` connects pages.

**📝 From project:** `Myntra clone.html` — `<a href="#">Men</a>`, `<a href="#">Women</a>`, etc.

---

## 4️⃣ Images — इमेज

```html
<img src="images/photo.jpg" alt="Description of image" width="200">
```

| Attribute | Required? | What it does | Hindi |
|-----------|-----------|-------------|-------|
| `src` | ✅ Yes | File path of image | इमेज का पथ |
| `alt` | ✅ Yes | Text if image fails to load | इमेज न खुले तो दिखे |
| `width` / `height` | ❌ No | Size in pixels | साइज़ |

**⚠️ ALWAYS add `alt` text!** Screen readers need it for blind users. Also helps SEO!
**⚠️ हमेशा `alt` डालें!** अंधे उपयोगकर्ताओं के लिए स्क्रीन रीडर को इसकी ज़रूरत होती है!

**📝 From project:** `Myntra clone.html` — `<img src="images/banner.jpg" alt="Main banner">`

---

## 5️⃣ Div — The Universal Container / डिव — सार्वभौमिक कंटेनर

```html
<div class="box">Content here</div>
```

| Attribute | Behavior |
|-----------|----------|
| `display: block` (default) | Takes full width, starts on new line |
| Use for | Grouping elements together, creating sections |

**💡 MEMORY TRICK:** `div` = **D**ivision — it divides the page into sections. Like a cardboard box!

**📝 From project:** Almost every file uses `<div>` extensively!

---

## 6️⃣ Span — The Inline Container / स्पैन — इनलाइन कंटेनर

```html
<p>This is <span style="color: red;">red text</span> inside a paragraph.</p>
```

| Attribute | Behavior |
|-----------|----------|
| `display: inline` (default) | Takes only needed width, stays in same line |
| Use for | Styling small pieces of text within a line |

**💡 MEMORY TRICK:** `div` = Big box (block). `span` = Small wrapper (inline). **D**iv for **D**ividing, **S**pan for **S**mall.

---

## 7️⃣ Semantic HTML — सिमैंटिक HTML (Meaningful Tags)

```html
<header>  — Top section (logo, navigation) / ऊपरी भाग
<nav>     — Navigation menu / मेन्यू/नेविगेशन
<main>    — Main content / मुख्य भाग (only ONE per page)
<footer>  — Bottom section / निचला भाग
<section> — A section of content / एक खंड
```

**Why use semantic tags? (क्यों उपयोग करें?)**
- ✅ **SEO:** Google ranks your page higher (Google आपकी वेबसाइट को ऊपर रैंक करता है)
- ✅ **Accessibility:** Screen readers understand your page structure
- ✅ **Readability:** Code is cleaner and self-explanatory

**vs NON-semantic (`<div>` everywhere):** It's like labeling boxes vs just piling up unlabeled boxes!

**📝 From project:** `Myntra clone.html` uses `<header>`, `<nav>`, `<main>`, `<footer>`

---

## 8️⃣ HTML Attributes — HTML एट्रिब्यूट्स

| Attribute | Used On | What it does | Hindi |
|-----------|---------|-------------|-------|
| `class="name"` | Any tag | CSS selector — reusable (multiple elements) | कई एलिमेंट पर लागू |
| `id="name"` | Any tag | CSS selector — unique (ONE element only) | एक एलिमेंट के लिए खास |
| `src="path"` | `<img>` | Image source | इमेज का पता |
| `href="url"` | `<a>` | Link destination | लिंक की मंज़िल |
| `alt="text"` | `<img>` | Alternative text | वैकल्पिक टेक्स्ट |

**💡 MEMORY TRICK:** `class` = **C**lassroom (many students in one class). `id` = **ID** card (unique to one person).
**💡 याद रखें:** class = क्लासरूम (कई छात्र), id = आईडी कार्ड (एक व्यक्ति)

---

## 9️⃣ Button — बटन

```html
<button class="pseudo">Click Me!</button>
```

| Attribute | What it does |
|-----------|-------------|
| `type="submit"` | Submits a form |
| `type="button"` | Just a button (no form submit) |
| `disabled` | Makes button unclickable |

**📝 From project:** `pseudo classes transtion .html` — `<button class="pseudo">Learning pseudo</button>`

---

## 🔟 Input — इनपुट

```html
<input type="text" placeholder="Enter your name">
<input type="checkbox"> I agree
<input type="radio" name="gender"> Male
```

| Attribute | What it does | Hindi |
|-----------|-------------|-------|
| `type="text"` | Single line text input | टेक्स्ट इनपुट |
| `type="checkbox"` | Checkbox (multiple choices) | चेकबॉक्स |
| `type="radio"` | Radio button (single choice) | रेडियो बटन |
| `placeholder="..."` | Hint text inside input | संकेत टेक्स्ट |

**📝 From project:** `Myntra clone.html` — `<input class="search_input" placeholder="Search for product, brands and more">`

---

## 1️⃣1️⃣ Superscript — सुपरस्क्रिप्ट

```html
<a href="#">New <sup>sup</sup></a>  <!-- Shows "New" with small "sup" above -->
<p>10<sup>2</sup> = 100</p>          <!-- Shows "10² = 100" -->
```

**📝 From project:** `Myntra clone.html` — `<a href="#"><sup>New</sup></a>`

---

## 1️⃣2️⃣ Icons — आइकॉन

```html
<!-- Material Symbols (Google) - Import then use -->
<span class="material-symbols-outlined">home</span>
<span class="material-symbols-outlined">search</span>

<!-- Font Awesome - Social media icons -->
<i class="fa-brands fa-github"></i>
<i class="fa-brands fa-facebook"></i>
<i class="fa-brands fa-instagram"></i>
```

**📝 From project:** `fontfamilycss.html` uses Material Icons. `PRACTICE SETS/practice set.html` uses Font Awesome.

---

## 1️⃣3️⃣ Style Tag & Link Tag — स्टाइल और लिंक टैग

```html
<!-- External CSS (BEST) -- अलग फ़ाइल -->
<link rel="stylesheet" href="style.css">

<!-- Internal CSS -- उसी फ़ाइल में -->
<style>
    h1 { color: blue; }
</style>
```

**✅ BEST PRACTICE:** Always use External CSS (`<link>`) for multiple pages. Internal (`<style>`) for single page only.

**📝 From project:** `flexbox.html` → `<link rel="stylesheet" href="index2.css">`

---

# 🎯 HTML Quick Revision Card — HTML त्वरित पुनरावलोकन

```
┌─────────────────────────────────────────┐
│            <!DOCTYPE html>              │
│              <html>                     │
│   ┌──────────────────────────────┐      │
│   │          <head>              │      │
│   │  ┌────────────────────────┐  │      │
│   │  │  ╔══════════════════╗  │  │      │
│   │  │  ║     <body>       ║  │  │      │
│   │  │  ║                  ║  │  │      │
│   │  │  ║  h1 to h6        ║  │  │      │
│   │  │  ║  p, br, hr       ║  │  │      │
│   │  │  ║  a (links)       ║  │  │      │
│   │  │  ║  img             ║  │  │      │
│   │  │  ║  div (block)     ║  │  │      │
│   │  │  ║  span (inline)   ║  │  │      │
│   │  │  ║  header, nav     ║  │  │      │
│   │  │  ║  main, footer    ║  │  │      │
│   │  │  ║  button, input   ║  │  │      │
│   │  │  ║  sup, i (icons)  ║  │  │      │
│   │  │  ║  class, id       ║  │  │      │
│   │  │  ╚══════════════════╝  │  │      │
│   │  └────────────────────────┘  │      │
│   └──────────────────────────────┘      │
└─────────────────────────────────────────┘
```

---

# PART 2: CSS — Cascading Style Sheets

> **CSS = Styling of a webpage (like clothes on a body)**
> **CSS = वेबपेज की सजावट (जैसे शरीर पर कपड़े)**

---

## 1️⃣4️⃣ CSS Basics — सीएसएस की बुनियादी बातें

### Three Ways to Add CSS — CSS जोड़ने के तीन तरीके

| Method | How | Best For |
|--------|-----|----------|
| **External** ✅ BEST | `<link rel="stylesheet" href="style.css">` | Multiple pages |
| **Internal** | `<style> ... </style>` in `<head>` | Single page only |
| **Inline** ❌ Avoid | `style="color: red;"` directly on tag | Never (hard to maintain) |

### CSS Syntax

```css
selector {
    property: value;
    property: value;
}

/* Example */
h1 {
    color: blue;           /* ← Declaration: property: value */
    font-size: 24px;
}
/* ↑ Selector: h1 */
```

### CSS Comments

```css
/* This is a CSS comment — it does NOT run */
/* यह CSS कमेंट है — यह EXECUTE नहीं होता */

/* Single line */
h1 { color: blue; }

/*
    Multi-line
    comment
*/
```

---

## 1️⃣5️⃣ CSS Selectors — सीएसएस सेलेक्टर

> **Selectors = Pattern to CHOOSE which HTML elements to style**
> **सेलेक्टर = पैटर्न जो बताता है कि किस एलिमेंट को स्टाइल करना है**

### 🎯 Quick Revision Card

| Selector | Example | Meaning | Use For | Hindi |
|----------|---------|---------|---------|-------|
| **Universal** | `* { }` | ALL elements | Reset margins/padding | सब कुछ |
| **Element** | `h1 { }` | All `<h1>` tags | Style all elements of one type | टैग के नाम से |
| **Class** | `.box { }` | `class="box"` | Style MANY elements same way | क्लास के नाम से |
| **ID** | `#first { }` | `id="first"` | Style ONE specific element | आईडी से |
| **Descendant** | `div a { }` | `<a>` inside `<div>` | Be specific about location | अंदर वाले एलिमेंट |
| **Grouping** | `h1, p { }` | h1 AND p together | Same style for multiple | एक साथ कई |

**💡 MEMORY TRICK:**
- `*` = star = **everything**
- `.` = dot = **class** (like `.box`)
- `#` = hash = **ID** (like `#first`)
- ` ` (space) = **inside/descendant** (like `div a`)
- `,` = comma = **grouping** (like `h1, p`)

**💡 याद रखें:**
- `*` = सब कुछ | `.` = डॉट = क्लास | `#` = हैश = आईडी

```css
* { margin: 0; padding: 0; }              /* Universal */
h1 { color: blue; }                        /* Element */
.box { background: yellow; }               /* Class */
#first { font-size: 20px; }                /* ID */
div a { text-decoration: none; }           /* Descendant */
#spee, .seee { color: blanchedalmond; }    /* Grouping */
```

**📝 From project (Levels/index.html):**
```css
#first  { color: rgb(49, 48, 48); }
.special { color: rgba(243, 58, 1); }
#spee, .seee { color: blanchedalmond; }
* { margin: 0; padding: 0; }
```

### ⚠️ Avoid !important

```css
/* ❌ BAD — overrides everything, hard to debug */
h1 { color: red !important; }

/* ✅ GOOD — use specificity instead (more specific selector) */
#header h1 { color: red; }
```

**💡 REMEMBER:** `!important` is like a nuclear bomb — it destroys ALL normal CSS rules. Use it ONLY as a last resort!

---

## 1️⃣6️⃣ Colors — रंग

### 🎯 Quick Revision Card

| Method | Example | Notes | Hindi |
|--------|---------|-------|-------|
| **Named** | `color: red;` | Only 140 named colors | नाम से |
| **RGB** | `rgb(255, 0, 0)` | Red, Green, Blue (0-255 each) | लाल-हरा-नीला |
| **RGBA** | `rgba(255, 0, 0, 0.5)` | RGB + Alpha (0=transparent, 1=solid) | पारदर्शिता के साथ |
| **Hex** | `#ff0000` | Most common — #RRGGBB | हेक्स कोड |

```css
p { color: red; }                              /* Named */
h1 { color: rgb(231, 136, 12); }              /* RGB orange */
.special { color: rgba(243, 58, 1, 0.8); }    /* RGBA with transparency */
#color { color: #ff0000; }                     /* Hex red */
```

**💡 MEMORY TRICK:** RGB = **R**ed **G**reen **B**lue. Each = 0 (none) to 255 (full). RGBA = RGB + **A**lpha.
**💡 याद रखें:** `rgba(255, 0, 0, 0.5)` = लाल पूरा, हरा 0, नीला 0, आधा पारदर्शी

---

## 1️⃣7️⃣ Backgrounds — बैकग्राउंड

### Individual Properties vs Shorthand

| Property | What it does | Hindi |
|----------|-------------|-------|
| `background-color` | Background color | पृष्ठभूमि रंग |
| `background-image` | Background image | पृष्ठभूमि चित्र |
| `background-repeat` | Repeat or not | दोहराना या नहीं |
| `background-position` | Position (center, top, etc.) | स्थान |
| `background-size` | Size (cover, contain) | आकार |

### 🎯 Shorthand (One Line!)

```css
/* Long way — लंबा तरीका (5 lines) */
background-color: gray;
background-image: url(image.jpg);
background-repeat: no-repeat;
background-position: center;

/* Short way — छोटा तरीका (1 line!) */
background: gray url(image.jpg) no-repeat center;
```

**💡 MEMORY TRICK:** Shorthand order = **C**olor **I**mage **R**epeat **P**osition = **CIRP** (Say "Sirp")

**📝 From project (PRACTICE SETS/Task 2.html):**
```css
#product { background: gray url(aaa.jpg) no-repeat center; }
```

---

## 1️⃣8️⃣ Box Model — बॉक्स मॉडल

> **Every HTML element is a box! हर HTML एलिमेंट एक बॉक्स है!**

### 🎯 The 4 Layers (Outside → Inside)

```
         ╔══════════════════ MARGIN ══════════════════╗
         ║    (Space outside border - invisible)      ║
         ║  ┌─────────── BORDER ───────────┐         ║
         ║  │     (The visible edge)       │         ║
         ║  │  ┌──────── PADDING ───────┐  │         ║
         ║  │  │   (Space inside box)   │  │         ║
         ║  │  │  ┌─── CONTENT ─────┐  │  │         ║
         ║  │  │  │  (Text/Image)   │  │  │         ║
         ║  │  │  └─────────────────┘  │  │         ║
         ║  │  └───────────────────────┘  │         ║
         ║  └─────────────────────────────┘         ║
         ╚═══════════════════════════════════════════╝
```

| Layer | CSS Property | Hindi | Example |
|-------|-------------|-------|---------|
| **Content** | (text/image) | कंटेंट — असली चीज़ | The text inside |
| **Padding** | `padding` | पैडिंग — अंदर की जगह | `padding: 15px;` |
| **Border** | `border` | बॉर्डर — किनारा | `border: 2px solid black;` |
| **Margin** | `margin` | मार्जिन — बाहर की जगह | `margin: 20px;` |
| **Border-Radius** | `border-radius` | कोने गोल करना | `border-radius: 10px;` |

**💡 MEMORY TRICK:** Outside → Inside = **M**argin → **B**order → **P**adding → **C**ontent = **My Big Pizza Contains** (मेरी बड़ी पिज़्ज़ा में कंटेंट है)

#### Margin/Padding Shorthand (Clockwise)

```css
/* 4 sides shorthand — CLOCKWISE from TOP */
margin: 10px 20px 30px 40px;
/*       top   right bottom left */

/* 2 values = Y(top/bottom) X(left/right) */
margin: 10px 20px;

/* 1 value = ALL sides */
margin: 10px;
```

**💡 MEMORY TRICK:** 4 values = **T**op → **R**ight → **B**ottom → **L**eft = **TRBL** = **Trouble** (just remember clockwise!)

### ⚠️ box-sizing: The Tricky Part

```css
/* DEFAULT (content-box) — width = content only */
.box { width: 100px; padding: 10px; border: 5px solid black; }
/* ❌ ACTUAL width = 100 + 20(padding) + 10(border) = 130px! */

/* FIX (border-box) — width includes padding + border */
.box { width: 100px; padding: 10px; border: 5px solid black;
       box-sizing: border-box; }
/* ✅ ACTUAL width = 100px (padding & border INSIDE) */
```

**📝 From project (padding property.html):**
```css
.pad {
    height: 50px; width: 50px;
    padding: 2px;
    margin: 5px;
    box-sizing: border-box;      /* ← Important! */
    border: 2px solid black;
    border-radius: 11px;
}
```

---

## 1️⃣9️⃣ Typography (Text & Fonts) — टेक्स्ट और फ़ॉन्ट

### 🎯 Quick Revision Card

| Property | What it does | Common Values | Hindi |
|----------|-------------|---------------|-------|
| `font-family` | Which font | `Arial, sans-serif` | कौन सा फ़ॉन्ट |
| `font-size` | Text size | `12px`, `2em`, `2rem` | आकार |
| `font-weight` | Boldness | `normal`, `bold`, `700` | मोटाई |
| `font-style` | Italic | `normal`, `italic` | तिरछा |
| `text-align` | Alignment | `left`, `center`, `right` | संरेखण |
| `text-decoration` | Line on text | `underline`, `none`, `overline` | रेखांकन |
| `text-transform` | Case change | `uppercase`, `lowercase` | केस बदलना |
| `line-height` | Line spacing | `1.5`, `20px` | पंक्ति की ऊँचाई |
| `letter-spacing` | Letter gap | `2px`, `0.1em` | अक्षरों के बीच जगह |

```css
.article {
    font-family: 'Aclonica', cursive;
    font-size: 12px;
    font-weight: 800;
    font-style: italic;
    text-decoration: underline wavy goldenrod;
    text-align: center;
}
```

**📝 From project (myntra.css — real use):**
```css
.nav_bar a {
    font-size: 14px;
    letter-spacing: 0.3em;       /* Space between letters */
    font-weight: 700;            /* Bold */
    text-transform: uppercase;   /* ALL CAPS */
    text-decoration: none;       /* No underline */
}
```

---

## 2️⃣0️⃣ Display Property — डिस्प्ले प्रॉपर्टी

> **Display = HOW an element behaves in the layout**
> **डिस्प्ले = एलिमेंट लेआउट में कैसे व्यवहार करेगा**

### 🎯 Quick Revision Card

| Value | Behavior | Can Set Width/Height? | Example Tags |
|-------|----------|----------------------|-------------|
| `block` | Full width, new line | ✅ Yes | `<div>`, `<p>`, `<h1>` |
| `inline` | Only needed width, same line | ❌ No | `<span>`, `<a>`, `<i>` |
| `inline-block` | Like inline BUT can set size | ✅ Yes | (none by default) |
| `none` | **Removed** from page (no space) | - | Hiding elements |
| `flex` | Enables flexbox (1D) | - | Layout |
| `grid` | Enables grid (2D) | - | Layout |

### display: none vs visibility: hidden

```css
.hidden1 { display: none; }          /* ❌ Removed completely — no space left! */
.hidden2 { visibility: hidden; }     /* 👻 Hidden but space still there! */
```

| Property | Space Remains? | Element Seen? | Like... |
|----------|---------------|---------------|---------|
| `display: none` | ❌ No | ❌ No | Element deleted from page |
| `visibility: hidden` | ✅ Yes | ❌ No | Element invisible but still there |

**💡 MEMORY TRICK:** `none` = **not there at all**. `hidden` = **still there, just invisible**.

**📝 From project (Levels/level 5.html):**
```css
.box { display: inline-block; }  /* Side by side, custom size */
```

---

## 2️⃣1️⃣ Positioning — पोज़िशनिंग

> **Position = WHERE an element is placed on the page**
> **पोज़िशन = एलिमेंट पेज पर कहाँ रखा जाएगा**

### 🎯 Quick Revision Card

| Value | Positioned Relative To | Normal Flow? | Common Use | Hindi |
|-------|----------------------|--------------|------------|-------|
| `static` | Normal flow (default) | ✅ Yes | Default — no positioning | सामान्य |
| `relative` | Its own normal position | ✅ Yes | Small adjustments, z-index container | अपनी जगह से |
| `absolute` | Nearest positioned parent | ❌ No | Overlays, tooltips, modals | पैरेंट से |
| `fixed` | Browser viewport | ❌ No | Navbars, "back to top" buttons | स्क्रीन से चिपका |
| `sticky` | Scroll position | ✅→❌ | Headers that stick on scroll | स्क्रॉल पर चिपके |

**💡 MEMORY TRICK (Story):**
- **static** = sitting normally on chair (सामान्य बैठा)
- **relative** = moved chair a bit (कुर्सी थोड़ा हटाई)
- **absolute** = floating in air, positioned by parent (हवा में तैरता)
- **fixed** = glued to window (खिड़की पर चिपका)
- **sticky** = sitting normally, but when scrolled → glued (स्क्रॉल पर चिपक जाए)

### z-index — Stacking Order

```css
#box2 { position: relative; z-index: 1; }  /* Higher = on TOP */
#box4 { position: fixed; z-index: 2; }     /* This appears ABOVE box2 */
```

**💡 MEMORY TRICK:** z-index = **Z**-axis (depth). Higher number = closer to you (on top).

**📝 From project (position property.html):**
```css
#box1 { position: static; }                    /* Default */
#box2 { position: relative; top: 10px; left: 50px; z-index: 1; }
#box3 { position: absolute; top: 20px; }        /* Overlapping */
#box4 { position: fixed; left: 10px; z-index: 2; }  /* Stays on scroll */
```

---

## 2️⃣2️⃣ Float — फ़्लोट

> **Float = Move element left/right, content wraps around it (like a boat in water)**
> **फ़्लोट = एलिमेंट को बाएँ/दाएँ ले जाए, कंटेंट चारों ओर घूमे (नाव की तरह पानी में)**

```css
.box { float: left; }    /* Content wraps on RIGHT side of box */
.box { float: right; }   /* Content wraps on LEFT side of box */
```

**⚠️ OLD TECHNOLOGY:** Float was used for layouts in the past. Now use **Flexbox** or **Grid** instead!
**📝 From project (Levels/level 6.html):**
```css
.box { float: right; }
.box2 { float: left; }
```

---

## 2️⃣3️⃣ Flexbox — फ्लेक्सबॉक्स

> **1-dimensional layout (row OR column) — Perfect for ONE direction**
> **1D लेआउट (पंक्ति या कॉलम) — एक दिशा के लिए परफ़ेक्ट**

### 🎯 Parent Properties (on the container)

| Property | What it does | Common Values | Hindi |
|----------|-------------|---------------|-------|
| `display: flex;` | Enable flexbox | `flex` | फ्लेक्स चालू |
| `justify-content` | Horizontal (main axis) | `center`, `space-between`, `space-around`, `flex-start`, `flex-end` | क्षैतिज |
| `align-items` | Vertical (cross axis) | `center`, `flex-start`, `flex-end`, `stretch` | लंबवत |
| `flex-wrap` | Wrap to next line | `wrap`, `nowrap` | अगली लाइन |
| `flex-direction` | Row or column | `row`, `column`, `row-reverse` | दिशा |
| `gap` | Gap between items | `10px` | आइटम्स के बीच जगह |

### 🎯 Child Properties (on items)

| Property | What it does | Hindi |
|----------|-------------|-------|
| `flex-grow: 1;` | Item grows to fill extra space | बढ़ सकता है |
| `flex-shrink: 1;` | Item shrinks if needed | सिकुड़ सकता है |
| `align-self: center;` | Override align-items for ONE item | एक आइटम अलग |

**💡 MEMORY TRICK:** `justify` = main axis (→), `align` = cross axis (↓). Think of a bookshelf: justify = how books are arranged left-to-right, align = how books line up top-to-bottom.

```css
/* Complete example — पूरा उदाहरण */
#container {
    display: flex;
    justify-content: center;      /* ←→ Center horizontally */
    align-items: center;          /* ↑↓ Center vertically */
    flex-wrap: wrap;              /* Wrap to next line */
    gap: 10px;                    /* Gap between items */
}
```

**📝 From project (flexbox.html + index2.css):**
```css
#container { display: flex; justify-content: center; }
```

**📝 From project (myntra.css — real Myntra clone):**
```css
header {
    display: flex;
    justify-content: space-between;  /* Logo-left, nav-center, actions-right */
    align-items: center;
}
.nav_bar { display: flex; justify-content: space-evenly; }
.category_items { display: flex; flex-wrap: wrap; justify-content: space-evenly; }
```

---

## 2️⃣4️⃣ CSS Grid — सीएसएस ग्रिड

> **2-dimensional layout (rows AND columns together) — Perfect for TWO directions**
> **2D लेआउट (पंक्ति और कॉलम एक साथ) — दो दिशाओं के लिए परफ़ेक्ट**

### 🎯 Quick Revision Card

| Property | What it does | Example | Hindi |
|----------|-------------|---------|-------|
| `display: grid;` | Enable grid | `display: grid;` | ग्रिड चालू |
| `grid-template-columns` | Define column sizes | `80px 100px` or `1fr 2fr` | कॉलम का साइज़ |
| `grid-template-rows` | Define row sizes | `50px 100px` or `auto` | पंक्ति का साइज़ |
| `grid-row` | Which rows item spans | `1/3` (line 1 to 3) | कौन सी पंक्ति |
| `grid-column` | Which columns item spans | `1/2` (line 1 to 2) | कौन सा कॉलम |
| `gap` | Space between cells | `10px` | सेल के बीच जगह |

### Grid Lines Visual

```
       Col 1    Col 2
         │        │
    ──── 1 ──── 2 ──── 3 ────
         │        │        │
Row 1    │ Box 1  │ Box 2  │
         │        │        │
    ──── ┼────────┼────────┤
         │        │        │
Row 2    │ Box 3  │ Box 4  │
         │        │        │
    ──── ┴────────┴────────┘
```

**💡 MEMORY TRICK:** Grid = table (like a spreadsheet with rows AND columns). Flexbox = stack (one direction only).

```css
#container {
    display: grid;
    grid-template-columns: 80px 100px;  /* 2 columns */
    grid-template-rows: 50px 100px;     /* 2 rows */
}
#box1 { grid-row: 1/2; grid-column: 1/2; }  /* Top-left cell */
```

**📝 From project (grid.html + grid.css):**
```css
#container {
    display: grid;
    grid-template-columns: 80px 100px;
    grid-template-rows: 50px 100px;
}
```

---

## 2️⃣5️⃣ Transforms — ट्रांसफ़ॉर्म

> **Transform = Change element's shape, size, or position (scale, move, rotate, tilt)**
> **ट्रांसफ़ॉर्म = एलिमेंट का आकार, साइज़ या स्थान बदलना (बड़ा करना, हिलाना, घुमाना, तिरछा करना)**

### 🎯 Quick Revision Card

| Function | What it does | Example | Visual | Hindi |
|----------|-------------|---------|--------|-------|
| `scale()` | Make bigger/smaller | `scale(1.5)` = 150% | 🔲→🟨 | बड़ा/छोटा |
| `translate()` | Move X/Y position | `translate(50px, 0)` moves right 50px | → | हिलाना |
| `rotate()` | Spin around | `rotate(45deg)` | 🔄 | घुमाना |
| `skew()` | Tilt diagonally | `skew(20deg)` | ◇ | तिरछा करना |

```css
.box:hover {
    transform: scale(1.1);             /* 10% bigger on hover */
    /* You can use ONE at a time */
}
```

**📝 From project (Css Transform.html):**
```css
#box1:hover { transform: scale(1.1); }              /* Grows */
#box2:hover { transform: translate(50px, 50px); }   /* Moves */
#box3:hover { transform: skew(45deg); }             /* Tilts */
#box4:hover { transform: rotateY(45deg); }          /* 3D flip */
```

---

## 2️⃣6️⃣ Transitions — ट्रांज़िशन

> **Transition = SMOOTH change instead of instant jump**
> **ट्रांज़िशन = धीरे-धीरे स्मूथ बदलाव, अचानक नहीं**

```css
/* Syntax: transition: property duration timing-function delay; */
.pseudo {
    transition: all 1s ease-in-out 0s;
    /*            ───  ──  ────────── ──
    |            |    |       |       |
    | Which prop |    |    Easing   Delay (wait before start)
    |         ⏱ Duration (1 second)      */
}
```

### Timing Functions → Speed Curves

| Value | Speed | Visual |
|-------|-------|--------|
| `ease` | Slow→Fast→Slow (default) | ╱╲ |
| `linear` | Same speed | ╱ |
| `ease-in` | Slow→Fast (starting) | ╱╱ |
| `ease-out` | Fast→Slow (braking) | ╲╲ |
| `ease-in-out` | Slow→Fast→Slow (smoothest) | ╱╲╱╲ |

**💡 MEMORY TRICK:** Think of a car: `ease-in` = accelerating from stop. `ease-out` = braking. `ease-in-out` = full smooth journey.

```css
.pseudo { transition: all 1s ease-in-out; }
.pseudo:hover { background-color: lightcoral;width: 160px; }
/* ↑ Changes smoothly over 1 second! */
```

**📝 From project (pseudo classes transtion .html):**
```css
.pseudo { transition: all 1s ease-in-out 0s; }
.pseudo:hover { width: 160px; background-color: lightcoral; }
```

---

## 2️⃣7️⃣ Pseudo-classes — स्यूडो-क्लासेस

> **Pseudo-class = Special STATE of an element (like :hover when mouse is over)**
> **स्यूडो-क्लास = एलिमेंट की विशेष अवस्था (जैसे :hover जब माउस ऊपर हो)**

### 🎯 Quick Revision Card

| Pseudo-class | When It Triggers | Hindi |
|-------------|-----------------|-------|
| `:hover` | Mouse over element | माउस ऊपर हो |
| `:active` | Clicking (holding mouse down) | क्लिक करते समय |
| `:focus` | Keyboard focus on input | फोकस होने पर |
| `:visited` | Link already clicked | लिंक खोला हो |
| `:first-child` | First child of its parent | पहला बच्चा |
| `:last-child` | Last child of its parent | आखिरी बच्चा |
| `:nth-child(odd)` | Odd-numbered children (1st, 3rd, 5th...) | विषम बच्चे |
| `:nth-child(even)` | Even-numbered children (2nd, 4th, 6th...) | सम बच्चे |

**💡 MEMORY TRICK:** `:` (colon) = pseudo = ghost/special state. It's like a ghost — only appears in special conditions!

```css
.pseudo:hover { background-color: lightcoral; }   /* On hover */
.pseudo:active { background-color: red; }          /* While clicking */
```

**📝 From project (pseudo classes transtion .html):**
```css
.pseudo:hover { background-color: lightcoral; }
.pseudo:active { background-color: red; }
```

**📝 From project (myntra.css — real use):**
```css
.nav_bar a:hover { border-bottom: 4px solid #f54e77; }  /* Pink line on hover */
```

---

## 2️⃣8️⃣ Animations (Keyframes) — एनिमेशन

> **Animation = Multi-step, complex movements using @keyframes (like a movie)**
> **एनिमेशन = @keyframes से जटिल, कई-चरणों वाली हलचल (जैसे फ़िल्म)**

### 🎯 Two Steps

```css
/* STEP 1: DEFINE the animation — डिफ़ाइन करें */
@keyframes myAnimation {
    0%   { /* Start state — शुरू */ }
    50%  { /* Middle state — बीच */ }
    100% { /* End state — अंत */ }
}

/* STEP 2: APPLY the animation — लागू करें */
.element {
    animation: myAnimation 2s ease-in-out 0s infinite alternate;
}
```

### Animation Properties

| Property | What it does | Example | Hindi |
|----------|-------------|---------|-------|
| `animation-name` | Name of @keyframes | `ghumakkad` | एनिमेशन का नाम |
| `animation-duration` | How long | `2s` (2 seconds) | कितनी देर |
| `animation-timing-function` | Speed curve | `ease-in-out` | गति वक्र |
| `animation-delay` | Wait before start | `1s` | देरी |
| `animation-iteration-count` | Repeat count | `infinite` (forever) | कितनी बार |
| `animation-direction` | Direction | `normal`, `reverse`, `alternate` | दिशा |

**💡 MEMORY TRICK:** Shorthand order = `name duration timing delay count direction`

**📝 From project (Animate.html — bouncing box):**
```css
@keyframes ghumakkad {
    0%   { left: 10px; top: 0px; }      /* Start */
    50%  { left: 50px; top: 100px; }    /* Middle */
    100% { left: 200px; top: 0px; }     /* End */
}
.box { animation: ghumakkad 1s ease-in-out 1s infinite alternate; }
```

**📝 From project (practice7.html — progress bar):**
```css
@keyframes animate_progress {
    0%   { width: 0%; }
    90%  { width: 95%; }
    95%  { width: 70%; }
    100% { width: 100%; }
}
.progress-bar {
    height: 100%;
    width: 20%;
    background-color: mediumorchid;
    border-radius: 20px;
    animation: animate_progress 3s;
}
```

---

## 2️⃣9️⃣ Media Queries (Responsive) — मीडिया क्वेरीज़

> **Media Queries = Change styles based on screen width (mobile vs tablet vs desktop)**
> **मीडिया क्वेरीज़ = स्क्रीन की चौड़ाई के अनुसार स्टाइल बदलना (मोबाइल vs टैबलेट vs डेस्कटॉप)**

```css
/* Syntax: @media media-type and (condition) { styles } */

@media screen and (min-width: 200px) and (max-width: 300px) {
    .box { background-color: brown; }  /* Styles for THIS width only */
}
```

### Common Breakpoints (Screen Sizes)

| Breakpoint | Target Device |
|-----------|---------------|
| `max-width: 600px` | 📱 Mobile phones |
| `601px to 1024px` | 📱📱 Tablets |
| `min-width: 1025px` | 💻 Desktop/Laptop |

### Mobile-First Approach (Recommended)

```css
/* Default: mobile styles FIRST */
.box { background-color: red; }

/* Tablet and up */
@media (min-width: 601px) { .box { background-color: green; } }

/* Desktop and up */
@media (min-width: 1025px) { .box { background-color: blue; } }
/* ↑ Screen grows → background changes: Red → Green → Blue */
```

**📝 From project (media queries.html):**
```css
@media screen and (min-width: 200px) and (max-width: 300px) {
    .box { background-color: brown; }
}
```

---

## 3️⃣0️⃣ Relative Units — रिलेटिव यूनिट्स

> **Relative = adjusts based on other elements (flexible and responsive)**
> **रिलेटिव = दूसरे एलिमेंट के आधार पर एडजस्ट होता है (लचीला)**

### 🎯 Quick Revision Card

| Unit | Relative To | Example | Hindi |
|------|-------------|---------|-------|
| `%` | Parent element's size | `width: 50%` = half parent | पैरेंट का प्रतिशत |
| `em` | Parent's font-size | `font-size: 2em` = 2× parent | पैरेंट के फ़ॉन्ट से |
| `rem` | Root (html) font-size | `font-size: 2rem` = 2× root | रूट के फ़ॉन्ट से |
| `vh` | Viewport height | `height: 100vh` = full screen | स्क्रीन ऊँचाई |
| `vw` | Viewport width | `width: 50vw` = half screen | स्क्रीन चौड़ाई |

### em vs rem — The KEY Difference

```html
<html style="font-size: 10px">        <!-- Root = 10px -->
  <div style="font-size: 20px">       <!-- Parent = 20px -->
    <p style="font-size: 2em">        <!-- 2 × PARENT = 40px! -->
    <p style="font-size: 2rem">       <!-- 2 × ROOT = 20px! ✅ -->
  </div>
</html>
```

**💡 MEMORY TRICK:** `rem` = **R**oot **e**m (हमेशा html से). More predictable because it doesn't change with nesting!
`em` = Relative to **P**arent (पैरेंट पर निर्भर). Can cause unexpected sizes in nested elements!

**📝 From project (Responsive.html):**
```css
#second {
    height: 60%;       /* 60% of parent's height */
    width: 50%;        /* 50% of parent's width */
    font-size: 2rem;   /* 2 × root font-size (predictable) */
}
```

---

## 3️⃣1️⃣ More CSS Properties — और CSS प्रॉपर्टीज़

### Shorthand Properties

| Shorthand | Expands To... | Example | Hindi |
|-----------|--------------|---------|-------|
| `background` | color image repeat position | `background: gray url(img.jpg) no-repeat center;` | बैकग्राउंड |
| `border` | width style color | `border: 2px solid black;` | बॉर्डर |
| `margin` | top right bottom left | `margin: 10px 20px;` | मार्जिन |
| `padding` | top right bottom left | `padding: 5px 10px;` | पैडिंग |
| `flex` | grow shrink basis | `flex: 1 1 auto;` | फ्लेक्स |

### Other Useful Properties

```css
.opacity { opacity: 0.5; }           /* 0 (transparent) to 1 (solid) */
.cursor { cursor: pointer; }         /* Changes mouse cursor on hover */
.overflow { overflow: hidden; }      /* Hides content that overflows box */
.visibility { visibility: hidden; }  /* Hides element BUT keeps space */
```

---

## 3️⃣2️⃣ Myntra Homepage Clone — मिंत्रा होमपेज क्लोन

> **Real-world project applying ALL CSS concepts together!**
> **सभी CSS कॉन्सेप्ट को एक साथ जोड़ने वाला असली प्रोजेक्ट!**

### 🎯 What Each Part Teaches

| Feature | CSS Concept Used | Line in myntra.css |
|---------|-----------------|-------------------|
| Header bar | `display: flex`, `justify-content: space-between` | Header |
| Logo sizing | `height: 45px` | .myntra_home |
| Navigation menu | `display: flex`, `justify-content: space-evenly` | .nav_bar |
| Hover underline | `:hover` with `border-bottom` | .nav_bar a:hover |
| Search bar | `flex-grow: 1` | .search_input |
| Icons with text | `flex-direction: column`, `align-items: center` | .action_container |
| Banner image | `width: 100%` (responsive) | .banner_image |
| Category grid | `flex-wrap: wrap`, `justify-content: space-evenly` | .category_items |
| Footer layout | `display: flex` with 3 columns | .footer_container |
| Footer links | `flex-direction: column` | .footer_column |
| Copyright text | `text-align: end` | .copyright |

### Key CSS from myntra.css

```css
/* Header — Flexbox layout */
header {
    display: flex;
    justify-content: space-between;   /* Left-Center-Right */
    align-items: center;
}

/* Navigation — Horizontal menu */
.nav_bar { display: flex; justify-content: space-evenly; }

/* Hover effect — Pink underline */
.nav_bar a:hover {
    border-bottom: 4px solid #f54e77;
}

/* Search — Grows to fill space */
.search_input { flex-grow: 1; }

/* Category items — Wrapping grid */
.category_items {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-evenly;
}
```

---

# 🧠 MASTER CHEAT SHEET — Complete Memory Aid

## HTML Structure

```
<!DOCTYPE html>  →  <html>  →  <head> (meta, title, link, style)
                           →  <body> (h1-h6, p, a, img, div, span,
                                      header, nav, main, footer,
                                      button, input, sup, i)
```

## HTML vs CSS — What's the Difference?

| | HTML | CSS |
|--|------|-----|
| **Purpose** | Structure (skeleton) 🦴 | Styling (clothes) 👕 |
| **Analogy** | House framework | Paint, furniture, decor |
| **File** | `.html` | `.css` |
| **Syntax** | `<tag>content</tag>` | `selector { property: value; }` |

## 🎯 FILE-TO-TOPIC CROSS-REFERENCE (For Quick Revision)

| File to Open | Topic to Revise | Key Concept |
|-------------|----------------|-------------|
| `index.css` | Colors, CSS Comments | Fix the plain-text bug! |
| `Levels/index.html` | Selectors (ID, Class, Grouping, Universal) | 4 selector types |
| `Levels/level 3.html` | Text Styling (font, text-decoration, text-transform) | font-family, text-align |
| `Levels/level 5.html` | Display (inline-block) | display property |
| `Levels/level 6.html` | Float | float: left/right |
| `padding property.html` | Box Model (margin, padding, border, border-radius) | box-sizing |
| `position property.html` | Positioning (static, relative, absolute, fixed) | z-index |
| `flexbox.html` + `index2.css` | Flexbox Basics | display: flex, justify-content |
| `grid.html` + `grid.css` | CSS Grid | grid-template-columns/rows |
| `Css Transform.html` | Transforms (scale, translate, rotate, skew) | transform property |
| `pseudo classes transtion .html` | Pseudo-classes + Transitions | :hover, :active, transition |
| `Animate.html` | Animations / Keyframes | @keyframes, animation |
| `practice7.html` | Animation (Progress Bar) | Real-world animation |
| `media queries.html` + `practice6.css` | Responsive Design | @media, min/max-width |
| `Responsive.html` | Relative Units (%, em, rem) | em vs rem |
| `fontfamilycss.html` | Google Fonts + Material Icons | font-family, icon fonts |
| `PRACTICE SETS/practice set.html` | Font Awesome Icons | Icon libraries |
| `PRACTICE SETS/Task 2.html` | Background Shorthand | background: color image repeat position |
| `Myntra clone project/myntra clone.html` + `myntra.css` | **Everything Combined!** | Real-world Flexbox project |

## CSS Properties by Category

| Category | Key Properties | Hindi | 📁 File |
|----------|---------------|-------|---------|
| **Text** | font-family, font-size, font-weight, font-style, text-align, text-decoration, text-transform, color, letter-spacing | टेक्स्ट | level 3.html |
| **Box** | width, height, margin, padding, border, border-radius, box-sizing | बॉक्स | padding property.html |
| **Background** | background-color, background-image, background (shorthand) | बैकग्राउंड | Task 2.html |
| **Layout** | display (block, inline, flex, grid, none), position, float, z-index | लेआउट | level 5.html, position property.html |
| **Flexbox** | display: flex, justify-content, align-items, flex-wrap, gap, flex-grow | फ्लेक्सबॉक्स | flexbox.html |
| **Grid** | display: grid, grid-template-columns, grid-template-rows, grid-row, grid-column | ग्रिड | grid.html |
| **Transform** | transform: scale(), translate(), rotate(), skew() | ट्रांसफ़ॉर्म | Css Transform.html |
| **Transition** | transition: property duration timing delay | ट्रांज़िशन | pseudo classes transtion .html |
| **Animation** | @keyframes, animation: name duration timing delay count direction | एनिमेशन | Animate.html |
| **Responsive** | @media, min-width, max-width | रिस्पॉन्सिव | media queries.html |
| **Units** | px, %, em, rem, vh, vw | यूनिट्स | Responsive.html |
| **Pseudo** | :hover, :active, :focus, :nth-child(n) | स्यूडो | pseudo classes transtion .html |
| **Selectors** | element, .class, #id, *, descendant, grouping | सेलेक्टर | Levels/index.html |

---

# ⚠️ 7 Common Mistakes & Fixes from Code Review

```
┌──────┬──────────────────────────────────┬────────────────────────────────────┐
│  #  │ ❌ Mistake                      │ ✅ Fix                            │
├──────┼──────────────────────────────────┼────────────────────────────────────┤
│  1  │ index.css: plain text on line 1  │ Wrap in /* ... */ comment         │
│  2  │ Css Transform: 1sec vs 1s        │ transition: all 1s ease-in        │
│  3  │ grid.css: grid-column: 2/2       │ grid-column: 2/3 (zero width!)    │
│  4  │ Media query: no space before (   │ @media (min-width: 200px)         │
│  5  │ Class: Footer_container mismatch │ HTML class="footer_container"     │
│  6  │ Duplicate font-size in one rule  │ Keep only ONE font-size           │
│  7  │ Missing alt text on images       │ Always add alt="description"      │
└──────┴──────────────────────────────────┴────────────────────────────────────┘
```

---

# 📖 Learning Resources — सीखने के संसाधन

| Resource | Link | Best For |
|----------|------|----------|
| MDN Web Docs | https://developer.mozilla.org/en-US/docs/Web/CSS | Complete reference |
| Flexbox Guide | https://css-tricks.com/snippets/css/a-guide-to-flexbox/ | Visual Flexbox guide |
| Grid Guide | https://css-tricks.com/snippets/css/complete-guide-grid/ | Visual Grid guide |
| W3Schools CSS | https://www.w3schools.com/css/ | Beginner-friendly |
| CSS Animation | https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_animations | Animations guide |

---

*Made with ❤️ while learning HTML & CSS. Open any .html file in your browser to see the magic!*

*HTML और CSS सीखते हुए ❤️ से बनाया गया। कोई भी .html फ़ाइल ब्राउज़र में खोलें और जादू देखें!*

