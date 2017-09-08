ActiveTime - Developed by Simon_Flash (mcsimonflash@gmail.com)  
Current Version: 1.2.4  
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
* Generate ActiveTime Reports to analyze user's activity
* Limit a player's allowed time on the server
* Runs nearly all operations async, saving precious server resources

For more information on what ActiveTime can do, check out the [Features](https://github.com/SimonFlash/ActiveTime/wiki/Features) page!

***

## Nucleus Integration
If [Nucleus](http://nucleuspowered.org) is installed, ActiveTime will also:
* Filter out a players activetime from afktime
* Stores **both** activetime and afktime statistics
* Enables Nucleus Tokens `{{activetime}}` and `{{afktime}}`

Please ensure you are running at least v1.1.3 (1.10.2 & 1.11.2) or v1.2.0-pr1.2 (1.12.1) as an error dealing with checking a player’s AFK status on login has been fixed in these releases.

***

## Installation
To install ActiveTime, simply upload the latest version (link above) into your mods directory and you're good to go! ActiveTime will automatically start tracking players with the permission `activetime.log.base`.

## Updates
In future updates, ActiveTime will be able to:

* Analyze and generate statistics for overall server usage

## Wiki Pages

[Configuration](https://github.com/SimonFlash/ActiveTime/wiki/Configuration)  
[Documentation](https://github.com/SimonFlash/ActiveTime/wiki/Documentation)  
[Features](https://github.com/SimonFlash/ActiveTime/wiki/Features)