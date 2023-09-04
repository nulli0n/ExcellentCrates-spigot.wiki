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
* `%crate_opening_cooldown%` - Formatted opening cooldown time.
* `%crate_opening_cost_money%` - Crate opening money cost.
* `%crate_opening_cost_exp%` - Crate opening exp levels cost.
* `%crate_key_ids%` - List of key ids attached to the crate.
* `%crate_item_name%` - Crate item display name.
* `%crate_item_lore%` - Crate item lore.
* `%crate_block_pushback_enabled%` - Displays if crate pushback is enabled.
* `%crate_block_hologram_enabled%` - Displays if crate hologram is enabled.
* `%crate_block_hologram_offset_y%` - Crate hologram location Y offset.
* `%crate_block_hologram_text%` - Crate hologram text.
* `%crate_block_locations%` - List of block location attached to the crate.
* `%crate_block_effect_model%` - Model name of the crate block effect.
* `%crate_block_effect_particle_name%` - Particle name of the crate block effect.
* `%crate_block_effect_particle_data%` - Particle data of the crate block effect.

# Crate Key Placeholders
* `%key_id%` - Key unique identifier (file name).
* `%key_name%` - Key display name.
* `%key_virtual%` - Displays if key is virtual key.
* `%key_item_name%` - Key item display name.

# Crate Reward Placeholders
* `%reward_id%` - Reward unique identifier.
* `%reward_name%` - Reward display name.
* `%reward_chance%` - Reward chance (weight).
* `%reward_real_chance%` - Reward actual chance (NOT weight, depends on chances of other rewards).
* `%reward_broadcast%` - Displays if reward will broadcast a message on win.
* `%reward_preview_name%` - Reward preview item display name.
* `%reward_preview_lore%` - Reward preview item lore.
* `%reward_commands%` - List of reward commands that will be executed on win.
* `%reward_win_limit_amount%` - Reward win limit amount.
* `%reward_win_limit_cooldown%` - Reward win cooldown.
* `%reward_rarity_name%` - Name of the reward rarity.
* `%reward_rarity_chance%` - Reward rarity chance (weight).

# User Placeholders (with reward context)
* `%user_reward_win_limit_amount_left%` - Displays amount of possible reward wins.
* `%user_reward_win_limit_expire_in%` - Displays time a player have to wait to be able to win this reward again.