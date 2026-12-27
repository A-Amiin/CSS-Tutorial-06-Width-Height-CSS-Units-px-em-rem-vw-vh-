# CSS 06 — Width, Height & Units

> CSS Fundamentals · Technical Reference
>
> **Prerequisite:** CSS Box Model  
> **Next topic:** CSS Display

## Contents

1. [Width and height](#1-width-and-height)
2. [Sizing and the box model](#2-sizing-and-the-box-model)
3. [Minimum and maximum dimensions](#3-minimum-and-maximum-dimensions)
4. [CSS length units](#4-css-length-units)
5. [Pixels and percentages](#5-pixels-and-percentages)
6. [Font-relative units: em and rem](#6-font-relative-units-em-and-rem)
7. [Viewport-relative units](#7-viewport-relative-units)
8. [Choosing the right sizing strategy](#8-choosing-the-right-sizing-strategy)
9. [Practical example: responsive component](#9-practical-example-responsive-component)
10. [Key takeaways](#10-key-takeaways)

---

## 1. Width and height

The `width` and `height` properties specify the dimensions of an element's sizing box. Whether this represents the content box or the border box depends on its `box-sizing` value.

| Property | Initial value | Purpose |
|---|---|---|
| `width` | `auto` | Sets the element's width |
| `height` | `auto` | Sets the element's height |

```html
<div class="box">CSS sizing</div>
```

```css
.box {
  width: 240px;
  height: 120px;
  background: #2563eb;
  color: white;
}
```

```text
             width: 240px
       ◄────────────────────►
       ┌────────────────────┐ ▲
       │                    │ │
       │     CSS sizing     │ │ height: 120px
       │                    │ │
       └────────────────────┘ ▼
```

### Fixed sizing vs. automatic sizing

```css
.fixed {
  width: 300px;
  height: 100px;
}

.automatic {
  width: auto;
  height: auto;
}
```

For a non-replaced block element in normal flow:

- `width: auto` generally fills the available horizontal space after accounting for margins, borders and padding.
- `height: auto` generally grows according to the content.
- Fixed dimensions do not automatically increase when the content grows.
- `width: auto` is not necessarily equivalent to `width: 100%`.

> **Note:** Layout modes such as Flexbox and Grid, absolutely positioned elements, and replaced elements such as images have additional sizing rules. Width and height generally do not apply to non-replaced inline elements, such as a normal inline `span`.

### Demonstration: content growth

```html
<div class="fixed-height">
  Add several lines of content to this element and inspect what happens.
  The content may extend beyond the specified height.
</div>

<div class="auto-height">
  Add several lines of content to this element and inspect what happens.
  The element grows with its content.
</div>
```

```css
.fixed-height,
.auto-height {
  width: 220px;
  border: 2px solid #2563eb;
  padding: 12px;
  margin-bottom: 48px;
}

.fixed-height {
  height: 48px;
}

.auto-height {
  height: auto;
}
```

By default, overflowing content may remain visible outside the element. A fixed height is not a clipping instruction.

---

## 2. Sizing and the box model

The default sizing model is `content-box`. Padding and border are added outside the declared content width and height.

```css
.box {
  width: 200px;
  padding: 20px;
  border: 5px solid #2563eb;
}
```

### Visual comparison

Both elements declare the same width, padding and border.

```text
CONTENT-BOX                                    BORDER-BOX

           Outer width: 250px                        Outer width: 200px
     ◄─────────────────────────────►             ◄───────────────────────►
     ┌─────────────────────────────┐             ┌───────────────────────┐
     │5│20│                     │20│5│           │5│20│               │20│5│
     │ │  │    Content: 200px   │  │ │           │ │  │ Content: 150px│  │ │
     └─────────────────────────────┘             └───────────────────────┘

       5 + 20 + 200 + 20 + 5 = 250px               5 + 20 + 150 + 20 + 5 = 200px
```

| Measurement | `content-box` | `border-box` |
|---|---:|---:|
| Declared width | 200px | 200px |
| Horizontal padding | 40px | 40px |
| Horizontal borders | 10px | 10px |
| Actual content width | 200px | 150px |
| Border-box width | **250px** | **200px** |

```css
.content-box {
  box-sizing: content-box;
  width: 200px;
  padding: 20px;
  border: 5px solid #2563eb;
}

.border-box {
  box-sizing: border-box;
  width: 200px;
  padding: 20px;
  border: 5px solid #16a34a;
}
```

```html
<div class="content-box">content-box</div>
<div class="border-box">border-box</div>
```

The same principle applies vertically to height. Neither model includes margins in the declared dimension.

### Recommended baseline

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

This makes declared dimensions more predictable. If the specified border-box dimension is smaller than its combined padding and borders, however, the content size cannot become negative; the actual box can exceed the specified dimension.

**DevTools:** Inspect both elements using the Box Model panel and compare their content widths.

---

## 3. Minimum and maximum dimensions

A preferred size can be constrained using minimum and maximum sizes.

| Property | Purpose |
|---|---|
| `min-width` | Prevents width from becoming smaller than the specified minimum |
| `max-width` | Prevents width from becoming larger than the specified maximum |
| `min-height` | Prevents height from becoming smaller than the specified minimum |
| `max-height` | Prevents height from becoming larger than the specified maximum |

### 3.1 Responsive width with max-width

```html
<div class="container">
  <p>A responsive container with a maximum width.</p>
</div>
```

```css
.container {
  box-sizing: border-box;
  width: 100%;
  max-width: 600px;
  margin-inline: auto;
  padding: 24px;
  background: #dbeafe;
}
```

Assuming the containing block has the dimensions below:

```text
Available width: 360px
┌──────────────────────┐
│██████████████████████│  Container = 360px
└──────────────────────┘

Available width: 600px
┌────────────────────────────────────┐
│████████████████████████████████████│  Container = 600px
└────────────────────────────────────┘

Available width: 960px
┌────────────────────────────────────────────────────────────┐
│           ████████████████████████████████████             │
└────────────────────────────────────────────────────────────┘
            ◄──────── Container = 600px ────────►
```

The container shrinks on smaller screens and stops growing at 600px. Automatic inline margins center it when there is extra space.

### 3.2 Min-width and overflow

```css
.card {
  width: 50%;
  min-width: 240px;
  max-width: 480px;
}
```

| Containing block | Preferred width (50%) | Used width* |
|---:|---:|---:|
| 200px | 100px | 240px |
| 400px | 200px | 240px |
| 600px | 300px | 300px |
| 960px | 480px | 480px |
| 1200px | 600px | 480px |

\* Simplified normal-flow example without additional layout constraints.

```mermaid
flowchart TD
    A["Preferred width: 50%"] --> B{"Below min-width?"}
    B -->|Yes| C["Use 240px"]
    B -->|No| D{"Above max-width?"}
    D -->|Yes| E["Use 480px"]
    D -->|No| F["Use preferred width"]
    classDef result fill:#dbeafe,stroke:#2563eb,color:#172554
    class C,E,F result
```

A minimum width can cause horizontal overflow if the available space is narrower than that minimum. If explicit minimum and maximum constraints conflict, the minimum wins.

### 3.3 Min-height vs. height

```css
.panel-fixed {
  height: 150px;
}

.panel-flexible {
  min-height: 150px;
}
```

- `height: 150px` specifies a fixed preferred height.
- `min-height: 150px` establishes a baseline while allowing the panel to grow with its content when height is automatic.

### 3.4 Max-height and scrollable content

```html
<div class="activity">
  <p>Activity 01 — Account created</p>
  <p>Activity 02 — Profile updated</p>
  <p>Activity 03 — Settings saved</p>
  <p>Activity 04 — New message</p>
  <p>Activity 05 — Request received</p>
  <p>Activity 06 — Request approved</p>
</div>
```

```css
.activity {
  max-height: 150px;
  overflow-y: auto;
  padding: 12px;
  border: 1px solid #94a3b8;
}
```

`max-height` limits the preferred height; `overflow-y: auto` makes the content scroll when necessary.

---

## 4. CSS length units

CSS lengths are values consisting of a number and a unit, such as `24px` or `2rem`. Percentages are a distinct CSS value type that frequently work alongside lengths in sizing properties.

| Category | Unit | Reference |
|---|---|---|
| Absolute length | `px` | CSS reference pixel |
| Percentage | `%` | Property-dependent reference size |
| Font-relative | `em` | Relevant font size |
| Font-relative | `rem` | Root element's font size |
| Viewport-relative | `vw` | 1% of viewport width |
| Viewport-relative | `vh` | 1% of viewport height |

```mermaid
flowchart LR
    A["CSS sizing values"] --> B["Absolute"]
    A --> C["Percentage"]
    A --> D["Font-relative"]
    A --> E["Viewport-relative"]
    B --> P["px"]
    C --> Q["%"]
    D --> R["em / rem"]
    E --> S["vw / vh"]
    classDef unit fill:#dbeafe,stroke:#2563eb,color:#172554
    class P,Q,R,S unit
```

Zero-length values generally do not require a unit: `margin: 0`. Non-zero plain numbers are not valid for width or height, e.g. `width: 200`.

---

## 5. Pixels and percentages

### 5.1 Pixels — fixed CSS lengths

```css
.avatar {
  width: 48px;
  height: 48px;
}

.divider {
  height: 1px;
}
```

A CSS pixel is not necessarily one physical screen pixel. Device pixel ratio and browser zoom affect how CSS pixels map to physical pixels.

Typical uses: borders, fixed-size icons, precise component constraints.

### 5.2 Percentages — relative dimensions

```html
<div class="parent">
  <div class="child">50% of the parent content width</div>
</div>
```

```css
.parent {
  width: 400px;
  background: #e2e8f0;
}

.child {
  width: 50%;
  padding-block: 16px;
  background: #2563eb;
  color: white;
}
```

```text
Containing block: 400px
◄────────────────────────────────────────►
┌────────────────────────────────────────┐
│████████████████████                    │
└────────────────────────────────────────┘
 ◄───── 200px ─────►

400px × 50% = 200px
```

In this normal-flow example, the child's percentage width resolves against the containing block's content width. The reference is not always the immediate parent's outer width.

### 5.3 Percentage height: definite sizing

Percentage heights have an additional requirement in common normal-flow layouts: the containing block needs a definite height.

```html
<div class="parent">
  <div class="child">50%</div>
</div>
```

```css
.parent {
  height: 300px;
  background: #e2e8f0;
}

.child {
  height: 50%;
  background: #2563eb;
  color: white;
}
```

```text
             Parent: 300px
            ┌───────────────┐ ▲
            │███████████████│ │
            │ Child: 150px  │ │ 50%
            ├───────────────┤ │
            │               │ │ 300px
            │               │ │
            └───────────────┘ ▼
```

With `height: auto` on the parent, the in-flow child's percentage height generally behaves as `auto` when the containing block's height is indefinite. Flexbox, Grid and positioned layouts can establish definite sizes through additional rules.

---

## 6. Font-relative units: em and rem

### 6.1 em — element-relative font sizing

For most properties, `1em` equals the element's computed font size. When used in `font-size` itself, `em` is relative to the inherited font size.

```html
<div class="parent">
  <p class="child">Example text</p>
</div>
```

```css
.parent {
  font-size: 20px;
}

.child {
  font-size: 1.5em; /* 30px: 20 × 1.5 */
  padding: 1em;     /* 30px: child's computed font size */
  width: 8em;       /* 240px: 30 × 8 */
}
```

### 6.2 rem — root-relative sizing

`rem` uses the computed font size of the root element, normally `html`.

```css
html {
  font-size: 100%; /* Often 16px, depending on browser/user settings */
}

.card {
  font-size: 1rem;    /* 16px if root is 16px */
  padding: 1.5rem;   /* 24px */
  width: 20rem;      /* 320px */
}
```

### 6.3 Nested font sizing: em vs. rem

Assume the root font size is 16px; both nested elements specify `1.5em` or `1.5rem`.

```html
<section class="em">
  Parent
  <div class="em">Nested child</div>
</section>

<section class="rem">
  Parent
  <div class="rem">Nested child</div>
</section>
```

```css
.em {
  font-size: 1.5em;
}

.rem {
  font-size: 1.5rem;
}
```

```text
EM — relative to inherited font size    REM — relative to root font size

Root: 16px                              Root: 16px
  └─ Parent: 24px                         └─ Parent: 24px
       └─ Child: 36px                          └─ Child: 24px

16 × 1.5 = 24                           16 × 1.5 = 24
24 × 1.5 = 36                           16 × 1.5 = 24
```

| Unit | Root font size | Parent font size | Value | Result for child font-size |
|---|---:|---:|---|---:|
| em | 16px | 24px | 1.5em | 36px |
| rem | 16px | 24px | 1.5rem | 24px |

### 6.4 Component-relative spacing with em

```html
<button class="button">Default</button>
<button class="button button-large">Large</button>
```

```css
.button {
  font: inherit;
  font-size: 1rem;
  padding: 0.65em 1.2em;
  border: 0;
  border-radius: 0.4em;
  background: #2563eb;
  color: white;
}

.button-large {
  font-size: 1.25rem;
}
```

Scaling the button's font size also scales its padding and border radius, because those values depend on its own computed font size.

**Guideline:** Use `rem` for consistent global text and spacing scales; use `em` when a dimension should scale with its component's typography. Avoid overriding user font-size preferences without a clear reason.

---

## 7. Viewport-relative units

`vw` and `vh` are relative to the viewport, rather than the containing block or font size.

```css
.hero {
  width: 80vw;
  min-height: 50vh;
}
```

| Viewport dimensions | 1vw | 1vh | 80vw | 50vh |
|---|---:|---:|---:|---:|
| 1200 × 800px | 12px | 8px | 960px | 400px |
| 400 × 800px | 4px | 8px | 320px | 400px |

```text
Viewport: 1000 × 600px
◄──────────────────── 100vw ─────────────────────►
┌─────────────────────────────────────────────────┐ ▲
│     ┌─────────────────────────────────────┐     │ │
│     │              width: 80vw            │     │ │
│     │                = 800px              │     │ │
│     │                                     │     │ │ 100vh
│     │          min-height: 50vh           │     │ │ = 600px
│     │                 = 300px             │     │ │
│     └─────────────────────────────────────┘     │ │
│                                                 │ │
└─────────────────────────────────────────────────┘ ▼
```

### 7.1 100% vs. 100vw

```css
.parent {
  width: 400px;
}

.relative-to-container {
  width: 100%;
}

.relative-to-viewport {
  width: 100vw;
}
```

For a 1000px-wide viewport, the first child is 400px wide and the second is 1000px wide (assuming no additional constraints).

`100vw` can produce horizontal overflow when a classic vertical scrollbar occupies space or the element is inside a narrower container. For normal full-width containers, prefer an automatic width or `width: 100%` with appropriate box sizing.

### 7.2 Full-height sections and mobile browsers

```css
.hero {
  min-height: 100vh;  /* Fallback */
  min-height: 100dvh; /* Dynamic viewport height */
}
```

Mobile browser toolbars can change the visible area while scrolling. Modern viewport units provide more control:

| Unit | Reference |
|---|---|
| `svh` | Small viewport height (expanded browser UI) |
| `lvh` | Large viewport height (retracted browser UI) |
| `dvh` | Dynamic viewport height (changes with browser UI) |

Standard `vh` corresponds to the large viewport size in modern CSS. `svh` is useful for a stable fit when browser controls are visible; `dvh` follows the changing viewport but can cause resizing as browser UI changes.

---

## 8. Choosing the right sizing strategy

| Requirement | CSS approach |
|---|---|
| Precise border or fixed icon size | `1px`, `24px` |
| Fluid width within a parent | `width: 100%` or `width: auto` |
| Readable, constrained container | `width: 100%; max-width: 48rem` |
| Content that must grow vertically | `height: auto; min-height: ...` |
| Consistent global spacing | `rem` |
| Component spacing proportional to text | `em` |
| Viewport-relative section | `min-height: 100dvh` |
| Fluid image without distortion | `max-width: 100%; height: auto` |

### Common mistakes

| Avoid | Reason | Prefer |
|---|---|---|
| Fixed 1200px width for a page | Can overflow narrow screens | Fluid width with a maximum |
| Fixed height on text-heavy cards | Content can overflow as text grows | Automatic height or minimum height |
| `width: 100%` plus padding under `content-box` | The outer box can exceed its parent | `border-box` or `width: auto` |
| Percentage height in an indefinite-height parent | Percentage may not resolve as intended | Define a suitable height or use content-driven sizing |
| `100vw` for every container | Ignores containing block width | `100%` or automatic width |
| Nested `em` font sizes without planning | Relative sizes can compound | `rem` for consistent typography |

---

## 9. Practical example: responsive component

A complete runnable HTML document demonstrating the sizing concepts without requiring Flexbox, Grid, JavaScript, or media queries.

**Design requirements**

- Page spans the available width and has a viewport-relative minimum height.
- Card fills the available content space up to 32rem.
- Card grows vertically with content but maintains a minimum height.
- Typography and spacing use root-relative units.
- Button scales its padding with its text size.
- Long content is allowed to scroll within a bounded activity section.

```text
NARROW VIEWPORT                      WIDE VIEWPORT
┌──────────────────────────┐         ┌──────────────────────────────────────────┐
│  ┌────────────────────┐  │         │          ┌────────────────────┐          │
│  │ CSS Fundamentals   │  │         │          │ CSS Fundamentals   │          │
│  │                    │  │         │          │                    │          │
│  │ Width, Height      │  │         │          │ Width, Height      │          │
│  │ & Units            │  │         │          │ & Units            │          │
│  │                    │  │         │          │                    │          │
│  │ [Continue lesson]  │  │         │          │ [Continue lesson]  │          │
│  │                    │  │         │          │                    │          │
│  └────────────────────┘  │         │          └────────────────────┘          │
└──────────────────────────┘         └──────────────────────────────────────────┘
  Width: available space                        Max-width: 32rem
  Height: content-driven                        Centered with auto margins
```

### Complete implementation

Save as `index.html` and open it in a browser.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>CSS Sizing — Responsive Component</title>
  <style>
    *,
    *::before,
    *::after {
      box-sizing: border-box;
    }

    html {
      font-size: 100%;
    }

    body {
      margin: 0;
      min-height: 100vh;
      min-height: 100dvh;
      padding: 2rem 1rem;
      background: #f1f5f9;
      color: #0f172a;
      font-family: system-ui, sans-serif;
      line-height: 1.6;
    }

    .card {
      width: 100%;
      max-width: 32rem;
      min-height: 16rem;
      margin-inline: auto;
      padding: 1.5rem;
      background: white;
      border: 1px solid #cbd5e1;
      border-radius: 1rem;
      overflow-wrap: anywhere;
    }

    .eyebrow {
      margin: 0;
      color: #1d4ed8;
      font-size: 0.875rem;
      font-weight: 700;
    }

    h1 {
      margin-block: 0.5rem 1rem;
      font-size: 2rem;
      line-height: 1.2;
    }

    .description {
      margin-block: 0 1.5rem;
      font-size: 1rem;
      color: #475569;
    }

    .button {
      display: inline-block;
      max-width: 100%;
      padding: 0.65em 1.2em;
      border-radius: 0.5em;
      background: #1d4ed8;
      color: white;
      font-size: 1rem;
      font-weight: 600;
      text-decoration: none;
    }

    .activity {
      max-height: 8rem;
      overflow-y: auto;
      padding: 0.75rem;
      margin-top: 1.5rem;
      border: 1px solid #e2e8f0;
      border-radius: 0.5rem;
    }

    .activity p {
      margin-block: 0.5rem;
    }
  </style>
</head>
<body>
  <main class="card">
    <p class="eyebrow">CSS Fundamentals</p>
    <h1>Width, Height &amp; Units</h1>
    <p class="description">
      Learn how to control element dimensions with fixed, relative,
      and viewport-based sizing.
    </p>
    <a class="button" href="#activity">View lesson topics</a>

    <section id="activity" class="activity" tabindex="0"
             aria-label="Lesson topics">
      <p>01 — Width and height</p>
      <p>02 — The box model</p>
      <p>03 — Minimum and maximum sizes</p>
      <p>04 — Pixels and percentages</p>
      <p>05 — Font-relative units</p>
      <p>06 — Viewport units</p>
    </section>
  </main>
</body>
</html>
```

### Verification cases

Assuming a 16px root font size, no space-consuming vertical scrollbar, and the given CSS:

| Viewport width | Body horizontal padding | Card border-box width |
|---:|---:|---:|
| 320px | 32px | 288px |
| 375px | 32px | 343px |
| 768px | 32px | 512px |
| 1440px | 32px | 512px |

Additional checks in DevTools:

- [ ] Resize the viewport from 320px to 1440px.
- [ ] Change `max-width` to `none` and compare the wide layout.
- [ ] Replace the card's `min-height` with a small fixed height and add more text.
- [ ] Disable `border-box` to inspect horizontal sizing differences.
- [ ] Simulate a 20px root font size and observe the card and typography scaling.
- [ ] Change the button's font size from `1rem` to `1.25rem` and observe padding.
- [ ] Compare the activity section with and without `overflow-y: auto`.

---

## 10. Key takeaways

- Width and height specify preferred dimensions; layout algorithms and constraints determine the final used size.
- `box-sizing: border-box` includes padding and border within declared dimensions.
- Minimum sizes establish lower limits; maximum sizes establish upper limits.
- `%`, `em`, `rem`, `vw` and `vh` use different reference sizes.
- Content-driven height and fluid width with explicit limits are good defaults for responsive components.
- Choose units based on what a dimension should respond to, not based on a single universal unit preference.

---

**End of reference · CSS 06**
