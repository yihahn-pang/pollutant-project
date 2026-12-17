# Engineering Air Quality Analysis

Compared indoor, hybrid and outdoor air quality at NUS Engineering across 5 pollutant and temperature measures using R.

**Tech:** R · Tidyverse · R Markdown

## Overview

A data visualization project comparing air quality across three environments at NUS Engineering (indoor, hybrid and outdoor) to understand spatial variation in pollutant levels and temperature. Each location was measured over 60 timesteps with air quality sensors.

**Measured parameters:** temperature (°C), carbon monoxide (CO, ppm), nitrogen dioxide (NO₂, ppm), ozone (O₃, ppm) and sulfur dioxide (SO₂, ppm).

## Key Features

1. **Time series analysis:** pollutant concentrations over 60 timesteps across all three locations (`time_series_grid.png`).
2. **Normalized pollutant levels:** average levels compared on a 0–1 min-max scale (`barchart_normalised.png`).
3. **Distribution analysis:** box plots of each measurement's distribution (`boxplot_distribution.png`).
4. **Correlation heatmap:** relationships between air quality variables (`heatmap_correlation.png`).

## Repository Structure

```
├─ Analysis.Rmd              # Analysis and visualization code
├─ data/                     # Sensor readings for each location (.xlsx)
├─ time_series_grid.png
├─ barchart_normalised.png
├─ boxplot_distribution.png
└─ heatmap_correlation.png
```

## Getting Started

1. Install R and the Tidyverse package.
2. Open `Analysis.Rmd` in RStudio and knit it to reproduce the charts.

## Context

Course: ESE3201 Air Quality in Changing Environments, National University of Singapore.
