# Hammer Entities

All of the Hammer Entities unique to KleinWorks Machinima. To use these entities in Hammer you have to add the `kleinworks.fgd` file to Hammer's 'Game Data Files' list, found in Tools->Options in Hammer.


### `entrec_interface`

A point entity that acts as a way to control EntRec using Hammer's I/O system.

#### Inputs:

##### `AddEntToRecording`
Takes an entity's name or a [targetname](https://developer.valvesoftware.com/wiki/Targetname) as a parameter, adding the entity specified to EntRec selection.
Example: To make an entity add itself to EntRec selection, give that entity an output that fires AddEntToRecording with '!caller' as the parameter.

##### `StartRecording`
Starts an EntRec recording upon firing (sets 'kw_entrec_record' to 1)

##### `StopRecording`
Stops an EntRec recording upon firing (sets 'kw_entrec_record' to 0)