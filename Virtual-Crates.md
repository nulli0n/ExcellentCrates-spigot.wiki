With **ExcellentCrates** it's possible to create virtual crates too! By virtual crates we mean GUI crates without item stacks given to players and crate blocks in the world.

Inside **ExcellentCrates** plugin folder, you will see a `/menu/` sub-folder. This is where we create custom GUIs for our virtual crates. By default, there is one example called `default.yml`. GUI config is almost the same as in other [NexEngine](https://github.com/nulli0n/NexEngine-spigot/wiki/Menu-Config) plugins. Feel free to change it for your needs or create as many menu configs as you wish!

To add your crates here, take a look at the `Slots` section under `Crate` section:
```yaml
    Slots:
      emerald: 20
      golden: 22
      diamond: 24
```
It's simple `crate_id`:`slot`. So, in default configuration, we have `emerald`, `golden` and `diamond` crates at `20`, `22` and `24` inventory slots.