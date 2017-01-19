**NOTE:** Just some raw content we can later turn into real documentation.

### Minimal application NOT using Starcounter Application project
It's possible to get started from a standard project. This can be useful if you don't want to install the VS extension.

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
To run the same application in self-hosted mode, we need to prepare the project for that.

4. Change `Platform Target` to `x64`. Why? Because Starcounter only load in 64-bit processes. Failure to do this will result in a `BadImageFormatException` when the application is started.
5. Add a reference to `%StarcounterBin%\Public Assemblies\Starcounter.Hosting.dll`.
6. Change the applications code to the below:

```cs
using Starcounter;
using Starcounter.Hosting;
using System;

namespace StandardConsoleApplication
{
    [Database]
    public class Foo {}
 
    class Program
    {
        static void Main(string[] args)
        {
            var host = new AppHostBuilder().UseCurrentApplication().UseDatabase("default").Build();
            host.Run(() =>
            {
                Console.WriteLine("Hello from host");

                Db.Transact(() =>
                {
                    new Foo();
                });
            });
        }
    }
}
```