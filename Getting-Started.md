
# Setup

## Agones

This tutorial is assuming that you already have [installed Agones](https://agones.dev/site/docs/installation/) in your cluster.
A few things to note:
- Agones should be installed in a separate namespace from where your game servers and proxy will be. By default this is `agones-system`.
- If you are using a version of Agones older than 1.49.0, then you may need to [enable the `PortPolicyNone` feature flag](https://agones.dev/site/docs/guides/feature-stages/).
- Your cluster nodes should have an ExternalIP or ExternalDNS field. These will be assigned by Agones to your game servers, and are necessary for players to connect.

## Game Namespace

A sample set of the following manifests can be found [here](https://github.com/Runic-Studios/Velagones/tree/main/example/manifest).

The following resources should be all deployed in one <b>separate</b> namespace from Agones. This tutorial will call it `game`.
- The Velocity Proxy as a Kubernetes Deployment with one replica.
  - You can only have one proxy per namespace, but different namespaces can use different proxies with different Velagones configurations.
- A service to expose the Velocity proxy.
- An Agones "Fleet" with specific configurations for Velagones to use. Read more below in [Fleet Configuration](#fleet-configuration).

You will also need the following RBAC resources:
- An RBAC configuration for the Velocity proxy to be able to: `get`, `list`, and `watch` all `gameservers` resources (apiGroup `agones.dev`) in your namespace.
- A Service Account called `agones-sdk` with permissions to:
  - `get`, `list`, `watch` and `patch` all `pods` and `endpoints` in your namespace
  - `create`, `patch`, and `update` all `events` in your namespace
  - `get`, `list`, `watch` and `patch` all `gameservers` (apiGroup `agones.dev`) in your namespace

Finally,
- (Optionally) one Agones `FleetAutoscaler` for each fleet if you enable Velagones autoscaling for that fleet
  - This should access the Velocity Service on `/autoscale` with a port of your choice (default 7070).

A sample set of these manifests can be found [here](https://github.com/Runic-Studios/Velagones/tree/main/example/manifest).


## Ingress

You may need to configure some way for your Velocity Service to be accessible from outside the cluster so players can connect.
This tutorial assumes you have done so with [Traefik](https://traefik.io/traefik/), but you can use any Ingress Controller you'd like.

# Installation

Velagones needs to be installed in two locations:
- Download the [`Velagones-Velocity`](https://github.com/Runic-Studios/Velagones/releases/latest) jar from our releases page and install it as a Velocity proxy plugin inside a docker image with Velocity installed
  - We have tested with Velocity 3.4.0, but later versions may work as well
- Download the [`Velagones-Paper`](https://github.com/Runic-Studios/Velagones/releases/latest) jar from our releases page and install it as a Paper proxy plugin inside your Paper docker image
  - We have tested with Paper #222 for Minecraft 1.12.4, but later versions may work as well

# Configuration

## Velocity Velagones
In your Velocity image, create a file under `plugins/velagones/config.yml`.

Here is a sample version of the configuration you can create:
```yaml
selector:
  type: distributed

fleets:
  - name: "my-game-fleet"
    serverCapacity: 20
    autoscaler:
      type: disabled
 
track-rogues: false
```

- The `selector.type` key defaults to `distributed`: this dictates how we will select the server for each new player to connect to.
  - `distributed`: always choses the server (from any fleet) that has the fewest players
  - `packed`: attempts to fill up each server up to a target capacity before moving on to filling up an empty one
    - If you select `packed`, then another key `selector.packed.targetCapacity` is required. This is the target percentage of the maximum capacity we should attempt to fill up each server with.
    - For example, if each server has a 20 player capacity, setting this to 0.8 results in the selector attempting to fill up each server with 16 players.

- You must add an item to the `fleets` list for each Agones fleet you deploy in the <b>same namespace</b>.
  - The `name` key must be identical to the resource name you gave your Agones fleet.
  - The `serverCapacity` key indicates how many players each server in this fleet can hold.
  - The `autoscaler.type` key is required.
    - `disabled`: Velagones will not attempt to autoscale your fleet, and will not create more replicas in this fleet.
    - `default`: the Velagones built-in autoscaler will be active. For more information on configuring autoscalers, check out [Configuring Autoscalers](Autoscaler)

- The `track-rogues` value is optional and defaults to `false`. For more information, check [Tracking Rogues](#tracking-rogue-game-servers).

## Fleet Configuration

Note that you can add multiple fleets inside one namespace and have Velagones connect servers in all of them to the Velocity proxy.

Here is a sample fleet (identical to the one in the [example resources](https://github.com/Runic-Studios/Velagones/tree/main/example/manifest)):
```yaml
apiVersion: agones.dev/v1
kind: Fleet
metadata:
  name: my-game-fleet
  namespace: game
spec:
  replicas: 1
  template:
    spec:
      health:
        initialDelaySeconds: 120
      ports:
        - name: game
          containerPort: 25565
          protocol: TCP
          container: game-container
          portPolicy: Dynamic
        - name: grpc
          containerPort: 50051
          protocol: TCP
          container: game-container
          portPolicy: None
      template:
        spec:
          containers:
            - name: game-container
              image: my-paper-image:latest  # Replace with your paper image
              env:
                - name: VELAGONES_GRPC_PORT
                  value: "50051"
```

Note the following:
- <b>You are required to create two port bindings called `game` and `grpc`</b>. You cannot change these names.
  - `name: game`:
    - Must have `portPolicy: Dynamic` (Agones automatically chooses host ports)
    - Must have `protocol: TCP`
    - Choose the port your container runs Minecraft on (probably 25565)
  - `name: grpc`:
    - Must have `portPolicy: None` (Agones does not choose any host port)
    - Must have `protocol: TCP`
    - Choose the port you would like to have gRPC listen on (recommended 50051).
      - This must be the same as the `VELAGONES_GRPC_PORT` environment variable.
- The `VELAGONES_GRPC_PORT` environment variable is required and must be set to the same value as the `grpc` port's `containerPort` value.
- The `health.initialDelaySeconds` value in the game server spec should be set to a liberal estimate of how much time you think your server takes to startup (including all the paper plugin loading).
  - Setting this value too low will cause your game servers to be terminated before they finish starting up.

## Tracking Rogue Game Servers
- "Rogue" game servers are those that either have a fleet identifier which Velagones is not aware of (i.e. not in Velagones config), or is not part of a fleet at all.
  - By default, Velagones ignores such servers.
- When you enable the `track-rogues` setting in Velagones config, we will attempt to reach out to these servers and connect them to the Velocity server, with some important caveats:
  - Rogue game servers (obviously) don't have autoscalers or capacity limits that Velagones can track
  - Rogue game servers will **never be routed** any players by the server selectors, unless you configure a custom server selector.
  - They will appear to have group ID `velagones-rogues` in the code
- Tracking rogues is useful if you are going to write a [Velagones Extension](Extension) that can make use of these game servers, since they can be seen in the [Velagones API](Extension).

## Velagones Commands
Velagones includes a `/velagones` command on Paper servers (requires the `velagones.command` permission).
- With no arguments (or with "status") it will print the current state of the paper server (READY/ALLOCATED/SHUTDOWN/UNHEALTHY/etc). See [Understanding Game Server Lifecycle](Lifecycle) for more information.
- Writing `/velagones ready` or `/velagones shutdown` or `/velagones allocate` will immediately update the status of the gameserver with the Agones SDK
- WARNING: this is a dangerous command!
  - Doing `/velagones shutdown` will cause the Agones controller to immediately terminate this instance (gracefully).
  - Doing `/velagones ready` will allow the Agones controller to terminate this server during rolling updates.

# Additional Configuration

Autoscaler configuration is detailed [here](Autoscaler).

Server selector configuration (packed or distributed) is quite limiting, as it only works on networks where all servers are identical and it doesn't matter which one players connect to (i.e. there is no matchmaking or separate server types). To instead create a custom Server Selector, look [here](Extension)
