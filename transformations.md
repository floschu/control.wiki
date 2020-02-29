transform functions are called once for corresponding `Flow`'s in a `Controller`.

# actionsTransformer

transforms the action `Flow` that is created directly after the `Controller.dispatch` function.

a possible use case for this transformation could be to implement an initial action:

``` kotlin
val controller = scope.createController<Action, Mutation, State>(
    actionsTransformer = Transformer { actions ->
        actions.onStart { emit(Action.InitialLoad) }
    }
    ...,
)
```

# mutationsTransformer

a possible use case is merging a global state with the `Controller` state:

``` kotlin
val userSession: Flow<Session>

val controller = scope.createController<Action, Mutation, State>(
    mutationsTransformer = Transformer { mutations ->
        flowOf(mutations, userSession.map { Mutation.SetSession(it) }).flattenMerge()
    }
    ...,
)
```

every time `userSession` emits a new session, its gets reduced into the `Controller.state` via `Mutation.SetSession`