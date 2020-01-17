![](https://github.com/floschu/control/blob/develop/.media/control.png?raw=true)

a [Controller](control-core/src/main/java/at/florianschuster/control/Controller.kt) is an ui-independent class that controls the state of a view. The role of a `Controller` is to separate business logic and control flow away from the view. a `Controller` has no dependency to a view, so it can easily be unit tested.