# Catmull-Clark Subdivision

A small Python implementation of Catmull-Clark subdivision surfaces for quad meshes, with support for sharp vertices and sharp edges (creases).

![Subdivision of a cube](screenshot.png)

## Requirements

```bash
pip install numpy meshio pyvista
```

## Usage

```bash
python subdivision.py
```

Opens a PyVista window for the control mesh, then one per subdivision step (5 steps). The control mesh is drawn in yellow, sharp edges in red.

Pick the input model and the sharp vertices/edges at the bottom of `subdivision.py`. Sample `.obj` quad meshes are in `modele_3D/`.
