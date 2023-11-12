Mixins are a feature which allow for the modification of existing Java classes with altered functionality or access, allowing for unique and customized behavior, even though the target class is already compiled.

In Minecraft modding, mixins allow for the modification or extension of vanilla classes without modifying the physical JAR file. In many cases, certain mixins can be made compatible with each other, which would be impossible with the original method of making coremods.

You can find the full documentation for Mixins on [the SpongePowered wiki](https://github.com/SpongePowered/Mixin/wiki). This documentation is essential to understanding how to develop mixins.

## Mixins in PickHaxe

PickHaxe is notable in its implementation of mixins, in that it provides additional utilities via compile-time macros to make things easier for you when developing them.

## Getting Started

Start by adding the following

```xml
  <mod-mixin
    package="xyz.imcodist.funnybfdi.mixin">
    <class environment="*" value="PlayerRendererMixin" />
  </mod-mixin>
```