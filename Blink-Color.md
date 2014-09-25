```csharp
using System;
using System.Threading;
using BlinkStickDotNet;

namespace BlinkTest
{
	class MainClass
	{
		public static void Main (string[] args)
		{
			BlinkStick device = BlinkStick.FindFirst ();
			if (device != null && device.OpenDevice ()) {
				foreach (string color in new string[] {"red", "green", "blue"})
				{
					Console.WriteLine (color);
					device.Blink(color);
					Thread.Sleep(1000);
				}
			}
		}
	}
}
```