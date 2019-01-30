Current state:
For any change that happened during a tick, a separate GameEntity ('shadow') with a ReferenceId component is created. In addition to the entity-reference it also stores the current tick in which the change occured.

If a rollback is requested, the program will look for entities with ReferenceId-Components that have a tick value higher than the requested tick. These changes have to be reverted.

The problem with the current state is the handling of entity-ids. Currently every entity gets a unique ID when it gets created. If a player advances in his local simulation and executes a commands which affects entites, the referenced entity-ids may not match up anymore when another player receives the command and rolls back his simulation (..and executes the command afterwards)

Solution (WIP): 
An entity is described not only with a single ID but with PlayerId+ID
So there can be multiple entities with ID 123 but it is possible to distinguish between them with the playerId.

To make things even more complicated we will have 3 IDs in the end:

ID: Primary index, only for local stuff, used by services to identify the entity

GameID & PlayerID: Unique in combination 

If a player executes a command he has to reference the GameID. The playerID will be automatically added by the core and distributed to other players.

q.e.d.