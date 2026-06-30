# Design Document: Cat Clicker

## Overview

A single self-contained `index.html` file. No build tools, no frameworks. All styles come from Tailwind CSS loaded via CDN; all interactivity is vanilla JavaScript embedded in a `<script>` tag. The cat character is a large emoji that reacts to clicks with randomised CSS keyframe animations, and a click counter updates live in the DOM.

## Architecture

```
index.html
├── <head>
│   ├── Tailwind CSS CDN link
│   └── <style> block — custom @keyframes + animation classes
├── <body>  (Tailwind: bg-pink-100 min-h-screen flex flex-col items-center justify-center)
│   ├── <h1>  — page title
│   ├── <div id="cat">  — the clickable cat emoji (🐱)
│   ├── <p id="counter-label">  — "clicks" label
│   └── <p id="counter">  — numeric click count
└── <script>  — click handler + animation logic
```

## Components

### Cat Element (`#cat`)

- Renders the 🐱 emoji.
- Tailwind classes: `text-[10rem] cursor-pointer select-none transition-transform`.
- Receives the `click` event listener.
- Animation state is applied by adding one of three CSS classes: `anim-happy`, `anim-jumping`, `anim-sleeping`.
- While any animation class is present the click handler is locked (no new animation starts mid-animation).

### Click Counter (`#counter`)

- Plain numeric text node, initialised to `"0"`.
- Updated synchronously inside the click handler: `counter.textContent = String(++clickCount)`.

### Animation Classes

Three classes, each using a unique `@keyframes` rule:

| Class | Keyframes | Effect |
|---|---|---|
| `anim-happy` | `cat-happy` | Scale up to 1.4× then back, with a small bounce |
| `anim-jumping` | `cat-jumping` | Translate Y from 0 → −80px → 0 |
| `anim-sleeping` | `cat-sleeping` | Rotate 20°, reduce opacity to 0.5, return |

All animations use `animation-duration: 600ms`, `animation-timing-function: ease-in-out`, `animation-fill-mode: both`.

### JavaScript Logic

```pseudocode
const STATES = ['anim-happy', 'anim-jumping', 'anim-sleeping']
let clickCount = 0
let locked = false

function onCatClick():
    if locked: return
    locked = true
    clickCount += 1
    counter.textContent = String(clickCount)
    chosen = STATES[Math.floor(Math.random() * 3)]
    cat.classList.add(chosen)
    cat.addEventListener('animationend', function handler():
        cat.classList.remove(chosen)
        locked = false
        cat.removeEventListener('animationend', handler)
    , { once: true })
```

## Data Model

No persistent state. Single runtime variable `clickCount` (integer, starts at 0).

## Error Handling

- If `Math.random()` returns edge values (0.0 or values approaching 1.0), the index calculation `Math.floor(Math.random() * 3)` always returns 0, 1, or 2 — all valid indices. No additional guard needed.
- If an `animationend` event never fires (e.g., animation cancelled by browser), `locked` stays `true`. Mitigation: use `{ once: true }` on the listener and add a 700ms `setTimeout` fallback that calls the same cleanup logic.

## Keyframe Definitions

```css
@keyframes cat-happy {
  0%   { transform: scale(1) translateY(0); }
  40%  { transform: scale(1.4) translateY(-20px); }
  70%  { transform: scale(1.2) translateY(0); }
  100% { transform: scale(1) translateY(0); }
}

@keyframes cat-jumping {
  0%   { transform: translateY(0); }
  40%  { transform: translateY(-80px); }
  100% { transform: translateY(0); }
}

@keyframes cat-sleeping {
  0%   { transform: rotate(0deg); opacity: 1; }
  40%  { transform: rotate(20deg); opacity: 0.5; }
  80%  { transform: rotate(10deg); opacity: 0.7; }
  100% { transform: rotate(0deg); opacity: 1; }
}
```

## Responsive Design

Tailwind utility classes handle all responsive layout. The page uses `min-h-screen flex flex-col items-center justify-center` on `<body>` — the cat is always centred regardless of viewport size.

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Animation state validity

For any number of clicks, each click must result in the cat element receiving exactly one animation class, and that class must be a member of the set `{anim-happy, anim-jumping, anim-sleeping}`.

**Validates: Requirements 2.1**

### Property 2: Animation lock prevents re-entry

For any click that occurs while the cat element already has an animation class applied, the click handler must not change the animation class or the click counter.

**Validates: Requirements 2.2**

### Property 3: Animation cleanup

For any of the three animation states, once the `animationend` event fires, the cat element must have zero animation classes and the lock must be released.

**Validates: Requirements 2.6**

### Property 4: Click counter monotone increment

For any sequence of N clicks (each completing before the next), the click counter value must equal N. That is, for any starting value V, one successful click always produces V + 1.

**Validates: Requirements 3.2, 3.3**
