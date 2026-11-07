![Swing Ship Ride](https://clownercraft.net/static/images/ccRides/swingShip.gif)

Creates a grid of seats, suspended from a point, that begins to swing (and can be made to invert)
> The motion of this ride is the same as Pendulum, with a different seat and decoration layout.

Setting types:  
`Integer` = a whole number  
`Double` = a decimal Number  
`Boolean` = true/false  
`Location` = In-game coordinates

## Ride Settings
> Also see [Global Ride Settings](https://github.com/TheClowner/ccRides-Support/wiki/Global-Ride-Settings) for other settings.

#### Seat Position/Layout

| Setting Name      | Type             | Default Value | Description                                                                             |
|-------------------|------------------|---------------|-----------------------------------------------------------------------------------------|
| **`AXIS`**        | *Boolean*        | `false`       | Toggles the main swing axis from X to Z                                                 |
| **`ARM_LENGTH`**  | *Double* blocks  | `8.0`         | The distance of the boat from `BASE_LOCATION`, as it swings                             |
| **`BOAT_LENGTH`** | *Double* blocks  | `7.5`         | The length of the array of seats, in blocks.                                            |
| **`BOAT_ARC`**    | *Double* degrees | `35.0`        | The angle of the boat's arc                                                             |
| **`ROW_COUNT`**   | *Integer*        | `3`           | The number of seats in each row of the boat. *`CAPACITY` should be a multiple of this.* |
| **`CAPACITY`**    | *Integer*        | `18`          | The total number of seats on the ride.                                                  |

#### Ride Motion

| Setting Name             | Type      | Default Value | Description                                                                        |
|--------------------------|-----------|---------------|------------------------------------------------------------------------------------|
| **`SWING_ACCELERATION`** | *Double*  | `0.7`         | Adjusts the amount of power added each swing. `2.0` will cause Inversions.         |
| **`SWING_FRICTION`**     | *Double*  | `0.8`         | Adjusts how fast the swinging is slowed.                                           |
| **`SWING_GRAVITY`**      | *Double*  | `1.0`         | Adjusts the strength of gravity.                                                   |
| **`POWERED_SWINGS`**     | *Integer* | `10`          | The number of swings to add power to. After this the ride will slow down and stop. |

#### Decoration

| Setting Name       | Type      | Default Value | Description                                                                                    |
|--------------------|-----------|---------------|------------------------------------------------------------------------------------------------|
| **`SHOW_ARM`**     | *Boolean* | `true`        | Enabled the `ARM` entity type. Adds multiple entities to create 'arms' to support the ride.    |
| **`SHOW_PIVOT`**   | *Boolean* | `false`       | Enables the `PIVOT` entity type. Allowing you to add a model to the ride's pivot point.        |
| **`SHOW_CENTER`**  | *Boolean* | `false`       | Enables the `SEAT_CENTER` entity type. Allowing you to add a model at the center of the seats. |
| **`SHOW_FRONT`**   | *Boolean* | `false`       | Enables the `SEAT_FRONT` entity type. Allowing you to add a model at the front of the seats.   |
| **`SHOW_REAR`**    | *Boolean* | `false`       | Enables the `SEAT_REAR` entity type. Allowing you to add a model at the rear of the seats.     |
| **`QUAD_ARM`**     | *Boolean* | `true`        | Switches between 4 supports (corners) or a single support in the centre                        |
| **`ARM_ENTITIES`** | *Integer* | `14`          | Sets how many entities to use along the arm.                                                   |

### Entity Config
Swing Ship has up to 6 entity categories, some are disabled by default, but give options to attach models to the ride.

| Entity Name   | Default Entity                |                                                                                          |
|---------------|-------------------------------|------------------------------------------------------------------------------------------|
| `SEAT`        | `MINECART`                    | The entity used for the ride seats                                                       |
| `ARM`         | `ITEM_DISPLAY` / `IRON_BLOCK` | Visual support arm(s) on the left side of the ride. By default 14 entities used per arm. |
| `PIVOT`       | `ITEM_DISPLAY`                | Visual entity at the pivot point of the ride. Disabled by default.                       |
| `SEAT_CENTER` | `ITEM_DISPLAY`                | Visual center of the seats area for the ride. Disabled by default.                       |
| `SEAT_FRONT`  | `ITEM_DISPLAY`                | Visual entity at the front of the seats. Disabled by default.                            |
| `SEAT_REAR`   | `ITEM_DISPLAY`                | Visual entity at the rear of the seats. Disabled by default.                             |

> On versions before 1.19.6 `ITEM_DISPLAY` entities would be replaced with invisible armor stands.
