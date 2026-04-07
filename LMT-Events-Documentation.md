# Live-processing events


# Post-processing events

## Generic Events

## User created Events


### **Approach**
[MASS point of one animal is moving toward another animal's MASS point thatis stopped or moving less fast (not rebuild)],

  "Approach contact": [Equivalent to an _Approach_ that ens with a _Contact_. The approach needs to be longer than 3 frames (0.1 s). This event ends at the frame just before the _Contact_ event and lasts the whole time of the _Approach_ event.],

  "Approach rear": [Equivalent to a _"Social approach"_ towards an animal that have a _Rearing_ event at the end of the approach.],

  "Center Zone": [MASS point is in center zone: $x in [168, 343] "px" "and" y in [296, 120] "px"$ $thick (approx x in [29.5, 60.2] "cm" "and" y in [52.0, 21.0] "cm")$],

  "Periphery Zone": [Opposite of center zone, so if MASS point is not in center zone, it is in periphery zone],

  "Detection": [Each line in the DETECTION table of the SQLite database where ANIMALID is the corresponding one. Correspond to an existing mask in LMT.],
