## Introduction
With 2.4, support to unit test Starcounter applications were added. Here, we show how to set it up.

## Sample Starcounter application project:
This is the sample application. The goal is to set up unit testing for that.

**Program.cs**
```csharp
using Starcounter;

namespace MyApp
{
    [Database]
    public class Foo
    {
        public bool CreateFriends(int count)
        {
            Db.Transact(() =>
            {
                while (count-- > 0)
                {
                    new Foo();
                }
            });

            return true;
        }
    }

    class Program
    {
        static void Main()
        {
            Handle.GET("/foo", () =>
            {
                Db.Transact(() =>
                {
                    new Foo().CreateFriends(10);
                });

                return "OK";
            });
        }
    }
}
```


## Unit testing sample application with xUnit
Steps outlined are influenced by the [xUnit: Getting started](https://xunit.github.io/docs/getting-started-desktop.html).

### Create and prepare the project
1. Create a standard C# Class Library project (e.g "MyApp.Tests")
2. Add the following references to it:
    1. MyApp (project reference)
    2. xunit (NuGet)
    3. xunit.runners.visualstudio (NuGet, to support running from VS Test Explorer)
    4. Starcounter.dll
    5. Starcounter.Hosting.dll
    6. Starcounter.Internal
3. Tell [Test Explorer to run 64-bit](https://msdn.microsoft.com/en-us/library/ee782531.aspx): from VS menu, enable `Test | Test Settings | Default Processor Architecture | x64`.

### Write test code
Modify **Class1.cs** to this:

```csharp
using Starcounter;
using Starcounter.Hosting;
using Xunit;

namespace MyApp.Tests
{
    public class Class1
    {
        [Fact]
        public void TestCreatingFooAndFriends()
        {
            // Setup code
            var host = new AppHostBuilder()
                .UseDefaultDatabase()
                .UseApplication(typeof(Foo).Assembly)
                .Build();

            host.Start();

            // Test
            Scheduling.ScheduleTask(() => {
                Db.Transact(() =>
                    Assert.True(new Foo().CreateFriends(15)));
            });

            // Teardown
            host.Dispose();
        }
    }
}
```

### Run the test
Now build the project. Then, from Visual Studio menu `Test`, open the `Test Explorer` window. Highlight `MyApp.Tests.Class1.TestCreatingFooAndFriends` and choose `Run`. 