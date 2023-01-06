# Reference: `SingularityManager`

The `SingularityManager` is the most important component exposed to you in the singularity. It acts as the interface between C# code in Unity, and Java/Kotlin code in the base android layer that actually runs the Bluetooth communication.

It's a monobehavior script, which means you can add it to a Unity GameObject as you would any other Unity script.

It exposes three UnityEvents:
* `onConnected()`, called when the SingularityManager successfully connects to a device.
* `onMessageRecieved(string message)`, called when the headset receives a message from a connected Bluetooth device
* `onError(string errorMessage)`, called when an error occurs

You can connect these UnityEvents to call methods in your own scripts through the inspector.

The `SingularityManager` has X public methods:
* `public void ConnectToDevice(DeviceSignature sig)`
* `public void sendMessage(string message, DeviceSignature sig)`
* `public void DisconnectDevice(DeviceSignature sig)`
* `public void DisconnectAll()`
* `public List<DeviceSignature> GetPairedDevices()`

