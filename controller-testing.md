# currentState

to test a `Controller` either use `Controller.currentState`:

``` kotlin
private val testCoroutineScope = TestCoroutineScope()

@Test
fun testController() {
    // given
    val sut = // create ValueController from testCoroutineScope

    // when
    sut.action(Action.SetValue(3))
    testCoroutineScope.advanceTimeBy(5000)

    // then
    assertEquals(3, sut.currentState.value)
}
```

# state

or test the `Controller.state` `Flow`. this can be done fairly easy with a `TestFlow` from [coroutines-test-extensions](https://github.com/floschu/coroutines-test-extensions):

``` kotlin
private val testCoroutineScope = TestCoroutineScope()

@Test
fun testController() {
    // given
    val sut = // create ValueController from testCoroutineScope
    val testFlow = sut.state.testIn(scope = testCoroutineScope)

    // when
    sut.action(Action.SetValue(3))
    testCoroutineScope.advanceTimeBy(5000)

    // then
    testFlow expect noErrors()
    testFlow expect emissionCount(2)
    testFlow expect emissions(
       State(0), // initial state
       State(3) // after action
    )

    sut.cancel()
    testFlow expect regularCompletion()
}
```

when not using a `TestFlow` testing can also be done with `val states: List<State> = controller.state.toList()`.

# delay controls

when using delay controls inside a `Controller`, build it with a `TestCoroutineScope`.

``` kotlin
val testCoroutineScope = TestCoroutineScope()
val sut = testCoroutineScope.createController<Action, Mutation, State>(
    initialState = State(value = 0),
    ...
)
testCoroutineScope.advanceTimeBy(delayTimeMillis = 5000)
```

# examples

*   [CounterControllerTest](https://github.com/floschu/control/tree/develop/examples/example-counter/src/test/kotlin/at/florianschuster/control/counterexample/CounterControllerTest.kt) for [CounterController](https://github.com/floschu/control/tree/develop/examples/example-counter/src/main/kotlin/at/florianschuster/control/counterexample/CounterController.kt)
*   [GithubViewModelTest](https://github.com/floschu/control/tree/develop/examples/example-github/src/test/kotlin/at/florianschuster/control/githubexample/search/GithubViewModelTest.kt) for [GithubViewModel](https://github.com/floschu/control/tree/develop/examples/example-github/src/main/kotlin/at/florianschuster/control/githubexample/search/GithubViewModel.kt)