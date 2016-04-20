Starcounter apps run on the server, hosted by Starcounter. They borrow the anatomy of console applications. MVVM - the model, the view, the view model.

**Program.cs**

```cs
[Database]
public class Person {
  public string Name;
  public string Address;
}

class Program {
  void Main() {
    Handle.GET("/persons/{0}", (string name) => {
      var p = Db.SQL<Person>("SELECT p FROM Person p WHERE name = ?", name).First;
      if (p == null) {
        Db.Transact(() => {
          p = new Person();
          p.Name = name;
          p.Address = "Vagnvägen 25, 125 33 Älvsjö";
        });
      }

      return new ReadOnlyHtmlView(p);
    });
  }
}
```

With `Db.SQL(...)`, you make SQL queries for all classes tagged `[Database]´. With `Db.Transact` and by using standard language constructs, you insert and update data. With `HANDLE.GET(...)` you define the URI's supported by your app, and the code that should run when invoked from a client, typically a browser. In this sample, we return a simple read-only view, generated at runtime.

Run that app, open a browser at `localhost:8080/persons/per`:

[Insert page]