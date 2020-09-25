ccRides supports using custom item models for the seats of a ride, rather than a minecart. 

## Creating a resource pack

You'll need to create a resource pack with the custom models you wish to use.   
These models will need to be assigned to a handheld item (eg GOLDEN_PICKAXE, EMERALD, COAL), and assigned to specific data values for that item. This means the model will not show up if someone gets a regular version of the item.   

Depending on your game version, there are two different ways to assign the models to items, please see the linked tutorial for your version:   
[For Minecraft version 1.14 and above, use custom_model_data](https://datapackcenter.com/projects/custom-item-models-tutorial.69/)   
[For Minecraft version 1.13 use durability](https://www.spigotmc.org/wiki/custom-item-models-in-1-9-and-up/)   

## Adding models to a ride

To get this to show up on a ride, set the following settings with `/rideadm [ridename] settings ...`   
`CUSTOM_MODEL_ENABLED` - set this to true to make it use custom models.   
`CUSTOM_MODEL_MATERIAL` - the item to use.   
`CUSTOM_MODEL_DATA` - the custom data set in the resource pack.  
And then reload the ride with `/rideadm [ridename] reload`

The ride will then spawn armour stands with the specified item instead of minecarts for the seats. 