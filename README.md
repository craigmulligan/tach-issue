To test run: 

```
uv run tach check
```

It should fail because the `foo` module has a limited visibility and it's imported by `baz` which isn't listed.
