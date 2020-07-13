![Drop Tower Ride](https://clownercraft.net/static/images/ccRides/droptower.gif)

Creates a ring, or a row, of seats, which is then hoisted up a tower, then released to free fall. 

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

**`LOCK_IN_SEATS`** Boolean  
Default: `false`   
Force players to stay in their seats once on the ride. *May not work as expected in 1.16*
They can still exit before the ride ends using /ride exit

**`RADIUS`** Double  
Default: `3.5`   
The radius or length of the ring/row of seats, in blocks

**`LIFT_HEIGHT`** Double  
Default: `40.0`   
The height to lift the seats to, in blocks. 

**`LIFT_TIME`** Integer  
Default: `400`   
The time taken to lift the seats, in ticks. 

**`HOLD_TIME`** Integer  
Default: `60`   
The amount of time to hold the seats at the highest point before releasing, in ticks. 

**`LEAN_ANGLE`** Double  
Default: `45.0`   
The angle to lean the seats to just before the drop, in degrees

**`FALL_ACCELERATION`** Double  
Default: `0.1`   
The acceleration rate of the freefall. Blocks/tick per tick.

**`MAX_FALL_STEP`** Double  
Default: `1.2`   
The maximum speed of the fall, in blocks/tick

**`BRAKE_HEIGHT`** Double  
Default: `8.0`   
The height at which to start slowing down the fall. In blocks.

**`RING`** Boolean  
Default: `true`   
True = seats form a ring
False = seats form a single row

**`AXIS`** Boolean  
Default: `false`   
Changes the direction which the row of seats faces