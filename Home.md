Welcome to the Foxhole Artillery Overlay (Project BARB) wiki!

The purpose of this tool is to replace the existing, generic, artillery calculators out there with an always accessible tool that utilizes the available game map by overlaying on top of it (like a 2 layer cake) yet still allowing you to play Foxhole underneath via transparency. 

**It does not interact with the Foxhole game client in any way except through you, the player, via mouse.**
There are no hacks, no back doors, and no black magic (except the win32 api calls for the transparency functionality).

This overlay allows players to accurately use the map terrain markings, intel, map posts, and their own position in determining initial firing solutions. **It does not replace the spotter, but acts as a supporting tool for gun crews.** It works across whole maps as well.

This tool is not for precision fire, but replaces the repetitive task of copying azimuths and distances by hand to get those initial rounds into the spotters field of view where they can then walk them in. This workflow has been tested and it is accurate.


_How it Works:_

The tool measures pixel distances and azimuth between the gun and target markers with high school trigonometry. Setting the scale tool size via 
the slider bar tells the overlay how many pixels equals 1 in-game meter then it converts those distances. If you choose to, wind offsets are 
lastly applied and the solution adjusted so after accounting for wind, your rounds will still land on/near the target marker.