GeoNoise project page (3DV 2027)
================================

Contents
  1_base.html        Design 1 - Base
  2_editorial.html   Design 2 - Editorial
  3_midnight.html    Design 3 - Midnight
  4_showcase.html    Design 4 - Showcase
  5_pastel.html      Design 5 - Pastel (soft gradient, glass cards)
  static/images/                   Paper figures
  static/videos/                   Comparison videos (Ours vs. baselines)

How to view
  Option 1: double-click any of the 4 HTML files to open it in a browser.

  Option 2 (recommended, behaves like a real website):
      cd GeoNoise_website
      python3 -m http.server 8000
  then open http://localhost:8000/1_base.html (or any other design file) in a browser (Ctrl+C to stop).

Notes
  - Keep the folder structure as is; pages use relative paths to static/.
  - Fonts load from Google Fonts, so an internet connection is needed for the exact look.
  - To publish on GitHub Pages, rename the chosen design to index.html, push this folder
    and enable Pages under Settings -> Pages.
