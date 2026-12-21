# Image assets

This directory is the source location for images used by the Marco Developer website.

## Structure

- `brand/` — logos, marks and brand graphics.
- `profile/` — profile and portrait photography.
- `services/` — service, process and technical-support visuals.
- `demos/` — screenshots and imagery used by solution demos.

## Guidelines

- Prefer WebP or AVIF for photographic images; use SVG for simple vector graphics and PNG when transparency is required.
- Use descriptive, lowercase, hyphen-separated filenames (for example: `woocommerce-checkout-audit.webp`).
- Keep original/high-resolution source files outside the deployed site when they are not needed by visitors.
- Reference images from the site with root-relative paths, for example `/assets/images/demos/example.webp`.
- Add meaningful alternative text in the HTML when an image conveys information; use empty alt text for purely decorative images.

Do not move or replace the existing WordPress-exported logo until all pages have been migrated and verified.
