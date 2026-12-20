---
week: 2
title: "D5 — Browser Elements Panel & Accessibility Check"
owner: Salvaton Lloyd Stanley-Kemuel
cohorts: [EXP, BLD, CL]
status: ready
version: 1
---

<img src="../../../../assets/cwp-logo-primary-transparent-320w.png" alt="CodeWithProf logo" width="100">

# D5 — Inspecting the DOM & Accessibility (W02-ALL-LO3, W02-ALL-LO5)

In Week 01 Demo D5, you opened browser Developer Tools to inspect the **Network** tab. In Week 02, open the **Elements** tab (called **Inspector** in Firefox) to see the live HTML DOM tree of any page!

## Part 1 — Inspect StudyHub Mini-Site (Explorers, Builders & Career Launch)

1. Open [StudyHub Home](../d4-studyhub-mini-site/index.html) in Chrome, Edge, or Firefox.
2. Right-click the `StudyHub — Explorer Learning Portal` heading and choose **Inspect**.
3. Look at the **Elements** panel:
   - Expand and collapse `<header>`, `<nav>`, `<main>`, `<section>`, and `<footer>`.
   - Hover over each tag in DevTools and watch the browser highlight that exact box on the page.
4. Double-click the text inside `<h1>` in DevTools and change it temporarily (for example, to `My Super StudyHub!`). Press **Enter**.
   - **Important:** Refresh the page (`F5` / `Cmd+R`). Your temporary edit disappears! DevTools changes only your local view in memory — it never edits the real file or website on a server.

## Part 2 — Quick 4-Point Accessibility Audit (Builders & Career Launch)

Check any HTML page you build (or `https://example.com/`) against these four questions:

| Check | What to look for in DevTools **Elements** | Why it matters |
|---|---|---|
| 1. Language | Does `<html lang="en">` include `lang`? | Helps screen readers pronounce words accurately |
| 2. Landmarks | Are `<header>`, `<nav>`, `<main>`, and `<footer>` present? | Lets keyboard and screen-reader users jump straight to content |
| 3. Headings | Is there one `<h1>`, followed by `<h2>` and `<h3>` without skipping levels? | Creates a clear table of contents for everyone |
| 4. Images & Links | Does every `<img>` have `alt`, and does every `<a>` explain where it goes? | Avoids "mystery images" and vague "click here" links |

## Career Launch extension (optional)

Open Chrome DevTools → **Elements** → **Accessibility** pane (next to Styles/Computed) and inspect the **Accessibility Tree** for `<nav>` and `<img alt="...">`. Notice how semantic HTML automatically creates roles (`navigation`, `heading`, `link`, `img`) without extra code.
