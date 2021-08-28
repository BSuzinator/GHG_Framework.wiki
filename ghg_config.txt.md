The ghg_config.txt file dictates how many of the functions in the framework operate.

![](https://ghg.suznetworks.com/images/wiki/ghgConfigImage.png)

# Deploy
`deployType` dictates how the vehicles will be deployed.
Accepted types include `iLALO`, `iHALO`, `LALO`, `HALO`, `SURFACE`, or `none`.
`iLALO` and `iHALO` will teleport groups of players to the selected position, with LALO being 300m in the air, and HALO being 1000m in the air, spawning a parachute when they get close to the ground.
`HALO` and `LALO` teleports the vehicles of the players instead.
`SURFACE` will teleport players to the selected position at surface level, with no parachute.
`none` will exit the script and stop error messages.

`deployRange` is the radius around the respawn marker for a given side they can deploy from.
The lower the number, the closer you have to be to the marker.

# DSM
`dsmFiles` is the count of how many files are in a download. The more files, the longer a download will take.
Leave blank to stop the script.

# Road Check
`roadCheck` is set to "true" or "false", defaulting to false if there is an error.
It checks if there are roads within ~50m of the player's vehicle, and if none are found, damages the tires incrementally. 

# Player Factions
Each side of players is defined independently.
As of writing, we offer usArmy, usArmySF, usMC, russian, or serbian loadouts.

### Player Camo
Varies based on faction. List of accepted types are in the file.