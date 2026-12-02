# Climate Disasters vs Geophysical Disasters, 2020–2025

Exploratory data analysis of 3,000 natural disaster records: which type of disaster happens more often, kills more people, and how predictable the outcome is.

**Question:** people fear earthquakes and tsunamis the most. Does the data agree, or are climate-driven disasters (heatwaves, floods, droughts) the bigger threat?

## Key Results

| | Geophysical / sudden events | Climate-driven events |
|---|---|---|
| Event types | Earthquake, Volcanic Eruption, Hurricane, Tsunami | Heatwave, Drought, Flood, Wildfire, Landslide, Cold Wave, Hailstorm, Tornado |
| Average case fatality rate (deaths / casualties) | 9.67% | 9.79% |
| Coefficient of variation of the fatality rate | **1.05** | 0.85 |

- **Climate-driven events happen about twice as often**, in every year from 2020 to 2024.
- **They kill more people in total and per 100,000 affected people.**
- **Sudden events are less predictable:** the average fatality rate is almost the same, but it varies much more (coefficient of variation 1.05 vs 0.85). Most events have very few deaths, but some become mass-casualty events, so emergency planning should prepare for the worst case, not the average.

## Data Cleaning

- No duplicates and no missing values.
- **Found that the coordinates are synthetic:** events in the same country (Japan, Qatar, Germany) had coordinates all over the world, so `latitude` and `longitude` were removed.
- Converted `date` to datetime and `country` / `event_type` to categories.

## Feature Engineering

| Feature | Meaning |
|---|---|
| `event_category` | Climate-driven or Geophysical |
| `mortality_rate` | Deaths / affected population × 100 |
| `case_fatality_rate` | Deaths / (deaths + injuries) × 100 |
| `response_speed` | Fast or Slow, split at the median response time |

## Dataset

- **File:** `global_climate_events_economic_impact_2020_2025.csv` (not included in this repository; place it next to the notebook)
- 3,000 events, January 2020 – September 2025
- Columns: date, country, event type, severity, duration, affected population, deaths, injuries, economic impact (million USD), infrastructure damage, response time, international aid

## Files

| File | Description |
|---|---|
| `climate_events_analysis.ipynb` | Cleaning, feature engineering, analysis, charts and recommendations |

## How to Run

```bash
pip install pandas numpy matplotlib plotly
jupyter notebook climate_events_analysis.ipynb
```

## Limitations

- **The data looks synthetic.** The random coordinates suggest the whole dataset may be generated, so the results show the analysis method, not real-world facts.
- **Unequal groups:** the climate group has 8 event types and the geophysical group has 4, which partly explains why climate events are more frequent in total.
- Hurricanes are weather events; they are grouped with geophysical events here because they are sudden, not because they are geological.
