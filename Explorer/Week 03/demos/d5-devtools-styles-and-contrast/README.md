---
week: 3
title: "D5 — DevTools Styles, Box Model & Colour Contrast"
owner: Salvaton Lloyd Stanley-Kemuel
cohorts: [EXP, BLD, CL]
status: ready
version: 1
---

<img src="../../../../assets/cwp-logo-primary-transparent-320w.png" alt="CodeWithProf logo" width="100">

# D5 — Inspecting Live CSS & Colour Contrast (W03-ALL-LO3, W03-ALL-LO5)

In Week 02, you explored the DevTools **Elements** panel to view the HTML DOM tree. In Week 03, look right beside it at the **Styles** and **Computed** panes to debug CSS like a real frontend engineer!

## Part 1 — Inspect the Box Model & Toggle CSS (Explorers, Builders & Career Launch)

1. Open the [Week 03 starter page](../../lab/my-styled-page-starter.html) (or your own styled `index.html`) in Chrome, Edge, or Firefox.
2. Right-click one of the `.card` sections and choose **Inspect**.
3. In the **Styles** pane:
   - Untick the checkbox beside `padding: 20px 24px;` or `border-radius: 10px;` and watch the card change instantly!
   - Click a colour swatch next to `background-color` to test a different colour live.
   - Remember: refreshing the page resets DevTools experiments — copy any edits you want to keep back into your real `styles.css` file.
4. Open the **Computed** pane (or scroll to the bottom of **Styles**) to see the live **Box Model diagram** showing the exact pixel sizes of **margin**, **border**, **padding**, and **content**.

## Part 2 — Checking Colour Contrast (Builders & Career Launch)

1. In Chrome or Edge DevTools, right-click any text element (such as a navigation link inside `<header>`), choose **Inspect**, and click the small colour square next to `color:` in the **Styles** pane.
2. Look at the **Contrast ratio** indicator in the colour picker:
   - **AA (4.5:1 or higher for normal text):** Good, readable contrast!
   - **Below 4.5:1:** Too faint — darken the text or lighten the background until the green tick appears.
3. Hover over `<ul class="nav-list">` in DevTools and click the tiny **`flex`** badge next to it to highlight Flexbox spacing and `gap` overlays directly on the page.
