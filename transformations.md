transform functions are called once for corresponding `Flow`'s in a `Controller`.

# transformAction

an initial action can be implemented via `transformAction`:

``` kotlin
override fun transformAction(action: Flow<Action>): Flow<Action> {
    return action.onStart { emit(Action.InitialLoad) }
}
```

# transformMutation

a global state can be merged with the `Controller.state` via `transformMutation`:

``` kotlin
val userSession: Flow<Session>

// in Controller
override fun transformMutation(mutation: Flow<Mutation>): Flow<Mutation> {
    return flowOf(mutation, userSession.map { Mutation.SetSession(it) }).flattenMerge()
}
```

everytime `userSession` emits a new session, its gets reduced into the `Controller.state` via `Mutation.SetSession`

# transformState

* TODO