# TaskZine ⚡

TaskZine is a raw, high-contrast, React-powered **Cyber-Brutalist Task Manager & Personal Organizer**. It breaks away from generic AI-generated card templates to deliver a highly tactile, hand-crafted workspace.

![Design Preview](https://raw.githubusercontent.com/MoSab-0/taskzine/main/design-preview.png) (If design preview image is added)

## 🎨 Aesthetic Blueprint

- **Typography**: Quirky headings in **Unbounded** paired with a clean **Lexend** body font.
- **Visual Grid**: High-contrast elements, thick solid borders (`3px`), flat neon-lime shadows (`box-shadow: 6px 6px 0px`), and a retro dot-matrix background pattern.
- **Asymmetric Tilts**: Interacting with cards causes them to shift angles on hover (`rotate(0.6deg)` / `-0.6deg`) like cutouts in a physical paper zine.
- **Tactile Responses**: Buttons and items physically "depress" into their shadows when clicked.

## 🛠️ Features

- **Offline-First**: Bundled local assets (`react.production.min.js`, `react-dom.production.min.js`, `babel.min.js`) allow the app to run completely offline.
- **CDN Failover**: Automatically falls back to high-availability jsDelivr CDNs if local assets are missing.
- **Checklist Subtasks**: Tasks support collapsible step checklists with completed fraction counters (`2/5`).
- **Control Board**: Real-time searching, filter tabs, and sorting (by created date, priority weight, or due date).
- **Data Portability**: Backup your task lists as a JSON file and restore them anytime.

## 🚀 Running the App

1. Double-click the `index.html` file in your explorer to run locally in any browser.
2. Alternatively, serve it via a local HTTP server:
   ```bash
   python -m http.server 8000
   ```
   Then navigate to `http://localhost:8000/`.
