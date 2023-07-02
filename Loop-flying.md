# Commits
https://github.com/ArduPilot/ardupilot/commit/5c1e4776a3753b01634bfd3cebd36edae070902e

# How to Use
## Linux console
`cd ardupilot/ArduCopter`

`mkdir scripts`

`cp ../libraries/AP_Scripting/examples/copter-fly-loop.lua scripts/`

`sim_vehicle.py --console`

## Mavproxy console
`param set SCR_ENABLE 1`

Reboot sim_vehicle.py

`script commands/graph`

`script commands/arm`

# Flight Sequence