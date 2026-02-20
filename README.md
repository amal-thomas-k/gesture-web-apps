# Gesture Web Apps (Three.js + CV)

A small collection of browser-based computer-vision demos built with plain HTML/CSS/JavaScript and CDN scripts only.

## Apps Included

1. **3D Gesture Particle Studio** (`index.html`)
- Real-time 3D particle system powered by **Three.js**
- Webcam hand tracking using **MediaPipe Hands**
- Gesture-reactive particle scaling and expansion/contraction
- Shape templates: hearts, flowers, saturn, buddha silhouette, fireworks
- Live color picker and smooth template morphing
- Corner webcam preview with hand landmarks and connection lines

2. **CV Virtual Calculator** (`cv-calculator.html`)
- On-screen calculator with modern UI
- Webcam hand tracking using **MediaPipe Hands**
- Pinch gesture (thumb + index) to press keys virtually
- Live hand skeleton overlay and tracking status
- Mouse/touch and keyboard fallback support

## Tech Stack

- Vanilla HTML, CSS, JavaScript
- [Three.js](https://threejs.org/)
- [MediaPipe Hands](https://developers.google.com/mediapipe)

No build step, bundler, or framework required.

## Run Locally

1. Clone/download this repository.
2. Open either file directly in a modern browser:
   - `index.html`
   - `cv-calculator.html`
3. Allow webcam access when prompted.

## Controls

### Particle Studio (`index.html`)
- Use hand open/close gestures to control particle tension
- Click template buttons to switch particle forms
- Use color picker to change particle color
- Move mouse to slightly orbit camera viewpoint

### CV Calculator (`cv-calculator.html`)
- Move index fingertip to hover over keys
- Pinch thumb + index finger to press hovered key
- Standard click/tap works on all buttons
- Keyboard input supports digits/operators, `Enter`, `Backspace`, `Delete`

## Browser Notes

- Best experience on recent versions of Chrome/Edge.
- Requires camera permission for CV features.
- If camera access is blocked, hand-tracking interactions are disabled but manual interactions still work.

## License

This project is provided for educational and demo use.
