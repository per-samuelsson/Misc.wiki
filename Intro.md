Starcounter apps run on the server. They borrow the anatomy of console applications. MVVM - the model, the view, the view model. The database is built-in and part of Starcounter. Web server features are in `Starcounter.WebServer` because they can be replaced with other web frameworks of choice.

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
    
    // With HANDLE.GET(...) you define the URI's supported by your app, and 
    // the code that should run when invoked from a client, typically a browser.
    Handle.GET("/persons/{0}", (string name) => {
      
      // With Db.SQL(), you make queries for all classes tagged [Database]
      var p = Db.SQL<Person>("SELECT p FROM Person p WHERE Name = ?", name).First;
      if (p == null) {
        
        // With Db.Transact() and standard language constructs, you insert/update data.
        Db.Transact(() => {
          p = new Person();
          p.Name = name;
          p.Address = "Vagnvägen 25, 125 33 Älvsjö";
        });
      }

      // Used to render a view model based on a model. The
      // model in this case is your database object. We'll
      // look at how view models can be explicitly defined later.
      var viewModel = new ViewModel(p);
      
      // Generate and return a simple read-only HTML view, based
      // on the public view model data.
      return Html.ReadOnlyView(viewModel);
    });
  }
}
```

Run that app, then open a browser at `localhost:8080/persons/per`:

[Insert page]

In just ~25 lines, you have created an application that read and insert data from/to the built-in database, respond to client requests and present a simple view of that data in a browser.