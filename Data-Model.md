This page describes the most important data structures in the application. The application's APIs operate over JSON representations of these objects.
## BaseEvent (abstract)
```yaml
id: uuid
title: string
URL: string
organising_club: {...}
status: {...}
date: YYYY-MM-DD
location: string
event_type: road race|time trial|hill climb|criterium|stage race
social_media: {SOCIALMEDIA}
registration:
 methods:
  - {REGISTRATION METHOD}
```
## OneDayEvent
```yaml
id: uuid
title: string
URL: string
organising_club: {...}
sign_on: {SIGN ON}
races: [{STAGE},...]
status: {...}
date: YYYY-MM-DD
location: string
event_type: road race|time trial|hill climb|criterium
```
## MultiDayEvent
```yaml
id: uuid
title: string
URL: string
organising_club: {...}
days:
   - sign_on: {SIGN ON}
     stages: [{STAGE},...]
status: {...}
date: YYYY-MM-DD
location: string
event_type: stage race
```

## Registration Method
```yaml
type: online|ontheday
url:
state: open|limited|closed
```

## Social Media
```yaml
handle: "Twitter-style '@' handle"
hashtag: "Twitter-style '#' hashtag"
```

## Club
```yaml
id:
title:
URL:
social_media: {SOCIALMEDIA}
```

## Sign On
```yaml
venue: the address (preferably resolvable to a building) where sign on will take place, e.g. GAA club, town.
start_time: YYYY-MM-DD HH:MM
end_time: YYYY-MM-DD HH:MM
```

## Category
```yaml
id: A+|A1|A2|A3|J|A4|W
description:
```

## Stage
```yaml
distance_km:
stage_type: road race|time trial|hill climb|criterium
eligible_categories: [{CATEGORY}]
handicapped: true|false, default=false, only relevant if len(eligible_categories)>1
title: If the stage has a special title different to the overall event or its index, example: SHA3
start_time: YYYY-MM-DD HH:MM
status: {STATUS}
course:
   distance_km: the length of the race as stated on promotional material, may differ from laps*circuit
   laps:
   circuit: {CIRCUIT}
   year_last_used: year this circuit last appeared in the race, ISO 8601 format YYYY
```
### Circuit
```yaml
id:
URL: web address of the mapped route or segment, e.g. Strava route/segment
title: Name of the circuit, if notable (e.g. Strava segment name)
elevation_gain_m: elevation gained (in metres) over one lap of the circuit, e.g. 250
distance_km: length (in kilometres) of one lap of the circuit, e.g. 12
flatness_index: computed, indicates how close to flat is the circuit, e.g. 0.15
```

## Status
```yaml
state: provisional|scheduled|confirmed|cancelled|completed
URL: 
```