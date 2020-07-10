![Ferris Wheel Ride](https://clownercraft.net/static/images/ccRides/FerrisWheel-Demo.gif)

Creates a simple ferris wheel.   
Seats can be rows of minecarts to allow players to be sat next to each other.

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
Default: `400`   
The number of server ticks per rotation when the ride is up to speed. 20 ticks = 1 second  

**`RIDE_LENGTH`** Integer  
Default: `2`   
The length of the ride, in number of rotations

**`AXIS`** Boolean  
Default: `false`   
Define which direction the ride runs on, true for Z/Y, false for X/Y

**`CART_WIDTH`** Integer  
Default: `2`   
The number of carts to place next to each other to form a single position.  
Effectively makes the ferris wheel wider.  
*NOTE: Ensure `CAPACITY` is divisible by `CART_WIDTH` to ensure every position has the same number of seats*


