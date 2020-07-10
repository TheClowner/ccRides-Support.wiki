![Jets Ride](https://clownercraft.net/static/images/ccRides/Jets-Demo.gif)

Creates a ring of 'Jets', each on the end of an 'arm'.
Each rider can control the height of their jet using their scroll wheel.   

Setting types:  
`Integer` = a whole number  
`Double` = a decimal Number  
`Boolean` = true/false  
`Location` = In-game coordinates  
`Material` = [Valid Block Material Name](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)

#### Ride Settings
**`BASE_LOCATION`** Location  
The centre of rotation, at the top of the chains  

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
Default: `15`   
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

**`ARM_LENGTH`** Double  
Default: `4.0`   
The length of each seat's 'arm' from the central section.

**`CENTER_RADIUS`** Double  
Default: `0`   
The radius of the central section

**`ROTATE_SPEED`** Integer  
Default: `200`   
The number of server ticks per rotation when the ride is up to speed. 20 ticks = 1 second  

**`RIDE_LENGTH`** Integer  
Default: `4`   
The length of the ride, in number of rotations

**`ACCELERATE_LENGTH`** Double  
Default: `0.3`   
The number of rotations to take to get up to speed, or to slow down at the end

**`ANGLE_MAX`** Double  
Default: `30.0`   
The maximum angle each arm can reach, in degrees.

**`ANGLE_STEP`** Double  
Default: `0.2`   
The amount each step of scroll will change the angle by, in degrees

**`SHOW_LEADS`** Boolean  
Default: `true`   
Show/Hide the leads that represent the arms of the ride

**`SHOW_BANNERS`** Boolean  
Default: `true`   
Show/Hide the decorative banners (wings) on each seat.

**`DECOR_MATERIAL_ODD`** Material  
**`DECOR_MATERIAL_EVEN`** Material  
Default: `RED_BANNER`/`BLUE_BANNER`   
The material to use for the decorative wings on each seat. Works best with Banners. 
