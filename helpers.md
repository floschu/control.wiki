the library contains additional helpers that are not necessary but can be used

# ControllerLog

a configuration to define how a `Controller` logs its actions, mutations, state and errors. the configuration can be set for each `Controller` via the builder or via `var ControllerLog.default` to change it for all `Controller`'s. the following are available:

* `None`: logs nothing.
* `Println`: Uses `println` to log.
* `Custom`: allows to attach a custom logger.

# bind() methods

a bind method is an extension function for `Flow`, similar to an `Flow.onEach` with the difference that the lambda is not suspending. this is useful when binding to a `Consumer` or a `function` that are non suspending.

a use case is the `Controller.dispatch(Action)` that can not be implemented via lambda reference with `onEach`:

`.onEach { viewModel.controller.dispatch(it) }` --> `.bind(to = viewModel.controller::dispatch)`

# Flow.takeUntil(Flow)

an extension method for a `Flow` that cancels the original `Flow` if the provided other `Flow` emits.

can be used in conjunction with a `ComplexMutator` to cancel an ongoing `Flow` if a specific `Action` is triggered by the view: 

See example in [GithubViewModel](https://github.com/floschu/control/blob/develop/example-github/src/main/kotlin/at/florianschuster/control/githubexample/search/GithubViewModel.kt#L62).