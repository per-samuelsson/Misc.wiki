### Table of content
* Background
* Handler basics
* The JSON data format
* JSON in request handlers
* Returning resources, not representations
* Resources with multiple representations
* Multiple representations using the Resource class
* Multiple representations with middleware
* JSON view models, HTML views
* What's next?
* Implementation details

### Background

We are going through our central web API's in an attempt to make them clearer for application developers to comprehend. Our ambition is to keep them simple and non-verbose, but tweak them to also be a little more transparent on what is going on under the surface.

This post will describe the basics of handlers and glimpse on what we have in mind for the upcoming version.

### Handler basics
In Starcounter, applications typically communicate by defining code snippets collectively referred to as *handlers*.

Handlers respond to requests for **resources**. The request include what **representation** are accepted, and preferred.
The URI indicates the identify of the requested resource.

Handlers return `Response` objects. In their native form, application developers define handlers that return response objects constructed explicitly:

```cs
Handle.GET("/author", () => {
  return new Response() {
    StatusCode = 200,
    ContentType = "text/plain",
    Body = "Per Samuelsson"    
  };
});
```

### The JSON data format
In Starcounter, JSON is a first-class citizen. As such, we provide built-in types that makes serving and accepting JSON
simpler for the app developer.

Most notably, [TypedJSON](http://starcounter.io/guides/json/) allow you to define C# objects based on arbitrary JSON data, normally provided as a string. One variant of this allow *classes* to be defined by an example JSON. We call this, unsurprisingly, [JSON-by-example](http://starcounter.io/guides/json/json-by-example/).

With that, by defining this:

```json
{
  "Name": "Per",
  "Surname": "Samuelsson"
}
```

you can instantly enjoy this:

```cs
var a = new Author();
Console.WriteLine(a.Name + " " + a.Surname);
// Output: Per Samuelsson
```

and go from the instance back to the JSON text using this:

```cs
Console.WriteLine(a.ToJson());
// Output:
//{
//  "Name": "Per",
//  "Surname": "Samuelsson"
//}
```

Underneath, the generated class derives from a built-in class, `Json`.

```
class Author : Json {
  // ...
}
```

Lets take a closer look to what that means in the context of handling requests.

### JSON in request handlers
In the introduction, you learned that handlers return `Response` objects. You saw how to create a response and set its values explicitly.

Because we choose JSON as the dominant data exchange format in Starcounter, we've added convenience methods that allow you to return instances of Typed JSON. You'll often see handlers defined like this:

```cs
Handle.GET("/author", () => {
  return new Author();
});
```

Technically, it is enabled by a simple *implicit cast*, that allows any object of type `Json` to be cast to a `Response`, such as this:

```cs
Author a = new Author();
Response r = a;
```

Hence, the above translate approximately to this:

```cs
Handle.GET("/author", () => {
  return new Response() {
    StatusCode = 200,
    ContentType = "application/json",
    Body = "{ Name: \"Per\", Surname: \"Samuelsson\"}"            
  };
});
```

Why approximately? Because there is another very important detour underneath, one we'll look at next.

### Returning resources, not representations
Early in this text, we concluded that handlers accept URIs that identify a resource and that the request indicate what representations are accepted. In [REST](https://en.wikipedia.org/wiki/Representational_state_transfer), there is a distinct separation between a *resource* and its *representation*.

Still, you saw how to return JSON from a handler. And JSON is a data format, hence a representation? It is. How do we know the request accept that format, and what happens if it don't?

The answer is found by taking a closer look at the `Response` class. If you do, you'll see a property called `Resource`. The type is `IResource` and the idea is simple: any class that can act a `IResource` can be used to construct responses and is given the chance to return a representation of itself based on a requested [MIME type](https://en.wikipedia.org/wiki/Media_type).

Going back to returning JSON directly from handlers. When you do this:

```cs
Handle.GET("/author", () => {
  return new Author();
});
```

what actually happens is this:

```cs
Handle.GET("/author", () => {
  return new Response() {
    Resource = new Author();
  }
});
```

Simply put: any `Json` instance is a **resource** that can **represent itself** as `application/json`. 

Certain kind of applications actually expose APIs supporting only that single data format. They would need nothing more, and could be designed using only the above features. Normally though, applications that wish to be good web citizen want to support at least a few more formats, and most notably `text/html`.

### Resources with multiple representations
Let us expose the "author" resource in an additional web format: HTML. We'll keep it to just two different representations in this text, but it should be fairly easy to see how to extend that, supporting as many representations as the application require.

To support multiple representations, two alternatives exist: *inline*, normally using the `Resource` class, or by using *middleware*.

### Multiple representations using the Resource class
**NOTE**: *The Resource class is not yet part of any version, but instead a proposal we are considering. See the next chapter on how to support multiple representations using middleware*.
 
The recommended pattern to define handlers that return multiple representations *inline* is by using the `Resource` class. At its core, it allows the developer to support a set of representations by mapping each MIME type to *providers*.

```cs
Handle.GET("/author", () => {
  var json = new Author();
  var html = "<b>Per</b><br/><div>Samuelsson</div>";

  var r = new Resource();
  return r.Json(json).Html(() => return UTF8.GetBytes(html));
});
```

Taking a closer look at what goes on here, `Resource` expose as its central method `AsMime` and a few convenient-methods for the most common data types, like JSON:

```cs
class Resource : IResource {
  public IResource AsMime(string mimeType, IResource provider) {
    return AsMime(mimeType, () => return resource.AsMimeType(mimeType));
  }
  public IResource AsMime(string mimeType, Func<byte[]> provider) {
    // ... store provider
  }
  public IResource Json(IResource provider) {
    return AsMime("application/json", provider);    
  }
}
```

Based on the incoming request, the server will then pick the appropriate provider(s) to invoke and construct the response from the result.

### Multiple representations with middleware
With *middleware*, applications can customize the request pipeline. Using it, developers can move provision of multiple representations into general code snippets that are invoked by the server when resources returned from handlers fail to provide a certain, requested MIME type.

The `MimeProvider` class expose itself just like that.

```cs
void Main() {
  var app = Application.Current;

  app.Use(MimeProvider.Html((context, next) => {
    var json = context.Resource as Json;
    if (json != null) {
      context.Result = Self.GET<byte[]>(json["Html"]);
    }
    next();
  });

  Handle.GET("/author", () => {
    return new Author();
  });
}
```

Middleware in the form of MIME providers accept as their input a *context* (`MimeProviderContext`) and a delegate that reference the next middleware in the chain. From the context, the `IResource` that has failed to represent itself in the requested type can be retrieived. The role of the middleware provider is to *extend* that resource by returning the requested representation.

Hence, the semantics of middleware MIME providers are:

> "When a resource can't provide a certain MIME type representation, let me take a look at it and give it a try".

In the above snippet, the provider acts on the resource if it's of type `Json`. If so, it tries reading a "Html" property and take the value of that as a URI string, passing that URI to a `Self.GET` to invoke a fellow handler that can provide a byte stream of the HTML content.

### JSON view models, HTML views
To wrap this text up, we'll take a look on a practical use case where all the above come together.

In MVVM, a *view model* lives between a *view* and a *model*. In Starcounter,  we promote a simple yet powerful pattern to define HTML views, driven by an underlying view model, defined in JSON. The advantages of this approach are several, but out of scope for this text. You can read more about the details [here](http://starcounter.io/guides/web/server-side-view-models/).

The basic pattern of this is very close to where we ended up in the last section, where you saw how an individual handler returned a typed JSON object, and a middleware MIME provider was registered to read a HTML URI from any JSON object, returning a corresponding HTML view. What we didn't show earlier is how we utilize this pattern as the foundation for a template-driven MVVM engine.

Simply put, a *template engine* take some kind of **template**, combine that with some **data** and form it into a finished **result**. In this context, we use a **HTML** template, insert **JSON** data into it a return a **webpage**.

`Author.html`
```html
<html>
<head>
  <title>Author</title>
</head>
<body>
  Name: {{model.Name}},
  Surname: {{model.Surname}}
</body>
</html>
```

`Author.json`
```json
{
  "Html": "/author.html",
  "Name": "Per",
  "Surname": "Samuelsson"
}
```

`Program.cs`
```cs
void Main() {
  var app = Application.Current;

  app.Use(new HtmlFromJsonProvider());

  Handle.GET("/author", () => {
    return new Author();
  });
}
```

The `HtmlFromJsonProvider` middleware comes as part of Starcounter and, based on previous sections, you can probably guess what it's about. It's little more than this code, wrapped up in a class:

```cs
app.Use(MimeProvider.Html((context, next) => {
  var json = context.Resource as Json;
  if (json != null) {
    context.Result = Self.GET<byte[]>(json["Html"]);
  }
  
  next();

});
```

The focus here is to illustrate a pattern, not to provide code that can run out of the box. Still, what was just presented is very close to the code you'll see in our real-world sample apps. 

Let's finally summarize this last section in a step-by-step to get the feeling of how it all fit together.

1. Client (e.g. browser) request `GET /author` with `text/html`
2. Starcounter invoke user handler and get back `Json` instance.
3. The `Json` instance can't render `text/html`. Starcounter turn to middleware for MIME providers.
4. The `HtmlFromJsonProvider` read `Json.Html` property, referencing `/author.html` and invoke an internal request using `Self.GET("/author.html")`.
5. The built-in static file server respond with that file, and it's returned to the client.
6. The client detect `{{model.Name}}`-like constructs. 
7. Client (using small client logic) request `GET /author` with `application/json`
8. Server return data from `Author.json`
9. The resulting web page is rendered inserting JSON data into the template.

### What's next?
To get deeper into how Starcounter application development works, please head over to our [developer web site](http://starcounter.io/), where there are [guides](http://starcounter.io/guides/) for specific topics, [tutorials](http://starcounter.io/tutorials/) and a lot more!

### Implementation details
In the current implementation, MIME providers are only invoked on resources of type `Json`. In upcoming versions, we'll allow any customized `IResource` implementation to be able to trigger these.

Furthermore, registering a MIME provider for the JSON format itself, like this:

```cs
void Main() {
  Application.Current.Use(MimeProvider.For("application/json", (context, next) => {
    // Do our thing ...
    next();
  }));
}
```

will currently **not trigger**. This is due to a legacy, where Starcounter treat JSON as a first-class citizen and optimize some flows for that. This will also be changed in upcoming versions.