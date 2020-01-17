A proxy interface that contains a `Controller` but only exposes `Action` and `State`.

``` kotlin
class ValueViewModel : ViewModel(), Proxy<Action, State> {
    
    override val controller: Controller<Action, Mutation, State> = Controller(
        initialState = State(value = 0),
        scope = viewModelScope,
        mutator = ::mutate,
        reducer = ::reduce
    )

    private fun mutate(action: Action): Flow<Mutation> = ...

    private fun reduce(previousState: State, mutation: Mutation): State =
}
```