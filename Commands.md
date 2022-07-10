The main plugin command name can be changed in the `config.yml`. By default it's `excellentcrates` or `crates`.

**[]** - Optional, **<>** - Required

* `/crate [help]` - List of all plugin commands.
* `/crate reload` - Reload the plugin.
* `/crate drop <crateId> <world> <x> <y> <z>` - Drop specified crate at specified location in the world.
* `/crate forceopen <crateId> [player]` - Force open specified crate (for a player).
* `/crate give <player> <crateId> [amount]` - Give specified amount of crate(s) to specified player. Use `*` to give to include online players.
* `/crate key [help]` - List of all **key** sub-commands.
    * `/crate key give <player> <keyId> [amount]` - Give specified amount of crate key(s) to specified player. Use `*` to give to include online players.
    * `/crate key take <player> <keyId> [amount]` - Take specified amount of crate key(s) from specified player. Use `*` to give to include online players.
    * `/crate key set <player> <keyId> [amount]` - Set specified amount of crate key(s) for specified player. Use `*` to give to include online players.
    * `/crate key show [player]` - View player's crate keys.
* `/crate menu <menuId> [player]` - Open specified crate menu (for specified player).
* `/crate preview <crateId> [player]` - Open preview GUI of specified crate (for specified player).
* `/crate resetcooldown <player> <crateId>` - Reset open cooldown of specified crate for specified player.
* `/crate resetlimit <player> <crateId> <rewardId>` - Reset reward win limit of specified crate (and reward) for specified player.