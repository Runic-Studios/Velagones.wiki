# Velagones Internals

Understanding how Velagones orchestrates communicates between:
- The Velocity Proxy
- The Kubernetes API
- The Agones SDK and API
- All fleet Paper Servers

Is important if you want to extend Velagones' functionality.

## Game Server Deactivation

As detailed briefly in the [Autoscaler Configuration](Autoscaler), game servers in Velagones can either be "active" or "deactivated".

Velagones' default behaviour is to only deactivate servers when it tries to scale them down. 

- Deactivated servers will not receive new players
- Deactivated servers will not be considered in autoscaler calculations
- Deactivated servers are instructed to shut down once all their players have left

Note that:

- Deactivated servers do not shutdown immediately, or initiate any sort of countdown until shutdown.
- Deactivated servers are not reactivated at any point. Velagones will opt instead to create new servers instead of recycling old ones.

## Agones Game Server States

As detailed in the [Agones Game Server state diagram](https://agones.dev/site/docs/reference/gameserver/#gameserver-state-diagram), each game server can have a different state registered in Agones.

We only care about three:
- SCHEDULED: GameServer pod has started, but Paper hasn't finished loading yet
- READY: The Velagones Paper plugin has marked the server as ready to receive players
- UNHEALTHY/SHUTDOWN: The Velagones Paper plugin has either stopped responding, or indicated that we should shutdown the server (likely due to deactivation and all the players leaving).

Note that:
- These states do not include our ACTIVATED/DEACTIVATED states that Velagones has created. These are defined within Velagones only.
- We are not using the ALLOCATED state that Agones provides. If you are interested in building match-making or mini-games with specific servers dedicated to certain players, you may want to look into incorporating this through a Velagones extension.

# Velagones Communication

- Velagones starts a gRPC server on each Paper Server so that the Velagones Velocity plugin can query it for discovery or deactivation.
- Velagones (optionally) starts one autoscale webhook endpoint on the Velocity service for Agones FleetAutoscalers to contact.
- Velagones on Velocity watches the namespace it is in for updates to any GameServer resource
- Velagones on Paper communicates with the Agones SDK sidecar for updating health checks and providing state information (READY/SHUTDOWN)

Here is a diagram:

![velagones](https://github.com/user-attachments/assets/e40bca90-6551-4981-893e-8a8593659495)
