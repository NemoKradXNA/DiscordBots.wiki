# Commands Appendix

## General Help
### ~Help
This command will list the module help commands.

#### Alias: ~help, ~h, ~hlp, ~info, ~information ~?

### ~Commands
This command will list ALL commands found in all bot modules.

#### Alias: ~commands, ~cmds

## Traveller Map API
### ~TravellerMap
This command will list all Traveller Map commands.

#### Alias: ~travellermap, ~tm, ~map

### ~Sector
#### Parameters <sector>
This command will use the following travellermap.com API

[https://travellermap.com/data/sector](https://travellermap.com/data/sector)

It will replace 'sector' in that URL with the <sector> you pass it. Returning the sectors title, coords, known names, a sub sector list, allegiances, and the number of worlds it has.

#### Examples:-
~sector spin
~sector core
~sector reft

#### Alias: ~sector

### ~Sector-Worlds
#### Parameters <sector>
This command will use the following travellermap.com API

[https://travellermap.com/data/sector](https://travellermap.com/data/sector)

It will replace 'sector' in that URL with the <sector> you pass it. Returning world details for each of the worlds in that sector. The details are world name, hex, UWP, Zone.

#### Examples:-
~sector spin
~sector core
~sector reft

#### Alias: ~sector-worlds

## RPG Related