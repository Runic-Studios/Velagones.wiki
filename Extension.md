
# What do Velagones Extensions Do?

Note that to do the following you <b>do NOT</b> need to create a Velagones extension:
- Custom the built-in autoscaler
  - You can modify when it chooses to scale up, by how much, how much total capacity we want, etc.
  - To do this, see [Configuring Autoscalers](Autoscaler)
- Use basic logic to determine which Paper server new players are routed to
  - See [Configuring Velocity Velagones](Getting-Started#velocity-velagones) for how to configure a <b>packed</b> or <b>distributed</b> server selector.
- Add and configure more fleets
  - See [Configuring Velocity Velagones](Getting-Started#velocity-velagones) for how to add and configure more individual fleets

You <b>do</b> need to create a Velagones extension to do the following:
- Create a custom autoscaler with your own logic/timings
- Create a more customizable server selector for routing new players
  - Note that differentiating between fleets when using the built-in server selectors it not currently support and <b>would</b> require a Velagones extension.
- Write custom deactivation logic for Paper servers
  - This can include things like automatically kicking players once a timer runs out
- Write custom activation logic for Paper servers
  - This can include things like passing on activation state to your plugins
- Manage "rogue" game servers
  - These are game servers assigned to a fleet that Velagones is not aware of (in its config), or not part of a fleet at all
  - You must have the `track-rogues` setting in Velagones config set to `true`, check [Getting Started](Getting-Started) for more configuration information.

For any of these use cases, you must create an <b>additional</b> plugin for either Velocity, or Paper, or both. 
- Velocity (modify autoscaling, server selecting logic, and more)
- Paper (modify activation or deactivation logic)

Note that <b> it is recommend you write your extension in Kotlin</b>, as this is the language that Velagones is written in. Java extensions should work as well, but the API may not be exposed as clearly.

# Extending Velocity Velagones

Add to your `build.gradle.kts`:
```kotlin
repositories {
    maven("https://nexus.runicrealms.com/repository/maven-releases/")
}
dependencies {
    compileOnly("com.runicrealms.velagones:velagones-velocity:LATEST_VERSION")
}
```

To create a plugin that adds additional configuration, add the following `@Dependency` to your plugin declaration:
```kotlin
@Plugin(
    id  =  "velagones-extension",
    name  =  "My Velagones extension",
    version  =  "0.0.1",
    dependencies  = { @Dependency(id  =  "velagones") }
)
class  VelocityExtensionPlugin @Inject constructor(...) {
    // ...
}
```

## Creating a custom Autoscaler on Velocity Velagones

1) Create an implementation of the `Autoscaler` class with your custom logic:
```kotlin
class MyAutoscaler: Autoscaler {
	/**
	 * Calculates our target server amount based off of the current player count and number of
	 * active servers.
	 *
	 * If the number returned is below the activeServerCount, we will scale down by that different.
	 * If the number returned is above the activeServerCount, we will request from Agones to receive
	 * that many more game servers.
	 *
	 * playerCount includes players connected to deactivated servers.
	 */
	fun calculate(playerCount: Int, activeServerCount: Int): Int {
	    // ...
	}
}
```
2) Register a configuration listener to inject the custom autoscaler:
```kotlin
@Subscribe
fun onVelagonesPreInitialize(event: VelagonesPreInitializeEvent) {
    event.registerCustomAutoscaler("my-autoscaler", MyAutoscaler())
}
```

3) Reference this custom autoscaler in your fleet specification in the `config.yml` for Velocity Velagones:
```yaml
fleets:
  - name: "my-game-fleet"
    serverCapacity: 20
    autoscaler:
      hostPort: 7070  # Required
      minServers: 1  # Required
      type: my-autoscaler  # Must match your registerCustomAutoscaler ID
```
Note that adding your own configuration options for your custom autoscaler must be done by you, in your extension plugin, and cannot come through the `config.yml` of Velocity Velagones.

4) Ensure that the Agones controller can access your autoscaler by following the [Fleet Configuration](Getting-Started#fleet-configuration) steps.
This is required for all autoscalers, not just custom ones.

## Creating a Custom Server Selector on Velocity Velagones

1) Create an implementation of the `ServerSelector` class with your custom logic:
```kotlin
class MyServerSelector: ServerSelector {
    /**
     * Using a list of the currently active Velagones-aware servers, selects which one the player
     * should connect to.
     *
     * Is only executed on the underlying Velocity PlayerChooseInitialServerEvent. Does not execute
     * when a player transfers between servers, only on initial connection.
     *
     * Deactivated servers are not considered, but activeServers are not guaranteed to have
     * capacity.
     */
    fun selectServer(player: Player, activeServers: Collection<VelagonesGameServer>): ServerSelector.Response {
        // ...
    }
}
```
2) Register a configuration listener to inject the custom server selector:
```kotlin
@Subscribe
fun onVelagonesPreInitialize(event: VelagonesPreInitializeEvent) {
    event.registerCustomServerSelector(MyServerSelector())
}
```

## Handle Velocity Velagones Discover/Deactivate/Remove
Called after successful discovery (and registering in the Velocity proxy) of a Paper server:
```kotlin
@Subscribe
fun onVelagonesDiscoverServer(event: VelagonesDiscoverServerEvent) {
    // ...
    // Can use event.server
}
```

Called after Velagones has notified that a server should be deactivated (usually due to autoscaling down):
```kotlin
@Subscribe
fun onVelagonesDeactivateServer(event: VelagonesDeactivateServerEvent) {
    // ...
    // Can use event.server
}
```

Called <b>just before</b> Velagones removes a server from the Velocity proxy, but after it has removed it from its internal registry (usually due to the server shutting down):
```kotlin
@Subscribe
fun onVelagonesRemoveServer(event: VelagonesRemoveServerEvent) {
    // ...
    // Can use event.server
}
```

## List All Velagones Servers
If you want to get a list of servers Velocity is connected to, this is possible through the Velocity API. But if you do this instead through the Velagones API, you will also be aware of their group/fleet IDs and other Velagones details like their capacity.
```kotlin
private lateinit var velagonesAPI: VelagonesAPI

@Subscribe
fun onVelagonesInitialize(event: VelagoneInitializeEvent) {
    velagonesAPI = event.velagonesAPI // Retrieve API instance on initialize
}

fun myFunction() {
    for (velagonesGameServer in velagonesAPI.getGameServers()) {
        val groupID = velagonesGameServer.group
        val registeredServer = velagonesGameServer.registeredServer
        val capacity = velagonesGameServer.capacity // this is Int.MAX_VALUE for rogues
        // ...
    }
}
```

# Extending Paper Velagones

Add to your `build.gradle.kts`:
```kotlin
repositories {
    maven("https://nexus.runicrealms.com/repository/maven-releases/")
}
dependencies {
    compileOnly("com.runicrealms.velagones:velagones-paper:LATEST_VERSION")
}
```

To create a plugin that adds additional configuration, add the following to your `plugin.yml`: to your plugin declaration:
```properties
main: me.example.VelagonesExtensionPlugin
name: VelagonesExtension
version: 0.1.0
depend: [velagones]
```

## Handling Paper Velagones Discover/Deactivate
Called when received a deactivation notice from Velocity Velagones (we won't get new players, server will shut down once empty):
```kotlin
@EventHandler
fun onVelagonesDeactivate(event: VelagonesDeactivateEvent) {
    // ...
    // event.immediate indicates if we are shutting down immediately, 
    // regardless of if there are players online
}
```
Called when received a discovery notice from Velocity Velagones (we have been added to the proxy):
```kotlin
@EventHandler
fun onVelagonesDiscover(event: VelagonesDiscoverEvent) {
    // ...
    // event.name is the resource name of this game server in kubernetes
}
```