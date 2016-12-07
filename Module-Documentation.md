_This section of the wiki is for developers who intend to write modules with the Prison platform. If you are not a developer, you will be utterly confused and probably don't belong here._

# Module System

Prison-Core itself is not a prison plugin. It is a platform that provides a means for functionality to be added in a straightforward, version-friendly, and multi-platform manner. **Modules** utilize these aspects to add functionality to the game. The MC-Prison team provides and maintains a few modules that are essential for Prison servers - mines, ranks, cells, and shops. However, Prison allows the community to make modules too, both for their private and public use.

This guide will show you how to use Prison-Core and the modules system to their full potential, in order to make your own custom modules.

## Conventions

### Versioning

Modules should follow the [semantic versioning](http://semver.org) format for versioning.

### Naming

Modules are usually named with the "Prison-" prefix. This notifies users that the module requires Prison to be installed.