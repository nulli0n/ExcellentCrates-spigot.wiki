# Events
* `CrateOpenEvent` - Called when player is about to open a crate. _Cancellable_
* `CrateObtainRewardEvent` - Called when player obtained a reward from the crate.

# API Methods
First, you have to get the plugin instance. You can do it by using `ExcellentCratesAPI` class:
```java
ExcellentCrates plugin = ExcellentCratesAPI.PLUGIN;
```

## Player Data
Get [CrateUser](https://github.com/nulli0n/ExcellentCrates-spigot/blob/master/src/main/java/su/nightexpress/excellentcrates/data/CrateUser.java) instance:
```java
// By Player object
CrateUser user = plugin.getUserManager().getUserData(player);

// By UUID
CrateUser user = plugin.getUserManager().getUserData(uuid);

// By player name
CrateUser user = plugin.getUserManager().getUserData(name);
```

## Crates & Keys
Get [KeyManager](https://github.com/nulli0n/ExcellentCrates-spigot/blob/master/src/main/java/su/nightexpress/excellentcrates/key/KeyManager.java):
```java
KeyManager km = plugin.getKeyManager();
```

Get [CrateManager](https://github.com/nulli0n/ExcellentCrates-spigot/blob/master/src/main/java/su/nightexpress/excellentcrates/crate/CrateManager.java):
```java
CrateManager cm = plugin.getCrateManager();
```

Get [Crate](https://github.com/nulli0n/ExcellentCrates-spigot/blob/master/src/main/java/su/nightexpress/excellentcrates/crate/Crate.java) instance:
```java
// By id
Crate crate = plugin.getCrateManager().getCrateById(id);

// By Citizens NPC ID
Crate crate = plugin.getCrateManager().getCrateByNPC(npcId);

// By ItemStack
Crate crate = plugin.getCrateManager().getCrateByItem(item);

// By Block
Crate crate = plugin.getCrateManager().getCrateByBlock(block);

// By Location
Crate crate = plugin.getCrateManager().getCrateByLocation(location);
```