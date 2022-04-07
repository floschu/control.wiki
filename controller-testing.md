# state

to test a `Controller` use `Controller.state.value`:

``` kotlin
private val testScope = TestScope(UnconfinedTestDispatcher())

@Test
fun testController() {
    // given
    val sut = // create Controller from testScope

    // when
    sut.action(Action.SetCounter(3))
    testCoroutineScope.advanceTimeBy(5000)

    // then
    assertEquals(3, sut.state.value.counterValue)
}
```

when not using a `TestFlow` testing can also be done with `val states: List<State> = controller.state.toList()`.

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