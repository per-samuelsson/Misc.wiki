**NOTE:** Just some raw content we can later turn into real documentation.

## Getting started using a standard C# Console Application
Although Starcounter provide a Visual Studio extension and some convenient-to-use project templates, it is possible to get started creating Starcounter applications using just a standard C# Console Application project. This can be useful if you don't want to install the VS extension.

This article will show you how. It will also show you a new feature shipped in Starcounter 2.4: self-hosted apps.

First, let's get started with the basics:

1. Create a new **Console Application**.
2. Add a reference to `%StarcounterBin%\Public Assemblies\Starcounter.dll`.
3. Modify the project file; add this line at the bottom where `Microsoft.CSharp.targets` is imported:

```xml
<Import Project="$(StarcounterBin)\Starcounter.MsBuild.targets" />
```

and a new property like

```xml
<StarcounterVersionCompatibility>2.4</StarcounterVersionCompatibility>
```

### Running the application in the shared host
Now modify the source of `Program.cs` to this:

```csharp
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

Build your project. Then open a prompt and run this

```
staradmin kill all
star [path\to\your\app.exe]
```

(Note: `staradmin kill all` is not required; it's there to illustrate it's possible to run without any further step).

### Running the application in self-hosted mode
*Self-hosting* was introduced in Starcounter 2.4. It allow applications to run in any arbitrary process ("host"), not exclusively in the Starcounter host ("sccode.exe") as was the case previously.

To run independently, we must customize the project and the code further. After completing setting things up as was described above, we now need to do this.

1. Change project `Platform Target` to **x64**. Visual Studio will still launch apps in 32-bit processes as default, while Starcounter run exclusively in 64-bit mode.
2. Add a reference to `%StarcounterBin%\Public Assemblies\Starcounter.Hosting.dll`.
3. Change the source of your app to the below:

```csharp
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
            var host = new AppHostBuilder()
              .UseCurrentApplication()
              .UseDatabase("default")
              .Build();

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

Open a prompt and do this

```
staradmin kill all
staradmin start server
```

After that it should be possible to run your standard Console Application project in it's own process. Try hitting F5 to do so.
