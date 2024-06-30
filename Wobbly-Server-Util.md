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

# Adding new Settings (Addon System)

Creating an addon is quite simple.

Addons work by creating a manager that will create and refresh the ui and handle the functions of the options.

## Player Addon

### Creating the Manager

To create a manager, create a class that extends the BasePlayerManager class and implements the following methods:

```c#
public class Test : BasePlayerManager
{
    public override void ConstructManagerUI()
    {
        // Initialize ui here!
    }

    public override void RefreshManager()
    {
        // Refresh ui here!
    }
}
```

The BaseManager provides a [UIHelper](https://github.com/lstwo/ShadowLib/wiki/ShadowLib#ui-helper) under the field "ui".
Use this to create your ui, or use the "Root" game object as a parent for special needs.

### Initializing the Manager

## Server Addon

### Creating the Manager

### Initializing the Manager