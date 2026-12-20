# Next session handoff

Updated: 2026-12-20

Start with [`AGENTS.md`](AGENTS.md), then inspect the current files before editing. This handoff preserves the decisions from the current session; it is not a substitute for checking the repository.

## User's goal and decisions

- Organize Week 01 and build a reusable navigation structure for a 16-week cohort. Add each new week as files become available.
- Use the full brand name **CodeWithProf - NextGen Web, Cloud & AI Engineering Bootcamp - (Explorers) Cohort 1** and **Explorers ages 9–14**.
- Use `Salvaton Lloyd Stanley-Kemuel` as the owner in course Markdown frontmatter.
- Use the logos in `assets/` in READMEs and, where useful, the slides and PDF.
- Make demos practical for participants. Week 01 and Week 02 must not depend on running Python scripts or installs. Week 01 D3 visibly shows an IP address through a non-Python activity; Week 02 activities run offline in a browser.

## Current structure and materials

- [`README.md`](README.md) → [`Explorer/README.md`](Explorer/README.md) → [`Explorer/Week 01/README.md`](Explorer/Week%2001/README.md), [`Explorer/Week 02/README.md`](Explorer/Week%2002/README.md), and [`Explorer/Week 03/README.md`](Explorer/Week%2003/README.md) provide the main navigation. The root index reserves Weeks 04–16 for future material.
- Week 01 contains a [30-slide PPTX](Explorer/Week%2001/Code_with_Prof_Week_01_Fullstack_Journey.pptx), a [13-page reading PDF](Explorer/Week%2001/Code_with_Prof_Week_01_Student_Reading_Notes.pdf), assignment and project guides, two lab worksheets, and [D1–D5 demos](Explorer/Week%2001/demos/README.md).
- Week 02 (**HTML: Build Your First Web Page**) contains a [29-slide PPTX](Explorer/Week%2002/Code_with_Prof_Week_02_HTML_First_Web_Page.pptx), a [13-page reading PDF](Explorer/Week%2002/Code_with_Prof_Week_02_Student_Reading_Notes.pdf), the [HTML Tag Detective & Bug Doctor assignment guide](Explorer/Week%2002/assignment-guide-exp.md), the [My First Personal Web Page project brief](Explorer/Week%2002/project-brief-exp.md), two lab worksheets plus a commented starter HTML template in [`Explorer/Week 02/lab/`](Explorer/Week%2002/lab/README.md), and five browser-only [D1–D5 demos](Explorer/Week%2002/demos/README.md).
- Week 03 (**CSS: Style & Design Your Web Page**) contains a [29-slide PPTX](Explorer/Week%2003/Code_with_Prof_Week_03_CSS_Style_Your_Web_Page.pptx), a [10-page reading PDF](Explorer/Week%2003/Code_with_Prof_Week_03_Student_Reading_Notes.pdf), the [CSS Box Detective & Style Doctor assignment guide](Explorer/Week%2003/assignment-guide-exp.md), the [Style My Personal Web Page project brief](Explorer/Week%2003/project-brief-exp.md), two lab worksheets plus linked starter HTML and CSS files in [`Explorer/Week 03/lab/`](Explorer/Week%2003/lab/README.md), and five browser-only [D1–D5 demos](Explorer/Week%2003/demos/README.md):
  - D1: [`theme-switcher.html`](Explorer/Week%2003/demos/d1-same-html-different-css/theme-switcher.html) — switch 4 themes on identical StudyHub HTML.
  - D2: [`index.html`](Explorer/Week%2003/demos/d2-css-style-studio/index.html) — live CSS editor, snippet buttons, preview, and `styles.css` download.
  - D3: [`box-model.html`](Explorer/Week%2003/demos/d3-box-model-explorer/box-model.html) — interactive Box Model sliders and `content-box` vs `border-box` toggle.
  - D4: [`style-doctor.html`](Explorer/Week%2003/demos/d4-css-style-doctor/style-doctor.html) — 5-patient interactive CSS debugging clinic matching Assignment W03-EXP-A1.
  - D5: [`README.md`](Explorer/Week%2003/demos/d5-devtools-styles-and-contrast/README.md) — browser DevTools Styles, Computed Box Model, and WCAG contrast guide.
- Week 01's `dns_lookup.py` and `tiny_server.py` remain in the repository as later previews. Do not run them for Week 01 verification.
- The supplied logo variants and avatars are in [`assets/`](assets/). Main, Week 01–03, and demo READMEs reference the logo. Weeks 01–03 PDFs and PPTX decks share the CodeWithProf branding and palette.

## Verification already done

- All 38 course Markdown files (Weeks 01–03 and root/Explorer indexes) were checked for `owner: Salvaton Lloyd Stanley-Kemuel`, working local links, and valid relative image paths (0 errors).
- Week 03's PDF was visually inspected across all 10 pages; Week 03's 29-slide PPTX archive passed ZIP integrity checks.
- All 5 Week 03 HTML files (D1–D4 demos and the linked starter page) were smoke-tested in headless Chrome (`--dump-dom`) to confirm clean rendering and interactive script initialization.
- Week 01 Python demo scripts were not run.

## Known gaps and next steps

- No Week 04–16 material is present yet (Week 03 slides and reading notes preview **Week 04: JavaScript — Make Your Web Page Interactive**). When Week 04 arrives, create `Explorer/Week 04/README.md`, link every real file there, and update the root and Explorer indexes.
- Visually open the Week 02 and Week 03 PPTX files in PowerPoint, LibreOffice, or WPS Office when convenient to spot-check font fallback and spacing across all slides.
- The Week 01 reading PDF mentions a separate *Student Practical Guide* that is not in this repository. The current assignment and lab files supply Week 01 practice; add and link the guide only if it becomes available.
- If the Week 01 DNS browser activity is changed, verify that an actual participant can see an IP address on a network with access to Google Public DNS. Keep the `nslookup` alternative.
- Recheck local links and owner values after future additions. Update this handoff with new work and unresolved items.
- Keep the learner-facing READMEs focused on how to use the course. Put file-maintenance instructions in `AGENTS.md` or this handoff instead of the public course guides.

## Git and session continuity

This folder is a Git repository on `main`, tracking `origin/main` at `https://github.com/codewithprof-academy/fullstack-journey.git`. Keep course materials, supplied assets, and agent handoff files tracked; `.gitignore` excludes generated graph data, local caches, and temporary files. Check `git status` before future changes.

To resume the requested Codex session from a terminal in this repository, run:

```sh
codex resume 01a12c10-fb2e-79e0-86aa-d75da51239c6
```

The command opens an interactive Codex session. This handoff remains the durable reference for repository decisions and current state.
