![Ferris Wheel Ride](https://clownercraft.net/static/images/ccRides/FerrisWheel-Demo.gif)

Creates a simple ferris wheel.   
Seats can be rows of minecarts to allow players to be sat next to each other.

Setting types:  
`Integer` = a whole number  
`Double` = a decimal Number  
`Boolean` = true/false  
`Location` = In-game coordinates

## Ride Settings
> Also see [Global Ride Settings](https://github.com/TheClowner/ccRides-Support/wiki/Global-Ride-Settings) for other settings.

#### Size and layout Layout
| Setting Name        | Type              | Default Value | Description                                                                                                                                                                                                                       |
|---------------------|-------------------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`RADIUS`**        | *Double*          | `7.0`         | The radius of the wheel, in blocks.                                                                                                                                                                                               |
| **`RIDE_ROTATION`** | *Double, degrees* | `0`           | Sets the rotation of the ride, matches Minecraft's Yaw.                                                                                                                                                                           |
| **`CART_WIDTH`**    | *Integer*         | `2`           | The number of carts to place next to each other to form a single position. Effectively makes the ferris wheel wider. *NOTE: Ensure `CAPACITY` is divisible by `CART_WIDTH` to ensure every position has the same number of seats* |
| **`CART_OFFSET`**   | *Double, blocks*  | `1.0`         | The distance between adjacent carts.                                                                                                                                                                                              |

#### Ride Motion and Operation
| Setting Name          | Type      | Default Value | Description                                                                                                                                                                       |
|-----------------------|-----------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **`ROTATE_SPEED`**    | *Integer* | `400`         | The number of server ticks per rotation when the ride is up to speed. 20 ticks = 1 second.                                                                                        |
| **`RIDE_LENGTH`**     | *Integer* | `2`           | The length of the ride, in number of rotations.                                                                                                                                   |
| **`INVERT_ROTATION`** | *Boolean* | `false`       | Reverses the rotation direction of the ride.                                                                                                                                      |
| **`ENDLESS_MODE`**    | *Boolean* | `false`       | Forces the ride to run continuously, so players can ride as long as they want. **Make sure you have `LOCK_IN_CART` set to `false`, as well as `JOIN_AFTER_START` set to `true`!** |

#### Decoration
| Setting Name           | Type      | Default Value | Description                                                                                  |
|------------------------|-----------|---------------|----------------------------------------------------------------------------------------------|
| **`SHOW_HUB`**         | *Boolean* | `false`       | Enables the `HUB` entity type. Adds an entity in the centre of the wheel                     |
| **`SHOW_SPOKES`**      | *Boolean* | `false`       | Enables the `SPOKES` entity type. Adds multiple entities to create the 'spokes' of the wheel |
| **`SHOW_WHEEL`**       | *Boolean* | `false`       | Enables the `WHEEL` entity type. Adds multiple entities to form the outside of the wheel     |
| **`WHEEL_ENTITY_NUM`** | *Integer* | `14`          | Sets the number of entities used to create the wheel                                         |
| **`SPOKE_ENTITY_NUM`** | *Integer* | `20`          | Sets the number of entiites used to create each spoke                                        |

## Entity Config
Ferris Wheel has up to 4 entity categories, some are disabled by default, but give options to attach models to the ride.

| Entity Name | Default Entity |                                                                                            |
|-------------|----------------|--------------------------------------------------------------------------------------------|
| `SEAT`      | `MINECART`     | The entity used for the ride seats                                                         |
| `SPOKES`    | `ITEM_DISPLAY` | Visual spokes between the hub and seats. Disabled by default.                              |
| `HUB`       | `ITEM_DISPLAY` | Visual entity at the centre of the wheel. Follows ride rotation. Disabled by default.      |
| `WHEEL`     | `ITEM_DISPLAY` | Visual entities forming the edge of the wheel. Follows ride rotation. Disabled by default. |

> On versions before 1.19.6 `ITEM_DISPLAY` entities would be replaced with invisible armor stands.