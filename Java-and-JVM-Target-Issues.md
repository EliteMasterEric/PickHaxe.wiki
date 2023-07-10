The following is a list of issues with Haxe, which directly or indirectly impact PickHaxe.

Haxe has two means of producing Java code; the `java` target and the `jvm` target.

# JVM

Haxe's `jvm` target is a [Tier 1 target](https://haxe.org/documentation/introduction/compiler-targets.html) (actively supported and maintained by the Haxe compiler team). This compiler target takes the Haxe code passed to it as an input and directly produces Java bytecode, in the form of a JAR file. This skips the Java compilation step, and allows for additional optimizations and fixes to be performed internally.

However, this presents two key issues:

The first is that the current PickHaxe build pipeline relies on the use of the standard Fabric Loom/ForgeGradle build tasks to produce an obfuscated JAR. This can be resolved as I believe both tools have functionality to remap sources JARs into production JARs. The main blocker is the second issue...

The second is that, when Java classes are compiled, they are built in a specific way, and assigned a specific release version in their header based on this version. Due to the manner in which mod loaders pull in JARs for Minecraft, there is no forwards or backwards compatibility, and the JAR file's class versions must match exactly, or [crashes will inevitably result](https://github.com/HaxeFoundation/haxe/issues/11023).

Haxe's `jvm` target always produces Java classes for class version `52 (0x0034)`, corresponding with JDK 8. Minecraft 1.17+ requires JDK 16 (class version `60 (0x003c)`) and Minecraft 1.18+ requires JDK 17 (class version `61 (0x003d)`).

* [This issue has been reported to the Haxe Foundation: Records, and handling various Java SDKs](https://github.com/HaxeFoundation/haxe/issues/11016)

Until this issue is resolved, the `jvm` target cannot be used by PickHaxe for versions later than Minecraft 1.16.

Additional known issues with the JVM target:

* [Resources are placed in the wrong path (META-INF becomes META-x45INF)](https://github.com/HaxeFoundation/haxe/issues/11275)

# Java

This leaves the alternative. Haxe's `java` target produces Java source code from Haxe source code, rather than bytecode. PickHaxe can then pass this source code to Fabric Loom or ForgeGradle as though they were typical Minecraft modding projects, producing valid mod JARs automatically. All PickHaxe has to do is ensure that it can produce valid Java source code from the user's Haxe source code.

However, this process has been problematic. `java` is a [Tier 3 target](https://haxe.org/documentation/introduction/compiler-targets.html), with little active development or maintenance focus from the Haxe Foundation. [With the Haxe 4.3.0 release, it has also been marked as "regression fixes only"](https://github.com/HaxeFoundation/haxe/wiki/Target-Support-Level#java-and-c-since-430). The result is a laundry list of issues:

* [Incompatibility between java.lang.Enum and Haxe Enums](https://github.com/HaxeFoundation/haxe/issues/11080)
* [Typedefs between adjacent modules overlap](https://github.com/HaxeFoundation/haxe/issues/11079)
* [Functional interfaces being applied to functions](https://github.com/HaxeFoundation/haxe/issues/11054)
* [Type constraints don't carry over](https://github.com/HaxeFoundation/haxe/issues/10331) ([Link #2](https://github.com/HaxeFoundation/haxe/issues/9536))
  * (issue is closed but the bug is not resolved)