# 🏠 RoomCraft AI — Intelligent Room Designer

**Built by Amaan**

> An interactive 3D room designer powered by **Google Gemini AI** — design your dream space in real time, right in the browser.

---

## ✨ Live Demo

Open `home-decor-ai.html` in any browser — no installation needed.

---

## 🚀 Features

### 🏠 Interactive 3D Room
- Real-time 3D room rendered using **Three.js (WebGL)**
- Realistic lighting — sunlight, ambient glow, warm point lights & window reflection
- **Drag** to orbit the camera around the room
- **Scroll** to zoom in and out

### 🎨 Wall Color Customization
- 12 hand-picked wall color swatches — cream, sage, teal, navy, charcoal, rose & more
- Walls repaint instantly in real-time across all four sides

### 🪵 Flooring Options
- 6 floor materials: Oak, Dark Wood, Marble, Slate, Pine, Ebony
- One-click switching between materials

### 🛋️ Furniture Placement
- 8 furniture items: Sofa, Coffee Table, Bookshelf, Armchair, Floor Lamp, Rug, Plant, TV Stand
- Each item has a detailed 3D model (sofa legs, lamp shade, plant pot, cushions, etc.)
- Smart auto-positioning across the room
- Remove individual items anytime from the Room Items panel

### 📸 Save Your Room
- One-click screenshot — saves your 3D room design as a PNG image

---

## 🤖 Generative AI Integration

This project uses **Google Gemini AI** (`gemini-2.0-flash`) to generate personalized room configurations based on natural language input.

**How it works:**
1. User types a style description (e.g. *"warm cozy Scandinavian with natural wood"*) or picks a quick style chip
2. The app sends this prompt to Gemini AI with a structured system instruction
3. Gemini returns 4 complete room configurations in JSON format — each with a wall color, floor type, furniture list, style tags, and a title
4. User clicks **"Apply to Room"** on any suggestion → the entire room transforms instantly

**Example AI Output:**
```json
[
  {
    "title": "Hygge Haven",
    "desc": "Warm linen walls, oak floors, sofa with a rug and soft lamp glow.",
    "tags": ["Warm", "Hygge", "Textured"],
    "wall": "#C8B99A",
    "floor": 0,
    "furniture": ["Sofa", "Rug", "Floor Lamp"]
  }
]
```

> **Demo Mode:** No API key? No problem. The app includes built-in demo suggestions so the full AI-driven experience is still showcased without any key.

---

## 🛠️ How to Run

### Option 1 — Instant (Recommended)
1. Download `home-decor-ai.html`
2. Double-click to open in Chrome, Edge, or Firefox
3. That's it — no install, no server, no setup!

### Option 2 — With Live Gemini AI
1. Get a **free** API key at [aistudio.google.com](https://aistudio.google.com)
2. Open the app → enter your key in the startup modal
3. Type any style → get live AI room designs instantly

---

## 🎮 Controls

| Action | How |
|--------|-----|
| Orbit camera | Click + drag on the 3D scene |
| Zoom | Scroll wheel |
| Change wall color | Click any swatch (left panel) |
| Change flooring | Click any floor button (left panel) |
| Add furniture | Click item buttons (left panel) |
| Remove furniture | Click ✕ in Room Items list |
| AI suggestions | Type style → click "Generate Decor Ideas" |
| Apply AI design | Click "Apply to Room →" on any card |
| Save room | Click 📸 "Save Room" in the header |

---

## 🧱 Tech Stack

| Layer | Technology |
|-------|------------|
| 3D Rendering | Three.js (WebGL) |
| Generative AI | Google Gemini API (gemini-2.0-flash) |
| Frontend | HTML + CSS + Vanilla JavaScript |
| Fonts | Google Fonts (Playfair Display, DM Sans) |

> Single file. No build tools. No frameworks. No dependencies to install.

---

## 📁 Project Structure

```
roomcraft-ai/
│
├── home-decor-ai.html    ← Entire application (3D + AI + UI)
└── README.md             ← This file
```

---

## 👤 Author

**Amaan**

---

*Made with ❤️ using Three.js and Google Gemini AI*
