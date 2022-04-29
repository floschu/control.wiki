# state

to test a `Controller` use `Controller.state`:

``` kotlin
private val testScope = TestScope(UnconfinedTestDispatcher())

@Test
fun testController() {
    // given
    val sut = // create Controller from testScope

    // when
    sut.action(Action.SetCounter(3))
    testScope.advanceTimeBy(5000)

    // then
    assertEquals(3, sut.state.value.counterValue)
}
```

when not using a `Flow` testing framework, one can also use `val states: List<State> = controller.state.toList()` to verify states

# delay controls

``` kotlin
val testScope = TestScope()
val sut = testScope.createController<Action, Mutation, State>(
    initialState = State(value = 0),
    ...
)
testScope.advanceTimeBy(delayTimeMillis = 5000)
```

# examples

*   [CounterControllerTest](https://github.com/floschu/control/blob/develop/examples/kotlin-counter/src/test/kotlin/at/florianschuster/control/kotlincounter/CounterControllerTest.kt) for [CounterController](https://github.com/floschu/control/blob/develop/examples/kotlin-counter/src/main/kotlin/at/florianschuster/control/kotlincounter/CounterController.kt)
*   [SearchViewModelTest](https://github.com/floschu/control/blob/develop/examples/android-github/src/test/kotlin/at/florianschuster/control/androidgithub/search/SearchViewModelTest.kt) for [SearchViewModel](https://github.com/floschu/control/blob/develop/examples/android-github/src/main/kotlin/at/florianschuster/control/androidgithub/search/SearchViewModel.kt)