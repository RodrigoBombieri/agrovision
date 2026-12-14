# AgroVision Entre Ríos

[![en](https://img.shields.io/badge/lang-en-red.svg)](README.md) [![es](https://img.shields.io/badge/lang-es-yellow.svg)](README.es.md)

Crop monitoring for farm plots in Entre Ríos, Argentina, using satellite imagery, weather data and machine learning.

> 🚧 Work in progress. This project grows stage by stage as part of my AI engineering learning path.

## Problem

Farmers don't have a simple way to see how each plot is evolving during the season, which areas have problems, and what to expect from the harvest.

## Solution (planned)

A platform that analyzes the condition of farm plots using Sentinel-2 satellite imagery and weather data (and, later, drone images), and generates a plain-language report for the farmer.

## Roadmap

| Stage | Milestone | Status |
|---|---|---|
| 0 | Satellite images of a real plot, NDVI with NumPy and its evolution over a season | ✅ Done |
| 1 | Model that estimates yield by department using NDVI and weather | ⬜ |
| 2 | Vision model that flags problem areas (waterlogging, low cover, weeds) | ⬜ |
| 3 | Report generator with structured output and no made-up numbers | ⬜ |
| 4 | Agent that answers farmer questions using the system's tools | ⬜ |
| 5 | Full system deployed with a public demo, evals in CI and tracing | ⬜ |
| 6 | Input validation, least privilege, prompt injection tests, SECURITY.md | ⬜ |
| 7 | Fine-tuning with my own drone images (if available) | ⬜ |

## Stage 0 results

NDVI evolution of a reference plot in Gualeguaychú department (Entre Ríos) over the 2024/25 season, computed from Sentinel-2 imagery with clouds and shadows masked out.

![Mean NDVI over the 2024/25 season](docs/images/ndvi_2024_25.png)

- **Usable dates:** 23 of 51 (at least 80% of the plot free of clouds and shadows).
- **Peak NDVI:** 0.84 on <PEAK DATE>, consistent with full crop canopy.
- Full analysis: [`ml/notebooks/01_ndvi.ipynb`](ml/notebooks/01_ndvi.ipynb)

## How to reproduce

Requirements: [uv](https://docs.astral.sh/uv/) and a free [Copernicus Data Space](https://dataspace.copernicus.eu) account.

```bash
git clone https://github.com/RodrigoBombieri/agrovision.git
cd agrovision/ml
uv sync
uv run python src/agrovision/data/download_sentinel2.py
```

Then open `ml/notebooks/01_ndvi.ipynb` and run all cells.

## Tech stack

- **ML and data:** Python, NumPy, pandas, PyTorch, FastAPI
- **Backend API:** .NET
- **Web dashboard:** Angular
- **Infrastructure:** Docker, GitHub Actions

## Data sources

All data is public:

- Sentinel-2 imagery: Copernicus Data Space
- Weather: SMN (Argentina's National Weather Service) / Open-Meteo
- Agricultural estimates: open data from Argentina's Ministry of Agriculture

Images and datasets are not stored in this repository.

## License

MIT. See [LICENSE](LICENSE).