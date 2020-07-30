![Teacups Ride](https://clownercraft.net/static/images/ccRides/teacups.gif)

Creates several rings of seats, all rotating individually as well as around a centre point. 

Setting types:  
`Integer` = a whole number  
`Double` = a decimal Number  
`Boolean` = true/false  
`Location` = In-game coordinates  

#### Ride Settings
> Also see [Global Ride Settings](https://github.com/TheClowner/ccRides-Support/wiki/Global-Ride-Settings) for other settings.  

**`CAPACITY`** Integer  
Default: `16` *This differs to the global default*   
The number of seats on the ride.  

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