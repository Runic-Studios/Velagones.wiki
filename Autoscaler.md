# Velagones Default Autoscaler

For any fleet that you configure in the Velocity Velagones `config.yaml`, you can attach an autoscaler by setting `autoscaler.type` to `default`.

For example
```yaml
fleets:
  - name: "my-game-fleet"
    serverCapacity: 20
    autoscaler:
      hostPort: 7070
      minServers: 1
      type: default
      default:
        capacityFactor: 1.5
        up:
          minPlayersBefore: 10
          minSecondsBefore: 120
        down:
          minSecondsBefore: 300
          hysteresis: 1.2
```

A few things to note:
- If `autoscaler.type` is set to `default` (and not `disabled`), then the fields `hostPort`, `minServers`, and `default` are all <b>required.</b>

### `serverCapacity`:
- Indicates how many players each server in this fleet can hold.
- All servers in the fleet are required to have the same capacity.
  - You must configure separate fleets with separate autoscalers if their capacities differ.

### `autoscaler.hostPort`:
- This is the port on which the autoscaler webhook will run.
- Each fleet must have a different hostPort. We recommend 7070, 7071, 7072, etc.
- You must create an Agones `FleetAutoscaler` resource like so:
```yaml
apiVersion: "autoscaling.agones.dev/v1"
kind: FleetAutoscaler
metadata:
  name: my-game-fleet-autoscaler  # Separate one for each fleet
spec:
  fleetName: my-game-fleet  # Should match the name of your fleet
  policy:
    type: Webhook
    webhook:
      service:
        name: velocity-svc  # Must match the name of your Velocity service!
        path: /autoscale  # Must be exactly /autoscale
        port: 7070  # Must match the hostPort value that you set!
```
- Agones will periodically query this endpoint to check for autoscaling requests.

### `autoscaler.minServers`:
- This is the minimum amount of servers that should exist in the fleet at any point in time.
- This must match the `spec.replicas` value that you set in your fleet resource.

### `autocaler.default`:

The Velagones default autoscaler can fit many use-cases. It primarily scales off of player count, and attempts to maintain a target capacity across the entire fleet.

Note that the player count that Velagones calculates is <b>specific only to players in the specified fleet</b>. Players and servers on another fleet will can be scaled separately by a different autoscaler.

All of the following fields are required for the default autoscaler:
- `autoscaler.default.capacityFactor`: Goal for how many players we should be able to hold across this fleet.
  - If `serverCapacity` is 20, capacity factor is 1.5, and we have 30 players connected, we would aim to support 45, and thus want to have 3 servers open.
- `autoscaler.default.up.minPlayersBefore`: Minimum number of players we must have across the network before triggering an scale up.
- `autoscaler.default.up.minSecondsBefore`: Minimum duration between scale up attempts.
- `autoscaler.default.down.minSecondsBefore`: Minimum duration between scale down attempts.
- `autoscaler.default.down.hysteresis`: Amount of "buffer capacity" we should need to keep before scaling down.
  - If server capacity is 30, capacity factor is 1.5, hysteresis is 1.2, and we have players 19 connected but 2 servers open, we <i>cannot</i> scale down until our player count decreases below `ceil(30 / 1.5 / 1.2) = 17`
  - This is to prevent constant scaling if we are on the boundary. Larger hysteresis values (up until 1.5) require larger dips in traffic before we scale down, and smaller values are more eager to scale down.

# Creating a Custom Autoscaler

Check [here](Custom-Autoscaler) for more details on (programatically) creating a custom autoscaler using the Velagones API.