# Using Parameter Creation Script
Launch using `-v` flag

Script creates `ParameterVariation.json`, modify to your liking and save. Script will automatically detect any changes made.

## JSON file guide
- Events Per Simulation : Number of events simulated per parameter set
- Number of Simulations : Number of total parameter sets to run
- Parameters : From `GADGET.sim.par` file
    - two numbers per parameter, min and max of desired range
    - if second number left zero, no variation around central value
- Threshold : Specify same as above parameters
- Charge Dispersion (int) : Adjacent pads to be considered
- Charge Dispersion H (int) : Secondary adjacent pads, produces interesting effects when different than main one
- Random Seed (int) : random seed to generate events from, keep 0 for no seed / random
- Gas Medium : The composition of the gas in the detector, specified from `/.input/templates/media.geo`
- Origin X Bound (cm) : farthest the origin of an event can be from the center of the detector (X axis)
- Origin Y Bound (cm) : same as X bound, but Y axis.
    - if "High Efficiency Mode" is enabled, controls the radius the events originate from
- Origin Z Max (cm) : farthest back an event can originate from (Z axis)
- Origin Z Min (cm) : closest an event can originate from (Z axis)
- Approximate Dispersion : Replaces error functions in Charge Dispersion calculations with an approximate form, results in slight performance gain
- High Efficiency Mode : All particles originate from `Y Bound` from center with momentum of the main particle pointing inwards
- Back to Back Dual Particle Events : Secondary Particle has momentum direction in opposite direction to main particle
- Simulation Timer : For debugging, times how long each simulation takes to run.

### Particle Specification
Up to 2 particles per event type
- Name is arbitrary for labeling purposes
- Specify properties in following order
    - Particle Type (ex. Proton, Alpha, p, a, 2212, etc)
    - Particle Energy (keV)
    - (optional) Energy Uncertainty +/- (keV)
- second particle specified in same order
- please don't use PDGID specification for events with only one uncertain energy.


# Manual parameter specification
TODO Later
