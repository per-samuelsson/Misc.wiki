### 1 Person
Starcounter apps run on the server. They borrow the anatomy of console applications. The database is built-in and part of Starcounter core. We include `Starcounter.WebServer` to use web server features. These can be replaced with other web frameworks of choice.

**Person | Program.cs**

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

### 2 Image app
Now add another app, "Images" (`new Starcounter Application ...`). This app is similar to that above, yet totally separate. It use the built in static file server to return images based on a name.

**Images | Program.cs**

```cs
using Starcounter;
using Starcounter.WebServer;

class Program {
  void Main() {
    Handle.GET("/images/{0}", (string name) => {
      var image = StaticFileSever.GetUrl(name + ".jpg");
      if (image == null) {
        image = "www.images.com/default.jpg";
      }

      var html = string.Format("<img src="{0}"">, image);
      return Html.ReadOnlyPageWithBody(html);
    });
  }
}
```

Run that app, then open a browser at `localhost:8080/images/per`:

[Insert image]

### 3 Person and Image app
This app show how to define a handler that combine the output of the two apps above on the same screen.

**PersonWithImage | Program.cs**

```cs
using Starcounter;
using Starcounter.WebServer;

class Program {
  void Main() {
    Handle.GET("/personwithimage/{0}", (string name) => {
      var html = new Html();
      html.GET("/person/" + name);
      html.GET("/image/" + name);
      return html;
    });
  }
}
```

Run that app, then open a browser at `localhost:8080/personwithimage/per`:

[Insert image]

You should see the output from both apps next to each other on the same page.

### 4 Person with editing and validation
Go back to "Person" app. Add a HTML file:

**Person | Person.html**
```html
<span>Name:</span>
<input value="{{model.Name}}">
<span>Address:</span>
<span>{{model.Address}}</span>
```

And change the code accordingly:

**Person | Program.cs**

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
    Handle.GET("/persons/{0}", (string name) => {
      var p = Db.SQL<Person>("SELECT p FROM Person p WHERE Name = ?", name).First;
      if (p == null) {
        Db.Transact(() => {
          p = new Person();
          p.Name = name;
          p.Address = "Vagnvägen 25, 125 33 Älvsjö";
        });
      }

      // This has changed. We now declare "Name" is
      // being editable, and introduce a validation that
      // prevent it's name from being empty.
      var viewModel = new ViewModel(p);
      viewModel.SetEditable("Name", true);
      viewModel.Handle((Input.Name name) => {
        if (name.IsEmpty) {
          name.Cancel();
        }
      }); 
      
      // Return our new HTML file, combined with the view model.
      return Html.AndViewModel("person.html", viewModel);
    });
  }
}
```