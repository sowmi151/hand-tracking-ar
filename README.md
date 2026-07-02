# 🧠 Neural Field — Hand-Tracked 3D Particle Space

A cinematic, cyberpunk 3D particle system controlled entirely by hand gestures — no mouse, no keyboard. Built with **Three.js** for the visuals and **MediaPipe Hands** for real-time webcam-based hand tracking.

🔗 **Live demo:** https://sowmi151.github.io/hand-tracking-ar/



![status](https://img.shields.io/badge/status-live-brightgreen)



## ✨ Features

- **6,500 glowing particles** morphing between four formations: Sphere, Spiral, Torus, and Heart
- **Real-time hand tracking** via webcam — no external sensors needed
- **Gesture controls:**
  - 🤏 **Pinch** (thumb + index) → zoom camera in/out
  - 🖐️ **Open hand** → repel the particle field
  - ✊ **Fist** → cycle to the next formation
- Physics-based particle motion: spring return, friction, velocity-based glow highlighting
- Cinematic camera drift, fog, and additive-blended neon glow (cyan / purple / pink)
- Fully responsive, glassmorphic UI overlay with live hand-detection status

## 🚀 Running it yourself

Camera access requires **HTTPS or localhost** — opening the file directly (`file://`) will not work.

**Option 1 — Just use the live link above.**

**Option 2 — Run locally:**
```bash
git clone https://github.com/sowmi151/hand-tracking-ar.git
cd hand-tracking-ar
python3 -m http.server 8000
