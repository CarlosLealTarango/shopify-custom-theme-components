# Custom Shopify Theme Sections & Liquid Architecture

A collection of production-ready, modular Shopify Liquid sections built using vanilla JavaScript, modern CSS (Grid/Flexbox), and native Shopify AJAX Cart APIs.

## 🛠️ Tech Stack & Key Concepts
- **Theme Architecture:** Shopify CLI (v4), Liquid template engine, JSON schema configuration
- **Frontend Interactivity:** Vanilla JavaScript (ES6+), zero external runtime dependencies
- **Store APIs:** Shopify AJAX Cart API (`/cart.js`, `/cart/add.js`)
- **Custom Structured Data:** Shopify Admin Metafield integration (`custom.material_specs`)

## 🧩 Developed Custom Sections
1. **Dynamic Free Shipping Bar** (`announcement-bar.liquid`)
   - Real-time cart calculation and dynamic progress indicator.
2. **Dynamic FAQ Accordion** (`custom-faq.liquid`)
   - Modular block schema supporting dynamic question/answer inputs via the theme editor.
3. **Featured Product Grid** (`custom-featured-grid.liquid`)
   - Collection looping, sale badge conditional rendering, and instant AJAX add-to-cart.
4. **Interactive Product Swatches** (`custom-product-swatches.liquid`)
   - Client-side variant switching, dynamic price synchronization, and custom metafield badge rendering.

## 🚀 Live Demo
- **Store URL:** `https://carlos-dev-lab.myshopify.com`
- **Storefront Password:** `portfolioPass`