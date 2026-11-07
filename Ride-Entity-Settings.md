# Ride Entity Settings
Each ride is made up of several 'sets' of entities.
For each set you can individually adjust entity settings.

### Seat entities
Each ride may have up to 3 entities to represent its seats:

| Entity             | Purpose                                                                                                                                                                                                                           |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `SEAT`             | The visual entity to represent a ride seat. Defaults to `MINECART` for most rides                                                                                                                                                 |
| `SEAT_INTERACTION` | **Only appears when using a Display Entity/Armor Stand for `SEAT`**    An interaction entity so you can adjust the hitbox players click to join the ride, when `JOIN_BY_CART` is enabled.                                         |
| `SEAT_PHANTOM`     | **Only appears when using `USE_PHANTOM_SEAT` ride setting** Adds a seperate entity the player actually rides on. By default, this is an invisible display entity, which allows you to offset the player differently to the model. |

### Decoration Entities
> **Note**: By default, some sets may not be visible until you enable them with the ride's settings. See that ride's wiki page for specifics.
> 
| Ride         | Decorative Entity Category Names                          |
|--------------|-----------------------------------------------------------|
| Carousel     | `POLE` `ROOF` `CENTER` `BASE`                             |
| Chairswing   | `CHAIN` `ROOF` `CENTER` `BASE`                            |
| DropTower    | `POLE` `HOIST`                                            |
| Enterprise   | `ARM` `SPOKES` `HUB` `WHEEL`                              |
| FerrisWheel  | `HUB` `SPOKES` `WHEEL`                                    |
| FlyingCarpet | `RIGHT_ARM` `LEFT_ARM` `CENTER` `SEAT_ROW` `FRONT` `REAR` |
| Jets         | `ARM` `BANNER_ODD` `BANNER_EVEN` `BASE`                   |
| Pendulum     | `ARM` `PIVOT` `CENTER`                                    |
| StarFlyer    | `ARM` `CHAIN` `TOWER` `CAR`                               |
| SwingShip    | `ARM` `PIVOT` `SEAT_CENTER` `SEAT_FRONT` `SEAT_REAR`      |
| Teacups      | `CENTER` `SUB_RING`                                       |
| TopSpin      | `ARM_1` `ARM_2` `SEAT_CENTER`                             |

### Entity Command
Ride entity settings can be adjusted using:   
`/rideadm <rideName> entitySettings <category>[:index] <setting> <value>`
> `[:index]` is optional, when not defined ccRides will edit index 0.   
> eg. `/rideadm myRide entitySettings SEAT type HORSE` 
> and `/rideadm myRide entitySettings SEAT:0 type HORSE` are equivalent. 

### Additional Seat Entitites
**Interaction**    
When using Display entities for seats, you'll also see a `SEAT_INTERACTION` entity type.   
This allows you to adjust the hitbox you click in to join the ride.  

**Phantom Seats / Rider Offsets**    


## Multiple Entity Configs
ccRides supports having multiple different entities configured for each group, alternating between each type.

For example you could choose to have several styles of seat. Each entity is referred to by `CATEGORY:INDEX` when changing their settings.

If you try to edit an index that isn't there, ccRides will duplicate index 0 and then apply the setting change. i.e. to create `SEAT:1` - `/rideadm <rideName> entitySettings SEAT:1 type <entityType>`

## General Entity Settings

| Setting Name | Type        | Function                                                                                                                                          |
|--------------|-------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| `TYPE`       | Entity Type | Sets what kind of entity is used for the category. Typically defaults to `MINECART` for seats or `ITEM_DISPLAY` for decoration entities           |
| `REL_OFFSET` | Vector      | Adjusts the relative offset of the entity, meaning this offset tracks the ride's motion.                                                          |
| `ABS_OFFSET` | Vector      | Adjusts the absolute offset of the entity. X, Y and Z are applied directly, ignoring the ride's position.                                         |
| `SCALE`      | Vector      | Adjusts the size of the entity. Only applied to `BLOCK_DISPLAY`, `TEXT_DISPLAY` or `ITEM_DISPLAY`                                                 |
| `ROTATION`   | EulerAngle  | Rotates the entity. Only applied to `ARMOR_STAND` (Head pose) and `BLOCK_DISPLAY`, `TEXT_DISPLAY` or `ITEM_DISPLAY`                               |
| `ITEM_TYPE`  | ItemStack   | Sets the item type used by the entity. For `ARMOR_STAND` this is placed on the stand's head. **Takes the item currently held in your main hand.** |
| `BABY`       | Boolean     | Sets whether the entity should be an adult or baby, if applicable.                                                                                |
| `VARIANT`    | Varies      | Sets entity variation, eg. Horse colours, Wolf type etc.                                                                                          |

## Custom Models
You can make any ride Entity into a custom model.

- Set the entity `TYPE` to either `ITEM_DISPLAY` or `ARMOR_STAND` (for versions before 1.19.6)    
- Get an item with the model you wish to use 
- Set the entity `ITEM_TYPE`, while holding your model in your **main hand**.