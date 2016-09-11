## Information about PlayerRegen.as
First Created: September 1st, 2016  
Last Updated: September 11th, 2016  
Current Status: Stable. New features to be added.  
Works with the 1316415 Build of Sven Co-Op.  
###[Download Link of the Last Stable version of Plugin](https://github.com/MrOats/AngelScript_SC_Plugins/releases/tag/PR_v1.0)

##Installation Instructions
Copy 'PlayerRegen.as' to 'svencoop\scripts\plugins'. And add this to 'default_plugins.txt':
```
    "plugin"
    {
        "name" "PlayerRegen"
        "script" "PlayerRegen"
    }
```

##Documentation  
Right now you can only change the delay for each individual timer, the amount of HP or AP given, and if the timer is enabled for HP or AP.

You can change this configuration inside the source file just inside the `//Config` section.

##To Do List
- Let users configurate the plugin through a .cfg file
- Manually Override current values through as_command
- Add a "VIP" list
- Ability to use a .cfg file to set values based on map 
- Set Max HP/AP