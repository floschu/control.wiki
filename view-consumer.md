*   binds its interactions to the `Controller.action`
*   binds the `Controller.state` to its components

in this example a literal view with a `Button` and a `TextView` is implemented. however that does not mean that only a view can have a `Controller` - there could also be a feature wide or a global `Controller` that controls the state of the corresponding system or app.

``` kotlin
class View(
    private val controller : ValueController = ValueController()
) {
    
    init {
        // bind view actions to Controller.action
        setValueButton.clicks()
            .map { ValueController.Action.SetValue(value = 3) }
            .bind(to = controller.action)
            .launchIn(scope = viewScope)
            
        // bind Controller.state to view
        controller.state.map { it.value }
            .distinctUntilChanged()
            .map { "$it" }
            .bind(to = valueTextView::setText)
            .launchIn(scope = viewScope)
    }
    
    fun onDestroy() {
        controller.cancel()
    }
}
```

here [FlowBinding](https://github.com/ReactiveCircus/FlowBinding) is used to transform android view events into a `Flow`

* TODO currentState