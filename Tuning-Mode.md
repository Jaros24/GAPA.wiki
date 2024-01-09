# Targets
The real events that the tuning is trying to reproduce.
List the shorthand event type, and directory of images for each target type in `/Analysis/real_dirs.csv`

# Tuning Log
`tuning_log.json` displays all of the hyper-parameters related to the tuning, as well as the measured target attributes and best fit tuning parameters. values in this file can be adjusted during the tuning to optimize the process to one's liking.

## Tuning Log Guide:
- VarParameters : Parameters to be changed via tuning, and their current best guess value
- FixedParameters : Parameters that are specified at a specific value, not changed by tuning
- N : Number of events per simulation
- BestN : Quantity of simulations to use to determine 'best fit' parameter values
- VarRange : Amount to vary each parameter by while searching for minima, keep less than 1
- IntParams : List of parameters that need to be integers
- Weights : How much each attribute should be weighted for scoring algorithm
- MaxIterations : How many simulations to run before stopping
- TuningParticles : List of particles taken from `real_dirs.csv` that are being simulated


# Attributes

Measured properties of each image, `AttributesLog.csv` stores average values for each simulation.

## Current list of image attributes:
- Energy = height of energy bar, scale maximum is 3000 keV
- Length = Scaled square root sum of TrackLength and TraceWidth
- Width = NumPads / TrackLength
- NumPads = Number of pads triggered on padplane
- MaxPad = energy scaled highest energy pad
- MinPad = energy scaled lowest energy pad
- AvgPad = Energy / NumPads
- NumNoise = number of pads with no neighbors, used to clean real data
- TraceWidth = Width of trace in pixels
- TraceMax = Energy scaled highest point on trace
- TraceAvg = Energy / TraceWidth
- TracePeaks = Number of local maxima on Trace
- TrackLength - diagonal of smallest box that contains all triggered pads
- TrackPeaks = Number of Pads with energy higher than all neighbors