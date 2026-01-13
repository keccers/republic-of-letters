# The Republic of Letters 📜
### Interactive Network Visualizer

An interactive, academic-style network graph that visualizes the complex web of relationships, rivalries, and friendships between historical figures. Built with **D3.js**, this project features a responsive "parchment" aesthetic and mobile-optimized physics.

## 🌟 Features

*   **Force-Directed Graph:** Nodes naturally position themselves based on connection strength.
*   **Academic Aesthetic:** Styled with Solarized colors and *Crimson Text* for a book-like feel.
*   **External Data Source:** Data is strictly separated into a `data.json` file for easy editing.
*   **Mobile Responsive:**
    *   Physics automatically adjust for smaller screens.
    *   Legend converts to a "slide-up drawer" on mobile.
    *   Touch interactions are optimized to prevent page scrolling while dragging nodes.
*   **Rich Interaction:**
    *   Hover over lines to see relationship details.
    *   Click nodes to visit Wikipedia pages.
    *   Drag nodes to rearrange the network.

## 🚀 Getting Started

Because this project loads data from an external file (`data.json`), **it cannot be run by simply double-clicking `index.html`** due to browser security restrictions (CORS). You must run a local server.

### Option 1: VS Code (Recommended)
1.  Install the **"Live Server"** extension by Ritwick Dey.
2.  Right-click `index.html`.
3.  Select **"Open with Live Server"**.

### Option 2: Python (Mac/Linux/Windows)
If you have Python installed, open your terminal/command prompt, navigate to the project folder, and run:

```bash
# Python 3
python -m http.server

# Python 2
python -m SimpleHTTPServer