Testing is done with the [catch2](https://github.com/catchorg/Catch2) library.
You can see some simple examples in `./tests/factorial_test.cpp` or find the
official tutorial
[here](https://github.com/catchorg/Catch2/blob/devel/docs/tutorial.md#top).

All `.cpp` files in `./tests` will be added to the test executable.

The executable can be invoked directly:

```sh
./build/bin/EXE_NAME_test
```

or using the `ctest` runner:

```sh
ctest --test-dir build/tests
```