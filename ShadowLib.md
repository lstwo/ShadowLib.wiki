# Quick Reflection

This is a helper for Quickly accessing Fields using Reflection.
Although useful I have encountered some weird bugs with it so be careful.

## Instance

You can make an instance to quickly access multiple fields of the same type.
Just make a new instance like this:

```c#
var bindingFlags = BindingFlags.Instance | BindingFlags.NonPublic; // binding flags for accessing private fields on an instance
var instance = new MyClass();
var quickReflect = new QuickReflection<MyClass>(instance, bindingFlags);
```

from this instance you can access fields and methods quickly like this:

```c#
var privateFieldValue = quickReflect.GetField("someField"); // Getting a fields value
var privateMethodOutput = quickReflect.GetMethod("SomeMethod", someParameterValue, anotherParameter); // Calling a method and savings its result
quickReflect.SetField("someField", otherValue); // Setting a fields value
```

## Static

For accessing single fields / methods it may be easier to call the static methods like this:
```c#
var privateFieldValue = QuickReflection<MyClass>.GetField(instance, flags, "someField"); // Getting a fields value
var privateMethodOutput = QuickReflection<MyClass>.GetMethod(instance, "SomeMethod", bindingFlags, args); // Calling a method and savings its result
QuickReflection<MyClass>.SetField(instance, flags, "someField", otherValue); // Setting a fields value
```

# Quick Harmony

To quickly initialize multiple harmony instances, you can use QuickHarmony.

First create an instance like this:

```c#
var quickHarmony = new QuickHarmony("myBaseId");
```

Then initialize your patches like this:

```c#
quickHarmony.Init(typeof(HarmonyPatch1), "patch1"); // This will register HarmonyPatch1's patches as "myBaseId.patch1"
quickHarmony.Init(typeof(HarmonyPatch2), "patch2");
```

# UI Helper

UI Helper is used to quickly create UI objects with [UniverseLib](https://github.com/sinai-dev/UniverseLib)

To use it first create your instance with your parent / root:

```c#
var uiHelper = new UIHelper(parentGameObject);
```

Then call the methods on it to quickly create UI objects and set their layout element:

```c#
Text label = uiHelper.CreateLabel("label text", "game object name", textAnchor, color, true, fontSize);
InputFieldRef input = uiHelper.CreateInputField("placeholder", "game object name");
ButtonRef button = uiHelper.Createbutton("button text", () => { OnClick(); }, "game object name", color);
Toggle toggle = uiHelper.CreateToggle("game object name", "toggle label", (b) => { OnValueChanged(); }, defaultState, bgColor, 20, 20);
Dropdown dropdown = uiHelper.CreateDropdown("game object name", (index) => { OnDropdownValueChanged(); }, "default item text", 16, defaultOptions);
uiHelper.AddSpacer(height);
```

# Player Utils

Player Utils contains miscellaneous player utilities.

## Steam Ids

PlayerUtils.steamIds is a Dictionary containing steamIds bound to the player controllers.

### IMPORTANT

STEAM IDS ARE SET IN "ON ASSIGNED PLAYER CONTROLLER" AND IN "ON UNNASSIGNED PLAYER CONTROLLER" SO IF YOU USE THEM IN THERE PLEASE MAKE SURE TO WAIT.
My fix is to use a Coroutine like this:

```c#
private void OnAssignedPlayerController(PlayerController controller)
{
    StartCoroutine(RegisterPlayer(controller));
}

private IEnumerator RegisterPlayer(PlayerController controller)
{
    yield return null;

    // ...
}
```

## Get Player

PlayerUtils contains Get Player methods which are static:

```c#
var myPlayer = PlayerUtils.GetMyPlayer(); // Gets the player controller that you're the owner of
var hostPlayer = PlayerUtils.GetHostPlayer(); // Gets the hosts player controller
var randomPlayer = PlayerUtils.GetRandomPlayer(); // Gets a random player controller
```