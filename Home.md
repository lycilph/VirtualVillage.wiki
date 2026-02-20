Welcome to the VirtualVillage wiki!

Architecture

Agents
* Performs actions
* Can have a role (this is used to filter actions, and maybe goals)

Entities
* Publishes actions (Forest -> chop wood)
  * Note: all entities should publish a MoveTo action

World
* Is the container for all entities and agents

Orchestrator
* This can modify the world. Has nodes that trigger based on conditions

Blackboard
* Goals are posted to the blackboard, which the agents use to select goals