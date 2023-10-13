Here is the list of all plugin permissions.

* `excellentcrates.*` - Access to all plugin functions.
* `excellentcrates.crate.[crateId]` - Allows to open certain crate.
* `excellentcrates.massopen` - Allows to use Mass Open feature. _(given by default)_
* `excellentcrates.command.*` - Access to all plugin commands.
    * `excellentcrates.command.drop` - Access to **/crate drop** command.
    * `excellentcrates.command.dropkey` - Access to **/crate dropkey** command.
    * `excellentcrates.command.forceopen` - Access to **/crate forceopen** command.
    * `excellentcrates.command.give` - Access to **/crate give** command.
    * `excellentcrates.command.key` - Access to **/crate key** command.
    * `excellentcrates.command.key.give` - Access to **/crate key give** and **/crate key giveall** commands.
    * `excellentcrates.command.key.take` - Access to **/crate key take** command.
    * `excellentcrates.command.key.set` - Access to **/crate key set** command.
    * `excellentcrates.command.key.show` - Access to **/crate key inspect** command.
    * `excellentcrates.command.key.show.others` - Access to **/crate key inspect** command on other players.
    * `excellentcrates.command.menu` - Access to **/crate menu** command.
    * `excellentcrates.command.menu.others` - Access to **/crate menu** command on other players.
    * `excellentcrates.command.preview` - Access to **/crate preview** command.
    * `excellentcrates.command.preview.others` - Access to **/crate preview** command on other players.
    * `excellentcrates.command.resetcooldown` - Access to **/crate resetcooldown** command.
    * `excellentcrates.command.resetlimit` - Access to **/crate resetlimit** command.
* `excellentcrates.bypass.*` - Bypass all plugin restrictions and limitations.
    * `excellentcrates.bypass.crate.open.cost.*` - Bypass all crate open costs.
        * `excellentcrates.bypass.crate.open.cost.[currency]` - Bypass crate open cost for specified currency.
    * `excellentcrates.bypass.crate.opencooldown` - Bypass crate open cooldown.
    * `excellentcrates.bypass.reward.limit.amount` - Bypass reward win limit amount.
    * `excellentcrates.bypass.reward.limit.cooldown` - Bypass reward win cooldown.