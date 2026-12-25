# Pricing Table

A responsive pricing page that presents three subscription plans in a clean, easy-to-compare layout. The Pro plan is highlighted as the popular option.

![Pricing table preview](images/live-preview.png)

## Features

- Three plans with monthly pricing in Indian rupees
- Plan descriptions and feature lists
- Highlighted Pro plan with a Popular badge
- Responsive layout for desktop, tablet, and mobile screens
- Accessible semantic structure, plan labels, and keyboard focus styles
- Theme colors managed with CSS custom properties
- No JavaScript, frameworks, or package dependencies

## Plans

| Plan | Price | Audience | Included |
| --- | ---: | --- | --- |
| Basic | ₹199 / month | Beginners | 1 project, basic support, 5 GB storage, basic features |
| Pro | ₹499 / month | Professionals | 10 projects, priority support, 50 GB storage, advanced features |
| Premium | ₹999 / month | Businesses | Unlimited projects, 24/7 support, 200 GB storage, all premium features |

## Project files

```text
Day-04-Pricing-Table/
├── images/
│   ├── fav-icon.png
│   └── live-preview.png
├── index.html
├── style.css
└── README.md
```

- `index.html` contains the page structure and plan details.
- `style.css` contains the theme, card styles, and responsive breakpoints.
- `images/fav-icon.png` is the browser tab icon.
- `images/live-preview.png` is the page preview image used above.

## Run locally

This is a static website, so no build or install step is needed.

1. Open `index.html` directly in a browser, or open the project folder in VS Code.
2. To use a local server, start the VS Code Live Server extension from `index.html`.

## Customize the theme

Edit the variables at the top of `style.css`:

```css
:root {
    --primary: #2563EB;
    --dark: #111827;
    --background: #F8FAFC;
    --accent: #7C3AED;
    --text: #334155;
    --border: #E2E8F0;
}
```

Update the plan names, prices, descriptions, or features in `index.html`. The **Get Started** links are placeholders (`href="#"`); connect them to a signup or checkout flow before using the page for real subscriptions.

---

**Developer:** Abhishek Singh
