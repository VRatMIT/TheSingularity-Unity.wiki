# Reference: `DeviceSignature`
The `DeviceSignature` struct is a data type representing the signature of a paired (but not necessarily yet connected) Bluetooth device.

Here it is:


```C#
public struct DeviceSignature
{
    public string name;
    public string mac;
}
```

The struct has two fields, `mac`, and `name`.  

`name`: A string representing the name of the Bluetooth device.  
`mac`: A string representing the MAC address of the Bluetooth device.   

Example usage:  
Let's say you have a `DeviceSignature` called `myDevice` that you got from running `GetPairedDevices` on a singularity manager called `mySingularityManager`.

```C#
Debug.Log(myDevice.name); //Prints the name of your device (e.g. Lucas-ESP32)
Debug.Log(myDevice.mac);  //Prints the mac address of your device
mySingularityManager.ConnectToDevice(myDevice) //Attempts to connect to this device over bluetooth

```