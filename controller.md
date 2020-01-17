A `Controller` is an UI-independent class that stores and controls the state of a view/a consumer. The role of a `Controller` is to separate business logic away from a view to bundle information and make unit testing easy. Every view/consumer should have its own `Controller` and delegates all logic to it.

A `Controller` has no dependency to a view, so it can easily be unit tested.

``` kotlin
val controller = TODO
```

* TODO action->mutation->state graphic
