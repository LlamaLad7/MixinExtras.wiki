_**This feature is in beta. It may be changed in a future release and may cause unforeseen issues in its current state. Make sure you are using [the latest release](https://github.com/LlamaLad7/MixinExtras/releases).**_

Allows you to receive a cancellable `CallbackInfo` or `CallbackInfoReturnable` as appropriate from any kind of injector. This allows you to optionally cancel the target method without being forced to use `@Inject`.

Possible parameters could look like:
- `@Cancellable CallbackInfo ci` (for a `void` method)
- `@Cancellable CallbackInfoReturnable<Integer> cir` (for a `int` or `Integer` method)

### Example
When targeting code such as the following:
```java
public void renderHeart(MatrixStack matrices, HeartType type) {
	Identifier texture = type.getTexture();
	// ... Draw logic using `texture`
}
```
you may wish to conditionally skip the rendering based on the texture.

This could be done like so: 
```java
@ModifyExpressionValue(method = "renderHeart", at = @At(value = "INVOKE", target = "Lsome/package/HeartType;getTexture()Lsome/package/Identifier;"))
private Identifier dontRenderPoisonHearts(Identifier texture, @Cancellable CallbackInfo ci) {
	if (texture.equals(Textures.POSION_HEART)) {
		ci.cancel();
	}
	return texture;
}
```
The target method would then return early if the texture matches.

#### Code Diff
```diff
  public void targetMethod() {
+ 	  CallbackInfo ci = new CallbackInfo(...);
- 	  Identifier texture = type.getTexture();
+	  Identifier texture = dontRenderPoisonHearts(type.getTexture(), ci);
+	  if (ci.isCancelled()) {
+	      return;
+	  }
      // ... Draw logic using `texture`
  }
```

### Niche interactions with `@WrapOperation`
The same `CallbackInfo(Returnable)`s will be passed to every handler method in a chain of `@WrapOperation`s (i.e. any number of `@WrapOperation`s and at most one inner `@Redirect` / `@ModifyConstant`). This means you can choose to use the `CallbackInfo#isCancelled()` and `CallbackInfoReturnable#getReturnValue()` methods to see if the wrapped handler cancelled, so you can respond accordingly.