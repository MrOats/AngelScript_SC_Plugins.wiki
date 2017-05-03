## Information about RockTheVote.as
First Created: November 27th, 2016  
Last Updated: April 29th, 2017  
Current Status: Stable, might contain bugs and definitely adding features.  
Works with the 5517 (v5.12) Build of Sven Co-Op.  
Thank you to all those who have assisted me with this plugin!   
### [Download Link of the Last Stable version of Plugin](https://github.com/MrOats/AngelScript_SC_Plugins/releases/tag/RTV_v2.1)  
## Installation Instructions
Copy 'RockTheVote.as' to 'svencoop\scripts\plugins'. And add this to 'default_plugins.txt':
```
    "plugin"
    {
        "name" "RockTheVote"
        "script" "RockTheVote"
        "concommandns" "rtv"
    }
```
Add this to 'server.cfg'
```
// RTV Plugin Global Configuration
as_command rtv.secondsUntilVote 120
as_command rtv.szMapListPath "mapcycle.txt"
as_command rtv.iChangeWhen 0
as_command rtv.iMaxMaps 9
as_command rtv.secondsToVote 25
as_command rtv.iPercentReq 66
as_command rtv.iChooseEnding 1
```

## Documentation  
A nomination-based vote system that allows players to vote on a new map to play on. Typically players will nominate a map, then issue the RTV command until enough players have committed the RTV command. Once enough players say RTV in console, then voting begins. Voting will restart if there are ties with the maps that have tied.

Console Commands:
* `.rtv` - Adds a vote to change maps until enough players have voted.
* `.nominate [map name]` - If a map isn't specified, a menu will display for the player to pick a map to nominate. One map per player, until MaxMapsToVote.

## Configs:  
There are 7 Variables you can manipulate, you have to go to console and type `as_command rtv.cvarhere value`.  
**Add the below defaults to your "server.cfg" file if you haven't already.**

You can use a .cfg file to give a map unique settings for the plugin.  
Just navigate to the folder of the map, and find/create a file named `mapname.cfg` and input any of these
```
as_command rtv.secondsUntilVote 120
as_command rtv.szMapListPath "mapcycle.txt"
as_command rtv.iChangeWhen 0
as_command rtv.iMaxMaps 9
as_command rtv.secondsToVote 25
as_command rtv.iPercentReq 66
as_command rtv.iChooseEnding 1
```
Adjust values above as needed. 
**If a .cfg file is not found for the map, then it will assume the values you put in server.cfg**


CVar Help:
```
secondsUntilVote - (0 - N) Delay in seconds before players can RTV after map has started
szMapListPath - Path to the list of maps you want to use. Place list under a folder inside svencoop/scripts/plugins, and change this CVar to "scripts/plugins/myfolder/mylist.txt", where myfolder is the folder your made, and mylist.txt being any file.
iChangeWhen - When to change maps post-vote: <0 for end of map, 0 for immediate change, >0 for seconds until change. If using <0, put a number for the amount of seconds until change in case the map has an infinite time left.
iMaxMaps - (1 - However many maps in your list, please be careful to adhere to the amount of maps in your list) Decides how many maps can be nominated and voted for later.
secondsToVote - (1 - N) How long can players vote for a map before a map is chosen
iPercentReq - (1-100), percent of players required to RTV before voting happens
iChooseEnding - (1, 2, 3) Set to 1 to revote when a tie happens, 2 to choose randomly amongst the ties, 3 to await RTV again
```

## To Do List
* Add admin command that forces a vote with specified maps or just default procedure.
* Add Sounds based on status (i.e. Countdown, voting starts..).
* Add ability for admin to force nominate a map.
