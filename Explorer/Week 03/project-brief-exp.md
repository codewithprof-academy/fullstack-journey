---
week: 3
title: "Week 03 project brief — Explorers"
owner: Salvaton Lloyd Stanley-Kemuel
cohorts: [EXP]
status: ready
version: 1
---

# CodeWithProf - NextGen Web, Cloud & AI Engineering Bootcamp - (Explorers) Cohort 1
## Week 03 Project Brief · Explorers (Ages 9–14)
### Project: Style My Personal Web Page

---

## Project Overview

**Project ID:** W03-EXP-P1  
**Assesses:** W03-ALL-LO1, W03-ALL-LO2, W03-ALL-LO3, W03-ALL-LO4, W03-ALL-LO5  
**Design planner:** [Style my personal web page planner](lab/style-my-page-planner.md)  
**Starter files:** [`my-styled-page-starter.html`](lab/my-styled-page-starter.html) and [`styles-starter.css`](lab/styles-starter.css)  
**Format:** Your Week 02 `index.html` linked to a brand-new external `styles.css` file  
**Due date:** Next Session A (start of Week 04)

---

## The Scenario: Giving Your StudyHub Page a Brand Makeover! 🎨

Last week, you built the semantic HTML skeleton of your **Explorer Tech Profile** or **Fictional StudyHub Club Page**. Right now, it looks like a plain black-and-white document.

This week, you put on your **UI Designer & Frontend Developer** hat! StudyHub wants every Explorer profile and club page to look welcoming, clean, easy to read, and well organised — **without breaking the HTML structure** underneath.

Your mission is to create an external stylesheet (`styles.css`), connect it to your `index.html` using `<link rel="stylesheet" href="styles.css">`, and transform your page into a polished web design!

*(If you did not bring your Week 02 file, copy [`my-styled-page-starter.html`](lab/my-styled-page-starter.html) and [`styles-starter.css`](lab/styles-starter.css) into a new folder, rename them to `index.html` and `styles.css`, and make them yours!)*

---

## Requirements

Your linked `index.html` and `styles.css` files must include every item in the table below:

| # | Requirement | CSS concepts to use | What to achieve |
|---|---|---|---|
| 1 | **External stylesheet linked cleanly** | `<link rel="stylesheet" href="styles.css">` | Put all your CSS rules in `styles.css` (not scattered inline in HTML!) |
| 2 | **Readable typography & spacing** | `font-family`, `font-size`, `line-height` | Set a clean sans-serif font stack and comfortable line spacing (`1.5` or `1.6`) on `body` |
| 3 | **Cohesive, high-contrast palette** | `color`, `background-color` (HEX values) | Use 3–4 coordinated colours with clear dark-on-light or light-on-dark contrast |
| 4 | **Centred page container** | `max-width`, `margin: 0 auto;`, `box-sizing: border-box;` | Keep your content neatly centred so text lines are never stretched across a wide screen |
| 5 | **Styled `<header>` & horizontal Flexbox `<nav>`** | `display: flex;`, `gap`, `flex-wrap: wrap;`, `list-style: none;` | Turn your navigation links into a tidy horizontal menu bar |
| 6 | **Box Model section cards** | `.card` class, `padding`, `border`, `border-radius`, `margin-bottom` | Give each `<section>` clean breathing room, soft corners, and visible separation |
| 7 | **Interactive `:hover` state** | `a:hover` (or `.nav-link:hover`) | Change link background or underline smoothly when a mouse hovers over a navigation button |
| 8 | **Cleanly styled `<table>`** | `border-collapse: collapse;`, `th`, `td`, `tr:nth-child(even)` | Style your timetable with a bold header row, cell padding, and subtle alternating row shading |
| 9 | **Helpful CSS comments & AI declaration** | `/* ... */` | Organise your stylesheet with section comments plus an AI Use Declaration comment at the bottom |

> **Remember:** CSS uses American English spelling (`color`, `background-color`, `center`) even when your page text uses UK English (`colour`, `centre`)!

---

## "Make It Yours" Creative Ideas ✨

Want to go even further? Try one or two of these extra CSS touches:
- Add a subtle `box-shadow` to your `.card` sections to make them float gently above the background.
- Use CSS Custom Properties (`:root { --brand: #0D2F5F; }`) at the top of `styles.css` so you can switch your whole theme colour in one line!
- Add a styled **badge** (`span.badge`) with `border-radius: 999px` next to your nickname or club name.
- Use `display: flex; gap: 16px; flex-wrap: wrap;` to place two small highlight cards side-by-side!

---

## 🛡️ Non-Negotiable Safeguarding Rules

Just like Weeks 01 and 02, check every rule before saving or sharing your styled page:
- **First name or nickname only:** Never write your surname in your HTML, `<title>`, CSS comments, or filenames.
- **No private details:** Never include your home address, phone number, email, birthday, or real school name.
- **No real photos of yourself or friends:** Use supplied course graphics in `assets/`, cartoons, mascots, or inline SVGs.
- **Accessible contrast:** Never put neon yellow text on a white background or dark blue text on a black background — make sure everyone can read your page comfortably!

---

## Milestones

- **Session B (In Class — 45 min):** Plan your colour palette and spacing on the [design planner](lab/style-my-page-planner.md), link `styles.css` to your `index.html`, and style your typography, header, Flexbox nav bar, and cards.
- **Take-Home (At Home — ≤ 1 hour):** Style your timetable, add `:hover` states, check colour contrast, add CSS comments and your AI Use Declaration, and test by resizing your browser window.
- **Week 04 Session A (Show & Tell — 15 min):** Present your styled page in class before we bring it to life with JavaScript!

---

## Deliverables

1. Your `index.html` and `styles.css` files in the same folder (opening `index.html` displays all your styles cleanly).
2. Your completed [design planner](lab/style-my-page-planner.md).
3. Your **AI Use Declaration** inside a CSS comment at the bottom of `styles.css`:
   ```css
   /*
     AI Use Declaration:
     I used AI for: None (or describe what you asked, e.g. "suggesting a high-contrast teal palette")
     I understand and can explain every CSS rule in this file in my own words.
   */
   ```

---

## Showcase & Show-and-Tell

In Week 04 Session A, you will share your page in a 2-minute live showcase:
- Open `index.html` in a browser and hover over your `<nav>` links to show your `:hover` state.
- Open browser DevTools (**Inspect**) on one section card, show the **Box Model diagram** (margin, border, padding, content), and explain why you chose your spacing!
- Share your favourite CSS property from Week 03.

---

## Rubric Reference

Your instructor will check that `styles.css` loads cleanly in the browser, passes all 9 CSS requirements in the table above, maintains readable colour contrast, follows every safeguarding rule, and includes your AI Use Declaration comment. Use the [design planner](lab/style-my-page-planner.md) to check off each item before submitting.
