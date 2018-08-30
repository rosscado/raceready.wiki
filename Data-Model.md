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
event_type: road race|time trial|hill climb|criterium|stage race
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
   year_last_used: year this circuit last appeared in the race, ISO 8601 format YYYY
sign_on:
   location:
   start_time:
   end_time:
```
### Circuit
```yaml
id:
URL: web address of the mapped route or segment, e.g. Strava route/segment
elevation_gain_m: elevation gained (in metres) over one lap of the circuit, e.g. 250
distance_km: length (in kilometres) of one lap of the circuit, e.g. 12
flatness_index: computed, indicates how close to flat is the circuit, e.g. 0.15
```

## Status
```yaml
state: scheduled|provisional|cancelled|completed
URL: 
```