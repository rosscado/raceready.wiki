An index in the range infinity to zero indicating the flatness of a route, circuit, course or segment.
## Formula
Given a route `R` with of distance `k` in kms and an elevation (gross elevation gain) `m` in metres, calculate `f(R)=k/m`.
The higher the resulting value the flatter the route. Conversely, the closer the resulting value is to zero the hillier the route. 

## Milestones and significant examples
### 0.25: Flat Sprint Stage
A day with no significant climbs, maybe minor drags. won't trouble sprinters.

Examples:
 * `0.27`: Seamus Kennedy Memorial 2018 (6*Ash Hill), `121.1/446`
 * `0.27`: Waller Cup 2016, `98.1/352`
### 0.1: Hilly Stage
Courses with a flatness index of <= 0.1 are categorised hilly. This is the standard 1000m elevation gain in 100km benchmark.
### 0.085: Medium Mountain Stage
A day with multiple major climbs (or lots of smaller climbs).

Examples:
 * `0.085`: Laragh Classic 2017 (2*Wicklow Gap), `95.9/1124`
 * `0.075`: Shay Elliott 2018 (Rathdrum*3, Glenmalure), `157.4/2081`
### 0.07: Mountain Stage
A day of relentless major climbs. Only applies to the most difficult races.

Examples:
 * `0.068`: Wicklow 200 (Wicklow Gap, Drumgoff, Glenmalure), `200.0/2900`
## Applications
The `Flatness Index` offers a simple way to compare races for "hilliness" or "difficulty".

The `Flatness Index` is a single feature that can provide one input into a more complex model of e.g. a segment's difficulty profile.