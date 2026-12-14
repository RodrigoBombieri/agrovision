# AgroVision Entre Ríos — Design Document

[![en](https://img.shields.io/badge/lang-en-red.svg)](architecture.md) [![es](https://img.shields.io/badge/lang-es-yellow.svg)](architecture.es.md)

> Living document: it is updated at the end of every stage.
> Last update: Stage 0.

## Problem

Farmers in Entre Ríos don't have a simple way to follow how each plot evolves during the season. Satellite data is free, but it is hard to download, process and interpret without technical knowledge. As a result, problems such as waterlogging, poor crop emergence or weeds are often detected late, when they are more expensive to fix, and yield expectations are based on intuition rather than data.

## Scope

**Includes:**
- Vegetation monitoring of individual plots with Sentinel-2 imagery (NDVI and its evolution over a season).
- Yield estimation by department using vegetation indices and weather data.
- Detection of problem areas inside a plot (waterlogging, low cover, weeds).
- A plain-language report for the farmer, with every number traceable to the data.
- An assistant that answers questions about a plot using the system's tools.

**Does not include:**
- Agronomic prescriptions (doses, products, application maps).
- Real-time monitoring: satellite revisit time is about 5 days, and clouds can make it longer.
- Plot-level yield prediction (no public plot-level yield data is available).
- Any personal data about farmers or landowners.

## Requirements

**Functional:**
- Download and crop Sentinel-2 imagery for a plot given its boundary.
- Compute NDVI per date and plot its evolution over a season.
- Mask clouds and shadows so they don't distort the index.
- Generate a report with structured output and no made-up numbers.

**Non-functional:**
- Cost: USD 0, using only free tiers and open data.
- Privacy: only public data; plots are identified by coordinates, never by owner.
- Reproducibility: fixed random seeds and documented data versions.
- Usability: the final demo must work from a mobile phone.

## Architecture

```mermaid
flowchart LR
    S2[Sentinel-2<br/>Copernicus] --> ING
    WX[Weather<br/>SMN / Open-Meteo] --> ING
    AG[Agricultural estimates<br/>Ministry open data] --> ING

    subgraph ML["ml/ (Python)"]
        ING[Data ingestion] --> FEAT[Features<br/>NDVI, weather]
        FEAT --> MOD[Models<br/>yield, problem areas]
        MOD --> REP[Report generator<br/>LLM]
        REP --> AGT[Agent]
        MOD --> PYAPI[FastAPI]
        AGT --> PYAPI
    end

    PYAPI --> NET[".NET API<br/>api/"]
    NET --> WEB["Angular dashboard<br/>web/"]
```

| Component | Responsibility | Stage |
|---|---|---|
| Data ingestion | Download and crop imagery and weather data for a plot | 0 |
| Features | NDVI and other indices, weather aggregates | 0–1 |
| Yield model | Estimate yield by department from NDVI and weather | 1 |
| Problem-area model | Segment waterlogging, low cover and weeds | 2 |
| Report generator | Structured plain-language report, no made-up numbers | 3 |
| Agent | Answer farmer questions using the system's tools | 4 |
| FastAPI | Expose models to the rest of the system | 4–5 |
| .NET API | Business logic, plots, users and access control | 4 |
| Angular dashboard | Maps, charts and reports for the farmer | 5 |

## Data

| Source | What | License | Volume |
|---|---|---|---|
| Copernicus Data Space | Sentinel-2 L2A imagery (10 m bands) | Free and open (Copernicus terms) | One scene is about 1 GB; cropped to a plot it is a few MB |
| Open-Meteo / SMN | Daily weather (rain, temperature) | CC BY 4.0 (Open-Meteo) | Small (CSV) |
| Ministry of Agriculture | Historical yield estimates by department | Open data (check each dataset) | Small (CSV) |

- Images and datasets live in `data/` and are never committed (see `.gitignore`).
- No personal data is used. Plots are referenced only by their geometry.

## Evaluation

| Stage | What is measured | Baseline |
|---|---|---|
| 0 | NDVI stays within [-1, 1] and the season curve matches the crop calendar (low at sowing, peak at flowering, drop at harvest) | Expected crop calendar for the region |
| 1 | Mean absolute error of yield by department | Historical average of the department |
| 2 | IoU of detected problem areas | Simple NDVI threshold |
| 3 | Numbers in reports that are not in the source data (target: 0) | — |

## Risks and open questions

- **Clouds:** summer clouds can leave long gaps in the time series. Mitigation: use the scene classification layer (SCL) to mask clouds and skip cloudy dates.
- **Plot boundaries:** there is no public registry of plot boundaries; they have to be drawn by hand.
- **Yield data granularity:** public yield data is only available by department, which limits stage 1.
- **Drone imagery (stage 7):** it depends on getting access to a drone; it may not happen.
- **Free tiers:** API limits may change.
- **Open question:** TODO — which plot and which crop/season will be the reference case?

## Reference case (Stage 0)

- Plot: TODO department and nearest town/locality, for example Gualeguaychú department, near Urdinarrain.
- Crop and season: the crop you think it is and 2024/25. If you are not sure about the crop, write to be confirmed with the NDVI curve.
- Dates analyzed: 2024-10-01 to 2025-05-31.
- Result: 23 of 51 dates usable (≥ 80% clear); peak mean NDVI 0.84 on 02-04-2025. NDVI stayed within [-1, 1] and the curve follows the expected crop calendar.