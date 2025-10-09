# Using RL to find optimal pitch selection for each pitcher

## Goal

- At a high level the goal is to find what pitch minimizes the loss most effectively. In theory every pitch a batter sees generates postive EV for a batter (>0). Given a pitchers pitch traits what is the optimal pitch and location for that pitch given count, previous pitchers, and the batter. I want this model to be general and not based on results of previous pitches, such as using average miss distance, so that this could be applied to generally optimize pitch mixes from pitchers. Isolate all effects to just a single ab. Do not consider game effects.

## To Do

- tunneling similarity
- priors for hitter
- stuff+ value for a given pitch
- hitter swing prob
- hitter swing value
- pitcher pitch quality and locatiob

## Outline

### Sim batter processes

- ev of swinging at any given pitch
  - the biggest challange is making this dynamic to what pitches a batter has seen before
  - how do we model pitch quality and type? tunneling effects? location effects?
  - given that a batter swings what is the prob of making contact
  - ev of contact

- ev of taking the pitch
  - just the change in wOBA value from the prior count

- prob a batter does either on a given pitch

### SIM pitcher processes
