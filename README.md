# StatLab — Interactive Data Science & Statistics Simulation Platform

An interactive browser-based simulation workbench built for **Term Project Option 3 (Simulation Website Clone / Interactive Simulation Platform)**, designed to run locally or via GitHub Pages with zero build dependencies.

## Features

1. **Central Limit Theorem & Sampling Distribution (`01`)**
   - Supports **Uniform**, **Right-Skewed**, **Bimodal**, **Normal**, and **Custom** (hand-drawn probability density directly on the population canvas).
   - Animates repeated sample draws of size $n$ and compares the empirical distribution of $\bar{X}_n$ against the theoretical $\mathcal{N}(\mu, \sigma^2 / n)$ curve.

2. **Gradient Descent Optimizer Race (`02`)**
   - Click anywhere on the contour surface to seed starting parameters $(w_1, w_2)$.
   - Compares **SGD**, **Momentum**, **RMSProp**, and **Adam** simultaneously across **Isotropic Convex Bowl**, **Ill-Conditioned Ravine**, **Rosenbrock Banana Valley**, and **Non-Convex Multi-Minima** landscapes with a live loss convergence plot.

3. **K-Means vs. DBSCAN Clustering Explorer (`03`)**
   - Side-by-side comparison of iterative **K-Means** clustering (with live WCSS inertia) and **DBSCAN** density clustering ($\varepsilon$ and `minPts`, highlighting noise points).
   - Supports **Gaussian Blobs**, **Two Interleaving Moons**, **Concentric Rings**, **Anisotropic Stretched** datasets, and clicking to add custom points.

## How to Run Locally or Host on GitHub Pages

- **Local:** Open `index.html` (or `statlab_simulator.html`) directly in any modern web browser, or serve the folder with any static server (e.g., `python -m http.server 8000`).
- **GitHub Pages:** Push these files to a GitHub repository, go to **Settings → Pages**, select the main branch and root folder (`/ (root)`), and publish.
