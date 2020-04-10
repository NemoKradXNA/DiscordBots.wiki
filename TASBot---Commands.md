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

### ~subsector
#### Parameters <sector> <subsector>
This command will use the following travellermap.com API

[https://travellermap.com/data/sector/subsector](https://travellermap.com/data/sector/subsector)

It will replace 'sector' in that URL with the <sector> and 'subsector' with the <subsector> you pass it. 
Returning world details for each of the worlds in that sector. 
The details are world name, hex, UWP, Remarks, Ix, Ex, Cx, N, B, Z, PGB, W, A, Stellar.

#### Examples:-
~sector spin regina
~sector core core
~sector reft usher

#### Alias: ~subsector

## RPG Related