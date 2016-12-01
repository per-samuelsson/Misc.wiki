### Undisputed requirements
1. Unload and reload: **Can not depend on any user code**.
* The reload must either
  1. be able to adapt to an existing schema that is not 1-1 to the one in the dump, **or**
  * must always be done as part of *creating* the database
* The **output** format must be **text**, editable in using a text editor.
* The output must clearly **separate schema from data**.

### Non-functional requirements
1. Core functionality (at least of unload) should be in a library, not in the tool. The tool should parse the command-line and make any necessary settings on the API. The engine should not depend on the tool and neither rely on the console directly (rather on an abstracted sink or w/e to produce messages).
  Use case: allow dumps from arbitrary applications.

### Unload
1. Iterate all "tables". Tables here must be the "raw" format - not classes loaded into a certain host.
2. For each table, iterate every tuple.
3. For each tuple, iterate over each field/property/column. Write the data of that to the sink.

### Reload (when creating the database)
1. Create the schema based on the one in the dump.
2. Read each tuple from the dump and reapply it.

### Example flow with data
First, unload the default database into a text format.

```cmd
stardump unload -database=default -out=default.dump
```

The dump produced, with schema first:

**default.dump**
```txt
{
  schema : {
    Bar.Foo {
      "Baz" : string
    }
  },
  data : {
    123 : [ "baz1" ],
    456 : [ "baz2" ]
  }
}
```

Then initialize the new database with the schema and the data from the dump.

```cmd
stardump new db --database=default --dump=default.dump
```

### Example migration 1: adding/removing a field/property
You won't need the stardump tool. Just change your code and restart your application.

### Example migration 2: adding/removing a class
You won't need the stardump tool. Just change your code and restart your application.

### Example migration 3: Renaming a field

Code before.

**Program.cs**
```cs
[Database] public class Person {
  public string Name { get; set; }
}

class Program {
  void Main() {
    Db.Transact(() => new Person() { Name = "Per" });
  }
}
```

Do unload

```cmd
stardump unload -database=default -out=default.dump
```

The dump produced, with schema first:

**default.dump**
```txt
{
  schema : {
    Person {
      "Name" : string
    }
  },
  data : {
    123 : [ "Per" ]
  }
}
```

Edit the dump, rename the field in there:

**default.dump (edited)**
```txt
{
  schema : {
    Person {
      "FirstName" : string
    }
  },
  data : {
    123 : [ "Per" ]
  }
}
```

Then initialize the new database with the schema and the data from the dump.

```cmd
stardump new db --database=default --dump=default.dump
```

The recompile ...

**Program.cs (refactored)**
```cs
[Database] public class Person {
  public string FirstName { get; set; }
}

class Program {
  void Main() {
    Db.Transact(() => new Person() { Name = "Per" });
  }
}
```

... and start your application (with code refactorings corresponding to changes in the dump):

```cmd
star app.exe
```