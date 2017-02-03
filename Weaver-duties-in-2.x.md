We need this to better judge the new weaver. Quite a few things should be able to drop. Things that are very clearly legacy, I haven't even included.

### Analysis / Verification
-----------------------
* Find if Starcounter.dll is referenced recursively; only transform if it is
* Block strong-named assemblies
* Find all database classes in an assembly
* Verify database classes are public
* Find what types should only be supported to query using full namespace
* Verify fields in one class hierarchy dont differ only in name casing (i.e "Foo" and "foo", SQL does not support it)
* Check if a field is marked transient
* Check if a field is readonly, and if so, transform it accordingly
* Emit if a field is declared public (used by Binder)
* On every property with a public getter:
  * Verify it does not clash in naming just using case (see fields)
  * Support transient auto-implemented properties (they dont get weaved).
  * Scan property getter to find the backing field; if it only is "read [persistent] field",
  we can do optimizations on it.
* Find all synomyms and resolve their path (i.e support synonym-chaining)
* Inspect "load field address" instructions and verify they dont concern persistent fields;
fail if we find one.
* Validate constructors dont have field initializers
* Validate database classes dont have generic parameters
* Validate database classes dont have finalizers
* Validate fields nor properties are named as our reserved names
* Serialize the result of analysis, including a schema, as a binary stream to
be consumed by the binder in the host.

### Transformations
---------------
* Create embedded resource blob with serialized application schema in the exe
* Emit an index class in each assembly, with direct references to each Type in
the same assembly that is a database type ("AssemblySpecification")
* In each database type, emit static variables to hold runtime-assigned data,
such as index to table, index to each field, etc. ("TypeSpecification")
* Provide implementations for interfaces:
  * IObjectView
  * IObjectProxy
  * IBindable
  * ISetValueCallback
* Emit a Equals implementation (and GetHashCode) that fit database instance
comparison.
* Generate field accessor methods and turn fields into properties that invoke
those methods.
* Rewrite the constructor call-tree (including all overloaded ones)
* Extend each class to report to the host when first loaded (via static ctor)
so the host can assign runtime variables (table ID, column indexes, etc).
This support a lazy loading story, not violating how standard applications work.
* Find any code that reference fields that have been transformed and rewrite
that to invoke properties.
* Emit CRUD calls to support data mapping

### Binder (depending on weavers emitted results)
--------------------------------------
TBD.

### Other
-----
* Starting from an exe, discover all dependencies and find their dlls
* Support running analysis only
* Support tooling and API displaying weaver analysis result, including schema
* Support ignoring assemblies
* Caching of transformed assemblies
  * Validate all dependencies
  * More
* Support different level of tagging database classes:
  * Custom attribute on classes or assemblies `[Database]`
  * config file with namespaces: all classes in such namespace is database classes
* Support for ISetValueCallback on database classes: a database class can implement
that and get calls for every set being made on the class (`OnWrite[DataType](name, value)`)
* Support for extension classes (but we no longer promote them)
* Support errors to be written to error stream in a predictable format for hosts or
other processes to consume
* Support API to see if an assembly is weaved
* Expose its functionality as a MsBuild task 

### Code example
----------------
Input:

```csharp
[Database]
public class Foo
{
    public int Bar;
}
```

Out:
```csharp
[Database]
public class Foo : IBindable, IObjectView, IObjectProxy
{
    // Fields
    protected TypeBinding __sc__this_binding__;
    protected ulong __sc__this_handle__;
    protected ulong __sc__this_id__;

    // Methods
    [CompilerGenerated]
    static Foo()
    {
        HostManager.InitTypeSpecification(typeof(__starcounterTypeSpecification));
    }

    [DebuggerNonUserCode]
    public Foo() : this(__starcounterTypeSpecification.tableHandle, __starcounterTypeSpecification.typeBinding, (Uninitialized) null)
    {
    }

    [DebuggerNonUserCode]
    public Foo(Uninitialized u)
    {
    }

    private Foo(ushort tableId, TypeBinding typeBinding, Initialized dummy)
    {
        this.__sc__this_binding__ = typeBinding;
        DbState.Insert(tableId, ref this.__sc__this_id__, ref this.__sc__this_handle__);
    }

    public Foo(ushort tableId, TypeBinding typeBinding, Uninitialized dummy) : this(tableId, typeBinding, (Initialized) null)
    {
    }

    public override bool Equals(object obj)
    {
        IBindable bindable = obj as IBindable;
        if (bindable != null)
        {
            if (object.ReferenceEquals(this, obj))
            {
                return true;
            }
            if (bindable.Identity == this.__sc__this_id__)
            {
                IBindable bindable2 = this;
                return bindable.Retriever.Equals(bindable2.Retriever);
            }
        }
        return false;
    }

    public override int GetHashCode()
    {
        return this.__sc__this_id__.GetHashCode();
    }

    void IObjectProxy.Bind(ulong address, ulong oid, TypeBinding typeBinding)
    {
        this.__sc__this_handle__ = address;
        this.__sc__this_id__ = oid;
        this.__sc__this_binding__ = typeBinding;
    }

    bool IObjectView.AssertEquals(IObjectView other)
    {
        throw new NotImplementedException();
    }

    bool IObjectView.EqualsOrIsDerivedFrom(IObjectView obj)
    {
        throw new NotImplementedException();
    }

    Binary? IObjectView.GetBinary(int index)
    {
        return DbState.View.GetBinary(this.__sc__this_binding__, index, this);
    }

    bool? IObjectView.GetBoolean(int index)
    {
        return DbState.View.GetBoolean(this.__sc__this_binding__, index, this);
    }

    byte? IObjectView.GetByte(int index)
    {
        return DbState.View.GetByte(this.__sc__this_binding__, index, this);
    }

    DateTime? IObjectView.GetDateTime(int index)
    {
        return DbState.View.GetDateTime(this.__sc__this_binding__, index, this);
    }

    decimal? IObjectView.GetDecimal(int index)
    {
        return DbState.View.GetDecimal(this.__sc__this_binding__, index, this);
    }

    double? IObjectView.GetDouble(int index)
    {
        return DbState.View.GetDouble(this.__sc__this_binding__, index, this);
    }

    short? IObjectView.GetInt16(int index)
    {
        return DbState.View.GetInt16(this.__sc__this_binding__, index, this);
    }

    int? IObjectView.GetInt32(int index)
    {
        return DbState.View.GetInt32(this.__sc__this_binding__, index, this);
    }

    long? IObjectView.GetInt64(int index)
    {
        return DbState.View.GetInt64(this.__sc__this_binding__, index, this);
    }

    IObjectView IObjectView.GetObject(int index)
    {
        return DbState.View.GetObject(this.__sc__this_binding__, index, this);
    }

    sbyte? IObjectView.GetSByte(int index)
    {
        return DbState.View.GetSByte(this.__sc__this_binding__, index, this);
    }

    float? IObjectView.GetSingle(int index)
    {
        return DbState.View.GetSingle(this.__sc__this_binding__, index, this);
    }

    string IObjectView.GetString(int index)
    {
        return DbState.View.GetString(this.__sc__this_binding__, index, this);
    }

    ushort? IObjectView.GetUInt16(int index)
    {
        return DbState.View.GetUInt16(this.__sc__this_binding__, index, this);
    }

    uint? IObjectView.GetUInt32(int index)
    {
        return DbState.View.GetUInt32(this.__sc__this_binding__, index, this);
    }

    ulong? IObjectView.GetUInt64(int index)
    {
        return DbState.View.GetUInt64(this.__sc__this_binding__, index, this);
    }

    // Properties
    public int Bar
    {
        [DebuggerNonUserCode]
        get
        {
            return DbState.ReadInt32(this.__sc__this_id__, this.__sc__this_handle__, __starcounterTypeSpecification.columnHandle_Bar);
        }
        [DebuggerNonUserCode]
        set
        {
            DbState.WriteInt32(this.__sc__this_id__, this.__sc__this_handle__, __starcounterTypeSpecification.columnHandle_Bar, value);
        }
    }

    ulong IBindable.Identity
    {
        get
        {
            return this.__sc__this_id__;
        }
    }

    IBindableRetriever IBindable.Retriever
    {
        get
        {
            return DatabaseObjectRetriever.Instance;
        }
    }

    ulong IObjectProxy.ThisHandle
    {
        get
        {
            return this.__sc__this_handle__;
        }
    }

    ITypeBinding IObjectView.TypeBinding
    {
        get
        {
            return this.__sc__this_binding__;
        }
    }

    // Nested Types
    protected class __starcounterTypeSpecification
    {
        // Fields
        public static int columnHandle_Bar;
        public static ushort tableHandle;
        public static TypeBinding typeBinding;
    }
}
```