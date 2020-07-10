![Chairswing Ride](https://clownercraft.net/static/images/ccRides/Chairswing-Demo.gif)

Creates a ring of seats, suspended on 'chains', that swing out as the ride spins.  

Setting types:  
`Integer` = a whole number  
`Double` = a decimal Number  
`Boolean` = true/false  
`Location` = In-game coordinates  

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

**`RADIUS`** Double  
Default: `5.0`   
The radius of the chain tops, in blocks

**`ROTATE_SPEED`** Integer  
Default: `150`   
The number of server ticks per rotation when the ride is up to speed. 20 ticks = 1 second  

**`RIDE_LENGTH`** Integer  
Default: `6`   
The length of the ride, in number of rotations

**`CHAIN_HEIGHT`** Double  
Default: `5.0`   
The length of the chains holding the seats

**`ACCELERATE_LENGTH`** Double  
Default: `1.0`   
The number of rotations to take to get up to speed, or to slow down at the end

**`SHOW_LEADS`** Boolean  
Default: `true`   
Show/hide the leads that represent chains

**`MAX_SWING_ANGLE`** Double  
Default: `30.0`   
The maximum angle that the seats can reach, in degrees
