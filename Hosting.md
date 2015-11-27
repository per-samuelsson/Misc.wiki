At the heart of Starcounter is hosting. Yet it seems like a model users have a hard time getting used to.

Starcounter applications *look* like standard desktop console applications.

```C#
namespace App {
    using System;

    class Program {
        static void Main(string[] args) {
            Console.WriteLine(args[0]);
        }
    }
}
```

If you build and run that, Windows will spawn a new process for you, load your application and invoke that `Main` entrypoint.
