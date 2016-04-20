Starcounter apps run on the server, hosted by Starcounter. They borrow the anatomy of console applications. MVVM - the model, the view, the view model. The database is built-in and part of Starcounter. To use the web server, we need to use `Starcounter.WebServer`.

**Program.cs**

```cs

using Starcounter;
using Starcounter.WebServer;

[Database]
public class Person {
  public string Name;
  public string Address;
}

class Program {
  void Main() {
    // Register a handler for requests with URI "persons/[something]"
    Handle.GET("/persons/{0}", (string name) => {
      // Query the built in database
      var p = Db.SQL<Person>("SELECT p FROM Person p WHERE Name = ?", name).First;
      if (p == null) {
        // INSERT a new Person within a transaction
        Db.Transact(() => {
          p = new Person();
          p.Name = name;
          p.Address = "Vagnvägen 25, 125 33 Älvsjö";
        });
      }

      // Use utility to render a view model based on a model.
      // This is convenient for samples and mockups.
      var viewModel = new DynamicJsonModel(p);
      
      // Generate and return a read-only HTML view, based on
      // the public view model data 
      return new ReadOnlyHtmlView(viewModel);
    });
  }
}
```

With `Db.SQL(...)`, you make SQL queries for all classes tagged `[Database]´. With `Db.Transact` and by using standard language constructs, you insert and update data. With `HANDLE.GET(...)` you define the URI's supported by your app, and the code that should run when invoked from a client, typically a browser. In this sample, we return a simple read-only view, generated at runtime.

Run that app, open a browser at `localhost:8080/persons/per`:

[Insert page]