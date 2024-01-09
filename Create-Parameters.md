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

***

## Manual Parameter file generation
### Essential Values:
- Sim : simulation name, output h5 will be named this
- Status : status of the simulation, set to 0 to queue. will automatically change as processed.
    - 0 : Unprocessed
    - 1 : Simulating
    - 2 : Completed H5 file
    - 3 : Completed PNGs
    - 4 : Completed GIF
    - 5 : Processed in tuning (deprecated)
    - -1 : Error (deprecated)
- P0 : main particle type (use name or abbreviation of particle, or pdgid number)
- E0 : energy (in keV) of main particle
- P1 : secondary particle type (add '-' before to specify 180° relative angle with P0)
- E1 : secondary particle energy, set to `0` for no secondary particle

### Optional Parameters
- N : number of events to simulate per h5, default int 100
- Threshold : pad theshold, default int 20
- Seed : random seed for simulation, default 0. Set 0 for random, other integer for specified seed
- Xb : x bounds for origin of event, default 2
    - Set to 99 to artificially raise detector efficiency by placing event origins on opposite side of detector from their direction of travel.
- Yb: y bounds for origin of event, default 2
    - controls origin radius if Xb = 99
- Zb1 : lower z bound for origin of event, default 10
- Zb2 : upper z bound for origin of event, default 40
- CD : Charge Dispersion adjacent pads, default int 2 (rundigi_sim_CD instance)
    - Add 'a' after number to use approximation function for slight performance improvement
- CDH : Charge Dispersion adjacent pads (header version), defaults to CD if that is specified, or 2 if not
- MediumGas : Gas medium inside detector, default is 'GADGET_5IsoAr_800'
    - Can specify any compositions (including custom ones) in simInput/templates/media.geo
- ANY PARAMETER LOCATED IN GADGET.sim.par, see simInput/templates for default values

***

If the resulting origin distribution from the Efficiency fix is undesirable for your application, you can use [Image Augmentation](https://github.com/Jaros24/GADGET2/wiki/Image-Augmentation) to fix