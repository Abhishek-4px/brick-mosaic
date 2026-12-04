# Photo to brick mosaic

A single HTML page that turns a photo into a 48×48 stud mosaic, split across four 24×24 baseplates, with a parts list (CSV) and printable step-by-step instructions (PDF). Everything runs in the browser, there is no build step and no server. jsPDF 2.5.1 is bundled next to the page so it also works offline.

I built it to see how far plain colour maths gets you on a small-palette image problem before reaching for a model.

## Use

Open `index.html` in a browser (or `python3 -m http.server` in this folder), upload a JPG or PNG, drag to crop the square, adjust, then download the CSV and the PDF.

## How it works

- Each stud is the average of an 8×8 pixel block of the cropped image.
- Optional auto-enhance stretches the 2nd to 98th percentile of brightness to the full range, which rescues dull or misty photos. Brightness, contrast and saturation sliders sit on top.
- Each stud is matched to the nearest of 54 palette colours using CIEDE2000, not RGB distance. The implementation is checked at load against a published test pair (Sharma et al. 2005).
- Floyd-Steinberg dithering with serpentine rows, strength adjustable (default 40%), so gradients come out as a mix of neighbouring colours instead of hard bands.
- The PDF has a parts list per colour and one page per baseplate.

## Limits

- The palette is the `PALETTE` array at the top of the script. It is a generic 54-colour set I put together, not an official or availability-checked list; swap in your own.
- I checked it by eye on a handful of photos. There is no automated score for how good a mosaic looks.
- Only the 48×48 / four-plate layout is built in.
