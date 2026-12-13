# FotoEdit

A layered photo editor that runs entirely in the browser. It is published as a Claude artifact; this repository holds a copy of its source.

## What it does

- Layers: image, paint, text and adjustment layers with blend modes and opacity
- Emoji stickers that can be moved and resized
- Light and color: exposure, contrast, white balance, color mixer, filters, auto enhance
- Areas: limit adjustments to people, background, sky, skin or anything you tap
- Retouching: heal, smooth skin, face reshaping, slim body, fix teeth, liquify
- Cut-outs: remove a background or a color, recolor an object, logo versions for dark and light backgrounds
- Crop, straighten, rotate, flip and trim
- AI upscale (Real-ESRGAN "general" model), when saving or to enlarge a small photo
- Save as PNG, JPEG or WebP at 25% to 400%, a zip of web sizes with a `srcset` snippet, or an animated GIF
- Recent photos kept in the browser (IndexedDB), and suggestions from Claude when opened inside Claude
- English and Brazilian Portuguese, switched from the top bar and remembered per device

Photos stay on the device. Face, person and upscale models run in the page.

## Files

| Path | Purpose |
|---|---|
| `index.html` | The whole app: markup, styles and script in one file |
| `models/tiny_face_detector.json` | Face detection weights |
| `models/face_landmark_68.json` | Face landmark weights |
| `models/person.json` | Person segmentation model |
| `models/upscale.json` | Real-ESRGAN general x4v3 weights, 16-bit |
| `manifest.webmanifest` | Web app manifest, so the site can be added to a phone home screen |
| `icons/` | Home-screen icons and favicon |

Model weights are stored as base64 inside JSON so any static host can serve them.

## Running it

Serve the folder with any static file server and open `index.html`:

```bash
npx serve .
```

The page loads `@vladmandic/face-api` from jsDelivr the first time a face, people or AI upscale feature is used, so those features need a network connection once.

Outside Claude, two things change: **Ask for edits** falls back to built-in suggestions, and saving shows the result on screen or uses a normal browser download.

## Languages

The page is written in English. A dictionary inside `index.html` (`PTD`) maps each English string, or message template with `{0}`-style placeholders, to Brazilian Portuguese. A `MutationObserver` swaps text as it reaches the screen, so editing code does not need to know which language is showing. Help has a full Portuguese copy in the markup. To change a translation, edit its entry in `PTD`; a string with no entry stays in English.

## Notes

- Photos are edited at up to 2000 px on the longest edge (1400 px on phones).
- The browser storage name is still `layerlight`, the app's earlier name, so photos already kept on a device remain available.

## Hosting

The app is static, with no build step. Import the repository into any static host (for example Vercel, with the framework preset set to **Other**) and it deploys as is. Once hosted, open the site on a phone and choose **Add to Home Screen** to install it with the FotoEdit icon.
