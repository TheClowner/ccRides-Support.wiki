![Drop Tower Ride](https://clownercraft.net/static/images/ccRides/droptower.gif)

Creates a ring, or a row, of seats, which is then hoisted up a tower, then released to free fall. 

Setting types:  
`Integer` = a whole number  
`Double` = a decimal Number  
`Boolean` = true/false  
`Location` = In-game coordinates  

#### Ride Settings
> Also see [Global Ride Settings](https://github.com/TheClowner/ccRides-Support/wiki/Global-Ride-Settings) for other settings.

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


> The options below are coming in v1.2.3

**`ROTATE_IN_LIFT`** Boolean  
Default: `false`   
Enables rotation while the seats are being lifted.  
Only works when `RING`=`true`   

**`ROTATE_IN_HOLD`** Boolean  
Default: `false`   
Enables rotation while the seats are held seats before the drop.  
Only works when `RING`=`true`

**`ROTATE_IN_DROP`** Boolean  
Default: `false`   
Enables rotation while the seats are falling.   
Only works when `RING`=`true`   

**`ROTATE_TIME`** Integer  
Default: `500`   
The time, in ticks, for a full rotation.  