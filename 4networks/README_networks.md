# Networks & Distance Analysis — Morningside Heights, NYC

This repository contains my submission for the **Networks** assignment.

## Contents
- `networks_assignment.ipynb` — analysis notebook (toy kNN + OSMnx street network)
- `figures/` — exported figures (create by running the notebook)
- `README.md` — this file

## Research Statement
I investigate the difference between **Euclidean** and **network** distances for walking from **Columbia University (Low Library)** to nearby **restaurants** in **Morningside Heights**.

## Methods (Summary)
1. **Toy kNN network**: generate random points, build a k‑nearest neighbor graph, compare shortest‑path vs straight‑line.
2. **Real street network (OSMnx)**: fetch walk network for the neighborhood, route from Low Library to nearby restaurants, and compare distances.

## How to Run
```bash
pip install geopandas osmnx networkx shapely matplotlib pandas
jupyter lab  # or jupyter notebook
```
Open and run `networks_assignment.ipynb`. Ensure you have an internet connection for OSMnx downloads.

## Notes
- All locations are approximate for clarity. Internet is required to fetch OSM and POI data.
- Distances are computed in meters using OSMnx edge `length` and great-circle approximations for Euclidean.

_Last updated: 2025-08-09 03:28_
