# Step 1. Download Prerequisites

You will first need to download the following programs:

- [Haxe 4.3.0]() or greater
  - If Haxe 4.3.0 has not been publicly released yet, download a release candidate build from here (scroll to the bottom and download the appropriate artifact): https://github.com/HaxeFoundation/haxe/actions/runs/4584811876
- [Java Development Kit](https://www.oracle.com/java/technologies/downloads/) 17 (or greater)
  - JDK 8 will not work if you are making Minecraft mods for 1.17+.
  - You shouldn't need to download your JDK later to build for older Minecraft versions.

# Step 2. Setup PickHaxe

Run the following command to check that Haxe is installed properly:

```
haxe -version
```

Once you verify it is installed, you can download PickHaxe via HaxeLib. HaxeLib will automatically install any Haxe dependencies for you:

```
haxelib install pickhaxe
```

# Step 2.1. Setup PickHaxe Nightly (Optional)

If you wish to download and use the latest development version of PickHaxe, you may run into some bugs, but also benefit from the latest features and bugfixes.

To use nightly releases, install PickHaxe from this repository:

```
haxelib git pickhaxe https://github.com/EliteMasterEric/PickHaxe develop
```

# Step 2.2. Install PickHaxe Tool (Optional)

You can improve the convenience of using the PickHaxe build tool by adding it to your system path.

```
haxelib run pickhaxe setup
```

Note that this process will need to be rerun each time you update PickHaxe, and additionally this does not work on the Nightly branch.

# Step 3. Initialize a New Project

Once you are ready to start, create an empty folder for your project and run:

```
haxelib run pickhaxe init
```

The setup should walk you through choosing a mod ID, and other steps to initialize your basic project.

The project files will generate in your current folder once you are done, it will look like this:

```
|- src/
|- resources/
|- project.xml
```