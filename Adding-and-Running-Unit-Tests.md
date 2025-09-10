In order to validate the behavior of the code in the compiler, we write unit tests.
They are run with every pull request, preventing future changes from accidentally breaking working code.

## Adding unit test files
Unit tests are organized into files, with one or more tests per file.
The file paths should correspond to the code being tested, but be placed in the `tests/` folder.

For example, tests for `jlm/llvm/opt/DeadNodeElimination.cpp` are located in `tests/jlm/llvm/opt/DeadNodeEliminationTests.cpp`.

The file must be registered as a test file, which is done in the same `Makefile.sub` as the regular `.cpp` file.
In the case of `DeadNodeElimination.cpp`, the following line is added to `jlm/llvm/Makefile.sub`:
``` 
libllvm_TESTS += \
   [...] \
   tests/jlm/llvm/opt/DeadNodeEliminationTests \
   [...]
```

At the top of the test file, there should be the following includes:
```c++
/*
 * Copyright 20XX Your Name <your.name@example.com>
 * See COPYING for terms of redistribution.
 */

#include "test-operation.hpp"
#include "test-registry.hpp"
#include "test-types.hpp"

#include <cassert>
```

Only the `test-registry.hpp` is strictly necessary for adding unit tests. 
The others define useful dummy RVSDG operations and RVSDG types.
We use `assert` to fail tests if code is not behaving as expected.

## Adding unit tests
Inside a test `.cpp` file, add a function with a signature like
```c++
static void
RootRegion() {
  
  // ...

  assert( /* ... */ );
}

JLM_UNIT_TEST_REGISTER("jlm/llvm/opt/DeadNodeEliminationTests-RootRegion", RootRegion)
```

The macro at the end adds the function to the list of tests. Its name should consist of the path to the test file + `-` + the name of the test function. This is the name that gets printed if the test fails.

## What to put in the test
This is up to you.
If you are testing a pass or analysis that operates on RVSDG, see [[Writing RVSDG by hand in Unit Tests]].

## Running tests
You can execute all tests in the codebase using `make check -j8`.

To only run a specific test, use:
```
make run-build/tests/jlm/llvm/opt/DeadNodeEliminationTests
```

If you wish to run the test in a debugger, make sure you build the binary first, and launch it in your debugger of choice:
```
make build/tests/jlm/llvm/opt/DeadNodeEliminationTests
gdb build/tests/jlm/llvm/opt/DeadNodeEliminationTests
```