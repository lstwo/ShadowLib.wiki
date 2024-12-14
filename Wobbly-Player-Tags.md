> [!NOTE]
> This mods is kinda broken and should be avoided.

# Creating a tag

Creating a tag is really simple. All you need to do is make an instance of the PlayerTag class.

This is the constructor:

```c#
public PlayerTag(string nameInternal, string displayName, bool showTag = true, int priority = 0, string openingBorder = "[", string closingBorder = "]", string colorTag = "")
```

A lot in the constructor is irrelevant.

Here's an example:

```c#
var tag = new PlayerTag("testTag", "Test", true, 0, "[", "]", "yellow");
```

# Setting a Tag

To set a tag of a player call the ChangePlayerName method:

Example:

```c#
WobblyPlayerTags.Plugin.ChangePlayerName(somePlayerController, tag);
```

To make the tag actually save you will need to:
1. Set the tag in the Plugin.playerTags Dictionary
2. Save the Tags

Full example using ShadowLib's PlayerUtils:

```c#
var me = PlayerUtils.GetMyPlayer();
var tag = new PlayerTag("testTag", "Test", true, 0, "[", "]", "yellow");

WobblyPlayerTags.Plugin.ChangePlayerName(me, tag);

var id = PlayerUtils.steamIds[me];
WobblyPlayerTags.Plugin.AddPlayerTag(id, tag);

WobblyPlayerTags.Plugin.SaveTags();
```