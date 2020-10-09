These are settings that can be applied to all ride types

Use **`/rideadm <ridename> setting <settingName> [value]`** in order to set these settings.

Setting types:  
`Integer` = a whole number  
`Double` = a decimal Number  
`Boolean` = true/false  
`Location` = In-game coordinates  
`Material` = [Valid Block Material Name](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)

#### Ride Settings
**`BASE_LOCATION`** Location  
The centre of rotation, in the mid point of height variation 

**`EXIT_LOCATION`** Location  
The location riders are teleported to when the ride ends.  

**`CAPACITY`** Integer  
Default: `10`   
The number of seats on the ride  

**`ENABLED`** Boolean  
Default: `false`   
Whether the ride is enabled/disabled  

**`PRICE`** Integer  
Default: `0`   
The cost to ride, set to 0 for free.  
*Must have vault linking enabled in config.yml to work.*  

**`START_PLAYERS`** Integer  
Default: `1`   
The minimum number of players before the ride starts.  

**`START_DELAY`** Integer  
Default: `15` seconds   
The time (in seconds) to wait after reaching minimum players to start the ride.  

**`JOIN_AFTER_START`** Boolean  
Default: `false`   
Set to true to allow players to join the ride when it's already started.  

**`JOIN_BY_CART`** Boolean  
Default: `false`   
Set to true to allow players to join the ride by clicking one of it's seats. 

**`EXIT_TELEPORT`** Boolean  
Default: `true`   
Set to false to have players exit at their seat position, rather than teleporting to the exit.

**`LOCK_IN_CART`** Boolean  
Default: `false`  
Set to true to prevent players from being able to exit their seats during the ride.  
This may not work as expected with 1.16 clients due to a vanilla bug.  
Players will still be able to exit using the `/ride exit` command.   

**`AUTO_START`** Boolean   
Default: `true`   
Enables or disables the automatic ride start system, meaning rides must be started by command.  
> Note: You can disable this globally with the `enableAutoStart` option in config.yml.   

**`CUSTOM_MODEL_ENABLED`** Boolean  
Default: `false`  
Enable using custom item models from a resource pack for seats.  
[See the custom models wiki page for details on creating a resource pack.](https://github.com/TheClowner/ccRides-Support/wiki/Custom-Models)

**`CUSTOM_MODEL_MATERIAL`** Material  
Default: `GOLDEN_AXE`  
Sets the material used for the custom models. This must be a valid material name from the Spigot API.   

**`CUSTOM_MODEL_DATA`** int  
Default: `0`  
Sets the custom model data (1.14+) or durability value (1.13 only) for the custom model.  