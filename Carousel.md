![Carousel Ride](https://clownercraft.net/static/images/ccRides/Carousel-Demo.gif)

Creates a ring of seats, that rotate around a point, while also moving up and down  

Setting types:  
`Integer` = a whole number  
`Double` = a decimal Number  
`Boolean` = true/false  
`Location` = In-game coordinates  

#### Ride Settings
> Also see [Global Ride Settings](https://github.com/TheClowner/ccRides-Support/wiki/Global-Ride-Settings) for other settings.

| Setting Name        | Type             | Default Value | Description                                                           |
|---------------------|------------------|---------------|-----------------------------------------------------------------------|
| **`RADIUS`**        | *Double, blocks* | `5.0`         | The radius of the seats, in blocks.                                   |
| **`ROTATE_SPEED`**  | *Integer, Ticks* | `250`         | The number of server ticks for a full rotation. 20 ticks = 1 second   |
| **`RIDE_LENGTH`**   | *Integer*        | `2`           | The length of the ride, in number of rotations.                       |
| **`ACCELERATE_LENGTH`** | *Double*     | `0.3`         | The number of rotations to take to get up to speed, or to slow down at the end. |
| **`HEIGHT_VAR`**    | *Double*         | `0.5`         | The amount of +/- variation in height. 0 will keep the height static. |
| **`HEIGHT_SPEED`**  | *Double*         | `2.5`         | The rate at which the height changes. 1 = a full sine wave every rotation. |
