![Chairswing Ride](https://clownercraft.net/static/images/ccRides/Chairswing-Demo.gif)

Creates a ring of seats, suspended on 'chains', that swing out as the ride spins.  

Setting types:  
`Integer` = a whole number  
`Double` = a decimal Number  
`Boolean` = true/false  
`Location` = In-game coordinates  

#### Ride Settings
> Also see [Global Ride Settings](https://github.com/TheClowner/ccRides-Support/wiki/Global-Ride-Settings) for other settings.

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
The length of the chains holding the seats.   
*Note: Setting this above 10 will cause the leads not to show.*

**`ACCELERATE_LENGTH`** Double  
Default: `1.0`   
The number of rotations to take to get up to speed, or to slow down at the end

**`SHOW_LEADS`** Boolean  
Default: `true`   
Show/hide the leads that represent chains

**`MAX_SWING_ANGLE`** Double  
Default: `30.0`   
The maximum angle that the seats can reach, in degrees
