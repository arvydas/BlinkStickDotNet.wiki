```csharp
using System;
using BlinkStickDotNet;

namespace MorphTest
{
	class MainClass
	{
		public static void Main (string[] args)
		{
			BlinkStick device = BlinkStick.FirstDevice ();
			if (device != null && device.OpenDevice ()) {
				device.Morph ("red");
				device.Morph ("green");
				device.Morph ("blue");
			}
		}
	}
}
```