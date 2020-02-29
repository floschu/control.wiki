# logging

a configuration to define how a `Controller` logs its actions, mutations, state and errors. the configuration can be set for each `Controller` via the builder or via `var ControllerLog.default` to change it for all `Controller`'s. the following are available:

* `None`: logs nothing.
* `Println`: Uses `println` to log.
* `Custom`: allows to attach a custom logger.