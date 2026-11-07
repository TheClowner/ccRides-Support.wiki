![Chairswing Ride](https://clownercraft.net/static/images/ccRides/Chairswing-Demo.gif)

Creates a ring of seats, suspended on 'chains', that swing out as the ride spins.

Setting types:  
`Integer` = a whole number  
`Double` = a decimal Number  
`Boolean` = true/false  
`Location` = In-game coordinates

## Ride Settings
> Also see [Global Ride Settings](https://github.com/TheClowner/ccRides-Support/wiki/Global-Ride-Settings) for other settings.
#### Size and Seat Layout
| Setting Name          | Type              | Default Value | Description                                                                                                 |
|-----------------------|-------------------|---------------|-------------------------------------------------------------------------------------------------------------|
| **`RADIUS`**          | *Double, blocks*  | `5.0`         | The radius of the chain tops, in blocks.                                                                    |
| **`CHAIN_HEIGHT`**    | *Double, blocks*  | `5.0`         | The length of the chains holding the seats. *Note: Setting this above 10 will cause the leads not to show.* |
| **`MAX_SWING_ANGLE`** | *Double, degrees* | `30.0`        | The maximum angle that the seats can reach, in degrees.                                                     |

#### Ride Motion
| Setting Name            | Type      | Default Value | Description                                                                               |
|-------------------------|-----------|---------------|-------------------------------------------------------------------------------------------|
| **`ROTATE_SPEED`**      | *Integer* | `150`         | The number of server ticks per rotation when the ride is up to speed. 20 ticks = 1 second |
| **`INVERT_ROTATION`**   | *Boolean* | `false`       | Reverses the direction of rotation from Clockwise to Counter CW                           |
| **`RIDE_LENGTH`**       | *Integer* | `6`           | The length of the ride, in number of rotations.                                           |
| **`ACCELERATE_LENGTH`** | *Double*  | `1.0`         | The number of rotations to take to get up to speed, or to slow down at the end.           |

#### Decoration
| Setting Name         | Type            | Default Value | Description                                                                              |
|----------------------|-----------------|---------------|------------------------------------------------------------------------------------------|
| **`SHOW_BASE`**      | *Boolean*       | `false`       | Enables the `BASE` entity type. Allowing you to add a model at the base of the ride      |
| **`SHOW_CENTER`**    | *Boolean*       | `false`       | Enables the `CENTER` entity type. Allowing you to add a model at the center of the ride  |
| **`SHOW_ROOF`**      | *Boolean*       | `false`       | Enables the `ROOF` entity type. Allowing you to add a model at the top of the ride       |
| **`SHOW_CHAINS`**    | *Boolean*       | `true`        | Enables the `CHAIN` entity type. Adds multiple entities to create chains at each seat    |
| **`CHAIN_ENTITIES`** | *Integer*       | `14`          | The number of entities to use for each chain.                                            |

### Entity Config
Chairswing has up to 5 entity categories, some are disabled by default, but give options to attach models to the ride.

| Entity Name | Default Entity           |                                                                            |
|-------------|--------------------------|----------------------------------------------------------------------------|
| `SEAT`      | `HORSE`                  | The entity used for the ride seats                                         |
| `CHAIN`     | `ITEM_DISPLAY` / `LEVER` | Visual chains supporting each seat. By default 14 items used per position. |
| `ROOF`      | `ITEM_DISPLAY`           | Visual roof for the ride. Follows ride rotation. Disabled by default.      |
| `CENTER`    | `ITEM_DISPLAY`           | Visual center for the ride. Follows ride rotation. Disabled by default.    |
| `BASE`      | `ITEM_DISPLAY`           | Visual base for the ride. Follows ride rotation. Disabled by default.      |

> On versions before 1.19.6 `ITEM_DISPLAY` entities would be replaced with invisible armor stands. 
