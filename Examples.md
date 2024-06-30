Here you can find all examples I will make:

# Example 1

In this example i will create a plugin that will create a Server Util addon to add a Player Tag to a player while creating the ui with Shadow Lib!

## Creating the Project

First I make a new Plugin project using this command:
``dotnet new bepinex5plugin -n WobblyExamples -U 2020.3.44 -T net46``

Then i will import the nuget package WobblyLife.GameLibs and UniverseLib.Mono (making sure i have All as my Package source) and import the plugins by:
1. creating a lib folder
2. adding WobblyServerUtil.dll, WobblyPlayerTags.dll and ShadowLib.dll to it
3. referencing it as seen [here](https://docs.bepinex.dev/articles/dev_guide/plugin_tutorial/2_plugin_start.html#referencing-from-local-install)

## Creating the Player Manager

1. I will create a new class that extends BasePlayerManager and implements the methods as seen [here](https://github.com/lstwo/ShadowLib/wiki/Wobbly-Server-Util#creating-the-manager)

```c#
public class ExamplePlayerManager : BasePlayerManager
{
    public override void ConstructManagerUI()
    {
        
    }

    public override void RefreshManager()
    {
        
    }
}
```

2. I will create a new Button using the [UIHelper](https://github.com/lstwo/ShadowLib/wiki/ShadowLib#ui-helper) and set the click listener to call a method.

```c#
public override void ConstructManagerUI()
{
    var exampleBtn = ui.CreateButton("Example", Example, color: new Color(0, 0, .35f));
}

public void Example()
{

}
```

3. I will make the Example method set the selected players tag to an example one as seen [here](https://github.com/lstwo/ShadowLib/wiki/Wobbly-Player-Tags#setting-a-tag)

```c#
public void Example()
{
    var tag = new PlayerTag("example", "Example", true, 0, "<", ">", "red");
    WobblyPlayerTags.Plugin.ChangePlayerName(Controller, tag);

    var id = PlayerUtils.steamIds[Controller];
    WobblyPlayerTags.Plugin.AddPlayerTag(id, tag);

    WobblyPlayerTags.Plugin.SaveTags();
}
```

## Initializing the Manager

1. In my Plugin's Awake method i will add my manager to the list of playerManagers as seen [here](https://github.com/lstwo/ShadowLib/wiki/Wobbly-Server-Util#initializing-the-manager)
