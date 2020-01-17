A `Controller` is an UI-independent class that stores and controls the state of a view/a consumer. The role of a `Controller` is to separate business logic away from a view to bundle information and make unit testing easy. Every view/consumer should have its own `Controller` and delegates all logic to it.

A `Controller` has no dependency to a view, so it can easily be unit tested.

* TODO action->mutation->state graphic

``` kotlin
// action triggered by view
sealed class Action {
    data class SetValue(val value: Int) : Action()
}
 
// mutation that is used to alter the state
sealed class Mutation {
    data class SetMutatedValue(val mutatedValue: Int) : Mutation()
}
 
// immutable state
data class State(
    val value: Int
)

val valueController = Controller<Action, Mutation, State>(

    // we start with the initial state
    initialState = State(value = 0),

    // every action is transformed into [0..n] mutations
    mutator = { action ->
        when (action) {
            is Action.SetValue -> flow {
                delay(5000) // some asynchronous action
                emit(Mutation.SetMutatedValue(action.value))
            }
        }
    },

    // every mutation is used to reduce the previous state to a 
    // new state that is then published to the view
    reducer = { previousState, mutation ->
        when (mutation) {
            is Mutation.SetMutatedValue -> previousState.copy(value = mutation.mutatedValue)
        }
    }

    // A `CoroutineScope` used to launch the `state` `Flow` in. For testing override with `TestCoroutineScope`
    scope = someCoroutineScope,

    // Configuration to define how a `Controller` logs its state errors and operations
    logConfiguration = LogConfiguration.Custom(tag = "MyValueController", logger = ::println)
)
```

# how to dispose a controller

The `Controller` *lives* as long as the `state` `Flow` is active. How long it stays active depends:

* on the one hand it is tied to the `scope` that can be provided to the `Controller` via the constructor, meaning when `scope` is cancelled, the `Controller` dies
* on the other hand when `Controller.cancel` is called, the `Controller` dies too