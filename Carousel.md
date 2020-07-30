![Carousel Ride](https://clownercraft.net/static/images/ccRides/Carousel-Demo.gif)

Creates a ring of seats, that rotate around a point, while also moving up and down  

Setting types:  
`Integer` = a whole number  
`Double` = a decimal Number  
`Boolean` = true/false  
`Location` = In-game coordinates  

#### Ride Settings
>>> Also see [Global Ride Settings](https://github.com/TheClowner/ccRides-Support/wiki/Global-Ride-Settings) for other settings.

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
