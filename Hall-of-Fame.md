Haxe compiler issues reported and resolved through development of PickHaxe.

# Fixed
1. [FunctionalInterfaces not supported](https://github.com/HaxeFoundation/haxe/issues/11014)
1. [Calls to static methods of interfaces generate incorrect bytecode](https://github.com/HaxeFoundation/haxe/issues/11023)
1. [Generated functions not extending proper FunctionalInterface](https://github.com/HaxeFoundation/haxe/issues/11054)
1. [Java target not properly reporting position of typing error](https://github.com/HaxeFoundation/haxe/issues/11095)
1. [Overload functions which take Haxe functions as arguments not distinguished](https://github.com/HaxeFoundation/haxe/issues/11131)
1. [Resource names containing a dash are escaped with x45](https://github.com/HaxeFoundation/haxe/issues/11275)
1. [Function arguments with type parameters not generating correctly](https://github.com/HaxeFoundation/haxe/issues/11362)
1. [Overload functions fail to resolve enum identifiers](https://github.com/HaxeFoundation/haxe/issues/11372)


# Fixed but Untested
1. [Field annotations not properly exported at runtime](https://github.com/HaxeFoundation/haxe/issues/11370)
1. [Generated functions not extending proper FunctionalInterface with overloads](https://github.com/HaxeFoundation/haxe/issues/11390)
1. [Functional Interfaces not extending proper interface when interface has type parameters](https://github.com/HaxeFoundation/haxe/issues/11390)


# Unresolved
1. [Similarly named typedefs in adjacent modules cause overlap](https://github.com/HaxeFoundation/haxe/issues/11079)
1. [Compiler failure attempting to relocate haxe root package](https://github.com/HaxeFoundation/haxe/issues/11361)
1. [@:strict doesn't support using annotations as arguments](https://github.com/HaxeFoundation/haxe/issues/10516)


# Unreported
Linux: Unix.Unix_error(Unix.EBADF, "recv", "")
Windows: Unix.Unix_error(40, "recv", "")