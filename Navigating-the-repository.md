The main purpose of this repository is to provide good educational material on how Kotlin Multiplatform is compiled for tech-savvy and curious people. Read how and in which order read the code to understand the Kotlin Multiplatform compilation model in the most efficient way.

## Repository structure

`sources` folder contains several connected simple projects (two Kotlin Multiplatform libraries, and Android/iOS apps) that will be used to demonstrate how Kotlin Multiplatform is compiled, packaged, distributed and consumed in Kotlin Multiplatform-agnostic clients.

`buildInfra` contains stuff that is usually of a build system concern. 

* `buildInfra/tools` contains various "external" tools like compilers or libraries, necessary for compiling projects
in subject. 
* `buildInfra/logic` contains a logic describing the whole process of compilation and distribution. This logic is written in form of a Kotlin program - reasons for that are purely subjective, and it should be trivial to convert this logic to any scripting language (like Python), plain shell (like bash), or even into a plugin for a different build system.
* `buildInfra/output` will contain the binary output of running Kotlin Compiler and related tools

## Use-case description

There are two Kotlin Multiplatform libraries in `sources/`-folder: `DirectDependency` and `TransitiveDependency`, as well as Android-only app and iOS-app. 

Both apps depend on `DirectDependency` directly. `DirectDependency`, in turn, depends on `TranstiviveDependency`, so apps see `TransitiveDependency` ... transitively (you probably see the pattern in naming at this point :) ) as well.

Both libraries have the same set of targets: `jvm` (read why not `android()` in "Limitations" section), `iosArm64`, `iosX64` and `iosSimulatorArm64`. Both libraries have a simple hierarchy of Kotlin Source Sets, with `iosMain/`iosTest` source set shared among all iOS-related targets. 