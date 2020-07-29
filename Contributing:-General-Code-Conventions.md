These are general architecture/cleanliness guidelines for all contributed code. There are also language-specific guidelines in different pages:

- [Go](Contributing: Go Code Conventions)
- [Python](Contributing: Python Code Conventions)

Single Responsibilities
---

All components and functions should be narrowly scoped to a singular, specific role. Use your best judgement for when it's appropriate to decompose a growing component. If you find yourself writing a function that's getting a little crazy in line length (100+ lines), consider extracting some helper functions out of the intermediate logical steps. A decent rule of thumb is that if you ever find yourself struggling to name a component or reaching for an "And" in the name, you're doing too much in one thing.

Prefer Immutability and Idempotency
---

Avoid storing mutable state in memory. When you have to mutate members, try to keep the mutation close to the instantiation of the member and ideally within the same enclosing scope (i.e. localize instantiation and mutation). Prefer to set all state of a component up-front via its constructor. If you have to mutate state of a component, do that as high up in the call chain as possible, i.e. don't hide a mutation 10 helper methods deep in a complex call chain.

In a similar vein, avoid writing functions that have side effects (storage-layer interactions excluded obviously). If you can't reasonably write your function without a side effect then the side effect should be indicated in the function name.

Very simple contrived example of immutability:
```go
// Bad
mutableThing := &Thing{Field1: 1, Field2: 2}
newField1Value := getNewField1Value(mutableThing)
mutableThing.Field1 = newField1Value

// Good
field1Value := getField1Value(1, 2)    // unwrapped the values that getNewField1Value depended on
immutableThing := &Thing{Field1: field1Value, Field2: 2}
```

Design with Interface Composition
---

Generally avoid inheritance as a design pattern. Prefer to architect complex components via interface composition and constructor dependency injection. This encourages singularly-scoped components and proper separation of concerns. Build a complex component as a composition of multiple simpler components which have clear interfaces. Writing isolated unit tests is a good litmus test for whether you've properly decomposed a component; if you find implementation details of complex logic bleeding into the setup of your test case, you should consider pulling that logic into a dependency interface.

```go
type MyServiceStorage interface {
  GetFoo()
  PutFoo()
}

type SearchQuerier interface {
  Search()
}

// MyService will delegate to MyServiceStorage and SearchQuerier in its implementation
type MyService interface {
  SearchForFoo()
  UpdateFoo()
}

// Unit tests for myServiceImpl can inject mocked implementations of its dependencies
// to isolate those tests from external dependencies.
func NewMyService(storage MyServiceStorage, search SearchQuerier) MyService {
  return &myServiceImpl{...}
}
```

Avoid Non-Trivial Static Functions
---

Complex logic doesn't belong in a static (not bound to an interface) method/function. Any calling code that uses a complex static function is creating an implicit dependency on that logic. Pull interfaces out of your complex static functions and inject them into the components that depend on them.

Only Write Trivial Logic in Contructors
---

Complex setup code does not belong in a constructor. Delegate the instantiation and initialziation of dependency interfaces to your callers so that your constructors only instantiate inner members. If your contructor contains logic that couldn't be auto-generated based on the signature of your constructor and you can't push that logic to your callsites, you should create a factory function to contain that logic and the instantiation of your component.

```python
# BAD! Complex logic in constructor and you've coupled your service to a specific datasink
class MyService:
  def __init__(self):
    redis_connection = establish_redis_conn()
    self._storage = MyServiceStorageRedis(redis_connection)

def main():
  MyService()

# Better! Constructor can be generated and you're decoupled from the datasink details

class MyService:
  def __init__(self, storage: MyServiceStorage):
    self._storage = storage

def main():
  redis_connection = establish_redis_conn()
  storage = MyServiceStorageRedis(redis_connection)
  MyService(storage)

# And if you don't want your caller to instantiate the connection:

def create_my_service_redis() -> MyService:
  redis_connection = ...
  ...
  return MyService(storage)

def main():
  create_my_service()
```

Comments Describe Why, not What
---

Good code is self-documenting. If you ever find yourself writing a comment to explain what a block of code does, that's a smell that you should pull that block into a helper function and name it appropriately to make the comment redundant. Save comments for pieces of code that require non-obvious context (why was this done this way?).

Docstrings for public/exported functions and methods are the obvious exception here. Refer to the language-specific conventions to see how you should write these.