# AetherPop — Real-Time Hand Gesture Bubble Game

An interactive, browser-based bubble popping game powered by **real-time computer vision and hand gesture tracking**. Raise either your left or right hand in front of your webcam and pop glossy, iridescent floating bubbles using your index fingertip.

---

## Features & Functions

### 1. Glossy Bubble Simulation
- **Continuous Endless Flow:** Bubbles continuously spawn from the bottom of the screen and float gently upward at varied speeds.
- **Realistic Visuals:** Rendered with translucent radial depth gradients, iridescent rim spectrums, curved specular highlights, and subtle wobble physics.
- **Organic Movement:** Each bubble has a randomized size, color, and sinusoidal horizontal sway.
- **Auto-Cleanup:** Bubbles that reach the top of the screen without being popped are automatically removed and replaced.

### 2. Real-Time Dual-Hand Tracking
- **Left & Right Hand Support:** Tracks up to **2 hands simultaneously** with accurate `LEFT` and `RIGHT` labels aligned to the mirrored webcam view.
- **Precision Index Fingertip Collision:** Tracks MediaPipe landmark `#8` (index fingertip) with light adaptive smoothing. Bubbles pop **only** when your fingertip physically overlaps the bubble's collision radius.
- **Single-Pop Guard:** Each bubble is locked immediately upon contact so it can never trigger multiple times.
- **Touch / Mouse Fallback Mode:** If a camera is unavailable or declined, you can play using your mouse or touchscreen.

### 3. Popping Visual & Audio Effects
- **Synthesized Pop Audio:** Size-pitched bubble pop sounds generated dynamically in real time (smaller bubbles pop higher, larger bubbles pop deeper).
- **Rich Visual Feedback:** Every pop triggers an expanding iridescent shockwave, colorful splash droplets, sparkling star bursts, and a contact pulse ring at your fingertip.

### 4. Interactive Controls & HUD
- **Live Pop Counter:** Displays your total popped bubbles with a subtle bounce animation.
- **Bubbles: ON / OFF:** Pause or resume the bubble layer independently without stopping hand tracking.
- **Stream Density:** Cycle between **Gentle** (`11` max), **Normal** (`18` max), and **Abundant** (`28` max) bubble flow.
- **Hand Guide Toggle:** Show or hide the subtle index finger landmark line.
- **Sound Toggle:** Mute or unmute synthesized pop sound effects.
- **Reset Counter:** Reset your score to `0` at any time.

---

## Technologies Used

This project is built as a single, self-contained `index.html` file using only the following technologies:

| Technology | Purpose |
| :--- | :--- |
| **HTML5 & Canvas 2D API** | High-framerate (60fps) rendering of glossy bubbles, particles, sparkles, shockwaves, and fingertip indicators |
| **JavaScript (ES6 Modules)** | Core game loop, physics simulation, collision detection, adaptive smoothing, and modular architecture (`HandTrackerModule`, `BubbleGameLayer`, `PopAudioEngine`) |
| **Computer Vision / Hand Tracking (`@mediapipe/tasks-vision`)** | Real-time on-device **MediaPipe HandLandmarker** (`v0.10.14`) for dual-hand landmark detection (GPU delegate with automatic CPU fallback) |
| **WebRTC (`navigator.mediaDevices.getUserMedia`)** | Live mirrored webcam video stream input |
| **Web Audio API** | Procedural, zero-latency bubble pop sound synthesis (no external audio files required) |
| **Tailwind CSS (CDN) & CSS3** | Glassmorphism HUD layout, responsive design, and subtle UI animations |

---

## How to Run

### Option 1: Open via GitHub Pages (Recommended)
Browser webcam access requires `https://` (or `localhost`). Host `index.html` using **GitHub Pages** and open the generated `https://<username>.github.io/<repo-name>/` URL in a modern desktop or mobile browser.

### Option 2: Run Locally
Serve the folder containing `index.html` using any local web server (for example, the VS Code **Live Server** extension or `python -m http.server 8000`), then open `http://localhost:8000`.

---

## Privacy & Security Notice

- **100% Local Processing:** Your webcam video stream is processed entirely inside your browser by MediaPipe WebAssembly/WebGL. No video frames, images, or personal data are uploaded, stored, or sent to any server.
- **No API Keys or Secrets:** This project does **not** use any API keys, tokens, backend servers, databases, or sensitive credentials.

---

## License

Feel free to use, modify, and share this project for learning and personal experiments.
