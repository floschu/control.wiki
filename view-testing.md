a consumer or view that binds its ui to a controller, can be tested by setting the `Controller.stubEnabled` to true and then using `Controller.stub` for stubbing.

if the stub is enabled, `Controller.mutate()` and `Controller.reduce()` are not executed.

to check if actions are correctly triggered by a consumer use `Controller.stub.actions` to get an ordered `List<Action>`. to check if state is correctly rendered use `Controller.stub.state(State)` to instantly trigger a `Controller.state` emission.

``` kotlin
@Test
fun valueButtonClickTriggersCorrectAction() {
    // given
    val controller = //create ValueController
    val view = View(controller.apply { stubEnabled = true })
    
    // when
    onView(withId(R.id.setValueButton)).perform(click())
    
    // then
    assertEquals(
        Action.SetValue(value = 3), 
        controller.stub.actions.last()
    )
}

@Test
fun stubbedStateUpdatesTextViewText() {
    // given
    val expectedValue = 42
    val controller = //create ValueController
    val view = View(controller.apply { stubEnabled = true })
    
    // when
    controller.stub.setState(State(value = expectedValue))
    
    // then
    onView(withId(R.id.valueTextView))
        .check(matches(withText("$testValue")))
}
```

# examples

*   [CounterViewTest](https://github.com/floschu/control/tree/develop/example-counter/src/androidTest/kotlin/at/florianschuster/control/counterexample/CounterViewTest.kt) for [CounterView](https://github.com/floschu/control/tree/develop/example-counter/src/main/kotlin/at/florianschuster/control/counterexample/CounterView.kt)
*   [GithubViewTest](https://github.com/floschu/control/tree/develop/example-github/src/androidTest/kotlin/at/florianschuster/control/githubexample/search/GithubViewTest.kt) for [GithubView](https://github.com/floschu/control/tree/develop/example-github/src/main/kotlin/at/florianschuster/control/githubexample/search/GithubView.kt)