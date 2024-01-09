# -t [ Tuning Mode ]
Enables Tuning Mode, incompatible with `-v` and `-d`

See [Tuning Mode](https://github.com/Jaros24/GADGET2/wiki/Tuning-Mode) for more info
# -v [ Parameter Variation ]
Launches varied parameter creation script

See [Create Parameters](https://github.com/Jaros24/GADGET2/wiki/Create-Parameters) for more info
# -m [ Multi-Sim Quantity ]
Manually choose how many instances of ATTPCROOT to run, default value is 4.
Range anywhere from 1 to 10
(haven't tested higher but there are diminishing returns in performance at high values)
# -c [ Clear Output ]
Deletes all files in `Output/` directory prior to running simulations
# -p [ Premade Files ]
Indicates to both tuning and parameter creation that a valid input file already exists in main directory, skips user interactions
**Warning:** Doesn't check for validity of file, use with caution
# -a [ Reset Simulators ]
Deletes all simulator files in `.sims/` directory, forces a re-download and rebuild of ATTPCROOT
# -d [ Backup Parameters ]
Creates backup of parameter file before running them, resets at end of simulations
useful for debugging or testing parameter sets to quickly rerun datasets without manually setting statuses
# -k [ Kill Running Simulators ]
Stops all running simulators, use in case of crashes to stop background processes if they don't automatically
# -h [Display Help Message ]
Prints message similar to this page in terminal and stops the script, can be used in conjunction with `-c` or `-a` to clear directories without running new simulations.