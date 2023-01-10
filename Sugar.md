***This feature is in beta. It may be changed in a future release and may cause unforeseen issues in its current state. Make sure you're on [the latest release](https://github.com/LlamaLad7/MixinExtras/releases).***

Sugar allows you take extra parameters in any kind of injector, whether it be an `@Inject`, a `@Redirect`, a `@ModifyArg`, etc, as well as all of MixinExtras' custom ones.

Sugared parameters must always be at the *end* of your handler's parameters, but you can have as many as you like in any order.

Currently there is only one type of sugar available, `@Local`, but more will be available in future.

**I am working on support for this in the Minecraft Development IntelliJ plugin. For now just suppress any errors it gives you.**

## `@Local`
Allows you to capture local variables wherever you need them. Targeting the variables works in exactly the same way as explained [here](https://jenkins.liteloader.com/view/Other/job/Mixin/javadoc/org/spongepowered/asm/mixin/injection/ModifyVariable.html), so I encourage you to read that.

Possible parameters could look like:
- `@Local double fov` (captures the only local of type `double` and throws an error if there is more than one)
- `@Local(ordinal = 1) BlockPos pos` (captures the second local of type `BlockPos`)
- `@Local(index = 3) int x` (captures the local with LVT index 3)

### What if the local specified doesn't exist?
Currently an error will be thrown if this is the case, but options will be provided to handle this case more gracefully in future.

### Example
When targeting code such as the following:
```java
boolean bl1 = complexThing1() && complexThing2() || complexThing3();
boolean bl2 = !complexThing4() || complexThing5();
```
you may wish to change `bl2` in such a way that requires the value of `bl1`.

This could be done like so: 
```java
@ModifyVariable(method = "targetMethod", at = @At("STORE"))
private boolean modifybl2ForReasons(boolean original, @Local(ordinal = 0) boolean bl1) {
	return original && YourMod.anotherComplexThing(bl1);
}
```
Your `ModifyVariable` would work as normal, modifying `bl2`, but you also receive the value of `bl1`.

#### Code Diff
```diff
  boolean bl2 = !complexThing4() || complexThing5();
+ bl2 = modifybl2ForReasons(bl2, bl1);
```