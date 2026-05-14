# TechPulse — Responsive Web Layout

This is my second project from my frontend development internship at DecodeLabs. The goal was simple but important: build a webpage that actually looks good on every screen — phone, tablet, and desktop — without cheating by using a CSS framework like Bootstrap.

Everything here is written from scratch using pure HTML and CSS.

---

## What I Built

A tech blog called **TechPulse**. It has a navigation bar, a hero section, an article card grid, a sidebar, a topics section, a newsletter signup, and a footer. Nothing too fancy content-wise, but the whole point was making the layout fluid and responsive.

---

## What I Learned

Before this project I kind of knew what "responsive design" meant but I didn't really *get* it. After building this, I understand why mobile-first is the right approach. You start with the smallest screen and work your way up — it's much easier than trying to squish a desktop layout down to mobile.

The things that actually clicked for me:

- **CSS Grid for the big picture** — I used it for the overall page layout (sidebar + content area + footer columns). The `repeat(auto-fit, minmax())` trick is genuinely magic for card grids.
- **Flexbox for the small stuff** — every card internally uses flexbox so the image, text, and button stack properly.
- **clamp() for typography** — font sizes that scale smoothly between screen sizes without writing a media query for every heading. Wish I knew this earlier.
- **The Popover API** — the hamburger menu on mobile uses the HTML popover attribute. No JavaScript needed for the open/close. That felt cool to figure out.
- **44px touch targets** — every button and link is at least 44×44px. Before this project I never thought about the fact that a finger is not a mouse cursor.

---

## Features

- Fully responsive across mobile, tablet, and desktop
- Hamburger navigation menu on mobile (HTML Popover API — no JS)
- CSS Grid macro layout with Flexbox micro components
- Fluid typography using `clamp()`
- Fluid spacing using `rem` and `%` units
- Three breakpoints: 480px, 768px, 1024px
- A small breakpoint indicator in the corner (so you can see which layout is active while resizing)
- Accessible — ARIA labels, zoom-friendly, WCAG-compliant touch targets
- Scroll-to-top button
- Zero external CSS frameworks

---

## How to Run It

No build tools, no npm, no setup. Just:

1. Download or clone the repo
2. Open `index.html` in your browser

That's it. Or open it in VS Code and use the Live Server extension for auto-reload on save.

To test responsive views, press **F12** in Chrome → click the 📱 device icon → resize or pick a device.

---

## File Structure

```
Project-2/
└── index.html      (everything — HTML, CSS, and a tiny bit of JS in one file)
└── README.md
```

I kept it as a single file on purpose. The project requirement was about CSS layout techniques, not about file architecture or build systems. Keeping it simple made it easier to focus on what actually mattered here.

---

## Breakpoints Used

| Breakpoint | Target |
|---|---|
| Default (0px+) | Mobile — single column, stacked layout |
| 480px+ | Two-column card grid |
| 768px+ | Sidebar appears, desktop nav visible |
| 1024px+ | Wider sidebar, three-column card grid |

---

## Honest Reflection

The hardest part was the sidebar layout. Getting the sidebar and content to sit side by side on tablet/desktop but stack vertically on mobile took a few tries with `grid-template-areas`. Once I understood that, the rest came together.

I also spent way too long on the hamburger menu before I found out about the Popover API. I was halfway through writing JavaScript for it when the project material mentioned you could do it in pure HTML. Lesson learned — read the docs first.

---

## Built As Part Of

**DecodeLabs Frontend Development Internship — Batch 2026**
Project 2: Responsive Web Layout

---

*If you're reviewing this — thanks for taking the time. Happy to walk through any part of the code.*
