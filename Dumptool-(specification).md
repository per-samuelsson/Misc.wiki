### Undisputed requirements
1. Unload and reload: **Can not depend on any user code**.
* The reload must either
  1. be able to adapt to an existing schema that is not 1-1 to the one in the dump, **or**
  * must always be done as part of *creating* the database
* The **output** format must be **text**, editable in using a text editor.
* The output must clearly **separate schema from data**.

### Unload
1. Iterate all "tables". Tables here must be the "raw" format - not classes loaded into a certain host.
2. For each table, iterate every tuple.
3. For each tuple, iterate over each field/property/column. Write the data of that to the sink.

### Reload (when creating the database)
1. Create the schema based on the one in the dump.
2. Read each tuple from the dump and reapply it.

### Example flow with data
First, unload the default database into a text format.

```cmd
stardump unload -database=default -out=default.dump
```

The dump produced, with schema first:

**default.dump**
```txt
{
  schema : {
    Bar.Foo {
      "Baz" : string
    }
  },
  data : {
    123 : [ "baz1" ],
    456 : [ "baz2" ]
  }
}
```

Then initialize the new database with the schema and the data from the dump.

```cmd
staradmin new db --dump=default.dump
```