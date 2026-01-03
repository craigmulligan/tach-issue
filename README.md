This is a test to check that even with `depends_on` defined `layers` are still respected. 

```
uv run tach check
```

Ouput: 

```

 ❯  ~/Code/norm/tach-issue   layer-test±  uv run tach check
Internal Dependencies
❌ src/bar.py:1: Cannot use 'src.foo.Foo'. Layer 'service' ('src.bar') is lower than layer 'api' ('src.foo').
❌ src/baz.py:1: Cannot use 'src.foo.Foo'. Layer 'repo' ('src.baz') is lower than layer 'api' ('src.foo').

If you intended to add a new dependency, run 'tach sync' to update your module configuration.
Otherwise, remove any disallowed imports and consider refactoring.
```
