This page describes the most important data structures in the application. The application's APIs operate over JSON representations of these objects.
## Event
```yaml
id:
title:
URL:
organizing club: {...}
stages:
   - {...}
status: {...}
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
start time:
circuit: {...}
```
### Circuit
```yaml
year:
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