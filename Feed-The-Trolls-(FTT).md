## Requirements
**Plugin Dependencies**

* [Left4DHooks](https://forums.alliedmods.net/showthread.php?t=321696)
* [Scene Processor](https://forums.alliedmods.net/showthread.php?p=2147410) (Optional) 
* [Actions](https://forums.alliedmods.net/showthread.php?t=336374) (Optional) 
* [Modified L4D Antirush](#l4d_anti_rush) (Optional) 

For a list of trolls and troll combinations, see [https://admin.jackz.me/docs/ftt](https://admin.jackz.me/docs/ftt)

## Commands
  * `sm_fta [player]` - The main command, opens a menu to select a troll to apply, with modifiers and flags
  * `sm_ftr [player]` - Removes all active trolls from a player
  * `sm_ftc [player]` - Opens a menu to select a combo of trolls
  * `sm_ftl` - Lists all players that have a mode applied.
  * `sm_ftm` - Lists all troll options & their descriptions
  * `sm_mark` - Toggles marking a player to be banned when they fully disconnect
  * `sm_insta [player] [special]` - (No arguments opens menu) - Spawns a special via the director that will only target the victim
  * `sm_inface [player] [special]` - Identical to above, but special will be spawned as close as possible to survivor. Boomers auto explode, jockeys on their head, etc.
  * `sm_bots_attack <player> [target health]` - Slightly broken, but makes all bots shoot at player until they hit X health or a timeout is reached. Turn on `sb_friendlyfire` for it to be effective.
  * `sm_stagger <player>` - Makes a player stagger, shortcut to the Stagger troll
  * `sm_witch_attack <player>` - Makes all witches aggro on the player 
    - WARN: Can cause crashes when re-targeting a chasing witch
  * `sm_scharge <player> [timeout in seconds]` - Smart charge, waits until no obstructions or players in the way, then spawns a charger behind them to charge them.
  * `sm_healbots <player> [# bots or 0 default]` - Makes n amount of bots chase a player down to heal them. Won't stop until they are healed, they die, or you run command again.
  * `sm_csplat <player> <top/front/back> - Shortcut to Car Splat. Spawns car in top/front/back that hits the player`

## Convars
  * `sm_ftt_autopunish_mode <#>` - (Not used, WIP) Sets the modes that auto punish will activate for. 1 -> Early crescendo activations
  * `sm_ftt_autopunish_action <#>` - Which actions will autopunish activate? Add bits together. 0=None, 1=TankMagnet 2=SpecialMagnet 4=Swarm 8=VomitPlayer
  * `sm_ftt_autopunish_expires <0...>` - How many minutes (in gameticks) until autopunish trolls are removed. 0 for never.