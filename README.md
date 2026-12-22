# Red Muse Nail Studio

A responsive, static nail studio website with a services page, image gallery, artist profile, and a booking information page. Online appointments are not yet available.

## Local preview

Requires Node.js. No dependency installation or build step is needed.

```sh
node preview.cjs
```

Open http://127.0.0.1:4173. Press Ctrl+C to stop the server.

## Structure

- `index.html`: home, services, and accessible image gallery
- `about.html`: artist profile
- `booking.html`: booking information and availability notice
- `style.css`: shared styling and responsive layouts
- `script.js`: navigation and gallery interactions
- `img/`: website images

## Configuration to confirm

Online booking is intentionally unavailable. `booking.html` displays an availability notice rather than a calendar or external booking link. Do not add a booking integration until the studio owner confirms the correct calendar and accepts the booking flow.

The Instagram profile URL has not been configured. The home page currently displays a placeholder label.

Google Fonts require an internet connection. The website respects reduced-motion preferences and provides keyboard navigation for the gallery.

## Asset retention — Clean Slate (2026-12-08)

The Batch 02 WebP images are the active optimized variants. All original PNG/JPEG images and alternate versions are intentionally retained for future editing and rollback, including currently unreferenced media. Do not delete or convert unused originals without a separate owner-approved inventory. Studio booking and Instagram destinations require owner confirmation; this batch does not change them.
