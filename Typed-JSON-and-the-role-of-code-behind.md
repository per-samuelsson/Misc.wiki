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

Pay close attention to the structure of the ingoing JSON data and what was produced. Because there are two JSON *object nodes*, we generate two *classes*. The `Foo` class is considered the JSON *root class*, and `Bar` is the result of the object property with that name in the root class. Every defined JSON object produce a corresponding C# class. 

Understanding the above is fundamental to correctly understand *code-behind mapping* constructs.

#### Introducing code-behind
With *code-behind*, you can **influence the generated code**. A code-behind file takes the name of the JSON file and adds to it a `.cs` extension:

**Foo.json.cs**
```cs
public partial class Foo : Json {
  public void Print() {
    Console.WriteLine("My name is: {0}.", this.Name);
  }
}
```

With that, you can now do this:

```cs
var f = new Foo();
f.Name = "Quz";
f.Print();
// Output:
// My name is Quz.
```

In the code-behind file, every defined class must map to a corresponding object construct in the JSON file.