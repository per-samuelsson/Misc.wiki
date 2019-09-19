## Introduction
Here's an embryo to an application with a register of persons:

```cs
namespace VolatileHeap
{
    using System;
    using System.Collections.Generic;
    using System.Linq;

    public class Person
    {
        public string Name { get; set; }
    }

    class Program
    {
        static void Main(string[] args)
        {
            var persons = new List<Person>();

            var p = (from person in persons
                     where person.Name == "Jane"
                     select person)
                    .FirstOrDefault();

            if (p == null)
            {
                Console.WriteLine("Creating Jane");

                p = new Person();
                p.Name = "Jane";

                persons.Add(p);
            }

            Console.WriteLine(p.Name);
        }
    }
}
```

It's made up of a collection of `Person` instances and uses [LINQ](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/) to query it.

You can create one yourself by using

```
dotnet new console
```

and replacing the content of `Program.cs` with the above.

Now run it.

```
dotnet run
```

You'll see:


> Creating Jane

> Jane

Now run it again. What do you see?

Yes, of course, the same:

> Creating Jane

> Jane

That's because the _heap_, where those instances of `Person` are stored, is not persistent.

## Enter Starcounter
At Starcounter, we sometimes think of the Starcounter database as a _durable heap_. Let's watch it happen.

First, to use Starcounter, update your project to reference it:

```
dotnet add package Starcounter.Database
```

Then change `Program.cs` into this:

```cs
```