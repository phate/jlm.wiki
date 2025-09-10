When writing RVSDG transformation passes or analyses, is is helpful to also provide unit tests.
These tests often need a piece of RVSDG to operate on, which we can write by hand.

First, see the page about [[Adding and Running Unit Tests]].

## Unit Tests with RVSDG

Inside your unit test `.cpp` file, make sure you include the headers you need. A good starting point containing everything you need to get started is:
```c++
#include "test-operation.hpp"
#include "test-registry.hpp"
#include "test-types.hpp"

#include <jlm/llvm/ir/operators/delta.hpp>
#include <jlm/llvm/ir/operators/lambda.hpp>
#include <jlm/llvm/ir/RvsdgModule.hpp>
#include <jlm/rvsdg/control.hpp>
#include <jlm/rvsdg/gamma.hpp>
#include <jlm/rvsdg/theta.hpp>
#include <jlm/rvsdg/Phi.hpp>
#include <jlm/rvsdg/view.hpp>
```

All tests that create their own RVSDG graph start with the same lines:

```c++
static void
TestRvsdgGraph()
{
  using namespace jlm::llvm;

  // Arrange
  RvsdgModule rvsdgModule(jlm::util::FilePath(""), "", "");
  auto & graph = rvsdgModule.Rvsdg();
```

Within this graph you can create the nodes you want for your test.

Which nodes you create will depend on the test you are writing.
The file `tests/jlm/llvm/opt/DeadNodeEliminationTests.cpp` ([link](https://github.com/phate/jlm/blob/master/tests/jlm/llvm/opt/DeadNodeEliminationTests.cpp)) contains several test functions each creating small and specific RVSDG graphs.

When creating graphs it is important that the RVSDG types are correct. An input can not take an output that is of the wrong type.
When creating function nodes (lambdas), the function type must contain the signature of the function (arguments and return values).

## More examples

Large functions containing some math can be found in `tests/jlm/llvm/opt/alias-analyses/LocalAliasAnalysisTests.cpp` ([link](https://github.com/phate/jlm/blob/master/tests/jlm/llvm/opt/alias-analyses/LocalAliasAnalysisTests.cpp))

See also the files `tests/TestRvsdg.hpp` ([link](https://github.com/phate/jlm/blob/master/tests/TestRvsdg.hpp)) and `tests/TestRvsdg.cpp` ([link](https://github.com/phate/jlm/blob/master/tests/TestRvsdg.cpp)) which contain classes defining RVSDG graphs, for use by tests.
These graphs are larger, and based on corresponding C code that can be seen in the documentation for each class. 