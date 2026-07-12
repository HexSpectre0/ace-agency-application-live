# ACE Agency Technical Application — Live Demo

Static public version of a WordPress technical application created specifically in response to an ACE Agency job offer.

## Live demo

https://ace-agency-application-live.vercel.app

## Purpose

This repository contains the static version of the application website deployed on Vercel.

The project was created to demonstrate practical skills relevant to the position:

- responsive website integration;
- custom WordPress theme development;
- PHP and native WordPress APIs;
- custom post types and taxonomies;
- hooks, filters and shortcodes;
- REST API implementation;
- Git, Docker and maintainable delivery;
- accessibility, performance and technical SEO.

## Source repository

The complete WordPress/PHP project, including Docker configuration and editable theme source code, is available here:

https://github.com/HexSpectre0/wordpress-agency-showcase

## Project structure

```text
ace-agency-application-live/
├── index.html
├── projects/
│   ├── local-business-redesign/
│   ├── restaurant-showcase/
│   └── woocommerce-product-landing-page/
├── wp-content/
│   ├── themes/hexagency/
│   └── uploads/
└── wp-includes/
```

## Deployment

The site is exported from the local WordPress installation as static HTML, CSS and JavaScript files, then deployed automatically on Vercel from this repository.

```text
WordPress + MySQL + Docker
            ↓
      Simply Static
            ↓
 Static HTML/CSS/JavaScript
            ↓
       GitHub + Vercel
```

## Important distinction

This repository is the public static demonstration intended for quick review.

It does not contain the active PHP runtime, WordPress administration interface or MySQL database. Those elements are documented and versioned in the main WordPress repository.

## Featured demonstrations

- Local Business Redesign
- WooCommerce Product Landing Page
- Restaurant Showcase

Each project has its own static detail page and is also managed through a custom post type in the original WordPress version.

## AI-assisted development

AI was used as a research and implementation accelerator. Architecture, code comprehension, testing, debugging and final technical decisions remained under human ownership.

## Author

[HexSpectre0](https://github.com/HexSpectre0)
