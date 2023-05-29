The main plugin command name can be changed in the `config.yml`. By default it's `excellentcrates` or `crates`.

**[]** - Optional, **<>** - Required

* `/crate [help]` - List of all plugin commands.
* `/crate reload` - Reload the plugin.
* `/crate drop <crateId> <world> <x> <y> <z>` - Drop crate at specified location in the world.
* `/crate forceopen <crateId> [player]` - Force player to open a crate.
* `/crate give <player> <crateId> [amount]` - Give crate to a player.
* `/crate key [help]` - List of all **key** sub-commands.
    * `/crate key give <player> <key> [amount]` - Give key to a player.
    * `/crate key giveall <key> [amount]` - Give key to all online players.
    * `/crate key take <player> <key> [amount]` - Take keys from a player.
    * `/crate key set <player> <key> [amount]` - Set keys amount for a player.
    * `/crate key show [player]` - View player's crate keys.
* `/crate menu <menu> [player]` - Open crate menu (for a player).
* `/crate preview <crate> [player]` - Open crate preview (for a player).
* `/crate resetcooldown <player> <crate>` - Reset player's crate open cooldown.
* `/crate resetlimit <player> <crate> <reward>` - Reset player's reward win limit for a crate (or reward).