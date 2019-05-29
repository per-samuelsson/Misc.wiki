# Consolidating of code
Advantages: single clone. Easier build system setup. Increase feeling of that we all work in one place.

1. One repository we call `Starcounter`.
2. Code that will move into `Starcounter`:
    * Level0
    * Level1
    * Starcounter.XSON
    * Starcounter.BluestarFFI
    * Starcounter.ErrorCodes
    * Starcounter.Nova
    * Starcounter.Nova.Cli
    * Starcounter.VisualStudio
    * StarcounterClientFiles (?)
    * More?

# Building
When building Starcounter, we build out of source, and to one runnable spot / "installation". Sibling to `src` folder.

# Structuring of code (within repo)
* Code that belong to the runtime. That's one logical unit. Stuff like QP, host, `Starcounter.dll`, Level0 libraries, etc.
* Tooling, including development tools (e.g. build tasks)
* Tests (own hive)
* Samples (own hive)

# Notes
* We can merge without losing history.