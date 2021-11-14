An [EffectController](https://github.com/floschu/control/blob/develop/control-core/src/main/kotlin/at/florianschuster/control/EffectController.kt) is a `Controller` that additionally provides a `Flow` of `Effect` which represent a one-shot UI notification such as a `Toast` or a `Snackbar` on Android.

``` kotlin
interface EffectController<Action, State, Effect> : Controller<Action, State> {
    val effects: Flow<Effect>
}
```

The `effects` `Flow` is received in a fan-out fashion, which means one emission can be collected by one collector only.

When creating an `EffectController` via `CoroutineScope.createEffectController`, `Effect`s can be emitted from within `Mutation`-, `Reducer`- and all `Transformer`-contexts via `emitEffect(Effect)`

# example
* [SearchViewModel](https://github.com/floschu/control/blob/develop/examples/android-github/src/main/kotlin/at/florianschuster/control/androidgithub/search/SearchViewModel.kt)