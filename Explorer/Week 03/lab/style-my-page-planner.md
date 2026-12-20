---
week: 3
title: "W03-EXP-L2 project planner — Style My Personal Web Page"
owner: Salvaton Lloyd Stanley-Kemuel
cohorts: [EXP]
status: ready
version: 1
---

# Project planner: Style My Personal Web Page (W03-EXP-L2)

**Assesses:** W03-ALL-LO1, W03-ALL-LO2, W03-ALL-LO3, W03-ALL-LO4, W03-ALL-LO5 · Read the [full project brief](../project-brief-exp.md) before starting.

## Step 1 — Choose your 3–4 colour palette

Pick coordinated colours with strong dark-on-light or light-on-dark contrast (never pale yellow on white!).

| Role | Example (StudyHub) | Your chosen HEX colour |
|---|---|---|
| Page background | `#F7F9FC` | `#________` |
| Main text colour | `#172235` | `#________` |
| Header / brand primary | `#0D2F5F` | `#________` |
| Accent (borders / buttons) | `#DAA62F` or `#197B66` | `#________` |

---

## Step 2 — Plan your typography & box model spacing

- **Font stack (`font-family`):** e.g. `system-ui, Arial, sans-serif` → _______________________________
- **Page max width (`max-width`):** e.g. `860px` → _______________________________
- **Card padding (`padding`):** e.g. `20px` → _______________________________
- **Card corner roundness (`border-radius`):** e.g. `10px` → _______________________________
- **Space between cards (`margin-bottom`):** e.g. `18px` → _______________________________

---

## Step 3 — Connect your HTML and CSS files

1. Put your Week 02 `index.html` and a new file called `styles.css` inside the **same folder** (or copy [`my-styled-page-starter.html`](my-styled-page-starter.html) and [`styles-starter.css`](styles-starter.css)).
2. Inside the `<head>` of `index.html`, add:
   ```html
   <link rel="stylesheet" href="styles.css">
   ```
3. Add `class="card"` to each `<section>` you want styled as a Box Model card!
4. Or test your CSS live inside the [CSS Style Studio](../demos/d2-css-style-studio/index.html) and click **Download `styles.css`**.

---

## Step 4 — Final check before Week 04 Show & Tell

- [ ] External `styles.css` linked inside `<head>` with `<link rel="stylesheet" href="styles.css">`
- [ ] Clean sans-serif `font-family` and comfortable `line-height` (`1.5`–`1.6`) on `body`
- [ ] 3–4 coordinated hex colours with clear, readable contrast
- [ ] Centred page layout (`max-width`, `margin: 0 auto`, `box-sizing: border-box`)
- [ ] Horizontal Flexbox `<nav>` menu (`display: flex`, `gap`, `flex-wrap: wrap`, `list-style: none`)
- [ ] Section `.card` styling (`padding`, `border`, `border-radius`, `margin-bottom`)
- [ ] Interactive `:hover` state on links or navigation buttons
- [ ] Cleanly styled `<table>` (`border-collapse: collapse`, header styling, alternating row colour)
- [ ] Organised CSS comments (`/* ... */`) plus your AI Use Declaration comment at the bottom
- [ ] **Safeguarding check:** First name or nickname only; no surname, no real school name, no private details, and no real personal photos!
