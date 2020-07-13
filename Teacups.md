![Teacups Ride](https://clownercraft.net/static/images/ccRides/teacups.gif)

Creates several rings of seats, all rotating individually as well as around a centre point. 

Setting types:  
`Integer` = a whole number  
`Double` = a decimal Number  
`Boolean` = true/false  
`Location` = In-game coordinates  

#### Ride Settings
**`BASE_LOCATION`** Location  
The centre of rotation, in the mid point of height variation 

**`EXIT_LOCATION`** Location  
The location riders are teleported to when the ride ends.  

**`CAPACITY`** Integer  
Default: `16`   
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

**`LOCK_IN_SEATS`** Boolean  
Default: `false`   
Force players to stay in their seats once on the ride. *May not work as expected in 1.16*
They can still exit before the ride ends using /ride exit

**`MAIN_RADIUS`** Double  
Default: `4.0`   
The radius for the centres of each sub-ring of seats.

**`SUB_RADIUS`** Double  
Default: `1.75`   
The radius of each sub-ring of seats.

**`MAIN_ROTATE_SPEED`** Integer  
Default: `300`   
The time to do one full rotation, in ticks.

**`SUB_RADIUS`** Double  
Default: `1.75`   
The time to do one rotation of a sub-ring, in ticks.

**`ACCELERATE_LENGTH`** Double  
Default: `0.3`   
The number of rotations to take to get up to speed, or to slow down at the end  

**`SUB_SEATS`** Integer  
Default: `4`   
The number of seats in each sub-ring. `CAPACITY` should be a multiple of this.

**`RIDE_LENGTH`** Integer  
Default: `3`   
The length of the ride, in number of rotations  