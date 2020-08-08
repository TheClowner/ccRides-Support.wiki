![Pendulum Ride](https://clownercraft.net/static/images/ccRides/pendulum.gif)

Creates a ring of seats, suspended on the end of an arm, that begins to swing (and can be made to invert)

Setting types:  
`Integer` = a whole number  
`Double` = a decimal Number  
`Boolean` = true/false  
`Location` = In-game coordinates  

#### Ride Settings
> Also see [Global Ride Settings](https://github.com/TheClowner/ccRides-Support/wiki/Global-Ride-Settings) for other settings.

**`RADIUS`** Double, in blocks  
Default: `2.0`   
The radius of the ring of seats, in blocks   

**`ARM_LENGTH`** Double, in blocks   
Default: `10.0`   
The length of the rotating arm (between base location and the centre of the ring of seats).   

**`AXIS`** Boolean   
Default: `false`   
Changes the main direction of the swinging between the x or z axis. False is along the z axis, True is along the x axis.   

**`ROTATE_SEATS`** Boolean  
Default: `false`   
Enables rotation of the seats.   

**`ROTATE_TIME`** Integer  
Default: `250`   
The time, in ticks, for a full rotation of the seats.  

**`SWING_ACCELERATION`** Double   
Default: `1.0`   
Adjusts the amount of power added to the swing at a time.   
Higher values = bigger swings.   
`2.0` is enough to cause the pendulum to do a full inversion with all other settings at default. 

**`SWING_FRICTION`** Double   
Default: `1.0`   
Adjusts how quickly the swinging slows down over time   
Higher values = stops the ride sooner

**`SWING_GRAVITY`** Double   
Default: `1.0`   
Adjusts the strength of gravity.       
        
**`POWERED_SWINGS`** Integer   
Default: `10`   
The number of swings to apply the power boost for.  
After this the ride will begin to slow down and stop.    

**`SHOW_ARM`** Boolean   
Default: `true`   
Enable or disable adding extra entities to represent the swinging arm.  

**`ARM_MATERIAL`** Material   
Default: `IRON_BLOCK`   
Change the item used to make up the arm.

**`ARM_ENTITIES`** Integer  
Default: `20`   
Sets how many entities to use along the arm.
2x `ARM_LENGTH` will prevent any gaps showing. 

**`ARM_CUSTOM_MODEL_DATA`** Integer  
Default: `0`    
Sets the custom model data (1.14+) or durability value (1.13 only) for using a custom model as the arm entities.   
[See the custom models wiki page for details on creating a resource pack.](https://github.com/TheClowner/ccRides-Support/wiki/Custom-Models)   

  