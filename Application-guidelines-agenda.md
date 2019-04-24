# Introduction
## Desired meeting outcome
We want our prefab apps to become the best place to look for app development best practices. 

To get there, we want to:

1. Establish universal app development guidelines
    * Must adhere to the platform of today
    * Better few we really agree on
2. Define mission statements for prefab apps
    * What's a good *illustrative* prefab?
3. Elaborate on candidate prefabs
    * Mission statements from above should guide

# Decision points
## 1. Establish universal app development guidelines
Areas that need consideration:
1. Technical
    * `Starcounter.Startup` / DI approach. If we want it - move to platform.
    * Routing or not? Declarative on view-models or explicit handlers. If we want it - move to platform.
    * Authorization? (Messy right now, plus I don't like it on that app-level) If we want it - can we make it an app?
    * `DbLinq` or `Db.SQL`
    * Current common middleware
    * Validation
    * Internalization
2. Structural
    * Triplets. Far away from that.
3. Data modeling
    * Ugliness with separate projects because of weaver.
4. App Architecture
5. Testing of Apps
6. CSS / JS inlcude
7. UI / Design (uniform 2)
8. Documentation
    * When we document a prefab, like SignIn, what about having as a rule that you can't mention other apps? We're pushing for that apps should be self-contained. Having documentation *of* the app illustrating how to integrate it with another *specific* app is not convincing.

## 2. Define mission statements for prefab apps
Our prefab apps
1. `MUST` *be _usable_ for real*. That is, they should provide a concrete value in real-world solutions.
2. `SHOULD` *not use anything but the platform*, unless they are adapter apps and reference the adapted bits. We want no references to additional libraries, such as authentication, startup or whatever.
3. `SHOULD` *be an integral part* of virtually every customer app suite.
4. `MUST` *be domain-oriented*. That is, system-like apps like `BlendingEditor` provide a poor choice.
5. More?
## 3. Elaborate on candidate prefabs
* Sign-in
* Contacts-like app (People)
* User-admin
* Some merge of the above?
* Adapter apps
* GDPR
* Communicator
* Images
* Search
* Timeline
* WebContent