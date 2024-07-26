An outline of everything EntRec provides in Blender.


## `EntRec Control Panel`

A panel that has most of EntRec's controls inside. Located in the drag-out toolbar on the right side of the 3d viewport.

### `Start Recording`
Doesn't actually 'start' a recording, rather starts 'listening' for incoming recordings from KleinWorks Machinima. Must be enabled for any EntRec recordings to be recieved.

If left on, the act of 'listening' for incoming recordings lags Blender, so it is recommended that you stop recording whenever you're not recording anything.

### `Stop Recording`
The opposite of 'Start Recording', stops listening for any incoming recordings.
Does not stop any ongoing recordings.

### `Models Filepath`
A path to a folder containing Half-Life's Models and Materials. Models and Materials must be extracted using GCFScape, as it doesn't work with .VPK files.

This must be set before starting an EntRec recording.

### `Receiving Data Panel`
Shows all of the entities that EntRec is recording, aswell as their name, entity type, and model filepath.
	
Whenever an EntRec recording is received, this list will be populated with the entities selected, and EntRec will create new Blender objects to apply animation data to. Technically, the entities in this list are not the Blender objects created, instead they represent the Blender object's association with incoming animation data. So if the entities in this list are deleted, the Blender objects that were created become dissociated with any incoming animation data.

EntRec recordings override each-other if entities on this list aren't deleted between recordings. Deleting entities off of this list will cause EntRec to create new Blender objects to apply incoming animation data to.

### `Delete Selected Entity`
Removes the entity selected from EntRec recording. Does not delete any Blender objects.

### `Delete All Entities`
Removes all entities from EntRec recording. The same as 'Delete Selected Entity' except it removes every entity in the list.