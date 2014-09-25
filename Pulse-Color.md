```csharp
using System;
using BlinkStickDotNet;

namespace PulseTest
{
	class MainClass
	{
		public static void Main (string[] args)
		{
			BlinkStick device = BlinkStick.FirstDevice ();
			if (device != null && device.OpenDevice ()) {
				device.Pulse ("red");
				device.Pulse ("green");
				device.Pulse ("blue");
			}
		}
	}
}
```