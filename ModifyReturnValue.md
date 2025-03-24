NB: Not to be confused with [ModifyExpressionValue](https://github.com/LlamaLad7/MixinExtras/wiki/ModifyExpressionValue)

Allows you to tweak the value being returned from a method.

It accepts these injection points:
[`RETURN`](https://jenkins.liteloader.com/view/Other/job/Mixin/javadoc/org/spongepowered/asm/mixin/injection/points/BeforeReturn.html), 
[`TAIL`](https://jenkins.liteloader.com/view/Other/job/Mixin/javadoc/org/spongepowered/asm/mixin/injection/points/BeforeFinalReturn.html) and
[`MIXINEXTRAS:EXPRESSION`](https://github.com/LlamaLad7/MixinExtras/wiki/Expressions).

Your handler method receives the value about to be returned (optionally followed by the enclosing method's parameters), and should return the adjusted value.

Should be used in favour of `Inject`s with the `cir.setReturnValue(modify(cir.getReturnValue()))` pattern, as that pattern does not chain when multiple people do it, whereas this does.

### Example
When targeting code such as the following:
```java
return this.speed * 10f - 0.5f;
```
you may wish to change the value being returned, e.g. by dividing it by 2.

This could be done like so: 
```java
@ModifyReturnValue(
	method = "targetMethod", 
	at = @At("RETURN")
)
private float halveSpeed(float original) {
	return original / 2f;
}
```
Your handler method would then be called with the result of the existing calculation, and you could change the value as it is returned.

Multiple mods can do this at the same time, and all their modifications will be applied.

#### Code Diff
```diff
- return this.speed * 10f - 0.5f;
+ return halveSpeed(this.speed * 10f - 0.5f);
```