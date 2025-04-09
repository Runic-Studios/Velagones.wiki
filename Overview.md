# What is Agones?

[Agones](https://agones.dev/site/docs/overview/) is an open-source project for deploying, hosting, scaling, and orchestrating dedicated game servers for multiplayer games, built on top of [Kubernetes](https://kubernetes.io/).

For Minecraft servers, Agones allows us to
- Easily spin up new containerized Minecraft servers.
- Scale our servers with player counts.
- Isolate different types of servers for different environments or for different uses.

And much, much more. 

Check out the [Agones docs](https://agones.dev/site/docs/overview/) for more information.

Make sure you are familiar with Agones concepts such as [Fleets](https://agones.dev/site/docs/reference/fleet/) and [GameServers](https://agones.dev/site/docs/reference/gameserver/).

# What is Velagones?

Velagones is an open-source project intended to specialize an Agones installation for running Minecraft servers. It does this by bridging the communication gap between the Velocity Proxy, the Kubernetes Cluster, the Agones API, and our Paper Servers.


Some issues that Velagones addresses is:
- When Agones starts up a new game server, how will the Velocity Proxy know to reach it in the Kubernetes Cluster?
- Based off of the number of Minecraft players we have, how will Agones know to scale up our fleet of servers?
- When a new player connects to the Velocity Proxy, how will we know which backend server to send them to?

Velagones is only compatible with the Velocity Proxy and Paper backend servers. Bungeecord-based proxies and simple spigot will not work.

Velagones is a project developed by Runic Studios for Runic Realms, but can be deployed for any setup intending to run Velocity and Paper servers using Kubernetes and Agones.

# Why use Velagones?

Kubernetes based deployment of game servers is easy with Agones. But enabling connection between the Velocity Proxy and the Paper Servers requires setup.

Velagones eliminates the need for any code to be written to connect these components together: it features out-of-the-box support for linking together your network of Agones-deployed servers with the proxy.

# Major Velagones Features

- Monitors the Kubernetes namespace for new game servers that have been created by Agones and connects them to the Velocity Proxy for players to connect to
- Indicates to Agones when we should scale up or down our servers with a out-of-the-box autoscaling logic.
- Routes new players to different game servers using customizable server-selector logic.

Additionally it,
- Makes every backend Paper server Agones-aware by enabling health checks, and marking it as ready in the Agones SDK.
- Features an easy to use API for extending Velagones for your own Minecraft network setup.