Events are used to detect when certain things happen in EconomyLite. They are registered with Sponge and you implement them just as you would any other event. Just be sure to add the EconomyLite JAR as a dependency.

## BalanceChangeEvent
Called whenever a player's balance is changed.
### Methods
`getPlayerUUID()` - Returns the UUID of the player whose balance changed