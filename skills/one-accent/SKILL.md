---
name: one-accent
description: Use when a brand color, accent color or "make it less grey / more branded / add some color" request lands on an existing screen, and before adding any new colored element to a UI. Keeps the accent on the one or two things that are selected or primary, and everything else in greys. Skip for picking a palette from scratch, charts, and illustrations.
---

# One accent

An accent says "look here". Say it on two things and the eye goes to both. Say it on nine and the eye goes nowhere.

## The rule

Greys carry the page. The accent marks the **one thing that is selected** and the **one thing the screen exists for**. That is usually two elements: the current item in a nav or tab bar, and the primary action.

## Why

- Each colored element looks fine alone. A colored heading looks designed. A colored top line looks branded. The harm only shows when you add them up.
- Contrast needs a quiet background. The accent is loud only where its neighbors are grey.
- A page with many accents has no primary action. Users have to read to find out what to do.

## Steps

1. Find the brand color. Make it one token, for example `--accent`. Never write the hex twice.
2. Write the greys the page already uses. Do not add new ones.
3. List every place the accent could go. For each one, ask: is this selected, or is this the screen's main action?
4. Yes: use the accent. No: leave it grey. Do not look for a reason to say yes.
5. If two actions both seem primary, the screen has a design problem. Keep one as primary, make the other a normal grey button, and say so in your answer.
6. Count the accent elements and run the check below.

## Do

- Accent on the current page in the nav (`aria-current="page"`).
- Accent on the one primary button.
- Accent on the thing a picture is about, like the single bar that matters in a chart.
- Greys for headings, column titles, labels, links in running text, secondary buttons, icons and borders.
- Keep hover and focus in greys too, except the focus ring, which may use the accent.

## Don't

- A colored line, bar or gradient across the top of the page "for brand".
- Colored table headings or section titles.
- Tinted backgrounds on table heads, rows or cards.
- A colored link on every row.
- Brand color on every button.
- A second accent hiding as a status or a gradient. Two accents is still two accents.

## Check

Before you answer, count every element that paints the accent at rest: text, background, border, outline, underline, shadow, SVG fill or stroke.

- 1 to 3: pass. Say which elements and why each one earns it.
- 4 or more: for each extra one, write why it is selected or primary. If you cannot, turn it grey.
- Tell the user the final number.

When a user asks for "more color", keep the rule and say it in one line: "The accent is on the current page and the main button. Everything else stays grey so those two stand out."
