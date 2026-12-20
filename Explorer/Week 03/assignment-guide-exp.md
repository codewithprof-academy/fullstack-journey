---
week: 3
title: "Week 03 assignment guide — Explorers"
owner: Salvaton Lloyd Stanley-Kemuel
cohorts: [EXP]
status: ready
version: 1
---

# CodeWithProf - NextGen Web, Cloud & AI Engineering Bootcamp - (Explorers) Cohort 1
## Week 03 Assignment Guide · Explorers (Ages 9–14)
### In-Class Lab: CSS Box Detective & Style Doctor

---

## W03-EXP-A1 · CSS Box Detective & Style Doctor

**Assesses:** W03-ALL-LO1, W03-ALL-LO2, W03-ALL-LO3, W03-ALL-LO5  
**Time:** 40 minutes (Session B)  
**Work mode:** Pairs (work with a lab buddy)  
**Starter worksheet:** [CSS box detective and style doctor worksheet](lab/css-box-detective-worksheet.md)  
**Tools used:** [Interactive Box Model Explorer](demos/d3-box-model-explorer/box-model.html) and [CSS Style Doctor](demos/d4-css-style-doctor/style-doctor.html) (open both files in a browser)

---

### Goal

Become a CSS designer and style doctor! In this three-part mission, you will:
1. Dissect CSS rules and explore how **content**, **padding**, **border**, and **margin** change the size and spacing of every element on a web page.
2. Rescue five broken **StudyHub** stylesheets in the interactive **CSS Style Doctor** clinic.
3. Sketch a colour palette and Box Model card for your own personal web page.

---

### What You Start With

- A printed or digital copy of the **CSS Box Detective & Style Doctor Worksheet**.
- The **Box Model Explorer** and **CSS Style Doctor** web apps opened in your browser (no internet or installs needed).
- Coloured pens or highlighters (optional, for colour-coding padding, border, and margin layers).

---

### Steps & Requirements

#### Part A: CSS Rule & Box Model Detective (15 minutes)

Every CSS rule tells the browser **which** HTML elements to target (the **selector**) and **how** to style them (one or more `property: value;` declarations inside curly braces `{ }`):

```css
.card {
  background-color: #F7F9FC;
  padding: 16px;
}
```

Open the [Interactive Box Model Explorer](demos/d3-box-model-explorer/box-model.html) in your browser and complete Part A on your worksheet:
1. Label the **selector**, **property**, and **value** in `.card { background-color: #F7F9FC; }`.
2. Match four CSS selectors (`h1`, `.card`, `#timetable`, `nav a`) to what each one targets.
3. In the **Box Model Explorer**, set **Content Width** to `240px`, **Padding** to `20px`, **Border** to `5px`, and **Margin** to `15px`.
   - With `box-sizing: content-box`, what is the **Total Box Width** (including padding and border)?
   - Now switch to `box-sizing: border-box`. What happens to the Total Box Width?
4. In one sentence, explain the difference between **padding** and **margin**.

#### Part B: CSS Style Doctor (20 minutes)

Open the [CSS Style Doctor](demos/d4-css-style-doctor/style-doctor.html) app in your browser. Five broken **StudyHub** stylesheets have checked into the clinic!

For each patient (Patients 1 to 5):
1. Read the **Symptom** and look at the broken **Live Preview**.
2. Spot the CSS bug in the stylesheet box and fix it.
3. Click **Check Diagnosis** until you earn a green **Styled & Healthy!** badge.
4. Record the bug and your fix in the table on your worksheet.

| Patient | What looked wrong? | What was the CSS bug? | How did you fix it? |
|---|---|---|---|
| 1. British Spelling Trap | | | |
| 2. Missing Semicolon | | | |
| 3. Dot vs Hash Mix-Up | | | |
| 4. Squished StudyHub Card | | | |
| 5. Vertical Nav Stack | | | |

#### Part C: Sketch Your Box Model Card & Palette (5 minutes)

On your worksheet, draw one card from your Week 02 personal web page (for example, your *About Me* section) showing all four Box Model layers from the inside out:
`Content → Padding → Border → Margin`

Then write down **3 hex colours** you want to use in your Week 03 project:
- 1 dark main colour (e.g. `#0D2F5F` navy)
- 1 light background colour (e.g. `#F7F9FC` soft grey-white)
- 1 accent colour (e.g. `#DAA62F` gold or `#197B66` teal)

---

### Try This Twist ⭐

Open the [Live CSS Style Studio](demos/d2-css-style-studio/index.html) and write TWO rules for `h1` at the bottom of the CSS editor:

```css
h1 { color: #197B66; }
h1 { color: #B42318; }
```

- Which colour wins — teal (`#197B66`) or red (`#B42318`)?
- Now change the FIRST rule's selector from `h1` to `header h1` (more specific!). Which colour wins now? Why is CSS called **Cascading** Style Sheets?

---

### Done When (Checklist)

- [ ] All four CSS Rule & Box Model questions in Part A are answered clearly.
- [ ] All five patients in CSS Style Doctor earned a green **Styled & Healthy!** badge and are recorded in the Part B table.
- [ ] The Part C sketch labels Content, Padding, Border, and Margin and lists your 3 planned hex colours.
- [ ] You can explain to your instructor in plain words the difference between `.class` and `#id` selectors, and between `padding` and `margin`.

---

### How to Submit

- Hold up your completed worksheet (or show your digital worksheet and Style Doctor score) during the Session B lab check-in.
- If using a digital worksheet, save your file and submit it to your classroom folder.
- Pair buddies: Take turns typing on the keyboard, and make sure **both** of you complete your own worksheet!

---

### AI Use Declaration

Fill in this box at the bottom of your worksheet:

```text
I used AI for: ___________________________________________________________
(e.g., "None" or "Checking whether two hex colours have good contrast")
I understand and can explain every answer on this sheet in my own words.
```

---

### Rubric Reference

Your instructor will check the [completion checklist above](#done-when-checklist). Complete Parts A, B, and C and explain how selectors and the Box Model style HTML to demonstrate the Week 03 learning goals.
