ActiveTime - Developed by Simon_Flash (mcsimonflash@gmail.com)  
Current Version: 1.2.0  
Status: Active -> New features and updates are in development  

***

## Configuration

ActiveTimes configuration contains two primary files: `activetime.core` in the main directory, and `milestones.conf` in the configuration folder.

## activetime.core
The core configuration file for ActiveTime containing the main settings.

#### config -> milestone-interval=int
The interval in seconds between milestone checks.

#### config -> save-interval=int
The interval in seconds between saving the cache.

#### config -> update-interval=int
The interval in seconds between updating the cache.

## milestones.conf
Holds milestones for player's activetime. The name of the milestone is the node key and is used as a unique identifier in error messages. If a milestone is added after a player has passed the required time, the milestone will be given to them when the next check is made.

#### activetime
The activetime (in seconds) a player must have for this milestone to be met.

#### command
The command to be executed by the server when this milestone is met. Use `<player>` for the name of the player. If multiple commands are needed, consider using a plugin that can link commands such as [CmdControl](https://forums.spongepowered.org/t/cmdcontrol-gear-link-commands-create-aliases-add-cooldowns-costs-more/20288).

### Milestone Example
This example shows a milestone that broadcasts a message requiring 5 minutes of activetime.
```java
five-minutes { //The milestone name, used in error messaging
    activetime=300 //5 minutes @ 60 seconds/min = 300 seconds
    command="broadcast <player> has been on our server for 5 minutes!" //Where <player> is replaced with the player's name
}
```