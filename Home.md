ActiveTime - Developed by Simon_Flash (mcsimonflash@gmail.com)  
Current Version: 1.2.0  
Status: Active -> New features and updates are in development  

***

## Reference Links

[Sponge Thread](https://forums.spongepowered.org/t/activetime-hourglass-flowing-sand-the-simple-playtime-logger/18757)  
[GitHub](https://github.com/SimonFlash/ActiveTime)  
[Downloads](https://github.com/SimonFlash/ActiveTime/releases)  
[Support Discord](https://discordapp.com/invite/4wayq37)  

***

## Description

ActiveTime is a simple playtime logger that keeps track of a players activity while on your server. Here's just a few of the things that ActiveTime is capable of:

* Logs players activetime based on permission
* Keeps an overall log **and** daily logs
* Allows Milestones to be created for time-based rewards
* Runs nearly all operations async, saving precious server resources

***

## Nucleus Integration
If [Nucleus](http://nucleuspowered.org) is installed, ActiveTime will also:
* Filter out a players activetime from afktime
* Stores **both** activetime and afktime statistics
* Enables Nucleus Tokens `{{activetime}}` and `{{afktime}}`

***

## Installation
To install ActiveTime, simply upload the latest version (link above) into your mods directory and you're good to go! ActiveTime will automatically start tracking players with the permission `activetime.log.base`.

The command `/atime check [user]` will check the sender's time or `[user]`'s time, if included. The permission `activetime.check.base` is required for this command, while `activetime.check.other` is required to check another player's time.

## Updates
In future updates, ActiveTime will be able to:

* Display a rank of the most active players on the server
* Perform statistic operations on available log files

## Wiki Pages

[Configuration](https://github.com/SimonFlash/ActiveTime/wiki/Configuration)  
[Documentation](https://github.com/SimonFlash/ActiveTime/wiki/Documentation)