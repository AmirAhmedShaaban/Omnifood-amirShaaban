# Omnifood — Never Cook Again!

A responsive, multi-section landing page for **Omnifood**, an AI-powered food subscription service that delivers healthy, personalized meals to your door 365 days a year.

![Omnifood Hero](img/hero.webp)

---

## About

Omnifood uses an AI-centric approach to create custom weekly meal plans tailored to your personal tastes and nutritional needs. Users can choose from 5,000+ recipes across multiple diets, and partnered restaurants cook and deliver the meals — all bundled in a convenient monthly subscription.

This website is the product landing page, showcasing features, meal options, pricing, testimonials, and a sign-up call-to-action.

---

## Sections

| Section          | Description                                                                         |
| ---------------- | ----------------------------------------------------------------------------------- |
| **Hero**         | Headline, description, and CTA buttons with delivered-meals counter                 |
| **Featured In**  | Logos of press outlets (TechCrunch, Business Insider, NYT, Forbes, USA Today)       |
| **How It Works** | 3-step explanation with app screenshots                                             |
| **Meals**        | Sample meals (Japanese Gyozas, Avocado Salad) with diet tags, calories, and ratings |
| **Diets**        | 9 supported diet types (Vegetarian, Vegan, Keto, Paleo, etc.)                       |
| **Testimonials** | Customer quotes with photos                                                         |
| **Gallery**      | Photo gallery of meals and lifestyle images                                         |
| **Pricing**      | Starter ($399/mo) and Complete ($649/mo) plans with feature comparison              |
| **CTA**          | Sign-up form with free first meal offer                                             |
| **Footer**       | Navigation links, contact info, and social profiles                                 |

---

## Tech Stack

- **HTML5** — semantic markup with `<picture>` for responsive images
- **CSS3** — custom properties, Flexbox, CSS Grid, media queries
- **JavaScript** — vanilla JS for sticky nav, smooth scrolling, mobile menu, and year update
- **Ionicons** — icon library via CDN
- **Google Fonts** — Rubik (400, 500, 600, 700)
- **Web Manifest** — PWA-ready `manifest.webmanifest`

---

## Project Structure

```
OmnifoodProject/
├── index.html              # Main landing page
├── manifest.webmanifest    # PWA manifest
├── content.md              # Content/copy reference
├── css/
│   ├── general.css         # Base resets, typography, utilities
│   ├── style.css           # Component and section styles
│   └── queries.css         # Responsive breakpoints
├── js/
│   └── script.js           # Navigation, scroll, sticky nav, flexbox gap fix
└── img/
    ├── hero.webp / hero-min.png / hero.png   # Hero images (WebP + PNG fallback)
    ├── omnifood-logo.png                     # Brand logo
    ├── favicon.png / favicon-192.png / favicon-512.png   # Favicons
    ├── apple-touch-icon.png                  # Apple touch icon
    ├── eating.jpg                            # Gallery image
    ├── app/                                  # App screenshot images
    ├── customers/                            # Customer avatars
    ├── gallery/                              # Meal & lifestyle gallery
    ├── logos/                                # Press outlet logos
    └── meals/                                # Meal card images
```

---

## Getting Started

1. **Clone or download** this repository
2. **Open `index.html`** in any browser — no build step or server required

> The site uses CDN links for Ionicons, Google Fonts, and the smooth-scroll polyfill, so an internet connection is needed for full functionality.

---

## Responsive Design

The layout adapts across multiple breakpoints defined in `css/queries.css`:

- **≥ 1200px** — Desktop (full grid layouts)
- **≥ 900px** — Tablet landscape (reduced columns)
- **≥ 600px** — Tablet portrait (stacked sections)
- **< 600px** — Mobile (single-column, hamburger menu)

Features a sticky navigation that appears on scroll, a mobile hamburger menu, and smooth anchor scrolling.

---

## License

This project is licensed under **CC BY-NC-ND 4.0** (Attribution-NonCommercial-NoDerivatives) with additional terms. See [LICENSE](LICENSE) for the full text.
