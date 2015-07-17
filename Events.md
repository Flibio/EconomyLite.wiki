Events are the first step in the EconomyLite API. They are registered with Sponge and you implement them just as you would any other event. Just be sure to add the EconomyLite JAR as a dependency.

## BalanceChangeEvent
Called whenever a player's balance is changed.
### Methods
`getPlayerName()` - Returns the name of the player whose balance changed