# Developer API
> Added in v1.8.0

ccRides implements a basic developer API that allows you to interact with the rides.

[Full JavaDocs](https://docs.clownercraft.net/ccRides-API/)

It is expected that this API will be expanded and added to in the future,   
please let me know any specific requests you have on the [support discord](https://discord.gg/zr5jStNQAn). 

There are two main ways to interact with the API:
- Getting an instance of the `ccRidesAPI` class
- Through events

## Adding ccRides to your project

Maven:
```xml
<repositories>
    <repository>
        <id>ccDev-repo</id>
        <url>TBC</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>net.clownercraft</groupId>
        <artifactId>ccRides-API</artifactId>
        <version>BETA-0.1</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```
Don't forget to add `ccRides` as a dependency in your plugin.yml!

## Getting the API class

The ccRidesAPI class offers methods to get ride objects, or fastpass balances. 

To get the ccRidesAPI class, use the static method `ccRidesAPI.getApi()`
> NB: This method returns null if you don't have the ccRides plugin installed/running (or an older version of it)

You can then use `getApiVersion()` to verify the plugin is running a matching API version.   
The latest API version is currently `BETA-0.1`

## Events
ccRides includes 4 main events:
- **RideEnterEvent** - called when a player gets onto a ride. 
- **RideCountdownStartEvent** - Called when a ride triggers it's automatic start countdown (ie. once there are enough players)
- **RideStartEvent** - Called when a ride starts running
- **RideStopEvent** - Called when a ride stops (for any reason)