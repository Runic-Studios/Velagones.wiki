# Game Server LifeCycles

[Agones documentation](https://agones.dev/site/docs/reference/gameserver/) includes the following useful diagram for understanding Game Server lifecycles:
![](https://agones.dev/site/diagrams/gameserver-states.dot.png)

Our general flow for Velagones is:
- PORTALLOCATION/CREATING/STARTING: This is before Agones has created a pod/Agones sidecar for our game server
- REQUESTREADY: This is the state that the server is in up until Velagones has detected we have finished server startup and are ready for players
  - Velagones tracks this using `ServerReadyEvent` in paper
- READY: Velagones has indicated that we are actively ready to receive players, but none have joined yet (or all have left)
  - Servers in this state **can be terminated** by Agones for rolling deployments
- ALLOCATED: Velagones indicates to Agones that at least one player has joined and this server is occupied
  - Servers in this state **cannot be terminated** by Agones for rolling deployments
    - This can cause them to get stuck if you don't have sufficient replicas! Be careful here
  - Servers in this state are also not counted by the built-in Agones autoscaler as available capacity, but the smart Velagones autoscalers recognize that these servers could have additional space.
- UNHEALTHY: Velagones is not responsible for this state, but it will cause your server to be terminated by Agones.
  - Agones may move your server into this state if the controller loses contact with it.
- SHUTDOWN: State that either Agones moves your server into, or can be triggered via `/velagones shutdown`.
  - Agones briefly will move terminating servers into this state (while Velagones waits for paper to terminate)

