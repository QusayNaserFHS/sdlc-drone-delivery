# 12. Weather + GIS Integration — 0b51da59

## Weather sources
| Source | Data | Use |
|---|---|---|
| NOAA HRRR | 1-km forecast wind/temp/precip every 60 min | primary |
| Foreflight (paid) | Aviation-grade local + METAR/TAF | pre-flight + waivers |
| OpenWeather | consumer fallback | if NOAA unavailable |

## GIS sources
| Source | Data | Use |
|---|---|---|
| FAA UAS Facility Maps | Ceiling per grid cell | altitude clearance |
| OpenAIP | Worldwide airspace + NFZ | airspace overlay |
| Local NFZ DB | Custom: schools, hospitals, prisons | operator-defined NFZs |

## Polling strategy
- NOAA HRRR every 60 min; weather snapshot 15 min before each takeoff; abort if forecast diverges > thresholds.

## Abort thresholds
- **wind_kts_max:** 25
- **gust_kts_max:** 35
- **visibility_sm_min:** 3
- **ceiling_ft_min:** 1000
- **precip:** none

## Freshness SLO
- Weather data older than 60 min → route is invalid; force re-plan