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

and produce a JSON string from it, doing:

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

Pay close attention to the structure of the in-going JSON data and what was produced. Because there are two JSON *object nodes*, we generate two *classes*. Every defined JSON object produce a corresponding C# class. 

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

#### Classes in code-behind
In the code-behind file, every defined *class* must map to a corresponding *object* in the JSON file. Mapping classes to JSON objects is done by name.

In it's simplest form, mapping a class against the top-level JSON object, the name of the `.json/json.cs` *file* is used. Hence, as you saw above, by adding a class named `Foo`, that class implicitly map to the top-level object because the name of the JSON-file is `Foo.json`. This class is referred to as the *root class*.

To map to the `Bar` object *part of* `Foo`, a custom attribute is used. Each object defined in the JSON file generates a corresponding custom attribute that takes the following form: `[(RootName)_json.Path.To.Object]`. To add a custom class for the `Bar` object, we would do this:

**Foo.json.cs**
```cs
[Foo_json.Bar]
public partial class Bar : Json {
  public void Print() {
    Console.WriteLine("My name is: {0}.", this.Name);
  }
}
```

And with that, you can now do this:

```cs
var f = new Foo();
f.Bar.Name = "Quux";
f.Bar.Print();
// Output:
// My name is Quux.
```