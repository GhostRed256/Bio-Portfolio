## 2025-01-20 - Adding Accessibility to Framer Motion Elements
**Learning:** Custom interactive components like Framer Motion's `motion.button` and complex custom toggle buttons often lack standard HTML accessibility defaults, resulting in elements that are hidden from screen readers and difficult to navigate via keyboard.
**Action:** When building or updating interactive components with Framer Motion, explicitly add properties such as `aria-label`, state indicators like `aria-expanded` or `aria-current`, and clear `focus-visible` styles to ensure full accessibility and keyboard navigability.
