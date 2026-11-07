![Jets Ride](https://clownercraft.net/static/images/ccRides/Jets-Demo.gif)

Creates a ring of 'Jets', each on the end of an 'arm'.
Each rider can control the height of their jet using their scroll wheel.

Setting types:  
`Integer` = a whole number  
`Double` = a decimal Number  
`Boolean` = true/false  
`Location` = In-game coordinates

#### Ride Settings
> Also see [Global Ride Settings](https://github.com/TheClowner/ccRides-Support/wiki/Global-Ride-Settings) for other settings.

| Setting Name            | Type              | Default Value | Description                                                                                                                                                                       |
|-------------------------|-------------------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`ARM_LENGTH`**        | *Double, Blocks*  | `4.0`         | The length of each seat's 'arm' from the central section.                                                                                                                         |
| **`CENTER_RADIUS`**     | *Double, Blocks*  | `0.0`         | The radius of the central section                                                                                                                                                 |
| **`ROTATE_SPEED`**      | *Integer, Ticks*  | `200`         | The number of server ticks per rotation when the ride is up to speed. 20 ticks = 1 second                                                                                         |
| **`INVERT_ROTATION`**   | *Boolean*         | `false`       | Reverses the direction of rotation from Clockwise to Counter CW                                                                                                                   |
| **`RIDE_LENGTH`**       | *Integer*         | `4`           | The length of the ride, in number of rotations.                                                                                                                                   |
| **`ACCELERATE_LENGTH`** | *Double*          | `0.3`         | The number of rotations to take to get up to speed, or to slow down at the end.                                                                                                   |
| **`ANGLE_MAX`**         | *Double, Degrees* | `30.0`        | The maximum angle each arm can reach.                                                                                                                                             |
| **`ANGLE_STEP`**        | *Double, Degrees* | `0.2`         | The amount each step of scroll will change the angle by.                                                                                                                          |
| **`ENDLESS_MODE`**      | *Boolean*         | `false`       | Forces the ride to run continuously, so players can ride as long as they want. **Make sure you have `LOCK_IN_CART` set to `false`, as well as `JOIN_AFTER_START` set to `true`!** |

#### Decoration
| Setting Name              | Type       | Default Value | Description                                                                                            |
|---------------------------|------------|---------------|--------------------------------------------------------------------------------------------------------|
| **`SHOW_ARMS`**           | *Boolean*  | `true`        | Enables the `ARM` entity type. Adds multiple entities to create an arm supporting each seat.           |
| **`SHOW_BANNERS`**        | *Boolean*  | `true`        | Enables the `BANNER_ODD` and `BANNER_EVEN` entity types. Adds decorative banners (wings) on each seat. |
| **`SHOW_BASE`**           | *Boolean*  | `false`       | Enables the `BASE` entity type. Allowing you to add a model at the center of the seats.                |
| **`ARM_ENTITIES`**        | *Integer*  | `10`          | The number of entities to use for each arm.                                                            |

### Entity Config
Jets has up to 5 entity categories, some are disabled by default, but give options to attach models to the ride.

| Entity Name   | Default Entity                 |                                                                                  |
|---------------|--------------------------------|----------------------------------------------------------------------------------|
| `SEAT`        | `MINECART`                     | The entity used for the ride seats                                               |
| `ARM`         | `ITEM_DISPLAY` / `IRON_BLOCK`  | Visual support arm for each seat. By default 10 items used per position.         |
| `BANNER_ODD`  | `ITEM_DISPLAY` / `BLUE_BANNER` | Visual entity either side of each seat.                                          |
| `BANNER_EVEN` | `ITEM_DISPLAY` / `RED_BANNER`  | Visual entity either side of each seat.                                          |
| `BASE`        | `ITEM_DISPLAY`                 | Visual entity at the base of the ride. Follows ride Motion. Disabled by default. |

> On versions before 1.19.6 `ITEM_DISPLAY` entities would be replaced with invisible armor stands.