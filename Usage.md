Config.init format
==================
- first three are simulation box dimensions
- next 11 variables are required by the SC program to define a particle:
- x y z dirX dirY dirZ patchX patchY patchZ switched moltype
- meaning:
- [position vector]   [orientation of particle]   [orientation of patch]   [0 or 1 indicating switched particle]   [molecular type]
- Example file:

    `10 10  10`

    `4 5 5   1 0 0  0 1 0  0 0`

    `6 5 5   1 0 0  0 1 0  0 0`

    `8 5 5   1 0 0  0 1 0  0 0`

- NOTE: The older SC program required only 10 variables and this is still suported, the 11th variable is only required for the correct visualization of grand canonical simulation
- NOTE: You are not required to specify the molType(11th variable), the information about molecular types is loaded from top.init