# Versus
Versus is a 1v1 dueling plugin for everyone. With arena creation, kits, and in-depth style customization, Versus aims to simplify the dueling experience and reduce clutter for both players and server owners.

## Commands:
### /arena
* **/arena create <arenaname>** Initiates the arena creation process.
* **/arena edit <arenaname>** Opens a menu to editing an existing arena, revealing all /arena set prompts available.
* **/arena visit <arenaname>** Teleport to an existing arena.
* **/arena savekit <name>** Saves a kit to kits.yml with a given name.
* **/arena deletekit <name>** Deletes kit of a given name.
* **/arena set <arenaname> <setting_name>** Sets an arena property to your current location
* **/arena loadkit <name>** Loads a kit into the player's inventory.
* **/arena list** Sends a list of all arenas and their locations.

### /duel
* **/duel <player>** Sends a duel request to <player> or accepts a player's request to duel if they've requested you already.
* **/duel deny <player>** Denies a request to duel from <player>. 
* **/duel accept** Accepts the most recent duel request.

### /spectate
* **/spectate <player>** Spectate <player>'s current duel.