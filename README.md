# ⚡ Neon Aura AR

A real-time, audio-reactive hand-tracking experience built directly on the camera feed — skeleton overlays, neon particle trails, cross-hand lightning arcs, and a generative Matrix-rain background, all driven by your hands and synced to procedural sound.

🔗 **Live demo:** _add your GitHub Pages link here_



![status](https://img.shields.io/badge/status-live-brightgreen)



## ✨ Features

- **Live hand skeleton overlay** — up to 2 hands tracked simultaneously via MediaPipe Hands, drawn directly over the mirrored webcam feed
- **5 visual themes** — Rainbow, Cyberpunk, Lava, Ocean, Galaxy — switchable live from the bottom UI bar
- **Gesture-driven effects:**
  - 🤏 **Pinch** (thumb + index) → triggers a neon shockwave ripple + electronic "zap" sound
  - 🖐️ **Open hand / fist** → live spread percentage tracked and shown in the HUD
  - ✋✋ **Two hands** → connecting gradient lines between matching fingertips, electric lightning arcs when fingertips are close, and a rotating 10-point mandala pattern
- **Procedural audio engine** (Web Audio API) — a continuous ambient hum that rises in pitch and volume as your two index fingers move closer together, plus a synthesized zap on every pinch
- **Particle physics** — fingertip sparks with gravity, velocity, and fade-out life cycles
- **Matrix-style rain background** that speeds up with hand movement velocity
- **Live HUD** — hands detected, FPS, current gesture, and spread %, all in a glassmorphic panel

## 🎮 How to use

1. Open the live link and click **"Enter Experience"** (required to unlock audio + camera on most browsers)
2. Grant camera access
3. Move your hand(s) in front of the camera:
   - Pinch to fire a shockwave
   - Bring two hands together to hear the hum rise and see lightning arcs
   - Pick a theme from the bottom bar at any time

## 🚀 Running it yourself

Camera and audio access require **HTTPS or localhost** — opening the file directly (`file://`) will not work.

**Option 1 — Use the live link above.**

**Option 2 — Run locally:**
```bash
git clone https://github.com/sowmi151/hand-tracking-ar.git
cd hand-tracking-ar
python3 -m http.server 8000
