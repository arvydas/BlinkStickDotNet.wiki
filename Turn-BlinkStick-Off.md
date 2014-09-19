```csharp
using System;
using BlinkStick.Hid;

namespace TurnOff
{
	class MainClass
	{
		public static void Main (string[] args)
		{
			Console.WriteLine ("Turn Off.\r\n");

			BlinkstickHid device = BlinkstickHid.FirstDevice ();

			if (device != null) {
				if (device.OpenDevice ()) {
					device.TurnOff ();
					Console.WriteLine ("BlinkStick was turned off");
				} else {
					Console.WriteLine ("Could not open the device");
				}
			} else {
				Console.WriteLine ("BlinkStick not found");
			}
		}
	}
}
```