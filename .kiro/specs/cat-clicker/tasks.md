# Implementation Plan: Cat Clicker

## Overview

Build a single `index.html` file in the workspace root. All work happens in that one file: HTML structure, Tailwind utility classes, custom CSS keyframes, and vanilla JavaScript. Tasks progress from skeleton → styling → animations → counter logic → wiring → polish.

## Tasks

- [x] 1. Create the HTML skeleton with Tailwind CDN
  - Create `index.html` at the workspace root with `<!DOCTYPE html>`, `<html>`, `<head>`, and `<body>` tags.
  - Add the Tailwind CSS CDN `<script>` tag inside `<head>`.
  - Add a `<meta charset="UTF-8">` and a `<meta name="viewport">` tag.
  - Add a page `<title>` of "Cat Clicker".
  - Apply Tailwind classes to `<body>`: `bg-pink-100 min-h-screen flex flex-col items-center justify-center gap-6`.
  - _Requirements: 4.1, 4.4_

- [x] 2. Add the cat character and page heading
  - [x] 2.1 Add the `<h1>` heading
    - Add `<h1>` with text "🐾 Click the Cat! 🐾" styled with Tailwind: `text-4xl font-bold text-pink-500 tracking-wide`.
    - _Requirements: 1.4_
  - [x] 2.2 Add the cat emoji element
    - Add `<div id="cat">` containing the 🐱 emoji.
    - Apply Tailwind classes: `text-[10rem] cursor-pointer select-none leading-none`.
    - _Requirements: 1.1, 1.3_

- [x] 3. Add the click counter display
  - Add a wrapping `<div>` with Tailwind: `flex flex-col items-center gap-1`.
  - Inside it, add `<p id="counter" class="text-7xl font-extrabold text-purple-500">0</p>`.
  - Add a label below: `<p class="text-lg font-semibold text-pink-400 uppercase tracking-widest">clicks</p>`.
  - _Requirements: 3.1, 3.4_

- [x] 4. Define CSS keyframe animations
  - Add a `<style>` block in `<head>` (after the Tailwind CDN script).
  - Define `@keyframes cat-happy` — scale 1→1.4→1.2→1 with a small Y translate.
  - Define `@keyframes cat-jumping` — translateY 0→-80px→0.
  - Define `@keyframes cat-sleeping` — rotate 0→20deg and opacity 1→0.5→1.
  - Define three utility classes `.anim-happy`, `.anim-jumping`, `.anim-sleeping` each setting `animation-name`, `animation-duration: 600ms`, `animation-timing-function: ease-in-out`, `animation-fill-mode: both`.
  - _Requirements: 2.3, 2.4, 2.5, 4.2_

- [ ] 5. Implement the click handler in vanilla JavaScript
  - [x] 5.1 Wire up the core click logic
    - Add a `<script>` tag at the bottom of `<body>`.
    - Declare `const STATES = ['anim-happy', 'anim-jumping', 'anim-sleeping']`.
    - Declare `let clickCount = 0` and `let locked = false`.
    - Add a `click` event listener on `#cat`.
    - Inside the handler: guard with `if (locked) return;`, set `locked = true`, increment `clickCount`, update `#counter` text content.
    - _Requirements: 2.1, 3.2, 3.3_
  - [x] 5.2 Add random animation selection and cleanup
    - Inside the handler: pick `chosen = STATES[Math.floor(Math.random() * STATES.length)]` and call `cat.classList.add(chosen)`.
    - Add an `animationend` listener with `{ once: true }` that removes `chosen` from classList and sets `locked = false`.
    - Add a 700ms `setTimeout` fallback that removes `chosen` and releases the lock if `animationend` never fires.
    - _Requirements: 2.1, 2.2, 2.6_
  - [-] 5.3 Write property test for animation state validity (Property 1)
    - **Property 1: Animation state validity**
    - Simulate 50 click events in JS; for each, record which class was added; assert it is always a member of `{anim-happy, anim-jumping, anim-sleeping}`.
    - **Validates: Requirements 2.1**
  - [~] 5.4 Write property test for animation lock (Property 2)
    - **Property 2: Animation lock prevents re-entry**
    - Simulate a click to start an animation, then simulate a second click before `animationend`; assert the counter did not change on the second click.
    - **Validates: Requirements 2.2**
  - [~] 5.5 Write property test for animation cleanup (Property 3)
    - **Property 3: Animation cleanup**
    - For each of the three animation classes, add the class then fire `animationend`; assert all three animation classes are absent from the element and `locked === false`.
    - **Validates: Requirements 2.6**
  - [~] 5.6 Write property test for click counter increment (Property 4)
    - **Property 4: Click counter monotone increment**
    - Run N sequential click cycles (with simulated `animationend` after each); assert `#counter` text equals String(N) after each step.
    - **Validates: Requirements 3.2, 3.3**

- [~] 6. Polish: visual details and accessibility
  - Add a `title` attribute `"Click me!"` to `#cat` for hover tooltip.
  - Add `role="button"` and `aria-label="Click the cat"` to `#cat`.
  - Add a subtle `hover:scale-110 transition-transform duration-150` Tailwind class to `#cat` for hover feedback.
  - Optionally add a pastel gradient background: replace `bg-pink-100` with a Tailwind `bg-gradient-to-br from-pink-100 to-purple-100` class pair.
  - _Requirements: 1.2, 4.2_

- [~] 7. Checkpoint — verify the final file
  - Ensure `index.html` exists at the workspace root.
  - Open the file and confirm: cat emoji is visible and large, heading is present, counter starts at 0, and all three animation classes are defined in the `<style>` block.
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional property tests — skip for a faster build.
- The entire deliverable is one file: `index.html`.
- No npm, no bundler, no external local assets required.
- Property tests (5.3–5.6) can be implemented as a separate `<script>` block or a small `test.js` file in the same folder.
