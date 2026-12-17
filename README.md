# BLACKTHORN — 3D Tactical Dossier, Live FLIR & Story Reader

Static web experience for the Russian military/bio-thriller **"Blackthorn"**, built with vanilla HTML, CSS, JavaScript, **Three.js (r128)**, procedural **HTML5 Canvas**, and a self-contained **Web Audio API** sound synthesizer—ready for **GitHub Pages**.

## Included Features

- **Animated Hero Squadron & Atmosphere**: Drifting snow/ash particles and a live-animated formation of 3 UH-60 Black Hawks flying across snowy mountain peaks.
- **Interactive 3D UH-60 Black Hawk (Three.js)**: Orbit, zoom, toggle Wireframe/Blueprint mode, toggle rotor spin, and inspect 8 clickable 3D helicopter subsystems.
- **Live Procedural FLIR Thermal Feed**: Real-time animated thermal terrain, moving vehicles, and patrolling figures with 4 spectrum modes (`WHITE-HOT`, `BLACK-HOT`, `AMBER NVG`, `BIO-SCAN`) and target lock-on audio.
- **3D Tactical Sector Map (Three.js)**: Isometric glowing emerald terrain, animated route paths, 3D data pillars, layer toggles (Operations, Bio-Threat Heatmap, Logistics), and clickable 3D sector markers.
- **Interactive Equipment & HK416D Schematics**: Clickable hotspot pins over high-detail operative loadout and HK416D blueprints.
- **Cinematic 4-Act Story Reader («Хроника») & 15-Node Tactical Network**: Full verbatim text of all 4 chapters plus draggable/zoomable 15-node relationship graph and 20 declassifiable dossiers.

## Deploying to GitHub Pages

1. Upload `index.html`, `styles.css`, `script.js`, `README.md`, and `assets/` to the `main` branch root of a GitHub repository.
2. Go to **Settings → Pages**, choose **Deploy from a branch** → **`main`** / **`/ (root)`**, and click **Save**.
