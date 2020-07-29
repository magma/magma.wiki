Line Length
---

For now, we follow PEP8. Wrap your lines at 79 characters. These are our preferred ways to wrap lines:

```python
def multi_line_function(
    param1: T1, param2: T2,
    param3: T3,
) -> T4:
    foo()

# Note how the continuation line is aligned. Your editor/IDE should do this for you
def multi_line_function(param1: T1,
                        param2: T2):
    foo()

fluentFoo(arg1, arg2)\
    .bar(arg3)\
    .baz(arg4)\
    .build()

multi_line_function_call(foo,
                         bar)
multi_line_function_call(
    foo,
    bar,
)
```

Type Annotate Everything
---

All new code should be fully type-annotated. Because our AGW codebase still runs on Python 3.5 for now, you will have to type-hint instance members with the `#type: Type` inline comment syntax for now.

Prefer Fully-Qualified Imports
---

Instead of

```
from .module import foo
```
do

```
from magma.thing.module import foo
```

Documenting your Code
---

It's extremely important that you document any public functions in Python and *keep those docs up to date* when you make changes to the code. We use [Google style docstrings](https://google.github.io/styleguide/pyguide.html#383-functions-and-methods) in our codebase. You should be able to configure your IDE/editor to autogenerate these.

Aim to document every non-trivial public function, method and class.

```
def foo(arg1: str) -> int:
    """
    foo returns the length of arg1

    Args:
        arg1 (str): string to calculate the length of

    Returns: the length of the provided parameter
    """
    return len(arg1)
```