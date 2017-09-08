ActiveTime - Developed by Simon_Flash (mcsimonflash@gmail.com)  
Current Version: 1.2.4  
Status: Active -> New features and updates are in development  

***

## Command List
`/ActiveTime`: Opens the in-game documentation  
`/ActiveTime Check [Opt-User]`: Checks the times of yourself or `[User]`  
`/ActiveTime Leaderboard [Opt-Positions]`: Displays the ActiveTime Leaderboard  
`/ActiveTime Report <User> <Days>`: Generates an ActiveTime Report for `<User>`  

***

## Permission List
`activetime.base`: Gives access to `/ActiveTime` (required for commands)  
`activetime.check.base`: Gives access to `Check`  
->`activetime.check.other`: Allows `Check` to be used on other players  
`activetime.leaderboard.base`: Gives access to `Leaderboard`  
`activetime.report.base`: Gives access to `Report`  
`activetime.log.base`: Enables ActiveTime logging  

The permission option `playtime` is also used for applying limits to players.

***

## Nucleus Tokens
If [Nucleus](https://nucleuspowered.org) is installed, ActiveTime will enable the following tokens.

`{{activetime}}`: Replaced with the players activetime  
`{{afktime}}`: Replace with the players afktime  

***

## Commands
### ActiveTime
Usage: `/ActiveTime`  
Alias: `ActiveTime, aTime`  
Permission: `activetime.base`  

Gives access to `/ActiveTime`. Running this command will display the in-game documentation for ActiveTime.

This permission is separate from logging active time and is used for commands. If you'd like to track a players time, they must have `activetime.log.base`

***

### Check
Usage: `/ActiveTime Check [User]`  
->`[User]` is the optional name of a user to check  
Aliases: `Check`, `Time`  
Permission: `activetime.check.base`  
->`activetime.check.other` allows `Check` to be used on other players  

Displays the active time for yourself or the player specified. This command pulls directly from the storage file, and thus ignores the current cache.

***

### Leaderboard
Usage: `/ActiveTime Leaderboard [Opt-Quantity]`  
->`[Opt-Quantity]` is the optional number of positions to display  
Aliases: `Leaderboard`, `Rank`, `Top`  
Permission: `activetime.leaderboard.base`  

Displays the ActiveTime leaderboard for the number of positions requested. The leaderboard is refreshed each time the in-game cache is saved (and thus might be slightly outdated) rather than being generated with each call of the command.

### Report
Usage: `/ActiveTime Report <User> <Days>`  
->`<User>` is the name of the user to generate a report for  
->`<Days>` is the number of days to include in the report  
Aliases: `Report`, `Info`  
Permission: `activetime.report.base`  

Generates an ActiveTime report for the given user based on the user's data in available log files. Reports that request more days than available in the logs may have unexpected results.