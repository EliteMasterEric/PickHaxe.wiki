Vanilla Minecraft includes a built-in utility which programmatically generates the required JSON files for Recipes, Language Files, Loot Tables, Advancements, World Generation, and more.

There are implementations to extend this with your own values for both [Fabric](https://fabricmc.net/wiki/tutorial:datagen_setup) and [Forge](https://docs.minecraftforge.net/en/1.20.x/datagen/), and PickHaxe provides a common API for accessing it as well.

# Enabling Data Generation

Open up your `project.xml` and add the following tag under the `<pickhaxe>` tag. Note that the `<loader>` and `<minecraft>` subtags are optional filters which allow conditional use of different data generators.

```xml
  <mod-data-generator
    value="ResourceTreesDataGenerator">
    <loader value="fabric" />
    <minecraft op="gteq" value="1.20.2" />
  </mod-data-generator>
```