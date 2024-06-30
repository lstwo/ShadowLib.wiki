# Editing values

## Player

To edit values on the player, you will need to create a MainPlayerManager and set the player controller, like this:

```c#
var playerManager = new MainPlayerManager();
playerManager.SetPlayerController(somePlayerController);
```

From there you can call any method to edit the values on the player:

```c#
playerManager.SetPlayerName("some name");
playerManager.KnockoutPlayer();
// ...
```

You can also use it to extract the different components of the player like this:

```c#
var playerEmployment = playerManager.Employment;
var ragdollController = playerManager.RagdollController;
// ...
```

## Server

Editing server values is easier than on the player.
To do this just get the SettingsManager and change the values, like this:

```c#
var settings = WobblyServerUtil.Plugin.SettingsManager;
settings.enableVehicleDamage = false;
settings.enableVehicleBoost = false;
// ...
```

Or just set the SettingsManager directly!

```c#
var settings = new SettingsManager();
settings.enableVehicleDamage = false;
settings.enableVehicleBoost = false;
// ...
WobblyServerUtil.Plugin.SettingsManager = settings;
```

For the methods (Buttons) just get the MainServerManager, like this:

```c#
var serverManager = WobblyServerUtil.Plugin.mainServerManager;
serverManager.KillAllPlayers();
serverManager.SetGravity(-5f);
// ...
```