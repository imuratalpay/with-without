---
name: keyboard-instant
description: Use when building or reviewing anything a keyboard shortcut opens, closes or switches, such as a command menu, a search palette opened with Cmd+K or Ctrl+K, a dialog, a sheet, a sidebar toggle or a tab switch, and whenever a request asks for an open or close animation on something that also has a shortcut ("make the search smooth", "add a polished command menu", "animate the palette"). Makes a change the keyboard starts appear on the next frame, while the same change started with the pointer keeps its animation. Skip for motion nothing triggers, like loaders and progress.
---

# Keyboard instant

A shortcut is a promise of speed. Someone who presses Cmd+K already knows what will open. Making them watch it open, fifty times a day, turns a nice animation into waiting.

## The rule

Look at what started the change, not at the change.

- **Keyboard:** the result is there on the next frame. No fade, no scale, no slide, in or out.
- **Pointer:** the same surface may animate. A short open on click shows where the thing came from, and the person clicking is looking at it anyway.

This is about where the input came from. It is not a motion preference setting, and it does not turn motion off for anyone. Clicking still gets the animation.

## Why

- A shortcut user moves at the speed of their hands. Any delay between the key and the result reads as lag, even 150ms.
- Animation helps a person follow a change they did not expect. A shortcut is never unexpected to the person pressing it.
- Repetition makes it worse. Motion that is pleasant once becomes friction on the tenth open.
- The bug hides in review. One animation bound to both the button and the shortcut looks polished in a demo and nothing breaks, so nothing flags it.

## Steps

1. List every way the surface opens and closes: the button, the shortcut, Escape, a click outside, selecting a result.
2. Mark each one as keyboard or pointer at the moment it happens, from the event itself (`keydown` versus `click` or `pointerdown`). Don't guess from global state.
3. Pass that origin to the open and close code, for example as a data attribute such as `data-origin="keyboard"` on the surface or its backdrop.
4. Keep the existing animation for pointer. For keyboard, render the final state directly: final opacity, no transform, transitions off for that change.
5. Closing follows the key that closed it. Escape closes at once. A click on the backdrop may animate out.
6. Focus moves to the input on the same frame the surface appears, whichever way it opened.
7. Run the check below.

## Do

- Open and close with no transition when Cmd+K, Ctrl+K, `/` or Escape did it.
- Keep a short ease-out open when the search button was clicked.
- Use one origin value per open. Reset it when the surface closes.
- Use the project's own duration and easing tokens for the pointer path.

## Don't

- Bind one open animation to both the button and the shortcut.
- Fade or scale a backdrop on a keyboard open while the panel itself appears at once. The whole change should land together.
- Add a delay before focusing the input "so the animation can finish".
- Treat this as a reduced motion fix. It is a separate rule and both can apply.
- Remove the pointer animation to make the rule pass.

## Check

Open the surface with the shortcut and measure the time from the `keydown` until it is fully visible: computed opacity 1 and transform none on the panel and everything behind it.

- One frame or less (about 16ms at 60Hz): pass.
- More: find the transition or animation that still runs on the keyboard path and remove it for that origin.

Then click the button and confirm the open still animates. Tell the user both results in one line, for example: "Cmd+K opens in one frame, the button still opens with a 150ms fade."
