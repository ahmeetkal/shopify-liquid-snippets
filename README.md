# Shopify Liquid Snippets

A clean collection of reusable Shopify Liquid snippets for storefronts, focusing on conversion, clarity, and easy theme customization without heavy apps.

## Included Snippets

- `snippets/shipping-estimate.liquid` — Displays an estimated delivery date range based on handling and transit days.
- `snippets/discount-badge.liquid` — Shows the percentage savings between `compare_at_price` and `price`.
- `snippets/cart-upsell-note.liquid` — Displays a custom note or free-shipping progress message inside the cart.

## Usage

1. Copy the snippet file into your theme's `snippets/` folder.
2. Render it inside your template or section:

```liquid
{% render 'shipping-estimate', min_days: 3, max_days: 7 %}
{% render 'discount-badge', product: product %}
