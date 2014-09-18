Welcome to the BlinkStickDotNet wiki!

The documentation is still a work in progress, so please bare with us while we update this wiki.

Here is the quick and easy way to get you started using BlinkStickDotNet.

First include BlinkStick.Hid and additional libraries to your project. Add reference to BlinkStick.Hid.

```c#
using BlinkStick.Hid;
using System.Collections.Generic;


//find devices
List<BlinkstickHid> Devices = new List<BlinkstickHid>();

//Iterate through all of them
foreach (BlinkstickHid device in BlinkstickHid.AllDevices())
{
    //Open the device
    if (device.OpenDevice ()) 
    {
        ///Set color to white
        device.SetLedColor(255, 255, 255);
    }
}

```