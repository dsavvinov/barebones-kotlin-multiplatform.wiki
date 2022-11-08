# Kotlin Multiplatform Barebones Build
MVP of Kotlin Multiplatform library/app built barebones (without Gradle)

## Setting up the environment

1. Download the latest Kotlin Distribution `kotlin-compiler-<version>` (I've checked everything on 1.7.20 version) from [GitHub Releases](https://github.com/JetBrains/kotlin/releases) page 
   and unpack its content (`kotlinc`) to `buildInfra/tools`. 

   Note that there are `kotlinc-metadata` and `kotlinc-metadata.bat` shellscripts in `buildInfra/tools/kotlinc/bin` already. This is because we don't distribute them for now. This will be fixed
   in future updates. 

2. Currently. Kotlin Distribution doesn't ship with `kotlin-stdlib-common.jar`. This will be fixed in further updates. For now, just download it manually from 
   [Maven](https://mvnrepository.com/artifact/org.jetbrains.kotlin/kotlin-stdlib-common) and put into `buildInfra/tools/kotlinc/lib`, removing the verstion suffix (so the final `jar` has name `kotlin-stdlib-common.jar`)

3. From the same release, download the `kotlin-native-<your-host>-<version>.zip` (I've used `macos-aarch64` for testing), unpack its contents to `buildInfra/tools` and **rename it to 
	just `kotlin-native`**. 

4. Sometimes, macOS might be over-paranoid and forbid to use .dylibs in the `buildInfra/tools/kotlin-native/konan/nativeLib`. You will see that as macOS warning `<Binary name> can't be opened because
Apple cannot check it for malicious software. This software needs to be updated. Contact the developer for more information`. All the generic fixes from internet should work, the one I used: open binary
 manually from Finder, macOS will properly prompt you if you want to open it. Choose "Open" and it will be remembered as an exception

There's the resulting file structure you should get:

```
buildInfra
├── logic
├── output
└── tools
    ├── kotlin-native
    └── kotlinc
        ├── bin
        │   ├── ...
        │   ├── kotlinc-metadata
        │   ├── kotlinc-metadata.bat
        │   └── ...
        ├── build.txt
        ├── lib
        │   ├── ...
        │   ├── kotlin-stdlib-common.jar
        │   └── ...
        └── license
```

## Usage

TODO