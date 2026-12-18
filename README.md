# City bike trips in the Helsinki region, April 2021

Exploratory analysis of city bike trips in Helsinki and Espoo in April 2021: data cleaning with documented thresholds, trip duration and distance, the most used stations, and trips per day.

## Main results

- 520,490 trips remain after removing 27,860 of 548,350 rows (about 5.1 %).
- Median trip: 11.9 minutes and 2,186 m. The means (14.5 min, 2,605 m) are higher because a few long trips pull them up.
- Itämerentori is the most used station for both departures (9,656) and returns (9,886).
- Busiest day: 17 April (29,674 trips). Quietest day: 5 April (4,014 trips). Average: 17,350 trips per day.

## Figures

![Trip duration and covered distance](figures/duration_distance.png)
![Top 10 stations](figures/top_stations.png)
![Trips per day](figures/trips_per_day.png)

The duration and distance charts are cut at the 99th percentile. The last bar contains all larger values. The data itself was not cut.

## Data

- Source: City bike stations' Origin-Destination (OD) data
- Maintainer: Helsinki Region Transport (HSL). Original author: City Bike Finland.
- Coverage: city bike trips in Helsinki and Espoo, April 2021
- License: Creative Commons Attribution 4.0 (CC BY 4.0)
- File in this repository: `DataSet.csv` (548,350 rows, 8 columns)

This analysis was done by the author and is not an official HSL or City Bike Finland product.

## Data cleaning

| Step | Rows removed |
|---|---|
| Missing departure, return, distance or duration | 744 |
| Zero or negative distance or duration | 21,682 |
| Very short trip (under 60 s and under 100 m) | 4,286 |
| Longer than 10 hours | 1,148 |
| **Total** | **27,860** |

The thresholds are my own choices, not official rules. They are set at the top of the notebook.

## How to run

1. Clone the repository.
2. Install the requirements: `pip install -r requirements.txt`
3. Open `bike_trips_analysis.ipynb` in JupyterLab.
4. Run `Kernel > Restart Kernel and Run All Cells`.

## Repository structure

```
bike_trips_analysis.ipynb   the full analysis
DataSet.csv                 April 2021 trips
figures/                    charts saved by the notebook
results/                    summary statistics and cleaning steps (csv)
requirements.txt
```

## Limitations

- One month only, so no conclusions about seasons or years.
- The largest removed group (21,682 rows) has zero distance or zero duration. The cause is not known from the data.
- Very long trips remain after cleaning (maximum 597.5 min and 107 km).
- The data has no weather, rider type or trip purpose, so none of these were analysed.

## License

Code: MIT License (see `LICENSE`). Data: CC BY 4.0, see the data section.

## Author

Maryam Talebzadeh, [github.com/Maryta89](https://github.com/Maryta89)
