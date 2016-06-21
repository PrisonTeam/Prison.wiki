![Steve is confused](https://i.imgsafe.org/88d665b0f2.png)

1. [Introduction](#introduction)
1. [Versioning](#versioning)

## Introduction

Prison's codebase is different from many other plugin codebases, because Prison supports multiple platforms. A lot of prison-core's code consists of interfaces for various Minecraft server aspect, such as players and worlds. These interfaces are implemented on different implementations, which then create the final binaries for each server platform.

### Versioning

Prison utilizes **[semantic versioning](http://semver.org)** for its version numbers. If you are not familiar with semantic versioning, here is a quick rundown.

Each version number is structured like so: `major.minor.revision`. *Major* is incremented whenever a non-backwards-compatible change is made to the plugin, such as a change to the core API. *Minor* is incremented whenever a backwards-compatible change is made to the plugin, such as a new feature. *Revision* is incremented whenever a bug fix is made to the plugin. 

Additionally, development builds have `-SNAPSHOT` appended to them. Each time a new release is released, the source code gets a version bump. For example, after v3.1.2 is launched, the version is set to v3.2.0-SNAPSHOT.