![Carousel Ride](https://clownercraft.net/static/images/ccRides/Carousel-Demo.gif)

Creates a ring of seats, that rotate around a point, while also moving up and down

Setting types:  
`Integer` = a whole number  
`Double` = a decimal Number  
`Boolean` = true/false  
`Location` = In-game coordinates

#### Ride Motion/Size Settings
> Also see [Global Ride Settings](https://github.com/TheClowner/ccRides-Support/wiki/Global-Ride-Settings) for other settings.

| Setting Name            | Type             | Default Value | Description                                                                                                                                                                       |
|-------------------------|------------------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`RADIUS`**            | *Double, blocks* | `5.0`         | The radius of the seats, in blocks.                                                                                                                                               |
| **`ROTATE_SPEED`**      | *Integer, Ticks* | `250`         | The number of server ticks for a full rotation. 20 ticks = 1 second                                                                                                               |
| **`INVERT_ROTATION`**   | *Boolean*        | `false`       | Reverses the direction of rotation from Clockwise to Counter CW                                                                                                                   |
| **`RIDE_LENGTH`**       | *Integer*        | `2`           | The length of the ride, in number of rotations.                                                                                                                                   |
| **`ACCELERATE_LENGTH`** | *Double*         | `0.3`         | The number of rotations to take to get up to speed, or to slow down at the end.                                                                                                   |
| **`HEIGHT_VAR`**        | *Double*         | `0.5`         | The amount of +/- variation in height. 0 will keep the height static.                                                                                                             |
| **`HEIGHT_SPEED`**      | *Double*         | `2.5`         | The rate at which the height changes. 1 = a full sine wave every rotation.                                                                                                        |
| **`ENDLESS_MODE`**      | *Boolean*        | `false`       | Forces the ride to run continuously, so players can ride as long as they want. **Make sure you have `LOCK_IN_CART` set to `false`, as well as `JOIN_AFTER_START` set to `true`!** |

#### Decoration Settings
| Setting Name        | Type             | Default Value | Description                                                                              |
|---------------------|------------------|---------------|------------------------------------------------------------------------------------------|
| **`SHOW_BASE`**     | *Boolean*        | `false`       | Enables the `BASE` entity type. Allowing you to add a model at the base of the ride      |
| **`SHOW_CENTER`**   | *Boolean*        | `false`       | Enables the `CENTER` entity type. Allowing you to add a model at the center of the ride  |
| **`SHOW_ROOF`**     | *Boolean*        | `false`       | Enables the `ROOF` entity type. Allowing you to add a model at the top of the ride       |
| **`SHOW_POLES`**    | *Boolean*        | `true`        | Enables the `POLE` entity type. Adds multiple entities forming a pole through each seat. |
| **`POLE_HEIGHT`**   | *Double*         | `2.85`        | The relative height of the pole. It extends equally above and below.                     |
| **`POLE_ENTITIES`** | *Integer*        | `7`           | The number of entities to use for each pole.                                             |

### Entity Config
Carousel has up to 5 entity categories, some are disabled by default, but give options to attach models to the ride.

| Entity Name | Default Entity                   |                                                                         |
|-------------|----------------------------------|-------------------------------------------------------------------------|
| `SEAT`      | `HORSE`                          | The entity used for the ride seats                                      |
| `POLE`      | `ITEM_DISPLAY` / `TRIPWIRE_HOOK` | Visual poles through each seat. By default 14 items used per position.  |
| `ROOF`      | `ITEM_DISPLAY`                   | Visual roof for the ride. Follows ride rotation. Disabled by default.   |
| `CENTER`    | `ITEM_DISPLAY`                   | Visual center for the ride. Follows ride rotation. Disabled by default. |
| `BASE`      | `ITEM_DISPLAY`                   | Visual base for the ride. Follows ride rotation. Disabled by default.   |

> On versions before 1.19.6 `ITEM_DISPLAY` entities would be replaced with invisible armor stands. 
