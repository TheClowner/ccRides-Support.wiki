![StarFlyer Ride](https://clownercraft.net/static/images/ccRides/starFlyer.gif)

A chairswing, bolted onto an observation tower.

Setting types:  
`Integer` = a whole number  
`Double` = a decimal Number  
`Boolean` = true/false  
`Location` = In-game coordinates

## Ride Settings
> Also see [Global Ride Settings](https://github.com/TheClowner/ccRides-Support/wiki/Global-Ride-Settings) for other settings.

#### Seat Layout/Size

| Setting Name       | Type             | Default Value | Description                                                  |
|--------------------|------------------|---------------|--------------------------------------------------------------|
| **`RADIUS`**       | *Double, Blocks* | `4.5`         | The radius of the seats/chain tops in blocks.                |
| **`CHAIN_HEIGHT`** | *Double, Blocks* | `6.0`         | How far the seats hang from the supports.                    |
| **`SEAT_WIDTH`**   | *Integer*        | `1`           | The number of seats next to eachother from a single support. |
| **`SEAT_OFFSET`**  | *Double, Blocks* | `1.0`         | How far apart seats should be when next to eachother.        |

#### Ride Motion

| Setting Name          | Type               | Default Value | Description                                                                                                                      |
|-----------------------|--------------------|---------------|----------------------------------------------------------------------------------------------------------------------------------|
| **`ROTATE_SPEED`**    | *Integer, Ticks*   | `80`          | The time taken for a full rotation (once up to speed).                                                                           |
| **`INVERT_ROTATION`** | *Boolean*          | `false`       | Reverses the direction of rotation from Clockwise to Counter CW                                                                  |
| **`SPIN_ACCELERATE_LENGTH`** | *Double*    | `0.6`         | How much of the height to travel while accelerating. *(1.0 would be the whole tower, 0.0 would immediately be at the top speed)* |
| **`SPIN_DECELERATE_LENGTH`** | *Double*    | `0.8`         | How much of the height to travel while Decelerating. *(1.0 would be the whole tower, 0.0 would immediately be at the top speed)* |
| **`MAX_SWING_ANGLE`** | *Double, Degrees*  | `45.0`        | The maximum angle the seats can swing out to.                                                                                    |
| **`LIFT_HEIGHT`**     | *Double, Blocks*   | `25.0`        | The height of the tower which the seats are lifted up.                                                                           |
| **`LIFT_TIME`**       | *Integer, Ticks*   | `300`         | The time taken to lift from ground to `LIFT_HEIGHT`.                                                                             |
| **`HOLD_TIME`**       | *Integer, Ticks*   | `400`         | The time the seats are held at the highest point.                                                                                |
| **`FALL_TIME`**       | *Integer, Ticks*   | `500`         | The time taken to lower the seats back to ground level.                                                                          |

#### Decoration

| Setting Name         | Type      | Default Value | Description                                                                                  |
|----------------------|-----------|---------------|----------------------------------------------------------------------------------------------|
| **`SHOW_ARM`**       | *Boolean* | `true`        | Enables the `ARM` entity type. Adds multiple entities to create an arm supporting each seat. |
| **`SHOW_CHAINS`**    | *Boolean* | `true`        | Toggled decorative chains between seats and their support.                                   |
| **`SHOW_CAR`**       | *Boolean* | `false`       | Enables the `CAR` entity type. Allows you to add a model to the pivot point of the ride.     |
| **`SHOW_TOWER`**     | *Boolean* | `false`       | Enables the `TOWER` entity type. Allows you to add a model to the centre of the seat ring.   |
| **`TOWER_ROTATES`**  | *Boolean* | `true`        | Sets whether the tower entity rotates along with the seats                                   |
| **`ARM_ENTITIES`**   | *Integer* | `8`           | The number of entities to use to create each arm.                                            |
| **`CHAIN_ENTITIES`** | *Integer* | `14`          | The number of entities to use to create each chain.                                          |
| **`TOWER_ENTITIES`** | *Integer* | `1`           | Sets how many entities to use along the Tower.                                               |

### Entity Config
Star Flyer has up to 5 entity categories, some are disabled by default, but give options to attach models to the ride.

| Entity Name | Default Entity                |                                                                                             |
|-------------|-------------------------------|---------------------------------------------------------------------------------------------|
| `SEAT`      | `MINECART`                    | The entity used for the ride seats                                                          |
| `ARM`       | `ITEM_DISPLAY` / `IRON_BLOCK` | Visual support arm for the seats. By default 8 entities used.                               |
| `CHAIN`     | `ITEM_DISPLAY` / `LEVER`      | Visual support chain for each seat. By default 14 entities are used                         |
| `TOWER`     | `ITEM_DISPLAY`                | Visual entity at the centre of the tower. Disabled by default.                              |
| `CAR`       | `ITEM_DISPLAY`                | Visual entity at the centre of the seat supports. Follows ride motion. Disabled by default. |

> On versions before 1.19.6 `ITEM_DISPLAY` entities would be replaced with invisible armor stands.
