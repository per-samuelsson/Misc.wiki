# Database maintenance - trimming the size of your database
We have a policy never to delete any data unless the user explicitly tells us to. Since we reflect the schema based on the application domain model, it's not possible to tell what user actually want to get rid of and what is just not referenced at a certain time.

## Dropping a table
For example, two applications started. One has class Foo, the other has Bar. Both corresponding tables have 10.000 tuples each. Now the appliciation with class/table Foo is **stopped**. Maybe the user **delete** that application fully, and never want to touch those 10.000 Foo instances again. How could we possible know? The answer: we can't tell if they will be needed again, if the application with Foo class is started again, or if that table is "dead". Hence, we need to keep that data "just in case".

To remedy, the user can issue a combination of DROP TABLE FOO and then running `staradmin start cleaner`. When the cleaner has started, all 10.000 tuples are actually deleted and the database should be considered 10.000 objects "smaller".

## Dropping a column
On the same note: if class Bar looks like this:

```csharp
[Database] public class Bar {
  public string Bar1 { get; set; }
  public string Bar2 { get; set; }
}
```

Again, there is 10.000 instances of `Bar`. Now user stop that application, and when it restart, it no longer has column `Bar2`.

In this case, we **preserve** the data of the `Bar2` column, and just consider it "not mapped to any database class". Hence, we won't free up space for those 10.000 strings. To do that, here is what user must do:

1. ALTER TABLE Issue84.Bar DROP COLUMN Bar2
2. staradmin start cleaner

After that sequence has run, the database data is now to be considered fully deleted.

## Some notes
* Running `staradmin start cleaner` will launch the cleaning process. This process is basically just looking for all DROP TABLE / ALTER TABLE commands that has been executed since the last time it was run. It will continue running until all those commands have been processed and then terminate.
* Running `staradmin start cleaner` is a manual thing in 2.3. In future versions, we might incorporate that to be done periodically by the server.

## Example usage to illustrate some things
Create an application with this code:

```csharp

using Starcounter;

namespace Issue84 {

    [Database] public class Foo { }

    [Database] public class Bar {
        public string Bar1;
        public string Bar2;
    }

    class Program {
        static void Main() {
            Db.Transact(() => {
                for (int i = 0; i < 10000; i++) {
                    new Foo();
                    new Bar() {
                        Bar1 = "This is " + i.ToString(),
                        Bar2 = "This is Bar2 " + i.ToString()
                    };
                }
            });
        }
    }
}
```

Start it and go query `Foo` and `Bar` in web admin. You'll see that data.

Now try to run `DROP TABLE Issue84.Foo`. You will get an error saying it can't be done. Why? Because we refuse to accept any DROP TABLE or ALTER TABLE that target tables that are **loaded**. Similarly, try issuing `ALTER TABLE Issue84.Bar DROP COLUMN Bar1`. You will see a similar error.

Now stop the application, e.g. `staradmin stop app Issue84`.

Go back to web admin SQL and rerun those commands. They should both succeed.

Now, run `staradmin start cleaner`. After it prints out that there is nothing more to be done, all data will actually be gone. To see, comment out the transaction in the `Main` entrypoint, start the application and go back and do initial queries. You should see no data.

## Advice on what data "can be dropped"
We've had several discussions on how we could provide some better automation and/or advice to users on what data is "safe" to drop, but never found any good answers. The problem is of course that we never can't really tell when the user actually want something to really disappear forever and how that differ from him/her just stopping an application.

The thing we have done is an unofficial application that is quite basic. When you start it in a database, it will check for all tables and columns that are **not in use by any currently running application**, i.e. "what's not referenced". It's currently hosted here: 

https://github.com/per-samuelsson/WhatsNotReferenced

The code of it should be pretty straightforward and self-explanatory. Maybe we could hint about it in the documentation and let users try it? And/or copy code from there into their own management tooling / application configuration?