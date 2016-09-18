## Information about SpectateMode.as
First Created: August 29th, 2016  
Last Updated: September 16th, 2016  
Current Status: Stable.  
Works with the 1316415 Build of Sven Co-Op.  
Thank you to all those who have assisted me with this plugin!   
###[Download Link of the Last Stable version of Plugin](https://github.com/MrOats/AngelScript_SC_Plugins/releases/tag/SM_v2.1)  
##Installation Instructions
Copy 'SpectateMode.as' to 'svencoop\scripts\plugins'. And add this to 'default_plugins.txt':
```
    "plugin"
    {
        "name" "SpectateMode"
        "script" "SpectateMode"
    }
```

##Documentation  
Puts player into a "Spectate Mode", meaning they can just watch the game and not be forced back into the game.
If spectate mode is on, then it will do the above. If spectate mode is off, it will undo the spectate on command and await next respawn scenario.

Chat Commands:
* spectate on  - Put Player into Spectate Mode.
* spectate off  - Put Player back in the game when next spawn is available.

Configs:  
Look in the config section at the top of the plugin.  

* "adminOnly" - Enables whether or not that ONLY players with the Admin or Owner icon can use the plugin.   

##To Do List:
None for now!

***

IGNORE BELOW-
Chat Commands:
* !spectate [on/off] - Public ClientSay, will show in chat.
* /spectate [on/off] - Private ClientSay, will not show up in chat.

Console Commands:
* as_command .spectate [on/off]