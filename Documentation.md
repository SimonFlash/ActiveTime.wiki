ActiveTime - Developed by Simon_Flash (mcsimonflash@gmail.com)  
Current Version: 1.2.0  
Status: Active -> New features and updates are in development  

***

## Command List
`/ActiveTime`: Opens the in-game documentation  
`/ActiveTime Check [User]`: Checks the times of yourself or `[User]` 

***

## Permission List
`activetime.base`: Gives access to `/ActiveTime` (required for commands)  
`activetime.check.base`: Gives access to `Check`  
->`activetime.check.other`: Allows `Check` to be used on other players  
`activetime.log.base`: Enables ActiveTime logging 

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
Permission: `activetime.check.base`  
->`activetime.check.other` allows `Check` to be used on other players  

Displays the active time for yourself or the player specified. This command pulls directly from the storage file, and thus ignores the current cache.

***