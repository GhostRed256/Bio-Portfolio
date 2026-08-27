## 2024-05-18 - Missing ARIA Labels on Interactive Motion Components
**Learning:** Animated, custom interactive components (like Framer Motion buttons or dials) often lack default accessibility attributes because they replace standard HTML elements or rely heavily on icons for styling.
**Action:** Always verify that custom interactive components (e.g., `motion.button`) have explicit `aria-label`s, appropriate `aria-expanded`/`aria-pressed` states, and `focus-visible` styles, especially when using icon-only designs.
