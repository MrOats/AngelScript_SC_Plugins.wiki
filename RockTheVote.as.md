## Information about RockTheVote.as
First Created: November 27th, 2016  
Last Updated: April 9th, 2017  
Current Status: Stable, might contain bugs and definitely adding features.  
Works with the 5188 (v5.10) Build of Sven Co-Op.  
Thank you to all those who have assisted me with this plugin!   
### [Download Link of the Last Stable version of Plugin](https://github.com/MrOats/AngelScript_SC_Plugins/releases/tag/RTV_v1.0)  
## Installation Instructions
Copy 'RockTheVote.as' to 'svencoop\scripts\plugins'. And add this to 'default_plugins.txt':
```
    "plugin"
    {
        "name" "RockTheVote"
        "script" "RockTheVote"
    }
```

## Documentation  
A nomination-based vote system that allows players to vote on a new map to play on. Typically players 

Console Commands:
* `.rtv` - Toggles your Spectate status. Just say it again to get off of it.
* `.nominate [map name]` - Toggles your Spectate status. Just say it again to get off of it.

Configs:  
Configurations will be added over time.  
Placeholder for CVars-  
* SecondsUntilVote - How long after map change until players can say RTV
* MapList - Path to the list of maps you want to use
* WhenToChange - When to change maps (immediately, after one minute, after timelimit is over if there is one)
* MaxMapsToVote - Decides how many maps can be nominated and voted for later.
* VotingPeriodTime - How many seconds will voting period last?


## To Do List
* Add above CVars
* Add admin command that forces a vote with specified maps or just default procedure.
