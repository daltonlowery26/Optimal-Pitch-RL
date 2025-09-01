# Using RL to find optimal pitch selection for each pitcher

## Goal

- At a high level the goal is to find what pitch minimizes the loss most effectively. In theory every pitch a batter sees generates postive EV for a batter (>0). Given a pitchers pitch traits what is the optimal pitch and location for that pitch given count, previous pitchers, and the batter. I want this model to be general and not based on results of previous pitches, such as using average miss distance, so that this could be applied to generally optimize pitch mixes from pitchers.

### KNN

To avoid demensionality issues only a limited amount of features will be used.
A matern covarience function will be applied to weigh pitches who are more similar more heavily.

The goal is to derive three measures, first the realtive similarity of one pitch to another.
I need to be able to measure the similarity to other pitches in a pitcher aresenal for the purpose of modeling sequencing effects.
The second is the how familar a batter is to a certian pitch type. The third is the general quality of the pitch.
The KNN model for this will serve as a prior for the quality model.

The three measures will be release similarity, movement similairty, pitch quality.
Release similarity and movement similairty will result in distance and quality will result in expected woba.
For release similairty it will measure the similairty of a pitch at teh decison point, movement similairty will measure similairty after release point.