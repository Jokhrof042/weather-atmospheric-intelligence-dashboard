# Weather & Atmospheric Intelligence Dashboard

An interactive **R Shiny dashboard** for weather, air quality, solar, soil, and atmospheric risk intelligence across cities worldwide.

## Live App

[Weather Dashboard](https://jokhrof-042.shinyapps.io/weather_dashboard/)

## Overview

This project is a visitor-friendly **R Shiny dashboard** that brings together multiple layers of environmental and atmospheric information into one interactive platform. Users can search for any city and explore real-time conditions, forecast patterns, air quality indicators, renewable energy insights, and comfort/risk analytics.

The dashboard is designed to be both informative and engaging, so that visitors can quickly understand atmospheric conditions, environmental risks, and forecast patterns of any location.

## Features

### 1. Overview
- Instant mission summary
- Key atmospheric indicators
- Visitor-friendly dashboard introduction
- High-level environmental interpretation

### 2. Meteorology
- Temperature
- Feels-like temperature
- Humidity
- Visibility
- Surface pressure
- Cloud cover
- Wind speed and direction
- UV index
- 7-day temperature and rain outlook
- 3D thermal surface visualization

### 3. Air Quality
- European AQI
- PM2.5
- PM10
- Carbon monoxide
- Nitrogen dioxide
- Sulphur dioxide
- Ozone
- Dust
- AQI gauge
- Pollution radar/profile
- Air quality trend analysis

### 4. Solar & Soil Insights
- Shortwave solar radiation
- Direct radiation
- Wind gusts
- Soil temperature at surface and deeper layer
- Solar irradiance forecast
- Soil thermal trend analysis

### 5. Comfort & Risk Analytics
- Comfort score
- Heat stress risk
- Visibility risk
- Storm risk
- Environmental interpretation for better understanding

### 6. Forecast Lab
- Interactive hour selection
- Selected-hour condition summary
- Forecast explorer
- Downloadable forecast CSV

## Tech Stack

- **R**
- **Shiny**
- **bslib**
- **plotly**
- **dplyr**
- **tidyr**
- **lubridate**
- **jsonlite**
- **shinyWidgets**
- **shinycssloaders**
- **htmltools**

## Data Source

This dashboard uses the **Open-Meteo API** for:
- Weather forecasts
- Air quality information
- Solar and environmental indicators

## How to Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/your-username/weather-atmospheric-intelligence-dashboard.git
```

### 2. Open the project in RStudio

Open the project folder in **RStudio** and load the app file (`app.R` or your dashboard script).

### 3. Install required packages
```{r}
install.packages(c(
  "shiny",
  "bslib",
  "jsonlite",
  "dplyr",
  "plotly",
  "shinyWidgets",
  "shinycssloaders",
  "lubridate",
  "tidyr",
  "htmltools"
))
```
### 4. Run the app
```{r}
shiny::runApp()
```
