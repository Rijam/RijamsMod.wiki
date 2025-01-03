***
This page is up to date with [v1.2.8.0](https://github.com/Rijam/RijamsMod/releases)
***

Rijam's Mod adds a few Mod Calls

# Config calls
These calls return the value of the corresponding config.

| Call String	| Return Type | Info
| :-- 	        | :--         | :--
| `"VanillaVanityToArmor"` | `int` (enum) | 0 = All, 1 = Vanity Only, 2 = Armor Only, 3 = off
| `"TownNPCsCrossModSupport"` | `bool` |
| `"LoadDebugItems"` | `bool` |
| `"CatchNPCs"` | `bool` |

# World calls

| Call String	| Return Type | Info
| :-- 	        | :--         | :--
| `"savedHarpy"` | `bool` | If the Harpy has been rescued.
| `"intTravArrived"` | `bool` | If the Interstellar Traveler has arrived at least once. This is used so the player does not need to carry the Odd Device in their inventory again.
| `"hellTraderArrivable"` | `bool` | If a player has asked the Hell Trader to move in.
| `"boughtSnuggetPet"` | `bool` | If a player has _used_ a Snugget License.

## Interstellar Traveler Quests

| Call String	| Second Argument | Return Type | Info
| :-- 	        | :--             | :--         | :--
| `"intTravQuest"` | `"OddDevice"` | `bool` | Quest item: Odd Device; Reward: 2 gold
| `"intTravQuest"` | `"BlankDisplay"` | `bool` | Quest item: Blank Display; Reward: sells info Displays
| `"intTravQuest"` | `"TPCore"` | `bool` | Quest item: Teleportation Core; Reward: sells Rod of Discord
| `"intTravQuest"` | `"BreadAndJelly"` | `bool` | Quest item: Bread and Jelly; Reward: sells Rye Jam
| `"intTravQuest"` | `"MagicOxygenizer"` | `bool` | Quest item: Magic Oxygenizer; Reward: sells Breathing Pack
| `"intTravQuest"` | `"PrimeThruster"` | `bool` | Quest item: Prime Thruster; Reward: sells Rocket Booster

# Utility

| Call String	| Second Argument | Third Argument | Return Type | Info
| :-- 	        | :--             | :--            | :--         | :--
| `"GetNearbyResidentNPCs"` | `NPC` instance | `int` searchMode | `List<NPC>` | Returns a list of all of the Town NPCs within 25 tiles. `searchMode = 1`: Everything that could be a Town NPC, including Town Pets, Old Man, Traveling Merchant, and Skeleton Merchant. `searchMode = 2`: Town NPCs and Town Pets. Excludes Old Man, Traveling Merchant, and Skeleton Merchant. `searchMode = 3`: Only real Town NPCs. Excludes Town Pets, Old Man, Traveling Merchant, and Skeleton Merchant.

# Add to "Sets"
Similar to the vanilla ID.Sets. Set this for cross mod compatibility.

| Call String	| Second Argument | Return Type | Info
| :-- 	        | :--             | :--         | :--
| `"AddItemToIsJoustingLance"` | `int` type | `bool` | Returns true if the type was added. Used by the "Jousting Lances use Static Invincibility" to make the projectile use static invincibility instead of global.
| `"AddItemToIsLanternWeapon"` | `int` type | `bool` | Returns true if the type was added. Used by the lantern weapons to draw behind the player's back arm.
| `"AddItemToIsWhip"` | `int` type | `bool` | Returns true if the type was added.
| `"AddTileToPianos"` | `int` type | `bool` | Returns true if the type was added. Used by the _Pianist's Glove_ to determine what a Piano is.
| `"AddProjectileToRocketBoosterExtraUpdates"` | `int` type | `bool` | Returns true if the type was added. Used by the _Rocket Booster_ to add +1 extraUpdates to the projectile if the projectile has an extraUpdates of 0. After increasing the extraUpdates, the velocity will be halved.
| `"AddProjectileToRocketBoosterExtraUpdatesBlackList"` | `int` type | `bool`| Returns true if the type was added. Used by the _Rocket Booster_ to not apply extra updates to anything in the list.
