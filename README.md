# Kcalculus website

Static website for Kcalculus, a minimal calorie tracker for iPhone and iPad, at https://kcalculus.moonlitcode.com.

- `index.html`, `privacy.html` and `contact.html` are the pages; `styles.css` is shared.
- The look follows the app: white background, black and gray text, the system font with tabular figures, hairline
  rules and no colour. Dark mode is a straight inversion, like the app.
- `images/` holds the app icon at 512, 256, 180 and 32 px. `images/app/` holds two iPhone captures from the App Store
  screenshot run (`today`, `typing`, plus `chart` as a spare) as AVIF with PNG fallbacks.
- `images/device/` holds Apple's official iPhone 17 Pro Max Silver bezel (scaled to 686 × 1400), the SVG mask of its
  display opening and the Apple Design Resources licence. Same assets and technique as the moonlitcode site.
- The hero shows the official App Store badge linking to https://apps.apple.com/app/id6843741304, and the
  `apple-itunes-app` meta tag lets Safari on iPhone offer the app in a Smart App Banner.
- No JavaScript, cookies, analytics or web fonts.
- Served by GitHub Pages from `main`; `CNAME` points the custom domain.

## Run locally

Open `index.html`, or serve the folder:

```sh
python3 -m http.server 8000
```

## Regenerating app images

From a raw 1320 × 2868 iPhone capture (the app's `tools/screenshots` output):

```sh
sips -z 1392 640 iphone-1-today.png --out images/app/today.png
ffmpeg -i images/app/today.png -map_metadata -1 -c:v libsvtav1 -crf 32 -pix_fmt yuv420p -frames:v 1 images/app/today.avif
```

Keep the dimensions even so the AVIF matches the PNG.

## Device frames

The bezel and the screenshot are separate layers: the screenshot sits underneath, masked by
`images/device/iphone-screen-mask.svg` (the bezel's measured display opening, in its original 1470 × 3000 space), and
the bezel PNG is drawn on top. Never round or clip the device itself. The frames keep their aspect ratio with
`aspect-ratio: 1470 / 3000`; the preview row uses `align-items: flex-start` so the offset second phone doesn't stretch
the first. Apple product artwork is subject to the
[Apple Design Resources licence](https://developer.apple.com/design/resources/).
