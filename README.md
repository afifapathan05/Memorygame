# 3D Memory Match 🎴

A browser-based memory matching game built with **Flask**, **Bootstrap**, and **Three.js**. Cards are rendered as interactive 3D tiles in a 4×4 grid — click to flip, find matching pairs, and race against the clock.

![Tech Stack](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat&logo=bootstrap&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-black?style=flat&logo=three.js&logoColor=white)

## ✨ Features

- **3D card tiles** rendered with Three.js — flips use real Y-axis rotation animations, not CSS tricks
- **Click-to-flip interaction** powered by raycasting for accurate 3D object picking
- **Live HUD** tracking moves, matches, and elapsed time
- **Win detection** with a summary banner (moves + time) once all pairs are found
- **Restart button** to reshuffle and start a new round
- Fully responsive UI via **Bootstrap 5** — no custom/internal CSS

## 📁 Project Structure

```
session2/
├── app.py                 # Flask app entry point
└── templates/
    └── index.html          # Game UI + Three.js logic (inline JS)
```

## 🚀 Getting Started

### Prerequisites
- Python 3.7+
- pip

### Installation

```bash
# Clone the repository
git clone <your-repo-url>
cd session2

# Install dependencies
pip install flask

# Run the app
python app.py
```

Then open your browser and navigate to:

```
http://127.0.0.1:5000/
```

## 🎮 How to Play

1. Click any card to flip it face-up
2. Click a second card to try to find its match
3. Matching pairs stay revealed; non-matches flip back after a moment
4. Match all 8 pairs to win — check your final move count and time
5. Hit **Restart** to shuffle the board and play again

## 🛠️ Tech Stack

| Layer       | Technology       |
|-------------|------------------|
| Backend     | Flask (Python)   |
| Frontend UI | Bootstrap 5      |
| 3D Rendering| Three.js (r128)  |
| Templating  | Jinja2           |

## 📌 Notes

- All game logic and 3D rendering live in `templates/index.html` for simplicity — no build step or bundler required.
- Bootstrap and Three.js are loaded via CDN, so no local frontend dependencies are needed.

## 🔮 Possible Extensions

- Difficulty levels with adjustable grid sizes
- Sound effects on flip/match
- Texture or image-based card faces instead of flat colors
- Leaderboard with persisted best times (via Flask backend + database)

## 📄 License

MIT License — feel free to use and modify for your own projects.
