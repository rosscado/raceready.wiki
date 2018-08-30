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
distance_km:
stage_type: road race|time trial|hill climb|criterium
start_time:
course:
   laps:
   circuit: {...}
   year_last_used:
sign_on:
   location:
   start_time:
   end_time:
```
### Circuit
```yaml
id:
URL:
elevation_gain_m:
distance_km:
flatness_index:
```

## Status
```yaml
state: scheduled|provisional|cancelled|completed
URL: 
```