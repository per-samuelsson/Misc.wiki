### Implementation level
#### Creating a branch
* Does it always need a unique name? I'm thinking long living transactions normally don't, and hence we can generate one.
* What does Branch.Create actually do?

#### Using a branch
* On the thread? Scheduler?

#### Referencing a branch
* How to share a handle?

#### Branched objects / "changes"
We can iterate them.
* An API to see what branch a certain proxy reference? An object can exist in several branches (o/c).
* Do we need a way to explicitly branch an object? Whats the use-case?
* The way to filter - add branching "id" to every object, and do high-level filtering?

#### Branches and hooks
* When do hooks invoke? In the branch I presume.

#### Misc
* What version are we targetting? DNX? pnext? 2.0?