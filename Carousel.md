![Carousel Ride](https://clownercraft.net/static/images/ccRides/Carousel-Demo.gif)

Creates a ring of seats, that rotate around a point, while also moving up and down  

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

**`RADIUS`** Double  
Default: `5.0`   
The radius of the seats, in blocks

**`ROTATE_SPEED`** Integer  
Default: `400`   
The number of server ticks per rotation when the ride is up to speed. 20 ticks = 1 second  

**`RIDE_LENGTH`** Integer  
Default: `2`   
The length of the ride, in number of rotations  

**`ACCELERATE_LENGTH`** Double  
Default: `0.3`   
The number of rotations to take to get up to speed, or to slow down at the end  

**`HEIGHT_VAR`** Double  
Default: `0.0`   
The amount of +/- variation in height. 0 will keep the height static.  

**`HEIGHT_SPEED`** Double  
Default: `1.0`   
The rate at which the height changes.  
1 = a full sine wave every rotation.  
