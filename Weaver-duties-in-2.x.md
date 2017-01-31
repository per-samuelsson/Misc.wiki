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
* Find any code that reference fields that have been transformed and rewrite
that to invoke properties.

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