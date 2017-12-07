The raw material

## The very basics
```csharp
[Database] public class Person {
  public string Name { get; set; }
  public Person Friend;
}

[Database] public class BestFriend : Person {
  SynonymousTo("Friend")]
  public BestFriend Besty;
}
```

When bound, we have metadata such as:

> select * from Starcounter.Internal.Metadata.RawColumn c where c.Table.Name = 'bestfriend'

