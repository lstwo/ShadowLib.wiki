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

# Networking

ShadowLib's Networking 'System' allows you to easily create Network Behaviors.

## Creating Network Behaviors

> [!NOTE]
> Regular network behaviours will not work once a lobby has been closed so make sure to create a new one each lobby (for example with `SceneManager.sceneLoaded`)
> 
> If you want this to be done automatically use [ShadowNetworkSingletons](https://github.com/lstwo/ShadowLib/wiki/ShadowLib/#shadownetworksingletons)

To create a Network Behavior, create a Class that extends ShadowNetworkBehavior, like so:

```c#
public class MyNetworkBehavior : ShadowNetworkBehavior
{
    // ...
}
```

From there you can do Whatever you want, like you would in a regular HawkNetworkBehavior.
For example here is a simple Behavior for sending and receiving and RPC.

```c#
public class MyNetworkBehavior : ShadowNetworkBehaviour
{
    private byte RPC_SEND_MESSAGE;

    protected override void RegisterRPCs(HawkNetworkObject networkObject)
    {
        base.RegisterRPCs(networkObject);

        RPC_SEND_MESSAGE = networkObject.RegisterRPC(ClientReceiveRPC);

        // This method is called when the behavior is getting initialized
    }

    public void SendRPC(string message)
    {
        if (networkObject == null) return;

        networkObject.SendRPC(RPC_SEND_MESSAGE, RPCRecievers.All, message);

        // Call this method to send the rpc
    }

    private void ClientReceiveRPC(HawkNetReader reader, HawkRPCInfo info)
    {
        Debug.Log("RPC Message: " + reader.ReadString());

        // This method is called on the client once the rpc was received
    }
}
```

To actually register this Behavior, add the Behavior as a Component onto any Game Object, for Example like this:

```c#
GameObject obj = new GameObject();
obj.AddComponent<MyBehavior>();
```

Thats it, for more information on Network Behaviors check out the Information over [here](https://rubberbandgames.com/wobblylife/modsdkdocs/md_docs_2__network__examples.html) as it is mostly the same as the Modding SDK.

If anything is different a ShadowNetworkBehavior is just a HawkNetworkBehavior, so you can look at the code for it in [dnSpy](https://github.com/dnSpyEx/dnSpy) for any further Information.

## ShadowNetworkSingletons

`ShadowNetworkSingleton`s work the same way as regular `ShadowNetworkBehaviour`s except they automatically get created for each lobby. This is the recommended way for most things.

To utilize this just change your class like this:

```c#
public class MyNetworkBehavior : ShadowNetworkSingleton
```

Thats all you need to change from a regular `ShadowNetworkBehaviour`