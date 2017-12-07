The raw material

## The very basics
```csharp
class Person {
  public Person Friend { get; set; }
}

class BestFriend : Person {
  [SynonymousTo("Friend")]
  public BestFriend Besty { get; set; }
}
```

When bound, we have metadata such as:

> TODO