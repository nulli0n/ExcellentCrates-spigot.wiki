There are a bunch of placeholders related to certain plugin objects, which you can use in configs and messages.

<blockquote>
⚠ <b>Warning:</b> These placeholders are available inside the plugin configs only! Click <a href="https://github.com/nulli0n/ExcellentCrates-spigot/wiki/PlaceholderAPI">here</a> for a list of <b>PlaceholderAPI</b> placeholders.
</blockquote>

# Crate Placeholders
* `%crate_id%` - Crate unique identifier (file name).
* `%crate_name%` - Crate display name.
* `%crate_permission_required%` - Displays if crate requires permission.
* `%crate_permission%` - Crate permission node.
* `%crate_animation_config%` - Crate animation config name.
* `%crate_preview_config%` - Crate preview config name.
* `%crate_open_cooldown%` - Formatted open cooldown time.
* `%crate_open_cost%` - Formatted open costs.
* `%crate_last_opener%` - Display name of the latest player opened the crate.
* `%crate_last_reward%` - Display name of the latest reward rolled in the crate.

### Editor only
* `%crate_key_ids%` - List of key ids attached to the crate.
* `%crate_pushback_enabled%` - Displays if crate pushback is enabled.
* `%crate_hologram_enabled%` - Displays if crate hologram is enabled.
* `%crate_hologram_template%` - Attached hologram template id.
* `%crate_locations%` - List of block location attached to the crate.
* `%crate_effect_model%` - Model name of the crate block effect.
* `%crate_effect_particle_name%` - Particle name of the crate block effect.
* `%crate_effect_particle_data%` - Particle data of the crate block effect.

# Key Placeholders
* `%key_id%` - Key unique identifier (file name).
* `%key_name%` - Key display name.
* `%key_virtual%` - Displays if key is virtual key.

# Reward Placeholders
* `%reward_id%` - Reward unique identifier.
* `%reward_name%` - Reward display name.
* `%reward_weight%` - Reward raw chance (weight).
* `%reward_real_chance%` - Reward actual chance (NOT weight, depends on chances of other rewards).
* `%reward_broadcast%` - Displays if reward will broadcast a message on win.
* `%reward_preview_name%` - Reward preview item display name.
* `%reward_preview_lore%` - Reward preview item lore.
* `%reward_commands%` - List of reward commands that will be executed on win.
* `%reward_win_limit_amount%` - Reward win limit amount.
* `%reward_win_limit_cooldown%` - Reward win cooldown.
* `%reward_rarity_name%` - Name of the reward rarity.
* `%reward_rarity_chance%` - Reward rarity chance (weight).