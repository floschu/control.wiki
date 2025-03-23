a consumer or view that binds its ui to a controller, can be tested by accessing the `Controller.toStub()`. once accessed, the `Controller` is stubbed and cannot be un-stubbed.

when stubbed, `Controller.mutate()` and `Controller.reduce()` are not executed.

* use `ControllerStub.dispatchedActions : List<Action>` to verify if view bindings trigger the correct actions
* use `ControllerStub.emitState(State)` to verify if `Controller.state` is correctly bound to a view


``` kotlin
@Test
fun valueButtonClickTriggersCorrectAction() {
    // given
    val controller = //create ValueController
    val view = ViewScreen(controller.apply { toStub() })
    
    // when
    onView(withId(R.id.setValueButton)).perform(click())
    
    // then
    assertEquals(
        Action.SetValue(value = 3), 
        controller.stub().dispatchedActions.last()
    )
}

@Test
fun stubbedStateUpdatesTextViewText() {
    // given
    val expectedValue = 42
    val controller = //create ValueController
    val view = ViewScreen(controller.apply { toStub() })
    
    // when
    controller.stub.emitState(State(counterValue = expectedValue))
    
    // then
    onView(withId(R.id.valueTextView))
        .check(matches(withText("$testValue")))
}
```

# TestOnlyStub Annotation

[TestOnlyStub](https://github.com/floschu/control/blob/develop/control-core/src/commonMain/kotlin/at/florianschuster/control/stub.kt#L8) is an annotation that marks the `toStub `extension function to remind users to not use it in production.

In tests, either suppress the annotation per test/class/file or suppress it for the whole test target.

``` kotlin
compilerOptions {
    optIn.add("at.florianschuster.control.TestOnlyStub")
}
```

# example

*   [CounterScreenTest](https://github.com/floschu/control/blob/develop/examples/android-counter/src/androidTest/kotlin/at/florianschuster/control/counter/CounterScreenTest.kt) for [CounterScreen](https://github.com/floschu/control/blob/develop/examples/android-counter/src/main/kotlin/at/florianschuster/control/counter/CounterScreen.kt)