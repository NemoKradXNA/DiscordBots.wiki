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

### ~Subsector
#### Parameters <sector> <subsector>
This command will use the following travellermap.com API

[https://travellermap.com/data/sector/subsector](https://travellermap.com/data/sector/subsector)

It will replace 'sector' in that URL with the <sector> and 'subsector' with the <subsector> you pass it. 
Returning world details for each of the worlds in that sector. 
The details are world name, hex, UWP, Remarks, Ix, Ex, Cx, N, B, Z, PGB, W, A, Stellar.

#### Examples:-
~subsector spin regina
~subsector core core
~subsector reft usher

#### Alias: ~subsector

### ~Sector-Map
#### Parameters <sector>
This command will use the following travellermap.com API

[https://travellermap.com/data/sector/image](https://travellermap.com/data/sector/image)

It will replace 'sector' in that URL with the <sector> you pass it. 
Returning an image of that sector.

#### Examples:-
~sector-map spin
~sector-map core
~sector-map reft

#### Alias: ~sector-map

### ~Sector-Quad-Map
#### Parameters <sector> <quadrant>
This command will use the following travellermap.com API

[https://travellermap.com/data/sector/quadrant/image](https://travellermap.com/data/sector/quadrant/image)

It will replace 'sector' and 'quadrant' in that URL with the <sector> and <quadrant> you pass it. 
Returning an image of that sector quadrant.

#### Examples:-
~sector-quad-map spin
~sector-quad-map core
~sector-quad-map reft

#### Alias: ~sector-quad-map

### ~Subsector-Map
#### Parameters <sector> <subsector>
This command will use the following travellermap.com API

[https://travellermap.com/data/sector/subsector/image](https://travellermap.com/data/sector/subsector/image)

It will replace 'sector' and 'subsector' in that URL with the <sector> and <subsector> you pass it. 
Returning an image of that subsector.

#### Examples:-
~subsector-map spin regina
~subsector-quad-map core core 
~subsector-quad-map reft usher

#### Alias: ~subsector-map

### ~Sector-Booklet
#### Parameters <sector>
This command will use the following travellermap.com API

[https://travellermap.com/data/sector/booklet](https://travellermap.com/data/sector/booklet)

It will replace 'sector' and 'subsector' in that URL with the <sector> you pass it. 
Returning booklet for that sector.

#### Examples:-
~sector-booklet spin
~sector-booklet core
~sector-booklet reft

#### Alias: ~sector-booklet

### ~World-Hex
#### Parameters <sector> <hex> (optional)<verbose>
This command will use the following travellermap.com API

[https://travellermap.com/data/sector/hex](https://travellermap.com/data/sector/hex)

It will replace 'sector' and 'hex' in that URL with the <sector> and <hex> you pass it.
Returning minimal world data: Sector - Hex, Name, UWP - Zone

If you pass 'true' for <verbose> then you will get all the world data.


#### Examples:-
~world-hex spin 1910
~world-hex core 2118
~world-hex reft 0313

#### Alias: ~world-hex

### ~World-Jump
#### Parameters <sector> <hex> <range> (optional)<verbose>
This command will use the following travellermap.com API

[https://travellermap.com/data/sector/hex/jump/range](https://travellermap.com/data/sector/hex/jump/range)

It will replace 'sector', 'hex' and 'range' in that URL with the <sector>, <hex> and <range> you pass it.
Returning minimal world data of worlds with the given <range>: Sector - Hex, Name, UWP - Zone

If you pass 'true' for <verbose> then you will get all the world data.


#### Examples:-
~world-jump spin 1910 4
~world-jump core 2118 4
~world-jump reft 0313 4

#### Alias: ~world-jump

### ~World-Jump-Map
#### Parameters <sector> <hex> <range>
This command will use the following travellermap.com API

[https://travellermap.com/data/sector/hex/jump/range/image](https://travellermap.com/data/sector/hex/jump/range/image)

It will replace 'sector', 'hex' and 'range' in that URL with the <sector>, <hex> and <range> you pass it.
Returning an image of the hex's in the given <range> of <sector> <hex>


#### Examples:-
~world-jump-map spin 1910 4
~world-jump-map core 2118 4
~world-jump-map reft 0313 4

#### Alias: ~world-jump-map, ~wjm

### ~World-Sheet
#### Parameters <sector> <hex>
This command will use the following travellermap.com API

[https://travellermap.com/data/sector/hex/sheet](https://travellermap.com/data/sector/hex/sheet)

It will replace 'sector'and 'hex' in that URL with the <sector> and <hex> you pass it.
Returning a sheet for the world.


#### Examples:-
~world-sheet spin 1910
~world-sheet core 2118
~world-sheet reft 0313

#### Alias: ~world-sheet 

## RPG Related