# Arpi | A Little New Year Surprise

A responsive animated New Year greeting built with plain HTML, CSS and JavaScript. No build tools or framework are required.

## Preview
Open `index.html` in a modern browser, or enable GitHub Pages from **Settings → Pages → Deploy from a branch → main / (root)**.

## Personalise
Edit the `CONFIG` object at the top of `script.js`:
- `recipient`: recipient name (currently Arpi)
- `sender`: signature
- `year`: displayed year
- `promises`: tap-through promise card messages

Edit the scene copy directly in `index.html`.

## Add photos
Place your images in `assets/photos/` with these exact names:
- `memory-01.jpg`
- `memory-02.jpg`
- `memory-03.jpg`

The gallery displays placeholders until you add the photos. Update the image paths in `index.html` if you prefer other filenames.

## Features
- Eight animated story scenes with navigation and progress dots
- Keyboard navigation (left/right, Home, End)
- Promise card that cycles through messages
- Toast and wish interactions with animated sparkles
- Animated starfield and motion on/off toggle
- Responsive layout for desktop and mobile

## Files
- `index.html`: content and page structure
- `styles.css`: design, layout and animations
- `script.js`: personalisation and interactions
- `assets/photos/`: your future photo files
