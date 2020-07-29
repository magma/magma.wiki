Document all Packages and Exported Members
---

Follow conventions set by godoc (https://blog.golang.org/godoc) when writing docstrings for your exported members.

Document methods interfaces but not the corresponding methods on the implementations of the interfaces to keep a single source of truth for the documented contract of a method. You can note which interfaces a struct implements in its docstring if you wish, but most capable IDEs already show this so this is somewhat redundant.

If you add a new .proto file, document all messages, fields, and RPC methods defined in that file according to godoc standards. When you generate the Golang bindings for that proto file, the generated code will contain the docstrings you left on the proto file.

Line Length
---

We don't enforce a hard line length limit for our Golang codebase. 140 characters is a generally reasonable soft limit to keep in mind.

If you need or want to break up a line, we prefer the following styles in Go:

```
func MultiLineFunctionSignature(
    param1 Type1,
    param2 Type2,
) (Type3, error) {
    return foo()
}

fluentInterface.
    Chained().
    Method().
    Calls()

MultiLineFunctionCall(
    param1,
    param2,
)

MultiLineStructInstantiation{
    Foo: Bar,
    A: B,
}
```

Gofmt
---

Run `gofmt` on your code before submitting it. We will be adding gofmt as an automated lint check in the future to run on all submitted PRs.