This page describes the most important data structures in the application. The application's APIs operate over JSON representations of these objects.
## Event
```yaml
id: uuid
title: string
URL: string
organizing club: {...}
stages:
   - {...}
status: {...}
date: YYYY-MM-DD
location: string
type: road race|time trial|hill climb|criterium|stage race
```
## Club
```yaml
id:
title:
URL:
```

## Stage
```yaml
index:
distance_km:
stage_type: road race|time trial|hill climb|criterium
start_time:
circuit: {...}
sign_on:
   location:
   start_time:
   end_time:
```
### Circuit
```yaml
year_last_used:
URL:
elevation_gain_m:
distance_km:
flatness_index:
laps:
```

## Status
```yaml
state: scheduled|provisional|cancelled|completed
URL: 
```