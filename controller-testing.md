to test a `Controller` either use `Controller.currentState`:

``` kotlin
@Test
fun testController() = testScope.runBlockingTest {
    // given
    val controller = ValueController().apply { scope = testScope }

    // when
    controller.action(ValueController.Action.SetValue(3))
    advanceTimeBy(5000)

    // then
    assertEquals(3, controller.currentState.value)
}
```

or test with a TestFlow ([flow-test-extensions](https://github.com/floschu/flow-test-extensions)):

``` kotlin
@Test
fun testController() = testScope.runBlockingTest {
    // given
    val controller = ValueController().apply { scope = testScope }
    val testFlow = controller.state.testIn(testScope)

    // when
    controller.action(ValueController.Action.SetValue(3))
    advanceTimeBy(5000)

    // then
    testFlow expect noErrors()
    testFlow expect emissionCount(2)
    testFlow expect emissions(
        ValueController.State(0), // initial state
        ValueController.State(3) // after action
    )
}
```

when using delay controls on a `Controller`, set the `Controller.scope` to a `TestCoroutineScope`.

examples:
*   [CounterControllerTest](example-counter/src/test/kotlin/at/florianschuster/control/counterexample/CounterControllerTest.kt) for [CounterController](example-counter/src/main/kotlin/at/florianschuster/control/counterexample/CounterController.kt)
*   [GithubControllerTest](example-github/src/test/kotlin/at/florianschuster/control/githubexample/search/GithubControllerTest.kt) for [GithubController](example-github/src/main/kotlin/at/florianschuster/control/githubexample/search/GithubController.kt)