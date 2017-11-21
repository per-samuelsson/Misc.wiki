Proposal of new vacuum functionality in Starcounter.

## Bird-eye view

### Vacuum background process
MUST be part of Starcounter.

A new process (e.g "scvacuumdaemon.exe") that delete data that has been advised to be deleted.

One alternative is to run vacuum not as a standalone process but in a dedicated background thread in `scdata`.

### DROP TABLE and DROP COLUMN support
MUST be part of Starcounter.

Applications can now do `DROP [TABLE | COLUMN]`. When doing so, the vacuum background process will be instructed to delete all data from specified table or column. *Implementation detail: the data will not be deleted until the code host has been restarted*.

As soon as a table or column has been dropped, it is no longer accessible, even though the vacuum deamon has not yet deleted its data.

Constraint: when asked to drop a table or column that is currently bound to a running app, the operation should fail with an error saying so.

### Vacuum utility
MAY be part of Starcounter.

An application that aid developers that need to vacuum a database. The app can be started and provide some kind of guidance / suggestions (possibly in a tree view in a browser) on what seem like candidate data to delete. 

For example, the application can support suggesting a set of tables and/or columns to drop based on *"all tables and columns that are not currently used by all loaded applications"*.

In addition, the application can produce a *vacuum file*, created based on the given suggestions. I suggest the file contains just a set of `DROP [TABLE | COLUMN]` statements.

Finally, the application also support a switch that you can use so that when you start it, it will do the comparison to other running apps, and automatically invoke `DROP [TABLE | COLUMN]` on everything that is not referenced, e.g.

`
star vacuum.exe --allTablesAndColumnsNotReferenced
`

## Follow-up - what we got for 2.3.1
https://github.com/per-samuelsson/Misc/wiki/Database-maintenance---trimming-the-size-of-your-database