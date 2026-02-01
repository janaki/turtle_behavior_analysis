# 🐢 Green Sea Turtle Behavior Analysis
**An interactive spatio-temporal study of *Chelonia mydas* movement patterns using OBIS data.**

## 🌟 Project Overview
This project transforms raw marine occurrence data into actionable biological insights. By applying velocity filters to global sighting data, we can differentiate between resident behaviors (feeding/nesting) and active migratory paths.

### 📊 Interactive Visualization
![Behavioral Map Preview](map_preview.png)

*Figure 1: Global distribution of sightings categorized by movement velocity.*

## 🚀 Key Features
* **Data Pipeline:** Automated fetching of marine megafauna records via the OBIS API.
* **Behavioral Modeling:** Implemented geodesic distance logic to classify behaviors:
    * 🔵 **Stationary (Slow):** Potential nesting/feeding grounds (< 2km/day).
    * 🟠 **Cruising (Moderate):** Coastal transit (2–10km/day).
    * 🔴 **Migrating (Fast):** Open-ocean travel (> 10km/day).
* **Interactive Mapping:** 4D time-lapse heatmaps and behavioral cluster maps built with Folium.

## 🔗 Live Interactive Maps
* [**Animated Movement Timeline**](https://janaki.github.io/turtle_behavior_analysis/data_output/time_animation.html)
* [**Behavioral Classification Map**](https://janaki.github.io/turtle_behavior_analysis/data_output/turtle_behavior.html)

## 🛠️ Tech Stack
Python (Pandas, Folium, Geopy, PyOBIS), GitHub Pages.
