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

You can create the application yourself:

```
dotnet new console
```

Then replace the content of `Program.cs` with the above.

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

That's because the _heap_, where those instances of `Person` are stored, is not persistent. It's _volatile_.

## Enter Starcounter
At Starcounter, we sometimes think of the Starcounter database as a _durable heap_. Let's watch it happen.

First, to use Starcounter, update your project to reference it:

```
dotnet add package Starcounter.Database
```

Then change `Program.cs` into this:

```cs
namespace DurableHeap
{
    using System;
    using System.Linq;
    using Microsoft.Extensions.DependencyInjection;
    using Starcounter.Database;

    [Database]
    public abstract class Person
    {
        public abstract string Name { get; set; }
    }

    class Program
    {
        static void Main()
        {
            using var services = new ServiceCollection()
                .AddStarcounter("Database=./DurableHeap")
                .BuildServiceProvider();

            var dbservices = services.GetRequiredService<IDbServices>();

            var name = dbservices.Transact(db =>
            {
                var p = db.Sql<Person>(
                    "SELECT p FROM Person p WHERE Name = ?", "Jane"
                ).FirstOrDefault();

                if (p == null)
                {
                    p = db.Insert<Person>();
                    p.Name = "Jane";
                }

                return p.Name;
            });

            Console.WriteLine(name);
        }
    }
}
```

A few changes indeed, but you probably still see the gist of it. We'll clarify them in a bit, but first lets see it in action.

```
dotnet run
```

Again:

> Creating Jane

> Jane

Right?

But then run _this_ application a second time:

> Jane

Because this time, "the heap was durable".

## Summary
By replacing `new Person()` with `db.Insert<Person>` and put it in the scope of a _transaction_, you've told Starcounter that this data is something you want to keep, even when your application terminate. Not only is it _durable_, access to data is also _atomic_, _consistent_ and _isolated_, confirming to well-known [ACID](https://en.wikipedia.org/wiki/ACID) behavior.