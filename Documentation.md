ActiveTime - Developed by Simon_Flash (mcsimonflash@gmail.com)  
Current Version: 1.0.1  
Status: Suspended -> No new features are in development

***

## Command List
`/ActiveTime`: Opens the in-game documentation  
`/ActiveTime Check <Opt-Player>`: Checks the active time of yourself or <Opt-Player>  
`/ActiveTime Top <Opt-Range>`: Shows the most active players up to <Opt-Range>  

***

## Permission List
`activetime.base`: Gives access to `/ActiveTime` (required for commands)  
`activetime.check.base`: Gives access to `Check`  
->`activetime.check.other`: Allows `Check` to be used on other players  
`activetime.log`: Allows ActiveTime to track players active time   
`activetime.top.base`: Gives access to `Top`  

***

## ActiveTime
Usage: `/ActiveTime`  
Alias: `ActiveTime, aTime`  
Permission: `activetime.base`  

Gives access to `/ActiveTime`. Running this command will display the in-game documentation for ActiveTime.

This permission is separate from logging active time and is used for commands. If you'd like to track a players time, they must have `activetime.log`

***

## Check
Usage: `/ActiveTime Check <Opt-Player>`  
->`Opt-Player` is the optional name of a player to check.  
Permission: `activetime.check.base`  
->`activetime.check.other` allows `Check` to be used on other players  

Displays the active time for yourself or the player specified. Times are updated if necessary when the command is run so the correct time will always be shown.

***

## Top
Usage: `/ActiveTime Top <Opt-Range`  
->`Opt-Range` is the range is the last player rank to be shown  
Permission: `activetime.top.base`  

Displays the most active players on the server up to `Opt-Range` or all players if fewer players are being logged.

If a range is not specified, it will use the `config:default-range` value instead. If the range is greater than `config:max-range`, the command will not be run.

To prevent lag issues from sorting players, the most active players list is only sorted when ActiveTime loads/reloads or auto-saves. As a result, the list will not always be completely accurate.

***
