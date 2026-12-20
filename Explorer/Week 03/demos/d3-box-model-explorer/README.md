---
week: 3
title: "D3 — Interactive Box Model Explorer"
owner: Salvaton Lloyd Stanley-Kemuel
cohorts: [EXP, BLD, CL]
status: ready
version: 1
---

<img src="../../../../assets/cwp-logo-primary-transparent-320w.png" alt="CodeWithProf logo" width="100">

# D3 — Interactive Box Model Explorer (W03-ALL-LO3)

Every HTML element on a web page is a rectangular box made of four layers from the inside out: **Content → Padding → Border → Margin**.

Open [the Box Model Explorer](box-model.html) by double-clicking the file — no installs or internet needed.

## Experiments to try

1. Drag the **Padding** slider from `0px` to `30px`. Notice how padding creates **inner breathing room** inside the border (the background colour fills the padding!).
2. Drag the **Margin** slider from `0px` to `30px`. Notice how margin pushes **outside** the border to create space between neighbouring boxes.
3. Set **Width** = `240px`, **Padding** = `20px`, and **Border** = `5px`.
   - Under `content-box`, check the **Total Box Width** (`240 + 40 + 10 = 290px`).
   - Switch to `border-box`. Notice Total Box Width locks cleanly at `240px`! That is why modern stylesheets start with `* { box-sizing: border-box; }`.
4. Record your findings on the [Week 03 worksheet](../../lab/css-box-detective-worksheet.md).
