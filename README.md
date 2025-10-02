# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

Aria Nia's Drawing Canvas is a child-friendly HTML5 drawing application. Users enter their name, draw on a canvas, and receive personalized stickers as rewards. The app includes both image-based stickers (when available) and emoji fallbacks.

## Project Structure

This is a vanilla JavaScript/HTML/CSS web application with no build process or dependencies:

```
aria-nias-drawing-canvas/
├── index.html          # Main HTML structure and UI
├── app.js              # Core JavaScript logic
├── styles.css          # All styling and responsive design
├── ADD_IMAGES.md       # Instructions for adding Masha/Bear images
└── images/            # Image assets directory
    ├── masha1.png     # Placeholder (empty) - needs real images
    ├── masha2.png     # Placeholder (empty) - needs real images
    ├── bear1.png      # Placeholder (empty) - needs real images
    └── bear2.png      # Placeholder (empty) - needs real images
```

## Common Commands

### Running the Application
```bash
# Open in default browser (macOS)
open index.html

# Or serve with Python (recommended for testing)
python3 -m http.server 8000
# Then visit http://localhost:8000

# Alternative with Node.js
npx serve .
```

### Development Tasks
```bash
# No build process required - direct file editing
# Just refresh browser to see changes

# Check if images exist and are not empty
ls -la images/*.png
file images/*.png

# Validate HTML (requires html5validator)
html5validator index.html

# Check for accessibility issues (requires pa11y)
pa11y index.html
```

## Architecture

### Application Flow
1. **Name Entry Phase**: User inputs name → validates → enables drawing
2. **Drawing Phase**: Canvas interaction → color selection → drawing tools
3. **Completion Phase**: Image loading → sticker display → navigation back

### Key Components

**Canvas System (`app.js:188-252`)**:
- HiDPI canvas setup for crisp drawing on high-resolution displays
- Mouse and touch event handling for cross-platform compatibility
- Real-time drawing with customizable stroke properties

**Image Loading Strategy (`app.js:145-186`)**:
- Primary: Attempts to load actual Masha/Bear images from `/images/`
- Fallback: Uses emoji-based stickers with gradient backgrounds
- Graceful degradation ensures app always works regardless of image availability

**State Management**:
- Simple boolean flags for drawing state (`drawing`, `currentColor`)
- DOM manipulation for section visibility (name → drawing → sticker)
- Event-driven architecture without frameworks

### Responsive Design
- Mobile-first CSS with breakpoints at 768px and 480px
- Touch-friendly canvas interactions
- Flexible color palette layout

## Image System

The app expects four specific image files in `/images/`:
- `masha1.png`, `masha2.png` - Masha character images
- `bear1.png`, `bear2.png` - Bear character images

**Current Status**: Placeholder files exist (0 bytes) - real images needed

**Image Loading Logic**:
1. Randomly selects image from `mashaBearImages` array
2. Creates test `Image` object to check if file loads
3. On success: Shows image with overlay text
4. On failure: Falls back to emoji sticker from `mashaBearStickers` array

## Customization Points

**Colors (`app.js:21-35`)**: Modify `mashaBearImages` array to change available image files

**Sticker Messages (`app.js:83-94`)**: Update `stickerMessages` array for different completion messages

**Emoji Fallbacks (`app.js:29-80`)**: Modify `mashaBearStickers` array to change fallback designs

**Canvas Settings (`app.js:118-129`)**: Adjust stroke width, line cap, and drawing properties

**Color Palette**: Modify HTML color buttons in `index.html:25-34`

## Browser Compatibility

- Modern browsers with HTML5 Canvas support
- Touch device support (tablets, phones)
- No external dependencies or build process required
- Uses ES6 features (const/let, arrow functions, template literals)

## Development Notes

- This is a frontend-only application with no backend requirements
- No package manager or build tools needed
- All assets served statically
- Image loading uses progressive enhancement pattern
- Canvas drawing optimized for both mouse and touch input
