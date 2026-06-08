# VisionX — Gesture Flute

A gesture-powered Indian classical music instrument that uses hand gestures to play swaras (musical notes). No physical instrument required!

## 🚀 Getting Started

**⚠️ IMPORTANT:** This application **must** be served via HTTP to work properly. Opening `index.html` directly in your browser (`file://` protocol) will cause CDN scripts to fail.

### Quick Start (Choose One Method)

#### Option 1: Python (Easiest)
```bash
# Navigate to the project folder
cd "C:\Users\ADMIN\Documents\Web Interactive Flute"

# Start a local server
python -m http.server 8000
```

Then open: **http://localhost:8000**

#### Option 2: Node.js
```bash
# Install http-server globally (one-time)
npm install -g http-server

# Navigate to the project folder
cd "C:\Users\ADMIN\Documents\Web Interactive Flute"

# Start server
http-server
```

Then open: **http://localhost:8080**

#### Option 3: VS Code Live Server
1. Install the "Live Server" extension in VS Code
2. Right-click `index.html`
3. Select "Open with Live Server"

## ✨ Features

- **Gesture Recognition**: Uses MediaPipe for real-time hand gesture detection
- **Indian Classical Music**: Play 7 swaras (Sa, Re, Ga, Ma, Pa, Dha, Ni)
- **Multiple Flutes**: Choose from C#, C, D, E, F scales
- **Interactive Animations**: 
  - DotField background on hero section
  - LightRays motion background on instrument selection
  - Smooth scrolling and parallax effects
- **Brutalist Design**: Bold typography, high-contrast colors, geometric shapes

## 🎮 How to Play

1. Scroll horizontally to the instrument selection page
2. Click on the **C# FLUTE** card (center card)
3. Allow camera access when prompted
4. Click **START** button
5. Raise your hand in front of the camera
6. Make different hand gestures (Thumb Up, Victory, etc.) to play different notes
7. Each swara (note) highlights in the bottom strip when played

## 🛠 Tech Stack

- **Vanilla JavaScript**: No frameworks, pure web standards
- **MediaPipe Tasks Vision**: Hand gesture recognition
- **Three.js**: 3D background animations
- **OGL**: WebGL light ray effects
- **GSAP**: Text animations and transitions
- **Web Audio API**: Real-time audio synthesis

## 📝 Notes

- Requires modern browser with WebGL support
- Camera access required for gesture detection
- Best experience on desktop/laptop with webcam
- Gesture model (~10MB) loads on first visit

## 🎨 Design System

- **Primary**: Black (#000000)
- **Secondary**: Cream (#F0EBE0)
- **Accent**: Cyan (#00FFE0)
- **Fonts**: Bebas Neue, Space Grotesk, Playwrite AU VIC

---

Made with ❤️ for music and technology
