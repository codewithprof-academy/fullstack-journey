---
week: 2
title: "Week 02 assignment guide — Explorers"
owner: Salvaton Lloyd Stanley-Kemuel
cohorts: [EXP]
status: ready
version: 1
---

# CodeWithProf - NextGen Web, Cloud & AI Engineering Bootcamp - (Explorers) Cohort 1
## Week 02 Assignment Guide · Explorers (Ages 9–14)
### In-Class Lab: HTML Tag Detective & Bug Doctor

---

## W02-EXP-A1 · HTML Tag Detective & Bug Doctor

**Assesses:** W02-ALL-LO1, W02-ALL-LO2, W02-ALL-LO3, W02-ALL-LO5  
**Time:** 40 minutes (Session B)  
**Work mode:** Pairs (work with a lab buddy)  
**Starter worksheet:** [HTML tag detective and bug doctor worksheet](lab/html-tag-detective-worksheet.md)  
**Tools used:** [StudyHub HTML X-Ray](demos/d1-view-source-and-xray/studyhub-xray.html) and [HTML Bug Doctor](demos/d3-html-bug-doctor/bug-doctor.html) (open both files in a browser)

---

### Goal

Become an HTML detective and bug doctor! In this three-part mission, you will:
1. Break apart real HTML elements to identify **opening tags**, **closing tags**, **attributes**, and **content**.
2. Rescue five broken **StudyHub** snippets using the interactive **HTML Bug Doctor** app.
3. Sketch a mini **DOM tree** (box map) for a StudyHub homework card so you can see how HTML tags nest inside one another.

---

### What You Start With

- A printed or digital copy of the **HTML Tag Detective & Bug Doctor Worksheet**.
- The **StudyHub HTML X-Ray** and **HTML Bug Doctor** web apps opened in your browser (no internet or installs needed).
- Coloured pens or highlighters (optional, for colour-coding opening tags, attributes, and nested boxes).

---

### Steps & Requirements

#### Part A: HTML Tag Detective (15 minutes)

Every HTML page is built from **elements**. Most elements wrap content inside an opening tag and a closing tag, like a sandwich:

```html
<a href="homework.html">Open StudyHub Homework</a>
```

- Opening tag: `<a href="homework.html">`
- Attribute name: `href`
- Attribute value: `"homework.html"`
- Visible content: `Open StudyHub Homework`
- Closing tag: `</a>`

Some tags — called **void elements** (such as `<img>`, `<br>`, and `<hr>`) — do not wrap text and do not have a closing tag.

Open the [StudyHub HTML X-Ray](demos/d1-view-source-and-xray/studyhub-xray.html) demo, switch **HTML X-Ray Mode** on, and complete Part A on your worksheet:
1. Match six core HTML tags (`<h1>`, `<p>`, `<ul>`, `<a>`, `<img>`, `<table>`) to the job each one does on StudyHub.
2. Dissect this HTML element into its opening tag, attribute name, attribute value, content, and closing tag:
   ```html
   <a href="https://studyhub.example/maths">Start Maths Revision</a>
   ```
3. Look at this image tag:
   ```html
   <img src="mascot.png" alt="StudyHub owl wearing headphones">
   ```
   - Why is there no `</img>` closing tag?
   - Who benefits from the `alt` attribute, and when does it appear on screen?
4. Why should a page normally have only **one** `<h1>` heading, instead of using `<h1>` just to make every sentence look huge?

#### Part B: HTML Bug Doctor (20 minutes)

Open the [HTML Bug Doctor](demos/d3-html-bug-doctor/bug-doctor.html) app in your browser. Five broken StudyHub web page "patients" are waiting in the clinic!

For each patient (Patients 1 to 5):
1. Read the **Symptom** and look at the broken **Live Preview**.
2. Find the HTML mistake in the code editor and fix it.
3. Click **Check Diagnosis** until you earn a green **Healthy!** badge.
4. Record what the bug was and how you fixed it in the table on your worksheet.

| Patient | What looked wrong? | What was the HTML bug? | How did you fix it? |
|---|---|---|---|
| 1. Giant Everything | | | |
| 2. Mystery Picture | | | |
| 3. Nowhere Link | | | |
| 4. Tangled List | | | |
| 5. Inside-Out Tags | | | |

#### Part C: Sketch the DOM Tree (5 minutes)

Browsers read HTML from top to bottom and build a family tree of boxes called the **DOM** (Document Object Model).

Look at this small StudyHub snippet:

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

In the drawing box on your worksheet, draw the nested boxes (or branching tree) starting from `<main>` down to `<li>` and `<strong>`. Label which element is the **parent** of the two `<li>` items.

---

### Try This Twist ⭐

Open the [live HTML Tag Sandbox](demos/d2-html-tag-sandbox/index.html) and type:

```html
<h2>My StudyHub Tip</h2>
<p>Always check your <em>closing tags</em>!</p>
```

Now delete the `/` in `</h2>` so it says `<h2>` twice.
- Watch what happens in the **Live Preview** and the **DOM Tree** panel!
- Why does a browser try to guess what you meant instead of crashing completely?

---

### Done When (Checklist)

- [ ] All four Tag Detective questions in Part A are answered clearly.
- [ ] All five patients in the HTML Bug Doctor earned a green **Healthy!** badge and are recorded in the Part B table.
- [ ] The Part C DOM tree drawing clearly shows nesting from `<main>` down to `<strong>` and both `<li>` elements.
- [ ] You can explain to your instructor in plain words what the difference is between a **tag**, an **attribute**, and **semantic HTML**.

---

### How to Submit

- Hold up your completed worksheet (or show your digital worksheet and Bug Doctor score) during the Session B lab check-in.
- If using a digital worksheet, save your file and submit it to your classroom folder.
- Pair buddies: Take turns typing on the keyboard, and make sure **both** of you fill in your own worksheet!

---

### AI Use Declaration

Fill in this box at the bottom of your worksheet:

```text
I used AI for: ___________________________________________________________
(e.g., "None" or "Asking for an example of a nested HTML list")
I understand and can explain every answer on this sheet in my own words.
```

---

### Rubric Reference

Your instructor will check the [completion checklist above](#done-when-checklist). Complete Parts A, B, and C and explain how tags and attributes structure a web page to demonstrate the Week 02 learning goals.
