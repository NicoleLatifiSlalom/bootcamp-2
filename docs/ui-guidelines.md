# UI Guidelines

- Use Material components for consistency, accessibility, and responsive behavior.

- Use the following color palette:
  - Primary 900: #24222D
    - Dark, neutral, excellent for text, headers, and high-contrast UI.
  - Primary 500: #7B3947
    - Deep, rich hue for main interactive elements (buttons, highlights).
  - Secondary 500: #EB615F
    - Soft, muted mauve; great for secondary buttons, subtle backgrounds, or borders.
  - Accent 500: #A59A7E
    - Warm, energetic pop color for CTAs, links, alerts, and UI highlights.
  - Neutral 300: #9C7379
    - Gentle earthy tone—ideal for cards, sidebars, subtle dividers, or muted areas.

- Accessibility notes:
  - Ensure sufficient contrast for text over backgrounds (use Primary 900 for text where possible).
  - Use Material theming tokens so colors can be adjusted globally.

- Component guidance:
  - Buttons: primary actions use Primary 500 or Accent 500; secondary actions use Secondary 500 or Neutral 300 backgrounds.
  - App bar / headers: use Primary 900 for high contrast.
  - Cards and surfaces: use Neutral 300 for subtle background areas; keep text on cards dark (Primary 900).
  - Alerts/CTAs: use Accent 500 for attention-grabbing elements, reserve sparingly.

- Implementation:
  - Define these colors in the Material theme provider and use theme tokens throughout the app.
  - Prefer semantic CSS variables (e.g., `--color-primary-500`) mapped to the theme.
