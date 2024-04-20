* By default, every `AssertionChain` creates a single `AssertionScope`
* Only when somebody used `new AssertionScope()` the scope is reused
* In a chained assertion, only the initial single `AssertionScope` is used
* Responsibilities
  * `AssertionScope` tracks reportable data and throws the failure exception (either immediately or upon disposal)
  * An `AssertionScope` can have a context 
  * The `AssertionChain` calculates the caller identifier (and include the context of the `AssertionScope`)