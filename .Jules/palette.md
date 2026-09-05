## 2024-05-18 - Framer Motion Interactivity Defaults
**Learning:** Custom interactive components from libraries like Framer Motion (`motion.button`, `motion.div` acting as buttons) frequently lack standard HTML accessibility defaults (like baseline focus indicators or semantic roles).
**Action:** Always explicitly add keyboard focus styles (`focus-visible:ring-2`) and semantic attributes (`aria-label`, `aria-expanded`, `aria-pressed`) when using custom motion components for user interaction to ensure parity with native HTML elements.
