General
* If the village has run out of wood, a special "Twigs" entity will be randomly added, that can provide 1 wood

Phase 1: Survival Camp
* Trigger: none
* Entities
  * Campfire
    * Actions: FeedFire, huddle (1st version of the relax/sleep action)
    * Goals: Wood stock pile = x
  * Forest
    * Actions: Gather firewood

Phase 2: Settlement
* Trigger: 5 days
* General - somehow this should be handled by the orchestrator???
  * Goals
    * 1 House for every agent
  * Actions
    * Build house
* Entities
  * House
    * Actions: Relax/sleep, settle (will a assign an unoccupied house to an agent)
  * Storehouse
    * Actions: Store, Collect
    * Goals: Stored x = y

Phase 3: Agriculture & Industry
* Trigger: Houses and store house built
* Entities
  * Mine
    * Actions: Mine Ore
  * Farm
    * Actions: PlowField, HarvestCrops