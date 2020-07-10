# Player Commands
**Player commands require the `ccrides.user` permission**

Command Aliases: `/ride` `/ccride` `/rides` `/ccrides`

Arguments: `<required>` `[optional]`

 * `/ride` - show help
 * `/ride help` - show help
 * `/ride list` - list all rides
 * `/ride <name>` - ride a ride
 * `/ride exit` - exit the ride before it's finished
 * `/ride lq` - leave a queue

# Admin Commands
**All admin commands require the `ccrides.admin` permission**

Aliases: `/rideadmin` `/rideadm`

Arguments: `<required>` `[optional]`

## General Admin Commands

#### `/rideadm help`
Show the admin help

#### `/rideadm reload [all|ridename]`
Reload a specific ride's config or 'all' to reload the whole plugin
If no argument given, reloads the whole plugin.

#### `/rideadm create <ridename> <ridetype>`
Create a new ride, with the specified type.
The name must be unique as it is used to identify the ride in commands and it's config. Spaces are not allowed.
Current available ride types: `CAROUSEL`, `CHAIRSWING`, `FERRIS_WHEEL`, `JETS` 

#### `/rideadm delete <ridename>`
Delete a given ride and it's configs.

#### `/rideadm linksign <ridename>`
Allows you to link a sign to a ride. 
After running the command, right click the sign to link.
The sign will then allow users to join the ride when they click it.

#### `/rideadm unlinksign`
Unlink a sign. Right click the sign once you've run the command.

#### `/rideadm list`
See a list of all ride names

## Ride Specific commands
These commands allow you to change the settings for a single ride.

#### `/rideadm <ridename> [info]`
View all ride info, including it's current status and setting values.

#### `/rideadm <ridename> reload`
Reload a single ride from it's config. 
*Note: All settings can be changed by commands, this is likely easier than editing the ride config*

#### `/rideadm <ridename> <enable|disable>`
Enable or Disable a ride.

#### `/rideadm <ridename> setting <settingName> [value]`
Change a single ride setting.
The available settings change for each ride type, see their wiki pages for details.

