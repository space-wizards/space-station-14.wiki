**None of this applies anymore since I stopped distributing Godot builds. Just look at the Jenkinsfile. That's all it does.**

Nightlies are currently built with this commit: https://github.com/space-wizards/godot/commit/50c1e1c8739c2c713a2e7949a53fe341c9b559b0

The `/home/pjbriers/builds_shared` folder on the builds server is accessible from https://builds.spacestation14.io/ss14_builds/builds_shared/ so you can see what all the files are.

## Mac

Mac builds are currently built with the following bash scripts:

```sh
#!/bin/bash
set -e
export MONO64_PREFIX="/Library/Frameworks/Mono.framework/Versions/Current/"
scons -j 4 bits=64 platform=osx module_mono_enabled=yes mono_glue=no target=release_debug
bin/godot.osx.opt.tools.64.mono --generate-mono-glue modules/mono/glue
```

```sh
#!/bin/bash
export MONO64_PREFIX="/Library/Frameworks/Mono.framework/Versions/Current/"
scons -j 4 bits=64 platform=osx module_mono_enabled=yes target=release_debug
```

Mono assemblies we depend upon and are copied into the exports (mac):

* `System`
* `System.Core`
* `System.Xml`
* `System.Configuration`
* `Mono.Security`
* `System.Numerics`
* `System.Runtime.Serialization`
* `System.Data`
* `Microsoft.CSharp`
* `mscorlib`

## Linux

Mono version: `5.12.0.226`

Assemblies:

* `Microsoft.Build.Framework`
* `Mono.Posix`
* `Mono.Security`
* `System.Configuration`
* `System.Core`
* `System`
* `System.Numerics`
* `System.Security`
* `System.Xml`
* `mscorlib`
