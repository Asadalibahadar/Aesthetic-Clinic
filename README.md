# GENOME

Use Node 24. Run `npm ci`, then `npm run dev`. Run `npm run check` and `npm run build` before deploying the static dist directory. To repeat the layout checks, serve dist at http://127.0.0.1:4387 and run `node tests/browser.mjs` with Chrome installed. The checks open no external messaging service.

## Publication checklist

- Set PUBLIC_SITE to the final HTTPS origin, PUBLIC_ADDRESS to the confirmed address, PUBLIC_EMAIL to the verified email and PUBLIC_WHATSAPP to an international number with country code, digits only. Rebuild and check canonical links and sitemap. The example domain adds noindex. Until configured, WhatsApp opens the recipient picker. It sends nothing automatically.
- Confirm the service list and have clinical copy reviewed before launch. Edit src/content.ts. Add verified profiles, stories and cases only with publication rights. The three photographs in src/assets/clinical appear on Home, Hair Restoration and Before & After. Confirm patient consent for all three placements before deployment. They show graft placement, not healed results.
- The editorial stock photographs in src/assets came from images.unsplash.com/photo- followed by the filename without .webp. Keep the [Unsplash license](https://unsplash.com/license) and personality rights in mind. Confirm commercial permissions or replace with clinic-approved photography before public advertising.

The site uses WebP photos in `src/assets` and the logo in `public/genome.webp`. Original images and design tools stay local. The optional conversion script requires the local `GENOME Images` folder and is separate from the site build.
