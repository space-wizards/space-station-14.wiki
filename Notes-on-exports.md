Nightlies are currently built with this commit: https://github.com/space-wizards/godot/commit/50c1e1c8739c2c713a2e7949a53fe341c9b559b0

I couldn't manage to get the files in `/home/pjbriers/builds_shared` on the builds server to get symlinked into the web server, so if you want any of the files from there, ask me (PJB).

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