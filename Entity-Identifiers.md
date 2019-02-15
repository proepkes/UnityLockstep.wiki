There exist two different 'types' of entities in the game-context:

1. Backup-Entity - used for rollbacks. These entities have a 'Backup'-Component.
1. Game-Entity - the actual entities in the game that are rendered etc. These entities have the 'LocalId'-Component

A Game-Entity has a total of three ID-Components:

1. **LocalId**: This ID is a primary key for every "active" entity in the game. It must only be used to reference entities in the local simulation. It is NOT synchronized for anyone else. For example: this ID is used by Backup-entities to store a reference to it's owner. It can also be used from external services to keep a reference to a game-entity

1. **ActorID** + **ID**: In UNET this would be the 'NetworkID'. It's a composite key of the actor that spawned the entity and a per-actor-unique ID. If, for example, you want to send a selection-command to other players, you'll have to use the ID-field. The framework will add the player's ActorID automatically to the command.