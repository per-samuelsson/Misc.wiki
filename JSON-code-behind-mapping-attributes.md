#### Typed JSON: The basics

Having this

**Foo.json**
```json
{
  "Name": "FooValue",
  "Bar" : {
    "Name": "BarValue"
  }
}
```

and compiling it as "Typed JSON" will produce a class semantically similar to this:

```cs
class Foo {
  public string Name = "FooValue";
  public Bar Bar = new Bar() { Name = "BarValue" }
}
class Bar {
  public string Name;
}
```

With that, I can use it in my application doing

```cs
var f = new Foo();
f.Name = "Quz";
f.Bar.Name = "Baz";
```

and produce a JSON string from it doing:

```cs
var json = f.ToJson();
Console.WriteLine(json);
// Output:
//{
//  "Name": "Quz",
//  "Bar" : {
//    "Name": "Baz"
//  }
//}
```