---
week: 2
title: "W02-EXP-L1 HTML tag detective and bug doctor — worksheet"
owner: Salvaton Lloyd Stanley-Kemuel
cohorts: [EXP]
status: ready
version: 1
---

# HTML Tag Detective & Bug Doctor 🩺 (W02-EXP-L1)

**Assesses:** W02-ALL-LO1, W02-ALL-LO2, W02-ALL-LO3, W02-ALL-LO5 · **Time:** 40 minutes · **Work:** pairs  
Read the [Week 02 assignment guide](../assignment-guide-exp.md) before starting.

## Part A — HTML tag detective (15 min)

Open [StudyHub HTML X-Ray](../demos/d1-view-source-and-xray/studyhub-xray.html) and turn **HTML X-Ray Mode** on. Click elements on the page to inspect their tags.

### 1. Match each HTML tag to its job

Write the matching letter (**A–F**) beside each tag:

| HTML tag | Your letter | Jobs |
|---|---|---|
| `<h1>` | | **A.** Displays a picture using `src` and `alt` |
| `<p>` | | **B.** Creates a clickable hyperlink using `href` |
| `<ul>` | | **C.** Holds structured rows and columns of data |
| `<a>` | | **D.** Main page heading (usually one per page) |
| `<img>` | | **E.** Groups a paragraph of everyday text |
| `<table>` | | **F.** Starts a bulleted (unordered) list |

### 2. Dissect an HTML element

Look carefully at this element:

```html
<a href="https://studyhub.example/maths">Start Maths Revision</a>
```

- Opening tag: _______________________________
- Attribute name: ____________________________
- Attribute value: ___________________________
- Visible content: ___________________________
- Closing tag: _______________________________

### 3. Void element & accessibility check

```html
<img src="mascot.png" alt="StudyHub owl wearing headphones">
```

- Why does `<img>` have no closing `</img>` tag? _______________________________
- Who does the `alt` attribute help, and when does it show up? _______________________________

### 4. Heading hierarchy

Why should a page normally use **one** `<h1>` for its main title instead of using `<h1>` for every big sentence?

______________________________________________________________________________

---

## Part B — HTML bug doctor (20 min)

Open [HTML Bug Doctor](../demos/d3-html-bug-doctor/bug-doctor.html) in your browser. Fix all five broken StudyHub snippets until each one gets a green **Healthy!** badge, then record your diagnosis below:

| Patient | What looked wrong? | What was the HTML bug? | How did you fix it? |
|---|---|---|---|
| 1. Giant Everything | | | |
| 2. Mystery Picture | | | |
| 3. Nowhere Link | | | |
| 4. Tangled List | | | |
| 5. Inside-Out Tags | | | |

---

## Part C — Sketch the DOM tree (5 min)

Draw the nested boxes (or branching family tree) for this StudyHub snippet:

```html
<main>
  <section>
    <h2>Maths Homework</h2>
    <p>Complete <strong>5 questions</strong> before Friday.</p>
    <ul>
      <li>Fractions</li>
      <li>Percentages</li>
    </ul>
  </section>
</main>
```

*(Draw your DOM tree or nested boxes in the space below or on paper.)*

- Which element is the **parent** of both `<li>` elements? _______________________________
- Which element is the **child** of `<p>`? _______________________________

---

### Try This ⭐

Open the [HTML Tag Sandbox](../demos/d2-html-tag-sandbox/index.html) and type:

```html
<h2>My StudyHub Tip</h2>
<p>Always check your <em>closing tags</em>!</p>
```

Delete the `/` from `</h2>` so it becomes `<h2>`. What changed in the **Live Preview** and the **DOM Tree**?

______________________________________________________________________________

---

### AI Use Declaration

```text
I used AI for: ___________________________________________________________
(e.g., "None" or "Asking for an example of a nested HTML list")
I understand and can explain every answer on this sheet in my own words.
```
