# SkillCorner Body Pose Viewer

[![A shot reconstructed in 3D, with the shooter's field of view on the pitch and the view from the shooter's head](viz/viewer.png)](https://gcarbs1.github.io/skillcorner-bodypose-viewer/)

## Overview

Combines SkillCorner's open Body Pose and Game Intelligence data to reconstruct shots from two matches in 3D. The pipeline synchronizes poses at 25 FPS with events at 10 FPS and makes the results available in an interactive page: **[gcarbs1.github.io/skillcorner-bodypose-viewer](https://gcarbs1.github.io/skillcorner-bodypose-viewer/)**

- **Library.** Brings together 60 shots, filterable by match, with goals highlighted.
- **3D scene.** Displays player poses, the ball, and the shooter's field of view on the pitch. The shooter has a filled, larger number.
- **Player view.** Positions a second camera at the shooter's head.
- **Playback.** Provides a timeline, 0.5×, 1×, and 2× speeds, and frame-by-frame navigation.

## Structure

- `notebooks/00-data_collection.ipynb`: downloads the official files, selects possessions ending in a shot, compacts the pose frames, and exports the audited viewer data.
- `data/raw/`: original files downloaded by the notebook and excluded from version control.
- `data/processed/`: final tables containing the shots and collection metrics.
- `docs/`: visual architecture and stadium performance decisions.
- `index.html` and `html/`: Three.js viewer with styles, application logic, stadium, compact data, and local dependencies.
- `viz/`: image of the viewer.

## Setup

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

The data read by the page is already in the repository. Run the notebook only to rebuild it, then serve the page locally:

```bash
python3 -m http.server 8000
```

## Outputs

| path | contents |
|---|---|
| `data/processed/shots.csv` | one shot per row, with player, team, outcome, position, and pose coverage |
| `data/processed/collection_audit.csv` | collection counts and coverage indicators |
| `html/data/manifest.json` | matches, players, joints, bones, and clip metadata |
| `html/data/clips/` | one compact JSON file per shot, with pose frames and ball trajectory |
