# Console Commands

All KleinWorks Machinima specific console commands start with `KW_`, so you can see all of them by typing KW_ into the console.

#### `kw_entrec_record`
	Start/stops an EntRec recording, can be set to either 1 or 0. 1 starts a recording, 0 ends a recording.
	
	If supplied no arguments, will act like a toggle (if set to 0, sets itself to 1, and vice versa).

### `kw_entrec_record_until`
	Allows you to set how long an EntRec recording can last before automatically stopping. Value is in ticks, I.E if set to 30 then all EntRec recordings will automatically stop after recording 30 ticks.
	Disabled if set to a value below 1, and is set to 0 be default.

### `kw_entrec_select`
	For selecting entities to record in-game.
	
	If passed no arguments, will try to select any entity under the Player's crosshair for recording.
	If passed a name or targetname as an argument, will try to select any entity matching that name or that the supplied targetname points to, for example:
	If 'trashcan' is passed as an argument, will try to find any entity named 'trashcan' to select for recording.
	If the targetname '!player' is passed as an argument, will try to select the Player for recording.

### `kw_entrec_deselect`
	For deselecting entities from recording while in-game, works similarly to 'kw_entrec_select'
	
	If passed no arguments, will try to deselect any entity under the Player's crosshair for recording. If passed a name as an argument, will try to deselect any entity matching that name in the list of currently selected entities. Does not work with targetnames, unlike 'kw_entrec_select'.
	
	Can also deselect entites by the entity's index (or position) in the selected entities list if passed a number as an argument instead of a name, for example: 
	If there are 3 entities selected for recording, using 'kw_entrec_deselect 0' will deselect the first entity in the list of selected entities.
	
	The names and the indexes of entites selected for recording can be displayed using the 'kw_entrec_print' command.
	
	Destroying an entity (killing/deleting it in-game or changing maps) automatically deselects that entity from EntRec recording selection.

### `kw_entrec_print`
	Prints the names and the indexes of all currently selected entities in the console.

### `kw_entrec_deselect_all`
	Deselects all currently selected entities from recording.

### `kw_entrec_message_dropout_tolerance`
	(DEV DEBUG COMMAND) For setting how many ticks a recording can go on for without a response from a peer before EntRec assumes the peer has dropped out.
	Disabled if set to -1, and is set to -1 by default.

### `kw_entrec_reset_sockets`
	Resets EntRec's messaging system entirely, forceably stopping any ongoing recording.
	Useful for fixing EntRec if it starts bugging out or refuses to start or stop a recording instead of restarting the game entirely.

	Use this if EntRec starts bugging out, it will usually fix the issue.

### `entrec_debug_controlpanel`
	Currently unimplemented, shows the 'entrec control panel'. Currently unused and not very useful, will probably be worked on eventually.

### `entrec_showcontrolpanel`
	Currently unimplemented, toggles the 'entrec control panel'. Currently unused and not very useful, will probably be worked on eventually.