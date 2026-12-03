# DreamHome - Real Estate Listing Platform

**Web Dev I - Lab Assignment 5 (Capstone): Responsive Website Project**
Theme: **Real Estate Listing Platform**. Built with HTML5 and CSS3 only (no JavaScript).

## Description of sections
- **Header and navigation:** brand logo, internal navigation links, skip-to-main-content link, sticky header
- **Hero:** banner with title, tagline, call-to-action button and a property search form (location, price, bedrooms, type)
- **Latest Properties:** CSS Grid of 6 property cards (image, tag, location, specs, price, button) with a filter sidebar (visual only)
- **Property Gallery:** image gallery in a grid with hover zoom
- **Featured Agents:** 3 agent info cards
- **Why Choose Us:** 4 feature cards
- **Stats band:** properties sold, happy clients, years of experience, agents
- **Latest Blog Posts:** 3 article cards
- **Contact an Agent:** form with labels, placeholders and required fields
- **Footer:** contact links, SVG social icons and copyright

## Breakpoints and layout techniques
| Screen | Breakpoint | Layout |
| --- | --- | --- |
| Large desktop | 1400px and above | larger root font size |
| Desktop | above 1024px | 3-column grids, 4-column "Why Us", sidebar + grid |
| Tablet | up to 1024px | 2-column grids |
| Small tablet | up to 768px | single column, stacked header, stacked search bar |
| Mobile | up to 480px | smaller type, single column gallery |

- **Flexbox:** header, search bar, stats, footer, contact form
- **CSS Grid:** property, agent, feature, blog and gallery layouts, and the sidebar layout
- CSS variables in `:root` for colors, fonts and spacing; relative units (rem, %)
- Hover effects, `transition: all 0.25s ease`, and a keyframe hero slide-up animation
- Semantic HTML (`header`, `nav`, `main`, `section`, `article`, `aside`, `footer`), alt text on all images, `aria-label`s and form labels
- Photos are compressed JPEGs with `object-fit: cover` and `loading="lazy"` for faster loading

## How to open
1. Download or clone this repository.
2. Open `index.html` in any browser (no build step needed).

## Files
```
index.html
style.css
images/
README.md
```

Author: Yash - https://github.com/yashsaini4407-pixel
