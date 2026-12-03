# Learnify — Online Learning Platform (Lab 5 Capstone)

A responsive static website built with semantic HTML5 and CSS3 for an online learning platform.

## Sections Implemented

- **Header & Navigation**: Sticky top bar with brand mark, primary navigation links, Login/Sign Up actions, and a "Skip to main content" link.
- **Hero Banner**: Headline, tagline, course search bar, and fade/slide entrance animation.
- **Popular Categories**: 6-card category grid.
- **Featured Courses**: Course cards with visual filter controls (level, price, certificate).
- **Testimonials**: Learner feedback cards with portraits.
- **Pricing**: 3-tier pricing comparison (`Starter`, `Pro Learner`, `Team`).
- **Contact Form**: Accessible inquiry form with associated `<label>` elements and validation attributes.
- **Footer**: Navigation links, SVG social icons, and copyright.

## Layout Techniques & Breakpoints

- **Layout**: Flexbox for header, nav, hero search, course filter bar, and footer; CSS Grid for categories, courses, testimonials, and pricing cards; `:root` CSS variables and `rem` / `%` / `clamp()` relative units.
- **Breakpoints**:
  - **Desktop (`>= 1024px`)**: 6-column categories, 3-column courses/testimonials/pricing.
  - **Tablet (`<= 768px`)**: Stacked header, single-column grids, centered footer.
  - **Mobile (`<= 480px`)**: Compact hero padding and form spacing.

## How to Open

1. Clone or download the repository and open `index.html` in any web browser.
2. **Live Site (GitHub Pages):** https://surfingtheinanimatesenses.github.io/Web-Dev--Capstone-project/
