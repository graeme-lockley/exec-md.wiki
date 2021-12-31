## Structure

* Plugins - all the plugins.  This will be broken down further into a plugin helper and then a product per plugin and then, by default, all these plugins are included.
* Core contains the marked elements.  This will have a setup and then a configure which includes all of the plugins.  I suspect though that it might be easier to incorporate all of the plugins into the setup.
* Runtime contains the typed entry into observable include the library.  This piece will need to be generalised so that it can be configured via the library.
* Parser contains the parsing of javascript code and is only used by plugins.  Conceivably this could be dropped into Plugins Helper but decided to keep it separate to avoid Parser Helper becoming too much of a dumping ground.

## Dependencies

* *plugins* -> Runtime
* plugin-common -> Runtime
* *plugins* -> plugin-common
* plugin-standard -> *plugins*
* *plugins* -> Parser
* Core -> Runtime
* Core -> plugins-common
