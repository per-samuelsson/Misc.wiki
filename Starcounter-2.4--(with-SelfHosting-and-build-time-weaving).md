**NOTE:** Just some raw content we can later turn into real documentation.

### Minimal application NOT using Starcounter Application project
It's possible to get started from a standard project. This can be usable if you don't want to install the VS extension.

1. Create a new **Console Application**.
2. Add a reference to `%StarcounterBin%\Public Assemblies\Starcounter.dll`.
3. Modify the project file; add this line at the bottom where `Microsoft.CSharp.targets` is imported:

```xml
<Import Project="$(StarcounterBin)\Starcounter.MsBuild.targets" />
```

It should now be possible to run the application in the **shared code host** by doing `star \bin\Debyg\app.exe`. Try it with this code and check you get the expected results:

```cs
using Starcounter;
using System;

namespace StandardConsoleApplication
{
    [Database]
    public class Foo {}

    class Program
    {
        static void Main()
        {
            Console.WriteLine("Hello from host");

            Db.Transact(() =>
            {
                new Foo();
            });
        }
    }
}
```

#### How to run the minimal application as a self-hosted app
Lorem ipsum.