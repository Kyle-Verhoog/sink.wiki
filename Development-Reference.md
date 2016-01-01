## Code formatting
```sh
  $ yapf -i --style="pep8" *.py
```

## Testing

All tests
```sh
  $ nosetests
```

A single test
```sh
  $ nosetests path/to/testfile:ClassName.method_name
  $ nosetests path/to/testfile:ClassName
```

