---
week: 3
title: "W03-EXP-L1 CSS box detective and style doctor — worksheet"
owner: Salvaton Lloyd Stanley-Kemuel
cohorts: [EXP]
status: ready
version: 1
---

# CSS Box Detective & Style Doctor 🎨 (W03-EXP-L1)

**Assesses:** W03-ALL-LO1, W03-ALL-LO2, W03-ALL-LO3, W03-ALL-LO5 · **Time:** 40 minutes · **Work:** pairs  
Read the [Week 03 assignment guide](../assignment-guide-exp.md) before starting.

## Part A — CSS rule & box model detective (15 min)

### 1. Dissect a CSS rule

Look at this CSS rule:

```css
.card {
  background-color: #F7F9FC;
}
```

- Selector: _______________________________
- Property: _______________________________
- Value: __________________________________

### 2. Match each CSS selector to what it targets

Write the matching letter (**A–D**) beside each selector:

| CSS selector | Your letter | What it selects |
|---|---|---|
| `h1` | | **A.** One unique element with `id="timetable"` |
| `.card` | | **B.** Every `<a>` link that lives inside a `<nav>` |
| `#timetable` | | **C.** Every `<h1>` heading element on the page |
| `nav a` | | **D.** Every element with `class="card"` |

### 3. Box Model lab

Open the [Box Model Explorer](../demos/d3-box-model-explorer/box-model.html). Set **Width** = `240px`, **Padding** = `20px`, **Border** = `5px`, and **Margin** = `15px`.

- With `box-sizing: content-box`, what is the **Total Box Width** (content + left/right padding + left/right border)? ____________
- Switch to `box-sizing: border-box`. What is the **Total Box Width** now? ____________
- In one sentence, how is **padding** different from **margin**?

______________________________________________________________________________

---

## Part B — CSS style doctor (20 min)

Open [CSS Style Doctor](../demos/d4-css-style-doctor/style-doctor.html) in your browser. Fix all five broken StudyHub stylesheets until each one earns a green **Styled & Healthy!** badge, then fill in your clinic notes:

| Patient | What looked wrong? | What was the CSS bug? | How did you fix it? |
|---|---|---|---|
| 1. British Spelling Trap | | | |
| 2. Missing Semicolon | | | |
| 3. Dot vs Hash Mix-Up | | | |
| 4. Squished StudyHub Card | | | |
| 5. Vertical Nav Stack | | | |

---

## Part C — Sketch your box model card & palette (5 min)

Draw one section card from your personal web page showing all four Box Model layers from the inside out: **Content → Padding → Border → Margin**.

Write down 3 hex colours you plan to use for your Week 03 project (check that text and background have high contrast!):
1. **Main dark colour:** `#________`
2. **Light background colour:** `#________`
3. **Accent colour:** `#________`

---

### Try This ⭐

Open the [CSS Style Studio](../demos/d2-css-style-studio/index.html) and add these two rules at the bottom:

```css
h1 { color: #197B66; }
h1 { color: #B42318; }
```

1. Which colour wins? _______________________________
2. Now change the first rule from `h1` to `header h1`. Which colour wins now, and why?

______________________________________________________________________________

---

### AI Use Declaration

```text
I used AI for: ___________________________________________________________
(e.g., "None" or "Checking whether two hex colours have good contrast")
I understand and can explain every answer on this sheet in my own words.
```
