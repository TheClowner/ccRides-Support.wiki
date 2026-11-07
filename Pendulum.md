![Pendulum Ride](https://clownercraft.net/static/images/ccRides/pendulum.gif)

Creates a ring of seats, suspended on the end of an arm, that begins to swing (and can be made to invert)

Setting types:  
`Integer` = a whole number  
`Double` = a decimal Number  
`Boolean` = true/false  
`Location` = In-game coordinates

## Ride Settings
> Also see [Global Ride Settings](https://github.com/TheClowner/ccRides-Support/wiki/Global-Ride-Settings) for other settings.

#### Size & Seat Layout
| Setting Name        | Type               | Default Value | Description                                                                                 |
|---------------------|--------------------|---------------|---------------------------------------------------------------------------------------------|
| **`RADIUS`**        | *Double, blocks*   | `2.0`         | The radius of the ring of seats, in blocks.                                                 |
| **`ARM_LENGTH`**    | *Double, blocks*   | `10.0`        | The length of the rotating arm (between base location and the centre of the ring of seats). |
| **`RIDE_ROTATION`** | *Integer, degrees* | `0`           | The overall rotation of the ride. Full 360° rotation range is supported.                    |

#### Ride Motion
| Setting Name             | Type      | Default Value | Description                                                                                                                                                                                 |
|--------------------------|-----------|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`ROTATE_SEATS`**       | *Boolean* | `false`       | Enables rotation of the seats.                                                                                                                                                              |
| **`ROTATE_TIME`**        | *Integer* | `250`         | The time, in ticks, for a full rotation of the seats.                                                                                                                                       |
| **`INVERT_ROTATION`**    | *Boolean* | `false`       | Reverses the direction of rotation from Clockwise to Counter CW                                                                                                                             |
| **`SWING_ACCELERATION`** | *Double*  | `1.0`         | Adjusts the amount of power added to the swing at a time. Higher values = bigger swings. *`2.0` is enough to cause the pendulum to do a full inversion with all other settings at default.* |
| **`SWING_FRICTION`**     | *Double*  | `1.0`         | Adjusts how quickly the swinging slows down over time. Higher values = stops the ride sooner                                                                                                |
| **`SWING_GRAVITY`**      | *Double*  | `1.0`         | Adjusts the strength of gravity.                                                                                                                                                            |
| **`POWERED_SWINGS`**     | *Integer* | `10`          | The number of swings to apply the power boost for. After this the ride will begin to slow down and stop.                                                                                    |

#### Decoration
| Setting Name                | Type       | Default Value | Description                                                                                  |
|-----------------------------|------------|---------------|----------------------------------------------------------------------------------------------|
| **`SHOW_ARM`**              | *Boolean*  | `true`        | Enables the `ARM` entity type. Adds multiple entities to create an arm supporting each seat. |
| **`SHOW_PIVOT`**            | *Boolean*  | `false`       | Enables the `PIVOT` entity type. Allows you to add a model to the pivot point of the ride.   |
| **`SHOW_CENTER`**           | *Boolean*  | `false`       | Enables the `CENTER` entity type. Allows you to add a model to the centre of the seat ring.  |
| **`CENTER_ROTATES`**        | *Boolean*  | `false`       | Enable or disable adding extra entities to represent the swinging arm.                       |
| **`ARM_ENTITIES`**          | *Integer*  | `20`          | Sets how many entities to use along the arm. 2x `ARM_LENGTH` will prevent any gaps showing.  |

### Entity Config
Pendulum has up to 4 entity categories, some are disabled by default, but give options to attach models to the ride.

| Entity Name | Default Entity                |                                                                              |
|-------------|-------------------------------|------------------------------------------------------------------------------|
| `SEAT`      | `MINECART`                    | The entity used for the ride seats                                           |
| `ARM`       | `ITEM_DISPLAY` / `IRON_BLOCK` | Visual support arm for the seats. By default 20 items used.                  |
| `PIVOT`     | `ITEM_DISPLAY`                | Visual entity at the pivot point at the top of the arm. Disabled by default. |
| `CENTER`    | `ITEM_DISPLAY`                | Visual entity at the centre of the seats. Disabled by default.               |

> On versions before 1.19.6 `ITEM_DISPLAY` entities would be replaced with invisible armor stands.