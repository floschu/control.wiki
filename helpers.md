the library contains additional helpers that are not necessary but can be used

# bind() methods

a bind method is an extension function for `Flow`, similar to an `Flow.onEach` with the difference that the lambda is not suspending. this is useful when binding to a `Consumer` or a `function` that are non suspending.

a use case is the `Controller.dispatch(Action)` that can not be implemented via lambda reference with `onEach`:

`.onEach { viewModel.controller.dispatch(it) }` --> `.bind(to = viewModel.controller::dispatch)`

# Flow.takeUntil(Flow)

discard any emissions by a `Flow` after the other `Flow` emits an item or completes.

# Flow.takeUntil(Boolean)

discard any emissions by a `Flow` if emission matches the given `predicate`.