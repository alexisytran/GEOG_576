# Project: GEOG 576 Final Project
# Author: Alexis Tran
# Date: 2026-12-17

# Storm Pulse Through a Synthetic Watershed

## Project question

How does a single storm pulse propagate through a synthetic watershed upstream of USGS gage 11461500?

## Study area

- Watershed: Russian River watershed
- State: California
- Gage: USGS-11461500
- Precipitation station: CDEC station COY
- Coordinate reference system: NAD83 / UTM Zone 10N

## Selected storm

The selected event was the highest-total-precipitation event identified in the available record.

- Event start: 1995-01-06 07:00 UTC
- Event end: 1995-01-12 06:00 UTC
- Nominal interval: hourly
- Total precipitation: 203.708 mm
- Maximum precipitation increment: 0.40 inches
- Maximum precipitation time: 1995-01-09 15:00 UTC
- Precipitation completeness: 93.75%

## Data sources

- [CDEC station COY](https://cdec.water.ca.gov/dynamicapp/staMeta?station_id=COY)
- [USGS gage 11461500](https://waterdata.usgs.gov/monitoring-location/USGS-11461500)

## Methods

### Precipitation and discharge

Precipitation was converted from cumulative gauge readings to precipitation increments. Continuous discharge observations were aggregated to hourly means and converted from cubic feet per second to cubic meters per second.

Missing precipitation and discharge values were retained as `NA` and were not interpolated.

### Effective precipitation

Effective precipitation was calculated using one basin-wide runoff coefficient:
effective precipitation = 0.7822 × precipitation

Total effective precipitation was approximately 159.34 mm. Effective precipitation is calculated rainfall excess, not an additional observed precipitation dataset.
Synthetic network
The synthetic stream network was prepared in ArcGIS Pro using the existing Fill-derived workflow and the 2578c flow-accumulation threshold.

The final routing network contains 45,377 reaches upstream of the gage and eight Strahler-order classes, ranging from order 1 through order 8.

Reach lengths were calculated from projected line geometry in R using NAD83 / UTM Zone 10N.
Pulse routing
Reach travel time was calculated as:
travel time = 0.0008048692 hr/m × reach length

The maximum cumulative network travel time was 22.5 hours.

At junctions, cumulative travel time follows the longest upstream path. Pulse source time is calculated by subtracting cumulative travel time from display time. Hourly source values use the most recent hourly timestep at or before the exact source time.

This is an effective travel-time model. It does not represent measured physical velocity or reach-scale discharge.
Results
The animation shows:
1. The synthetic network and lagged effective-precipitation pulse;
2. The observed discharge hydrograph;
3. Hourly observed precipitation.

Repository contents
├─ index.html
├─ index.qmd
├─ README.md
├─ data/
├─ figures/
├─ index_files/
└─ outputs/
   └─ storm_animation.gif

Reproduction
1. Open the project in RStudio.
2. Run the R scripts in order.
3. Render index.qmd in RStudio using Quarto.
4. Confirm that index.html and outputs/storm_animation.gif are generated.
5. Upload the rendered outputs to GitHub.
ArcGIS Pro is required for the DEM-derived synthetic network preparation. RStudio and R are required for data preparation, effective precipitation, routing, plotting, and Quarto rendering.

Limitations
- One storm and one gage-delineated basin were analyzed.
- Nine precipitation values were missing.
- Forty-seven hourly discharge values were missing near the end of the event.
- DEM NoData produced missing endpoint slopes for some reaches.
- The runoff coefficient is a simplified event-derived assumption.
- Physical velocity, flood depth, two-dimensional inundation, and reach-scale discharge were not modeled.
- The project does not include subbasin rainfall inputs.

Software
- R
- RStudio
- ArcGIS Pro
- Quarto
- readr
- dplyr
- lubridate
- ggplot2
- sf
- igraph
- patchwork
- gifski
- knitr
