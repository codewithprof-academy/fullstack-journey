---
week: 2
title: "D3 — HTML Bug Doctor"
owner: Salvaton Lloyd Stanley-Kemuel
cohorts: [EXP, BLD, CL]
status: ready
version: 1
---

<img src="../../../../assets/cwp-logo-primary-transparent-320w.png" alt="CodeWithProf logo" width="100">

# D3 — HTML Bug Doctor (W02-ALL-LO2, W02-ALL-LO5)

Open [HTML Bug Doctor](bug-doctor.html) by double-clicking the file in your folder. No internet or installs are needed.

## How to run this demo

Five broken **StudyHub** HTML snippets have arrived at the clinic! Work through **Patients 1 to 5** in order:

1. Read the **Symptom** and look at the **Live Preview**.
2. Spot the HTML bug in the code box and edit the code to fix it.
3. Click **Check Diagnosis**. If something is still wrong, read the hint and try again.
4. Once all five patients show a green **Healthy!** badge, record your diagnoses on the [Week 02 lab worksheet](../../lab/html-tag-detective-worksheet.md).

## The 5 bugs you will meet

| Patient | Bug type | Why it matters |
|---|---|---|
| 1. Giant Everything | Missing `/` in a closing tag | Browsers may treat later text as part of the heading |
| 2. Mystery Picture | Typo in `src` + missing `alt` | Images fail to load, and screen readers have nothing to read |
| 3. Nowhere Link | Missing `href` attribute | Without `href`, an `<a>` tag is not clickable |
| 4. Tangled List | Mismatched `<ul>`/`</ol>` & missing `<li>` | Broken list structure confuses browsers and assistive tools |
| 5. Inside-Out Tags | Overlapping closing tags | Tags must close in reverse order, like nesting dolls |
