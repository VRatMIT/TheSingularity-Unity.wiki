# Quick Start with The Singularity:
Here's how to get started with developing using the singularity!

**These steps are dropdowns that contain images. Just click the little triangles on the left.**

***

## Installation into Unity 
<details>
<summary> Head to the <b>releases</b> section of this repo and find the latest one. </summary>
<br>  

Click on [this link](https://github.com/VRatMIT/TheSingularity-Unity/releases) to go to the releases page.
Or find it on the sidebar of the repository.

![](https://media.discordapp.net/attachments/1014992969494974607/1061014019055566948/image.png)  
</details>
<details>
<summary>Download the .unitypackage file from Assets section of the release version you want.</summary>  
<br>

![](https://media.discordapp.net/attachments/1014992969494974607/1061014215797776504/image.png) 

You do not need the source code to run the Singularity in Unity.
</details>

<details>
<summary> Import the .unitypackage file into your Unity Editor project by going to <b>Assets > Import Package > Custom Package..</b>  </summary>
<br>

![](https://cdn.discordapp.com/attachments/1014992969494974607/1061003309126799390/image.png)

Do not try to import the git repository directly into your Unity project.

</details>
 
***

## Adding the SingularityManager
<details>
<summary> Create a new empty GameObject in your Hierarchy.  </summary>
<br>

![](https://media.discordapp.net/attachments/1014992969494974607/1061018584534503435/image.png)      
</details>

<details>
<summary> Name this GameObject "SingularityManager".   </summary>
<br>

![](https://media.discordapp.net/attachments/1014992969494974607/1061018860393869422/image.png)  
</details>

<details>
<summary> Add the "Singularity Manager" component into your SingularityManager GameObject.   </summary>
<br>

![](https://media.discordapp.net/attachments/1014992969494974607/1061019173972623440/image.png)  
![](https://media.discordapp.net/attachments/1014992969494974607/1061025395442470973/image.png)  
</details>

***
## Referencing the SingularityManager from your script
<details>
<summary> Create a new empty GameObject in your hierarchy to put the script in. I'm going to call mine ExampleCommunicator. </summary>
<br>

![](https://media.discordapp.net/attachments/1014992969494974607/1061027678859317348/image.png)  
</details>
   
<details>
<summary> Under this GameObject, add a component and make it a new script. And start editing it.   </summary>
<br>

![](https://media.discordapp.net/attachments/1014992969494974607/1061028155466457108/image.png)
![](https://media.discordapp.net/attachments/1014992969494974607/1061028762159951942/image.png)
</details>



Now, at the top of your MonoBehavior script, add the line:
```C#
using Sngty;
```
At the top of your file, to use the `Sngty` (singularity) namespace. Alternatively you can use `Syngty.SingularityManager` etc if you don't want to conflict with another namespace.

In the class definition for your script, add the line
```C#
public SingularityManager mySingularityManager;
```

<details>
<summary> This will add a field to your script under the inspector by which you can set the value by dragging your SingularityManager gameObject into that field. </summary>
<br>

![](https://media.discordapp.net/attachments/1014992969494974607/1061035792878817290/image.png)
</details>

Now to call the methods of the SingularityManager, you just have to reference that `mySingularityManager` variable that you declared. (Or call it whatever you want, I'm not your boss.)   
[See the reference page for the `SingularityManager` component to look at what its methods are if you'd like.](https://github.com/VRatMIT/TheSingularity-Unity/wiki/SingularityManager-Component)

***

## Finding a paired device to connect to

Before connecting to a device, we have to know what device we want to connect to, via it's [`DeviceSignature`](https://github.com/VRatMIT/TheSingularity-Unity/wiki/DeviceSignature-Struct). 

First, in your `Start()` method, get all the paired devices.
```C#
List<DeviceSignature> pairedDevices = mySingularityManager.GetPairedDevices();
```

If you already know the name of the device you want to connect to and it's paired, you can iterate through the list to find it.
```C#
List<DeviceSignature> pairedDevices = mySingularityManager.GetPairedDevices();
DeviceSignature myDevice = new DeviceSignature();

//If you are looking for a device with a specific name (in this case exampleDeviceName):
for (int i = 0; i < pairedDevices.Count; i++)
{
    if ("exampleDeviceName".Equals(pairedDevices[i].name))
    {
        myDevice = pairedDevices[i];
        break;
    }
}

if (!myDevice.Equals(default(DeviceSignature)))
{
    //Do stuff to connect to the device here
}
```

Note that if you want to use `pairedDevices` and `myDevice` outside of the `Start()` method, you should declare it at the class level instead of within the `Start()` method.

Also, if the bluetooth device is paired with the Quest headset but the device is not actually available (turned off, out of range, etc.), it can still show up in `pairedDevices`. You can verify that the device is actually connected using the `onConnected()` method.

***

## Connecting to a found device
Once you have the [`DeviceSignature`](https://github.com/VRatMIT/TheSingularity-Unity/wiki/DeviceSignature-Struct) for the device you want to connect to, attempting the connection is as easy as calling:
```C#
mySingularityManager.ConnectToDevice(myDevice);
```
If the connection succeeds, the manager will invoke the `onConnected()` UnityEvent. If it fails, it will invoke the `onError(string errorMessage)` event.

***

## Making your script respond to events from the SingularityManager

This [`SingularityManager` Component](https://github.com/VRatMIT/TheSingularity-Unity/wiki/SingularityManager-Component) has three UnityEvents that you can connect to corresponding methods in your own Unity scripts, for `onConnected()`, `onMessageRecieved(string message)`, and `onError(string errorMessage)`.

Make a public method to be called in your script for each of the events, with the same arguments.

```C#
//KEEP IN MIND IF YOU ARE USING THIS WITH AN ANDROID DEVICE YOU WON'T BE ABLE TO READ LOGS FROM UNITY.
//You'll have to read the logcat logs through USB debugging. Or just display your messages on a GUI instead of Debug.Log.
public void onConnected()
{
    Debug.Log("Connected to device!");
}

public void onMessageRecieved(string message)
{
    Debug.Log("Message recieved from device: " + message);
}

public void onError(string errorMessage)
{
    Debug.LogError("Error with Singularity: " + errorMessage);
}
```

<details>
<summary> Now in the SingularityManager, connect the methods to their corresponding events by clicking the plus icon under the event, dragging your gameObject with the script into the slot, and then select the correct method. </summary>
<br>

![](https://media.discordapp.net/attachments/1014992969494974607/1061052816183005264/image.png)
![](https://media.discordapp.net/attachments/1014992969494974607/1061053117346619462/image.png)
</details>

<details>
<summary> For onMessageRecieved() and onError() which have a string parameter, make sure you select the <b>dynamic parameter</b> version of the method instead of the static parameter one. </summary>
<br>

![](https://media.discordapp.net/attachments/1014992969494974607/1061053497535111168/image.png)
</details>

***

## Sending a message over Bluetooth from the VR headset to your device
Once you're connected to the device, sending messages/data over Bluetooth to the device is easy! Just call the `sendMessage(string message, DeviceSignature sig)` method of the `SingularityManager`.

```C#
//Make sure you're connected to the device before you do this or it won't work
mySingularityManager.sendMessage("Hello, world!", myDevice);
```

***

## Disconnect from the device
This is good to do when you're done with the device. You can call `DisconnectDevice` to disconnect just one, or `DisconnectAll` to disconnect all of them.

```C#
//When program is closing or whatever
mySingularityManager.DisconnectDevice(myDevice);
//OR
mySingularityManager.DisconnectAll();
```

## Debugging tips
The Singularity requires Bluetooth permissions from Android. The first time you run your app in the headset, you should get a window asking for the permissions. After granting the permissions, you may need to quit and restart your app one or two times until the Bluetooth fully works. If you are still having trouble after restarting the app, verify that your app was granted the necessary permissions using adb: `./adb shell pm dump <package.name> | less` and verify that Bluetooth is toggled on in your headset settings.

As of Dec. 4, 2023, the Singularity has been tested and verified to work on Unity version 2022.3.9f1 on an M1 Mac using the following Android APIs:
- min API: 26, target API 31
- min API: 26, target API 32 

Currently (Dec. 4, 2023), the Singularity only supports classic Bluetooth, not BLE. Support for BLE is planned for the future. Check that the device you are trying to connect to is using classic Bluetooth.

For some reason, the Singularity does not work if Developer Build is on in Unity. If you're having trouble connecting to the devices, try turning Developer Build off.

If you have multiple Bluetooth devices with the same name, make sure your headset is paired to the correct device and the correct device is powered on.

There can be a time delay between when ```OnConnected()``` is called and when the bluetooth is actually ready for writing to the device. 

