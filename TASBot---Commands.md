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
#### Parameters &lt;sector&gt;
This command will use the following travellermap.com API

[https://travellermap.com/data/sector](https://travellermap.com/data/sector)

It will replace 'sector' in that URL with the &ltsector&gt you pass it. Returning the sectors title, coords, known names, a sub sector list, allegiances, and the number of worlds it has.

#### Examples:-
~sector spin<br>
~sector core<br>
~sector reft<br>

#### Alias: ~sector

### ~Sector-Worlds
#### Parameters &lt;sector&gt
This command will use the following travellermap.com API

[https://travellermap.com/data/sector](https://travellermap.com/data/sector)

It will replace 'sector' in that URL with the &lt;sector&gt; you pass it. Returning world details for each of the worlds in that sector. The details are world name, hex, UWP, Zone.

#### Examples:-
~sector spin<br>
~sector core<br>
~sector reft<br>

#### Alias: ~sector-worlds

### ~Subsector
#### Parameters &lt;sector&gt; &lt;subsector&gt;
This command will use the following travellermap.com API

[https://travellermap.com/data/sector/subsector](https://travellermap.com/data/sector/subsector)

It will replace 'sector' in that URL with the &lt;sector&gt; and 'subsector' with the &lt;subsector&gt; you pass it. 
Returning world details for each of the worlds in that sector. 
The details are world name, hex, UWP, Remarks, Ix, Ex, Cx, N, B, Z, PGB, W, A, Stellar.

#### Examples:-
~subsector spin regina<br>
~subsector core core<br>
~subsector reft usher<br>

#### Alias: ~subsector

### ~Sector-Map
#### Parameters &lt;sector&gt;
This command will use the following travellermap.com API

[https://travellermap.com/data/sector/image](https://travellermap.com/data/sector/image)

It will replace 'sector' in that URL with the &lt;sector&gt; you pass it. 
Returning an image of that sector.

#### Examples:-
~sector-map spin<br>
~sector-map core<br>
~sector-map reft<br>

#### Alias: ~sector-map

### ~Sector-Quad-Map
#### Parameters &lt;sector&gt; &lt;quadrant&gt;
This command will use the following travellermap.com API

[https://travellermap.com/data/sector/quadrant/image](https://travellermap.com/data/sector/quadrant/image)

It will replace 'sector' and 'quadrant' in that URL with the &lt;sector&gt; and &lt;quadrant&gt; you pass it. 
Returning an image of that sector quadrant.

#### Examples:-
~sector-quad-map spin<br>
~sector-quad-map core<br>
~sector-quad-map reft<br>

#### Alias: ~sector-quad-map

### ~Subsector-Map
#### Parameters &lt;sector&gt; &lt;subsector&gt;
This command will use the following travellermap.com API

[https://travellermap.com/data/sector/subsector/image](https://travellermap.com/data/sector/subsector/image)

It will replace 'sector' and 'subsector' in that URL with the &lt;sector&gt; and &lt;subsector&gt; you pass it. 
Returning an image of that subsector.

#### Examples:-
~subsector-map spin regina<br>
~subsector-quad-map core core <br>
~subsector-quad-map reft usher<br>

#### Alias: ~subsector-map

### ~Sector-Booklet
#### Parameters &lt;sector&gt;
This command will use the following travellermap.com API

[https://travellermap.com/data/sector/booklet](https://travellermap.com/data/sector/booklet)

It will replace 'sector' and 'subsector' in that URL with the &lt;sector&gt; you pass it. 
Returning booklet for that sector.

#### Examples:-
~sector-booklet spin<br>
~sector-booklet core<br>
~sector-booklet reft<br>

#### Alias: ~sector-booklet

### ~World-Hex
#### Parameters &lt;sector&gt; &lt;hex&gt; (optional)<verbose>
This command will use the following travellermap.com API

[https://travellermap.com/data/sector/hex](https://travellermap.com/data/sector/hex)

It will replace 'sector' and 'hex' in that URL with the &lt;sector&gt; and &lt;hex&gt; you pass it.
Returning minimal world data: Sector - Hex, Name, UWP - Zone

If you pass 'true' for <verbose> then you will get all the world data.


#### Examples:-
~world-hex spin 1910<br>
~world-hex core 2118<br>
~world-hex reft 0313<br>

#### Alias: ~world-hex

### ~World-Jump
#### Parameters &lt;sector&gt; &lt;hex&gt; &lt;range&gt; (optional)<verbose>
This command will use the following travellermap.com API

[https://travellermap.com/data/sector/hex/jump/range](https://travellermap.com/data/sector/hex/jump/range)

It will replace 'sector', 'hex' and 'range' in that URL with the &lt;sector&gt;, &lt;hex&gt; and &lt;range&gt; you pass it.
Returning minimal world data of worlds with the given <range>: Sector - Hex, Name, UWP - Zone

If you pass 'true' for <verbose> then you will get all the world data.


#### Examples:-
~world-jump spin 1910 4<br>
~world-jump core 2118 4<br>
~world-jump reft 0313 4<br>

#### Alias: ~world-jump

### ~World-Jump-Map
#### Parameters &lt;sector&gt; &lt;hex&gt; &lt;range&gt;
This command will use the following travellermap.com API

[https://travellermap.com/data/sector/hex/jump/range/image](https://travellermap.com/data/sector/hex/jump/range/image)

It will replace 'sector', 'hex' and 'range' in that URL with the &lt;sector&gt;, &lt;hex&gt; and &lt;range&gt; you pass it.
Returning an image of the hex's in the given &lt;range&gt; of &lt;sector&gt; &lt;hex&gt;


#### Examples:-
~world-jump-map spin 1910 4<br>
~world-jump-map core 2118 4<br>
~world-jump-map reft 0313 4<br>

#### Alias: ~world-jump-map, ~wjm

### ~World-Sheet
#### Parameters &lt;sector&gt; &lt;hex&gt;
This command will use the following travellermap.com API

[https://travellermap.com/data/sector/hex/sheet](https://travellermap.com/data/sector/hex/sheet)

It will replace 'sector'and 'hex' in that URL with the &lt;sector&gt; and &lt;hex&gt; you pass it.
Returning a sheet for the world.


#### Examples:-
~world-sheet spin 1910<br>
~world-sheet core 2118<br>
~world-sheet reft 0313<br>

#### Alias: ~world-sheet 

## RPG Related
### ~RPG-Commands
This command will show you all the available RPG related commands.

#### Examples:-
~rpg-commands

#### Alias: ~rpg-commands, ~rpg-cmds 

### ~Check
#### Parameters (optional)boon (optional)bane (optional)&lt;skill&gt; (optional)&lt;characteristic&gt; (optional)V &lt;difficulty&gt; (optional)&lt;+/-DM&gt;

This command will roll 2D6, if you specify any of the optional parameters, then the following will occur.

##### boon
One of the lowest dice rolled will be ignored.
##### bane
One of the highest dice rolled will be ignored.
##### &lt;skill&gt;
If you have a character in use (see ~use-character) then the given &lt;skill&gt; will be located on that character sheet and be applied as a DM.
##### &lt;characteristic&gt;
If you have a character in use (see ~use-character) then the given &lt;characteristic&gt;'s DM will be applied.
##### V &lt;difficulty&gt;
This will give you the result of the roll based on a difficulty.
###### Difficulties
* Simple +6
* Easy +4
* Routine +2
* Average +/-0
* difficult -2
* VeryDifficult -4
* Formidable -6

##### &lt;+/-DM&gt;
You can apply a further DM, but just using + or - then the value, so an extra DM of +2 would simply be +2

#### Examples:-
~check<br>
~check +2<br>
~check boon<br>
~check bane<br>
~check admin<br>
~check int<br>
~check v easy<br>
~check boon admin int +2 v easy<br>

#### Alias: ~check, ~chk

### ~Roll
#### Parameters <dice> (optional)boon (optional)bane (optional)&lt;+/-DM&gt;

This command will roll any number of any type of dice.
##### Valid Dice
###### Coin
Gives a value in the range of 0 or 1
###### D4
Gives a value in the range of 1 to 4
###### D6
Gives a value in the range of 1 to 6
###### D8
Gives a value in the range of 1 to 8
###### D10
Gives a value in the range of 1 to 10
###### D12
Gives a value in the range of 1 to 12
###### D20
Gives a value in the range of 1 to 20
###### D100
Gives a value in the range of 1 to 100

All optional modifiers work exactly the same as ~check

#### Examples:-
~roll 2D6<br>
~roll 1D4 3D6 1D10<br>
~roll 1D100 +10<br>
~roll 3D8 2D12 +1<br>

#### Alias: ~roll, ~dice